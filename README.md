# Agent 内核解剖：从 150 行极简实现到 ThinkRail / Copilot 的真实形态

2026-12-25

用一个约 150 行、零依赖的 Node.js agent 作为解剖起点，对照 ThinkRail（基于 pi 引擎）与 VS Code Copilot 的源码实现，逐层拆开 agent 的：

**循环 → 验收 → 上下文 → 存储 → 沙箱 → 元数据 → 编排 → 通信 → 结束条件 → 整体结构 → 记忆与提示词缓存 → llmwiki → llmwiki 数据库引擎草案 → checkpoint → 自描述与自维护 → harness 分层 → 启示与展望 → 与微软官方教程的分工对照**

每一篇都尽量做到三件事：

1. **先给结论**，再展开机制；
2. **代码有依据**——路径 + 行号（以 2026-12-23/24 的源码快照为准，第 11 篇补于 12-25，可能随版本漂移）；
3. **分清「查到的」和「推演的」**，不把设计推演讲成对方实现。

## 我的问题

做这轮研究之前记下的原始问题，按原话保留——先问对，再找证据。**思考比解答更重要。**

1. agent都有哪些事件？
2. 怎么做压缩的？
3. 怎么优雅收尾？
4. 压缩上下文等于压缩了会话历史吗？
5. 那对会话历史是怎么管理的？怎么存储的？数据库还是文件？怎么支持会话历史反查的？
6. 怎么做记忆的？
7. 做成云端的话怎么改造？
8. 沙箱是如何实现的？本地沙箱和云端沙箱在实现和要求上有什么不同？
9. 都有哪些元数据？为什么要有这些？
10. 涉及到计算的时候怎么确保计算结果是正确的
11. 怎么触发校验agent
12. 怎么做plan的
13. 怎么做定时任务的
14. 什么场景下会有同一个任务两个进程同时跑？
15. 同一任务两个进程同时跑怎么办？
16. 拆开agent的五脏六腑，进程内 timer,后台命令,事件钩子都是什么作用（换句话说，哪些场景会用到）？除了这些还有哪些脏腑结构？
17. 怎么做hook的，怎么做定制hook?
18. 怎么做脚本唤醒的
19. 单次任务执行是怎么结束的？大部分都是agent自行结束吗？有没有主动结束的机制？
20. 怎么判断模型的输出流结束了？
21. 有llmwiki机制吗？
22. 如果做成云端agent,应该怎么改造
23. 引擎如果不做关系，那我觉得就过分了——不存正文、不做检索、不建图索引，那引擎还剩下什么？它算什么？
24. 我想像发明图数据库一样发明 llmwiki 数据库引擎
25. checkpoint 怎么做的？
26. 原理与 git 相似不？
27. ThinkRail 和 pi 采用的是 git 快照吗？
28. tree 对象和 commit 类似吗？tree 是不是更底层，commit 里其实有 tree？
29. 怎么做的自解释自维护？copilot 能查自己的 session 就是自解释
30. 你会怎么给 pi 和 copilot 的 harness 分层？
31. 对于新开发 agent 的启示和展望
32. 微软也有一套 agent 教程吧，咱们这个和他那个对比咋样？

> 注：第 6 条（记忆）见 [11](./docs/11-memory-and-prompt-cache.md)；第 21 条（llmwiki）见 [12](./docs/12-llmwiki.md)；第 23–24 条（引擎）见 [13](./docs/13-llmwiki-engine-draft.md)；第 25–28 条（checkpoint）见 [14](./docs/14-checkpoints.md)；第 29 条见 [15](./docs/15-self-description-and-maintenance.md)；第 30 条见 [16](./docs/16-harness-layers.md)；第 31 条见 [17](./docs/17-implications-and-outlook.md)；第 32 条见 [18](./docs/18-microsoft-course-comparison.md)；其余问题在下面各篇中有对应。

## 证据标记约定

| 标记 | 含义 |
|---|---|
| 【查】 | 读过源码 / bundle 字符串 / 运行实测得到的事实 |
| 【推】 | 基于已有事实的推演或设计建议，不代表对方实际实现 |
| ⚠️ | 证据缺口或容易误解的边界 |

对 Copilot 的源码证据来自打包后的 `extension.js` / workbench bundle 的字符串与片段（无原始源码），所以只对「能引到原文」的部分下结论；未定位到的机制明确标「未找到」，不补写。

## 起点：mini-agent

研究起点是三个问题：**agent 的核心循环到底有多小？剩下的代码都在干什么？这两家产品把哪部分做厚、哪部分做薄？**

`mini-agent/agent.mjs` 只用三块拼出可运行的 agent：

```js
// ~150 行，零依赖（Node 22 原生 fetch）
for (let turn = 1; turn <= MAX_TURNS; turn++) {
  const { choices } = await callModel(messages);     // ① 调模型
  messages.push(choices[0].message);                 // ② assistant 消息必须回填
  if (message.tool_calls?.length) {
    for (const call of message.tool_calls) {
      const output = await runTool(call.function.name, args);   // ③ 执行工具
      messages.push({ role: "tool", tool_call_id: call.id, content: String(output) });
    }
    continue;                                        // 带着结果再问一次
  }
  return message.content;                            // 没有 tool_calls → 自称完成
}
```

跑通之后，它和 ThinkRail / pi 的差距，恰好就是「harness」的全貌。

## 系列目录

| # | 篇名 | 核心问题 | 一句话结论 |
|---|---|---|---|
| [01](./docs/01-core-loop.md) | 150 行循环与 harness 的边界 | agent 核心到底有多小？harness 里哪部分会随模型变强而变薄？ | 循环只有三步；harness = 能力补偿（会变薄）+ 契约环境（不会消失） |
| [02](./docs/02-verification.md) | 自查闭环：硬约束、软触发与浪花 | 怎么建立强约束闭环？门禁到底该不该做？ | 要不要硬拦截取决于「最后一步由谁确认」；不变量是判据不能由被检查者掌握 |
| [03](./docs/03-context-and-history.md) | 上下文、压缩与会话历史 | 轮数上限和压缩是什么关系？压缩会删历史吗？ | 两者共用一笔 token 预算；压缩只改 context，transcript 只追加 |
| [04](./docs/04-storage-and-search.md) | 会话存储、检索与云端化 | 两家怎么存会话、怎么反查？上云要改什么？ | JSONL 内存索引 vs SQLite+FTS5；上云是搬真相、索引异步化、执行加租约 |
| [05](./docs/05-sandbox.md) | 沙箱与隔离：本地宽容、云端硬边界 | 沙箱隔离什么？复用容器还能并发吗？ | 本地以人为最后防线；云端按任务一次性、用完即毁 |
| [06](./docs/06-metadata-and-idempotency.md) | 元数据、turn 与幂等 | 元数据有哪些、为什么要有？会不会重复执行？ | 元数据回答「不读全量原文就能回答的问题」；状态机类元数据不可丢 |
| [07](./docs/07-planning-and-orchestration.md) | 计划、子代理、DAG 与「基于 pi」 | plan 该工具化吗？ThinkRail 怎么用 pi？ | 工具化买的是「外部状态 + 协作 + 留痕」；ThinkRail 是进程内装配 + 订阅的薄宿主 |
| [08](./docs/08-communication-and-wakeups.md) | 协议、IPC、hook 与脚本唤醒 | 分层怎么通信？会话停了怎么被唤醒？ | 引擎 + 协议 + 客户端是行业形态；唤醒 = 会话 settle 后外部注入一条消息 |
| [09](./docs/09-ending-and-streaming.md) | 任务何时结束、流式还是阻塞 | 自行结束的判定细节？输出是流式吗？ | 两家都以「模型不再要工具」为自然终点；mini-agent 是阻塞式，需 SSE 才能流式 |
| [10](./docs/10-anatomy.md) | agent 的五脏六腑与设计清单 | 除了循环还有哪些构件？怎么判断该加什么？ | 速度 + 边界 + 状态 = 三张判据表 |
| [11](./docs/11-memory-and-prompt-cache.md) | 记忆与提示词缓存 | 记忆怎么进上下文？改上下文会不会毁缓存？ | 四层记忆；注入靠 PromptElement 首轮冻结，不是工具调用；断点 + 历史冻结保前缀 |
| [12](./docs/12-llmwiki.md) | llmwiki：模式、引擎与企业级方案 | 两家有 llmwiki 吗？企业级缺什么？该造引擎吗？ | 两家都没内置；缺的是编译与写入治理层；PG 起步 + 自研 changeset，不自造存储格式 |
| [13](./docs/13-llmwiki-engine-draft.md) | llmwiki 数据库引擎草案 | 引擎不做关系就过分了？怎样像发明图数据库一样发明它？ | 页/源/有类型的边/changeset/治理状态是一等公民；原生操作 propose→apply；真相层外置，引擎不调 LLM |
| [14](./docs/14-checkpoints.md) | checkpoint：操作日志与 git 快照 | 可恢复的编辑检查点怎么做？与 git 相似不？tree 比 commit 更底层吗？ | operation log + epoch 重放（VS Code）；git tree 快照只用于 diff（ThinkRail）；commit 里是一个 tree 指针 |
| [15](./docs/15-self-description-and-maintenance.md) | 自描述、自省与自维护 | 怎么做的自解释自维护？能查自己 session 算哪一种？ | 自省=读得到痕迹（Copilot 只读 SQL + skill）；自描述+自维护=spec-graph 五层闭环；校验靠门禁 |
| [16](./docs/16-harness-layers.md) | harness 分层：七层与三条横向件 | 怎么给 pi 和 Copilot 的 harness 分层？ | 按「变更频率 + 谁拥有状态」分七层；pi 在 L4/L6 切开，Copilot 一体化；可恢复性两家各一半 |
| [17](./docs/17-implications-and-outlook.md) | 对新开发 agent 的启示与展望 | 拆完两家，新 agent 能照抄什么？会往哪走？ | 三根硬约束（事件轴心、settled 才结束、缓存友好）；竞争点转向状态与治理 |
| [18](./docs/18-microsoft-course-comparison.md) | 与微软 AI Agents for Beginners 的分工对照 | 微软那套教程和本系列比怎么样？ | 它教「怎么用框架搭」，本系列拆「真实产品跑起来是什么样」；不重叠，互补 |

## 术语速查

| 词 | 含义 | 易混点 |
|---|---|---|
| **workspace** | ThinkRail 的隔离单位（git worktree + 分支）；Copilot 没有这个实体 | `workspaceId` 是随机 UUID，不是 git 生成的 |
| **session** | 一次对话 = 一个常驻 agent loop；pi 存成 `.jsonl` | sessionId 由 pi 的 SessionManager 生成（时间有序 UUIDv7 形态） |
| **turn** | 至少三种粒度：loop turn（一次模型调用）、QA turn（一问一答）、TurnChangeSet（一次请求到 settle） | 详见 [03](./docs/03-context-and-history.md) |
| **context** | 本轮发给模型的 `messages` 数组 | 可被压缩 |
| **transcript** | 会话的完整追加式流水账（可回放、可搜） | 压缩不动它 |
| **compaction** | 把旧上下文换成 LLM 摘要 + 保留最近若干 token | 不等于删历史 |
| **harness** | 循环之外的一切：工具、持久化、权限、压缩、UI… | 两条职责线，见 [01](./docs/01-core-loop.md) |
| **hook** | 生命周期事件上的介入点 | pi 是同进程函数；Copilot 是外部命令 |
| **settle** | 一轮彻底结束、会话空闲 | 空闲 ≠ 结束，可被再次唤醒 |
| **自省 / 自描述 / 自维护** | 读得到自己的痕迹 / 读得懂 / 改完必须同步 | 三件不同的事，见 [15](./docs/15-self-description-and-maintenance.md) |
| **epoch** | chat 编辑检查点里的时间点计数器 | 线性递增，可截断分支，不同于 commit hash |

## 来源

- `d:\home\mini-agent\`：`agent.mjs`（循环 + 可选验收清单）、`ipc-demo/`（三份最小 IPC 演示）、`playground/todo-cli/`（实跑产物）
- `d:\home\thinkrail\packages\**`：`pi-todos`、`pi-delegation`、`pi-subagents`、`pi-background-commands`、`pi-spec-graph`、`pi-dag`、`server`、`contracts`、`apps/web`
- VS Code 内置 Copilot 扩展 `extension.js` 与 workbench bundle（字符串证据）
- `C:\Users\admin\.copilot\hooks\env-scope-guard.{json,cjs}`：环境位守卫 hook 实例
