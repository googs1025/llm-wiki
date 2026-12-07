---
title: Kubernetes HPA Autoscaling Design
tags: [analysis, kubernetes, kep, sig-autoscaling, hpa, metrics, autoscaling, design-deep-dive]
date: 2026-12-07
sources: [src-kubernetes-keps-design-tracking.md, /Users/zhenyu.jiang/enhancements/keps/sig-autoscaling/4951-configurable-hpa-tolerance/README.md, /Users/zhenyu.jiang/enhancements/keps/sig-autoscaling/2021-scale-from-zero/README.md, /Users/zhenyu.jiang/enhancements/keps/sig-autoscaling/5679-external-metric-fallback/README.md, /Users/zhenyu.jiang/enhancements/keps/sig-autoscaling/1610-container-resource-autoscaling/README.md, /Users/zhenyu.jiang/enhancements/keps/sig-autoscaling/5325-hpa-pod-selection-accuracy/README.md, /Users/zhenyu.jiang/enhancements/keps/sig-autoscaling/5030-attach-limit-autoscaler/README.md]
related: ["[[kubernetes]]", "[[kubernetes-keps-design-tracking]]", "[[kubernetes-keps-implementation-matrix]]", "[[metrics-server]]", "[[prometheus-adapter]]", "[[karpenter]]", "[[kubernetes-workload-automation]]", "[[llm-d]]", "[[llm-d-inference-request-flow]]", "[[llm-d-workload-variant-autoscaler]]"]
---

# Kubernetes HPA Autoscaling Design

本页梳理 HPA tolerance、container resource metrics、Pod 选择、从零扩容、外部指标兜底，以及 Cluster Autoscaler 的 CSI 挂载上限。两个案例沿指标、`/scale`、Pod 就绪与流量入口追踪一次扩容。更多提案见 [[kubernetes-keps-implementation-matrix]]。

## 一句话定位

这组 KEP 的共同目标是让 HPA 从“基于粗粒度全局参数和 selector 的普通副本数调节器”，变成更可解释、更可靠、更适合高成本 workload 的 autoscaling 控制面。

## HPA 的设计问题

HPA 的核心公式是根据当前指标与目标指标的 ratio 推导 desired replicas。问题在生产里通常不在公式本身，而在这些边界：

- 10% 全局 tolerance 对小 workload 和大 workload 都不合适。
- Pod selector 可能选中同 label 但不属于目标 workload 的 Pod。
- sidecar-heavy workload 中，Pod 总资源指标会稀释真正主容器的信号。
- 外部指标不可用时，HPA 缺少保守 fallback。
- `replicas: 0` 既可能表示用户手动暂停，也可能表示自动 scale-to-zero，语义混乱。
- Cluster Autoscaler 需要理解 scheduler 之外的容量约束，例如 CSI attach limit。

## Configurable HPA Tolerance

`4951-configurable-hpa-tolerance` 给 `HPAScalingRules` 增加 `tolerance` 字段。它的设计非常小，但影响很大：

```text
HPA
  spec.behavior.scaleUp.tolerance
  spec.behavior.scaleDown.tolerance
```

过去 tolerance 是 kube-controller-manager 的全局参数，默认 10%。这意味着：

- 100 个副本的 workload，7% 负载上涨不会扩到 107。
- GPU/LLM serving workload 的每个副本很贵，scale-down tolerance 又不能太激进。
- scale-up 和 scale-down 通常应该有不同策略。

新字段让 workload owner 可以对单个 HPA 配置 scale-up 和 scale-down 的容忍区间。字段缺省时沿用全局默认值。该能力在 Kubernetes v1.35 进入 Beta 并默认开启，v1.37 成为 GA。 [HPA tolerance 文档](https://kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/#tolerance)

设计取舍：它没有改变 HPA 算法，只是把一个已有参数从 cluster-wide 下放到 workload-level。这种 KEP 风险小、收益明确。

## Container Resource Autoscaling

`1610-container-resource-autoscaling` 解决的是 sidecar 干扰。传统 resource metrics 以 Pod 为单位聚合，适合“Pod 中只有一个主要业务容器”的假设。但现在常见 Pod 包含：

- service mesh sidecar
- logging/metrics sidecar
- model warmup sidecar
- proxy 或 adapter sidecar

如果 HPA 读 Pod 总 CPU/memory，主容器压力会被 sidecar 稀释，或者 sidecar 抖动会误导扩缩容。

`ContainerResource` 让 HPA 只用指定容器的 CPU 或内存作为扩缩容信号，Kubernetes v1.30 起为 GA。 [Container resource metrics 文档](https://kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/#container-resource-metrics)

## Pod Selection Accuracy

`5325-hpa-pod-selection-accuracy` 的问题更隐蔽：HPA 通常先用 target workload 的 label selector 找 Pod。但 label 不等于 ownership。不同 controller、canary、历史 Pod 或同 label workload 都可能被选中。

KEP 提议增加 `SelectionStrategy`。截至 v1.37.3，发布版 HPA API 仍按目标的 selector 选 Pod。 [KEP 5325](https://github.com/kubernetes/enhancements/tree/master/keps/sig-autoscaling/5325-hpa-pod-selection-accuracy) · [v1.37.3 HPA API](https://github.com/kubernetes/kubernetes/blob/v1.37.3/staging/src/k8s.io/api/autoscaling/v2/types.go)

| 策略 | 含义 |
|---|---|
| `LabelSelector` | 当前行为，只按 label selector。 |
| `OwnerReference` | 先按 label selector，再沿 owner reference 过滤，只保留目标 workload 拥有的 Pod。 |

`OwnerReference` 需要 controller 做额外 API 查询，因此设计里包含 cache、TTL、fallback 行为。如果 ownership 检查失败，系统回退到默认 selector 行为，避免因为 RBAC 或 API 错误导致 autoscaling 完全失效。

这条 KEP 的本质是：HPA 的准确性依赖“指标分母是否正确”。如果 Pod 集合错了，再精细的 metrics 和算法都没用。

## Scale From Zero

`2021-scale-from-zero` 让原生 HPA 基于 Object 或 External 指标从 0 副本启动。CPU 和内存指标需要有运行中的 Pod。该能力在 v1.36 仍为 Alpha 且默认关闭，v1.37 进入 Beta 并默认开启。 [v1.36 Feature Gates](https://v1-36.docs.kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/) · [v1.37 从零扩容文档](https://kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/#scaling-to-and-from-zero)

关键设计点：

- 允许 `minReplicas: 0`。
- 引入 HPA status condition 表达 `ScaledToZero`。
- 当 HPA 自己把 workload 从 1 缩到 0 时记录条件。
- 当 Object 或 External 指标表明需要恢复时，从 0 扩到正副本数并更新条件。

为什么需要 condition？因为在 Kubernetes 里 `replicas: 0` 也可能是用户手动暂停 workload。如果 HPA 看到 0 就自动拉起，会破坏用户意图；如果永远不拉起，又无法实现 scale-from-zero。`ScaledToZero` 用状态区分“这是 HPA 自动缩到 0”还是“用户手动设置为 0”。

## External Metric Fallback

`5679-external-metric-fallback` 提议在外部指标不可用时为原生 HPA 增加兜底。截至 v1.37.3，HPA API 与 feature gate 注册表都未提供这项提案中的配置。KEDA 的 `ScaledObject.spec.fallback` 是其自身的机制。 [KEP 5679](https://github.com/kubernetes/enhancements/tree/master/keps/sig-autoscaling/5679-external-metric-fallback) · [v1.37.3 HPA API](https://github.com/kubernetes/kubernetes/blob/v1.37.3/staging/src/k8s.io/api/autoscaling/v2/types.go) · [KEDA fallback](https://keda.sh/docs/2.21/reference/scaledobject-spec/#fallback)

设计选择：

- fallback 只用于 external metrics。
- 每个 external metric 独立配置 fallback。
- fallback 使用固定 replicas，而不是 last-known-good 或自动估算。
- failure threshold 用 duration，而不是失败次数。
- fallback desired replicas 进入 HPA 原有多指标算法，和其他指标取 max。

duration-based 设计很实际：HPA sync period 可以是 15s，也可以被不同集群改成 30s。用“连续失败 3 次”会在不同集群表现不同；用“失败持续 180 秒”更稳定。

## HPA 决策链路

```text
metric source
  |
  +-- resource / container resource / pods / object / external
  |
pod selection
  |
  +-- label selector
  |
replica calculation
  |
  +-- target ratio
  +-- per-direction tolerance
  +-- scale behavior policies
  |
multi-metric merge
  |
  +-- max desired replicas
  |
scale subresource update
```

## 两个扩容案例

以下均以 Kubernetes `v1.36.6` 为目标。副本数和负载采样用于推演，假设相关时序完整、扩容策略允许，结论需要在目标集群验证。

### HTTP API 通过 CPU 利用率扩容

Deployment `checkout-api` 有 3 个已就绪的单容器 Pod，每个请求 `500m` CPU，当前分别使用 `420m`、`450m` 和 `480m`。HPA 使用 `autoscaling/v2`、`Resource` 类型的 `cpu` 指标，目标为 `averageUtilization: 60`，副本范围为 2–10。

1. kubelet 暴露 `/metrics/resource`，[[metrics-server]] `v0.9.1` 聚合后由 `metrics.k8s.io/v1beta1` 提供给 HPA。CPU 利用率按 requests 计算，这轮是 `1350m / 1500m = 90%`。 [metrics-server v0.9.1](https://github.com/kubernetes-sigs/metrics-server/tree/v0.9.1) · [HPA 资源指标](https://v1-36.docs.kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/#support-for-resource-metrics)
2. HPA 计算 `ceil(3 × 90 / 60) = 5`，经 tolerance 和扩容策略校验后，把 Deployment 的 `/scale` 设为 5。Deployment 和 ReplicaSet 控制器随后创建两个 Pod。 [HPA 工作原理](https://v1-36.docs.kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/#how-does-a-horizontalpodautoscaler-work)
3. 新 Pod 通过应用 readiness probe 后变为 Ready。对于默认不发布未就绪地址且 selector 匹配的 `checkout-api` Service，EndpointSlice 控制器把新增端点标记为可接流量。 [EndpointSlice 条件](https://v1-36.docs.kubernetes.io/docs/concepts/services-networking/endpoint-slices/#conditions)

**排障。** 如果 `kubectl top pods -l app=checkout-api` 能看到 CPU，但 `kubectl describe hpa checkout-api` 显示 `FailedGetResourceMetric`，检查 Deployment 模板的 `resources.requests.cpu`。有用量而缺请求值时，控制器仍无法计算 `Utilization`。 [HPA 资源指标算法](https://v1-36.docs.kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/#algorithm-details)

### llm-d 推理池通过 EPP 等待队列扩容

使用 [[llm-d]] `v1.1.0` 的 KEDA + EPP queue overlay、KEDA `v2.21.1` 与指南中的 Prometheus 采集。KEDA 2.21 的上游测试范围覆盖 Kubernetes v1.34–v1.36。该版本指南默认使用 inflight 指标。本例显式选择 `SIGNAL=queue` 并启用 EPP 的 `flowControl`。 [KEDA 兼容矩阵](https://keda.sh/docs/2.21/operate/cluster/#kubernetes-compatibility) · [llm-d v1.1.0 指南](https://github.com/llm-d/llm-d/blob/v1.1.0/guides/workload-autoscaling/keda-epp/README.md)

1. EPP 暴露 `llm_d_epp_flow_control_queue_size`，表示在 EPP 等待后端容量的请求。Prometheus 抓取 EPP 的 `/metrics`。按照 overlay 用命名空间、EPP Service 和模型标签隔离该池，PromQL 汇总为一个值。假设 3 个模型 Pod 已就绪，本轮测得等待请求总数 5，另一个 running trigger 测得 42 个正在执行的请求。 [发布版 queue overlay](https://github.com/llm-d/llm-d/blob/v1.1.0/guides/workload-autoscaling/keda-epp/optimized-baseline/overlays/k8s/queue/scaledobject.yaml)
2. KEDA 的 Prometheus scaler 查询 Prometheus 并将结果提供给 `external.metrics.k8s.io/v1beta1`。它根据 `ScaledObject` 生成并管理一个 HPA。overlay 的两个 `AverageValue` 目标分别为 1 和 16，HPA 得到 `ceil(5 / 1) = 5` 和 `ceil(42 / 16) = 3` 的候选值，取较大的 5。经过 1–8 副本边界、稳定窗口和扩容速率限制后，HPA 通过模型 Deployment 的 `/scale` 执行扩容。 [KEDA AverageValue](https://keda.sh/docs/2.21/reference/scaledobject-spec/#triggers) · [发布版 queue overlay](https://github.com/llm-d/llm-d/blob/v1.1.0/guides/workload-autoscaling/keda-epp/optimized-baseline/overlays/k8s/queue/scaledobject.yaml)
3. 新模型 Pod 获得 GPU 并加载权重，readiness probe 成功后成为 Ready。匹配 `InferencePool` selector 的就绪 Pod 进入 EPP 的可路由候选，后续请求可分配给新增端点。采集查询中的 EPP Service 对应指标来源。路由目标是模型 Pod。 [llm-d 扩容验证](https://github.com/llm-d/llm-d/blob/v1.1.0/guides/workload-autoscaling/keda-epp/README.md#verify-scale-up) · [Inference Extension 实现指南](https://gateway-api-inference-extension.sigs.k8s.io/guides/implementers/)

**排障。** 如果 HPA 与 Deployment 的期望副本都已上升、Ready 数仍停在 3，查看新增 Pod 的事件。出现 `FailedScheduling` 就查 GPU 容量或调度约束。Pod 已调度但仍未就绪时，查镜像、权重加载和 readiness probe。 [llm-d 排障指南](https://github.com/llm-d/llm-d/blob/v1.1.0/guides/workload-autoscaling/keda-epp/README.md#troubleshooting)

该案例从至少 1 个副本开始。若另行采用 KEDA 缩零，KEDA 管理 0↔1 的激活和冷却，生成的 HPA 管理 1↔N。详细路由路径见 [[llm-d-inference-request-flow]]。 [KEDA 扩缩容阶段](https://keda.sh/docs/2.21/concepts/scaling-deployments/#activating-and-scaling-thresholds)

## Cluster Autoscaler Attach Limit

`5030-attach-limit-autoscaler` 不在 HPA 内部，但属于 autoscaling 设计链。它解决 CSI volume attach limit 对 scale-up 模拟的影响。

如果 scheduler 因 volume attach limit 无法放置 Pod，Cluster Autoscaler 需要知道新增什么节点才有用。否则可能出现：

- autoscaler 加了节点，但 Pod 仍因为 attach limit pending。
- scheduler 和 autoscaler 对“节点是否能承载 Pod”的模拟不一致。
- scale from zero node group 时缺少真实节点 attach limit 信息。

这个 KEP 的意义是把 autoscaler 和 scheduler 的可行性判断拉近。类似问题未来也会出现在 DRA、PodGroup、topology-aware workload scheduling 上。

## 关键失败模式

| 失败模式 | 设计处理 |
|---|---|
| tolerance 太粗导致扩容慢 | per-HPA / per-direction tolerance。 |
| sidecar 稀释业务指标 | container resource metrics。 |
| label selector 选错 Pod | 检查目标 selector 与 workload 标签。OwnerReference 过滤为 KEP 提案。 |
| 0 副本和手动暂停混淆 | `ScaledToZero` condition。 |
| 外部指标故障导致无法扩容 | 检查指标提供方的错误。使用 KEDA 时可单独配置 `ScaledObject.spec.fallback`。 |
| autoscaler 加节点但仍不可调度 | attach limit 纳入 autoscaler 模拟。 |

## 和指标生态的关系

- [[metrics-server]] 提供 `metrics.k8s.io` 的 CPU 和内存用量，用于 `Resource` 与 `ContainerResource`。
- [[prometheus-adapter]] 能按规则把 Prometheus 指标映射到 Kubernetes 的 Custom 或 External Metrics API，供直接配置的 HPA 查询。 [Prometheus Adapter 配置](https://github.com/kubernetes-sigs/prometheus-adapter/blob/master/docs/config.md)
- 上面的 llm-d 队列路径由 KEDA 直接查询 Prometheus，并由 KEDA 的 metrics API server 提供 External Metrics API。[[llm-d-workload-variant-autoscaler]] 留作 WVA 历史设计参考。 [llm-d v1.1.0 扩缩架构](https://github.com/llm-d/llm-d/blob/v1.1.0/docs/architecture/autoscaling/keda-epp.md)

## 阅读顺序

1. `4951-configurable-hpa-tolerance`：最小但最实用的 API 下放。
2. `1610-container-resource-autoscaling`：理解 sidecar-heavy workload 的指标边界。
3. `5325-hpa-pod-selection-accuracy`：理解 HPA 为什么可能读错 Pod 集合。
4. `2021-scale-from-zero`：理解 0 副本状态语义。
5. `5679-external-metric-fallback`：理解外部指标失败策略。
6. `5030-attach-limit-autoscaler`：理解 autoscaler 和 scheduler 模拟一致性。

## 关键 KEP 实现状态

Kubernetes 功能以 v1.37.3 发布代码为核验基准。表内注明提案的里程碑时，仍需与发布版 API 和 feature gate 对照。CSI 挂载上限属于 Cluster Autoscaler 的发布线。 [v1.37.3 feature gate 注册表](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/features/kube_features.go)

| KEP | 当前状态 | Alpha / Beta / GA | Feature gate | 关键实现路径 |
|---|---|---|---|---|
| `4951-configurable-hpa-tolerance` | v1.37 GA | v1.33 / v1.35 / v1.37 | `HPAConfigurableTolerance`，GA 后锁定开启 | `HPAScalingRules.tolerance` 下放到单个 HPA 的 scaleUp/scaleDown。 |
| `853-configurable-hpa-scale-velocity` | `implemented / stable`，已实现/GA | - / - / - | - | HPA behavior policies、stabilization window、scale velocity。 |
| `2702-graduate-hpa-api-to-GA` | `implemented / stable`，已实现/GA | - / - / v1.23 | - | HPA v2 API GA。 |
| `1610-container-resource-autoscaling` | v1.30 GA | v1.20 / v1.27 / v1.30 | `HPAContainerMetrics` 已移除 | HPA 使用指定 container 的 CPU/memory 指标。 |
| `117-hpa-metrics-specificity` | `implemented / stable`，已实现/GA | - / - / - | - | custom/external metrics 支持 label selector。 |
| `5325-hpa-pod-selection-accuracy` | KEP 为 Alpha 提案，v1.37.3 发布版未提供 | KEP 计划 v1.35 / v1.36 / v1.37 | 提案名 `HPASelectionStrategy` | `OwnerReference` 过滤非目标 workload Pod。 |
| `2021-scale-from-zero` | v1.37 Beta，默认开启 | v1.16 / v1.37 / — | `HPAScaleToZero` | HPA 基于 Object/External 指标从 0 恢复，并用 condition 标记自动缩零。 |
| `5679-external-metric-fallback` | KEP 为 Alpha 提案，v1.37.3 发布版未提供 | KEP 计划 v1.36 / v1.37 / v1.38 | 提案名 `HPAExternalMetricFallback` | External 指标持续失败后用固定 fallback 副本数参与合并。 |
| `5030-attach-limit-autoscaler` | KEP 标记 Beta | KEP 计划 v1.35 / v1.37 / v1.38 | `VolumeLimitScaling` | Cluster Autoscaler scale-up 模拟纳入 CSI attach limit。 |

## 追踪重点

- HPA v2 API 新字段是否进入 stable，旧版本 conversion 是否完整。
- per-metric fallback 状态是否足够可观测，是否有 events/conditions/metrics。
- OwnerReference filtering 的 cache 是否会带来 API server 压力。
- scale-from-zero 与 KEDA、Karpenter、queue-based autoscaler 的边界。
- DRA、PodGroup、volume attach、topology 等复杂约束是否继续进入 autoscaler 模拟。
