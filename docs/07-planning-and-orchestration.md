# 07 · 计划、子代理、DAG 与「基于 pi」

## 结论

- 两家都把 plan 外部化成工具与文件，但定位不同：**pi 是「持续跟踪的待办列表」**（agent 边做边更新、用户可并发编辑、不变量写在代码里）；**Copilot 是「轻量 todo 列表 + 独立 Plan agent」**（todo 纯 prompt 驱动；Plan agent 只写 memory、只规划不实现、等用户批准）。
- **计划工具化买的不是「补推理能力」，而是「外部状态 + 协作 + 留痕」。** 判据：计划要不要给模型以外的东西看 / 改 / 存？
- **ThinkRail 是薄宿主**：进程内 `createAgentSession` 建会话 → 把扩展/技能路径喂给 pi → 订阅事件 → 投影成 WebSocket 帧给 UI。pi 拥有模型、压缩、成本、会话状态；宿主做串联、存储、审批、审计。
- DAG（`pi-dag`）是「定义 + 调度引擎」的复合体，**造好了、尚未接入** ThinkRail——「未接入」≠「弃用」。

## 1. pi / thinkrail：`pi-todos`

### 定位与结构

- chat 作用域的 TODO 列表，文件在 `.thinkrail/context/todos/<sessionId>.json`（worktree 根下、gitignore、随会话消失）。
- **文件是唯一真相**，`TodoStore` 每次操作重新读；agent 写，用户也从 UI 改；没有过期窗口。
- 两层：**group = 一次用户诉求**（标题写成结果，如 "Fix login redirect"），**item = 步骤**。group 状态**派生不存储**（全 done → done，有 in_progress → active，否则 pending），不会与步骤不一致。

### 7 个工具与结构不变量

`todo_list` / `todo_add` / `todo_update` / `todo_promote` / `todo_remove` / `todo_write` / `todo_plan_summary`。

| 不变量 | 做法 |
|---|---|
| 全表**恰好一个 `in_progress`** | 设新的会把旧的自动降回 `pending`，并在结果里报 `(paused: …)` |
| `todo_write` 永远不碰 loose lane | `WritePlan` 没有 `todos` 字段，重规划不会误造、修改或删除用户的原始条目 |
| `todo_write` 是保身份对账，不是覆盖 | 按 `(group title, step title)` 匹配，保留 id / status / summary / verification / artifacts；未匹配新建；组内省略的未完成 agent 步骤删掉；**loose 和任何 done 项永远保留**。代价：改标题 = 当成新步骤 |
| loose 是共享原始输入队列 | 用户在 UI 加，agent 也可 `todo_add`（不给 group / after）；排在渲染最后，保证「新请求排在你当前任务之后」 |
| `todo_promote` 是原子工具 | 把 loose 项变成 group（同 id 同标题），取代旧的「`todo_add group:` + `todo_remove`」两步 |

### 怎么让 agent 真的用起来：三层分工

| 层 | 装什么 | 证据 |
|---|---|---|
| **`before_agent_start` 注入短规则** | "有共享列表和 `todo_*` 工具；**加载条件**：用户要计划、或新工作至少三个实质步骤、**且已理解到足以规划**"；故意短且字节稳定 | `pi-todos/index.ts:15` 的 `TODO_RULE` |
| **bundled skill `todos`** | 粒度表（1–2 步不建表、3–7 步一组、>10 步拆多组）、严格按顺序、一次只做一个、先 `todo_list` 再选下一步、什么算「实质步骤」、各字段职责 | `packages/pi-todos/SPEC.md` |
| **工具 description** | 各自的不变量 | — |

SPEC 里记了一笔：他们试过把实时列表注入每个 prompt，又撤回了，改由工具 + skill 承载——**因为那是会变的状态，塞进 prompt 就是每轮复制一份、必然过期**。

### 反馈与闭环

- **结果里带提醒**（suggest-only）：`consistencyNudge` 在有未完成项却无 `in_progress` 时追加；`done` 之后点名该组下一个步骤；全做完提醒 `todo_plan_summary`，并回显已有 summary 让 agent 接着扩写。
- **`done` 时的收尾字段**：`summary` / `verification` / `commitSubject`——由 skill 要求、**非工具门禁**（工具不知道这步改没改代码）。
- **done 时宿主自动提交**该步改动并挂 `commit` artifact（文件列表读时从 git 派生）；plan 整体 summary 用 `## Summary` / `## Changes` / `## Testing` 三节，**宿主原样塞进 PR 正文**。

**没有「plan mode」**：pi 是 agent 边理解边发布、边做边更新；计划不是交付给别处的文档，而是工作原位。

## 2. pi 的 review 子 agent：有人查，但不保证一定查

四条触发路径，最终都调同一个 `startPlanReview / runReview`：

| 触发 | 谁发起 | 位置 |
|---|---|---|
| ① worker 调 `request_review`（主路径） | 写入代码的 worker 自己 | `agent/requestReviewTool.ts` |
| ② 修完自动重审 | 宿主监听 todo 工具结束事件 | `host/server.ts:1227` → `maybeAutoReReview` |
| ③ 用户点「审这一步」 | plan 页按钮 → RPC `todo.startReview` | `host/handlers.ts:1311` |
| ④ 用户点「全部审」 | plan 页按钮 → `todo.reviewAll` | `host/handlers.ts:1319` |

① 的流程：`claimItemReview` 防并发 → `settleChangeArtifacts` 等变更结算 → `startTodoReview` 生成待审包（commit 或文件 diff）+ `reviewedSha` → `runReview` 起子 agent → `parseVerdict` 从最终文本抓 ` ```json ` 块解析，格式不对就取消这次 review。

review 子 agent 怎么起（`agent/delegation.ts:267` 的 `runReviewSubagent`）：

- **hidden 的一次性子会话**：`visibility: "hidden"`，跑完 `dispose()`，不留常驻；
- **模型独立**：用 `reviewModel / reviewEffort`，没配就用宿主新聊天默认值，**不继承 worker 的模型和 effort**；
- **只读**：工具有 `read, grep, find, ls, bash, spec_*`，没有 edit / write；
- 能看到项目上下文文件（`contextFiles: true`）。

判定后 `recordVerdict`：`approve` 时若还有 open findings 不许批准，步骤保持 unreviewed；`request_changes` 登记 finding、记 `autoCycles`；是否自动修看配置——`reviewAutoFix` 默认 **false**、`reviewAutoFixRounds` 默认 3。自动修走 `deliverFixToWorker` 把 findings 发回 worker，不能自动修就交给用户。

**要点**：这个触发是软的——worker 得「记得调 `request_review`」，promptGuidelines 只是引导，没有硬兜底。**「有人去查」实现了，「一定会有人去查」没实现**（这正是 [02](./02-verification.md) 里「软触发」的实例）。

## 3. Copilot：两套东西

### A. `manage_todo_list`

- 普通 / agent 模式的会话内任务列表，输入 `{ operation: "read" | "write", todoList, chatSessionResource }`；宿主用 `ITodoListContextProvider` 读当前列表注入上下文。
- 靠 prompt 驱动（`taskTracking` 段）：
  - "utilize the `manage_todo_list` tool extensively to organize work and provide visibility into your progress"；
  - "mark tasks as in-progress when you begin, mark completed immediately after finishing each one - do not batch completions"；
  - 克制版："Skip task tracking for simple, single-step operations"。
- 未见持久化 / 不变量校验（不催「肯定没有」，只说「未见」）。
- 另有 `task_complete` 工具（bundle 注释：`Added task_complete tool for autopilot mode`）。

### B. Plan agent（独立的规划 agent）

最像「做 plan」的是一个**自定义 agent**，prompt 原文：

> You are a **PLANNING AGENT**, pairing with the user to create a detailed, actionable plan… **Your SOLE responsibility is planning. NEVER start implementation.**
> **Current plan**: `/memories/session/plan.md` - update using `#tool:vscode/memory`.
> STOP if you consider running file editing tools — plans are for others to execute. **The only write tool you have is `vscode/memory`**.

工作流是循环而非线性：

1. **Discovery**：收集上下文（`Explore` 子 agent / `searchSubagent`，跨多个独立领域可并行 2–3 个）；
2. **Alignment**：有歧义用 `askQuestions` 澄清；
3. **Design**：写出带显式依赖、phase、验证步骤、具体函数/类型/模式、关键文件路径、明确 scope 边界（做什么与不做什么）的计划，写入 `/memories/session/plan.md`，**并展示给用户**（文件只用于持久化）；
4. **Refinement**：修订 / 澄清 / 换方案 / 批准。相关工具名有 `exit_plan_mode`、`vscode_reviewPlan`。

### 对照

| | pi / thinkrail | Copilot |
|---|---|---|
| 计划存在哪 | `.thinkrail/context/todos/<session>.json`（结构化） | ① `manage_todo_list`（会话内）② Plan agent 的 `/memories/session/plan.md`（文档） |
| 结构 | **强结构**：group / item、派生状态、恰好一个 in_progress | todo 是 `{title, status}` 级；plan.md 是自由 Markdown（靠 prompt 规定内容） |
| 谁管不变量 | **代码**（store + 工具 schema + 派生状态 + 自动降级） | **模型自律**（prompt） |
| 触发建计划 | 规则 + skill：用户要计划，或 ≥3 个实质步骤且理解够了 | 常规 prompt（多步任务就建 todo），或用户显式选 Plan agent |
| 用户参与 | **并发可编辑**同一列表；agent 每次 `todo_list` 重读 | Plan agent 用 `askQuestions` 逐轮澄清，结束后展示计划等批准 |
| 计划 vs 执行 | 同一 agent 边做边维护（无独立 plan 阶段） | **分离**：只规划不实现，批准后别人执行 |
| 完成后 | summary / verification / commitSubject + 宿主自动 commit + review 子 agent | plan.md 供人看；todo 供进度 |

**pi 把 plan 做成「带结构约束的活文件」；Copilot 把 plan 做成「两件事」：轻量 todo 跟踪 + 独立 Plan agent 产出评审文档等批准。** 共同点：计划都不只存在模型脑子里；也**都不强制** agent 必须写计划——触发条件是规则 / skill / prompt 的文字，不是硬门禁。

## 4. 「plan 工具化是模型能力不够时期的产物」吗

一个 plan 工具（`todo_write` / `manage_todo_list`）提供四样东西，只有第 1 样和能力有关：

| 它提供什么 | 能力问题还是状态问题 | 模型变强会消失吗 |
|---|---|---|
| ① 让模型不至于忘记计划到哪一步 | 有点像能力（注意力），其实是**上下文窗口** | 部分消失，但不彻底——压缩会吃掉它 |
| ② 计划能被**宿主 / UI 读到**（渲染面板、派生状态、统计） | 状态 | ❌ 不会 |
| ③ 计划能被**用户并发修改** | 状态 | ❌ 不会 |
| ④ 计划能**跨轮持久化**（会话重开、压缩后还在） | 状态 | ❌ 不会 |

②③④ 跟「模型多聪明」无关：**它们要的是模型以外的那个副本。**

两家的模式其实是同一个：

> **状态硬（工具 / 文件），触发软（prompt / skill 让它去调）**

- `request_review`：调不调由模型决定（软），但一旦调了，子会话、verdict 解析、`autoCycles` 计数都是硬的；
- `todo_write` / `manage_todo_list`：建不建表由模型决定（软，规则还专门写了阈值「≥3 个实质步骤才建」「1–2 步不建」），但存储、派生状态、恰好一个 in_progress 是硬的。

「软的那部分本来就只该软」——什么时候建、要不要调，是判断力；硬的那部分（存哪、谁能改、不变式）从来不是靠自觉，靠自觉就会回到「没自觉就放过了」。

更尖锐的一点：**Copilot 的 Plan agent 存在的主要理由不是「模型不会规划」**，而是：

- **权限设计**：只写 memory、NEVER start implementation——规划的人不许动手，是分工；
- **批准闸门**：出计划 → 展示 → `exit_plan_mode` / `vscode_reviewPlan` → 人点头再执行。

这两条换个再强的模型也不会自动消失——**流程问题，不是智商问题**。

结论：

- 「plan 工具化 = 模型能力不够」这个因果不成立；工具化买的是**外部状态 + 协作 + 留痕**。
- 但直觉有一半对：**结构化 todo 列表 + 状态机 + 一堆 nudge** 这套，对简单的、不需要别人看的场景正在变成过度设计；模型够强时，能自己把计划保持在一段文本里。
- 判据：**计划要不要给模型以外的东西看 / 改 / 存？要 → 工具；不要 → prompt 就够。**
- 与其说「工具化是模型不够时期的产物」，不如说：**工具化是「计划需要离开模型脑子」的产物。**

## 5. DAG（`pi-dag`）

### 它是什么

- 结构由模型调 `dag_create` / `dag_edit` 写成 JSON 定义；写好后由**后端自己调度**：验证成环、端口兼容、readiness、attempt / activation、门禁、恢复。
- **一个节点 = 一件要 agent 干的活**；**一次 attempt = 一次真实会话**（失败重试是新 attempt、新 pi session，"each attempt owns one real pi session and numbered activations"）；`continue` / `answer` 复用同一 attempt；节点间有数据流、控制流、`context: fork`（无标记就是干净的新会话）；可有 human-only / human-or-controller 门禁；产出是不可变证据。
- 没有可视化，也没有 mermaid：`SPEC.md` 明确 "It is not bundled into ThinkRail and exposes no UI or wire implementation."，只暴露四个读接口（`listDags` / `getDag` / `getOutput` / `listHistory`）和一个 `execute`。
- 别把 `packages/spec-graph`（规格文档的引用图）和 `pi-dag` 混了。

### 未接入 ≠ 弃用

| 出处 | 原文 |
|---|---|
| `architecture.md` Decision 17 | "ThinkRail neither bundles it nor exposes it over the wire or in the UI." |
| `pi-extensions/SPEC.md:126` | "Not published: … `pi-dag` (until it has a consumer)." |
| `packages/server/src/agent/extensions.ts` | grep `pi-dag` 为空；`server/package.json` 无依赖 |

它的 `SPEC.md` 状态是 `active`、测试是活的、定义里写着 "selected future composition"（**未来**组合方式）。所以准确说法是「造好了、还没走到用它的那一步」。

不是「DAG 不好所以弃了」，而是**主线的问题用更轻的东西已经解决了**：

| DAG 提供 | ThinkRail 现在用什么 |
|---|---|
| 把任务拆成图 | `pi-todos`（group / item，边做边改） |
| 多个子任务 | `pi-subagents` / `pi-delegation`（一次性子会话） |
| 需要批准 | review 子 agent + 用户点按钮 |
| 长任务恢复 | 会话文件 + `agent_settled` 事件 |

### 是否过度设计 / 是否拖累模型

必要部分（不是过度设计）：持久化 + 租约 + 恢复、attempt 分离、门禁、幂等命令（`commandId`）——分布式调度的刚需。

可疑部分：图修改与证据模型的复杂度（`expectedVersion`、版本、授权、`ActivationRef`、reuse 校验、receipts —— `domain/SPEC.md` 的 Invariants 几乎每句都在防一种状态不一致），只在「可并发编辑、可重放、可手移交所有权」的假设下才必须；以及**固定图 vs 动态决策**——DAG 要求图提交时定义好，而 agent 做事经常边做边定。

对模型的影响：**拖累的不是「模型能干什么」，而是「模型改变主意的成本」。** 模型越强、越需要边做边改，改写图（`dag_edit` + `expectedVersion`）的税越重；而并行、重试、门禁、恢复这些模型自己做不到，DAG 买的是这些。

> 合适：明确知道要哪几步、需要并行 / 恢复 / 审批 / 审计。
> 不合适：探索性任务——正是模型变强后越来越常碰的。

ThinkRail 自己没把它放进影响用户体验的路径里，本身也是个信号：真实产品里「先定义图再跑」的需求还没强到值得付那份税。

## 6. ThinkRail 怎么「基于 pi」

不是「调用 pi 的 API 而已」，而是 **宿主进程里跑 pi 的引擎，宿主负责给它资源、订阅它的事件、把它的状态转成 UI**。`AGENTS.md` 原话：

> The app is **a thin host that runs `pi`** and bridges it to a rich UI; **`pi` owns models, skills, compaction, cost, and session state.**
> Run `pi` **in-process** through `@earendil-works/pi-coding-agent` (`createAgentSession`), **never as a subprocess** and never through a second agent runtime.

### 结构与分工

```mermaid
flowchart TB
  subgraph L1["① UI 层 · apps/web"]
    A1["①.1 React 面板<br/>只消费 contracts 的 DTO"]
  end
  subgraph L2["② 协议层 · packages/contracts"]
    B1["②.1 typed wire<br/>WebSocket 帧"]
  end
  subgraph L3["③ 薄宿主 · packages/server（进程内跑 pi）"]
    C1["③.1 AgentSessionManager<br/>建会话 · tab↔sessionId"]
    C2["③.2 事件投影<br/>PiEvent → UI 帧"]
    C3["③.3 扩展装配<br/>require.resolve 取扩展路径"]
  end
  subgraph L4["④ pi 引擎 · pi-coding-agent（in-process）"]
    D1["④.1 createAgentSession<br/>模型 · 工具循环 · 压缩 · 计费"]
    D2["④.2 SessionManager<br/>jsonl 会话文件 · resume / fork"]
    D3["④.3 按需装配的扩展包<br/>pi-todos · pi-spec-graph · pi-delegation"]
  end
  E1["⑤.1 pi-dag<br/>已实现 · 未接入 · 不随包发布"]

  A1 <-->|"WebSocket"| B1
  B1 <-->|"RPC · 事件"| C1
  C1 -->|"createAgentSession"| D1
  D1 -->|"加载"| D3
  D1 -->|"读写"| D2
  D1 -->|"PiEvent"| C2
  C2 -->|"fanOut"| B1
  C3 -->|"extensionPaths"| D3
  E1 -.->|"等 consumer"| D2

  classDef hostB fill:#228be6,color:#ffffff,stroke:#1864ab,stroke-width:2px
  classDef engineB fill:#2f9e44,color:#ffffff,stroke:#1b6b2f,stroke-width:2px
  classDef dataB fill:#099268,color:#ffffff,stroke:#087f5b,stroke-width:2px
  classDef muteB fill:#868e96,color:#ffffff,stroke:#495057,stroke-width:2px
  class A1,B1,C1,C2,C3 hostB
  class D1,D3 engineB
  class D2 dataB
  class E1 muteB
  style L1 fill:#E3F2FD,color:#1864ab,stroke:#1864ab,stroke-width:2px
  style L2 fill:#F1F3F5,color:#495057,stroke:#495057,stroke-width:2px
  style L3 fill:#E3F2FD,color:#1864ab,stroke:#1864ab,stroke-width:2px
  style L4 fill:#E8F5E9,color:#1b6b2f,stroke:#1b6b2f,stroke-width:2px
```

图例：蓝 = 宿主与协议（ThinkRail 自己的活）；绿 = pi 引擎与扩展包（借用的）；青 = 会话数据；灰 = 未接入的 pi-dag。

| pi 提供的（宿主不重造） | ThinkRail 自己做的 |
|---|---|
| `createAgentSession` 会话生命周期 | WebSocket 协议层（`packages/contracts`） |
| 模型调用、provider、模型目录（`ModelRuntime`） | `AgentSessionManager`：sessionId↔workspace↔tab 映射 |
| `SessionManager`（会话文件、resume、fork） | 事件投影（`sessionEventProjection.ts`、`fanOut`） |
| 工具执行循环（`tool_execution_*`、`stopReason`） | 扩展的发现、权限、准入、安装（`extensions.ts`） |
| 压缩、token 统计、成本 | 工作区、git、change set / turn 记录 |
| Skill、系统提示词、资源加载 | 审批 / 权限（`ask_user_question`、`needsConfirmation`） |
| 事件流（`agent_settled`、`tool_execution_*`…） | review 子 agent、todo 面板、历史索引、搜索 |

`AGENTS.md` 的另一句是边界纪律：**"`pi` owns state. The host exposes what pi reports rather than recomputing."**

### 接入长什么样（三步）

1. **建会话**：`createAgentSession({ ...agentOptions, modelRuntime, resourceLoader: await buildResourceLoader(...) })`（`agentSessionManager.ts:1826`）；
2. **挂扩展**：`buildResourceLoader` 里塞扩展工厂 + 用 `require.resolve("pi-todos/index.ts")` 这类路径，通过 `additionalExtensionPaths` / `additionalSkillPaths` 交给 pi；
3. **订阅事件**：会话的 `on…` 回调把 pi 事件推到 `setSessionPublisher`，`host/server.ts` 再 `fanOut` 到 WebSocket；
4. 定制：在 `pi.on("before_agent_start")` 钩子里往 `systemPromptOptions.sections` 注入规则（`pi-todos` 的 `TODO_RULE` 就是）。

**「按需调用」这一层存在，但那是第二个层次**——对 pi 的**扩展包**（`pi-todos`、`pi-spec-graph`、`pi-subagents`、`pi-delegation`、`pi-background-commands` 由 `require.resolve` 可选装配；`pi-dag` 是没装进去的那个）；而 `@earendil-works/pi-coding-agent` 和 `pi-ai` 是核心依赖，不是可选。

「神秘感」来自：pi 事件接口与 UI 之间隔了 wire / contracts / 投影一层（读代码时看到大量协议、帧、DTO，会以为在自建引擎），加上扩展机制又叠了一层（pi 的扩展 + ThinkRail 的扩展 SDK + 已安装扩展），再加上 `pi-dag` 这种独立包没人用，容易被误当主干。

**一句话：ThinkRail 的「基于 pi」= 进程内 `createAgentSession` 建会话 → 喂扩展/技能路径 → 订阅会话事件 → 转成 WebSocket 帧给 UI。**

---

[← 上一篇：元数据与幂等](./06-metadata-and-idempotency.md) · [目录](../README.md) · [下一篇：协议、IPC、hook 与唤醒 →](./08-communication-and-wakeups.md)
