# 06 · 元数据、turn 与幂等

## 结论

- 元数据是「关于会话的描述」，不包括对话原文；它回答的是**不读全量原文就能回答的问题**：列表、搜索、关联、变更，以及**重启后知道发生过什么**。
- **元数据分两类**：派生可重建的（`search_index`、`changes`、`checkpoints`）与状态机不可重建的（`lifecycle.outcome`、`receipts.handled`、DAG `lease`）。后一类丢了会重复动作、漏收尾。
- **agent 怎么知道元数据存在**：pi 不给 agent（元数据给宿主 / UI 用）；Copilot 给了 agent 两条途径——**工具给能力（只读 SQL），skill 给用法（`chronicle`）**。
- 幂等与加锁：两边都有**局部**机制；**真正的跨进程锁只有 pi-dag 的 `ownership.ts` 一处**，而且那个包没接入 ThinkRail。

## 1. 边界：什么叫「元数据」

元数据回答：这个会话是什么、在哪里、做过什么、现在什么状态；它不存「模型说了什么」。两家的处理方式相反：

| | pi / thinkrail | Copilot |
|---|---|---|
| 原文在哪 | `.jsonl`（真相） | 会话文件 + **DB 里也存了一份**（`turns.user_message/assistant_response`） |
| 元数据在哪 | 几个独立 JSON + jsonl 首行 header | SQLite 单库 + FTS5 |
| 元数据会不会重复原文 | 不会 | **会**（为了搜索、跨设备） |

## 2. Copilot：SQLite 六张表

从 `extension.js` 的 `ensureSchema()` 建表语句读出的：

| 表 | 字段 | 为什么 |
|---|---|---|
| `sessions` | `id, cwd, repository, host_type, branch, summary, agent_name, agent_description, created_at, updated_at` + 索引 `(repository)` `(cwd)` | 列表与分组：按仓库、目录查会话；`summary` 给列表展示 |
| `turns` | `session_id, turn_index, user_message, assistant_response, timestamp`，`UNIQUE(session_id, turn_index)` | 轮单元，也是搜索的输入；`UNIQUE` 保证一轮不重复 |
| `checkpoints` | `checkpoint_number, title, overview, history, work_done, technical_details, important_files, next_steps` | 人可读摘要 / 阶段快照，用于跨会话检索 |
| `session_files` | `session_id, file_path, tool_name, turn_index, first_seen_at` | 回答「这个会话碰过哪些文件」 |
| `session_refs` | `session_id, ref_type, ref_value, turn_index` + `idx_session_refs_type_value` | 外链对象（PR / issue / 符号）；反查「引用过这个 PR 的会话」 |
| `search_index` | FTS5 `(content, session_id, source_type, source_id)` | **纯派生数据**，可重建 |

另外有 `schema_version` 表和迁移（`ALTER TABLE sessions ADD COLUMN host_type / agent_name / agent_description`），旧库升级不用重建。

## 3. pi / thinkrail：分开的 JSON + jsonl 首行

| 文件 | 字段 | 为什么 |
|---|---|---|
| `.jsonl` 首行 header | `id, cwd` | 打开即知归属，不必解析全文 |
| `chats.json` | `container, chats[]`（`version`） | 聊天式工作区的记录；刻意与仓库记录分开，向后兼容 |
| `session-lifecycle.json` | `completionBySession: { sessionId: { runId, completion { completionId, outcome: succeeded / interrupted / cancelled / failed } } }`, `cancelledRunBySession` | **崩溃恢复核心**：重启后知道上一轮成功、被中断还是失败；不知道就会重复执行或漏收尾 |
| `session-receipts.json` | `baselineComplete`, `handledCompletionBySession` | **幂等标记**：通知只发一次，完成事件只处理一次 |
| `turns.json` | `byWorkspace: { workspaceId: TurnChangeSet[] }`，每条含 `sessionId, startedAt, settledAt, baseTree, headTree, changes[{path, status, added, removed}]` | 每轮改了什么 + 前后 git tree 哈希；用于 diff、回退、判断「有没有算过」 |
| compaction entry（在 jsonl 里） | 摘要 + 保留点 | 原文流的一部分，不单独存 |

每份都带 `version: 1`。`loadSessionMetadata` 解析失败时返回 `set-aside` 并另存（`setAside()`）——**元数据必须容忍损坏，不能因为一个坏文件让整个程序崩溃**。

## 4. 五类用途

| 用途 | 代表字段 | 没有它会怎样 |
|---|---|---|
| **找到它** | id、cwd、repository、branch、updated_at、title / summary | 每次列列表都要打开所有文件 |
| **重启后继续运行** | lifecycle（outcome）、receipts（handled） | 进程异常退出后无法判断「上一轮做到什么状态」；通知重复、收尾漏掉 |
| **计算中间结果** | turns 的 `baseTree / headTree / changes` | 每次查看都要重新 git diff |
| **关联** | session_files、session_refs | 回答不了「这个 PR 被哪些会话讨论过」「这个会话改过哪些文件」 |
| **检索** | search_index、checkpoints | 只能全文扫描，或让模型读全部原文 |

### 「不读全量原文」是什么意思

```
500 个会话 × 每个 200 KB 原文 = 100 MB
```

UI 要弹出「最近的会话列表」（有哪些、标题、什么时候更新）：

| 做法 | 要读多少 |
|---|---|
| 读原文 | 打开 500 个文件、解析 100 MB |
| 读元数据 | 读 `sessions` 表 / `chats.json`：几 KB 就有 500 行的标题、时间、cwd |

**「读全量原文」不是「多读一点」，而是「为了回答一个列表问题，不得不把 100 MB 过一遍」。** 元数据是索引卡：

| 问题 | 读原文 | 读元数据 |
|---|---|---|
| 列表 | 扫全部文件取标题/时间 | 查 `sessions` 的 `updated_at` |
| 搜索 | 逐字扫 100 MB | FTS `MATCH` → 命中几条 |
| 关联（改过某文件的会话） | 读每条命令 | `session_files WHERE file_path = ?` |
| 变更（这一问改了哪些文件） | 重新解析命令 / 重跑 git diff | `turns.changes` 已算好 |

Copilot 的 `idx_session_files_path` 就是为「按文件反查会话」建的。

### 派生 vs 不可重建

| 类型 | 例子 | 丢了怎么办 |
|---|---|---|
| **派生 / 可重建** | `search_index`、`turns.changes`、`checkpoints` | 重算（FTS 可 reindex） |
| **状态机 / 不可重建** | `lifecycle.outcome`、`receipts.handled`、job `lease` | **不能丢**——丢了会重复发通知、重复执行、重复计费 |

最值得记住的一点：**很多人把元数据统当成「能用就用、丢了再算」的缓存，但 lifecycle / receipt 记录的是「已经做过什么」的事实**，必须落盘、写入要幂等。

## 5. agent 怎么知道有元数据

| | pi / thinkrail | Copilot |
|---|---|---|
| 元数据给谁用 | **宿主 / UI**（`historyIndex`、`search.query`） | **既给 UI，也给 agent** |
| agent 知道吗 | **不知道**：工具只有 `read_file` / `run_command` / 搜索类；看不到 `session-lifecycle.json` 的 schema，也没有「查元数据」工具 | **知道**——两条途径都用上了 |
| 途径 | — | ① **工具** `copilot_sessionStoreSql`（只读 SQL）；② **skill** `chronicle`（列含义、查询模式） |

**答案是：不是「只有提示词」也不是「只有工具」，而是「工具给能力 + skill 给用法」。**

三种给法的取舍：

1. **只给 UI**（pi）：最省；模型想用就缺能力。
2. **给工具 + 给 skill**（Copilot）：能力在工具，知识在 skill——分开是对的。
3. **写进 system prompt**：最差，schema 一变就改 prompt，且占 token。

推论：**元数据必须有人知道怎么用，否则等于没存。** 如果给自己的 agent 加「记得我们以前聊过 X」，需要的是第 2 种：一个只读查询工具 + 一份说明文档。缺工具，模型只能 `read_file` 盲翻；缺说明，有工具也不会正确用。

## 6. 幂等与加锁

### 在 pi / thinkrail 里真实存在的

| 机制 | 出处 | 挡什么 |
|---|---|---|
| `SessionReceipts.handledCompletionBySession` | `persistence.ts` | 同一 completionId 的完成回执只处理一次 |
| pi-dag `commandId` + 重放回执 | `pi-dag/SPEC.md`（"Changed payload under an accepted id fails"） | 同命令重复提交只认第一次 |
| pi-dag `expectedVersion`（CAS） | `dag_edit` / `dag_control` | 并发改同一张图，版本对不上拒绝 |
| `claimItemReview(sessionId, itemId)` | `planReviewQueue.ts` | 同一步骤正在审时再调抛 "This step is already being reviewed." |
| `git push --force-with-lease` | `pr/reviewActions.ts:258` | 远端 ref 被别人改过就拒绝推 |
| `withReviewLock` / `onPlanChain` | `requestReview.ts` / `planReviewQueue.ts` | **进程内锁** |
| `already running` 检查（clone / MCP 登录） | `projects/clone.ts:232`、`agent/mcpSignIn.ts:239` | **进程内** |
| pi-dag `ownership.ts` | `persistence/ownership.ts` | **跨进程**（唯一一处） |

pi-dag 的跨进程锁值得一看：

- `publishExclusive`（`files.ts:155`）：先写临时文件，再 **`link()` 硬链接到目标路径**；目标已存在就 `EEXIST` → 返回 `false`。这是原子的「不存在才创建」。
- 所有权记录 `1.json`、`2.json`… 带 `{ host, pid, token(64 hex) }`，**带 generation** 递增。
- 判活 `provenDead`：`host === hostname` + `process.kill(pid, 0)` 捕 `ESRCH`——只在同机能证明进程死了。
- 抢不到报 `resource-in-use`；`assertOwner` 每次操作复核 generation / owner / token；释放 `<n>.released` 也是 exclusive。

但：**只有 pi-dag 有，而它没被 ThinkRail 接入**。对主线产品来说，跨进程锁等于没有。

### 看起来像锁但不是

- `writeJsonAtomic`（`persistence.ts:158`）与 `pi-todos/core/store.ts:479` 的 tmp + rename：保证**文件不写坏**，不保证两个进程的 read-modify-write 不互相覆盖（lost update）。
- `SessionLifecycle`、review 的 `autoCycles` 是乐观并发的雏形，但没有 CAS 校验。

### Copilot

没有 agent 层的锁 / 幂等键，靠 SQLite 自己：

| 事实 | 出处 |
|---|---|
| `PRAGMA journal_mode = WAL`、`busy_timeout = 3000`、`foreign_keys = ON` | 建库处 |
| 唯一约束：`UNIQUE(session_id, turn_index)`、`UNIQUE(session_id, checkpoint_number)`、`UNIQUE(session_id, file_path)` | `_ensureSchema` |
| `ON CONFLICT(...) DO UPDATE` upsert（sessions / turns / checkpoints / files） | 写库语句 |
| `PRAGMA locking_mode = EXCLUSIVE` | 一个 `ExternalIngestIndex` 库 |

含义：WAL + busy_timeout 让并发写不互相破坏；UNIQUE + upsert 让重复写不产生重复行（某种意义的幂等）。但**没有「这个任务已经被谁领了」的 claim / lease**。

### 汇总

| | 幂等 | 进程内锁 | 跨进程锁 |
|---|---|---|---|
| **pi / thinkrail** | 有（receipt / commandId / CAS / claim） | 有（review lock、串行链、Set） | **只有 pi-dag**（未接入） |
| **Copilot** | 靠 SQLite 唯一约束 + upsert | 无（靠单进程 / 数据库） | 无（只有一个库用 `EXCLUSIVE`） |

准确说法：**有局部的幂等（pi-dag 那套是完整设计），但没有全局统一的锁 / 幂等框架；跨进程这一层在主线产品里是缺的**——因为两家都没有调度器 / 多 worker 消费，撞车只发生在「用户开了两个实例」这类边缘情况上。

## 7. 「同一任务两个进程同时跑」什么情况下才成立

先理清：「同一个任务」得先有身份（同一 id，或能算出同一键的自然字段），否则两个进程各跑各的、互不知情。

在 pi / Copilot **现状**下，真正有代码证据的冲突只有两类：

| 场景 | 已有防护 | 局限 |
|---|---|---|
| 用户点「审这一步」的同时 worker 调 `request_review` | `claimItemReview` 抛 "This step is already being reviewed."；`enqueuePlanReview` 按 `itemKey` 去重 | **进程内 Set**，跨进程不成立 |
| 桌面 app + CLI 同时打开同一工作区；两个实例；滚动更新旧实例未停 | pi-dag `ownership.ts` 的 generation 拒绝 `resource-in-use` | 只覆盖 pi-dag，且「one process controls each DAG」是**规定**而非解决 |

如果真的要**做定时任务 / 调度器**，才会出现这些并发形态【推】：投递两次（队列重投、HTTP 重试、misfire 补跑、定时与手动重叠）、多入口（按钮 + 工具 + cron + 另一个聊天）、身份不稳定（标题改了被当成新步骤——`pi-todos` 自己承认 "a rename reads as a new step"）、磁盘所有权只在进程内检查、失败后重来（已做但未记账的窗口 → 不确定 dispatch）、fork 两个会话撞车、并发 read-modify-write 同一 JSON。

对应治法【推】：

| 手段 | 挡哪类 | 现有例子 |
|---|---|---|
| 幂等键（taskId / commandId / runId） | 投递两次 | `commandId`、`handledCompletionBySession` |
| 回执 / 去重表 | 重复提交、恢复后重跑 | `SessionReceipts` |
| claim / lease（带租期） | 同一时刻两个都在跑 | `claimItemReview`（进程内）、pi-dag 所有权文件（跨进程） |
| 带 generation 的所有权文件 | 两个宿主进程 | `ownership.ts` |
| CAS / `expectedVersion` | 并发改同一状态 | `dag_edit`、`git --force-with-lease` |
| 唯一约束 | 写入重复 | Copilot `UNIQUE(...)` |
| 串行链 / 单消费者 | 广播给多个实例 | `onPlanChain` |

**在现状下它不是被系统化处理的问题**——没有队列、没有调度器、没有投递重试。把分布式系统的通用清单套到 pi / Copilot 头上是不对的；那些是从「要做调度器」这个设计问题里生出来的。

---

[← 上一篇：沙箱与隔离](./05-sandbox.md) · [目录](../README.md) · [下一篇：计划、子代理与 DAG →](./07-planning-and-orchestration.md)
