# 11 · 记忆与提示词缓存：Copilot 的 memory 工具、pi 的文件约定

## 结论

- 记忆要分**四层**看：**指令记忆**（每轮进上下文的规则文件）、**会话记忆**（逐字 transcript）、**压缩记忆**（compaction 摘要）、**显式记忆工具**（agent 自己写/读）。前 3 层两家都有，第 4 层只有 Copilot 有平台级实现（`vscode/memory`），pi 靠扩展把状态落盘。
- **Copilot 的自动注入不是工具调用**：是 prompt 构建时把记忆 PromptElement 渲染进「全局上下文」那条 `UserMessage`，位于系统提示之后、历史之前。
- **触发条件只有一条**：新建会话的第一次请求（`history?.length === 0`）且记忆工具可用。内容渲染后写入首轮元数据 `renderedGlobalContext`（缓存键 = workspace folders），后续轮次直接复用字符串，**不再读盘、不再重渲染**。
- **防破坏提示词缓存靠三招**：首轮冻结、静态指令常驻 `SystemMessage`、`cacheBreakpoint`（`ephemeral`）+ 历史轮冻结（`isHistorical`）。
- pi 侧没有 memory 工具，记忆 = `AGENTS.md` 链 + skills + session 文件 + compaction + todo/spec；compaction 会把已加载技能正文摘要掉，thinkrail 用 `skillCarryover.ts` 每次压缩后补回。

## 1. 四层记忆

| 层 | 是什么 | pi / thinkrail | Copilot |
|---|---|---|---|
| ① 指令记忆 | 每轮都在上下文里的规则、约定、背景 | `AGENTS.override.md` → `AGENTS.md` → `AGENTS.MD` → `CLAUDE.md` → `CLAUDE.MD` 文件链 + skills | `AGENTS.md` / `CLAUDE.md` / `.github/copilot-instructions.md` / `.instructions.md`（`applyTo`）/ `.prompt.md` / `.agent.md` / `SKILL.md` |
| ② 会话记忆 | 逐字 transcript，可回放、可搜 | `~/.pi/agent/sessions`（按 cwd 分目录）+ history 索引 | SQLite 会话库（WAL）+ 云端 session |
| ③ 压缩记忆 | 上下文满时把旧内容换成摘要 | `compact()`、`generateSummary`、checkpoint | `/compact` 同类机制 |
| ④ 显式记忆工具 | agent 主动写、按需读 | **无内置工具**；`pi-todos`、`pi-spec-graph`、`pi-dag` 各自落盘 | **`vscode/memory`** + 三档 scope + 过期清理 |

## 2. Copilot：`vscode/memory` 与三档 scope

### 三档 scope（【查】bundle `memoryScopes` 原文）

| 档位 | 路径 | 作用域 | 进上下文的方式 |
|---|---|---|---|
| **User memory** | `/memories/` | 跨所有工作区、所有会话 | **自动加载**；原文：*"First 200 lines are loaded into your context automatically."* |
| **Session memory** | `/memories/session/` | 仅当前对话（如 `/memories/session/plan.md`） | **只出文件列表**，内容要 agent 用工具读 |
| **Repository memory** | `/memories/repo/` | 当前仓库、本地存储 | 同 User 档：文件列表 + 首轮注入 |

`memoryInstructions` 还要求 User 档**写短**：每条一行或短 bullet（因为它会自动注入）；按主题拆文件（`debugging.md`、`patterns.md`）；只记关键结论与踩坑；过时的要改或删。

### 落盘与清理（【查】）

- 基路径：`memory-tool/memories`（bundle 常量 `T1t`）；分别挂在扩展的 `storageUri`（工作区级）与 `globalStorageUri`（用户级）下。
- 清理：`IMemoryCleanupService` 启动时清 **14 天**（`H5i = 336*60*60*1e3`）未访问的会话目录并**排除 `repo`** → 会话级会过期，仓库级和用户级不会。
- 打开文件走虚拟 URI scheme `chat-memory-file`（workbench 内定义）；workbench 调扩展命令 `github.copilot.chat.tools.memory.resolveMemoryFileUri` 解析成真实路径。工具名在扩展里内部叫 `copilot_memory`，面向前端是 `vscode/memory`。
- 注入的 User 档提示语（【查】）：*"The following are your persistent user memory notes. These persist across all workspaces and conversations."*；空态引导用 memory 工具写入。
- 为了省工具调用，系统提示里还有一句（【查】）：*"Do NOT view your memory directory before every task. Your context is managed automatically. Only use memory as described in memoryInstructions."*

## 3. 记忆怎么进入上下文：PromptElement，不是工具调用

### 全局上下文消息的组成（【查】bundle 的 PromptElement 渲染树）

每个新会话先渲染一条「全局上下文」`UserMessage`（`c6e`），顺序为：

```
SystemMessage ...                        ← 系统提示、memoryInstructions（aze）等
UserMessage（全局上下文）:
  environment_info
  workspace_info
  context files        (Kre, priority:800, flexGrow:7)
  memory（wre）        ← 仅 isNewChat && 存在名为 "memory" 的工具
  tools / 其他 (eie)
  cacheBreakpoint      ← enableCacheBreakpoints 时
历史轮 ...
当前用户消息
```

记忆元素（`wre`）渲染三块：User 档正文、Session 档文件列表、Repo 档文件列表。User 档正文最多 **200 行**（bundle 常量 `R1t = 200`，跨文件拼接，每个文件以 `## <文件名>` 起头，跳过点文件）；Session / Repo 档只给**文件名**。渲染时发一条遥测 `memoryContextRead`，带 `userMemoryLength` / `sessionFileCount` / `sessionMemoryLength`。

关键代码（【查】）：

```js
render() {
  let e = !!this.props.availableTools?.find(n => n.name === "memory");
  return vscpp(Ba.UserMessage, null, /* environment_info, workspace_info, ... */,
    ..., vscpp(Kre, { flexGrow: 7, priority: 800 }),
    this.props.isNewChat && e && vscpp(wre, { sessionResource: this.props.sessionResource }),
    vscpp(eie, { availableTools: this.props.availableTools }),
    this.props.enableCacheBreakpoints && vscpp("cacheBreakpoint", { type: "ephemeral" }))
}
```

- `isNewChat = promptContext.history?.length === 0`
- `e` = 可用工具里有没有 `memory`

所以：**首轮请求**，记忆正文进上下文；之后的轮次，记忆内容**不再重新注入**（它已经作为会话历史/冻结的上下文留在首轮里）。会话中途用工具改了记忆文件，也不会改 prompt 的前缀——下一轮仍用旧的冻结内容。

## 4. 怎么不破坏提示词缓存

提示词缓存靠「前缀稳定」：前缀里变一个字，从那个位置起就全部重新计费。Copilot 的做法是四层冻结 + 断点标记。

### ① 全局上下文按会话冻结（【查】`getOrCreateGlobalAgentContextContent`）

```js
let r = this.props.promptContext.conversation?.turns.at(0);
if (r) {
  let d = r.getMetadata(IL);                    // IL = { renderedGlobalContext, cacheKey }
  if (d) {
    let p = this.instantiationService.invokeFunction(Fte);  // cacheKey = workspace folders 拼串
    if (d.cacheKey === p) return d.renderedGlobalContext;    // 命中 → 直接复用，不渲染、不读盘
  }
}
```

- 渲染结果写进会话第 0 轮的元数据 `IL(renderedGlobalContext, cacheKey)`（【查】结果处理里 `m?.renderedGlobalContext → setMetadata(new IL(...))`）。
- `cacheKey = Fte()` = 工作区目录列表用逗号拼起来（【查】`getWorkspaceFolders().map(n => n.toString()).join(",")`）。
- 结果元数据还回填 `renderedUserMessage`（`SS` 类）与 `promptTokens` / `outputTokens`（`TS` 类）。
- 同一会话后续轮次直接命中缓存字符串；只有换了工作区（cacheKey 变）才会重渲染一次。**缓存的键是工作区，不是轮次。**

### ② 指令/定制索引也冻结（【查】`getOrFreezeCustomizationsIndex`）

同样读第 0 轮元数据，按 cacheKey 冻结「定制项（instructions / agents / skills 等）索引」，用户没编辑就不重算。

### ③ 缓存断点：`cacheBreakpoint`（【查】）

- prompt 里标记为 `vscpp("cacheBreakpoint", { type: "ephemeral" })`（`$y = "ephemeral"`）。
- 两处放标记：全局上下文消息末尾；以及**当前轮**最后一次工具结果之后（`isLast: !isHistorical && ...`）。
- 转成各家协议：
  - provider 在 `bIi = new Set(["anthropic", "gemini", "openrouter"])` → `cache_control: { type: "ephemeral" }`；
  - 其他（OpenAI 兼容）→ `copilot_cache_control: { type: "ephemeral" }`（正文转文本时在内容末尾追加一行 `copilot_cache_control: { type: 'ephemeral' }`）。

### ④ 历史轮冻结、不再占断点（【查】）

- 历史消息走 `isHistorical: true`：不再渲染（用冻结文本）、`stripImages: true`、`enableCacheBreakpoints: false`。
- 也就是每条历史轮拼进请求的字符串不变，断点只在最新处打——前缀越长越省。

### 四条约等于不变式

1. **首轮内容只渲染一次**，之后一律复用冻结字符串（记忆、指令索引都是）。
2. **会变的东西放后面**：系统提示→全局上下文→历史→当前轮（断点跟着最新处走）。
3. **只读会变的内容一次**：记忆正文 200 行只在首轮读盘，后续轮次不读。
4. **变动靠工具写盘**，不靠改 prompt 前缀。

> 注：prompt-tsx 的 `priority` 排序语义属于【推】（bundle 里只见 `priority: 800` / `priority: 80` 等传参）；`cacheBreakpoint` 落在「全局上下文消息末尾」与「当前轮最后工具结果之后」是从渲染树与转换代码里读到的【查】。

## 5. pi / thinkrail 侧：没有记忆工具，靠文件约定

### ① 指令记忆

- 加载顺序（【查】`authoring/SPEC.md:31-44`、`pi-compatibility.md:510-512`）：从 `<agentDir>` 与从 cwd 向上到根，每个目录取第一个存在的 `AGENTS.override.md` → `AGENTS.md` → `AGENTS.MD` → `CLAUDE.md` → `CLAUDE.MD`。
- skills：`~/.pi/agent/skills`、`~/.agents/skills`、项目 `.pi/skills` / `.agents/skills`；可从 Claude Code、Codex、Copilot、Gemini 导入（`concepts.md:121-125`）；大目录由 `skillCatalog` 裁剪，按需用 `skill_search` 发现。
- ThinkRail 的 repeat hints：同一段长文本重复输入三次，提议存成 skill / prompt 模板 / `AGENTS.md` 规则（`README.md:53`）。

### ② 会话记忆

`<agentDir>/sessions`（`~/.pi/agent/sessions`，按 cwd 一层目录），history 有索引（`history/historyIndex.ts`）做回放/重建。见 [04](./04-storage-and-search.md)。

### ③ 压缩记忆

`compact()` + `generateSummary` 产出摘要并记 checkpoint；预算参数 `reserveTokens` / `keepRecentTokens`（已知限制见 `pi-compatibility.md:720-731`）。

⚠️ 两个细节（【查】）：
- **compaction 会把已加载技能的正文摘要掉**（read 结果到摘要器被截），pi 不会自动挂回 → thinkrail 在 host 侧用 `skillCarryover.ts` 每次压缩后把技能正文重新注入（`pi-compatibility.md:675-679`）。
- 显示层不丢：`displayTranscript.ts` 把被摘要的 turn 补回 UI（`pi-compatibility.md:530-536`）。

### ④ 显式记忆

没有 memory 工具；`pi-todos`（`core/store.ts` tmp+rename）、`pi-spec-graph`、`pi-dag` 的 ownership/持久化文件都属于「agent 自己写的结构化记忆」。

## 6. 对照

| | pi / thinkrail | Copilot |
|---|---|---|
| 长期规则 | `AGENTS` 链 + skills | 同族一堆指令文件 + skills |
| 会话记录 | JSONL 文件 + history 索引 | SQLite + 云端 session |
| 压缩 | pi `compact()` + host `skillCarryover` | 有 compaction（细节未深挖） |
| 显式记忆 | 无内置工具，靠 todo/spec/DAG 落盘 | `vscode/memory` 三档 scope + 14 天清理 |
| 自动注入 | 上下文文件 + skills 每轮装配 | 指令文件 + user memory 前 200 行，**首轮冻结** |
| 缓存保护 | 见 [03](./03-context-and-history.md)（压缩阈值、keepRecent） | 冻结全局上下文 + `cacheBreakpoint` + 历史轮冻结 |

## 7. 对 mini-agent 的启示

1. **指令记忆最便宜**：一个固定的 `SYSTEM_PROMPT` 段 + 一个 `AGENTS.md` 读进来拼在最前，就够用。
2. **要自动注入就首轮冻结**：只在新会话第一次请求里渲染/读盘，把结果存进消息或文件；不要每轮重算——既慢又毁前缀。
3. **稳定前缀放最前，易变内容放最后**：系统提示 → 背景/记忆 → 历史 → 当前消息。缓存失效的代价就是重新计费。
4. **写记忆和读记忆分开**：读是自动注入（首轮），写是工具（agent 按需调用并落盘）。
5. 如果以后要照 Copilot 做，最小版三步：`/memories/` 目录、写工具、首轮注入前 N 行——**过期清理可以先不做**。

---

[← 上一篇：五脏六腑与设计清单](./10-anatomy.md) · [目录](../README.md) · [下一篇：llmwiki →](./12-llmwiki.md)
