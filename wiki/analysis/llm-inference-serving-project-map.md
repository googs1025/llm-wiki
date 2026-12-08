---
title: LLM Inference / Serving 项目地图
tags: [llm-inference, llm-serving, kv-cache, project-map, ai-infra]
date: 2026-12-07
sources: [src-dynamo-architecture, src-sglang-architecture, src-skypilot-architecture, src-k8s-gpu-device-plugins-stars, src-llm-d-architecture, src-llm-d-router-architecture, src-llm-d-kv-cache-architecture, src-llm-d-batch-gateway-architecture, src-llm-d-benchmark-architecture, src-llm-d-workload-variant-autoscaler-architecture, src-llm-d-inference-sim-architecture, src-vllm-architecture, src-aibrix-architecture, src-k8s-serving-stack-comparison]
related: ["[[dynamo]]", "[[vllm]]", "[[sglang]]", "[[llm-d]]", "[[llm-d-router]]", "[[llm-d-kv-cache]]", "[[llm-d-batch-gateway]]", "[[llm-d-benchmark]]", "[[llm-d-workload-variant-autoscaler]]", "[[llm-d-inference-sim]]", "[[batch-inference]]", "[[llm-inference]]", "[[paged-attention]]", "[[radix-attention]]", "[[disaggregated-serving]]", "[[kv-cache-offload]]", "[[kubernetes]]", "[[llm-d-kubernetes-sigs-candidate-map]]", "[[aibrix]]", "[[inference-routing]]", "[[model-serving-operator]]", "[[continuous-batching]]", "[[llm-serving-performance]]", "[[llm-serving-reliability]]", "[[llm-serving-engine-selection-map]]"]
---

# LLM Inference / Serving 项目地图

本页回答“谁拥有哪一层职责，以及控制面如何把容量变成可接流量的 endpoint”。[[vllm]] / [[sglang]] 是执行引擎，[[dynamo]] 组织分布式 runtime，[[llm-d]] / [[aibrix]] 提供范围不同的 serving 与控制能力；这些层不能当成同类替代品。组合选择见 [[llm-serving-engine-selection-map]]。

请求执行的统一入口是 [[llm-inference]]，P/D 与 KV 交接见 [[disaggregated-serving]]，选点与异步信号见 [[inference-routing]]。本页只展开 Kubernetes 控制面及就绪传播，避免重复维护请求/KV 流程图。

从延迟 SLO 反推引擎、路由与 P/D 选型，见 [[llm-serving-slo-research]]。请求交接的观测点见 [[llm-inference-request-lifecycle#P/D 交接时序|P/D 交接时序]]。多模态编码分离与工程验证见 [[llm-serving-epd-disaggregation]]。

## 上游核验记录

llm-d 与 Dynamo 于 2026-12-07 复核。vLLM、SGLang 和 AIBrix 各行保留 2026-10-03 的核验记录。发布日期采用 GitHub API 的 UTC 日期。部署使用目标 release 的镜像、tag 配置和版本化文档。frontmatter 所列 Source 页面保存原分析时点的实现和配置。

| 项目 | 核验版本与日期 | 当前观察及直接官方证据 | 使用边界 |
|------|----------------|--------------------------|----------|
| [[vllm]] | [v0.30.0](https://github.com/vllm-project/vllm/releases/tag/v0.30.0)，2026-09-22 发布；latest docs checked 2026-10-03 | [V1 进程架构](https://docs.vllm.ai/en/latest/design/arch_overview/#v1-process-architecture)区分 API Server、Engine Core、GPU Workers 与条件启用的 DP Coordinator | scheduler、local KV 与模型执行属于 engine；进程数及 connector 支持按部署版本核验 |
| [[sglang]] | [v0.5.21](https://github.com/sgl-project/sglang/releases/tag/v0.5.21)，2026-10-02 发布 | 固定 tag 中存在 [Scheduler](https://github.com/sgl-project/sglang/blob/v0.5.21/python/sglang/srt/managers/scheduler.py)、[ModelRunner](https://github.com/sgl-project/sglang/blob/v0.5.21/python/sglang/srt/model_executor/model_runner.py)、[RadixCache](https://github.com/sgl-project/sglang/blob/v0.5.21/python/sglang/srt/mem_cache/radix_cache.py)；[同 tag P/D 指南](https://github.com/sgl-project/sglang/blob/v0.5.21/docs/docs/advanced_features/pd_disaggregation.mdx)描述 Mooncake/NIXL 集成 | runtime 结构与 P/D backend 按版本和硬件限定，不等于全部特性可任意组合 |
| [[dynamo]] | 2026-12-04 发布，[v1.7.1](https://github.com/ai-dynamo/dynamo/releases/tag/v1.7.1) | Planner 决策，Operator 收敛 worker 数，Kubernetes 通过 `DynamoWorkerMetadata` 与 `EndpointSlice` 发现，[v1.7.1 架构](https://docs.nvidia.com/dynamo/v1.7.1/knowledge-base/concepts/architecture) | 锁定 vLLM `v0.33.0`、SGLang `v0.5.23` 或 TensorRT-LLM `v1.4.0rc2` 所对应镜像与 NIXL 版本，[v1.7.1 兼容矩阵](https://docs.nvidia.com/dynamo/v1.7.1/reference/compatibility) |
| [[llm-d]] | 2026-12-07 发布，[v1.1.0](https://github.com/llm-d/llm-d/releases/tag/v1.1.0)；公开页标 [v1.0 latest](https://llm-d.ai/docs/architecture) | Proxy/EPP、InferencePool、Model Server；EPP metrics → Prometheus → KEDA → HPA，[v1.1.0 扩缩指南](https://github.com/llm-d/llm-d/blob/v1.1.0/guides/workload-autoscaling/README.md) | vLLM `v0.34.0` 与 SGLang `v0.5.23` 是标准镜像，硬件 overlay 另核对，[release 测试矩阵](https://github.com/llm-d/llm-d/blob/v1.1.0/release/README.md#release-testing) |
| [[aibrix]] | [v0.7.0](https://github.com/vllm-project/aibrix/releases/tag/v0.7.0)，2026-06-18 发布 | release 明确多引擎、KV-centric P/D、Batch API 和 HA Gateway；Console、Batch API、Resource Manager/Cloud GPU 仍有 preview 提示 | 按组件与目标引擎版本判断成熟度，不能把 production 表述当成所有 API 稳定承诺 |

> [!warning] Conflict
> [[src-llm-d-workload-variant-autoscaler-architecture]] 与 [[llm-d-workload-variant-autoscaler]] 保存 WVA 历史设计。v0.10.0 废弃其指南并更名仓库，v1.1.0 清理 WVA 引用。迁移时按目标工作负载选 KEDA/HPA 指标，确认旧控制器已交接目标副本数。见 [v0.10.0 发布说明](https://github.com/llm-d/llm-d/releases/tag/v0.10.0)与 [v1.1.0 扩缩指南](https://github.com/llm-d/llm-d/blob/v1.1.0/guides/workload-autoscaling/README.md)。

## 一句话分层

| 层 | 核心职责 | 对应项目或阅读入口 |
|----|----------|----------------------|
| 推理引擎 | token 调度、模型执行、local KV、设备/节点内外并行 | [[vllm]]、[[sglang]]；执行基础见 [[continuous-batching]]、[[paged-attention]]、[[radix-attention]] |
| 分布式 serving runtime | worker discovery、请求协调、P/D 组织、KV transfer 集成 | [[dynamo]]，并对照 engine-native 集成 |
| 请求路由与 serving 控制 | endpoint picking、入口策略、扩缩和部署生命周期的明确子集 | [[llm-d]]、[[aibrix]]、Dynamo 的可选控制组件；见 [[inference-routing]]、[[model-serving-operator]] |
| 异步任务与实验工具 | job/file/queue/output、benchmark、故障模拟 | [[batch-inference]]、[[llm-d-batch-gateway]]、[[llm-d-benchmark]]、[[llm-d-inference-sim]] |
| 资源与设备基础设施 | 集群位置、GPU 分配、拓扑、健康和容量 | [[src-skypilot-architecture|SkyPilot]]、[[k8s-gpu-device-stack]]、[[kubernetes]] |

## A4 · Kubernetes Serving 控制面

```mermaid
%%{init: {"flowchart":{"nodeSpacing":16,"rankSpacing":30,"diagramPadding":8}}}%%
flowchart TB
    Intent["配置与扩缩策略"]
    Signal["队列与外部指标"]
    Decide["HPA 或平台 Planner"]
    Target["/scale 或角色池目标"]
    Controller["Controller / Operator"]
    Worker["Pod 启动 · 模型加载 · Warmup"]
    Ready{"模型 Ready？"}
    Discovery["更新可路由端点"]
    Hold["等待或报错"]
    Intent --> Decide
    Signal --> Decide
    Decide -->|写入| Target
    Target -->|观察并收敛| Controller
    Controller --> Worker --> Ready
    Ready -->|是| Discovery
    Ready -->|否| Hold
```

图中箭头表示容量收敛的先后关系。使用 KEDA 的部署可通过它向 HPA 提供外部指标。端点进入选点集合后的请求转发与 KV 事件见 [[inference-routing]]。假设 readiness 检查覆盖模型可服务状态，endpoint 发现再把该状态传播给选点方。HPA 根据指标计算副本目标并写入 workload 的 `/scale`；workload controllers 再收敛 Pods。平台 Planner 也可写自己的角色池目标，由 Operator 转换并执行。图中是候选控制路径，每个目标只应有一个扩缩写入者。

Dynamo Planner 更新期望 worker 数，由 Operator 收敛。llm-d 的 KEDA/HPA 组合更新 Kubernetes 扩缩目标。AIBrix 通过 Gateway/controller/runtime 接口管理各自的对象。InferencePool/HTTPRoute 是配置与发现契约，Proxy/Frontend 承接连接，EPP 返回选点结果。控制权、信号时效及故障边界见 [[model-serving-operator]] 与 [[inference-routing]]。上游入口见 [Dynamo v1.7.1 控制连接](https://docs.nvidia.com/dynamo/v1.7.1/knowledge-base/concepts/architecture#control-connections)、[llm-d v1.1.0 扩缩指南](https://github.com/llm-d/llm-d/blob/v1.1.0/guides/workload-autoscaling/README.md)与 [AIBrix 组件说明](https://aibrix.readthedocs.io/latest/getting_started/overview.html)。

## S3 · 扩缩与就绪传播时序

```mermaid
%%{init: {"sequence":{"actorMargin":20,"messageMargin":28,"diagramMarginX":8,"width":78,"mirrorActors":false}}}%%
sequenceDiagram
    participant D as 决策方
    participant C as 控制器
    participant W as Worker
    participant R as Router
    Note over D: 指标触发扩容
    D-->>C: 写入容量目标
    C-->>W: 收敛 Pod
    W->>W: 加载模型并 Warmup
    Note over R: 旧容量接流量
    alt Ready
        W-->>R: 发现面传播就绪
        R->>W: 新请求可送达
    else 未就绪或失败
        W-->>C: 返回 NotReady
        C-->>D: 反馈容量缺口
        Note over R: 有界排队或拒绝
    end
```

图中虚线表示异步交接。容量目标先写入平台或 Kubernetes 对象，再由控制器观察并收敛。就绪状态经 EndpointSlice 或平台 registry 传播给 Router。假设所选 autoscaler、部署控制器和 discovery 能形成反馈闭环；GPU 容量不足、镜像拉取失败还可能让 Pod 在加载模型前停滞，同样不能计入可服务容量。

HPA 计算 desired replicas 并更新目标 workload 的 `/scale`，Operator 与 Deployment 等 workload controllers 收敛 Pod。Dynamo Planner 更新自己的角色池目标，由 Operator 执行。llm-d 的 KEDA Prometheus scaler 读取 EPP 在途量等信号，KEDA 管理 HPA 并提供外部指标，HPA 执行副本决策。图中聚焦非零副本扩容，KEDA 的零副本激活需按目标配置验证。见 [Kubernetes HPA](https://kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/)、[KEDA 概念](https://keda.sh/docs/2.18/concepts/)与 [llm-d v1.1.0 KEDA/EPP 指南](https://github.com/llm-d/llm-d/blob/v1.1.0/guides/workload-autoscaling/keda-epp/README.md)。

不要从图中推断期望副本增加即等于可用容量增加，或 Ready 保证后续每次请求成功。采样窗口、决策周期、GPU provisioning、镜像/权重下载、warmup 和发现传播均进入 scale-up lag；有界队列、admission/load shedding 必须显式配置。缩容需停止新选点、排空在飞请求，再终止 worker，不能简单反转扩容箭头。容量与 goodput 见 [[llm-serving-performance]]，重试、取消和 draining 见 [[llm-serving-reliability]]。readiness/EndpointSlice 语义见 [Kubernetes Pod 生命周期](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/#pod-termination)。

## 横向对比

按主要层比较职责；“拥有请求路径”指直接参与请求执行或选点，“local KV”指引擎内布局、分配和有效性，区别于外部 index/transfer/storage。成熟度列记录可核验版本与限制，不是性能或生产质量排名。

| 项目 | Primary layer | Owns request path? | Owns local KV? | P/D role | Control-plane role | Maturity / evidence date | Best fit | Avoid-if | Next verification |
|------|---------------|--------------------|----------------|----------|--------------------|--------------------------|----------|----------|-------------------|
| [[vllm]] | Engine | 是，API/engine execution | 是，KV blocks 与 scheduler | engine 角色与 connector | 实例执行协调，不包办 fleet | v0.30.0 + V1 latest docs，2026-10-03 | 建立目标模型/硬件的可测基线 | 目标模型或硬件不支持关键要求 | 模型质量、batching、CPU 配额、TTFT/ITL、connector |
| [[sglang]] | Engine/runtime | 是，服务进程与执行 | 是，RadixCache/KV pools | 版本限定的 Mooncake/NIXL 等集成 | 实例/并行组协调 | v0.5.21 tag，2026-10-03 | 前缀复用或执行特性匹配负载 | 目标特性组合尚无硬件验证 | prefix 分布、特性共存、P/D timeout/cancel |
| [[dynamo]] | Distributed runtime | 是，Frontend/Router/worker 协作 | 底层 engine 拥有，外围索引/传输按组件 | 组织 aggregated 或分离 worker pools | Planner 决策、Operator 收敛等可选模块 | release 和文档 v1.7.1，2026-12-07 | 多节点协调有实测收益 | 普通副本达标，或网络/KV 成本抵消收益 | 高采用成本，核对 backend pins、transport、故障与 goodput |
| [[llm-d]] | K8s routing/serving stack | 是，Proxy + EPP，engine 执行 | 否，engine 拥有，生态提供索引/offload | 路由与 sidecar 协调，依 engine 契约 | InferencePool 发现与 EPP metrics，扩缩配 KEDA/HPA | release 和配置 v1.1.0，2026-12-07 | 需要 inference-aware endpoint picking | 普通 LB 达标或不能运维 Gateway/EPP | 中到高成本，验证 Gateway/GAIE、组件矩阵、WVA 迁移与信号时效 |
| [[aibrix]] | Serving/control plane | 是，Gateway plugins 与 PD 路由 | engine 拥有，外围 KV substrate/connector 集成 | 多引擎路由与角色编排 | controllers、autoscaling、model/adapter lifecycle | v0.7.0，2026-10-03，部分模块 preview | 多项明确的 fleet 运维需求 | 控制器重叠或 preview API 不能接受 | 按组件计成本，验证引擎适配、CRD 升级、HA 状态与 replica 所有权 |
| [[src-skypilot-architecture|SkyPilot]] | 资源控制面 | 资源选择不逐请求执行，Serve 子系统另计 | 否 | 部署/供给底层 worker | 云/K8s/Slurm 资源与任务生命周期 | [README](https://github.com/skypilot-org/skypilot)，checked 2026-10-03，内部细节取旧 Source | 跨集群资源位置与容量选择 | 单集群已满足资源管理需求 | 云凭据/配额、启动时延、恢复与现有 scheduler 分工 |
| [[k8s-gpu-device-stack]] | 设备基础设施 | 否 | 否 | 提供设备、网络与拓扑约束 | GPU 分配、驱动、健康、观测 | [Kubernetes GPU 指南](https://kubernetes.io/docs/tasks/manage-gpus/scheduling-gpus/)，checked 2026-10-03 | 上述项目的 GPU 运行底座 | 试图用设备插件解决 token 调度或缓存路由 | 驱动/镜像、隔离、NUMA/NVLink/RDMA、健康与真实可分配容量 |

## 架构交叉矩阵

| 共同设计问题 | 分工与接口 | 深入阅读 |
|--------------|------------|----------|
| KV 复用 | engine 验证身份/布局，routing 使用 locality signal，transfer/offload 处理搬运与存储 | [[paged-attention]]、[[radix-attention]]、[[kv-cache-offload]] |
| 请求与 GPU 工作组织 | endpoint 选点和 engine 内 batch 调度独立，通过队列与缓存状态相互影响 | [[inference-routing]]、[[continuous-batching]] |
| P/D 池与容量 | engine connector、网络和角色池编排共同定义可用组合 | [[disaggregated-serving]] |
| 多 variant allocation | 历史 WVA 的成本/容量思想仍可研究，采用要核验废弃状态 | [[llm-d-workload-variant-autoscaler]] |
| Batch / benchmark / simulator | 异步任务、可复现实验和无 GPU 控制面测试各有边界 | [[llm-d-batch-gateway]]、[[llm-d-benchmark]]、[[llm-d-inference-sim]] |

## 核心设计轴

1. **KV 所有权与身份**：引擎决定 local KV 是否有效，外部索引给出可能命中的线索。跨 worker/存储层复用还需模型版本、token 前缀、布局和失效契约，见 [[kv-cache-offload]]。
2. **执行与编排边界**：引擎可跨设备/节点并行；runtime 处理实例间请求协作；Kubernetes 控制器收敛期望状态与容量。跨节点并行本身不意味着必须引入 Dynamo，见 [[llm-inference]]。
3. **P/D 资源形态**：角色比例、拓扑、KV transfer 与独立扩缩需共同决定。不能从“prefill 计算密集、decode 访存敏感”的概括直接得出部署答案，见 [[disaggregated-serving]]。
4. **复用与排队权衡**：热 prefix worker 可能过载；cache-hit 高不保证 TTFT/ITL 达标。路由信号要有时效，评估最终达标的请求量，见 [[inference-routing]]、[[llm-serving-performance]]。
5. **设备与容量约束**：GPU sharing、拓扑、权重和 KV 占用改变可分配容量；request autoscaling、Pod 调度与节点供给有不同周期，见 [[k8s-gpu-device-stack]]。

## 项目工程剖面

### [[vllm]]：可测量的执行基线

V1 的 API/Engine Core/GPU worker 分工要求部署同时为 tokenization/调度保留 CPU。工程研究入口是 scheduler token budget、local KV block 管理及模型/attention backend 支持；旧版代码剖面见 [[src-vllm-architecture]]，当前进程边界见 [V1 文档](https://docs.vllm.ai/en/latest/design/arch_overview/#v1-process-architecture)。采用成本集中于镜像、权重、并行和特性组合，模型支持列表不能承诺目标 SLO。

### [[sglang]]：执行路径与前缀复用

当前 Scheduler、ModelRunner、RadixCache 源码见核验表；[[src-sglang-architecture]] 保存早期 HTTP/TokenizerManager/Scheduler/DetokenizerManager 与 forward mode 剖面。prefix reuse、chunking、speculative decoding 和 P/D 应组合验证，避免外推单项优化收益。[v0.5.21 P/D 指南](https://github.com/sgl-project/sglang/blob/v0.5.21/docs/docs/advanced_features/pd_disaggregation.mdx)限定 backend、安装与拓扑配置。

### [[dynamo]]：模块化分布式协作

工程重点是 worker membership、信号延迟、KV transfer 和容量写入权。v1.7.1 的 Planner 默认按队列与 KV 使用率阈值扩缩，按 TTFT/ITL 控制需选 `sla` 并准备性能模型。接入前以 advisory 模式观察建议副本数，测试缩容时在飞 prefill 与等待 KV 的 decode，再交接角色池写入权。见 [[dynamo]] 与 [v1.7.1 Planner 调优指南](https://docs.nvidia.com/dynamo/v1.7.1/kubernetes/auto-deployment/dynamo-planner)。

v1.7 起停止随发行版交付 KVBM。host/disk 分层走 engine-native offload 或经核验的 LMCache/FlexKV，跨节点共享单独评估 KVCR。[[src-dynamo-architecture]] 保存原架构快照，迁移版本和 connector 检查见 [[dynamo]] 与 [[kv-cache-offload]]。见 [v1.7.0 迁移记录](https://github.com/ai-dynamo/dynamo/releases/tag/v1.7.0#deprecated-and-removed)。

### [[llm-d]]：Gateway/EPP 与 Kubernetes serving 组合

Proxy 负责连接与流，EPP 选 endpoint，InferencePool 表达后端集合，Model Server 执行。v1.1.0 部署需对齐镜像、chart、CRD 与插件配置。Router 内的 KV indexer 用 engine 事件维护选点元数据，offload 由 engine connector 实现。WVA 迁移需检查 EPP 指标与 KEDA/HPA 目标，P/D 还需检查角色各自的扩缩配置。早期仓库划分见 [[src-llm-d-architecture]]、[[src-llm-d-router-architecture]] 与 [[src-llm-d-kv-cache-architecture]]。配置入口见 [[llm-d]] 与 [v1.1.0 发布说明](https://github.com/llm-d/llm-d/releases/tag/v1.1.0)。

### [[aibrix]]：多引擎 fleet 的组合式运维

[v0.7.0 release](https://github.com/vllm-project/aibrix/releases/tag/v0.7.0)让比较范围覆盖多引擎、P/D、Batch 与 HA Gateway，但组件成熟度并不一致。按需采用 Gateway、controller、AI Runtime 或 KV 能力，并明确 adapter 生命周期、状态恢复及副本写入权。旧剖面见 [[src-aibrix-architecture]]，serving API 边界比较见 [[src-k8s-serving-stack-comparison]]。

### 基础设施参照：资源位置与设备能力

[[src-skypilot-architecture|SkyPilot]] 的当前 [README](https://github.com/skypilot-org/skypilot)描述统一 Kubernetes、Slurm 与云资源入口；Source 中 Task/Dag/Resources、Optimizer 等细节属于原分析版本。[[src-k8s-gpu-device-plugins-stars]] 和 [[k8s-gpu-device-stack]] 组织 device plugin、GPU Operator、DRA/CDI、sharing 与 observability 的阅读路径；具体驱动/API 兼容性需独立核验，资源与设备层均不能替代 token 执行。

## 核心难点

- **吞吐与延迟**：[[continuous-batching]]、chunked prefill、speculative decoding 都改变资源和队列行为；按固定 workload 下满足 TTFT/ITL 的 goodput 与成本评价，见 [[llm-serving-performance]]。
- **缓存与排队**：locality 收益要减去热点排队、事件延迟与迁移成本。KV index 过期和 KV 数据损坏是不同故障，不能用同一 fallback 解释。
- **分离后的状态转移**：handoff、采样/约束解码状态、取消和已输出 token 的重试边界由 backend 契约决定，见 [[disaggregated-serving]]、[[llm-serving-reliability]]。
- **Offload 是缓存系统**：介质、evict/promote、身份去重、并发加载和重新 prefill 的机会成本共同决定收益，见 [[kv-cache-offload]]。
- **容量到达的时差**：决策、GPU provisioning、模型加载、readiness、endpoint discovery 各自可延迟或失败，扩容期间仍需入口保护。
- **跨层观测**：关联 TTFT/ITL、queue/token backlog、KV hit/transfer、GPU/显存、controller 决策和 provider capacity error，不能只看 HTTP 平均延迟。

## 选型与下一步验证

组合、avoid-if 与迁移成本见 [[llm-serving-engine-selection-map]]。本页没有同模型、同硬件、同 SLO 的跨项目实测，因此只给职责和验证顺序，不给性能排名。

1. 用 [[llm-d-benchmark]]、[[inference-perf]] 和 [[llm-d-inference-sim]] 统一 workload 与故障场景，分别测基线、路由和扩缩收益。
2. 按 release 核验 EPP/KEDA/HPA 路径及 WVA 迁移，建立与历史 Source 的配置差异清单。
3. 结合 [[kueue]]、[[karpenter]]、[[lws]]、[[jobset]] 测量 GPU 不足、模型冷启动和 worker group readiness 时间线。
4. 对 Gateway/EPP、P/D worker、KV 通道做故障注入，记录流式输出前后的取消、重试、超时和 draining 语义。

尚需补齐 engine/connector KV 身份与布局兼容矩阵、在飞请求恢复边界、GPU sharing/拓扑对 goodput 的影响。更多候选见 [[llm-d-kubernetes-sigs-candidate-map]]。
