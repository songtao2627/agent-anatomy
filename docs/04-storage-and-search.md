# 04 · 会话存储、检索与云端化

## 结论

- **pi / thinkrail：文件，不是数据库。** 每会话一个 append-only `.jsonl` + 几个元数据 `.json`（原子写）；检索是「全量加载进内存 + mtime/size 缓存 + 子串匹配 + 时间预算」，没有 SQLite、没有倒排索引、没有 FTS。
- **Copilot：SQLite + FTS5 + 专有只读查询工具**（`session_store_sql`）。能力在 tool，用法在 `chronicle` skill——「工具给能力、skill 给用法」。
- 两边都**没有**「让 agent 用 shell 命令查历史」这条路；这不是硬边界，而是缺入口——同 OS 用户下 `node:sqlite` 一行就能读库。真正的边界只有 OS 权限 / 沙箱。
- 上云要同时做三件事：**真相搬到对象存储、索引异步化、执行隔离加租约**。

## 1. pi：文件即真相

### 存储

```
<agentDir>/sessions/<子目录>/<sessionId>.jsonl     ← 对话原文（append-only）
<dataDir>/chats.json                                ← 聊天式工作区
<dataDir>/session-lifecycle.json                    ← 生命周期 / outcome
<dataDir>/session-receipts.json                     ← 幂等回执
<dataDir>/turns.json                                ← 每轮改动（baseTree/headTree/changes）
<dataDir>/*.json 写入方式：tmp 文件 + rename 原子替换（persistence.ts）
```

证据：`packages/server/src/history/historyIndex.ts` 的 `listJsonl`、`extractSession`（`history/extract.ts`）。

每行一条 entry，除消息外还有 compaction、custom 等类型——**摘要作为 entry 追加，原始消息不删除**，这正是「压缩 ≠ 删历史」的实现基础。`.jsonl` 首行是 header，带 `{id, cwd}`，打开就知道属于哪里，不必解析全文。

### 为什么文件成立

| 性质 | 说明 |
|---|---|
| 追加写不损坏已有数据 | 天然适合 transcript |
| 崩溃可恢复 | 有 torn-write repair |
| 能 grep、能回放、能备份 | 文件即真相 |
| 单机几千个会话规模 | 无需索引服务 |

### 反查算法（`HistoryIndex`）

- 启动时扫描 `sessions/` 下的 `.jsonl`，解析成 `SessionRecord { sessionId, cwd, title, path, mtimeMs, size, entries }`，**常驻内存**（`Map<string, SessionRecord>`）。
- 文件变更靠 **mtimeMs / size** 检查，`REVALIDATE_MS = 2000`——每 2 秒才检查一次。
- 冷启动预算 `COLD_BUILD_BUDGET_MS = 150`，状态 **`cold → refreshing → ready`**；查询最多等 150ms，超时先返回已有结果，客户端之后轮询。
- 匹配：`matchesTerms` 做**大小写不敏感子串匹配**（`toLowerCase().includes(term)`）；`makeSnippet` 截取半径 60 字符。
- 搜索有预算：`SCAN_CHECK_EVERY = 1000` 周期性检查 `deadline.expired()`，超时返回已有结果并标 `cut.time`。

### 命中如何定位回原文

`extract.ts` 的 `EntryLocation` 专门为此设计：

```ts
{ messageIndex, anchorText, entryId, exact, toolCallId? }
```

- `entryId` 是稳定 id，`messageIndex` 只是位置；
- `exact: false` 表示指向的是「最近的可显示祖先」；
- `toolCallId` 用于无文本的消息（tool result、只含 toolCall 的 assistant 消息）；
- 测试名就是 "a transcript hit keeps its id when compaction shifts its message's index"——**压缩改了 messageIndex，但 id 仍稳定**。

## 2. Copilot：SQLite + FTS5 + 只读工具

### 存储

本地 SQLite：`sessions`、`turns`、`session_files`、`session_refs`、`checkpoints`，外加：

```sql
CREATE VIRTUAL TABLE search_index USING fts5(
  content, session_id UNINDEXED, source_type UNINDEXED, source_id UNINDEXED
);
```

写入时把每轮 `user_message + assistant_response` 拼成一行进 `search_index`，改之前先 `DELETE ... WHERE source_id = ?` 再插入（按轮 upsert）；checkpoint 的 `overview / history / work_done / next_steps` 也各作为一行。云侧另有 `chronicle.cloudListSessions` / `submitEvents` 做跨设备同步。

### 反查入口：专有工具，不是命令

工具名 `copilot_sessionStoreSql`（内部 id `session_store_sql`），描述原文：

> "Query the cloud session store containing ALL past coding sessions across devices and agents. Uses DuckDB syntax (NOT SQLite). SQL queries are read-only — only SELECT and WITH are allowed… For column details and query patterns, use the **chronicle** skill."

bundle 里有一串黑名单正则拦截 `ATTACH`、`PRAGMA`、`VACUUM`、`BEGIN/COMMIT`、`LOAD_EXTENSION`。

`chronicle` 是**内置 skill**（`resources/app/extensions/copilot/assets/prompts/skills/chronicle/SKILL.md`），契约（表名、列含义、查询模式）在 skill，执行能力在 tool。这是一个可复用的设计模式：**「怎么用」和「能怎么用」分开**。

### 对照

| | pi / thinkrail | Copilot |
|---|---|---|
| 存储 | 每会话 append-only `.jsonl` + 元数据 `.json` | 本地 SQLite（sessions/turns/files/refs/checkpoints）+ FTS5 虚表 |
| 反查给谁用 | **给人**（搜索面板 `search.query`）；agent 只能 `read_file` 翻文件 | **给 agent 的专有 tool**（只读 SQL）；会话列表另有云侧同步 |
| 反查算法 | 全量内存 + 子串匹配 + 时间预算 | SQL + FTS5 `MATCH`，只读白名单 |
| 走命令吗 | 否 | 否 |

**pi 的反查给人用（UI 搜索），Copilot 的反查给 agent 自己用（受限 SQL tool）。**

## 3. 「没给 CLI」不等于「没有通路」

「系统不给它 sqlite3 命令行」这个说法需要修正：**Copilot 给 agent 注册了只读 SQL 工具，但并没有禁止终端。** 证据与机制：

| 层 | 事实 |
|---|---|
| 工具层 | 只读 `session_store_sql` 是**便利入口**，不是唯一入口 |
| 代码层 | 读 `extension.js` 的建表语句就能拿到 schema；skill 描述里也给了表名 |
| 数据层 | 本地 agent 进程与用户同 OS 用户，能读的文件它都能读：`node:sqlite` 一行 `new DatabaseSync(path)` 即可；Python 标准库 `sqlite3`、`better-sqlite3` 同理 |
| 真正的边界 | 只有 **OS 权限 / 沙箱 / 容器**（换用户、只读挂载、禁 syscall），或根本不让进程拿到 DB 路径 |

所以只读 tool 是一种**引导性设计**：给一条正规路径、顺便挡住误写；它不构成权限边界。遇到「系统给了 A 工具」先问一句：**这个限制是硬边界，还是只是缺了入口？**

## 4. 云端化改造

### 本地能力在云端怎么失效

| 本地 | 为什么行 | 云端怎么失效 |
|---|---|---|
| 每会话 `.jsonl` append-only | 单进程、单机文件系统 | 多实例无法并发写同一文件；无事务、无副本；换机读不到 |
| SQLite + FTS5 | 单进程文件锁 | 写入互斥，单机可写；无法多副本读 |
| `HistoryIndex` 全量进内存 + mtime 轮询 | 内存和冷启动同机 | O(会话数) 的内存/冷启动随用户量增长 |
| agent 直接读写文件 | 靠 OS 用户隔离 | 多租户无隔离 |
| 会话固定在本地磁盘 | 设备即归属 | 换设备 / 多人共享先要解决「会话在哪个实例」 |

### 分层形态

| 层 | 本地现状 | 云端形态 |
|---|---|---|
| **原文（真相）** | 单个 `.jsonl` | 对象存储按**不可变 segment** 存，会话 = segment 列表 + 递增 seq；一个 segment 写完不再改 |
| **元数据** | 几个 `*.json` | Postgres 类：`sessions / turns / session_files / session_refs / checkpoints`；按 tenant 分区；索引 `(session_id, turn_index)`、`(user_id, updated_at)` |
| **全文搜索** | 进程内 FTS5 / 子串 | 后台索引器写入搜索服务（OpenSearch / Meilisearch / pg 全文 / 向量库），**异步**，最终一致 |
| **执行** | agent 跑在本机 | 每会话一个沙箱容器 + **session router + lease**：同一会话同一时刻只允许一个 writer |
| **权限** | 靠 OS 文件系统 | 所有访问走 API，按 `tenant / user / workspace` 做 RBAC，审计日志；不再靠「进程能读文件」 |
| **客户端** | 本地文件就是全部 | 本地缓存 + 增量同步（每会话记 `last_seq`），**云是真相、本地是缓存** |

Copilot 已给出混合参考：本地 SQLite 缓存 + 云端 `chronicle` 事件存储（`submitEvents` / `listSessions` / `_reconcileWithCloud`）。要做的本质上是**把 pi 的「本地文件即真相」翻转成「云是真相、本地是缓存」**。

### 只有云端才冒出来的机制

1. **事件队列**：写路径先落队列，索引器再消费（全文搜索、聚合、统计）；写与索引解耦。
2. **租约（lease / ownership）**：同一会话同一时刻只能一个 writer，否则两个实例同时追加会乱序。
3. **游标分页 + 限流 + 服务端时间预算**：保留 pi 的 `deadline` 思路，从「客户端扫本地」改成「服务端分页返回」。
4. **热冷分层**：最近 N 天热库，老会话下沉对象存储，搜索只留索引与摘要。
5. **后台 compaction / 摘要**：从 agent 循环挪到后台任务，不占用户请求路径。

### 不该顺手换掉的东西

- **transcript = 真相、append-only、压缩只改 context**：云端更重要（审计与可回溯）。
- **只读查询入口模式**：保留「给 agent 一个受限查询入口」，只是边界从「本机 OS」换成「API + RBAC」。
- **`cold → refreshing → ready` 检索状态机**：正好用于云端异步索引。

### 渐进路径（避免一次性重写）

1. 元数据与索引先入 DB，原文搬到对象存储（执行模型不动）；
2. 写路径改成「追加 segment + 发事件」，搜索改为异步索引；
3. agent 执行进沙箱，加 router 与 lease；
4. 多租户鉴权、审计、配额。

**一句话：本地版的核心矛盾是「文件系统即数据库」；云端化不是加个数据库就完事，而是三件事同时改——真相搬对象存储、索引异步化、执行隔离加租约。**

⚠️ 需要确认的边界：云端是「团队内部共享」还是「多租户 SaaS」？前者可省掉会话路由和租约（单人单设备）；后者省不掉。

## 5. 附录：配套概念速查

### RBAC / ACL / ABAC

| 模型 | 做法 | 什么时候合适 |
|---|---|---|
| **RBAC**（Role-Based Access Control） | 用户 → 角色 → 权限；不给每个人逐个配 | 人数多、资源多、权限差异按岗位划分 |
| **ACL**（Access Control List） | 每份资源上挂一张「谁能做什么」名单 | **资源级差异大**（几个人共享一份文档、每份权限不同）时更直接 |
| **ABAC** | 按属性判断（部门、时间等 if 规则） | 云端细粒度策略 |

实际系统两层都有：RBAC 决定岗位能干什么，ACL 决定这份具体资源单独授权给谁。

### 全文搜索与最终一致性

**FTS** 靠倒排索引（词 → 文档位置），所以搜「超时」不必扫全文。**FTS5** 是 SQLite 自带的全文搜索虚表；**OpenSearch** 是独立搜索服务（分片、副本、多租户、百万到亿级）。

| | SQLite FTS5 | OpenSearch |
|---|---|---|
| 形态 | 库里的虚表，随库走 | 独立服务集群 |
| 写 / 副本 | 单机文件锁 | 多节点、多副本 |
| 规模 | 单机几千到几万条 | 百万到亿级 |
| 分词 | 中文需分词器；pi 索性用 `includes` 做子串匹配（慢但可预期） | 可配分词器 |

**最终一致性**：写原文库立刻生效，写搜索索引等一会儿。链路是「① 追加 transcript（强一致、立刻可读）→ ② 发事件进队列 → ③ 后台索引器写索引 → ④ 用户搜关键词可能暂时搜不到刚写的那条」。代价换掉的是一处最难耦合：写路径不必依赖搜索服务的可用性。三种缓解：单会话内不靠索引（直接读 transcript）、给用户索引状态（`indexing / refreshing / ready`）、当前会话走「索引结果 + 本地增量」。

顺带：pi 本地版其实已经是最终一致——`REVALIDATE_MS = 2000`，刚存完的会话索引最多晚 2 秒。

---

[← 上一篇：上下文、压缩与会话历史](./03-context-and-history.md) · [目录](../README.md) · [下一篇：沙箱与隔离 →](./05-sandbox.md)
