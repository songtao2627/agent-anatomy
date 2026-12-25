# 08 · 协议、IPC、hook 与脚本唤醒

## 结论

- **「引擎 + 协议 + 客户端」三层不是某一家独创**，是「两个前端 + 一个后端」时必然长出的形状。ThinkRail 自建 WebSocket 协议（`packages/contracts`）；Copilot 借的是 VS Code 插件协议 + 私有 CAPI + 云端事件存储。
- **投影层**（`sessionEventProjection`）是「引擎事件 → 线上 DTO」的翻译层：白名单、丢掉内部字段、剥 ANSI。
- 三种 IPC 都属于「把一个进程的字节交给另一个读者」：**stdio 管道**（JSONL 或 `Content-Length` 分帧）、**文件**（jsonl 日志 / offset）。agent 场景的常规组合是：**管道负责边跑边看，文件负责跑完还能查**。
- **一个浏览器 tab 只建 1 条 WebSocket**；workspace 不控连接数；每个 session 一个常驻 loop；subagent 是 hidden 子会话、不进 `sessions` 表、事件不发前端。不串靠：请求 id 配对、`sessionId` 路由、`Entry.workspaceId` 校验、重连宽限。
- **hook 就是事件**：pi 是同进程函数 `pi.on(事件, fn)`；Copilot 是外部命令（stdin JSON → stdout JSON）。
- **唤醒 = 会话 settle 后，外部往会话里注入一条消息。** 输入框空闲 ≠ 会话结束。两家都没有定时任务（cron）——时钟必须在外部。

## 1. 三层与投影

| 层 | Copilot 对应物 |
|---|---|
| 客户端 UI | VS Code 的 chat 面板 / webview（挂在 VS Code chat 协议上） |
| 宿主 | Copilot 扩展进程（extension host 跑 agent loop）+ `api.githubcopilot.com`（CAPI）/ `/agents` / `/skills` / `cloudSessions` |
| 协议 | **不是自定义 DTO**，是 VS Code API + 私有 HTTP（CAPI） |
| 存储 | 本地 SQLite + 云侧对账 |

其他形态也分（公开印象，未逐一查证）：pi 有 `--mode` print / json / rpc（同一引擎多前端）；Claude Code / 多数 IDE 插件跑在 IDE 宿主里，也有 headless / JSON；云端 agent（Cursor / Devin / cloud sessions / LangGraph server）天生是 client↔server↔后端。

**分三层的好处**：多前端共用一份引擎；协议形状能在契约层单测；安全边界（`apps/web` 不 import `server`，浏览器跑不到 fs / 子进程）；跨版本兼容（`protocolVersion`）；可替换；承载服务端能力（多工作区、并发、审批、审计）。

**代价**：重复定义 + 维护投影（改一个字段改三处）；状态分裂（要专门写「pi owns state」来对抗投影层偷算）；序列化与背压（`backpressureReconciler`、`held` 帧）；调试困难（bug 可能在引擎 / 投影 / 协议 / UI 任一层）；薄宿主容易变厚；对单前端小项目是纯负担。

**该不该分**（任一为真就分）：>1 个前端；引擎与界面要独立发版或跨进程 / 跨机；权限 / 文件系统 / 密钥要关在服务端。

### 投影层在哪

`packages/server/src/agent/sessionEventProjection.ts`：

```js
export function projectSessionEvent(event: AgentSessionEvent, terminal, sessionId): PiEvent {
  return projectImages(allowlistedEvent(event, terminal), sessionId) as PiEvent;
}
```

它是**白名单**式的：

- `agent_settled` → `{ type: "agent_settled", terminal }`；
- `entry_appended` → 只保留 `entryType`；
- `compaction_end` → 只挑 `tokensBefore / estimatedTokensAfter / aborted / willRetry / errorMessage`；
- `tool_execution_end` / `tool_execution_update` → **丢掉 `structuredContent`**（测试专门钉这条）；
- `session_info_changed` → 名字先 `stripAnsi`。

位置在 host 里、产物由 `contracts` 定义；不改引擎、不存状态；上游 pi，下游 `fanOut`。

## 2. IPC：三份最小演示

### ① stdio JSON-RPC

```
父进程 spawn 子进程
  ├─ child.stdin  ← 父写、子读
  ├─ child.stdout → 父读、子写
  └─ child.stderr → 另一个独立口
```

```js
// parent.mjs（核心 3 句）
const child = spawn(process.execPath, ["child.mjs"], { stdio: ["pipe", "pipe", "inherit"] });
child.stdin.write(JSON.stringify({ jsonrpc: "2.0", id: 1, method: "add", params: { a: 2, b: 3 } }) + "\n");
child.stdout.on("data", (d) => console.log("←", String(d).trim()));
```

### ② 分帧：没有 `\n` 就先攒着

收到数据后先进缓冲区，只有找到 `\n` 才切出一条完整消息：

```
前半条数据（无换行）→ 解析器直接 return，不处理
后半条补上 \n      → 才真正解析出来
```

`Content-Length` 头（LSP 风格）是另一种分帧：先读长度，再精确读 N 字节。git 的 pkt-line 也是长度前缀，只是用 4 位十六进制：`011d` = 0x11d = 285 字节（连自己 4 字节一起算）。

### ③ 监听文件

用 offset 记录已读到哪，遇到半行等换行补齐。**不调用 `watcher.close()` 进程不会退出**（`fs.watch` 的 handle 会握着事件循环）——这是演示当年卡住的原因。

### pipe 的性质

| 性质 | 含义 |
|---|---|
| 流式、低延迟 | 写立刻可被读 |
| 天然背压 | 内核缓冲区满则写端阻塞 |
| 生命周期绑定 | 子进程结束 → EOF；父关读端 → 子进程写收 EPIPE |
| 无需发现 | 不用端口、路径、权限协商 |

限制：单向单读者、不能重放、不能重连 / 跨机、**字节流要自己分帧**；Windows 管道还有编码 / 缓冲区 / EOF 时机的小坑。

**pipe vs 文件**：文件持久、可回放、多读者、重启不丢，但慢、要处理 offset / 半行；适合「事后重放 / 审计 / 多客户端」，不适合「边生成边看」。

### 三个真实例子

**git**（同一个演示可以直接换成 git 当子进程）：

```js
const git = spawn("git", ["cat-file", "--batch-check"], { cwd: "d:/home/thinkrail" });
createInterface({ input: git.stdout }).on("line", (l) => console.log("←", l));
for (const name of ["HEAD", "HEAD^{tree}", "HEAD^{commit}"]) git.stdin.write(name + "\n");
git.stdin.end();
```

| 之前 JSON-RPC 版 | git 版 |
|---|---|
| 子进程 `node child.mjs` | 子进程 `git cat-file --batch-check` |
| 写 `JSON.stringify(req) + "\n"` | 写 `name + "\n"` |
| 读 `child.stdout` 按行 | 读 `git.stdout` 按行 |
| `stdin.end()` 关 EOF | 同样 |

**通道（管道）、分帧方式（换行）、交互模式（请求-响应）三样一样，变的只是协议语法。** git 同时是「文件」通道的范例：对象库 / packfile / refs 持久存盘、可重放。

**codex**（CLI 形态怎么迁 UI）：

| 路径 | 机制 |
|---|---|
| ① 自己就是 UI | TUI |
| ② `codex exec --json` | 事件按 JSONL 写到 stdout |
| ③ `codex app-server` | IDE 扩展 / 桌面 app spawn 子进程，stdin JSON-RPC、stdout 事件流（`--listen` 默认 `stdio://`，支持 `unix://`、`ws://`） |
| ④ 会话落盘 | `~/.codex/sessions/**/rollout-*.jsonl`（resume / 回放）+ SQLite（state / thread_history / queue） |
| ⑤ 远程 / 云端 | `direct_jsonrpc_v1` over `wss` |

### 为什么 ThinkRail 用 WebSocket、codex 用 pipe

| | Codex（CLI 形态） | ThinkRail（host 形态） |
|---|---|---|
| UI 在哪 | IDE 扩展 / 终端，**能 spawn 子进程** | 浏览器 `apps/web`，**不能 spawn 本机进程** |
| 跨机 | 不要求 | 要（远程访问，host 可能不在本机） |
| 通道 | stdio pipe（+ jsonl 会话） | WebSocket（+ 本地会话 jsonl） |
| 谁拥有会话状态 | 子进程 / 本地文件 | 常驻 host 进程（pi owns state，host 暴露） |

## 3. 通信拓扑：连接、对象与隔离

### 对象层次

| 层 | 是什么 | 数量 | 关键点 |
|---|---|---|---|
| **workspace** | 项目工作区（git worktree） | 多个 | 是**容器**，不是执行单位 |
| **session** | 一条聊天 = 一个 pi 会话 = 一个 agent loop | 每个 workspace 多个 | `sessions: Map<sessionId, Entry>`，Entry 带 `workspaceId` |
| **turn** | loop 里一次「模型回复 + 工具调用」 | 每个 session 多轮 | `turn_start` / `turn_end` 成对；`turnTracker` 按 session 记 |
| **subagent** | 父 loop 通过 pi-subagents 创建的子 pi 会话 | 父会话内多个 | `visibility: "hidden"`，**不在宿主 `sessions` 表里**，事件不发给前端 |

### WebSocket 连接数

- **一个浏览器页面（tab）只建 1 条 `/ws`**（`apps/web/src/transport/transport.ts`，`pageClientId()` 是模块级单例，页面内所有请求共用；重连带同一 `client` 参数）。
- 服务端 `sockets: Map<clientKey, ws>`：**每个 clientKey 一条**，重连时旧 socket 被 `close()` 替换，不累积。
- 多开一个 tab / 另一个浏览器 → 多一个 clientKey → 多一条；听写时额外一条 speech socket。
- **不是**每个 workspace 一条，也**不是**每个 session 一条。连接是「页面级」，与 workspace / session **多对多**。

### 怎么保证不串

| 隔离层 | 机制 |
|---|---|
| **请求** | 每帧 `{id, method, params, sessionId?}`；回执按 `id` 配对；`requestReplays` 按 `clientKey + requestId + 指纹` 去重 / 重放 |
| **会话** | `sessions: Map<sessionId, Entry>`；凡是带 `workspaceId` 的调用都校验 `entry.workspaceId !== workspaceId → throw Unknown session` |
| **推送** | `piEvent` **没有 id**，是 `fanOut` 广播；`admitsScope` 只按「是否 chats 容器 + 协议版本」过滤，**不按 workspace 过滤** → 所有 workspace 的 session 事件都会到达每条 socket；**由客户端用 `payload.sessionId` 路由到对应聊天** |
| **子代理** | hidden 子会话不注册进 `sessions` 表，`subscribe → publish` 不触发，前端看不到子代理内部事件 |
| **turns** | `turnTracker.observe(payload.sessionId, payload.event)`，记录带 `workspaceId + sessionId` |

### 两条通道，别混

| | 请求（客户端 → 宿主） | 事件（宿主 → 客户端） |
|---|---|---|
| 形态 | `{id, method, params, sessionId}` | `{channel, data}` |
| 配对 | 有 id，回执 `{id, ok, result}` | 无 id，广播 |
| 路径 | `requestReplays` → `handleRequest` → `handlers[method]` | `publish` → `setSessionPublisher` → `fanOut` → `ws.send` |
| 作用 | 触发动作（prompt / abort / 建会话） | 把 loop 的生命周期事件实时推给订阅者 |

要点：

1. **同一根连接双向复用**：`open` 时订阅 `piEvent` 等频道；`message` 里既可能是请求，也可能是 `ack` / `resume` 控制帧。
2. **ws 不绑定 session**：请求带 `sessionId`，handler 去 `sessions` Map 找 entry；事件 payload 带 `sessionId`，客户端自己归位。多对多。
3. **loop 不知有 ws**：loop 只回调 `onEvent`，`publish` 是 manager 的模块级函数，由 `setSessionPublisher` 接上——触发侧副作用（turnTracker、review 刷新、artifacts watch）与推送并行。
4. **先回执后流**：`session.prompt` 回执只是「已接受并启动」，真正的思考靠后续 `piEvent` 流出来。
5. **背压与重连**：`sendOrQuarantine` + `slowSince` + `settleSlowConsumer`；`HeldSnapshots` 暂存；`reapTimers` 断连宽限 + `requestReplays` retain / ack / resume 重放。客户端断了 loop 照跑，回来再补。

### workspaceId 什么时候传

| 方法 | 带 workspaceId？ |
|---|---|
| `session.create` | ✅ 必填 |
| `session.prompt` / `steer` / `followUp` / `abort` / `dispose` / `compact` / `setModel` / `setThinkingLevel` | ❌ 只有 `sessionId` |
| `session.delete` / `session.rename` | ✅ `{workspaceId, sessionId}` |
| `chat.create` / `chat.delete` | ✅ 带 `workspaceId` |

服务端在建会话时把 `workspaceId` 存进 `Entry`；`publish({ sessionId, event }, workspaceId)` 里的 `workspaceId` 是从 Entry 查出来的，**不是客户端每次传的**。客户端的 `piEvent` 只认 `sessionId`。

相关的 id：

| id | 谁生成 | 形态 |
|---|---|---|
| `workspace.id` | thinkrail（`randomUUID`） | UUIDv4，随机；**不是 git 生成的**，只是语义上隶属一个 worktree |
| `sessionId` | pi `SessionManager` | UUIDv7（时间有序）形态；thinkrail 不自己生成 |
| `Turns` / `turn_index` | Copilot SQLite | 跟用户消息递增（QA turn） |

### drain 与背压

WebSocket `ws.send()` 只是把帧塞进发送缓冲区。Bun 的 `ws.send()` 返回数字：

| 返回值 | 含义 | 动作 |
|---|---|---|
| `> 0` | 写入成功（字节数） | `delivered` |
| `-1` | 缓冲区满（背压） | `backpressured`，流式快照进 `HeldSnapshots` |
| `0` 且非 OPEN | 连接已关 | `close()` + `dropped` |
| `0` 且仍 OPEN | 判定慢消费者 | 记 `slowSince`，之后该 socket 的帧全部 `dropped`；超时 `terminate()` |

**drain = 缓冲区排空了，可以继续写**。`drain(ws)` 回调做三件事：结算慢消费者、把之前 `held` 的流式快照补发、解除终端背压限制。另有一个兜底：`backpressureReconciler` 每 30s 调一次 `held.drain()`——因为 drain 回调不保证一定来（没人读就永远不触发）。

## 4. hook：事件是同一个抽象，载体不同

| | pi / thinkrail | Copilot |
|---|---|---|
| 事件从哪来 | pi 引擎 `emit()` | VS Code chat 服务 |
| 事件名 | `before_agent_start` / `tool_call` / `agent_settled` …（20+） | `SessionStart` / `UserPromptSubmit` / `PreToolUse` / `PostToolUse` / `PreCompact`（5 个，**无时钟类**） |
| 回调长什么样 | **同进程函数** `pi.on("tool_call", (event, ctx) => …)` | **配置里的一条命令**：`node env-scope-guard.cjs pre` |
| 事件怎么送进来 | JS 对象参数 | **stdin** 文本（事件名走 argv） |
| 结果怎么送回去 | 函数 `return` 值 | **stdout** JSON；`exit 0` |
| 能不能改状态 | 能，闭包 / 内存随便用 | 不能，**必须自己写文件** |
| 生命周期 | 常驻（`session_start` 时加载） | 一次性，事件来了 `spawn`，跑完退出 |
| 失败时 | 抛错 → `reportExtensionError` | 不影响宿主，靠 timeout |

### pi：hook 是一个扩展

```ts
import type { ExtensionAPI } from "@earendil-works/pi-coding-agent";

export default function (pi: ExtensionAPI) {
  pi.on("before_agent_start", (event) => { /* 改 systemPromptOptions.sections */ });
  pi.registerTool({ name: "...", execute: ... });
}
```

- 事件枚举（在 thinkrail 里 grep 到的实际使用）：`session_start`、`session_shutdown`、`session_compact`、`session_compact_failed`、`session_tree`、`session_before_compact`、`before_agent_start`、`agent_end`、`agent_before_settle`、`agent_settled`、`turn_start`、`turn_end`、`input`、`context`、`tool_call`、`tool_result`、`tool_execution_start/update/end`、`message_end`、`model_select`、`resources_discover`。
- 返回值用于拦截或改写：`tool_call` 可阻止调用；`input` 返回 `{action:"handled"}` 吃掉输入；`before_agent_start` 改 prompt 段落；`agent_before_settle` 返回 `{continue:true}` 把回合续上。
- 加载路径：`<agentDir>/extensions`、`<cwd>/.pi/extensions`（需 project trust）、`additionalExtensionPaths`。ThinkRail 另有安装扩展路径 `~/.thinkrail/extensions/installs/<id>/`（可带 web 半边）。

定制点与对应事件：

| 想做什么 | 挂哪个事件 | 参考 |
|---|---|---|
| 每轮注入规则 | `before_agent_start` 改 `systemPromptOptions.sections` | `pi-todos/index.ts:15` |
| 拦 / 批工具调用 | `tool_call` | `mcp/sessionHost.ts:151` |
| 改写模型看到的上下文 | `context` | `imageGuard.ts:150` |
| 改用户输入 / 吞掉消息 | `input` | `pi-delegation/src/service.ts:323` |
| 本轮结束扫尾 | `agent_settled` / `turn_end` | `pi-background-commands/extension.ts` |
| 压缩前后处理 | `session_before_compact` / `session_compact` | `compactionEvents.test.ts` |

### Copilot：hook 是一份配置

- 每次请求带 `request.hooks`（来自 `IChatHookService`）；各阶段调 `executeHook("PreToolUse", …)`、`executePostToolUseHook`、`executeHook("UserPromptSubmit", …)`、`executeHook("PreCompact", …)`。
- 传给 hook 的输入 JSON：`{ hook_event_name, session_id, transcript_path, tool_name, tool_input, tool_use_id, ... }`。
- 返回可干预：`permissionDecision: "deny"` 拒绝工具调用；`updatedInput` 改写入参；`additionalContext` 注入上下文；`decision: "block"` + `reason` 阻止输入；`hookSpecificOutput` 带 `hookEventName` 校验。
- 配置位置：`~/.copilot/hooks/*.json` 或仓库 `.github/hooks/`（随仓库提交共享）。

### 实例：环境位守卫 hook（`env-scope-guard`）

配置挂三个事件，共用同一个脚本（事件通过 argv 传，因为不同 harness 的 stdin 字段名不一致）：

```json
{
  "version": 1,
  "hooks": {
    "UserPromptSubmit": [{ "type": "command", "command": "node \"...\\env-scope-guard.cjs\" prompt", "timeoutSec": 10 }],
    "PreToolUse":       [{ "type": "command", "command": "node \"...\\env-scope-guard.cjs\" pre",    "timeoutSec": 10 }],
    "PostToolUse":      [{ "type": "command", "command": "node \"...\\env-scope-guard.cjs\" post",   "timeoutSec": 10 }]
  }
}
```

**核心思路**：把 URL 里的环境词剥掉得到骨架；同一骨架若在会话里出现过另一个环境位 → 拒绝。不是域名白名单，只在「同一接口、只有环境标记不同」时拦截。

```
用户给：  .../api/v1/order.svc.createOrderTest
模型改：  .../api/v1/order.svc.createOrder
骨架都是  gateway.example.com|/api/v1/order.svc.createOrder
环境位：   test  vs  ""   → 不一致 → 拒绝
```

实现拆解：

1. **提取 URL**：不看字段名（schema 未知），对整段 JSON 文本正则抓 `https?://…`，最多扫 2MB，还原 `\/` 转义。
2. **剥环境词**：`ENV_TOKENS` 表（test / tests / testing / dev / develop / stg / stage / staging / sit / uat / pre / prep / prod / prd / production / mock / sandbox / demo / qa / beta / alpha / canary / hotfix）；切词 `WORD_RE` 驼峰感知；两个条件同时满足才算环境位——在表里，且形态像（前后被 `-_.` 或边界包住；或**驼峰尾巴且在段末**，如 `createOrderTest`）；`preCheck` 不算（后面是小写 `C`）；`bjuat` 不算（整块不在表里）。
3. **组装**：`skel = host(去词) + '|' + path(去词、压 //、去尾 /)`；`mkey = 去重排序后的环境词集合`；本地地址直接放行。
4. **基线**：`.state/env-scope-baseline.json`，全局共享：
   - `prompt`（用户消息带 URL）：写，`src=user`，**每条带 URL 的用户消息 turn+1**；
   - `post`（工具返回里的 URL）：写，`src=tool`，沿用当前 turn；
   - `pre`：**绝不写**（否则模型的第一次乱改会把自己洗白）；
   - 去重键 `skel + "\0" + mkey`；同条再出现只刷新 turn / ts / url，`tool → user` 升级；上限 4000 条。
5. **判定四条**：同 skel 无记录 → 放行；有 → 有 `user` 记录就只用 user 池（**用户原话优先**）；取池里 `turn` 最大的一档 `top`；本次 `mkey` 在 top 里 → 放行，否则 `deny env-marker-mixed`，附当前指派 URL 与依据。
6. **返回契约**：拒绝时同时输出顶层 `permissionDecision: "deny"` 与嵌套 `hookSpecificOutput`；放行一律输出 `{}`（不输出 allow，避免绕过用户确认）。
7. **可靠性**：恒 `exit 0`、fail-open（异常 / stdin 4 秒兜底 / 日志失败都 `emit({})`）；`enforce` / `observe`；`bypass` 文件 10 分钟有效（mtime 即过期时间）；日志 >512KB 轮转。

为什么能挡住：

| 模型动作 | 结果 |
|---|---|
| 按用户给的 URL 调 | 骨架匹配、环境位一致 → 放行 |
| 自己删 / 改 / 加环境词 | `pre` 判 `env-marker-mixed` → deny，工具没执行 |
| 先去请求改过的 URL 建立新基线 | `pre` 不写基线，洗不白 |
| 读文件 / 命令输出里出现的其它环境 URL | 记为 `tool`，但用户池优先，覆盖不了用户指派 |
| 用户真要切环境 | 用户重新贴该环境 URL（新 turn、`src=user`）；或写 bypass / observe |

「用户明确表示允许就可以放行」的真相：**脚本里没有「用户说允许」这个分支**，它读不到对话的许可语义。放行只认三种权威动作：用户重新贴 URL（成为最大 turn）、写 bypass 文件（10 分钟）、关闭 hook。**放行靠的是「用户重新说过」，不是「用户点头了」**——拒绝文案写的也是「请让用户重新给出该环境的 URL」。

两点局限：只抓 `http(s)://`（jdbc、纯 host 不进判定）；环境词靠固定表 + 分隔 / 驼峰规则，不在表里的环境位会被当普通词。

### 为什么 env-scope-guard 有些「怪」设计

因为它是一个 **stdin/stdout 的进程级 hook**，每次被 spawn 都是新进程：

1. **必须落盘**：基线 + turn 计数器只能写文件；
2. **stdin 要兜底**：宿主不一定关管道，所以 4 秒 timer 后直接 finish；
3. **恒 exit 0**：崩了不能牵连宿主（fail-open）；
4. **事件名走 argv 不走 stdin**：不同 harness 的字段名不一致且被压缩混淆过，payload 字段不可控，argv 是配置里自己写的；
5. **只对整段文本正则挖 URL**：stdin 的 JSON schema 不稳定，按字段名取会脆；
6. **代价**是每个事件起一次 node 进程（几十 ms），所以 `timeoutSec: 10`。

**它就是事件钩子，只是「调用」换成了「起进程 + stdin 进 / stdout 出」**：pi 是 in-process callback，Copilot 是 out-of-process callback。前者能共享状态，后者隔离好但得自带存储。

## 5. 唤醒：会话停了，怎么再起来

### 本质

**宿主或扩展在会话已经 settle（空闲）之后，往这个会话里注入一条消息，从而起一个新的 turn；agent 自己不会定时醒来。**

### pi / thinkrail

唤醒原语两个：

- `pi.sendUserMessage(text)`（测试里 `setTimeout(() => pi.sendUserMessage("wake"), 25)` 就是这个用法）；
- `pi.sendMessage({customType, content, display}, { triggerTurn: true })`（`pi-background-commands/extension.ts:326`；`agentSessionManager.ts:3269` 用 `{deliverAs:"followUp", triggerTurn:true}`）；`pi-dag` 用 `triggerTurn:false`，只作被动通知不唤醒。

**后台命令什么时候检查完成**（`pi-background-commands/extension.ts`）：`turn_end`、`turn_start`、`agent_end`、`agent_before_settle`（`owed ? {continue:true}` 把 turn 续上）、`agent_settled`、`session_compact / _failed / session_tree` 之后都 `scheduleFlush()`（`setTimeout(...,0)`），由它 `pi.sendMessage(..., {triggerTurn:true})`。

外部脚本唤醒三条路：

1. **WebSocket**：`{id, method:"session.prompt", params:{sessionId, text}}`（默认端口 24242，连接串带 `/ws?client=<id>&protocol=<n>`）——`e2e/review.spec.ts` 就是在页面里直接开 ws 发这种帧；
2. `session.create` + `workspace.create{kickoff:{text}}`；
3. pi CLI 非交互 `-p` / JSON / RPC，`--continue`。

⚠️ thinkrail 的 timer（reviewRefresh / backpressureReconciler / hostUpdate / abandonmentSummary / replay 清理）全是维护性的，**没有一个会定时唤醒 agent**。

### Copilot：后台终端的完成通知

`run_in_terminal` 有 `mode: "sync" | "async"`。async 的命令进后台终端，本轮 turn 结束，agent 被要求不轮询（"end your turn and wait"）；脚本退出时 workbench 的 `onCommandFinished` 回调触发：

```js
const F = foregroundInstances.includes(e)
  ? `[Terminal ${t} notification: command completed${R}. Use send_to_terminal to send another command or kill_terminal to stop it.]\nTerminal output:\n${D}`
  : `[Terminal ${t} notification: command completed${R}. The terminal has been cleaned up.]\nTerminal output:\n${D}`;
this._chatService.sendRequest(i, F, { ...f, queue: "steering", isSystemInitiated: true,
  systemInitiatedLabel: d(32905, null, p), terminalExecutionId: t });
```

第二个唤醒点是脚本卡在等待输入时：`onDidDetectInputNeeded` 同样走这条 `sendRequest`（`[Terminal t notification: command may be waiting for input — assess the output below.]`）。

流程归正：

```mermaid
flowchart TB
  subgraph S1["① 启动"]
    A1["①.1 run_in_terminal<br/>mode=async 启动脚本"]
    A2["①.2 本轮 turn 正常结束<br/>会话静默，不是关掉"]
  end
  subgraph S2["② 托管"]
    B1["②.1 终端由宿主托管<br/>进程继续跑"]
    B2["②.2 脚本退出、返回 exitCode"]
  end
  subgraph S3["③ 注入"]
    C1["③.1 宿主 sendRequest<br/>queue=steering · isSystemInitiated"]
    C2["③.2 注入 [Terminal uuid notification]<br/>带 terminalExecutionId 与输出"]
  end
  subgraph S4["④ 醒来"]
    D1["④.1 起新 turn，读输出继续干活"]
  end

  A1 --> A2
  A2 --> B1
  B1 --> B2
  B2 --> C1
  C1 --> C2
  C2 --> D1

  classDef blueB fill:#228be6,color:#ffffff,stroke:#1864ab,stroke-width:2px
  classDef grayB fill:#868e96,color:#ffffff,stroke:#495057,stroke-width:2px
  classDef greenB fill:#2f9e44,color:#ffffff,stroke:#1b6b2f,stroke-width:2px
  class A1,C1,C2 blueB
  class A2 grayB
  class B1,B2,D1 greenB
  style S1 fill:#E3F2FD,color:#1864ab,stroke:#1864ab,stroke-width:2px
  style S2 fill:#E3F2FD,color:#1864ab,stroke:#1864ab,stroke-width:2px
  style S3 fill:#F1F3F5,color:#495057,stroke:#495057,stroke-width:2px
  style S4 fill:#E8F5E9,color:#1b6b2f,stroke:#1b6b2f,stroke-width:2px
```

两处易错措辞（与上图一致）：

- ②.1 是 **本轮 turn 结束**，不是 agent / session 结束；进程、扩展、session 对象都还活着。
- ④.1 不是「当成新的 user 消息」，而是 **`queue:"steering"` + `isSystemInitiated:true` 的系统发起请求**（`systemInitiatedLabel` 是 UI 上「不是人敲的」标记的来源）。

### 为什么输入框变空闲

输入框状态不代表会话生命周期。turn 结束后 chat session 只是「没有 active request」：

- 空闲期间没有任何东西被销毁：session model 还在 `_sessionModels`，chat session resource 有效，`onCommandFinished` 回调还挂着；
- 下一次 `sendRequest` 检查 `isReadOnly` / `isInputBlocked` / 是否有 pending，放行；`queuePendingRequest` 入队后 `processPendingRequests` 发现没有正在执行的请求，立即 `_sendRequestAsync` 起新 turn；
- 这条系统消息在 UI 上不算用户请求（`!j.isSystemInitiated` 过滤），不显示成气泡，显示为系统标记 / 分隔线；
- 空闲时用户自己打字也不冲突：两条都走 `addPendingRequest`，谁先入队谁先起 turn。

### 现场复现

```powershell
# mode=async，或同步跑到超时被移入后台
Write-Host "wake-demo: start $(Get-Date -Format o)"; Start-Sleep -Seconds 30; Write-Host "wake-demo: finished $(Get-Date -Format o)"
```

30 秒后会话收到注入原文（与 bundle 模板一字不差）：

```
[Terminal 6356d0dc-… notification: command completed. The terminal has been cleaned up.]
Terminal output:
wake-demo: start 2026-12-24T18:20:42…
wake-demo: finished 2026-12-24T18:21:12…
```

`. The terminal has been cleaned up.` 说明前台没有这个终端，走的是 else 分支。这期间没有轮询、没有定时器——是终端工具的「后台命令完成通知」把会话踢醒。

### 定时任务：不属于 agent

**两家都没有 cron / 调度器。** 正确做法是在外部加一个时钟，由它触发一次 agent run：

| 做法 | 机制 | 代价 |
|---|---|---|
| **A 外部调度器（首选）** | OS cron / systemd timer / Task Scheduler / Actions schedule / K8s CronJob → `pi -p "…"` 或宿主 `session.prompt` | 冷启动；要传会话 id 或每次新会话；非交互鉴权 |
| **B 宿主进程内 timer** | `setInterval` 查持久化 task 表 `next_run <= now` → claim → create/resume session → send prompt → await `agent_settled` → 记 outcome → 释锁 | 进程死了不准时；next_run 必须落盘；要写 misfire 策略 |
| **C 让 agent 自起后台命令当调度器** | `background_command` / `run_in_terminal` + sleep | ❌ 随会话 / 宿主生命周期走，无重启、无 daemon、无幂等——只能做「等一会儿再看」 |

B 的最小骨架：

```
tasks: { id, cron, prompt, workspaceId, sessionMode: new|resume, enabled,
         nextRunAt, lastRunAt, lastOutcome, lockUntil }

loop:
  due = popWhere(nextRunAt <= now && enabled && lockUntil < now)
  for task in due:
    if !claim(task.id) continue
    try:
      session = resume ? resumeSession(task.sessionId) : createSession(...)
      send(session, task.prompt)                  // 无交互；权限策略须预设
      outcome = await settle(session, timeout)     // agent_settled
      record(task.id, outcome)                     // 落盘、幂等
    catch e: recordFailure(task.id, e)             // 重试 / 退避
    finally: release(task.id); nextRunAt = nextCron(cron, now) → 写盘
```

真正难的不是「到点触发」，而是：触发什么（命令还是带完整上下文的会话）、会话复用 vs 新建、幂等与锁、misfire（停 3 小时恢复后补一次还是跳过）、时区 / DST（next_run 用 UTC）、无人值守的权限（没人点同意，靠预设）、超时 / 重试 / 退避 / 通知、可观测（runId、startedAt / settledAt、outcome、产物路径）。

**定时任务属于调度器，不属于 agent；agent 只是被调度的执行体。** 它也正好是「硬触发 + 软执行」：触发是环境事件（时钟 / CI），触发之后做什么仍是软的，绝不能用 agent 内部 sleep / 自循环当调度器。

---

[← 上一篇：计划、子代理与 DAG](./07-planning-and-orchestration.md) · [目录](../README.md) · [下一篇：结束条件与流式 →](./09-ending-and-streaming.md)
