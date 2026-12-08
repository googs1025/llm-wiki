---
title: 多模态推理 EPD 分离与工程验证
tags: [analysis, llm-inference, llm-serving, multimodal, disaggregated-serving]
date: 2026-09-23
sources: [src-vllm-architecture, src-sglang-architecture, src-dynamo-architecture, src-llm-d-architecture, src-inference-perf-architecture]
related: ["[[llm-serving-slo-research]]", "[[llm-inference-request-lifecycle]]", "[[disaggregated-serving]]", "[[kv-cache-offload]]", "[[inference-routing]]", "[[llm-serving-performance]]", "[[llm-serving-reliability]]"]
---

# 多模态推理 EPD 分离与工程验证

多图文档、高分辨率图片与文本请求混跑时，媒体处理或视觉编码可能拖慢首 token，也可能占用原本服务 Decode 的 GPU 时间。先测这两类开销，再决定拆哪一段。**编码是主要瓶颈时先验证 E/PD。Prefill 仍干扰生成间隔，且两段传输都在预算内时，再比较 E/P/D。** 见 [[llm-serving-slo-research]]、[[disaggregated-serving]]。[ModServe §3、§5](https://arxiv.org/html/2502.00937v3)

本文讨论多模态输入、文本输出的在线服务。框架结论以截至 2026-09-23 的下列固定版本和配置为准。论文数字保留各自的硬件、负载和基线。

## 聚合式、E/PD、EP/D 与 E/P/D

这里用斜线表示阶段之间的部署边界。媒体下载、解码、缩放和抽帧属于预处理，按实现可在入口或 worker 上完成。**Encode** 运行模型编码器并产出可供语言模型消费的媒体特征。**Prefill** 处理 prompt 和媒体上下文并形成生成所需的 KV。**Decode** 消费这些状态继续生成 token。纯文本请求可绕过 Encode。采用 decoder-only 融合的模型会展开视觉 token。使用 cross-attention 的模型有单独的媒体上下文，容量应按其模型结构估算。见 [[llm-inference-request-lifecycle]]。[ModServe §2](https://arxiv.org/html/2502.00937v3#S2) · [vLLM 分离式 Encoder](https://github.com/vllm-project/vllm/blob/v0.30.0/docs/features/disagg_encoder.md)

| 拓扑 | 角色与跨边界数据 | 优先验证的场景 |
|---|---|---|
| `EPD` 聚合式 | 同一实例执行三段，媒体特征和 KV 留在引擎内 | 短图文、文本占多数或负载偏低。先测按模态排队、图像预算和缓存。 |
| `E/PD` | 独立 Encode 向合并的 Prefill/Decode 交付媒体特征 | 编码冲突或编码资源成本是主要问题。只增加一条阶段交接。 |
| `EP/D` | Encode 与 Prefill 同池，向 Decode 交付 KV | 生成抖动主要来自上游计算，而媒体编码暂无独立扩缩需求。 |
| `E/P/D` | 三个逻辑角色，分别交接媒体特征和 KV | 编码与 Prefill 都需要独立调度、并行或扩缩，且网络和运维成本可以接受。 |

逻辑角色可以共置在同一物理设备。Dynamo 的 vLLM `--two-gpu` 示例把 Encode 和 Prefill 放在一张卡上，Decode 放另一张卡，仍保留两条交接契约。对比时记录进程布局和 GPU 布局。[Dynamo v1.5.0 启动脚本](https://github.com/ai-dynamo/dynamo/blob/v1.5.0/examples/backends/vllm/launch/disagg_multimodal_epd.sh#L28) · [RPS-Serve](https://arxiv.org/abs/2603.26498v1)

## E/P/D 双交接时序

```mermaid
%%{init: {"sequence":{"actorMargin":20,"messageMargin":26,"diagramMarginX":8,"width":76,"mirrorActors":false}}}%%
sequenceDiagram
    participant R as 入口 / 协调器
    participant E as Encode
    participant P as Prefill
    participant D as Decode
    R->>E: 媒体输入或预处理描述符
    E->>E: 编码媒体
    E-->>R: 特征元数据与传输句柄
    R->>P: prompt、媒体布局与句柄
    E->>P: 传输媒体特征
    P->>P: 特征就绪，运行 Prefill
    P-->>R: KV 交接元数据
    R->>D: 提交续写请求与句柄
    P->>D: 传输 KV blocks
    D->>D: KV 就绪，开始续写
    D-->>R: 流式输出
```

图中实线表示请求或 payload，虚线表示返回的描述信息与输出。数据箭头表示逻辑生产者和消费者。目标端可能先预留缓冲区，也可能经中间端点协调，读写发起方取决于 connector。例如 Dynamo 的 SGLang E/P/D 路径先把控制交到 Decode，再由 Decode 通过 bootstrap 协调 Prefill。客户端首输出与 KV 就绪的相对位置见 [[llm-inference-request-lifecycle#P/D 交接时序|P/D 交接时序]]。[Dynamo vLLM 路径](https://docs.nvidia.com/dynamo/v1.5.0/knowledge-base/modular-components/backends/v-llm/vllm-multimodal) · [Dynamo SGLang 路径](https://docs.nvidia.com/dynamo/v1.5.0/knowledge-base/modular-components/backends/sg-lang/sglang-multimodal)

| 交接 | 需要对齐的契约 | 常见验证点 |
|---|---|---|
| E → P 或 PD | 媒体项顺序、占位符与特征位置、shape、dtype、grid 信息及模型所需的额外特征 | 如何知道特征可读。缺块、版本不匹配和超时怎样处理。Qwen-VL 的 grid 与 shape 还会影响位置编码的重建。 |
| P → D | 请求标识、KV block 位置、分片、rank、layout、dtype 及完成信号 | Decode 在何时可以读取 KV。两段中途取消后，特征、KV、队列和在途计数由谁释放。 |

媒体预处理缓存、encoder cache（EC）和语言模型的 KV 前缀缓存各自跳过不同工作。复用 EC 省的是编码，Prefill 是否也能省取决于语言侧 KV 是否命中。压测分别记录媒体缓存、EC 远程读取、EC 本地重算和实际复用的 KV token。跨副本复用应校验媒体标识、处理配置、模型版本和共享范围。见 [[kv-cache-offload]]、[[inference-routing]]。[vLLM EC 协议](https://github.com/vllm-project/vllm/blob/v0.30.0/docs/features/ec_cpu_connector.md) · [Dynamo 模型元数据与媒体 KV 路由](https://docs.nvidia.com/dynamo/v1.5.0/knowledge-base/modular-components/backends/v-llm/vllm-multimodal#multimodal-kv-routing)

以 1,024 个视觉 token 为例，单个 BF16 embedding 张量的 hidden size 为 4,096 时约 **8 MiB**。若同样 1,024 个位置进入 32 层、8 KV heads、head dimension 128 的 BF16 全注意力 GQA，自注意力 KV 约 **128 MiB**。这是未计文本 token、分片、压缩和额外特征的示例。实测按请求记录两段实际字节和排队时间，尤其要算上同一请求内媒体并行后的最慢项等待。见 [[llm-serving-slo-research#估算 KV 传输的量级|估算 KV 传输的量级]]。

## 论文和可复跑证据

| 证据 | 观察与适用范围 |
|---|---|
| **EPD Disaggregation** | 研究原型探索异步特征传输、同一请求内的并行编码和按负载切换角色。适合阅读阶段拆分和通信重叠机制。[论文](https://arxiv.org/html/2501.05460v4) · [参考实现](https://github.com/vbdi/epdserve) |
| **ModServe** | §5.4 在 InternVL-26B 上固定 Decode 实例数，编码与 Prefill 合计均用 32 张 GPU。相比编码内联的 P/D，分离后 p90 TTFT 最多缩短到基线的约 **1/3.2**。§5.5 的图像特征传输 p99 在其 RDMA 与 TCP 环境分别为 **5 ms** 和 **180 ms**。硬件与负载条件决定交接的净收益。[论文 §5.4–5.5](https://arxiv.org/html/2502.00937v3#S5.SS4) · [回放实现](https://github.com/Azure/ModServe) |
| **HydraInfer** | TextCaps、LLaVA-NeXT-7B 的消融中，禁用混合分离策略并把实例平均分给 E、P、D，goodput 从 **3.9 降至 2.6 req/s**。这是固定均分的对照，实际应按负载测各阶段容量。[论文 §5.3](https://arxiv.org/html/2505.12658v2#S5.SS3) |
| **EPD-Serve on Ascend** | 对 openPangu-7B-VL，独立调度的 Encode 与 Prefill 物理共置，Decode 独立。相比 `EP/D`，在其 Ascend 高并发实验及 TTFT ≤ 2 秒、TPOT ≤ 50 ms 的门槛下，有效吞吐提高 **57.37%–69.48%**。数字对应其共置方案和传输优化。[论文 §4](https://arxiv.org/html/2601.11590v1#S4) |

## 框架版本与适用边界

| 固定版本 | 已有实现或配置 | PoC 要核对的边界 |
|---|---|---|
| [[vllm]] `v0.30.0` | 原生文档覆盖 `E/PD` 与 `E/P/D`。EC Connector 管理编码特征，ECCPU Connector 支持 CPU cache，并可用 NIXL 做 P2P 拉取。P/D 另有 KV connector。 | 先验证模型的 media schema、EC 消费路径与实际重算比例。在该 ECCPU 流程中，部分 miss 和传输异常可以回退本地编码。[Encoder 文档](https://github.com/vllm-project/vllm/blob/v0.30.0/docs/features/disagg_encoder.md) · [ECCPU 文档](https://github.com/vllm-project/vllm/blob/v0.30.0/docs/features/ec_cpu_connector.md) |
| [[sglang]] `v0.5.20` | 原生 encoder runtime 和 receiver 各自管理特征交接。代码包含 ZMQ 与 Mooncake 路径。P/D 有独立的 KV 交接机制。 | 按目标模型、启动参数与网络验证 transport。上层集成可以选择自己的调度与数据路径。[Encoder runtime](https://github.com/sgl-project/sglang/blob/v0.5.20/python/sglang/srt/disaggregation/encoder/runtime.py#L1103) · [Receiver](https://github.com/sgl-project/sglang/blob/v0.5.20/python/sglang/srt/disaggregation/encoder/receiver.py) |
| [[llm-d]] `v0.9.0` | 实验指南给出 vLLM `E/PD`、`E/P/D` 两条 profile。Router 选点，routing sidecar 协调 EC。SGLang 文档中的异构 profile 是 Intel XPU Encode + NVIDIA GPU PD，由 SGLang 通过静态 `encoder-urls` 派发并以 ZMQ 返回特征。 | 以 profile 固定的镜像和硬件核验。SGLang 的异构示例为 `E/PD`。[llm-d E-disaggregation](https://github.com/llm-d/llm-d/blob/v0.9.0/guides/multimodal-serving/e-disaggregation/README.md) · [SGLang 异构 profile](https://github.com/llm-d/llm-d/blob/v0.9.0/guides/multimodal-serving/e-disaggregation/profiles/sglang-xpu-encode-gpu-pd.md) |
| [[dynamo]] `v1.5.0` | vLLM 与 SGLang 都有 `E/PD`、`E/P/D` 启动方案。SGLang 的媒体特征可走 Dynamo NIXL，P/D 由 SGLang bootstrap 协调。 | vLLM 文档中的独立 Encode 路径覆盖 `image_url`，`video_url` 留在 Prefill 或合并 PD worker。按模型、模态和 backend 分别验收。[vLLM 多模态](https://docs.nvidia.com/dynamo/v1.5.0/knowledge-base/modular-components/backends/v-llm/vllm-multimodal#epd-serving-full-disaggregation) · [SGLang 多模态](https://docs.nvidia.com/dynamo/v1.5.0/knowledge-base/modular-components/backends/sg-lang/sglang-multimodal) |

## PoC 与采用判据

1. **用相同请求回放四种拓扑。** 固定模型、权重精度、媒体预处理、可用 GPU 预算和客户端到达过程。按纯文本、单图、多图、高分辨率和视频分桶，记录每类 TTFT、ITL、超时率及每 GPU goodput。冷缓存、重复媒体和负载突发分别测。Dynamo 有同卡聚合与共置 EPD 的样例，Azure LMM trace 可提供图片数量、输入/输出长度与到达分布。[Dynamo EPD sweep](https://github.com/ai-dynamo/dynamo/blob/v1.5.0/benchmarks/multimodal/sweep/experiments/epd/README.md) · [Azure LMM trace](https://github.com/Azure/AzurePublicDataset/blob/master/AzureLMMInferenceDataset2025.md)
2. **证明远端 Encode 确实生效。** 用相同请求 ID 串起媒体获取、Encode 排队和 GPU 执行、EC 发送/读取、Prefill 排队、KV 就绪和客户端首输出。对照消费者的 EC 命中与本地重算，并用相同媒体顺序和预处理结果做质量回归。对于未命中而回退本地编码的请求，单独记录尾延迟。[vLLM ECCPU 交接流程](https://github.com/vllm-project/vllm/blob/v0.30.0/docs/features/ec_cpu_connector.md#orchestration-flow)
3. **按阶段工作量分配容量。** Encode 侧记录媒体数量、分辨率、帧数与实际 encoder 耗时，Prefill 侧记录未命中的输入 token，Decode 侧记录活跃序列、剩余生成量与 KV 压力。回放 Encode 重启、EC 溢出和客户端取消，观察下游本地重算是否形成新瓶颈。采用 E/P/D 的条件是相比 `E/PD` 或 `EP/D` 在目标 SLO 下有可重复的 goodput 或成本收益，并通过队列与缓冲区回收测试。见 [[llm-serving-performance]]、[[llm-serving-reliability]]。
