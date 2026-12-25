# 16 · harness 分层：七层与三条横向件

## 结论

- 分层的依据是「**变更频率 + 谁拥有状态**」，不是功能清单；相邻层之间只通过**事件 / 契约**交互。
- **七层**（自下而上）：L0 模型与传输 → L1 循环与终止 → L2 上下文与提示词 → L3 工具与执行 → L4 状态与持久化 → L5 自省与治理 → L6 宿主与呈现；外加**三条横向件**（权限 / 可观测 / 扩展生态），每层都要遵守，不属于任何一层。
- **切割线差异**：pi 在 **L4 / L6 之间切开**（内核 L0–L4 + 宿主 L5–L6），所以 ThinkRail 能换 UI、换协议、换存储而不动引擎；**Copilot 没切**，L1–L6 都在 `workbench.desktop.main.js` + `extension.js` 里。
- **一个对称的缺口**：L4 的「可恢复性」两家各有一半——Copilot 有 request 粒度的 checkpoint，pi 有（ThinkRail 加的）tree 快照；**没有一家把「快照 + 操作日志」放在同一层**。

## 七层

| 层 | 职责 | pi（含 ThinkRail 宿主） | Copilot |
|---|---|---|---|
| **L0 模型与传输** | provider 适配、流式解析、重试、token 统计 | `pi-ai`；流式事件 `message_update`（带 `partial` 快照）、`tool_execution_update`【查】 | 模型路由（`baseModel` / `preTunedModel`）、SSE parts、`response.cancel`、`copilot_cache_control` |
| **L1 循环与终止** | turn 边界、结束判定、上限、中止 | `agent_start` / `agent_settled`；`stopReason ∈ {stop, toolUse, length, error, aborted}`；`length` → compact 重试；`agent_before_settle` 可 `continue:true`；主会话**无步数上限**【查】 | request loop：无 tool call 即止；`toolCallLimit`（Autopilot ×1.5 → 200）；`yieldRequested`；`cancelRequest`；`task_complete` |
| **L2 上下文与提示词** | prompt 装配、指令文件、skills、记忆、压缩、缓存保护 | `before_agent_start` 写 `systemPromptOptions.sections["pi-spec-graph"]`（命名 section = diff patch，避免整段失效）；AGENTS → CLAUDE 链；`skillCarryover`；`compact()`【查】 | PromptElement 树；首轮渲染 global context（含 memory）并**冻结**（`IL{renderedGlobalContext, cacheKey}`）；历史 `SS{}` 冻结；`cacheBreakpoint` |
| **L3 工具与执行** | 工具注册、MCP、终端、子代理、钩子、后台命令 | 内置 `read / grep / bash / edit / write`；扩展 API `pi.on(...)`；`background_command`（≤8 活跃、2000 行输出快照）；pi-subagents / delegation；MCP host | 内置工具（`RunInTerminalTool` → `onCommandFinished` → `sendRequest(queued steering, isSystemInitiated)`）；MCP 客户端 + 注册表图标；JSON hooks |
| **L4 状态与持久化** | 会话记录、元数据、快照、索引 | `.jsonl` append-only；`session-lifecycle.json`（崩溃恢复）、`session-receipts.json`（幂等）、`turns.json`（tree oid，30 条/workspace）；compaction entry `firstKeptEntryId` + `systemMessage`【查】 | 本地 SQLite 六表 + FTS5；云端 session store（`chronicle`）；chat 编辑 checkpoint（operation log + epoch）【查】 |
| **L5 自省与治理** | 读自己、查元数据、校验、门禁 | `spec-graph`：`spec_search / grep / get / graph` + 管理工具 + `spec_validate`；CI `check-spec-surface`；PR checklist【查】 | `copilot_sessionStoreSql`（只读 SQL）+ `chronicle` skill；memory 三档 scope + 14 天清理 |
| **L6 宿主与呈现** | UI / 协议 / 多会话 / 信任 / 云化形态 | `packages/server`（WS / HTTP、timer、backpressure）+ `contracts`（wire）+ `apps/web\|cli\|desktop`；pi 是 **in-process 引擎**（`createAgentSession`） | workbench（chat widget、commands、`restoreCheckpoint`）+ extension host；**一体化产品** |

### 三条横向件

每层都要遵守，**不属于任何一层**：

1. **权限 / 沙箱 / 审批**：trust、approvals、MCP guard（[05](./05-sandbox.md)）
2. **可观测**：telemetry / OTel spans / `agent-traces.db`
3. **扩展生态**：skills、extensions、plugins、MCP

## 三条分界线（分层的价值在这）

1. **状态所有权**
   pi 的 `AGENTS.md` 明写 **"`pi` owns state. The host exposes what pi reports"**；Copilot 的状态在 workbench / SQLite / 云端。这条界决定云化的形态：[04](./04-storage-and-search.md) 的结论是 pi「本地文件即真相」，Copilot「云是真相、本地是缓存」。
2. **事件契约**
   pi 的对外接口是**事件流**（`agent_start` / `message_update` / `agent_settled`）；Copilot 是 **request / response + streaming parts + hooks**。轴心不同，导致「谁能被替换」不同。
3. **扩展点**
   pi 是 `package / extension + skill + MCP`（可安装、可替换）；Copilot 是 `extension + agent + skill + hook + MCP`（同一产品内注册）。

## 两家的切割线差异

**同一套七层，pi 在 L4 / L6 之间切开，Copilot 没切。**

| | pi（+ ThinkRail） | Copilot |
|---|---|---|
| 结构 | **内核（L0–L4）+ 宿主（L5–L6）**两段式 | **产品一体化**，L1–L6 都在 workbench + extension.js 里 |
| 结果 | ThinkRail 能换 UI、换协议、换存储，共用同一个引擎 | 换不掉宿主，只能换模型 / 工具 / MCP / 指令文件 |

**顺带一个对称的缺口**：L4 的「可恢复性」两家各有一半——Copilot 有 request 粒度 checkpoint（operation log + epoch），pi 没有；pi 有 tree 快照（ThinkRail 加的 `turns.json`），Copilot 没有。**没有一家把「快照 + 操作日志」放在同一层里**（[14](./14-checkpoints.md)）。

## 怎么用这张表

| 问题 | 看哪层 |
|---|---|
| 换模型 / 换 provider 要改哪里？ | L0（其他层不应感知） |
| 「跑完了」怎么判定？ | L1（`agent_settled` 才可靠，[09](./09-ending-and-streaming.md)） |
| 加了动态内容会不会毁缓存？ | L2（命名 section、首轮冻结，[11](./11-memory-and-prompt-cache.md)） |
| 长任务怎么不阻塞 turn？ | L3（后台命令 + 完成注入，[10](./10-anatomy.md)） |
| 崩溃后能不能恢复？能不能幂等？ | L4（lifecycle / receipts / tree 快照，[06](./06-metadata-and-idempotency.md)） |
| agent 怎么知道「自己做过什么」？ | L5（只读 SQL + skill 契约，[15](./15-self-description-and-maintenance.md)） |
| 能不能换掉 UI / 上云？ | L6 与 L4 的所有权界线（[04](./04-storage-and-search.md)） |

---

[← 上一篇：自描述、自省与自维护](./15-self-description-and-maintenance.md) · [目录](../README.md) · [下一篇：对新开发 agent 的启示与展望 →](./17-implications-and-outlook.md)
