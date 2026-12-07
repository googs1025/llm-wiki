---
title: mem0
tags: [entity, agent-memory, memory-layer, ai-agent, python]
date: 2026-06-12
sources: [mem0-architecture-analysis.md]
related: [[agent-memory]], [[agent-memory-selection-matrix]], [[powermem]], [[agentmemory]], [[memsearch]]
---

# mem0

通用 AI memory layer，面向应用和 Agent 提供长期记忆 API、SDK、OpenMemory、自托管服务和 MCP/CLI/agent plugins。详见 [[src-mem0-architecture]]。

2026-12-07 的选型核验以主分支 `cae3d8c` 为准。该提交的开源迁移文档描述了 ADD-only 写入和语义、BM25、实体匹配融合检索。升级前需验证现有事实的删除、修正及身份过滤。托管产品的能力随服务版本和套餐核对。见 [[agent-memory-selection-matrix]]。[开源版迁移文档](https://github.com/mem0ai/mem0/blob/cae3d8cda89437863e047a311688d7f44cceef60/docs/migration/oss-v2-to-v3.mdx)

## 架构边界

mem0 更像产品化 memory service / SDK，不是单个 coding agent 插件。它与 [[powermem]]、[[agentmemory]]、[[memsearch]] 的区别在于：mem0 更偏通用应用记忆和生态接入，PowerMem 偏数据库级混合检索与衰减模型，agentmemory 偏本地跨 agent memory bus，memsearch 偏 Markdown truth + Milvus hybrid search。

## 选型判断

| 需求 | 更适合 |
|---|---|
| 应用内用户记忆、SDK 接入 | mem0 |
| 数据库/企业级混合检索记忆 | [[powermem]] |
| 本地 agent 间共享记忆 | [[agentmemory]] |
| 代码/对话 Markdown 语义记忆 | [[memsearch]] |

## 相关源码页

- [[src-mem0-architecture]]
- [[agent-memory-selection-matrix]]
