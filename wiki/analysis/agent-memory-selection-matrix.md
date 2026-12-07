---
title: Agent Memory 细分选型矩阵
tags: [agent-memory, project-map, selection, ai-agent]
date: 2026-12-07
sources: [src-claude-mem-architecture, src-agent-recall-architecture, src-agentmemory-architecture, src-powermem-architecture, src-memsearch-architecture, src-tencentdb-agent-memory-architecture, src-mem0-architecture, src-reme-architecture]
related: ["[[agent-memory]]", "[[claude-mem]]", "[[agent-recall]]", "[[agentmemory]]", "[[powermem]]", "[[memsearch]]", "[[tencentdb-agent-memory]]", "[[mem0]]", "[[reme]]", "[[hybrid-search-rrf]]"]
---

# Agent Memory 细分选型矩阵

[[agent-memory-project-map]] 展开各类记忆系统的工程模式。本页按接入对象和运维边界选型，覆盖 coding agent、应用内用户画像、本地可审计资料，以及团队共享记忆。

## 2026-12-07 上游核验

| 项目 | 核验版本 | 可影响选型的证据 |
|------|-----------|------------------|
| [[mem0]] | 主分支 `cae3d8c` | Python / TypeScript SDK 和自托管服务面向通用应用。开源版新版抽取采用 ADD-only，检索融合语义、BM25 和实体匹配。托管版图记忆和基准成绩有各自的产品边界。早期架构见 [[src-mem0-architecture]]。 [仓库 README](https://github.com/mem0ai/mem0/blob/cae3d8cda89437863e047a311688d7f44cceef60/README.md) · [OSS 迁移文档](https://github.com/mem0ai/mem0/blob/cae3d8cda89437863e047a311688d7f44cceef60/docs/migration/oss-v2-to-v3.mdx) |
| [[reme]] | `v0.4.2.3` | 新版以 Markdown workspace 为持久事实源，支持可重建 BM25、可选向量索引和 wikilink 展开。可在宿主内嵌入，也能以本地 CLI、HTTP 或 MCP 提供给多个 Agent。ReMeLight 与 personal/task/tool/working pipeline 的早期实现见 [[src-reme-architecture]]。 [版本 README](https://github.com/agentscope-ai/ReMe/blob/v0.4.2.3/README.md) |
| [[tencentdb-agent-memory]] | `v2.0.4` · `db13b44` | 上游已把分层 Chat Memory 扩展为团队 Memory Hub，提供资产装配与 Team/User/Agent 授权。原 `v0.3.6` 插件分析保留在 [[src-tencentdb-agent-memory-architecture]]。 [版本 README](https://github.com/TencentCloud/TencentDB-Agent-Memory/blob/v2.0.4/README_CN.md) · [发布说明](https://github.com/TencentCloud/TencentDB-Agent-Memory/releases/tag/v2.0.4) |

原 `oceanbase/powermem` 仓库地址已跳转到后继项目 PowerContext。表中的 [[powermem]] 仍对应已摄入的 PowerMem 架构版本。 [PowerContext 上游 README](https://github.com/oceanbase/powercontext#community)

## 按需求选

| 需求 | 推荐 | 接入成本和验证重点 |
|------|------|------------------|
| Claude Code 用户需要跨会话记忆 | [[claude-mem]] | 使用宿主 hook 和后台 worker。验证自动收集与注入范围。 |
| 多个 coding agent 共用本地记忆 | [[agentmemory]] | 接入 hooks、REST 或 MCP，并运维本地 worker。若需要直接审阅并编辑 Markdown，再看 [[memsearch]] 或 [[reme]]。 |
| 多项目或多客户各自管理结构化事实 | [[agent-recall]] | 以 MCP 写入，需在接入时明确 scope 层级。验证跨 scope 读取和事实版本。 |
| 给应用加用户记忆或跨框架的记忆 API | [[mem0]] | 用 SDK 或自托管 API 接入，配置模型与向量库。验证身份过滤、更新删除语义和旧数据兼容。 |
| 研究数据库驱动的应用内混合检索和记忆治理 | [[powermem]] | 旧版支持 SDK/API/MCP。新接入需按正在采用的版本核对后端、检索和权限配置。 |
| AgentScope 或其他本地 Agent 要压缩上下文并保留可编辑记忆 | [[reme]] | 接工作区和宿主生命周期。验证自动采集、压缩和召回效果，以及共享工作区的访问范围。 |
| 给多成员、多 Agent 团队分发 Chat Memory、Skill、Wiki 或 CodeGraph | [[tencentdb-agent-memory]] | 部署 Core、Hub 和 Proxy，配置客户端和团队权限。用不同角色的账号实测私有资产、共享、撤销和 Agent 绑定。 |
| 研究 OpenClaw/Hermes 的长任务日志卸载或画像注入 | [[tencentdb-agent-memory]] | 参照 `v0.3.6` 插件分析中的 hook、L0→L3 和 offload。升级到 Hub 前需另核对数据格式与客户端接入。 |
| 让人直接审阅和修正会话记忆 | [[memsearch]] 或 [[reme]] | 两者都保留可编辑 Markdown。前者侧重会话下钻和 Milvus 影子索引，后者还整理长期知识与跨 Agent 工作区。 |

## 架构差异

| 项目 | 写入边界 | 持久事实源与索引 | LLM 成本 | 注入策略 |
|------|---------|------------------|---------|---------|
| [[claude-mem]] | hook 被动采集 | SQLite observations，FTS5 与 Chroma | 后台压缩 | SessionStart 自动上下文 |
| [[agent-recall]] | Agent 主动调用 MCP | SQLite graph/slots，FTS5/LIKE | briefing 可选且可缓存 | 按 scope 生成 briefing |
| [[agentmemory]] | hooks、REST、MCP | iii-engine SQLite KV，BM25 + vector + graph | 默认零 LLM | 可关闭自动注入 |
| [[powermem]] | SDK/API 显式写入 | OceanBase、SeekDB、PG 或 SQLite，索引能力随存储后端而异 | 抽取和重要性评估 | 应用决定 |
| [[memsearch]] | hook 追加 Markdown | Markdown 文件，Milvus dense + sparse | 摘要维护可选 | 搜索后逐级展开 |
| [[mem0]] | SDK/API 显式提交消息或事实 | 向量库保存事实和元数据，Python SDK 以 SQLite 保存操作历史。新版结合语义、BM25 与实体信号 | 模型抽取和 embedding | 应用决定如何将搜索结果放入上下文 |
| [[reme]] | 宿主采集、CLI/工具或资料导入 | Markdown 长期记忆及会话来源，BM25、可选向量和 wikilink | 整理和压缩可用 LLM，基础文件/BM25 搜索可独立运行 | 宿主集成按生命周期召回，或逐次检索并展开来源 |
| [[tencentdb-agent-memory]] | 早期插件通过 hook 捕获。Hub 支持代理会话及资产导入 | 早期是 JSONL、分层文件和 SQLite/TCVDB 检索。Hub 加入按身份管理的记忆资产 | L0→L3 抽取，多种知识资产可按需构建 | 早期通过宿主 hook 召回及 offload。Hub 先经权限和装配过滤，再按需注入或读工具 |

## 关键取舍

- 自动采集减轻使用者负担，同时增加了噪声治理和上下文预算的成本。主动 MCP 写入适合结构化事实，需要 Agent 在合适时机保存。
- 需要编辑、复核和重新索引时，可以从 ReMe 或 memsearch 的文件工作区开始。保存和召回应用用户事实时，mem0 或 PowerMem 的应用接口更直接。
- 团队采用要区分应用传入的身份过滤、本地工作区的文件权限，以及 Hub 的资产管理和授权。用两组身份验证实际的读、写和撤销边界。

## 历史仓库快照

这组 GitHub API 数据取自 2026-06-11，用于回看第一轮对比。

| 项目 | 仓库 | 当时最近 push | 当时 stars | 主语言 |
|------|------|---------------|------------|--------|
| [[claude-mem]] | [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | 2026-06-11 | 81k | JavaScript |
| [[agent-recall]] | [mnardit/agent-recall](https://github.com/mnardit/agent-recall) | 2026-04-03 | 12 | Python |
| [[agentmemory]] | [rohitg00/agentmemory](https://github.com/rohitg00/agentmemory) | 2026-06-10 | 22k | TypeScript |
| [[powermem]] | [oceanbase/powermem](https://github.com/oceanbase/powermem) | 2026-06-10 | 703 | Python |
| [[memsearch]] | [zilliztech/memsearch](https://github.com/zilliztech/memsearch) | 2026-06-01 | 1.9k | Python |
| [[tencentdb-agent-memory]] | [TencentCloud/TencentDB-Agent-Memory](https://github.com/TencentCloud/TencentDB-Agent-Memory) | 2026-06-04 | 5.2k | TypeScript |
