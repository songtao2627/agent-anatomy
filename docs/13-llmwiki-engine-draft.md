# 13 · llmwiki 数据库引擎草案

> 第 12 篇回答了「两家有没有内置、企业级缺什么」，落点是「该造的是编译与写入治理层」。把这个问题再往前推一步就变成：**如果把它当成一个新数据系统类别（类比图数据库）来发明，它该有什么？** 本篇是这份草案。
>
> 本篇是设计草案：除引用现有实现处标【查】外，其余均为【推】。

## 结论

- **参照系是图数据库**：图数据库把「关系」升为一等公民并给了它 `MATCH`；llmwiki 数据库把**知识单元（页 + 源）、有类型的关系、可治理的变更**一起升为一等公民，原生操作是 `propose / diff / review / apply / supersede / revert / lint / query`。
- **引擎拥有三样东西**：**数据模型**（对象 + 边 + 版本）、**关系语义**（边类型白名单、slug 解析、反链/悬空/孤儿、update arc）、**变更事务**（changeset 原子包 + 版本前置 + pending 可见性 + 可反演）。
- **引擎不拥有**：物理存储（真相层适配器：git / PG / S3）、检索引擎、图数据库运维、SSO/RBAC、UI、**LLM 调用**（关键路径无模型）。
- **引擎不是 agent**：`agent propose → 引擎裁定`。agent 是生产者（非确定性、带 LLM），引擎是「语义分析 + 事务管理器」（确定性、必须精确）。
- **最小闭环**：`数据模型 + changeset + 一个真相层适配器 + 四条不变量`；验收是「换适配器行为不变、删索引可重建」。

## 1. 为什么它自成一类

| 系统 | 一等公民 | 原生操作 | 不管什么 |
|---|---|---|---|
| 关系型 | 行、列 | SQL | 关系的类型与遍历（靠 join 拼） |
| **图数据库** | **顶点、有类型的边** | `MATCH` / Cypher、图算法 | **谁写的、依据是什么、能不能撤**（提交即生效） |
| git | **版本、提交** | commit / diff / revert | schema、关系语义、pending 治理 |
| 向量库（RAG） | chunk、向量 | 相似检索 | 知识本体、关系、变更 |
| Obsidian | 文件、`[[链接]]` | 链接图、反链视图 | 服务端、事务、强制校验 |
| **llmwiki 数据库** | **页、源、有类型的边、changeset、治理状态** | `propose / apply / supersede / revert / lint / query` | 物理存储、检索实现、鉴权实现、LLM |

一句话分界：**图数据库回答「这些对象怎么连」，llmwiki 数据库回答「这些知识凭什么、由谁、什么时候改成了现在这样」。**

## 2. 数据模型

### 2.1 五个对象

| 对象 | 是什么 | 关键字段 | 谁写 |
|---|---|---|---|
| **Page** | 知识单元（wiki 页） | `id`、`slug`、`type`、`title`、`body`、`frontmatter`、`version`、`state` | 只经 changeset |
| **Source** | 原始资料，只追加 | `id`、`sha256`、`uri`、`sections`、`ingested_at` | 人 / 抓取器（append-only） |
| **Edge** | 有类型的关系（**一等公民**） | `from`、`type`、`to`、`provenance`、`state` | 只经 changeset |
| **ChangeSet** | 一次原子变更包 | `id`、`base`、`ops`、`author`、`provenance`、`intent`、`state` | 生产者 propose |
| **Review** | 治理记录 | `changeset`、`decision`、`reviewer`、`note`、`at` | 审阅者 |

**身份与地址分开**：`id` 不可变；`slug` 是可解析地址，改名不改 id、留 alias（由引擎写重定向）。`state` 取值：`active` / `superseded` / `archived`。

### 2.2 边类型白名单（schema 的一部分）

| 边 | 方向 | 语义 | 必带 provenance？ |
|---|---|---|---|
| `CITES` | Page → Source | 这页的依据 | 必须（source + section） |
| `SUPERSEDED_BY` / `SUPERSEDES` | Page ↔ Page | update arc，**引擎双向写** | 必须（触发它的 changeset） |
| `CONTRADICTS` | Page ↔ Page | 矛盾，双方各自也要 `CITES` | 必须 |
| `PART_OF` | Page → Page | 层级 | 可选 |
| `MENTIONS` | Page → Page | 提及（正文 `[[wikilink]]` 的弱边） | 可选 |

规则：

- 边类型不在白名单 → **校验失败**，不是警告。
- 正文里的 `[[wikilink]]` 只产生 `MENTIONS` 弱边；**强边必须显式声明**——避免「链接即事实」。
- 每条边的 `state` 随 changeset 走（pending / committed），查询只看 committed。

### 2.3 版本

- 每个对象有单调递增 `version`（整型）+ `content_hash`（规范化后内容的 sha256）。
- changeset 的 `base` 记录它读到的每个对象的版本：`{ "attention": 7, "index.md": 31 }`。
- 冲突 = base 与当前版本不一致 → **拒绝，不自动合并**。git 会尝试 merge；知识页的合并必须由生产者重读后重写。

## 3. 原生操作

| 操作 | 输入 → 输出 | 语义 | 前置 |
|---|---|---|---|
| `propose` | changeset → draft | 确定性校验（schema、边白名单、slug 解析、base 对象存在、provenance 完整）；stale 时给警告 | — |
| `diff` | csId → 语义 diff | 页的增删改、边变化、引用变化、index/log 变化，供 review | — |
| `review` | csId、`approve` \| `reject`、reviewer | 状态机 `draft → approved \| rejected`，写 Review 记录 | proposal 有效 |
| `apply` | csId → versions | **唯一写路径**：锁内重验 base（CAS）→ 真相层原子提交 → 版本递增 → 边与 index/log 同步 → 投递派生索引；失败无副作用 + 冲突清单 | approved |
| `supersede` | old、new、source → csId | 语法糖：new upsert + old 标 `superseded` + 双向边 + index/log | — |
| `revert` | csId → csId′ | 由 ops 反演生成**新** changeset（删的恢复、增的删除、边互换、log 追加 revert 行），再走 review/apply；**不重写历史** | 目标已 applied |
| `lint` | scope → findings / csId | 两级：确定性（引擎内：悬空、孤儿、缺反链、字段违例、未进 index、重复 slug）；判断性（LLM：矛盾、过期）结果**也以 changeset 写回** | — |
| `query` | q → 结果 + provenance | 只读 committed 视图；结果必须带引用；source 层与 wiki 层分开检索，优先 source | — |

## 4. 原子变更单位：changeset

```json
{
  "id": "cs_01JF3Z...",
  "intent": "ingest",
  "author": { "kind": "agent", "name": "ingest-routine", "run": "2026-12-25T06:00Z" },
  "provenance": ["src/2026/attention-paper#s2"],
  "base": { "attention": 7, "attention-mask": 3, "index.md": 31, "log.md": 12 },
  "ops": [
    { "op": "upsert_page", "page": { "slug": "attention", "type": "concept", "body": "…" } },
    { "op": "add_edge", "from": "attention", "type": "SUPERSEDED_BY", "to": "attention-mask",
      "provenance": ["src/2026/attention-paper#s2"] },
    { "op": "add_edge", "from": "attention", "type": "CITES", "to": "src/2026/attention-paper#s2" },
    { "op": "remove_edge", "from": "attention", "type": "MENTIONS", "to": "recurrent-net" },
    { "op": "append_log", "line": "## [2026-12-25] ingest | attention-paper" }
  ]
}
```

规则：

1. **一包内每个对象最多出现一次**（同一页两次 upsert 是生产者 bug → 拒绝）。
2. ops 有顺序语义（页/边/log 的处理顺序由引擎定义并校验，不交给生产者决定）。
3. **index / log 与页在同一包**：不允许「页改了、index 没改」的提交。
4. **journal 先落盘**（ms 级）→ 再异步归档到真相层；确认即持久，按 changeset id 幂等重试（对齐 CROW 的 8ms vs 16s）【查】。
5. **changeset 不可变**：被拒后要改 = 提一个新的。

## 5. 引擎的 ACID（四条不变量 + 两条系统性质）

| 传统 | 对应 | 保证方式 |
|---|---|---|
| **Atomicity** | 页 + 边 + index/log + 版本 + 索引投递：全成或全不成 | 真相层 commit 原子 + 引擎事务 |
| **Consistency** | schema / 边白名单 / 引用完整性 / 证据纪律 | apply 时确定性校验，失败即拒 |
| **Isolation** | pending 不进任何查询视图；写冲突拒绝不合并 | `base_version` CAS |
| **Durability** | journal 先落盘再确认；重试幂等 | journal → 异步对齐真相层 |
| **可反演** | `revert(cs)` = 反演出新 changeset，除审计外等价于没发生 | ops 记 before/after |
| **可重建** | 派生索引（FTS / 向量 / 图）删掉可重建，不承载真相 | 引擎提供 rebuild + 一致性校验 |

**pending 可见性是 review gate 的硬保证**：读路径默认只读 committed；draft 只对作者 / 审阅者可见。

## 6. 边界：引擎拥有 / 不拥有

```
agent / routine / pipeline（非确定，带 LLM）—— propose(changeset)
        │
        ▼
  llmwiki 引擎（确定，无 LLM）
    数据模型 · 关系语义 · changeset 事务 · 治理 · lint 调度 · query 契约
        │  Vault 契约：read / list / commit / revert
        ▼
  真相层适配器：git | Postgres | 对象存储 | FS
        ┆
  派生索引（FTS / 向量 / 图）：可重建，只读真相
```

| 引擎拥有 | 引擎不拥有 |
|---|---|
| 数据模型与 schema 校验 | 物理存储引擎 / 文件格式（真相层适配器） |
| 关系语义与维护（边白名单、slug、反链、悬空、update arc） | 图数据库与图算法服务（派生读模型） |
| changeset 事务、版本前置、review 状态机、审计 | 检索引擎（只做编排与结果校验） |
| journal、幂等、revert | 身份认证服务（消费身份用于审计与 review 归属） |
| lint 调度（确定性执行 + 判断性结果走 changeset） | LLM 调用、提示词、ingest 编排（归属生产者） |
| query 契约（index → page → cite） | UI |

真相层契约只有四条：

```
read(path)          -> { content, version }
list(prefix)        -> [{ path, version, size }]
commit(changeset)   -> { newVersions }     // 原子：要么全成，要么全不成
revert(changesetId) -> { newVersions }
```

| 适配器 | commit 的原子性怎么来 | version 是什么 | 评价 |
|---|---|---|---|
| **git** | 一次 `commit` 天然原子 | blob / commit hash | 最省力：自带历史、审计、回滚、diff、Obsidian 生态 |
| **Postgres** | 单事务 | 行 `version` 列 | 并发、权限、RLS 最强 |
| 对象存储 | 没有多对象事务 → 要自己做 manifest 对象 | manifest 版本 | 最麻烦，语义容易退化成「尽力而为」 |
| FS | 目录 + 锁 | mtime / hash | 本地开发与测试用 |

**换适配器（git → PG）行为不变**，是这份草案的验收之一。

## 7. 查询：四种原语（是否自造查询语言 = 待拍板）

| 原语 | 做什么 | 例 |
|---|---|---|
| `get(addr, version?)` | 按 slug / id 取页（含 frontmatter、边、版本） | `get("attention")` |
| `walk(start, edgeTypes, hops, where?)` | 图模式遍历（对标 `MATCH`） | `walk("attention", ["SUPERSEDED_BY"], 2)` |
| `search(text, scope)` | 派生索引入口；`wiki` / `source` 分层 | `search("mask", scope="source")` |
| `provenance(target, hops)` | 证据链：页 → 边 → source#section → changeset → author | `provenance("attention")` |

声明式查询的样子（草图）：

```
pattern (p:Page)-[CONTRADICTS]->(q:Page)
where   p.type = "concept" and p.state = "active"
return  p.title, q.title, edge.provenance
```

图数据库靠 `MATCH` / Cypher 成类，GQL 也已经标准化（ISO/IEC 39075:2024）【查】。草案建议：**先给原语 API，等边模式稳定（至少 5 个真实查询用例）再谈语言与语法**。

## 8. 与第 12 篇的衔接

| 12 篇（模式与选型） | 13 篇（类别与草案） |
|---|---|
| 「该造写入引擎，不是存储引擎」 | 同一件事的另一个尺度：不重造物理存储，但把引擎定义成拥有**数据模型 + 关系语义 + 变更事务 + 治理**的新类别 |
| 关系查询交给外置（递归 CTE / Neo4j 派生读模型） | 保留：图数据库是派生读模型；**关系的权威定义与维护归引擎** |
| 真相层「单 PG 起步」 | 降为适配器之一（git / PG / 对象存储 / FS），引擎只依赖四条 Vault 契约 |

## 9. 起步路线与验收

| 阶段 | 交付 | 验收 |
|---|---|---|
| **M0 数据结构** | 五个对象 + schema + changeset JSON schema + FS 适配器 | 单测：schema / 边白名单 / 引用完整性 / base 存在性 |
| **M1 变更事务** | propose / review / apply + journal + 版本 CAS | 两进程并发 ingest 同一源：后到者被拒、无覆盖 |
| **M2 关系与反演** | 边维护（反链 / 悬空 / 孤儿）、supersede、revert、确定性 lint | 撤销一份源：反演出受影响页与边，引用闭合 |
| **M3 视图与查询** | committed 读视图、get / walk / search、索引重建 | pending 不进查询；删索引重建结果一致 |
| **M4 第二个适配器** | PG 适配器 + 身份接入 + 审计 | 换适配器（git → PG）行为不变，并发写正确性不变 |
| **M5 生产者（可选）** | ingest 管线 / compiler service：`source in → changeset out` | 关键路径仍无 LLM，LLM 只在 propose 之前 |

验收五条（前三条沿用 12 篇）：① 并发 ingest 不互相覆盖；② 撤销一份源可反演出受影响页；③ 未经 approve 不进入查询；④ 换适配器行为不变；⑤ 删掉派生索引重建结果一致。

## 10. 待拍板

| # | 问题 | 草案建议 |
|---|---|---|
| 1 | 版本 = 递增整型 vs 内容哈希 | 两者并存：`version` 做 CAS，`hash` 做去重 / 幂等 |
| 2 | 边只显式声明，还是 wikilink 也算边？ | wikilink = `MENTIONS` 弱边；强边显式声明 |
| 3 | 要不要自造查询语言？ | 先原语 API；有 5 个真实用例后再谈语言 |
| 4 | 判断性 lint（LLM）的结果要不要人审？ | 走 changeset；按置信度分级（高置信自动 apply，低置信人审） |
| 5 | revert 粒度：整包 vs 按 op 选 | 先整包（语义最干净） |
| 6 | 多租户：每租户一库 vs RLS | PG 适配器用 RLS；git 适配器用仓库隔离 |

## 11. 附录：原会话草案 v0.1 的要点

本篇是整理稿；原会话里第一次「出草案」给出的 v0.1 有几个本篇未展开的独有主张，列在这里备忘【查】：

- **六种对象**：`source`（内容寻址 hash，永久只写，不可删） / `page`（有类型：entity / concept / topic / answer / summary） / **`revision`（page 的不可变快照，引擎真正的存储单元）** / `relation` / **`citation`（一等对象，锚到 `sourceId#anchor`，由引擎校验）** / `changeset`。
- **读永远读某个 revision**；page 只是「最新 revision」的句柄——没有「当前文件」这个概念。
- **`index` / `log` 是投影视图**：由引擎在 apply 时从对象推导，不再需要人工维护。
- **操作代数**：`PROPOSE`（只校验出 diff + plan，不落库）/ `APPLY` / `REVERT`（生成反向 changeset 再 APPLY，永不删历史）/ `QUERY` / `LINT`（返回 Finding，可被 PROPOSE 消费成修复 changeset）。
- **查询语言带时间语义**：GQL/Cypher 风格 + `AS OF 2026-03-01`——「当时我们相信什么」是查询参数，git 看得了文件历史，看不了「当时的图」。
- **八条不变量**：Source immutability / Atomic changeset / Optimistic concurrency / Provenance integrity / Visibility gate / Reversibility / Supersession duality / No model in critical path。
- **canonical store 才是数据模型**，`markdown + git` 只是它的序列化导出（类比：磁盘页布局 ≠ 逻辑模型）。
- **v0.1 最小范围**：单仓、SQLite canonical store、markdown 投影、`propose / apply / revert` 三个命令，验收三条（并发 ingest 拒后者 / 撤销 source 全反演 / 3 个 changeset 之前能 `AS OF` 拿到当时的图）。
- **v0.2 待定**：citation 锚到段落还是句子；schema 用什么表达（JSON Schema / DSL / 内建+扩展）；review 归属（单人还是按页面/命名空间分级授权）。

---

[← 上一篇：llmwiki：模式、引擎与企业级方案](./12-llmwiki.md) · [目录](../README.md) · [下一篇：checkpoint →](./14-checkpoints.md)
