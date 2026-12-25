# 15 · 自描述、自省与自维护

> 「Copilot 能查自己的 session」算不算「自解释」？——先校正术语，再看两家各自把哪一条做到了。

## 结论

- 三个词是三件不同的事：**自省**＝读得到自己的执行痕迹；**自描述**＝读得懂（产物自带 schema 与关系）；**自维护**＝改完必须同步描述（靠校验兜底）。**Copilot 的 session 查询只是第一条。**
- **Copilot = 自省**：只读 SQL 工具 `copilot_sessionStoreSql` + `chronicle` skill —— 工具给能力、skill 给用法；会话记录 append-only，本身不需要维护，所以**没有**维护闭环。
- **ThinkRail / pi 的 spec-graph = 自描述 + 自维护的完整实例**：`SPEC.md` 与代码同目录（frontmatter 即 schema）→ 派生只读索引 → always-on rule 注入 → 受约束的写入工具 → `spec_validate` + CI 门禁。
- 可复用的配方是六步闭环：**元数据贴在产物上 → 派生索引 → 有界只读检索 → 规则注入 → 受约束写入 → 校验门禁**，回第一步靠「同一次变更里同步改描述」。

## 0. 三个词的对应关系

| 说法 | 更准的术语 | 含义 | 谁做到了 |
|---|---|---|---|
| Copilot 能查自己的 session | **自省 / 自我观测**（introspection / self-observation） | agent 能读**自己的执行轨迹**（session、turn、改过哪些文件） | Copilot（也只此一条） |
| 「自解释」 | **自描述**（self-describing / self-documenting） | 产物自带 schema 与关系，读者不靠外部说明就能解释它 | ThinkRail 的 spec-graph |
| 「自维护」 | **自维护 / 文档与代码同源一致**（self-maintaining） | 改代码的那次变更里被迫同步改描述，并有校验兜底 | ThinkRail 的 spec-graph + CI |

一句话：**自省＝读得到自己的痕迹；自描述＝读得懂；自维护＝读完必须同步。**

## 1. Copilot 那条：是自省，不是自描述

【查】两件东西配套：

- **工具**：`copilot_sessionStoreSql` —— **只读** SQL，黑名单拦 `ATTACH` / `PRAGMA` / `BEGIN` 等写操作；
- **用法**：`chronicle` skill —— 表名、列含义、查询模式都写在 skill 里。

它能查的表就是本地 SQLite 那六张（`extension.js:5852` 建表）：`sessions / turns / checkpoints / session_files / session_refs / search_index`，回答「我做过什么、改过哪些文件、引用过哪个 PR」。

【推】这更像 **reflog / 事件账本**：记录是 append-only 的事实，agent 只能读；会话记录本身**不需要维护**，所以这里没有「自维护」闭环。换句话说，自省是「把痕迹变成可查询的」，不是「让痕迹自我解释」。

## 2. ThinkRail 的自描述 + 自维护：五层闭环

### ① 自描述：`SPEC.md` + frontmatter 即 schema

【查】`packages/spec-graph/skills/spec-graph/SKILL.md`：**"A file is a spec when its frontmatter carries `id` and `type`"**。

- 类型枚举：`goal-and-requirements` / `architecture-design` / `module-design` / `submodule-design` / `task-spec`；
- `parent` 成树；`depends-on` / `references` / `implements` 成跨模块图（`spec-graph/SPEC.md:49` 前后）；
- `SPEC.md` 就放在**它所描述的模块旁边**（fractal，与代码同目录）——所以「文档写什么」由目录结构自解释，不需要另建索引表。

### ② 按需读：有界检索 + 派生索引

【查】`packages/spec-graph/SPEC.md`：

- 四个读工具：`spec_search`（按词排序的 section 检索，词形归一 + 标识符拆分）、`spec_grep`、`spec_get`（frontmatter + 链接解析，不返正文）、`spec_graph`（子树 / 祖先 / 邻接的**有界切片**，`SPEC.md:70` 附近）；
- **"Derived read index"**（`SPEC.md:49`）：文件系统是唯一真相，索引**派生、内存、只读**；每次读重跑 glob 并按 `(mtimeMs, size)` **重新校验**（`SPEC.md:55`）——改了 / 删了 / 从别处写的，下一次读就是新的。**不是「维护出来的状态」。**

### ③ 规则注入：always-on rule + skill 分工

【查】`packages/spec-graph/index.ts:7-21`：

```ts
const SPEC_RULE = [
  "Specs are this project's ground truth.", ...
  "- When a change alters a boundary, contract, invariant, or decision, update the owning spec as part of that change.", ...
].join("\n");
pi.on("before_agent_start", (event) => {
  event.systemPromptOptions.sections[SPEC_SECTION] = SPEC_RULE;  // 写命名 section，不是整段 systemPrompt
});
```

`SPEC.md:80` 解释了**为什么写命名 section**：它是一个 diff 的 patch；返回整段 prompt 会让 prompt cache 全失效。分工是：**概念 / 工作流放 skill（自动发现），规则放 always-on**；另有 `AGENTS.md:16` 的 "Read context proportionally"——**必要时读 spec，局部改动不必读无关 spec**。

### ④ 写：工具约束边界

【查】`SPEC.md:70`：管理工具 `spec_create / spec_update / spec_delete / spec_validate`；**`spec_update` 只改 frontmatter**（保序、保注释、不丢正文），**prose 用普通 `read` / `write` / `edit`**——工具负责结构，agent 负责文字。

### ⑤ 校验：自维护不靠自觉，靠门禁

【查】三层兜底：

- `spec_validate`：悬空链接 / 重复 id / parent 环；
- **CI 脚本 `scripts/check-spec-surface.ts`**：对带 `public-surface-checked` tag 的 spec，强制它声明的 **public surface 必须与真实 barrel 导出对齐**（`scripts/specSurface.ts:6, 201-221`），不一致就红；
- `apps/website/src/docsGuide.test.ts:607` 校验站点文档引用的 SPEC 内容；`.github/PULL_REQUEST_TEMPLATE.md:26` 的 PR checklist 要求 "Relevant `SPEC.md` updated"。

结果就是 `README.md:65` 那句：specs 由 agent 通过 `spec_*` 工具读、搜、**维护**，"so project intent persists across sessions"。

## 3. 配方：自描述 → 自省 → 自维护的闭环

```
事实 / 源码（真相）
  → ① 元数据 / schema 贴在产物上（frontmatter、tool description、annotations）
  → ② 派生出图 / 索引（可重建，不存权威状态）
  → ③ 只读工具 + 有界检索（减少「读多少」）
  → ④ 规则注入（always-on rule 管「必须做」，skill 管「怎么做」）
  → ⑤ 受约束的写入工具（只改自己那部分）
  → ⑥ 校验器 + 测试 + PR 门禁（不一致就拦住）
  ↺ 回 ①：同一次变更里同步更新描述
```

| 步 | 反模式（照做就退化） |
|---|---|
| ① | 文档放独立目录、与代码分离 → 「哪份文档描述哪个模块」只能靠人记 |
| ② | 把索引当权威状态并定期「维护」→ 必然与真相漂移 |
| ③ | 提供一个 `get_all_specs` 全量返回 → 上下文被一次吃光 |
| ④ | 把「必须做」写进 skill 正文（按需加载）→ 关键时它不在上下文里 |
| ⑤ | 给一个整文件覆盖写 → 结构与文字混在一个工具里，注释和顺序都会丢 |
| ⑥ | 只靠提示词说「记得更新」→ 与 [02](./02-verification.md) 的结论相反：判据不能由被检查者掌握 |

**一句话**：自描述解决「读得懂」，自省解决「读得到自己的痕迹」，自维护解决「改完必须同步」。ThinkRail 的 spec-graph 是后两条的完整实例；Copilot 的 session 查询是第一条。

## 4. 对 mini-agent 的启示

1. **最小自描述**：给文档加两个 frontmatter 字段（`id` / `type`）就能开始有「可查询的结构」，不需要先建数据库。
2. **索引永远可重建**：按 `(mtime, size)` 校验的派生索引比「维护一份索引」便宜得多，也不会有漂移。
3. **「必须做」用 always-on rule，不用 skill**：skill 是按需加载的，关键约束必须在上下文里；且写**命名 section**以免毁掉 prompt cache（[11](./11-memory-and-prompt-cache.md)）。
4. **自省通道只给读权限**（[06](./06-metadata-and-idempotency.md) 的元数据分类决定能读什么）：`copilot_sessionStoreSql` 的黑名单挡写就是范例。

---

[← 上一篇：checkpoint：操作日志与 git 快照](./14-checkpoints.md) · [目录](../README.md) · [下一篇：harness 分层 →](./16-harness-layers.md)
