# 18 · 与微软 AI Agents for Beginners 的分工对照

## 结论

- 微软那套是 **`microsoft/ai-agents-for-beginners`**：18 课、MIT、2026-12-25 看是 84.1k star、118 位贡献者、50+ 语言翻译（含 zh-CN）【查】。
- **两者不是一类，不构成替代**：它教「**怎么用框架把 agent 搭出来**」，本系列拆「**真实产品（ThinkRail / pi、VS Code Copilot）跑起来是什么样**」。
- 它把技术底座写死在 **Microsoft Agent Framework + Microsoft Foundry** 上，示例是能跑的 notebook；本系列的证据是**源码与 bundle 字符串 + 行号**，分【查】/【推】。
- 互补而非互斥：**学「该用什么」看它；想懂「为什么只能这么写、真实产品怎么做的」看本系列**。
- 本系列缺的两块它正好有：**设计模式全景**与**协议全景（MCP / A2A / NLWeb）**；直接借，不必重写。

## 1. 它是什么（2026-12-25 快照）【查】

| 项 | 值 |
|---|---|
| 仓库 | `github.com/microsoft/ai-agents-for-beginners`（public，MIT） |
| 规模 | 18 课；84.1k star / 27.5k fork / 118 contributors |
| 形态 | 每课 = README 正文 + 视频（部分有）+ Python/.NET notebook |
| 语言 | 50+ 种翻译（由 `Azure/co-op-translator` 维护），含简体中文 |
| 底座 | Microsoft Agent Framework（MAF）+ Microsoft Foundry（Azure 订阅）；多数云示例在 notebook 里调 Responses API |
| 辅助 | `STUDY_GUIDE.md`（学习路径 + 每课复习题）、`00-course-setup`、Discord |

### 18 课清单

| # | 主题 | # | 主题 |
|---|---|---|---|
| 01 | Intro to AI Agents and Agent Use Cases | 10 | AI Agents in Production |
| 02 | Exploring AI Agentic Frameworks | 11 | Using Agentic Protocols（MCP, A2A, NLWeb） |
| 03 | Understanding AI Agentic Design Patterns | 12 | Context Engineering for AI Agents |
| 04 | Tool Use Design Pattern | 13 | Managing Agentic Memory |
| 05 | Agentic RAG | 14 | Exploring Microsoft Agent Framework |
| 06 | Building Trustworthy AI Agents | 15 | Building Computer Use Agents（CUA） |
| 07 | Planning Design Pattern | 16 | Deploying Scalable Agents |
| 08 | Multi-Agent Design Pattern | 17 | Creating Local AI Agents |
| 09 | Metacognition Design Pattern | 18 | Securing AI Agents |

## 2. 定位对照

| | 微软 AI Agents for Beginners | 本系列（agent-anatomy） |
|---|---|---|
| 定位 | **入门课程**：把 agent 做出来 | **源码解剖**：把 agent 拆开 |
| 读者 | 想上手做 agent 的开发者 | 想自己造内核、要改 agent 实现的人 |
| 素材 | MAF / Foundry 的 API 与模式 | ThinkRail(pi) 与 VS Code Copilot 的**真实源码** + 行号 |
| 证据 | 示例代码能跑就算对 | 【查】/【推】分离，能引到 bundle 原文才下结论 |
| 覆盖面 | **模式全**（RAG、CUA、A2A、安全、部署都有课） | **机制深**（事件、结束判定、幂等、沙箱、压缩、缓存、checkpoint、分层） |
| 时效 | 跟框架版本走（仓库上周还在改第 08 课） | 锚定 2026-12-23/24 的源码快照，会漂 |
| 体量 | 18 课 + 50 种语言 + 视频 | 18 篇 + 术语 / 证据约定 |

## 3. 课程有、本系列没有的

| 课程带来的东西 | 为什么本系列没覆盖 |
|---|---|
| **Agentic RAG / 检索**（第 5 课） | 只在 [12](./12-llmwiki.md) 从 llmwiki 角度反向讲，没有正面写 RAG 管线 |
| **Metacognition 设计模式**（第 9 课） | [15](./15-self-description-and-maintenance.md) 讲的是「自省 / 自描述 / 自维护」**实现**，不是设计模式 |
| **Agent 协议全景**（第 11 课：MCP / A2A / NLWeb） | [08](./08-communication-and-wakeups.md) 只讲 IPC / hook / 唤醒，没碰 A2A、NLWeb |
| **Computer Use / 浏览器代理**（第 15 课） | 未涉及 |
| **本地 agent**（第 17 课）、**安全专题**（第 18 课） | [05](./05-sandbox.md) 只讲沙箱隔离 |
| **多语言 + 视频 + 可跑代码** | 纯文字 |

## 4. 本系列有、课程没有的

| 本系列的覆盖面 | 对应篇 |
|---|---|
| 真实产品内部：PromptElement 首轮冻结、`cacheBreakpoint`、`copilot_sessionStoreSql`；ThinkRail 的 `turns.json` tree 快照、`session-lifecycle` / `receipts` | [11](./11-memory-and-prompt-cache.md)、[14](./14-checkpoints.md) |
| 协议实现层：stdio 分帧、背压 `drain` / `HeldSnapshots`、`settle` 语义、脚本唤醒 | [08](./08-communication-and-wakeups.md) |
| 幂等与元数据分类：哪些能丢（可重建）、哪些不能（`lifecycle.outcome`、`receipts.handled`） | [06](./06-metadata-and-idempotency.md) |
| 可恢复性：操作日志 + epoch vs git tree 快照 | [14](./14-checkpoints.md) |
| 提示词缓存作为**架构约束** | [11](./11-memory-and-prompt-cache.md) |
| 自描述 + 自维护的 spec-graph 配方 | [15](./15-self-description-and-maintenance.md) |
| llmwiki 数据库引擎草案 | [12](./12-llmwiki.md)、[13](./13-llmwiki-engine-draft.md) |

## 5. 同一个题目，两种答法

| 题目 | 课程 | 本系列 |
|---|---|---|
| 记忆 | 第 13 课：MAF 的 memory 组件怎么用 | 四层记忆；首轮渲染后**冻结**，改上下文会毁缓存（[11](./11-memory-and-prompt-cache.md)） |
| 上下文工程 | 第 12 课：什么该放进上下文 | 压缩预算怎么算、transcript 只追加、`IL{}` / `SS{}` 冻结（[03](./03-context-and-history.md)、[11](./11-memory-and-prompt-cache.md)） |
| 多智能体 | 第 8 课：编排模式 | ThinkRail 的 pi-dag / subagents / lease（[07](./07-planning-and-orchestration.md)） |
| 可信 | 第 6 课：怎么做出可信 agent | 不变量是「判据不能由被检查者掌握」（[02](./02-verification.md)） |
| 生产 | 第 10 课：上生产的要点 | 云化要**翻转**所有权：云是真相、本地是缓存（[04](./04-storage-and-search.md)） |
| 安全 | 第 18 课：怎么 secure | 本地以人为最后防线、云端硬边界（[05](./05-sandbox.md)） |

## 6. 结论怎么用

- **学「怎么搭」→ 看微软那套**（代码能跑、模式全、有中文）
- **懂「为什么这么搭才不出问题、真实产品到底怎么做」→ 看本系列**
- 两者几乎不重叠：课程讲**该用什么**，本系列讲**真做出来是什么样、以及为什么只能这么样**。
- 真要补短板，直接引用课程即可，不必把「设计模式」「协议全景」重新写一遍。

---

[← 上一篇：对新开发 agent 的启示与展望](./17-implications-and-outlook.md) · [目录](../README.md) · 系列（本版）完结
