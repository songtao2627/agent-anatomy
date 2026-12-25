# 09 · 任务何时结束、流式还是阻塞

## 结论

- **自然结束 = 模型这一轮不再要工具**：pi 是 `stopReason` 不是 `toolUse`（发 `agent_settled`）；Copilot 是某轮没有 tool call / 给出最终答复；Autopilot 另有 `task_complete`。
- **pi 主会话没有步数上限**；Copilot 有 `toolCallLimit`（Autopilot 可 ×1.5 续到 200，否则弹 "Continue to iterate?"）；用户 Stop 两边都有。
- **`length` / 溢出不算结束**：pi 会压缩后重试，不 settle。
- **`mini-agent` 的 `callModel` 是阻塞的**（没带 `stream: true`，`await res.json()` 要等整个响应体收完）。流式需要 SSE 解析；`finish_reason` 与 `data: [DONE]` 是 OpenAI 兼容协议的约定，不是所有厂商。

## 1. pi / thinkrail 的结束链

### 自然结束

- `agentSessionManager.ts:1555-1600` 订阅 pi 事件：`agent_end` 时从 `event.messages` 取最后一条 assistant 的 `stopReason` / `errorMessage` 当 `terminal`，随后 pi 发 `agent_settled`，宿主记 `entry.lastSettlement`。
- 什么算「不再要工具」：测试里 `fauxAssistantMessage("completed response")`（无 toolCall）走完就 `agent_settled`；`stopReason` 是 `toolUse` 才会继续下一轮。
- `stopReason` 枚举：`"stop" | "toolUse" | "length" | "error" | "aborted"`。
- 例外：`agent_before_settle` 钩子返回 `{continue:true}` 可以把这一轮续上（`pi-background-commands/extension.ts:195`）。
- 不结束的两类：
  - `length` / 上下文溢出 → 自动 compact 后**重试**（`piLengthRecovery.test.ts:107-138`）；
  - `error` → 也发 `agent_settled`，但 `terminal` 里带 `errorMessage`。
- settle 时队列里若还有 followUp / steer，会自动起下一 turn（`scheduleSettlementInputs`）——**你以为的一次任务可能是多个 turn 串起来的**。

### 主动结束

| 入口 | 机制 |
|---|---|
| 用户 Stop | `session.abort` 请求（`handlers.ts:1599`）→ `abortSession` → `entry.session.abort()`；`restoreQueue:true` 把排队输入还回队列；被中断的「已接受回答」有 `INTERRUPT_PROMPT_GRACE_MS` 宽限 |
| 打断并发送 | `abortThenSend`：先 `session.abort` 再 `session.prompt` |
| 子代理回合上限 | `max_turns`（`pi-subagents/src/definitions.ts:60-74`）→ `pi-delegation` 驱动里 `turns >= cap` 时 steer `WRAP_UP_INSTRUCTION` 收尾，再超 `abortActiveRun`（`service.ts:547-563`） |
| DAG worker | 工具返回 `terminate: true`（`pi-dag/runtime/worker.ts:63, :82`） |
| 删除 / 关闭会话 | `session.delete` / `session.dispose`；`shutdown` 时批量 `entry.session.abort()` |

⚠️ 主会话没有步数上限：`packages/server` 里搜 `maxSteps / maxTurns / stepLimit` 无命中，只有子代理 `max_turns` 和上下文预算。主会话理论上可以一直跑，靠模型自己收尾、用户 Stop、或压缩。

## 2. Copilot

### 自然结束

同一个 request 里是 loop：有 tool calls → 执行 → 再调模型；直到某轮没有 tool call / 给出最终答复 → 退出。Autopilot 模式多一个显式收尾：调 `task_complete` 工具 → `taskCompleted = true` → "stopping"。

### 上限与主动结束

| 机制 | 行为 |
|---|---|
| **工具调用上限** `toolCallLimit = handlerOptions.maxToolCallIterations` | 达到上限时：Autopilot 且 <200 → `min(round(limit * 1.5), 200)`，提示 "Autopilot: extending tool call limit…"；否则 `hitToolCallLimit` → 弹确认 "Continue to iterate?"，结果元数据打 `maxToolCallsExceeded: true` |
| **yield** | 循环里检查 `yieldRequested()`，要求让出则 break |
| **取消** | `throwIfCancelled(token)`；Stop 按钮 → `cancelRequest(request)` → `response.cancel()` → 取消信号抛出，loop 中止 |
| **后台命令** | 不算结束：终端通知走 `sendRequest(..., {isSystemInitiated:true})`，另起一个 request（见 [08](./08-communication-and-wakeups.md)） |

## 3. 对照

| | pi / thinkrail | Copilot |
|---|---|---|
| 自然结束条件 | 模型不再调工具（`stop`）→ `agent_settled` | 某轮无 tool call / 最终答复；Autopilot 另有 `task_complete` |
| 步数上限 | 主会话**无**；子代理 `max_turns`、DAG worker `terminate:true` | `maxToolCallIterations`，Autopilot 可 ×1.5 到 200，否则弹确认 |
| 用户主动停 | `session.abort` → `entry.session.abort()` | Stop → `cancelRequest` → `CancellationToken` |
| 特殊续跑 | `agent_before_settle` 返回 `{continue:true}`；`length` / 溢出压缩重试 | Autopilot 自动续轮；yield |
| 结束后的状态 | `agent_settled` + `lastSettlement` | `taskCompleted` / 元数据标记 |

## 4. 流式还是阻塞：`agent.mjs` 的 `callModel`

```js
const res = await fetch(`${env.API_BASE}/chat/completions`, {
  method: "POST",
  headers: { "Content-Type": "application/json", Authorization: `Bearer ${env.API_KEY}` },
  body: JSON.stringify({ model: env.MODEL, messages, tools: TOOLS }), // 没有 stream: true
});
if (!res.ok) throw new Error(`模型调用失败 ${res.status}: ${await res.text()}`);
return res.json();
```

两个 `await` 的区别：

- `await fetch()`：只是**响应头**到了，body 可能还在传；
- `await res.json()`：**把 body 全部读完再 JSON.parse**——模型吐多少 token，调用方就一直等到最后。

**所以它是阻塞（非流式）的**，拿到的是完整的 `choices[0].message`。

流式则是另一种响应：`Content-Type: text/event-stream`，body 是分块的行：

```
data: {"choices":[{"delta":{"content":"po"},"finish_reason":null}]}
data: {"choices":[{"delta":{"content":"pong"},"finish_reason":null}]}
data: {"choices":[{"delta":{},"finish_reason":"stop"}]}
data: [DONE]
```

需要自己用 `res.body` 的 reader 逐块读、按 SSE 解析（累积 `delta.content` 和 `delta.tool_calls` 的 arguments 片段，最后一个 `finish_reason` 决定继续还是结束）。`res.json()` 对 SSE 不适用。

### 这影响「自行结束」的判定方式

| | 流式（pi / Copilot） | `agent.mjs` |
|---|---|---|
| 结束信号 | 流里的 `finish_reason` / pi 归一化后的 `stopReason`（`"stop" \| "toolUse" \| "length" \| "error" \| "aborted"`） | **没看 `finish_reason`**，看 `message.tool_calls?.length` |

效果上等价，但有个坑：**响应因 `finish_reason === "length"` 截断且没有 `tool_calls` 时，会被当成「答完了」直接进验收**，而不是像 pi 那样识别 `length` 后 compact 重试。

## 5. pi 是流式的直接证据

- 服务端事件流里有 `message_update`，带的是**全量快照** `assistantMessageEvent.partial`（不是 delta）。前端（`apps/web/src/store/appStore.ts:902-919`）：

```ts
case "message_update": {
  const ame = event.assistantMessageEvent;
  const snapshot = "partial" in ame ? ame.partial
    : ame.type === "done" ? ame.message
    : ame.type === "error" ? ame.error : null;
  const streaming = !(ame.type === "done" || ame.type === "error");
  // 用新快照整体替换这一条 assistant turn（不是追加，也不重复）
}
```

- 前端测试明确验证：*"an assistant turn is built (and replaced, not duplicated) from message_update partials"*，流结束后 `agent_settled` 把 `isStreaming` 置 `false`（`appStore.test.ts:672-694`）。
- 工具执行也有增量：`sessionEventProjection.ts:33-35` 透出 `tool_execution_update` 的 `partialResult`。
- pi 的 provider 抽象本身就叫 `streamSimple`（测试里 `faux.streamSimple`）。
- 生命周期顺序：`agent_start` → `message_start`（清掉上一条 streaming 标记）→ 多个 `message_update`（partial）→ `message_end`（带 `stopReason`）→ `agent_end` → `agent_settled`。

## 6. 把 `agent.mjs` 改流式的最小改动

两处【推】：

1. 请求体加 `stream: true`；
2. 把 `res.json()` 换成按 `res.body` 的 SSE 逐行解析：`data:` 前缀 → `JSON.parse` → 累积 `delta.content` / `delta.tool_calls`（`arguments` 是分片拼起来的字符串）→ 用最后的 `finish_reason` 决定「继续还是要工具」。

另外建议：循环里把 `finish_reason === "length"` 单独处理（重试 / 触发截断提示），不要把截断误判成「完成」。

## 7. `finish_reason` 与 `data: [DONE]` 是行业通用吗

**要分开看：**

| 约定 | 性质 |
|---|---|
| SSE 格式（`text/event-stream`、`data: ...` 行） | 通用传输格式（Server-Sent Events 标准） |
| `finish_reason: "stop" / "tool_calls" / "length"` | **OpenAI Chat Completions 兼容协议**的约定；很多网关 / 端点模仿它，但内部实现各异 |
| `data: [DONE]` 终止标记 | **OpenAI 的约定**，不是 SSE 标准的一部分；其他厂商不一定发 |
| `stop_reason`、`event: content_block_delta` 之类 | 其他厂商各自的协议（如 Anthropic 的 Messages API）字段名不同 |

所以：**「流式 + 结束原因」是所有 LLM 协议都会有的语义；「字段名叫 finish_reason、末尾发 `[DONE]`」是 OpenAI 兼容生态的方言。** pi 在 provider 层把各家统一成 `stopReason` 枚举，正是为了把这种方言差异挡在循环之外——循环只认 `toolUse` / `stop` / `length` / `error` / `aborted` 这五种语义。

---

[← 上一篇：协议、IPC、hook 与唤醒](./08-communication-and-wakeups.md) · [目录](../README.md) · [下一篇：五脏六腑与设计清单 →](./10-anatomy.md)
