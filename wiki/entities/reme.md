---
title: ReMe
tags: [entity, agent-memory, agentscope, retrieval, context-management]
date: 2026-06-13
sources: [reme-architecture-analysis.md]
related: [[agentscope]], [[agent-memory]], [[agent-memory-selection-matrix]], [[mem0]], [[memsearch]], [[tencentdb-agent-memory]], [[hybrid-search-rrf]]
---

# ReMe

ReMe 是 [[agentscope]] 生态的 memory management toolkit。`v0.4.2.3` 以 Markdown workspace 保存记忆，提供 BM25、可选向量检索和 wikilink 展开。接入方式包括宿主集成、CLI、HTTP 和 MCP。见 [[agent-memory-selection-matrix]]。[v0.4.2.3 README](https://github.com/agentscope-ai/ReMe/blob/v0.4.2.3/README.md)

## 架构边界

ReMe 适合需要可编辑记忆的 AgentScope 应用和本地 Agent 工作区。早期实现包含文件优先的 ReMeLight 和 vector/service pipeline。下列设计来自 [[src-reme-architecture]] 所记录的早期快照。

## 关键设计

- `MEMORY.md`、daily journal、dialog JSONL 和 tool result cache 保留人工可读 source-of-truth。
- personal / task / tool / working memory 分别 summary 和 retrieve，避免一个大 memory 表统管所有语义。
- pre-reasoning hook 检查 token，必要时压缩旧消息并 offload 长工具输出。
- vector pipeline 可做 semantic retrieval、rerank/fusion 和频率/效用更新。

## 选型判断

AgentScope 应用可先验证 ReMe 的工作区隔离、上下文压缩和按需召回。通用应用的记忆 SDK 可对照 [[mem0]]，Markdown 与 Milvus 方案见 [[memsearch]]，团队资产分发见 [[tencentdb-agent-memory]]。
