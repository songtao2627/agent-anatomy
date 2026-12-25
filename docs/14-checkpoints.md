# 14 · checkpoint：可恢复的编辑检查点、操作日志与 git 快照

## 结论

- **「checkpoint」在两家指的是三件不同的东西**：VS Code 的 **Restore Checkpoint**（可恢复的编辑检查点）、Copilot chronicle 的 `checkpoints` 表（LLM 摘要，还原不了文件）、ThinkRail / pi 的 **turn / compaction checkpoint**。
- **VS Code 的编辑检查点不是文件副本**：以 **operation log 为真相、epoch 为坐标、按需 replay 出内容**；恢复 = 按方向重放文件操作 + 重建文本 + **截断聊天历史**。
- **与 git 像但本质不同**：git 是**快照**（commit → tree → blob，取状态即可）；checkpoint 是**操作日志**（baseline + ops 重放），正确性依赖 ops 序列完整。
- **ThinkRail 是 git 快照，但拍的是 tree 对象**（`git write-tree`），用途是 **diff / 记录**，**没有**回滚到某个 turn；**pi 本体没有文件级快照**（只有 compaction checkpoint）。
- **tree 是内容、commit 是历史节点**：commit 对象里就是「tree 指针 + parent + 元数据」；tree 比 commit 更底层，commit 里其实有 tree。

## 1. 三种 checkpoint，先分清

| | Chat 编辑 checkpoint | chronicle `checkpoints` 表 | ThinkRail turn / compaction |
|---|---|---|---|
| 粒度 | 每个 request（+ undoStop） | 每 session 第 N 个 | 每 turn / 每次压缩 |
| 存什么 | edits 列表 + before/after 内容 URI + diff | LLM 摘要 7 个字段 | git tree oid + changes；`firstKeptEntryId` + systemMessage |
| 能不能还原 | ✅ 回滚编辑 + 截断会话 | ❌ 只读检索 | ✅ 可 diff、回退到 baseTree；上下文可重建 |
| 定位 | 交互级撤销 | 跨会话知识索引 | 变更记录 / 上下文恢复 |

### 1.1 chronicle 的 `checkpoints` 表：不可还原文件【查】

- 建表（`extension.js:5852`）：`checkpoint_number, title, overview, history, work_done, technical_details, important_files, next_steps, created_at`，`UNIQUE(session_id, checkpoint_number)`。
- 写入 `insertCheckpoint`（`extension.js:5904-5913`）：幂等 upsert，只覆盖非空字段（`COALESCE(excluded.X, X)`），6 个字段各写一行进 `search_index`（`{session}:ckpt:{n}:checkpoint_overview`）。
- **bundle 里只找到定义，没找到调用方**：常规元数据同步只写 `sessions / files / refs / turns`。所以这张表要么由外部 / 云端 chronicle 路径填充，要么是遗留；按 [06](./06-metadata-and-idempotency.md) 的分法它属于「派生、可重建」，**不能用来还原文件**。

### 1.2 ThinkRail 的两种 checkpoint【查】

- **turn checkpoint（文件维度）**：`agent_start` 拍 `baseTree`、`agent_settled` 拍 `headTree`（`packages/server/src/turns/turns.ts:76-88`），存进 `turns.json`，每 workspace 只留 30 条（`TURNS_PER_WORKSPACE = 30`）。详见第 4 节。
- **compaction checkpoint（上下文维度）**：会话 `.jsonl` 里 `type:"compaction"` 条目带 `firstKeptEntryId` + `systemMessage`（`pi-delegation/history.ts:217,291`），是上下文起点，与工作区文件无关。

## 2. VS Code 编辑检查点：operation log + epoch

可恢复的编辑检查点（命令 `workbench.action.chat.restoreCheckpoint`，tooltip「Restores workspace and chat to this point」）**不保存文件副本**。它按「epoch（时间点）」记录每一次编辑操作，再根据操作和基线重放来重建内容。

### 2.1 数据模型

```js
// 时间线（ChatEditingSession 内部）
_checkpoints:    [{ checkpointId, requestId, undoStopId, epoch, label, description }]
_operations:     [{ type: "create"|"delete"|"rename"|"textEdit"|"notebookEdit",
                    uri, oldUri/newUri, requestId, epoch,
                    edits?, initialContent?, finalContent?, cellEdits?, cellIndex? }]
_fileBaselines:  Map<`${uri}::${requestId}`, { content, epoch, telemetryInfo }>
_currentEpoch:   number
```

- 初始化时建一个 `createCheckpoint(..., "Initial State", "Starting point before any edits")`。
- **checkpoint 只是一个 epoch 标记**；文件状态由 baseline + 该 epoch 之前的 operations 推算。
- baseline 记录「某文件在某轮的起始内容」（`recordFileBaseline`），每个 `(uri, requestId)` 只记一份。
- `undoStopId` 是一轮内的子停顿（同一请求内多次编辑各形成一个 stop），对应「每次工具调用一个 undo stop」。

### 2.2 记录：epoch 递增与分支截断

- 新建修改条目时注入 `recordOperation`：`operation.epoch = this._timeline.incrementEpoch()`。

| 操作 | 记录什么 |
|---|---|
| `textEdit` | `edits`（由 `computeEditsFromSnapshots` 算出） |
| `notebookEdit` | `cellEdits` |
| `create` | `initialContent`（创建前的内容） |
| `delete` | `finalContent`（删除前的内容） |
| `rename` | `oldUri` / `newUri` |

- 每次 `recordFileOperation` 把 `_currentEpoch` 推进到 `op.epoch + 1`，并过滤掉 `epoch >= currentEpoch` 的 checkpoints 与 operations → **撤销后再发新请求 = 开新分支**（旧 redo 分支被截掉，不可重做）。
- 持久化保存 `{checkpoints, currentEpoch, fileBaselines, operations, epochCounter}`，可整块回填（`getStateForPersistence` / `restoreFromState`）。

### 2.3 读内容：虚拟 URI + 按需重放

- `getSnapshotFileURI(...)` 生成 `scheme = "chat-editing-snapshot-text-model"` 的虚拟 URI，query 带 `{session, requestId, undoStop, scheme, authority}`。
- `provideTextContent(uri)` → `getSnapshotModel(...)` → `_timeline.getContentAtStop(...)`：

```
getContentAtStop(requestId, path, stop)
  → epoch = checkpoint.epoch（或 stop 里的数字）
  → _findBestBaselineForFile(uri, epoch, requestId)   // 从后往前找最近 baseline：
       遇到 create → 用 initialContent
       遇到 rename → 用旧 uri 递归找 baseline 再重放
       否则用 _fileBaselines[uri::requestId]
  → _getFileOperationsInRange(uri, baseline.epoch, epoch)
  → _replayOperations(baseline, ops)                  // 逐条 apply textEdit / notebookEdit
  → 返回 exists ? content : undefined
```

- diff 视图里的「原始 / 修改后」是**按需**用 baseline + 操作重放临时 `ITextModel`。
- 时间线只存操作与少量内容（create 的 `initialContent`、delete 的 `finalContent`），不存整份副本。

### 2.4 恢复：`_navigateToEpoch(targetEpoch)`

```
_navigateToEpoch(targetEpoch):
  cur = _currentEpoch
  1) _applyFileSystemOperations(cur, targetEpoch)
       · 范围：正向（redo）取 [cur, target)，反向（undo）取 [target, cur)
       · 排序：正向按 epoch 升序，反向按 epoch 降序
       · 逐条执行：
            create  → 正向 createFile(initialContent)；反向 deleteFile
            delete  → 正向 deleteFile；反向 createFile(finalContent)
            rename  → 正向 renameFile(old→new)；反向 renameFile(new→old)
            textEdit / notebookEdit → 只把 uri 记入「待重建集合」，不直接改文件
  2) _reconstructAllFileContents(targetEpoch, 受影响集合)
       · 每个 uri: 找 baseline + replay 到 targetEpoch → 存在则 setContents，不存在跳过
  3) _currentEpoch = targetEpoch
```

命令层：弹确认 → `cancelCurrentRequestForSession(session, "restoreCheckpoint")`（正在跑的请求先取消）→ `restoreSnapshot(...)`；开启了 `chat.undoRequests.restoreInput` 时会把 `messageText` 与附件回填输入框。另有 `workbench.action.chat.undoEdits`（「Undo Requests」，`Ctrl+Z`）走「撤销到上一个检查点」的路径。

### 2.5 agent-host 会话：另一套控制器【查】

`AgentHostSnapshotController` 用**请求粒度**的 checkpoint：

- `ensureRequestCheckpoint(requestId)`：若 `_currentCheckpointIndex` 不在末尾，先 `splice(currentIndex + 1)` 截掉重做分支，再 push `{ requestId, edits: [], turnEditsResolved: false, seenToolCallIds: new Set }`。
- 每条 edit = `{kind, resource, originalResource, beforeContentUri, afterContentUri, undoStopId, diff}`；`addToolCallEdits` 只在 tool call 状态为 `completed` 且 `toolCallId` 首次出现时记录（`seenToolCallIds` 去重）。
- 恢复前：`_resolveCheckpointEdits` 补齐未解析的编辑 → `checkpointReview.prepareRestore(...)` → 检查 working copy 是否 dirty（有未保存修改就报错）→ 逐个 `_writeCheckpointContent`。
- 写回按 kind 分派（before = 撤销，after = 重做）：

| kind | before（撤销） | after（重做） |
|---|---|---|
| create | 删除文件 | 写回 `afterContentUri` |
| delete | 写回 `beforeContentUri` | 删除 |
| rename | 移回原路径 + 写回 `beforeContentUri` | 移到新路径 + 写回 `afterContentUri` |
| edit | 写回 `beforeContentUri` | 写回 `afterContentUri` |

- 写前比对内容（相同则跳过）、删不存在的文件按「已达成目标」处理；全过程用 `_undoRedoSequencer.queue(...)` 串行化；失败汇总后抛错。
- `reconcileHistoryCheckpoints(historyRequestIds)`：chat 历史变了（regenerate、删消息）→ 重排 `_checkpoints` 并修正 `_currentCheckpointIndex`。

### 2.6 边界与限制

- **只覆盖 chat editing 路径的编辑**（编辑工具、流式编辑、outer-edit 提交的）。终端 `rm`、`git checkout`、外部编辑器改的文件不会进 `_operations`——恢复不会还原它们。
- **正确性依赖重放**：baseline + ops 必须能完整重放；中间有外部修改时重放结果与磁盘不符（靠 dirty 检查 / 确认弹窗兜）。
- **粒度是 request + undoStop**，不是字符级；跨请求撤销/重做按 epoch 顺序整体重放。
- **记忆占用**：不存整份文件，但 delete 存 `finalContent`、create 存 `initialContent`，长会话仍会积累；持久化会保存整条时间线。
- **恢复连带截断聊天历史**（"restores workspace and chat"）——这是和 git 最大的行为差异。

## 3. 与 git 的对比：快照 vs 操作日志

一句话：git 是**状态导向（state-oriented）**——commit 指向完整 tree → blob，恢复 = 把 tree 取出来；checkpoint 是**操作导向（operation-oriented）**——baseline + ops，恢复必须**重放**。数据库类比：git 像 checkpoint 快照，VS Code 这套像 **redo/undo log** 或**事件溯源**。

| | git | chat 编辑 checkpoint |
|---|---|---|
| 存储模型 | commit → tree → blob，**内容寻址**、去重 | baseline 内容快照 + ops + epoch |
| 真值 | tree（完整状态） | baseline + ops 重放推导 |
| 时间坐标 | commit hash，**DAG**，可 merge / rebase | `epoch` **计数器**，线性 |
| 恢复代价 | O(取 tree)，固定 | O(replay 全部 ops)，随操作数增长 |
| 粒度 | 人手动 commit / 文件级 | 每次编辑或工具调用（request + undoStop） |
| diff | `git diff treeA treeB` | 拉两个 epoch 的内容建临时 model 再 `computeEdits` |
| 撤销后走新路 | 新建 branch（旧 commit 还在，可合并） | `splice(currentIndex+1)` **截断**重做分支（线性，无合并） |
| 外部修改 | `git status` 能察觉 | **不知道**——终端、外部编辑器的改动不进 `_operations` |
| 内容去重 | 同内容同 hash 只存一份 | 无 |
| 恢复是否连带历史 | 不影响（git 管文件不管聊天） | **同时截断聊天历史** |

**两处值得记住的差异**：

1. **恢复路径不同**：git 恢复 = `checkout <tree>`（快照替换，不关心怎么来的）；checkpoint 恢复 = 反向/正向执行 create/delete/rename + 对 textEdit 涉及的文件按 target epoch 重放。
2. **VS Code 为什么不用 git**【推】：① 非 git 仓库也要能撤销；② 不能让用户 / 模型每轮 `commit`；③ 恢复要能回滚**未提交**的中间状态，还要连带截断聊天、回填输入框——git 管不到聊天记录。

## 4. ThinkRail 的 turn 快照：只拍 tree，不 commit【查】

| 问题 | 事实 |
|---|---|
| 是 git 快照吗 | 是，但快照的是 **tree 对象**，不是 commit |
| 触发点 | 监听 pi 事件：`agent_start` 拍 `baseTree`，`agent_settled` 拍 `headTree`（`packages/server/src/turns/turns.ts:76-88`） |
| 怎么拍 | `snapshotWorktree`（`packages/server/src/git/snapshot.ts:13-37`）：把**真实 index 复制到临时 `GIT_INDEX_FILE`** → `add -u` → `add -A`（排除 `**/.DS_Store`）→ `git write-tree` → **tree oid**；**不碰 HEAD、不碰真实 index、不碰 reflog** |
| 存哪 | `turns.json` 的 `TurnChangeSet{ startedAt, settledAt, baseTree, headTree, changes[] }`，每 workspace **只留 30 条** |
| 用来做什么 | `turnScope` 变成 `kind:"turn"` 的 git diff scope → Changes 侧栏「这一轮改了什么」= `git diff baseTree headTree`；SPEC 决策原话 **"Snapshots, not tool arguments"**（shell 写入、formatter、生成器都不经过工具参数） |
| 有什么边界 | **Trees, not commits**：悬空 tree 会被 `git gc` 清掉 → 很老的 turn 可能解析失败（`UNKNOWN_COMMIT`），Changes 侧栏退回 *All changes*（`changes.panel.turnGone`） |
| 能回滚到某个 turn 吗 | **不能**。contracts `SPEC.md:1294` 明确写的是 "no … worktree rollback on the wire"——turn 快照服务于 diff 与记录，不是 restore checkpoint |

**pi 本体没有文件级快照**（`pi-compatibility.md:584, 623`）：pi 的「checkpoint」指 compaction checkpoint（`firstKeptEntryId` + `systemMessage`）；出现的 `snapshot` 全是内存/状态快照（`RunSnapshot`、`DagSnapshot`、`BackgroundCommandSnapshot`）。会话模型是 **append-only jsonl + 分支**，压缩就是切一个新起点。

### 三家对照

| | ThinkRail | pi（上游） | VS Code Copilot |
|---|---|---|---|
| 文件快照 | ✅ git tree（`write-tree`，轮粒度，tree oid） | ❌ | ❌（`_operations` 重放） |
| 上下文 / 会话 checkpoint | compaction 条目（jsonl） | 同左 | chat 历史 + chronicle `checkpoints` 摘要表 |
| 可恢复文件到中间点 | ❌（只 diff，不回滚） | ❌ | ✅（request + undoStop） |
| 时间轴形态 | 线性 turn 记录（最多 30 条） | 线性 jsonl | epoch 时间线 + 截断分支 |
| 恢复机制 | 无（读 tree 算 diff） | 无 | replay operations → 写文件 → 截断聊天 |

**「git 快照」在 ThinkRail 是真的，但目的相反**：一个冻结「你改了什么、能对比」，一个支撑「你可以跳到任意时刻、能 redo」。pi 本体连前者都没有，那是 ThinkRail 的 `server/turns` 加上去的。

## 5. tree 与 commit：tree 更底层，commit 里有 tree

git 四种对象：

| 对象 | 存什么 | 类比 |
|---|---|---|
| **blob** | 文件内容（不含文件名） | 一页内容 |
| **tree** | 目录清单：每项 `mode type oid name` | 一个**文件夹的快照** |
| **commit** | `tree` 指针 + `parent` + 作者 / 时间 / 签名 + message | **历史节点** |
| tag | 指向某对象的标注 | 标签 |

`d:\home\thinkrail` 的真实例子（HEAD `212c0d23`）：

```
# commit 对象：一个 tree 指针 + 元数据与历史
tree 9c8418602a9ce55af52d5e05d586e6a02f5f8f3b
parent 5a8cedb47ec26d665df43c509a8d2812b6c5711f
author Rinat S <...> 1797976496 +0000
gpgsig -----BEGIN PGP SIGNATURE-----

# tree 对象：目录内容本身（每项 mode type oid name）
040000 tree 2586cf3f...   .agents
100644 blob ccba70b7...   .gitattributes
040000 tree 79df6789...   .github
```

关系：**commit → 根 tree → 子 tree → blob**（tree 递归嵌套，等价于整个工作区快照）。**commit 只是把 tree 挂进 DAG 并盖章**。

| | tree | commit |
|---|---|---|
| 身份 | 内容哈希：**同内容必同 oid**（天然去重） | 含时间 / 作者 / 父，同内容不同 commit |
| 有历史吗 | ❌ 纯快照，没有 parent | ✅ `parent` 成 DAG，有 reflog / branch |
| 谁生成 | `git write-tree` | `git commit-tree <tree> [-p parent] -m ...`（`git commit` 一步做完） |
| 改 HEAD / index 吗 | ❌ 不碰 | ✅ 写 commit、移 branch、动 reflog |
| 能否 diff | ✅ 任意两个 tree 都能 `git diff A B` | 也可以（比的是各自的 tree） |
| 生命周期 | 悬空 tree 只占对象存储，`git gc` 会清 | 被 branch / reflog 引用，一般长期留 |
| 空目录 | ❌ 不记录 | — |
| 子模块条目 | — | mode `160000` 的 tree 条目里存的就是 commit oid |

**为什么 ThinkRail 只拿 tree**：`snapshotWorktree` 只跑 `git write-tree`、**不 `commit-tree`**——不动 HEAD / index / reflog（用户历史零污染）；不需要 author / message / 签名（一个 turn 拍两张，很快）；任意两张 tree 直接 `git diff`；代价是悬空 tree 会被 gc 清掉，所以 SPEC 里写了「很老的 turn 可能 `UNKNOWN_COMMIT`，退回 All changes」。

### 三个层次与几个连带事实

```
tag ──▶ commit ──▶ tree ──▶ tree ──▶ blob
                   (根)    (子目录)  (文件内容)
```

- **对象层（最底层）**：`blob` 与 `tree` 表示「内容」，**没有历史**，oid 由内容决定。
- **历史层**：`commit` 位于内容之上，把「某个根 tree + 用来串联历史的父边 + 元数据」打包。
- **命名层**：`branch / ref` 指向 commit；`reflog / HEAD` 记录指向的变迁。

| 连带事实 | 说明 |
|---|---|
| tree 可脱离 commit 存在 | `git write-tree` 产出的根 tree 在成为 commit 之前就是完整快照，可 `git diff`、可 `git ls-tree`——ThinkRail 就是这样用的 |
| commit 的父边不包含 tree 内容 | `parent` 指向 commit；内容指针只有**自己**那一个 `tree`，父 commit 的 tree 要沿着父对象去取 |
| 多个 commit 可共用同一个 tree | 只改 commit message 再提交时就是这样；反过来一个 commit 只有一个根 tree |
| 浅克隆 / 部分克隆 | 你会看到一个 commit 而它的 tree 不在本地（对象缺失），要 `git cat-file` 才拉取 |
| 子模块 | tree 里 mode `160000` 的条目存的是 gitlink（指向子模块的一个 **commit oid**），不是内容 |

一句话：**tree 是「那一刻的文件快照」，commit 是「这份快照在历史中的落点」**；ThinkRail 只想要前者，VS Code 的 chat checkpoint 连前者都不要。

## 6. 对 mini-agent 的启示

1. **想要"撤销这一轮"就记操作，不要抄文件**：baseline + ops 重放即可；但必须接受「外部改动看不见」这个代价（[06](./06-metadata-and-idempotency.md) 的派生 vs 不可重建分类决定它能不能丢）。
2. **想「这一轮改了什么」用 git tree**：`write-tree` 不污染 HEAD/reflog，两张 tree 一拍就是可 diff 的变更记录（[04](./04-storage-and-search.md) 的 Changes 侧栏就是这么来的）。
3. **恢复要连带会话**：VS Code 恢复 checkpoint 会截断聊天（"restores workspace and chat"）；「回滚文件」而不回滚 transcript 会得到状态不一致的会话。
4. **checkpoint 是个派生坐标**：它是 epoch / tree oid 的标记，内容按需重建——和 [09](./09-ending-and-streaming.md) 用全量快照替换而非 delta 是同一思路的另一面。

---

[← 上一篇：llmwiki 数据库引擎草案](./13-llmwiki-engine-draft.md) · [目录](../README.md) · [下一篇：自描述、自省与自维护 →](./15-self-description-and-maintenance.md)
