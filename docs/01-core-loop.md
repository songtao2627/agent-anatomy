# 01 · 150 行循环，与 harness 的边界

## 结论

- agent 的核心循环只有三步：**调模型 → 模型要工具就执行 → 把结果塞回历史再调模型**。
- 模型不执行任何东西，它只「声明」要调哪个工具、参数是什么；循环负责真的执行。
- 围绕循环的一切叫 **harness**。harness 分两条职责线：**能力补偿型会变薄、甚至消失；契约环境型不会消失**。
- 一条可用的判据：**这条 harness 功能是在「教模型怎么做」，还是在「定义系统必须守的约定」？**

## 1. 最小循环里的两个关键点

```js
const messages = [
  { role: "system", content: SYSTEM_PROMPT },
  { role: "user", content: prompt },
];

for (let turn = 1; turn <= MAX_TURNS; turn++) {
  const { choices } = await callModel(messages);
  const message = choices[0].message;
  messages.push(message);                     // ← 关键点 1
  if (message.tool_calls?.length) {
    for (const call of message.tool_calls) {
      const args = JSON.parse(call.function.arguments || "{}");
      const output = await runTool(call.function.name, args);
      messages.push({                         // ← 关键点 2
        role: "tool",
        tool_call_id: call.id,
        content: String(output),
      });
    }
    continue;
  }
  return message.content;
}
```

1. **assistant 消息必须原样回填**。带 `tool_calls` 的 assistant 消息，连同每个 `tool_call.id`，要跟后面 `role: "tool"` 的消息一一对应，模型才知道哪条结果属于哪次调用。
2. **工具报错不中断循环**，把错误字符串交给模型，让它自己决定下一步。`runTool` 的 `catch` 返回 `` `工具出错: ${err.message}` `` 而不是抛出。

把这张实现和 pi 对照：

| mini-agent | pi / thinkrail |
|---|---|
| `message.tool_calls` 非空 | `stopReason === "toolUse"`（`packages/pi-dag/domain/state.ts`） |
| `messages` 数组 | `AgentSession` 的消息历史 / transcript |
| `TOOLS` + `runTool` | tool registry + extension 注册的 tool |
| 直接 `fetch` | `@earendil-works/pi-ai` 的 provider 适配层 |
| 一次 `agent(prompt)` | 一次运行；thinkrail 在其外套了持久化、worktree、subagent、compaction、权限确认、UI |

## 2. 第一眼容易误读的三件事

跑一个多步骤任务时，看起来像「模型一口气调用了所有工具、没有思考、没有出错」。这是三件事叠出来的错觉：

| 现象 | 真相 |
|---|---|
| 同轮出现多个 `tool_calls` | **并行工具调用**是协议允许的：模型判断哪些调用彼此独立，一次性发出，能省往返。有依赖的调用（先写文件再跑测试）必然分轮 |
| 「没有思考」 | 端点会在响应里返回 `reasoning_content`；极简版最初没有打印它 |
| 「没有错误处理 / 调整」 | 工具失败只是把错误字符串塞回消息，控制台不报错；旧版日志也没有轮次边界 |

验证过一次「并行是否正常」的最直接方法：在日志里打印 `── turn N ──`，并打印 `message.content` 与 `reasoning_content`。并行调用会按顺序全部执行完才回模型——中间没有确认、也没有中途中断。`run_command` 是真在本机执行模型给出的命令，这是极简版的固有风险。

## 3. 长程任务靠的不是循环

用「从零写一个零依赖 todo-cli CLI + 测试 + README，自己跑测试直到通过」这类提示词压测，能看出循环之外缺的是一整层：

| 长程任务需要 | 极简版状态 |
|---|---|
| 持久化与断点续跑 | ❌ 消息只在内存，进程结束即丢 |
| 上下文压缩 compaction | ❌ 聊久了撑爆 context |
| 任务清单 todo | ❌ 步数一多会忘掉进度、漏步骤 |
| 轮数上限 | ⚠️ `MAX_TURNS = 20`，长任务必撞 |
| 自查闭环 | ⚠️ 只有 prompt 约束 |
| 增量编辑工具（edit 而非全量覆盖） | ❌ 只有 `write_file` 覆盖 |
| 搜索工具（grep / glob） | ❌ 只能靠 `run_command` 变通 |
| 子 agent、权限确认 | ❌ 无 |

一句话：**长程任务靠的是「清单 + 持久化 + 压缩 + 校验」，这些都不在循环里。** 极简实现的价值就在于让这件事变得可见——循环只有 8 行，剩下的全是外围机制。

## 4. harness 的两条职责线

「模型变强，harness 会变少」方向对，但变化方式不是整体变小：

| 类型 | 目的 | 模型变强后 |
|---|---|---|
| **能力补偿型** | 补模型做不到的事：few-shot 示范、CoT 触发词、手写 ReAct 模板、格式修补、分步规划提示、失败引导话术 | 变薄，甚至消失 |
| **契约与环境型** | 定义系统必须守的边界：权限确认、沙箱、并发隔离、持久化与断点续跑、审计与回滚、成本分层 | 不减，有的反而加重 |

已被模型吸收的例子：`Let's think step by step`、`Thought:/Action:` 文本协议、JSON 括号修补、多轮自我批判 prompt——现在要么是模型原生能力（reasoning / tool calling / structured output），要么不再需要。

不会消失的理由与模型聪明与否无关：

- **并发隔离**：两个 agent 同时改同一个文件会互相干扰。thinkrail 用 git worktree 解决的是冲突，不是「模型笨」。
- **责任边界**：模型变强不会让它「有权」删生产库。权限确认、沙箱是人的授权问题。
- **进程会死**：断点续跑、会话持久化解决的是进程异常退出后怎么恢复。
- **反直觉的一条**：模型越强，能跑的长程任务越长、自主动作越多，出错影响面越大——所以权限、可观测、回滚的价值反而上升。

## 5. 「模型越来越有边界感」：信任 ≠ 授权

| | 它会怎样 | 你能怎么用 |
|---|---|---|
| **判断质量**（模型内部） | 更及时识别风险、知道何时该问、主动上报异常 | 可以把「每次都问」变成「只在它判断高风险时才问」，减少打扰 |
| **授权结构**（系统外部） | 模型变强不会自动改变 | 仍然需要明确：谁批准、谁担责、出了问题如何追溯 |

关键句：**信任是主观概率，授权是责任结构。** 即使你 99.9% 相信它不会犯错，一旦出现不可逆后果（删库、发布、转账），出问题时也必须有人负责。

另外两个反直觉点：

1. 边界机制防的是「有说服力的错误」，不只是「笨模型」。弱模型说「我不能删这个库」；强模型会给出逻辑严密的理由证明「这次删库是安全的」。加上输入被污染、prompt injection 这类风险，问题在输入本身可能恶意。
2. 边界的形式会从「统一拦截」转为**按可逆性分级**：读文件、搜索直接放行；可通过 git 撤销的改动可直接执行；不可逆且影响大的必须确认。判据是**可不可逆**，不是「信不信它」。

## 6. 「薄」不等于「少」

ThinkRail 在 `goal-and-requirements.md` 里把自己定位成 *a thin host that runs pi*：薄在把 agent 循环交给 pi、把 UI/工作区/会话交给宿主；但它不缺事——worktree 隔离、权限确认、压缩、session 持久化、subagent 全都在。

它薄在**不重复造模型已有的能力**，并非省掉职责。同样的逻辑，「尽可能少」是持续审计、删掉过时补偿层的主动结果，不是自动归零——旧的硬格式约束会限制新模型表达，旧提示模板里的历史假设会与新能力冲突。

## 7. 判据

> 这条 harness 功能是在「教模型怎么做」，还是在「定义系统必须守的约定」？
>
> - 前者：说「这件事以后不用写进 prompt 了」，就可以删。
> - 后者：模型升级几代都不能省。
>
> 再补一问：**这一次漏了，后果可不可逆？**（可逆 → 可以交给软约束；不可逆 → 别用自觉兜。）

模型变强会消耗 harness 的「教学」部分，但会继续产生对「边界」部分的需求。**趋势是重心迁移，不是量归零。**

---

[← 目录](../README.md) · [下一篇：自查闭环 →](./02-verification.md)
