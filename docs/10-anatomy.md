# 10 · agent 的五脏六腑与设计清单

## 结论

- 拆开 agent，除了循环之外，被点名最多的三个构件是：**进程内 timer（到点做维护）**、**后台命令（与当前 turn 并行执行）**、**事件钩子（生命周期上的介入点）**。
- **web 应用是 server → 许多 controller；agent 应用是 server → handlers（controller 层）→ manager → 许多常驻 agent loop。** agent loop 不是 controller——controller 短命、loop 常驻。
- 判断「该不该加某个机制」，最后都落在三张表：**速度（并行与时机）、边界（权限与隔离）、状态（记忆与一致）**。

## 1. 三个被点名的构件

### 进程内 timer：只做维护，不发起任务

thinkrail 宿主 `host/server.ts` 里的定时器（【查】）：

| timer | 位置 | 做什么 | 场景 |
|---|---|---|---|
| `reviewRefreshTimer` | `:439` | 周期调 `refreshOpenProjectReviews()` | 定期检查「会话已停但 review 未完成」，防止漏出结论 |
| `backpressureReconciler` | `:728` | 遍历 WebSocket：`settleSlowConsumer` + 解除终端背压 latch | 慢客户端 / 卡住的推送通道 |
| `hostUpdateTimer` | `:1352` | `checkForHostUpdate()` | 检查宿主版本更新 |
| `abandonmentSummaryTimer` | `:1360` | 每 60s `abandonmentReports.flush()` | 上报「请求被放弃」统计 |
| `reapTimers`（每 client 一个 `setTimeout`） | `:431`、`:458` | 断连后再等 `CLIENT_REPLAY_RETENTION_MS` 才清 replay / terminal / mcp / search | **断线重连宽限期**：重连可重放，超时才真清理 |
| `scheduleFlush`（`setTimeout(…, 0)`） | `pi-background-commands/src/extension.ts` | 把后台命令完成事件合并到下一 tick | 事件风暴合并 |

**共同点**：全是维护性、纠偏性定时器，**没有一个会在到点后替你发起一轮对话**。到点发起任务属于调度器（cron）的职责，两家都没有。

### 后台命令：长任务不阻塞当前 turn

`pi-background-commands`（SPEC + extension.ts）【查】：

- 工具 `background_command`，四个动作 `start` / `list` / `output` / `stop`；**非交互、无 stdin、无 PTY**；
- 最多 8 个活跃，保留最近 20 条完成记录；
- 输出是**最后 2000 行 / 50 KiB 的替换快照**，不是归档；
- 状态 `running / stopping / completed / error / stopped`；**只有执行器结算才算终态**，`stop` 是「请求取消」；
- 完成投递时机：`turn_end` / `agent_before_settle` 时 `flushCompletions`，`agent_settled` 再 `scheduleFlush()`，`before_agent_start` 清 held，`session_compact` / `session_compact_failed` / `session_tree` 也 flush。

**场景**：dev server、watch、长编译、不关的测试。本轮 turn 不一直等；跑完在下个 turn 边界通知模型。

### 事件钩子：生命周期上的介入点

pi 的 `pi.on(事件, fn)` 与 Copilot 的 JSON hook 已在 [08](./08-communication-and-wakeups.md) 展开。这里只记它们的分工：

| 构件 | 提供什么 |
|---|---|
| **timer** | **时间轴**：到点做维护 |
| **后台命令** | **并行执行**：长任务脱离当前 turn，完成时把结果送回来 |
| **事件钩子** | **介入点**：在「开始 / 输入 / 工具调用 / turn 边界 / 结算 / 压缩 / 退出」这些时机插入逻辑 |

## 2. 其余构件（以 thinkrail 目录 / 文件为证）

| 类别 | 构件 | 证据 |
|---|---|---|
| **大脑 / 循环** | agent loop、turn、settle | pi 引擎；`agentSessionManager.ts` |
| | 模型运行时、模型选择、thinking level | `modelRuntime`、`resolveNewChatModel`、`model_select` 钩子 |
| | 提示词装配 + skill 加载 | `before_agent_start` 各注入点 |
| | 上下文压缩 | `session_before_compact` / `session_compact`、`compactionEvents.test.ts` |
| **记忆 / 状态** | 会话存储、session tree、receipts / lifecycle | `persistence.ts`（`session-receipts.json`、`session-lifecycle.json`、`turns.json`、`chats.json`） |
| | todo 列表持久化 | `pi-todos/core/store.ts` |
| | 搜索索引 | `packages/server/src/search/` |
| | 历史 / 素材 | `history/`、`resourceHistory/`、`artifacts/` |
| **手（执行器）** | 工具注册表（read / grep / find / ls / bash / edit / write + 自定义） | pi 默认工具 |
| | 子代理 / 委派 | `pi-subagents`、`pi-delegation`、`agent/delegation.ts:267` |
| | 终端（PTY） | `packages/server/src/terminal/` |
| | MCP 外部工具 | `agent/mcp/` |
| | 工具前审批 / 门禁 | `mcp/sessionHost.ts`、`artifactsGuard.ts` |
| **感官 / 通信** | Wire 协议（WebSocket `/ws` + HTTP RPC） | `host/server.ts` `Bun.serve` |
| | 事件投影 | `sessionEventProjection.ts` |
| | 输入排队与背压 | `runQueue`、`backpressureReconciler`、`requestReplays` |
| | 附件 / 图片 / 语音 / 编辑器 | `images/`、`speech/`、`editors/` |
| **代谢 / 巡检** | timer 家族 | `host/server.ts` |
| | 文件监控 | `packages/server/src/watch/` |
| | 定时清理（client reap、trash） | `reapTimers`、`trash/` |
| **免疫 / 安全** | 认证、权限、信任 | `auth/`、workspace trust、`approvals` |
| | 输入 / 产物守卫 | `imageGuard.ts`、`artifactsGuard.ts` |
| **运维** | 日志、崩溃日志 | `log/`、`host/crashLog.ts` |
| | 遥测 | `analytics/`、`runAnalytics.ts`、`abandonmentReports` |
| | 更新 / 环境 / 启动 | `hostUpdateTimer`、`environment/`、`boot.ts` |
| **扩展体系** | 扩展目录 / 加载、skill、插件 | `extensions/`、`extension-catalog/`、`agent/extensions.ts` |
| | 编排（**未接入**） | `packages/pi-dag` |

**少一块**：两家都没有独立的长期记忆「写回 / 召回」管道 —— 详见 [11](./11-memory-and-prompt-cache.md)（Copilot 有 `vscode/memory` 三档 scope + 首轮注入，pi 侧是文件约定 + 扩展落盘）。

## 3. Web 应用 vs Agent 应用

「web 是 server 下许多 controller，agent 应用是 server 下许多 agent loop」——方向对，但要改一句：**在 agent 里与 controller 对应的是「分发层」(`handlers`)，agent loop 本身不是 controller。**

thinkrail 是 `server → handlers → manager → 多个 agent loop`：

- `host/handlers.ts:2052` 的 `dispatch()` = `handlers[method](params, ctx)`——一张 method → handler 大表，这才是 controller；
- `agent/agentSessionManager.ts` 里的 `sessions` Map，每个 entry 带一个 `AgentSession`，`:1826` 用 `createAgentSession(...)` 按需创建并长期保留；
- `host/server.ts` 的 `Bun.serve` `/ws` 是入口。

```mermaid
flowchart TB
  subgraph WEB["① Web 应用 · 请求驱动"]
    R1["①.1 HTTP 请求"] --> C1["①.2 controller ×N<br/>短命 · 请求完即结束"]
  end
  subgraph AG["② Agent 应用 · 事件驱动"]
    R2["②.1 Wire 请求 / 用户输入"] --> H1["②.2 handlers：method → handler 大表<br/>这层才是 controller"]
    H1 --> M1["②.3 agentSessionManager<br/>sessions: Map"]
    M1 --> L1["②.4 agent loop ×N<br/>常驻 · 有状态"]
    L1 --> T1["②.5 工具 / 钩子 / 压缩 / todo"]
  end
  K1["③.1 关键差异<br/>controller：一来一去，跑完即销毁<br/>agent loop：一次会话一条命，等事件、不退出"]

  C1 -.-> K1
  L1 -.-> K1

  classDef blueB fill:#228be6,color:#ffffff,stroke:#1864ab,stroke-width:2px
  classDef tealB fill:#099268,color:#ffffff,stroke:#087f5b,stroke-width:2px
  classDef greenB fill:#2f9e44,color:#ffffff,stroke:#1b6b2f,stroke-width:2px
  classDef grayB fill:#868e96,color:#ffffff,stroke:#495057,stroke-width:2px
  class R1,C1,H1,R2 blueB
  class M1 tealB
  class L1 greenB
  class T1,K1 grayB
  style WEB fill:#E3F2FD,color:#1864ab,stroke:#1864ab,stroke-width:2px
  style AG fill:#E8F5E9,color:#1b6b2f,stroke:#1b6b2f,stroke-width:2px
```

| 维度 | Web controller | Agent loop |
|---|---|---|
| 触发 | 一次请求来一次 | 一次会话建一次，之后一直等事件 |
| 生命 | 跑完即结束 | 直到会话关闭或退出 |
| 状态 | 无 / 每请求重建 | 有（会话历史、todo、连接、游标） |
| 里面在做什么 | 处理这一个请求 | 反复「模型思考 → 调工具 → 收结果 → 判断是否结束」 |
| 数量 | 每个路由很多个 | 每个 session 一个 |
| 分发 | 路由表 | `handlers` 表（`dispatch`） |

**一句话：agent = 分发层 + 一堆常驻循环。**

连接与对象层次（每个 tab 一条 WS、session 一个 loop、subagent hidden 不进表）见 [08](./08-communication-and-wakeups.md)。

## 4. 设计清单

| # | 判断问题 | 选 |
|---|---|---|
| 1 | agent 核心要多大？ | 三步循环 + tool schema/执行器；其余全在 harness |
| 2 | 长任务会超过步数吗？ | 加持久化 + 清单 + 压缩；需要上限时加**带收尾语义**的上限（先 wrap-up 再 abort） |
| 3 | 轮数上限还是 token 预算？ | 绑资源（token − reserve）为主；次数只作安全绳 |
| 4 | 压缩会丢历史吗？ | transcript append-only；压缩只改 context；摘要不能当唯一事实来源 |
| 5 | 谁来判定「完成」？ | 有人验收 → 软约束（仅给反馈/报告）；无人验收 → harness 触发 + 判据在模型外 + 退出码自记 |
| 6 | 自制检查会重复吗？ | 是命令重复、不是目的重复；靠 harness 自己的哈希账本省，不靠信模型 |
| 7 | 检查清单能标准化吗？ | 执行器标准化（跑命令/记退出码/留账本）；清单属于任务，不标准化 |
| 8 | 要不要硬拦截？ | 只硬在「便宜的状态转移校验」；昂贵动作（自动 review/fix）保持按需 |
| 9 | 计划该工具化吗？ | 计划要给模型以外的人看/改/存 → 工具；否则 prompt 够 |
| 10 | plan 的触发与不变量怎么分？ | 触发软（规则/skill），不变量硬（派生状态、恰好一个 in_progress） |
| 11 | 要不要 plan / subagent / DAG？ | 任务明确、需并行/恢复/审批 → DAG；探索性 → todo + subagent |
| 12 | 单机存储怎么选？ | 追加式 JSONL 为真相，元数据 JSON 原子写；强结构查询/全文检索 → SQLite + FTS5 |
| 13 | agent 能不能查元数据？ | 给只读查询工具 + 一份说明 skill（能力与用法分开）；别写进 system prompt |
| 14 | 元数据哪些能丢？ | 派生可重建（索引、diff、checkpoint）；状态机不可重建（lifecycle、receipt、lease） |
| 15 | 会不会重复执行？ | 幂等键 + 回执表；跨进程加 generation 所有权文件 / lease；进程内 Set 挡不住两个实例 |
| 16 | 执行环境安全吗？ | 本地：确认 + OS 机制，以人为最后防线；云端：容器 / microVM + 只读挂载 + 无网无凭据 + 用完即毁 |
| 17 | 容器能复用吗？ | 复用镜像与依赖（热池 / overlay）；不复用进程与可写运行态；同容器多任务要 uid + cgroup + kill 进程组 |
| 18 | 要不要分协议层？ | >1 前端、跨进程/跨机、权限要收在服务端 —— 任一为真就分；否则单进程更省 |
| 19 | hook 用进程内还是子进程？ | 要共享状态、改引擎行为 → 进程内（pi）；要隔离、可换语言 → 子进程 stdin/stdout（Copilot） |
| 20 | 会话停了怎么唤醒？ | settle 后外部注入消息（`sendUserMessage` / `sendMessage{triggerTurn}` / Copilot steering 通知）；绝不靠内部 sleep 当调度器 |
| 21 | 要做定时任务吗？ | 时钟放外部（cron / timer + 持久化 task 表 + lease + 幂等 + misfire 策略）；agent 只是被调度的执行体 |
| 22 | 任务何时结束？ | 自然结束 = 模型不再要工具；主动结束 = 用户 abort / 上限；`length`/溢出要重试而不是当完成 |
| 23 | 用什么方式调模型？ | 阻塞版适合极简演示；要实时输出用 SSE + 增量累积 + 读 `finish_reason`；把各厂商方言归一成统一 `stopReason` |

## 5. 参考路径索引

| 主题 | 位置 |
|---|---|
| 极简循环 / 验收清单 / 工作目录越界防护 | `mini-agent/agent.mjs`、`mini-agent/README.md` |
| 三份最小 IPC 演示 | `mini-agent/ipc-demo/{parent,child,framing,watch}.mjs` |
| pi 循环与工具 | `thinkrail/packages/pi-*/`、`@earendil-works/pi-coding-agent`（`stopReason`、`createAgentSession`） |
| 宿主入口、handlers、sessions Map | `thinkrail/packages/server/src/host/{server,handlers}.ts`、`agent/agentSessionManager.ts` |
| 事件投影 | `thinkrail/packages/server/src/agent/sessionEventProjection.ts` |
| 历史索引 / 检索 | `thinkrail/packages/server/src/history/{historyIndex,extract}.ts`、`search/` |
| todo / review / 委派 | `thinkrail/packages/pi-todos/`、`pi-delegation/`、`pi-subagents/`、`host/requestReview.ts`、`host/planReviewQueue.ts` |
| 后台命令 | `thinkrail/packages/pi-background-commands/`（SPEC、`extension.ts`） |
| DAG | `thinkrail/packages/pi-dag/`（`SPEC.md`、`persistence/ownership.ts`、`runtime/worker.ts`） |
| 协议、ID、workspace | `thinkrail/packages/contracts/src/{wsProtocol,domain}.ts`、`workspaces/workspaces.ts` |
| 前端传输与流式恢复 | `thinkrail/apps/web/src/transport/transport.ts`、`store/appStore.ts` |
| Copilot 扩展（SQLite、FTS5、tools、prompts、hooks 执行链） | VS Code 内置 `extension.js`（打包字符串） |
| Copilot 终端通知 / 取消 / workbench 侧 | VS Code `workbench.desktop.main.js` |
| `chronicle` skill（session store 契约） | VS Code `resources/app/extensions/copilot/assets/prompts/skills/chronicle/SKILL.md` |
| 环境位守卫 hook 实例 | `C:\Users\admin\.copilot\hooks\env-scope-guard.{json,cjs}`、`.state/` |

## 6. 收口

拆完一圈之后，最值得留下的几句话：

1. **循环极简，复杂度都在「边界」与「状态」上。**
2. **判据不能由被检查者掌握；授权是责任结构，不是信任概率；硬约束是浪花，要能退。**
3. **两家的共同形状：状态硬（工具 / 文件 / 账本），触发软（模型 / prompt / skill）。**
4. **时钟在外部，唤醒靠注入，连接按页面，事件按 session 路由，子代理 hidden。**
5. **没有调度器、跨进程锁在主线缺失、计算正确性靠执行器而不是模型**——这三条是理解两家的钥匙，也是自己动手前该先决定的事。

---

[← 上一篇：结束条件与流式](./09-ending-and-streaming.md) · [目录](../README.md) · [下一篇：记忆与提示词缓存 →](./11-memory-and-prompt-cache.md)
