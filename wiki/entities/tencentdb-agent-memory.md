---
title: TencentDB-Agent-Memory
tags: [agent-memory, ai-agent, llm-infra, open-source, tencent-cloud]
date: 2026-12-07
sources: [src-tencentdb-agent-memory-architecture]
related: ["[[agent-memory]]", "[[agent-memory-selection-matrix]]", "[[agent-memory-project-map]]", "[[event-driven-memory-pipeline]]", "[[three-tier-search-protocol]]", "[[hybrid-search-rrf]]", "[[agentmemory]]", "[[memsearch]]", "[[powermem]]"]
---

# TencentDB-Agent-Memory

TencentDB-Agent-Memory 是腾讯云开源的团队记忆服务。它把对话记忆、技能、文档知识和代码索引作为团队可管理和授权的资产。当前核验版本为 `v2.0.4`（`db13b442f425cbb0f1ff23531cc3ee28f1d08520`，2026-11-19 UTC 发布）。仓库早期的 OpenClaw / Hermes 插件架构仍可用于理解分层记忆和上下文卸载。 [v2.0.4 发布说明](https://github.com/TencentCloud/TencentDB-Agent-Memory/releases/tag/v2.0.4) · [固定版本 README](https://github.com/TencentCloud/TencentDB-Agent-Memory/blob/v2.0.4/README_CN.md)

## v2.0.4 团队 Memory Hub

| 组件 | 职责 |
|----|------|
| MemoryCore | 持久化和召回 Chat Memory。对话从 L0 原文逐层提取为 L1 事实、L2 场景和 L3 画像。 |
| Memory Hub | 部署镜像包含 Panel 和 Knowledge Service。Panel 管理团队、成员、Agent 和资产装配，Knowledge Service 构建和提供 Wiki、CodeGraph。 |
| MemoryProxy | 支持的客户端用 Proxy 地址和 User Key 接入。会话绑定到 Team、Agent 和 Task 后，Proxy 通过客户端支持的模型协议接入记忆。 |

团队可按 Agent 绑定 Chat Memory、Skill、Wiki 和 CodeGraph，设定资产版本、可见性及使用方式。新 Chat Memory 和 Skill 默认私有，拥有者可向团队共享，或按用户、角色及 Agent 设置 ACL。Wiki 和 CodeGraph 支持通过 `/v3/tools/list` 与 `/v3/tools/call` 按需读取。 [资产与权限说明](https://github.com/TencentCloud/TencentDB-Agent-Memory/blob/v2.0.4/README_CN.md) · [部署边界](https://github.com/TencentCloud/TencentDB-Agent-Memory/blob/v2.0.4/INSTALL_CN.md) · [客户端接入](https://github.com/TencentCloud/TencentDB-Agent-Memory/blob/v2.0.4/agents/README.md)

### 从旧插件接入 Hub

从 v0.x / v1.x 升级到 v2.0.0+ 时，上游的 v2 → v3 工具处理本地记忆数据格式。它给 `vectors.db` 增加身份字段并重建 FTS5，将旧场景、画像和元数据复制到 `profiles/` 下的默认 team/agent scope。先备份完整数据目录，再在副本上运行 `--dry-run`。团队部署还需为旧记忆确认归属、在 Hub 配置成员及 ACL，并按客户端指南配置 Proxy 和会话绑定。迁移验收可以用原有会话抽查 L0 原文和 L1–L3 召回，再用另一团队账号检查访问范围。 [数据迁移范围](https://github.com/TencentCloud/TencentDB-Agent-Memory/blob/v2.0.4/MemoryCore/scripts/migrate-v2-to-v3/README_CN.md) · [客户端接入](https://github.com/TencentCloud/TencentDB-Agent-Memory/blob/v2.0.4/agents/README.md)

## v0.3.6 插件架构快照

此节基于 [[src-tencentdb-agent-memory-architecture]] 的 v0.3.6 / HEAD `f92b102` 快照。宿主为 OpenClaw / Hermes，npm 包为 `@tencentdb-agent-memory/memory-tencentdb`。

### 解决什么

长程 Agent 有两类不同的“记忆”压力：

- **跨会话长期记忆**：用户偏好、SOP、历史事件和项目背景不能每次重讲。
- **单次长任务上下文压力**：工具输出、报错、搜索结果会快速挤满 context window。

TencentDB-Agent-Memory 用 L0→L1→L2→L3 处理长期记忆，用 context offload + Mermaid MMD 处理短期任务日志。

### 核心特征

- **四层长期记忆**：L0 Conversation、L1 Atom、L2 Scenario、L3 Persona。
- **OpenClaw hook 集成**：`before_prompt_build` 做 auto-recall，`agent_end` 做 auto-capture。
- **Agent 工具**：注册 `tdai_memory_search` 和 `tdai_conversation_search` 让 Agent 主动下钻。
- **双存储后端**：默认 SQLite + sqlite-vec + FTS5，也支持 Tencent Cloud VectorDB。
- **混合检索**：keyword / embedding / hybrid RRF；TCVDB 路径支持 native hybridSearch。
- **Context offload**：工具日志写入 `refs/*.md`，上下文注入 Mermaid 任务画布和 node_id。
- **Hermes sidecar**：Node Gateway 暴露 `/recall`、`/capture`、`/search/*`、`/session/end`、`/seed`，Python provider 管理进程。

### 架构骨架

| 层 | 组件 | 职责 |
|----|------|------|
| Host | OpenClaw plugin / Hermes provider / Gateway | 捕获宿主事件，转成 core 调用 |
| Core | `TdaiCore` | recall、capture、search、session flush |
| Pipeline | `MemoryPipelineManager` | L1/L2/L3 调度和恢复 |
| Store | SQLite / TCVDB | L0/L1 检索和 profile sync |
| Offload | `src/offload/*` | 长任务日志卸载、MMD 生成、L3 压缩 |

完整分析见 [[src-tencentdb-agent-memory-architecture]]。

## 与同类关系

[[agentmemory]] 适合多 coding agent 共用本地服务。[[memsearch]] 适合以 Markdown 保留可审计会话原文。[[powermem]] 适合把记忆作为应用中间件接入。TencentDB 当前的团队 Hub 主要适合需要对多个成员和 Agent 分组授权、分发和撤销记忆资产的场景。并列接入成本见 [[agent-memory-selection-matrix]]。

## 相关页面

- [[src-tencentdb-agent-memory-architecture]]
- [[agent-memory]]
- [[event-driven-memory-pipeline]]
- [[three-tier-search-protocol]]
- [[hybrid-search-rrf]]
- [[agentmemory]]
- [[memsearch]]
- [[powermem]]
