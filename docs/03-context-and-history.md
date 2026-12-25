# 03 · 上下文、压缩与会话历史

## 结论

- **轮数上限和上下文压缩是同一笔预算（token 上限）的两端**：没有压缩时，token 上限在暗中就是轮数上限；加上压缩，天花板才被抬高。
- **pi 主会话和 Copilot 都没有轮数上限。** pi 的 `max_turns` 只存在于子 agent 定义里。两者都选择把上限绑在**资源（token）**上，而不是绑在**次数**上。
- **压缩 ≠ 压缩会话历史。** 压缩只替换「这一次发给模型的 messages」；transcript 是 append-only 的完整流水账，压缩不动它。
- 「turn」至少有三种粒度，混用它们会误读 `max_turns` 与统计数字。

## 1. 两家的现状

| | pi / thinkrail | Copilot（VS Code 内置） |
|---|---|---|
| **压缩时机** | 自动触发：`usage.tokens >= contextWindow - reserveTokens`；另有手动 `/compact`；溢出/length 时压缩重试 | 自动触发（`triggerSummarize` + PreCompact hook 的 `trigger:"auto"`）；手动 `/compact`；服务端 Responses API 有 `context_management` + `compactionThreshold`（阈值表达式未定位 ⚠️） |
| **压缩怎么做** | 对旧历史生成 LLM 摘要 + 保留最近内容（`keepRecentTokens`，默认 20k）；摘要时 tool 输出截断到 2000 字符（`pi-compatibility.md:74`） | LLM 摘要：`ConversationHistorySummarizer`，请求带 `interactionTypeOverride:"conversation-compaction"`，有 `full` / `simple` 两档，失败降级为简单版 |
| **副作用怎么补** | 压缩会丢技能内容 → `skillCarryover` 把已加载 skill 重新塞回上下文 | 压缩会破坏 tool_call 与 tool_result 配对 → `stripOrphanedToolCalls` 剥离（带遥测） |
| **溢出处理** | context overflow 或 `stopReason:"length"` → 带压缩重试（`piLengthRecovery.test.ts` 的 `reason:"overflow"`） | 服务端 `context_management` 压缩，`compactThreshold` 触发 |
| **轮数上限** | 主会话**没有**；子 agent 有 `max_turns`，到上限先 steer 收尾、`cap+1` 才 abort | bundle 里搜不到 `maxTurns` / "reached the limit"；实际靠工具输出截断（`maxToolResultLength`）和 context 上限 |

## 2. 压缩的触发条件（以 pi 为例）

源码里的直接证据（`contextBreakdown.test.ts:203-206`）：

```
contextWindow  = 200_000
reserveTokens  =  16_384
thresholdTokens = 183_616        // usage.tokens >= 183,616 时触发自动压缩
```

- `reserveTokens` 是给压缩操作本身留的余量——防止快要满时连生成摘要都放不下。
- 保留多少：`keepRecentTokens`（默认 20,000）。
- 三类触发：自动（阈值）、手动 `/compact`、provider 报溢出 / `stopReason:"length"` → 压缩后重试。

Copilot 侧能定位到机制（`triggerSummarize` 驱动 `ConversationHistorySummarizer`，PreCompact hook `trigger:"auto"`，服务端 `compactionThreshold`），但**「哪个数字越过就触发」这一行没找到**，它在服务端或压缩后的 bundle 里，不编。

## 3. 两个机制是什么关系

**它们在互相替代，不是简单叠加：**

1. **没有压缩时，token 上限就成了轮数上限。** 每轮都往 messages 里加消息，撞到上下文窗口边界，循环就不得不停。
2. **加上压缩，天花板被抬高。** 想再限制循环长度只剩两条路：加轮数上限，或再设一个预算（时间、费用、工具调用次数）。pi 子 agent 的 `max_turns` 就是后者。
3. **语义不同**：
   - token 上限是**物理约束**，撞上报错或 `length`；
   - 轮数上限是**人为约束**，撞上需要设计怎么收尾。
4. **压缩本身也花预算**：摘要是一次完整的 LLM 请求，还占一轮。所以两家都对摘要输入做了限制（`keepRecentTokens`、配额、tool output 截断）。

一句话：**轮数上限是「外部手段」，压缩是「节省上下文」**。省得不够就会撞轮数；轮数不够，压缩再好也没用。

Copilot 选了「省到够用，再用工具截断保底」；pi 是「自动压缩 + 给子 agent 一个带收尾语义的轮数上限」。

## 4. 优雅收尾

pi 子 agent 的 `max_turns` 不是直接 kill：到上限先发

> "You have reached your turn limit. Stop calling tools now…"（`WRAP_UP_INSTRUCTION`）

让它总结已完成和待办再退出；超过 `cap+1` 才 `abortActiveRun`（`pi-delegation/src/service.ts:547-563`）。

对照 `mini-agent`：现在的 `MAX_TURNS = 20` 是**裸上限**，既没有压缩也没有收尾语义，撞上直接 `throw 超过最大轮数 20，停止`。对齐方向是两条：

- 想让它跑长：加压缩（至少加 tool 输出截断），否则 20 轮前会先撞上下文；
- 想让它优雅收尾：上限触发时不是抛错，而是往 messages 里塞「你已到上限，停止调工具，总结已完成和待办」，让它正常回答一次。

## 5. 压缩上下文 ≠ 压缩会话历史

**一句话：压缩上下文只是替换「这一次发给模型的 messages」，会话历史本身不动。**

pi / thinkrail 把两者分开：

- **会话历史（session transcript）**：持久化记录。`SessionManager` 用 JSONL **追加写入**，原始消息（包括被压缩掉的）留在文件里，不删除；摘要也作为一条 entry 追加进去。thinkrail 的 `sessionEventProjection` 与 `writeCompactedFixtureSession` 测试里能看到「压缩后原会话还在」。
- **上下文（context）**：每轮真正发进模型 `messages` 数组的东西。压缩只改这个数组。

压缩之后的状态：

```
transcript 文件：    完整原始消息全部还在（可回放、可搜索、可恢复）
发给模型的 messages： [system, summary(旧段), 最近 N 轮原文...]
```

三点直接后果：

1. **可回溯**：压缩后仍能翻到原始对话。UI 上「历史」和「上下文」是两个数（`contextBreakdown` 就是分项统计上下文各占多少 token）。
2. **可恢复**：压缩不是不可逆破坏；重启或换模型时可以重新从 transcript 构造上下文。
3. **真相不在摘要里**：摘要是有损的，只用于继续跑；记忆、审计、搜索都读 transcript，不读摘要。

对极简实现：现在没有持久化，`messages` 数组既是历史也是上下文，压缩它就真的丢历史。**要先有「历史落盘」这个前提，压缩才谈得上只动上下文。**

## 6. turn 的三种粒度

| 在哪 | turn 指什么 | 证据 |
|---|---|---|
| **pi agent 循环** `turn_start/turn_end` | **一次模型调用**（一条 assistant 消息），可能带 tool_calls | `pi-delegation/service.ts` 的 `turn_end` 判断 `role === "assistant"` 且含 toolCall 才继续 |
| **thinkrail `turns.json`** `TurnChangeSet` | **一次用户请求到 settle 的整个周期**（`baseTree → headTree` 之间的改动） | 字段 `sessionId, startedAt, settledAt, baseTree, headTree, changes` |
| **Copilot `turns` 表** | **一问一答**：`user_message + assistant_response + turn_index` | 建表语句 `UNIQUE(session_id, turn_index)` |

一次用户提问在 pi 的循环里会拆成很多 turn：

```
用户："创建 todo-cli…"                ← 1 个 QA turn（Copilot 表口径）
  ├─ 模型第 1 次答（要 read_file）    ← loop turn 1
  ├─ 模型第 2 次答（要 write_file）   ← loop turn 2
  ├─ 模型第 3 次答（要 run_command）  ← loop turn 3
  └─ 模型第 4 次答（最终答复）        ← loop turn 4
                              整段 = 1 个 TurnChangeSet
```

这解释了 `max_turns` 的误解：**它限制的是「模型来回次数」，不是「用户能问几次」**；20 个 turn 可能只对应一次提问。同理 Copilot 的 `turn_index` 跟着用户消息递增，不是模型调用次数。

判断口径：**跟着模型消息走的是 loop turn（pi），跟着用户消息走的是 QA turn（Copilot 表 / thinkrail 的 change set）。**

## 7. 落到极简实现

| 现状 | 建议 |
|---|---|
| `MAX_TURNS = 20` 裸上限 | 改成「资源型边界」：上下文阈值 → 压缩；或至少保留上限但加收尾语义 |
| messages 即历史即上下文 | 先加 transcript 落盘（append-only），再谈压缩 |
| 无压缩 | 最小压缩：旧消息 → 摘要 + 保留最近 N token；tool 输出先截断 |
| 忽略 `finish_reason` | 识别 `length`（截断）并重试/压缩，不要当成「答完了」 |

---

[← 上一篇：自查闭环](./02-verification.md) · [目录](../README.md) · [下一篇：会话存储与检索 →](./04-storage-and-search.md)
