# 12 · llmwiki：模式、引擎与企业级方案

## 结论

- **ThinkRail / pi 与 VS Code 内置 Copilot 都没有内置 llmwiki 机制**。llmwiki 是 Karpathy 提出的**模式**（三层 + 三操作 + 两文件），现有实现是插件 / MCP / 扩展。
- **模式普适，狭义引擎不普适**：`microsoft/llmwiki`、`lucasastorian/llmwiki` 只面向本地 agent 私用；**没有成熟的开源企业级 llmwiki**。
- 企业级缺的**不是存储引擎**：存储、检索、图、鉴权都有成熟组件；空的是**编译层 + 写入治理层**——「一次 ingest = 一个可审计、可并发、可回滚的事务」。
- 推荐路径：**单 Postgres 起步 → 需要图查询再挂 Neo4j 派生读模型**；自研的是 **schema 与写入链路（changeset / 版本 / review / lint）**，不是存储格式。

## 1. llmwiki 模式是什么

【查】Karpathy 的 gist（`llm-wiki.md`）描述的 **LLM Wiki pattern**：

- **三层**：`raw sources`（不可变原始资料，人管）→ `wiki`（LLM 生成并维护的互链 Markdown 页）→ `schema`（`AGENTS.md` / `CLAUDE.md`，规定目录结构与工作流）
- **三个操作**：
  - `ingest`：读新资料（一份源会触及 10–15 个 wiki 页）、改实体/概念页、更新 `index.md`、追加 `log.md`、写交叉引用、**标注矛盾**；
  - `query`：先读 `index.md` 找页 → 钻进去回答并引用；
  - `lint`：健康检查（矛盾、过期、孤儿页、缺链接）。
- **两个文件**：`index.md`（内容目录，每次 ingest 更新）、`log.md`（`## [日期] ingest | 标题` 追加）。
- 与 RAG 的本质区别：**知识在 ingest 时"编译"进 wiki**，而不是每次 query 重新检索拼装；wiki 层由 LLM 独占写，人来改 schema。
- 原话里的定位：**「Obsidian 是 IDE，LLM 是 programmer，wiki 是 codebase」**。

### ingest 是什么（与 RAG 的 ingestion 对比）

| | RAG 的 ingestion | llmwiki 的 ingest |
|---|---|---|
| 单位 | 文件 → 切成 chunk | 一份源 → 一组 wiki 页的编辑 |
| 写入什么 | 向量/索引（派生数据） | **wiki 页本身（知识本体）** |
| 幂等性 | 重跑 = 重切 | **重跑 = 更新**（读已有页、增量合并） |
| 谁拥有内容 | 原文不变，chunk 只是切片 | wiki 层 LLM 独占写，人管 schema |
| 失败代价 | 一片没进库 | 可能改坏十几页 → 需要 journal / stale-edit 拒绝 / 原子提交 |
| 成本 | 一次 embedding | 多轮 LLM 读 + 写（贵） |

**编译层 = ingest（动作）+ schema（规则）+ wiki 层（产物）**。RAG 的问题不是"不该切碎"这么简单：chunking 除了上下文限制，还有**检索粒度**的作用（整篇向量会糊成一个平均语义）；llmwiki 的应对是把"读"提前到 ingest，查询时只读 index + 几个 wiki 页（第三方实测：20 篇规模下 wiki 回答 token 是读原文的 29%，但 ingest 成本要 ~12 次问答才回本）。

## 2. 两家的现状：都没有内置

| | 内置 llmwiki？ | 最接近的东西 | 怎么获得 llmwiki |
|---|---|---|---|
| ThinkRail / pi | 否 | spec graph、DeepWiki MCP 预设、skills | skill + `AGENTS.md` schema + 普通文件，或接 MCP server |
| VS Code Copilot | 否 | `memory` 三档、指令文件 | 装 `microsoft/llmwiki` 扩展，或 `.mcp.json` 接 llmwiki MCP |

**ThinkRail 最接近的四个机制**（【查】）：

| 机制 | 像 llmwiki 的地方 | 不像的地方 |
|---|---|---|
| **spec graph**（`SPEC.md` 树 + `spec_*` 工具 + Specs 面板 + `#` 搜索） | LLM 通过工具读写"活的文档"，决策跨会话留存 | 面向项目规格/设计；没有 ingest/query/lint 三件套，没有 `index.md`/`log.md` |
| **skills**（`~/.pi/agent/skills` 等） | 可按需加载的知识载体 | 是操作手册，不是知识页面 |
| **DeepWiki MCP 预设** | 能问"某个 repo 的 wiki" | 外部服务，wiki 不由你的 agent 写 |
| repeat hints → 存成 `AGENTS.md` 规则 / skill | 把重复知识固化 | 是偏好，不是页面网络 |

**Copilot 侧**：`memory` 三档（见 [11](./11-memory-and-prompt-cache.md)）是散文件笔记，没有交叉链接、index、lint、ingest 流程；指令文件只是 schema 那一层。

## 3. DeepWiki 是什么

【查】Cognition（Devin 团队）做的产品，`deepwiki.com`：给**公开 GitHub 仓库**自动生成 wiki（架构图、文档、源码链接），并可就代码库提问。

- **MCP server**：`https://mcp.deepwiki.com/mcp`（Streamable HTTP；`/sse` 是 legacy），**免费、无需认证**。
- **三个工具**：`read_wiki_structure`、`read_wiki_contents`、`ask_wiki_question`。
- 私有仓库：要 Devin 账号 + Devin MCP server（API key）。
- 引导生成：仓库根放 `.devin/wiki.json`（`repo_notes` + `pages`，≤30 页 / 企业 80 页）。
- 开源实现：`AsyncFuncAI/deepwiki-open`（MIT，Next.js + FastAPI，支持多 provider，Docker/Helm）。

### 两家对 DeepWiki 的态度

| | 事实 |
|---|---|
| ThinkRail | **内置只读 MCP 预设**（`apps/web/src/panels/mcpPresets.ts:25-32`，`url: "https://mcp.deepwiki.com/mcp"`，`scope: "user"`）；在五个预设中与 Context7 同属「只读 + 无凭据 + 无 `modifiesData`」一档；`SPEC.md:1100` 记"verified and pinned (no `@latest`)" |
| Copilot | **没有立场**：`extension.js` 中 `deepwiki` 0 次；workbench 里只有 1 次，出现在 MCP Registry 的 `org/repo → 头像 URL` 映射表（只是图标数据）。Copilot 只提供通用 MCP 客户端能力 |

### DeepWiki vs llmwiki

| | DeepWiki | llmwiki |
|---|---|---|
| 读什么 | 代码仓库 | 你喂的资料（文章、论文、笔记、会议） |
| 谁生成 | 平台批量生成（一次性/重建） | LLM 增量维护（每次 ingest 改已有页） |
| 产物归谁 | 平台托管页面 | 你自己磁盘上的 Markdown + git |
| 主要读者 | 人 | agent（后续查询）+ 人 |
| ingest/lint/index 闭环 | 无 lint，每次重新生成 | 有：ingest / query / lint + `index.md` + `log.md` |
| 本质 | **代码文档生成器** | **知识维护模式** |

两者不冲突：ThinkRail 内置 DeepWiki 补的是"问外部公开仓库"（与 Context7 同一类），llmwiki 是"让 agent 维护自己的知识库"。

## 4. 现有实现与普适性

【查】GitHub 搜 `llmwiki` 约 529 个仓库，星数最高：`lucasastorian/llmwiki`（1.8k）、`alicasuu/llmwiki-operational`（158）、`microsoft/llmwiki`（145，README 自述 "personal"）、`doum1004/llmwiki-cli`（105）。**没有企业级产品**。

| 项目 | 形态 | 关键点 |
|---|---|---|
| `microsoft/llmwiki` | VS Code 扩展 + `@llmwiki/core` MCP server + skills + Wiki Librarian agent | `.wiki/` 目录（`raw/ wiki/ index log AGENTS.md`）；MCP 工具 ~15 个（`wiki_query` `wiki_read_page` `wiki_write_page` `wiki_create_entity` `wiki_create_concept` `wiki_add_crosslinks` `wiki_lint` `wiki_fix` `wiki_ingest_with_context`…）；ingest 用 VS Code LM API；lint 分「确定性修复」和「要判断的」（交给 `/wiki-fix`）；读工具标 `readOnlyHint`、写/删标 `destructiveHint` |
| `lucasastorian/llmwiki` | MCP + web app + Chrome 扩展 + 定时 routine | 文件系统是真相源、`.llmwiki/index.db` 是可重建 SQLite 索引；**VaultFS 抽象**（local: SQLite+FS / hosted: Postgres+S3）；定时夜间 ingest；工具 `guide / search / read / create / edit / append / delete / lint` |
| `crow-hq/llm-wiki-v2`（CROW） | 早期项目，AGPL-3.0 | 并发最认真：写先落 **journal**（~8ms 确认）再后台归档；做过 100 agents 并发写、24 个被 kill 的压力测试；**update arc** 记录文档取代/修正；routing 用小分类器代替 LLM |
| `floriantriclin/mindyard` | 早期项目，AGPL | MCP 中心化 vault；git 版本化 + **stale edit 拒绝**（写必须带读到的 version）+ 每批原子 commit；schema 由 linter 强制 |
| `AsyncFuncAI/deepwiki-open` | 自托管 web 服务 | 更接近 DeepWiki 那一类（生成式文档 + RAG），不是持续维护模式 |

### 普适性：模式普适，但有边界

**✅ 普适**：只要「可读写的文件系统 + 能跑指令的 agent + 一份 schema」就能跑（gist 原话：copy-paste 到任何 LLM agent）。在 ThinkRail 里落地很自然：workspace 就是 git worktree，wiki 放 repo 里天然有版本历史，agent 已有文件工具。

**⚠️ 有前提**：

1. **规模**：`index.md` 路线在 ~100 个源、几百页以内够用；再大必须上搜索（qmd 或自建）。
2. **自动化依赖外部驱动**：ingest / lint 需要人或定时任务触发；单靠模型自觉 lint 不可靠。
3. **质量与幻觉**：需「每个主张要引用、每个分歧要显式标注」「wiki 页不能当独立证据」的纪律。
4. **并发写**：多 agent / 多会话共写要版本校验（stale edit 拒绝）、原子提交、journal；纯文件约定不够。
5. **Copilot 的 memory 不能替代**：没有交叉链接 / index / lint，user 档只自动注入前 200 行，只是"小本子"。

## 5. 企业级：为什么是空白，缺什么

### 现有开源方案离企业级还差什么

| 项目 | 许可 | 做对了什么 | 缺什么 |
|---|---|---|---|
| `lucasastorian/llmwiki` | Apache-2.0 | VaultFS 同一套工具跑 local / hosted（Postgres+S3）；`supabase/migrations`、`docker-compose.test.yml` 里有 tenant isolation 测试 | README 定位 personal；local 明确 **loopback-only**；托管版是其 SaaS，不自带 OIDC/RBAC/配额/审计 |
| `crow-hq/llm-wiki-v2` | AGPL-3.0 | journal + 后台归档、update arc、路由分类器 | AGPL 合规风险；star 极少；无托管背书 |
| `mindyard` | AGPL | git 版本化 + stale edit 拒绝 + 原子 commit + schema linter | 早期；AGPL |

另有若干多租户/团队方向尝试（`NASC`、`Eigma`、`Link`、`MindBase` 等），都不是成熟方案。

### 根因：缺的是「写入治理」

| 企业级需求 | 现成组件能否承担 | 现状 |
|---|---|---|
| 存正文、原子性、副本 | ✅ Postgres / S3 | 够用 |
| 全文 + 向量检索 | ✅ tsvector/pgvector / ES | 够用 |
| 多跳图查询与图算法 | ✅ Neo4j（需从真相库派生） | 够用 |
| 鉴权、SSO、审计 | ✅ OIDC + 通用审计 | 够用 |
| **「一次 ingest = 一个事务性变更集」** | ❌ | 无人做 |
| **写入端并发语义**（版本前置、stale edit 拒绝、update arc、supersede） | ❌ | CROW / mindyard 各做了一部分 |
| **写入治理**（review gate、证据引用校验、成本配额） | ❌ | 个别项目做了一部分；RAG 平台完全没有写入这一环 |
| **确定性 lint + 判断性 lint 分级** | ⚠️ 零散脚本 | 未成产品 |
| **增量与回滚**（撤回一份源，回退受影响页） | ❌ | lucasastorian 只到 removeSource |

**关键**：RAG 平台的 ingest = 切块 + embedding，**从不改写知识本体**，压根没有"写入的知识变更"概念，也就长不出这一层。这是企业级 llmwiki 空白的根本原因。

## 6. 组合方案

```
客户端 / agent（MCP、Web、CLI、Claude / Copilot / pi）
        │ propose → review → apply
        ▼
★ 写入引擎（要造的：changeset / 版本 / 证据校验 / review / lint）
        │ 只通过它写；索引从它派生
        ▼
存储：PG / S3（真相） · 派生：FTS / 向量 · 可选 Neo4j
```

| 方案 | 真相层 | 结构层 | 检索层 | 控制面 | 适用 |
|---|---|---|---|---|---|
| **A 单 Postgres**（推荐起步） | `pages`（md + frontmatter 列）+ `revisions`；raw 原文 → S3/MinIO | `links` / `edges` 表 + 递归 CTE | `tsvector` + `pgvector` + `pg_trgm` | RLS、乐观锁、`audit_log`、job 表 `SKIP LOCKED`、`pending_changes` 做 review gate | 企业内部规模，一套引擎，运维最轻 |
| **B Postgres + Neo4j 派生图** | 同 A | **Neo4j 做可重建读模型**（CDC / 定时重建），多跳、影响分析、图算法 | 同 A | 同 A | 要"知识图谱"可视化 / 多跳影响分析 |
| **C 文件 + git 真相层** | markdown 在 git（一次 ingest 一 commit = 审计 + 回滚 + branch） | 派生索引 | SQLite FTS / 只存索引的 PG | 写队列 + 乐观锁、git ACL | 要 Obsidian 生态、人可改可读、用量不大 |
| **D 专用堆栈** | S3 + 元数据库 | Neo4j | ES/OpenSearch + Qdrant | 全自建 | 规模真到"必须拆"才上 |

**推荐路径：A → B 演进。** A 起步；Neo4j 出现时它是"可删可重建的读模型"，与 `index.db` 同构。要兼容 git/Obsidian 生态就走 C。

### Postgres 为什么会适合本行

【查】`lucasastorian` README 原文：local → SQLite + filesystem，hosted → Postgres + S3；*"Writes go to the source of truth first — a file on disk in local mode, Postgres in hosted mode ... it's a real file (or row) immediately"*。

| 真相层要的 | 文件 + git | Postgres |
|---|---|---|
| 存 markdown 正文 | ✅ | ✅ `text` 列 |
| 一次 ingest 改 15 页的原子性 | 一个 commit | ✅ 单事务 |
| 并发写 + stale-edit 拒绝 | 要自己加锁/分支/冲突合并 | ✅ 乐观锁 `WHERE version=$n`、MVCC |
| 权限 / 多租户 | 靠 git ACL 或外加服务 | ✅ RLS |
| 审计 / 历史 | git log | ✅ `revisions` 表 |
| 备份 / HA / 复制 | 靠 git 远端 | ✅ 流复制、托管 |
| 人可读可改 | ✅ 最顺应 Obsidian | ⚠️ 要配 UI 或导出 |

**git 赢在"可读可改可参与生态"，Postgres 赢在"并发 + 权限 + 事务 + 运维"。** 企业里后者才是硬需求。

"大而全 → 后两层也适合"的判断**对**：结构层用 `links` 表 + CTE，检索层用 `tsvector` + `pgvector` + `pg_trgm`。边界是：3–5 跳以上、图算法、路径查询在递归 CTE 里难优化；检索质量不如专用 ES。几千到几万页 tsvector + pgvector 够用。

### Neo4j 适合放哪一层

| 层 | 存什么 | Neo4j 行不行 |
|---|---|---|
| 真相层 | 页面正文（markdown） | ❌ 不天然：LLM 写 markdown 比写 Cypher 可靠；难 diff/审/回滚；正文仍要存 blob 变成两套存储 |
| 结构层 | 页面链接、实体、带类型的边 | ✅ 天然：backlinks / orphan / dangling link / 多跳 / `SUPERSEDED_BY` / `CONTRADICTS` / `PART_OF` |
| 检索层 | 全文 / 向量索引 | ✅ 可（5.11+ 有 vector index） |

**Neo4j 不解决"关系怎么建"，只解决"关系建好后怎么查"。** 关系仍由 LLM 在 ingest 时显式声明。只做页面级 wikilink 时，几千页一张 `edges` 表（PG/SQLite）就够，Neo4j 是过度引入；开始做**带类型的边 + 多跳影响分析**时才划算。另外它也不是"应对企业级需求"的——并发、权限、HA 它同样要自己搞（社区版无集群，企业版收费）。

### 文件 + git

真相 + 一次 ingest 一个 commit（审计 / 回滚 / branch 免费）；但并发写、多租户、权限要额外设计。**适合"要 Obsidian 生态"的场景，不是企业默认。**

### SQLite FTS 行不行

单机 / 个人本地检索 → 行；企业级服务端 → 不行：

- ✅ FTS5 有 `bm25()` 排序、`highlight()` / `snippet()`、`NEAR`、列权重；几万到几十万页没问题
- ❌ 无 server——lucasastorian 本地模式明确 "loopback-only, does not support LAN or remote binding"
- ❌ 单写者锁（WAL 下读可并发、写只有一个）
- ❌ 无用户 / 租户 / 权限概念（多租户只能一租户一个库文件）
- ❌ 无高可用 / 复制 / 备份体系；向量要 `sqlite-vec` 之类扩展，不成熟

## 7. 该造什么：写入引擎，不是存储引擎

要造的是**编译与写入引擎**，切口最小、价值最集中的是一个事务接口：**`propose(changeset) → approve → apply`**——独立于 UI、独立于具体 agent，PG 单库就能跑，MCP 客户端（Claude / Copilot / pi）和 Web 都能接。

> 本节是「造什么」的最小切口；[13](./13-llmwiki-engine-draft.md) 把它放到「llmwiki 数据库」这个新类别下重新定义——数据模型、原生操作、不变量与起步路线。

| 必须自己规定 | 内容 |
|---|---|
| **changeset 数据模型** | 一次 ingest = "页面增删改 + index/log 同步 + 边变更 + 引用变更"的原子包 |
| **版本与取代语义** | `base_version` 前置条件、被取代页的双向标注、撤销一份源时如何反演 |
| **证据纪律** | 引用格式（`[@source#section]`）；source 层与 wiki 层分开索引；回答优先 source；wiki 页不得当独立证据 |
| **schema 与校验器** | frontmatter 字段与边类型由代码强制校验，不能靠提示词（实测：提示词拦不住 agent 写越界文件） |
| **review 状态机** | draft → approved → archived；把"模型写入"和"知识生效"解耦——企业级信任的前提 |

**不该从 0 造的**：

1. **存储引擎 / 数据格式**：`markdown + YAML frontmatter + [[wikilink]] + index.md + log.md + AGENTS.md` 是共同交集（Karpathy、Obsidian、微软、lucasastorian 一致）；自造格式收益小，代价是丢掉 Obsidian / git diff / 编辑器与"人可读"。
2. **检索 / 图 / 队列 / OIDC / OTel / 对象存储**：都有成熟组件（PG `SKIP LOCKED` 当队列就够）。

**三条设计约束**（来自实践者实测）：

- **模型容易忘的事挪到代码**：引用由代码打、日期由代码加、source 只追加（"server enforces the things models forget"）。引擎的价值就是把纪律变成硬校验，否则只是又一个 markdown 管理器。
- **写入要不阻塞就要 journal**：CROW 因等 LLM 归档要 ~16s 才确认，改成先落 journal（~8ms）后后台归档才扛住并发 → 引擎必须异步化 + 幂等。
- **eval 是引擎的一部分**：ingest 质量、lint 误报率、成本都要有可回归集合，否则没有验收标准。

**验收先定三条**：① 两个进程并发 ingest 同一源不互相覆盖；② 撤销一份源能反演出受影响页；③ 未经 approve 的变更不进入查询结果。

### Obsidian 的角色

- **有人考虑**：Karpathy gist 原文推荐 Obsidian 当 IDE（还推荐 Web Clipper、graph view、Marp、Dataview）。
- **但它是"读的那一端"**：桌面 Electron 客户端，没有 server 模式 / 多租户 / RBAC / 并发锁 / 定时任务 / 机器可读检索接口；非开源，商业使用有许可条款，Sync/Publish 闭源付费。
- 所有实现的产物都是「能被 Obsidian 打开」的普通 markdown——它不在企业级缺失链上。
- 关于「RAG 的知识图谱关系不行」：如果指 GraphRAG，问题在**关系靠 LLM 抽取**（会误判、漏判、需消歧，且每次更新都要重新抽取）；llmwiki 的路子是**关系由显式声明产生**（LLM 在 ingest 时写 `[[链接]]` / 带类型的边，lint 保健康），本身也不是"知识图谱"，只是链接图——没有推理能力。Obsidian graph 是它的一种可视化。

## 8. 术语速查

| 缩写 | 全称 | 一句话 |
|---|---|---|
| **MCP** | Model Context Protocol | 给 agent 接工具的开放协议，stdio 或 HTTP |
| **RBAC** | Role-Based Access Control | 按角色授权（谁能读 / 写 / 审） |
| **RLS** | Row-Level Security | Postgres 行级隔离，多租户用 |
| **CDC** | Change Data Capture | 从库变更流派生索引 / 同步 |
| **MVCC** | Multi-Version Concurrency Control | Postgres 并发事务的基础 |
| **SSO** | Single Sign-On | 一次登录通所有系统 |
| **OIDC** | OpenID Connect | 基于 OAuth 2.0 的身份认证协议（在授权之上加一层身份确认）。id_token 是 JWT，App 拿它知道你是谁，不用自己管账号密码。企业里指接公司现有账号体系（Entra ID / Keycloak / Auth0 / 飞书 / 钉钉作为 IdP）。配套 RBAC（授权）与 SCIM（用户同步与离职注销） |
| **gist** | GitHub Gist | GitHub 的轻量文本/代码分享服务：一个 gist 就是可公开、可 fork、可带评论的小仓库（多文件、版本历史、可嵌入）。Karpathy 的 `llm-wiki.md` 就发在 gist |
| **CTE** | Common Table Expression | SQL 的临时命名子查询 `WITH name AS (…)`；**递归 CTE** 做多跳图遍历 |
| **tsvector** | Postgres 全文检索类型 | 已分词 / 去停用词 / 带位置的文本表示；配 `tsquery` 与 GIN 索引，`ts_rank` 排序。中文要 `zhparser` / `pg_jieba` |
| **Cypher** | — | Neo4j 的声明式**图查询语言**，用模式匹配代替 join。同族 / 替代：openCypher、Gremlin、AQL、nGQL；**GQL** 已标准化（ISO/IEC 39075:2024） |
| **qmd** | — | Karpathy gist 点名的搜索工具：本地 BM25 + 向量 + 重排，有 CLI 也有 MCP |

递归 CTE 示例（"哪些页面间接引用了这页"）：

```sql
WITH RECURSIVE reachable(page) AS (
  SELECT to_page FROM links WHERE from_page = 'attention'
  UNION
  SELECT l.to_page FROM links l JOIN reachable r ON l.from_page = r.page
)
SELECT * FROM reachable;
```

`tsvector` 示例：

```sql
ALTER TABLE pages ADD COLUMN tsv tsvector
  GENERATED ALWAYS AS (to_tsvector('simple', body)) STORED;
CREATE INDEX ON pages USING GIN (tsv);
SELECT title, ts_rank(tsv, q) FROM pages, to_tsquery('simple', 'attention & mask') q
 WHERE tsv @@ q ORDER BY 2 DESC;
```

Cypher 示例（"谁取代了 attention 这页？"）：

```cypher
MATCH (old:Page)-[:SUPERSEDED_BY]->(a:Page {slug: "attention"})
RETURN old.title, old.updated_at
```

## 9. Gist 与普通 GitHub 仓库的区别

| | GitHub Gist | 普通仓库 |
|---|---|---|
| 目的 | 分享单个 / 少量文本或代码片段 | 一个完整项目 |
| 创建入口 | `gist.github.com`（无需建仓流程） | `github.com/new` |
| 文件结构 | 扁平，**无子目录树**（新版支持少量目录但不适合项目组织） | 目录树、分支、tag |
| 版本历史 | 有（修订版本 / Revisions） | 有（完整 git 历史，可 clone） |
| 访问 | 一个 secret 链接即可访问 | 公开 / 私有仓库，权限模型完整 |
| Issue / PR / Actions | ❌ | ✅ |
| Clone | 可以 `git clone`（gist URL） | 可以 |
| 许可 / 归属 | 属于个人 gist 列表，支持匿名创建 | 归属用户或组织 |
| 适合 | 一段配置、一篇短文、单文件脚本 | 需要协作与演进的项目 |

（该问题在会话中提出时尚未回答，上面是按 GitHub 公开行为整理的对照。）

## 10. 对 mini-agent 的启示

1. **llmwiki 不需要先做引擎**：一个 `wiki/` 目录 + `AGENTS.md` 里写 ingest / query / lint 流程 + 现有文件工具，就能跑最小版。
2. **ingest 靠外部触发**：不要指望模型自觉；定时器 + 一个 prompt 就是最小 routine（[08](./08-communication-and-wakeups.md)：时钟在外部）。
3. **证据纪律写在工具或 schema 里**：引用格式、日期、只能追加 raw——模型会忘，代码不会（[02](./02-verification.md)：判据不能由被检查者掌握）。
4. **要多进程/多 agent 共写，先想 changeset + 版本**：文件 + git 能给审计与回滚，但并发写需要乐观锁（[06](./06-metadata-and-idempotency.md)）。

---

[← 上一篇：记忆与提示词缓存](./11-memory-and-prompt-cache.md) · [目录](../README.md) · [下一篇：llmwiki 数据库引擎草案 →](./13-llmwiki-engine-draft.md)
