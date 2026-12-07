---
title: Wiki 项目图示审查
tags: [analysis, wiki, diagrams, architecture]
date: 2026-12-07
sources: [src-claude-mem-architecture, src-memsearch-architecture, src-agentcube-architecture, src-nemoclaw-architecture, src-agentgateway-architecture, src-claude-context-architecture, src-gitnexus-architecture, src-deepwiki-open-architecture, src-vllm-architecture]
related: ["[[llm-inference-serving-project-map]]", "[[agent-memory-project-map]]", "[[agent-runtime-sandbox-project-map]]", "[[vllm-operational-lifecycle]]", "[[mcp-gateway-tooling-map]]", "[[code-semantic-search-rag-map]]", "[[llm-gpu-kernel-execution-path]]"]
---

# Wiki 项目图示审查

本轮优先处理会影响读者判断系统职责、数据归属和状态交接的图。图示放在回答该问题的专题页，项目速查页可通过链接进入。日期为 2026-12-07。

## 本轮处理

| 页面与位置 | 审查发现 | 处理 |
|---|---|---|
| [[llm-inference-serving-project-map#A4 · Kubernetes Serving 控制面\|Serving A4]] 与 [[llm-inference-serving-project-map#S3 · 扩缩与就绪传播时序\|S3]] | 旧版 A4 在 640px 视口中约 622px 的图块容纳约 1292px 的内容，主链位于首屏右侧 | A4 聚焦目标容量、收敛与端点可路由。S3 保留 Ready 与失败的分支，并缩短参与者标签。请求与 KV 事件见 [[inference-routing]] |
| [[agent-memory-project-map]] 首页总图 | 一条直线混合了写入、重建索引和新会话召回 | 画清两条路径如何通过事实源与索引交汇，区分上下文注入和按需展开原始证据 |
| [[vllm-operational-lifecycle#Lifecycle 状态机\|vLLM 生命周期]] | Engine 暂停、Sleep 和 Wake 与流量状态分开叙述，恢复条件要来回查找 | 并列入口控制与 Engine / Worker，标出资源恢复和外部重新放流的条件。[[vllm-production-operations-runbook]] 引用此图 |
| [[agent-runtime-sandbox-project-map#分层图谱\|Runtime / Sandbox 分层]] | 分层图的纵向箭头容易被理解成同一套部署依赖 | 画出 AgentCube → agent-sandbox 和 NemoClaw → OpenShell，标出 OpenKruise Agents 的独立路径和可选工具网关。[[agent-runtime-sandbox-selection-map]] 引用主图 |
| [[mcp-gateway-tooling-map#分层\|MCP 工具调用]] | 分层表缺少调用时序和上游身份交接 | 对照同一个远程工具的直连和经网关路径 |
| [[code-semantic-search-rag-map#架构差异\|Code RAG 架构差异]] | 代码片段、调用关系、Repo Wiki 的输出难以横向比较 | 以一次函数改动为例，画出三类产物如何引导读者回到源码和测试 |
| [[llm-gpu-kernel-execution-path#单 token decode 时间线\|单 token Decode]] | 文本轨道将逻辑依赖和时间距离画在一起 | 画清 CPU 提交、GPU 执行、可选 collective 与 event 等待。图注标明示意性质 |

## 保留与后续证据

- [[kubernetes-workload-gang-scheduling-design]]、[[kubernetes-scheduler-core-design]]、[[k8s-gpu-device-stack]]、[[kubernetes-dra-design-deep-dive]]、[[k8s-core-controller-map]] 已有职责清楚的主图，可以继续作为项目页的阅读入口。
- [[aibrix-inference-request-flow]]、[[dynamo-inference-request-flow]] 和 [[llm-d-inference-request-flow]] 保留各自的请求流、适用组合与版本证据。
- 审查时的 [[tencentdb-agent-memory]] 图示以 v0.3.6 插件快照为证据。实体页现已补录 v2.0.4 团队 Memory Hub 和迁移边界，可作为后续绘图依据。[TencentDB Agent Memory v2.0.4](https://github.com/TencentCloud/TencentDB-Agent-Memory/blob/v2.0.4/README_CN.md)
- GPU 实测图需要一段可复现的 trace。采集时记录模型、引擎版本、并行度和负载，并用标注定位 CPU launch gap、计算与通信重叠及等待点。[Nsight Systems CUDA Trace 指南](https://docs.nvidia.com/nsight-systems/UserGuide/index.html#basic-cuda-trace)

## 审查口径

审查前按独立图块识别出 469 张文本图和 12 张 Mermaid 图，覆盖 121 个实体、41 篇分析、39 篇概念与 116 篇来源摘要。统计包含 ASCII 结构、流程和时序图，省略行内箭头、代码命令和站点关系图谱。数量来自全库盘点，逐图阅读和浏览器检查聚焦候选页面。

8 张新版图均在 Chrome 的 390px、640px 和 1280px 视口以及深浅主题下完成渲染。在 640px 视口，A4、S3 和其余新版图均可在图块内完整读取。390px 视口下的宽图可在图块内横向滚动。

本轮架构与时序示意在 Markdown 内维护。参考链接用于追溯事实，所有新图均据本文语境绘制。
