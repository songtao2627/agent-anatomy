# 17 · 对新开发 agent 的启示与展望

## 结论

- 一句话：**循环只有 150 行，剩下的都在「状态如何被拥有、事件如何被锚定、上下文如何不被破坏、变更如何可回溯」上。** 新 agent 的竞争力不取决于循环写得多好，而取决于这几层设计得有多稳。
- 可直接照抄的 10 条做法里，最硬的三条是：**事件流是唯一轴心**、**`agent_settled` 才是结束信号**（`agent_end` 后可能还有重试 / 压缩 / 续轮）、**上下文注入必须尊重 prompt 缓存**。
- 展望（【推】）：竞争点从「循环与提示词」转向「**状态与治理**」；快照 + 操作日志会合并成统一时间线；自省与检索会从附加项变成标配；知识层向「编译期 + 显式关系 + 时间语义」走（[12](./12-llmwiki.md)、[13](./13-llmwiki-engine-draft.md)）。

## 一、启示：可直接照抄的做法

### 1. 把「事件流」定为唯一轴心

分层的接口是事件，不是函数调用。pi 的对外契约是 `agent_start / message_update(partial) / tool_execution_update / agent_settled`；Copilot 是 request + streaming parts。**先定义事件，再让宿主 / UI / 存储全部订阅事件**——这样 UI、存储、分析器都能替换，内核不用动（ThinkRail 正是靠这一点让宿主可换，见 [16](./16-harness-layers.md)）。

### 2. 「谁拥有状态」写进文档，别含糊

pi 的 `AGENTS.md` 那句 **"`pi` owns state. The host exposes what pi reports rather than recomputing cost, stats, or state"**【查】值得抄。新 agent 最常见的坑：宿主和内核同时维护一份会话状态 → 一旦压缩、重试、续轮，两边就对不上。

### 3. 区分「attempt 结束」和「run 稳定」

`agent_settled` 是唯一可靠的结束信号；`agent_end` 后面可能跟着重试、压缩、队列续轮（【查】`agentSessionManager.ts:1555-1600`）。若把「模型返回了就收工」当结束，会在上下文溢出 / 压缩重试时把活干一半。**要给一个 `before_settle` 钩子，允许返回 `{continue:true}`**——后台任务完成、队列有输入时续一轮（[09](./09-ending-and-streaming.md)）。

### 4. 上下文设计要为「缓存」着想（这是新的架构约束）

- 注入 prompt 优先写**命名 section**（`systemPromptOptions.sections["…"]`），它只是那块 diff；返回整段 `systemPrompt` 会让 prompt cache 整体失效（`spec-graph/SPEC.md:80`）。
- **首轮渲染的东西冻结**：Copilot 把 global context（含 memory）渲染进 turn 0 的 `IL{renderedGlobalContext, cacheKey}` 冻结复用，历史轮 `SS{}` 冻结。
- 设 `cacheBreakpoint`，并按 provider 走对的形式（anthropic / gemini / openrouter → `cache_control`；否则 `copilot_cache_control`）。
- 这一条会**限制「动态塞上下文」的冲动**：动态内容尽量放到工具结果或尾部消息，而不是开头（[11](./11-memory-and-prompt-cache.md)）。

### 5. 元数据拆两类，别混为一谈

| 类 | 例子 | 丢了怎么办 |
|---|---|---|
| 派生可重建 | `search_index`、`turns.changes`、checkpoint 摘要 | 重算 |
| **状态机不可重建** | `lifecycle.outcome`、`receipts.handled`、job lease | **不能丢**，丢了会重复执行 / 漏收尾 |

并且要**容忍损坏**：`loadSessionMetadata` 解析失败返回 `set-aside` 另存，不能因为一个坏文件弄崩程序（[06](./06-metadata-and-idempotency.md)）。写文件用 tmp + rename 原子落盘。

### 6. 「不阻塞 turn」靠后台命令 + 完成注入

长任务（dev server、watch、编译）走 `background_command`，只有执行器结算才算终态；完成事件在 `turn_end / agent_before_settle` 时 flush。**外部脚本唤醒**那套已经证明可行：终端完成通知以**系统发起的 steering request**（`isSystemInitiated:true`）注入，不是伪造 user 消息——不要造假的用户输入（[08](./08-communication-and-wakeups.md)）。

### 7. 可恢复性要分清「快照」和「操作日志」

- **快照（state-oriented）**：git tree / `write-tree`，用于「这轮改了什么、可 diff」；不动 HEAD / index → 历史零污染。代价：悬空对象会被 gc，老记录读不回（要设计退化路径，如 pi 的 `turnGone` 退回 All changes）。
- **操作日志（operation-oriented）**：VS Code 的 `_checkpoints + _operations + epoch`，用于「跳到任意时刻、可 redo」；代价：依赖操作序列能重放、外部修改不可见。
- **两家各占一半**（pi 有 tree 快照没恢复；Copilot 有编辑 checkpoint 没 tree）。**新 agent 应把两类都放进 L4**，这一块目前是行业空白（[14](./14-checkpoints.md)）。

### 8. 给 agent 的「自省」通道 = 只读工具 + skill

Copilot 的 `copilot_sessionStoreSql`（只读 SQL，黑名单拦写操作）+ `chronicle` skill 是范例：**工具给能力、skill 给用法**，表结构契约写在 skill 里。不要把 schema 塞进提示词，也不要给写权限（[15](./15-self-description-and-maintenance.md)）。

### 9. 自描述 + 自维护 = 文档与代码同源

ThinkRail 的 spec-graph 是可复用的配方：`SPEC.md` 放在代码旁边（frontmatter `id / type / title`，`parent` 成树、`depends-on / references` 成图）→ **派生只读索引**（每次读按 `(mtimeMs, size)` 重校验，不存权威状态）→ always-on rule 注入「改了边界必须连着改 spec」→ 校验门禁（`spec_validate` + CI 对齐 barrel 导出）。**新 agent 可以把这个模式套到任何「需要 agent 自己维护的文档」上。**

### 10. 扩展点的形态：hooks + skill + MCP，别做「覆盖物」

pi 的扩展能挂 `before_agent_start` 的命名 section、能注册工具、能注册 skill；Copilot 是 extension + agent + skill + hook + MCP。**不要开放「覆盖整段 system prompt」的扩展点**——它既破坏缓存，也让第三方扩展互踩。

## 二、明确的坑（别踩）

| 坑 | 教训 |
|---|---|
| 用工具参数当「改了什么」的真相 | ThinkRail 的 SPEC 明写 *"Snapshots, not tool arguments"*——shell 写入、formatter、生成器都不走工具参数 |
| 把并发交给运气 | 两家真正的跨进程锁只有 pi-dag 的 `ownership.ts` 一处；写必须先落 journal 再后台处理（CROW：同步等要 16s，先落盘 8ms） |
| 压缩后忘了「挂回去」 | pi 压缩会把已加载 skills 正文摘要掉，ThinkRail 用 `skillCarryover` 补注入；压缩 ≠ 删历史（`displayTranscript` 保留显示） |
| 让模型自己维持纪律 | gist 评论区实践共识：引用由代码打、日期由代码加、source 只追加——"server enforces the things models forget" |
| 把元数据当纯缓存 | lifecycle / receipt 是「已做过什么」的事实，必须落盘且写入幂等 |
| 本地文件即真相，直接上云 | 单进程文件锁 / 无副本 / 无租户——云化要**翻转**成「云是真相、本地是缓存」（segment + lease + 队列） |

## 三、展望

【推】五条方向判断：

1. **harness 的竞争点从「循环与提示词」转向「状态与治理」**。循环 150 行人人都能写；接下来拉开差距的是恢复语义、幂等、并发、审计这些「没人愿意测」的东西。
2. **可恢复性会变成标准能力**。快照 + 操作日志目前各占一半，下一步一定会出现统一的时间线模型（epoch + tree 双轨），把「轮粒度可 diff」与「交互粒度可 undo」都放进同一层。
3. **上下文纪律会被提示词缓存逼成硬约束**。命名 section、首轮冻结、`cacheBreakpoint` 这类做法会从「优化」变成「默认设计」；动态注入的空间会明确收缩。
4. **自省与检索会从「附加项」变成「标配」**。agent 读自己的 session、读自己的元数据（只读 SQL + skill 契约）已经是 Copilot 的既有能力；下一步是**跨设备 / 跨 agent 的会话存储**（chronicle 的本地缓存 + 云端真相模式）。
5. **记忆 / 知识层会向「编译期 + 显式关系 + 时间语义」走**。RAG 的查询时检索正在被 llmwiki 式的「编译一次、持续维护」补强（Karpathy gist + 三个实现），缺口仍是：**变更事务、带类型的关系、可审查的写入、以及一个能承载这些的引擎**。

## 四、给新 agent 的最小清单（如果今天开工）

- [ ] 定义事件流 + `agent_settled` 语义 + `before_settle` 可续轮钩子
- [ ] 明写「谁拥有状态」，宿主只 expose 不 recompute
- [ ] prompt 用命名 section + 首轮冻结 + `cacheBreakpoint`
- [ ] 元数据分「可重建 / 不可重建」，后者 tmp + rename 原子写 + 幂等 receipt
- [ ] 工具层：后台命令不阻塞 turn；完成注入走系统发起请求，不伪造 user 消息
- [ ] 自省：只读查询工具 + skill 契约（别给写权限）
- [ ] 执行边界：进程内 hooks + skill + MCP，不开放整段 prompt 覆盖
- [ ] 变更记录：先上 git tree 快照（diff 用），把「操作日志 + epoch」（撤销用）列进 v2——这两块目前没人做全

---

[← 上一篇：harness 分层：七层与三条横向件](./16-harness-layers.md) · [目录](../README.md) · [下一篇：与微软 AI Agents for Beginners 的分工对照 →](./18-microsoft-course-comparison.md)
