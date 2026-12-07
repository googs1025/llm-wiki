---
title: Code Semantic Search / Code RAG 对比地图
tags: [code-rag, semantic-search, project-map, selection]
date: 2026-06-11
sources: [src-claude-context-architecture, src-memsearch-architecture]
related: [[claude-context]], [[memsearch]], [[milvus]], [[code-semantic-search]], [[hybrid-search-rrf]], [[merkle-dag-fingerprint]]
---

# Code Semantic Search / Code RAG 对比地图

代码语义检索和 Agent memory 容易混在一起。区别是：Code RAG 主要解决“大代码库如何按需给上下文”，Memory 主要解决“跨会话事实如何保存和召回”。[[claude-context]] 和 [[memsearch]] 正好代表两条路线。

## GitHub 当前核验

截至 2026-06-11 通过 GitHub API 重新核验：

| 项目 | 仓库 | 最近 push | stars | 主语言 | 定位 |
|------|------|-----------|-------|--------|------|
| [[claude-context]] | https://github.com/zilliztech/claude-context | 2026-06-08 | 11k | TypeScript | Code search MCP for Claude Code |
| [[memsearch]] | https://github.com/zilliztech/memsearch | 2026-06-01 | 1.9k | Python | Markdown memory + Milvus unified memory layer |
| [[milvus]] | https://github.com/milvus-io/milvus | 2026-06-11 | 44k | Go | cloud-native vector database |
| tree-sitter | https://github.com/tree-sitter/tree-sitter | 2026-06-10 | 25k | Rust | incremental parsing system |

## 选型

| 需求 | 首选 |
|------|------|
| 大代码库语义搜索 MCP | [[claude-context]] |
| coding agent 会话/项目记忆搜索 | [[memsearch]] |
| 自建大规模向量/混合检索底座 | [[milvus]] |
| 需要 AST-aware chunking | tree-sitter + fallback splitter |

## 架构差异

| 维度 | [[claude-context]] | [[memsearch]] | [[milvus]] | tree-sitter |
|------|--------------------|---------------|------------|-------------|
| 处理对象 | repo source code | Markdown memory / transcripts | vector collections | source parse tree |
| 真相层 | git workspace files | `.memsearch/*.md` | 外部业务数据 | 源码文本 |
| 索引层 | AST/langchain chunks + vector | Markdown chunks + Milvus dense/BM25 | ANN + scalar/filter | 不负责索引 |
| Agent 接口 | MCP search tools | hook/skill/search/expand | SDK/API | library |
| 核心风险 | 增量同步和 chunk 质量 | Markdown/index 一致性 | 运维复杂度 | 语言 grammar 覆盖 |


以「改这个函数会影响谁」为例，同一个仓库可以产出三种不同的线索。最终判断都可以回到对应版本的代码验证。

```mermaid
%%{init: {"flowchart":{"nodeSpacing":14,"rankSpacing":27,"diagramPadding":8}}}%%
flowchart TB
    Repo["固定版本的仓库"]
    Search["代码语义检索"]
    Graph["代码图谱"]
    Wiki["Repo Wiki"]
    Chunks["相关片段与文件"]
    Calls["调用者与依赖链"]
    Guide["模块职责与阅读入口"]
    Evidence["回看源码与相关测试"]

    Repo --> Search --> Chunks --> Evidence
    Repo --> Graph --> Calls --> Evidence
    Repo --> Wiki --> Guide --> Evidence
```

语义检索帮你找到分散的实现，图谱帮你追调用关系，Wiki 帮你确定从哪个模块开始读。动态分派和生成代码的影响仍要结合仓库实现与测试确认。参见 [Claude Context 核心索引](https://github.com/zilliztech/claude-context/tree/master/packages/core)、[GitNexus](https://github.com/abhigyanpatwari/GitNexus)和 [DeepWiki Open](https://github.com/AsyncFuncAI/deepwiki-open)。

## 在同一提交上追踪 Mermaid 渲染

固定 `googs1025/llm-wiki` 的提交 `6fabf91aae399cad4cbcdf127116eca41a666954`。问题是「如果 `render_mermaid_blocks()` 仍生成图表容器，但把返回值的第二项固定为 `False`，哪个调用方会受影响，哪些测试能捕捉到？」

下表按上游接口呈现同一份本地证据。三种工具在该提交上的实际召回、调用边覆盖和生成页面均未实测。

| 路线 | 这道题可以拿到的线索 | 需要核对的地方 |
|------|----------------------|----------------|
| [[claude-context]] | `search_code` 返回带路径、行号和排名的代码片段。这个例子中值得找的是 `build.py:1077–1092` 的返回值、`build.py:1120–1146` 的使用处和 `test_build.py:87–117` 的断言。 | 片段排名帮你决定先读哪里。要找齐调用点，还需按符号回查源码。[结果格式](https://github.com/zilliztech/claude-context/blob/c5326ccb8e2417ce0d512435cdd76ea6bad8f688/packages/mcp/src/handlers.ts#L810-L821) |
| [[gitnexus]] | `impact` 以 `direction: "upstream"` 分层查调用方。本地 Python AST 确认 `main()` → `build_page()` → `render_mermaid_blocks()`，两处 CLI 调用点在 `2622` 和 `2648` 行。 | 可用 `includeTests: true` 查询测试边。这个仓库的 `test_build.py` 经 `importlib` 加载构建器，测试调用可直接对照源码确认。[上游影响分析接口](https://github.com/abhigyanpatwari/GitNexus/blob/90f7a2e11e4c3a27a255081b0f1eb5f0ea11c66a/docs/mcp-reference.md#L169-L190) |
| [[deepwiki-open]] | 生成的 Wiki 页包含标题、内容、`filePaths` 和 `relatedPages`。对应的阅读路线可从「静态 HTML 构建」读起，沿 `README.md` 的构建命令进入 `build.py`，再读 `test_build.py`。 | 文件引用给出阅读入口。是否漏掉 loader 取决于 `build_page()` 对返回值的分支，需查看对应代码和断言。[Wiki 页面结构](https://github.com/AsyncFuncAI/deepwiki-open/blob/327da9735eac38b2a035c5e319872a14ce96e1a7/src/app/%5Bowner%5D/%5Brepo%5D/page.tsx#L33-L52) |

`build_page()` 在 `wiki/html-assets/build.py:1120` 解包 `has_mermaid`。第二项固定为 `False` 时，它会输出带 `mermaid-figure` 的图表源文本，并跳过 `mermaid-loader` 及运行脚本。固定提交上的三条测试全部通过。在临时副本里只把 `build.py:1092` 返回的 `found` 改为 `False`，`test_render_mermaid_blocks_converts_diagram_fence` 和 `test_build_page_loads_mermaid_only_for_mermaid_pages` 失败，`test_render_mermaid_blocks_leaves_plain_language_text_unchanged` 仍通过。[调用与输出](https://github.com/googs1025/llm-wiki/blob/6fabf91aae399cad4cbcdf127116eca41a666954/wiki/html-assets/build.py#L1120-L1154)、[测试断言](https://github.com/googs1025/llm-wiki/blob/6fabf91aae399cad4cbcdf127116eca41a666954/wiki/html-assets/test_build.py#L87-L117)

从仓库根目录运行以下命令可复现源码定位和三条基线测试。修改临时副本的返回值后，重跑最后一段即可复查失败。

```sh
rev=6fabf91aae399cad4cbcdf127116eca41a666954
git grep -nF 'render_mermaid_blocks(' "$rev" -- '*.py'
example_dir=$(mktemp -d "${TMPDIR:-/tmp}/wiki-code.XXXXXX") || exit
git archive "$rev" wiki/html-assets/build.py wiki/html-assets/test_build.py | tar -xf - -C "$example_dir"
(
  cd "$example_dir/wiki/html-assets" || exit
  uv run --with markdown==3.10.2 --with pypdf==6.19.0 python -B -m unittest -v \
    test_build.MermaidRenderingTests -k test_render_mermaid_blocks -k test_build_page_loads_mermaid
)
```

## Code RAG 的设计轴

- **chunking**：函数/类边界优先，失败时字符切分兜底，避免边缘语言卡死全库。
- **incremental sync**：用 content hash / Merkle DAG 判断变更，避免全量重嵌入。
- **hybrid retrieval**：代码路径、符号名、错误信息适合 BM25；意图和设计问题适合 vector。
- **evidence trace**：返回文件、行号、chunk id，避免 Agent 只拿摘要无法定位。
- **memory 分离**：代码检索结果不应直接变成长期记忆，除非经过写入策略和 scope 审核。

## 避坑条件

- 不要只做 vector top-k；代码里的路径、函数名、issue id 经常更适合 lexical search。
- 不要把 AST parser 失败当 fatal；[[claude-context]] 的 AST 优先 + fallback 是更稳模式。
- 不要让索引成为唯一事实；repo 文件或 Markdown 文件必须可重建索引。
- 不要把所有 chunk 自动注入上下文；先 search，再 open/expand。

