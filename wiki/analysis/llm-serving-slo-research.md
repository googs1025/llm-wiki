---
title: LLM Serving 深度调研：延迟 SLO、KV 复用与 P/D 分离
tags: [analysis, llm-inference, llm-serving, kv-cache, performance]
date: 2026-09-23
sources: [src-vllm-architecture, src-sglang-architecture, src-dynamo-architecture, src-llm-d-architecture, src-aibrix-architecture, src-inference-perf-architecture]
related: ["[[llm-inference-serving-project-map]]", "[[llm-inference-request-lifecycle]]", "[[llm-serving-engine-selection-map]]", "[[llm-serving-performance]]", "[[llm-serving-reliability]]", "[[disaggregated-serving]]", "[[inference-routing]]", "[[kv-cache-offload]]"]
---

# LLM Serving 深度调研：延迟 SLO、KV 复用与 P/D 分离

先测聚合式引擎在延迟 SLO 内能承接多少流量，再决定要改调度、加 KV-aware routing，还是拆 Prefill 和 Decode。**判断依据是每 GPU 的 goodput、尾延迟和失败率。** 从 [[llm-inference-serving-project-map]] 定位组件职责，沿 [[llm-inference-request-lifecycle]] 把客户端看到的延迟关联到排队、计算和数据传输。

部署比较以 2026-09-23 为版本截点。后续版本的资料用于文档对账。下文引用的性能结果来自论文或上游公开实验，目标负载的收益需通过同口径 A/B 验证。

如果输入包含图片、视频或音频，首先判断媒体预处理和编码在首 token 延迟中的占比。编码特征交接、四种部署拓扑及按模态回放方法见 [[llm-serving-epd-disaggregation]]。

## 从请求症状找到瓶颈

| 症状 | 优先核对 | 首选对照 |
|---|---|---|
| 首 token 延迟（TTFT）升高 | 入口排队、引擎排队、未命中的 Prefill token、等待 KV 就绪 | 冷热前缀分开回放，同时记录路由预测与引擎实际复用量 |
| token 间隔（ITL）抖动 | 长 Prefill 是否挤占 Decode，或 Decode 自身受 KV 读取、通信与 GPU 提交间隙限制 | 调聚合式 token budget，记录首个生成间隔与稳态 ITL，再用 GPU trace 定位 |
| 命中率上升但 goodput 下降 | 热副本排队、索引陈旧、主机或远端缓存加载时间 | 比较同一前缀在热副本、冷副本和不同存储介质上的完成时间 |
| 扩容后尾延迟恢复慢 | 指标采样、GPU 调度、模型加载、Warmup、Ready 到端点可路由 | 记录扩容事件与第一个可接流量的端点，分开看期望副本与实际容量 |

vLLM V1 的 `Scheduler.schedule()` 按迭代分配 token budget，Prefill 和 Decode 工作可共同占用预算。SGLang 的 `RadixCache.match_prefix()` 在 token 序列及其命名空间内匹配最长缓存前缀。长 Prefill 通常更吃算力，Decode 常受权重和 KV 读取带宽约束。实际瓶颈随模型、batch、上下文长度和并行方式而变。见 [[vllm-gpu-execution-path]]、[[sglang-gpu-execution-path]]。[vLLM 调度源码](https://github.com/vllm-project/vllm/blob/v0.30.0/vllm/v1/core/sched/scheduler.py#L561) · [SGLang 前缀缓存源码](https://github.com/sgl-project/sglang/blob/v0.5.20/python/sglang/srt/mem_cache/radix_cache.py#L397) · [DistServe §2–3](https://arxiv.org/abs/2401.09670)

## 优化机制与工程验收

| 机制 | 改变什么 | 如何验证 |
|---|---|---|
| [[paged-attention]] 与 FlashAttention | PagedAttention 用块管理 KV 分配。FlashAttention 用分块计算减少 attention 在 HBM 上的读写。 | 分别看 KV 水位、抢占与重算，以及实际 attention backend 和 kernel 耗时。[PagedAttention](https://arxiv.org/abs/2309.06180) · [FlashAttention](https://arxiv.org/abs/2205.14135) |
| Chunked Prefill | 把长 prompt 分到多个迭代，给同批 Decode 留出执行机会。较小的 chunk 可能改善 ITL，同时拉长部分请求的 TTFT。 | 在混合长短输入下扫描 token budget。Sarathi-Serve 在单张 A100 的 Mistral-7B 实验中报告最高 2.6 倍服务容量，结果采用论文中的基线和尾延迟约束。[Sarathi-Serve](https://www.usenix.org/system/files/osdi24-agrawal.pdf) · [vLLM 调优文档](https://docs.vllm.ai/en/stable/configuration/optimization/) |
| [[radix-attention]]、[[inference-routing]] 与 [[kv-cache-offload]] | 本地前缀命中可跳过重复 Prefill。路由在复用收益和副本负载之间权衡。HiCache、LMCache 等方案扩展可复用容量，并引入加载与传输成本。 | 分开测 GPU、主机和远端命中。对照恢复 KV 和本地重算的耗时，并验证模型版本、adapter 与租户的复用边界。[Preble](https://arxiv.org/abs/2407.00023) · [SGLang HiCache](https://docs.sglang.io/docs/advanced_features/hicache_best_practices) · [LMCache](https://arxiv.org/abs/2510.09665) · [vLLM 缓存隔离](https://docs.vllm.ai/en/stable/design/prefix_caching/#cache-isolation-for-security) |
| [[disaggregated-serving|P/D 分离]] | Prefill 和 Decode 分别选择 batch、并行方式与副本数。两个角色池之间需要协调队列、传输和 KV 生命周期。 | 当长输入持续干扰 Decode 时，先调聚合式基线，再用相同 GPU 预算比较 P/D。报告两个池的负载、KV 传输时间和客户端尾延迟。[DistServe](https://arxiv.org/abs/2401.09670) · [llm-d P/D 指南](https://github.com/llm-d/llm-d/blob/v0.9.0/guides/pd-disaggregation/README.md) |

### P/D 交接怎样影响客户端延迟

[[llm-inference-request-lifecycle#P/D 交接时序|P/D 交接时序]]标出了元数据返回、KV 传输、Decode 可运行和客户端首输出。Dynamo 文档中的 Prefill 结果包含传输元数据，由 Decode worker 协调实际 KV 传输。DistServe 的设计由 Prefill 生成首 token，再由 Decode 继续生成。**如果入口在 KV 就绪前发出首 token，交接等待会出现在首、次 token 间隔。** 客户端只拿到 SSE chunk 时间时，应标注为 chunk 间隔，并用引擎端时间戳核对 token 边界。见 [[dynamo-inference-request-flow]]、[[llm-d-inference-request-flow]]。[Dynamo v1.5.0 请求流](https://docs.nvidia.com/dynamo/v1.5.0/knowledge-base/concepts/architecture#request-flow) · [DistServe §3、§5](https://www.usenix.org/system/files/osdi24-zhong-yinmin.pdf)

### 估算 KV 传输的量级

对全注意力 GQA，逻辑 KV 字节数可按 `2 × 层数 × KV heads × head dimension × dtype 字节数 × token 数` 估算。其中 `2` 对应 K 和 V。以 32 层、8 个 KV heads、head dimension 128、BF16 为例，约为 **128 KiB/token**。8,192 token 的完整 KV 约 **1 GiB**。若这 1 GiB 都要经过单条 100 Gbit/s 链路，仅传输字节的理论下限约 **86 ms**。实测取决于实际搬运的 block、分片、有效带宽、排队和传输能否和计算重叠。见 [[kv-cache-offload]]。

llm-d `v0.9.0` 的公开 P/D 样例在 GKE 使用 16 张 H200 运行 `gpt-oss-120b`，输入固定 5,000 token、输出固定 250 token，以 45 req/s 发压。该配置报告 p99 TTFT 约 2.01 秒、p99 ITL 约 15.5 ms。要估算 P/D 的净收益，需补一组相同模型、请求和 GPU 预算的聚合式对照。[llm-d Benchmarking Report](https://github.com/llm-d/llm-d/blob/v0.9.0/guides/pd-disaggregation/README.md#benchmarking-report)

## 框架选型与版本边界

| 组件与基线 | 适合的场景 | 部署时先验证 |
|---|---|---|
| [[vllm]] `v0.30.0` 与 [[sglang]] `v0.5.20` | 建立聚合式引擎基线，比较共享前缀、长上下文和混合负载 | 固定模型、tokenizer、精度和并行配置，确认实际启用的 attention backend。[vLLM](https://github.com/vllm-project/vllm/releases/tag/v0.30.0) · [SGLang](https://github.com/sgl-project/sglang/releases/tag/v0.5.20) |
| [[llm-d]] `v0.9.0` 与 [[gateway-api-inference-extension]] | 已有 Kubernetes Gateway，需要按 KV、负载或模型状态选点 | 核对 Proxy、EPP、CRD 和镜像。该版标准镜像为 vLLM `v0.26.0`、SGLang `v0.5.16`。GAIE 保留 InferencePool、轻量 EPP 和一致性测试，完整 EPP 迁至 [[llm-d-router]]。[llm-d 版本矩阵](https://github.com/llm-d/llm-d/releases/tag/v0.9.0#upstream-model-server-images) · [GAIE 迁移说明](https://github.com/kubernetes-sigs/gateway-api-inference-extension/blob/v1.6.2/README.md) |
| [[dynamo]] `v1.5.0` | 需要分布式 worker 协作、KV 感知选点或独立 P/D 角色池 | 验证服务发现、网络、connector 和取消语义。该版锁定 vLLM `v0.28.0`、SGLang `v0.5.18`，NIXL 按 backend 选择，Sidecar 标为实验功能。[Dynamo v1.5.0](https://github.com/ai-dynamo/dynamo/releases/tag/v1.5.0) |
| [[aibrix]] `v0.7.0` | 主要缺口在模型 fleet、LoRA 管理与平台运维 | 逐个选组件，确认 Gateway 与副本数的管理方。该版 Console、Batch API 和 Resource Manager / Cloud GPU 标为 preview，需验证升级和回滚。[AIBrix v0.7.0](https://github.com/vllm-project/aibrix/releases/tag/v0.7.0) |

平台 A/B 各带一条使用本平台所锁定引擎版本的聚合式基线。把候选方案和它自己的基线比较，才能区分平台选点、P/D 布局与引擎版本的影响。见 [[llm-serving-engine-selection-map]]。

## 最小 PoC 与上线门槛

1. **找聚合式容量上限。** 开放环逐级提高到达率，至少覆盖短输入、长输入、长输出、共享前缀及一次突发流量。报告 TTFT、首个生成间隔、稳态 ITL、端到端延迟、拒绝率和每 GPU goodput。以满足预设 SLO 且完整成功的请求计算 goodput，以全部发出的请求作为 SLO 达标率的分母。[inference-perf](https://github.com/kubernetes-sigs/inference-perf) · [vLLM 压测参数](https://docs.vllm.ai/en/stable/cli/bench/serve/#request-rate)
2. **一次只改一个机制。** 先调 token budget，再对照普通负载均衡和 KV-aware routing，最后在等 GPU 预算下测试 P/D。路由组记录预测与实际命中量，P/D 组记录两个队列、有效传输字节、KV 就绪时间和取消后的资源释放。用同一请求 ID 串起客户端和服务端时间戳。见 [[llm-serving-performance]]、[[llm-d-benchmark]]。
3. **回放扩缩和失败。** 覆盖单池拥塞、传输超时、客户端断开及新副本就绪传播。分开验收首输出前的重试与输出后的中断，抽查 KV 块和在途计数的清理。生产候选需在目标负载下达到尾延迟 SLO，有可重复的每 GPU goodput 收益，同时通过排空和回滚检查。见 [[llm-serving-reliability]]、[[model-serving-operator]]。

复现实验时保留镜像摘要、模型版本、GPU 拓扑、请求长度分布、到达过程、测试期间的缓存状态和原始结果。先在目标 GPU 上复现最明显的尾延迟问题，再用 [[llm-gpu-kernel-execution-path]] 的观测方法取一段同时包含长 Prefill 和 Decode 的 trace，定位调度等待、搬运或 kernel 耗时。

## 后续版本对账

- [[vllm-operational-lifecycle]] 与 [[vllm-production-operations-runbook]] 以 `v0.31.0` 为基线。对照 `v0.34.0` 时，优先核对 Sleep Level 2 后哪些状态保留、哪些参数和派生状态要重建，以及 Preload 如何复用 FlashInfer 调优缓存。这些差异影响权重更新和恢复流量的检查点。[Sleep 文档](https://github.com/vllm-project/vllm/blob/v0.34.0/docs/features/sleep_mode.md) · [Preload 文档](https://github.com/vllm-project/vllm/blob/v0.34.0/docs/features/preload.md)
- [[sglang]] `v1.0.0` 用 `sgl-router` 接替旧 `sgl-model-gateway`，Rust frontend 标为实验功能。llm-d `v1.1.0` 的标准 SGLang 镜像列 `v0.5.23`，部分 ROCm 镜像列出 `v1.0.0`。平台升级应按目标硬件、镜像和 connector 组合核对。[SGLang v1.0.0](https://github.com/sgl-project/sglang/releases/tag/v1.0.0) · [llm-d v1.1.0 镜像矩阵](https://github.com/llm-d/llm-d/releases/tag/v1.1.0#model-server-images)
