---
title: llm-d
tags: [entity, llm-serving, kubernetes, gateway-api, inference-routing, distributed-inference]
date: 2026-12-07
sources: [src-k8s-serving-stack-comparison, src-llm-d-architecture]
related: ["[[llm-inference]]", "[[inference-routing]]", "[[model-serving-operator]]", "[[gateway-api]]", "[[kserve]]", "[[aibrix]]", "[[dynamo]]", "[[vllm]]", "[[sglang]]", "[[disaggregated-serving]]", "[[llm-serving-reliability]]", "[[llm-inference-serving-project-map]]", "[[llm-serving-engine-selection-map]]", "[[llm-d-inference-request-flow]]"]
---

# llm-d

llm-d 是 Kubernetes 上的分布式推理 serving stack，围绕 Proxy/EPP、InferencePool 和 Model Server 组合路由、P/D、缓存集成与扩缩能力。

## 当前核验（2026-12-07）

GitHub 最新稳定版为 v1.1.0，发布于 2026-12-07（GitHub API UTC 日期）。Router 的 EPP、P/D sidecar、coordinator 与 llm-d-autoscaling 均为 v1.1.0，Gateway API Inference Extension CRDs 为 v1.6.2。公开架构页当前标 v1.0 latest，开发页标 dev。部署版本以 release 的组件表和对应 tag 的配置为准。见 [v1.1.0 发布说明](https://github.com/llm-d/llm-d/releases/tag/v1.1.0)、[公开架构页](https://llm-d.ai/docs/architecture)与 [dev 架构页](https://llm-d.ai/docs/dev/architecture)。

标准 Model Server 镜像是 vLLM `v0.34.0` 和 SGLang `v0.5.23`，不同加速器的镜像另列。v1.1.0 的 GKE release 测试矩阵覆盖两种 engine 的 Aggregated 与 P/D。P/D 指南的 NVIDIA GPU 参考配置为 H200 和 `openai/gpt-oss-120b`，vLLM 为 1P（TP=1）+ 1D（TP=4），SGLang 为 1P（TP=2）+ 1D（TP=2），均使用 NIXL。模型、硬件和 connector 换配，以及多模态或 LoRA 与 P/D 的组合，须按目标场景复验。见 [镜像矩阵](https://github.com/llm-d/llm-d/releases/tag/v1.1.0#model-server-images)、[release 测试矩阵](https://github.com/llm-d/llm-d/blob/v1.1.0/release/README.md#release-testing)与 [P/D 配置](https://github.com/llm-d/llm-d/blob/v1.1.0/guides/pd-disaggregation/README.md)。

## 架构与状态边界

| 对象或组件 | 责任 |
|---|---|
| Proxy | 接受连接、咨询 EPP、向选定 Model Server 转发请求与 stream |
| EPP | 根据指标、KV affinity 和 policy 选择 endpoint；不必承载 token stream |
| InferencePool | 通过 selector 表达 Model Server Pod 集合与发现契约 |
| Model Server | vLLM/SGLang 等 engine，负责调度、模型执行与本地 KV |
| EPP metrics / KEDA / HPA | EPP 暴露信号，KEDA 对接指标与 HPA，HPA 计算并写入副本目标 |

v1.1.0 的 KEDA 指南默认以 EPP 在途请求数作为信号。队列深度与饱和度方案要求 EPP 启用 Flow Control。Prometheus 采集指标，KEDA 的 `ScaledObject` 连接指标并管理 HPA，HPA 通过 `/scale` 更新副本目标，workload controllers 收敛 Pod。模型加载和 readiness 完成后，发现面才把新容量交给 EPP。部署时检查 Prometheus 查询、`ScaledObject` 的 Ready 状态、HPA 的扩缩目标和可路由端点。见 [[model-serving-operator]] 与 [v1.1.0 KEDA + EPP 指南](https://github.com/llm-d/llm-d/blob/v1.1.0/guides/workload-autoscaling/keda-epp/README.md)。

Token-aware autoscaling 在 v1.1.0 结束实验状态。新增按未缓存工作量扩缩的 P/D 指南仍属实验，要求 `DisaggregatedSet` 只有一个 slice，两个角色均设为 `External`，每个角色的 `ScaledObject` 指向各自的 `DisaggregatedSetRoleScaler`。在生产拓扑验证各角色指标、冷启动和缩容排空，再交接各目标的副本写入权。见 [v1.1.0 扩缩指南目录](https://github.com/llm-d/llm-d/blob/v1.1.0/guides/workload-autoscaling/README.md)与 [实验 P/D 指南](https://github.com/llm-d/llm-d/blob/v1.1.0/guides/workload-autoscaling/keda-epp-uncached-concurrency/README.md)。

## KV 迁移与数据路径

v0.10.0 开始将 KV 索引代码迁入 [[llm-d-router]]，v1.1.0 的 Router tag 已包含 `pkg/kvcache`，同版发布表仍列 `llm-d-kv-cache` 库条目。EPP 的 KV indexer 订阅 Model Server 事件并维护位置元数据，实际 KV 由 engine 与所选 connector 管理。升级 Router 后检查事件与 scorer 配置，并用冷热前缀回放验证路由信号。见 [v0.10.0 迁移说明](https://github.com/llm-d/llm-d/releases/tag/v0.10.0)、[v1.1.0 组件表](https://github.com/llm-d/llm-d/releases/tag/v1.1.0#llm-d-v110-core-component-summary)与 [Router v1.1.0 KV indexer 源码](https://github.com/llm-d/llm-d-router/blob/v1.1.0/pkg/kvcache/indexer.go)。

旧 `llmd-fs-connector==0.23` 的文件系统 offload 已迁入 vLLM `TieringOffloadingSpec` 的 `fs` tier。SGLang 走 HiCache。换用新 connector 时按目标版本核对存储介质、KV 事件、跨副本复用和冷缓存回退。见 [[kv-cache-offload]] 与 [v1.1.0 KV offload 指南](https://github.com/llm-d/llm-d/blob/v1.1.0/docs/architecture/kv-management/kv-offloader.md)。

## 历史证据与迁移阅读

> [!warning] Conflict
> v0.10.0 废弃 WVA 指南并把原仓库更名为 llm-d-autoscaling，v1.1.0 发布说明记录清理 WVA 引用。[[llm-d-workload-variant-autoscaler]] 和 [[src-llm-d-workload-variant-autoscaler-architecture]] 保留迁移前设计。采用时按目标工作负载选 KEDA/HPA 指南。见 [v0.10.0 发布说明](https://github.com/llm-d/llm-d/releases/tag/v0.10.0)与 [v1.1.0 WVA 引用清理](https://github.com/llm-d/llm-d/pull/3180)。

[[src-llm-d-architecture]]、[[src-k8s-serving-stack-comparison]]、[[llm-d-kv-cache]] 与 [[src-llm-d-kv-cache-architecture]] 保留原分析时点的部署和组件边界。

## 适用与采用成本

- 适合：已有 Kubernetes 与 Gateway API 基础，希望通过 InferencePool/EPP 标准化多 endpoint 入口，并按需加入 [[disaggregated-serving]] 或缓存路由的团队。
- 不适合：仅需单实例 engine，或无法维护 Gateway、EPP、模型服务与指标/扩缩组件间版本矩阵的场景；简单部署可比较 [[kubeai]]，集群模型服务管理可比较 [[gpustack]]。
- 下一步核验：对照所选 release 的组件与 model-server image 矩阵，验证 P/D connector、cache event schema、EPP 指标、扩缩唯一写入者、readiness 和 draining。失败与重试入口见 [[llm-serving-reliability]]。

## 在 M4 模块地图中的位置

[[llm-d-inference-request-flow]] 固定 2026-10-11 的文档与 Router/EPP/coordinator commits，分别展开 vLLM/SGLang 的 Aggregated 与 P/D 请求路径。采用 v1.1.0 时以本页的发布矩阵、扩缩指南与迁移说明为准。

llm-d 位于 Kubernetes routing/serving stack 层，连接流量入口、选点与 Model Server。与 [[dynamo]]、[[aibrix]] 的责任交集见 [[llm-inference-serving-project-map]]，组合选择见 [[llm-serving-engine-selection-map]]。
