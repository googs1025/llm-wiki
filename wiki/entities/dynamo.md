---
title: Dynamo
tags: [entity, ai-infra, llm-inference, llm-serving, distributed-serving, kv-cache, kubernetes, autoscaling, nvidia]
date: 2026-12-07
sources: [src-dynamo-architecture]
related: ["[[llm-inference]]", "[[inference-routing]]", "[[disaggregated-serving]]", "[[kv-cache-offload]]", "[[model-serving-operator]]", "[[ai-gateway]]", "[[sglang]]", "[[vllm]]", "[[llm-serving-performance]]", "[[llm-serving-reliability]]", "[[llm-inference-serving-project-map]]", "[[llm-serving-engine-selection-map]]", "[[dynamo-inference-request-flow]]"]
---

# Dynamo

NVIDIA Dynamo 是 engine 上方可模块化采用的分布式 serving runtime，协调请求路由、worker 发现、P/D、KV transfer 与容量控制；模型前向和本地 KV 仍由 vLLM、SGLang 等 backend engine 负责。

## 当前核验（2026-12-07）

GitHub 最新稳定版为 v1.7.1，发布于 2026-12-04（GitHub API UTC 日期）。发布矩阵沿用 v1.7.0 的 backend pins。vLLM `v0.33.0` 和 Frontend 使用 NIXL `v1.5.0`，SGLang `v0.5.23` 与 TensorRT-LLM `v1.4.0rc2` 使用 NIXL `v1.5.2`，UCX 为 `v1.22.0`。vLLM/SGLang 镜像为 CUDA 13.0，TensorRT-LLM 为 CUDA 13.1。安装时锁定 Dynamo release 的成套镜像，并按对应 CUDA 版本核验驱动。见 [v1.7.1 依赖矩阵](https://github.com/ai-dynamo/dynamo/releases/tag/v1.7.1#key-dependencies)与 [v1.7.1 兼容性](https://docs.nvidia.com/dynamo/v1.7.1/reference/compatibility)。

vLLM 与 SGLang 的 Aggregated 和 P/D 均有 v1.7.1 文档路径。SGLang 的 P/D remote prefill 阶段不支持取消，LoRA 为实验能力，与 P/D 的组合尚无端到端验证。替换自建 SGLang 镜像时还需确认多模态哈希的转发，缺少补丁会回退到文本前缀路由。能力判断以稳定版兼容矩阵和 backend 指南为准，dev 页适合跟踪后续变化。见 [v1.7.1 兼容性](https://docs.nvidia.com/dynamo/v1.7.1/reference/compatibility)、[SGLang v1.7.1 能力组合](https://docs.nvidia.com/dynamo/v1.7.1/knowledge-base/modular-components/backends/sg-lang/overview#feature-interactions)与 [dev 兼容性](https://docs.nvidia.com/dynamo/dev/reference/compatibility)。

## 架构与状态边界

| 路径 | 主要职责 |
|---|---|
| Request plane | Frontend / Router 接收与协调请求，backend workers 执行；P/D 模式传递阶段结果与 transfer metadata |
| Discovery / event plane | 发现 worker，传播 KV events 和运行信号，支持路由与观测 |
| Control connections | Planner 根据指标更新期望 worker 数；Kubernetes Operator 负责收敛资源和生命周期 |
| KV 数据路径 | engine 维护本地 KV，所选 connector / transport 协调实际跨 worker 传输 |

请求、事件、发现与控制连接分别配置。Kubernetes 上由 Operator 配置原生发现，通过 `DynamoWorkerMetadata` 和 `EndpointSlice` 传播 worker；Frontend/Router 消费发现与 KV 事件执行选点，engine 和 connector 处理 KV 数据。见 [v1.7.1 架构文档](https://docs.nvidia.com/dynamo/v1.7.1/knowledge-base/concepts/architecture)。

[[disaggregated-serving]] 的 prefill/decode 是服务角色；backend 内部 TP/PP/EP/DP 是执行并行方式。选择角色池规模与选择单个 worker 内的并行拓扑是不同决策，最终都需用 [[llm-serving-performance]] 的目标负载验证。

## KVBM 迁移边界

> [!warning] Conflict
> KVBM 自 v1.5.0 起弃用。v1.7.0 停止构建和交付 KVBM wheel、crates 和旧 vLLM 部署示例，当时仍为维护者保留源码和 `--connector kvbm`。v1.7.1 的弃用页把源码与兼容入口的完整删除列在 v1.8.0 Upcoming。见 [v1.7.0 发布说明](https://github.com/ai-dynamo/dynamo/releases/tag/v1.7.0#deprecated-and-removed)与 [v1.7.1 弃用记录](https://docs.nvidia.com/dynamo/v1.7.1/reference/releases/deprecations)。

host/disk 分层 offload 迁向 engine-native connector 或目标版本支持的 LMCache/FlexKV。已有 LMCache/FlexKV 的 P/D 部署应把 prefill worker 的 connector module 改为 `dynamo.vllm.pd_connector`，分别验证 offload 和 NIXL handoff。KV Cache Runner（KVCR）的范围是跨节点共享。迁移时检查旧 `DynamoConnector` 和 `DYN_KVBM_*` 设置，回放冷缓存、跨角色传输与回滚。由 v1.5.x 升级时，Kubernetes Operator 按相邻 minor 经 v1.6.x 再进入 v1.7.x。见 [[kv-cache-offload]]、[v1.7.1 offload 指南](https://docs.nvidia.com/dynamo/v1.7.1/knowledge-base/modular-components/backends/v-llm/kv-cache-offloading)、[v1.7.0 connector 迁移说明](https://github.com/ai-dynamo/dynamo/releases/tag/v1.7.0#deprecated-and-removed)与 [v1.7.1 升级说明](https://docs.nvidia.com/dynamo/v1.7.1/reference/releases/deprecations)。

## Planner 扩缩路径

Frontend 和 worker 提供信号；Planner 更新角色池的期望 worker 数，由 Dynamo Operator 收敛，连接 S3 的模型就绪与发现传播。默认 `optimization_target: throughput` 按队列和 KV 使用率阈值扩缩。`sla` 才使用 TTFT/ITL 目标和性能模型，需准备 profiling 数据或等待实时指标预热；在 `sla` 下叠加负载驱动时，核验各角色的 ForwardPassMetrics 和 KV 容量元数据。见 [v1.7.1 Planner 配置](https://docs.nvidia.com/dynamo/v1.7.1/reference/components/planner-configuration)与 [v1.7.1 Planner 指南](https://docs.nvidia.com/dynamo/v1.7.1/knowledge-base/modular-components/planner/overview)。

先用 `advisory: true` 对照建议副本数、实时流量和 SLO，再启用写入并约束角色最小副本与 GPU 预算。官方调优指南提示 Planner 缩容可能终止在飞 prefill，并影响等待 KV handoff 的 decode，应测试缩容时的在飞流量。对同一副本目标只交给一个扩缩写入者。见 [[llm-inference-serving-project-map#S3 · 扩缩与就绪传播时序|S3 扩缩与就绪传播]] 与 [v1.7.1 Planner 调优指南](https://docs.nvidia.com/dynamo/v1.7.1/kubernetes/auto-deployment/dynamo-planner)。

## 适用与采用成本

- 适合：需要跨 worker 请求协调、KV-aware routing、P/D 角色池与 Planner 容量闭环，且能承担 engine/connector/runtime 版本管理的团队。
- 不适合：只有单模型单实例推理，或只需标准模型生命周期而没有分布式 runtime 需求。前者直接使用 engine 更简，后者可比较 [[kserve]] / [[ome]]。
- 下一步核验：锁定 backend pins、GPU/互联和部署模式，检查传输、路由事件、readiness 与取消/故障恢复路径；KVBM 用户还需单独验证 offload 迁移。可靠性检查入口见 [[llm-serving-reliability]]。

## 与同类及模块地图的关系

[[src-dynamo-architecture]] 保留较早的架构资料。[[dynamo-inference-request-flow]] 按 2026-10-11 固定的 commit 描绘 vLLM/SGLang 的 Aggregated 与 P/D 请求流，并区分 request/event/discovery、KV-aware selection 和 NIXL 数据传输。采用 v1.7.1 时使用本页的依赖矩阵与迁移说明。

[[llm-d]] 更围绕 Kubernetes Proxy/EPP、InferencePool 和 Model Server 组合；[[gateway-api-inference-extension]] 提供入口选点契约；[[kserve]] / [[ome]] 聚焦模型服务生命周期。它们和 Dynamo 可能组合，采用前要明确哪些组件拥有路由、KV transfer 和扩缩写入权。

Dynamo 在 M4 位于分布式 runtime 层，并提供可选控制组件。职责见 [[llm-inference-serving-project-map]]，组合与运维成本见 [[llm-serving-engine-selection-map]]。
