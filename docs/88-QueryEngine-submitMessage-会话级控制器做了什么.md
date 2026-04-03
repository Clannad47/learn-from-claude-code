# `QueryEngine.submitMessage()`：会话级控制器做了什么

## 1. 我们现在聚焦哪里

文件路径：

- `restored-src/src/QueryEngine.ts`

当前聚焦方法：

- `submitMessage(...)`

这是整个会话级查询流程里最关键的入口之一。

## 2. 为什么它重要

如果说 `query.ts` 更像“单轮执行循环”，那 `submitMessage(...)` 更像：

> 把一次用户输入正式变成一次会话 turn 的总控器。

它在真正进入 query loop 之前，先做了很多非常关键的事情。

## 3. 这段方法大致可以拆成 7 步

## 第 1 步：拿配置、清状态、设置 cwd

一开始它会：

- 解构 `this.config`
- 清掉本轮的 `discoveredSkillNames`
- `setCwd(cwd)`
- 判断是否需要持久化 session

这说明 `QueryEngine` 是一个“带状态的会话对象”，而不是纯函数。

## 第 2 步：包装 `canUseTool`

它没有直接使用外部传进来的 `canUseTool`，而是包了一层 `wrappedCanUseTool`。

这一层的额外职责是：

- 如果权限决策不是 allow
- 就把 denial 记录到 `this.permissionDenials`

这是一种很典型的做法：

> 在不改变外部依赖接口的前提下，用 wrapper 注入额外横切逻辑。

## 第 3 步：准备 model / thinking / system prompt

接着它会：

- 确定初始 mainLoopModel
- 确定初始 thinkingConfig
- 调 `fetchSystemPromptParts(...)`
- 合成最终 `systemPrompt`

这里很关键的一点是：

system prompt 不是一个字符串常量，而是经过多段拼装得到的：

- 默认 system prompt
- 自定义 prompt
- memory mechanics prompt
- appendSystemPrompt

这说明 prompt 本身就是系统结构的一部分。

## 第 4 步：构造 `processUserInputContext`

这是这一段非常有代表性的部分。

它构造了一个大上下文对象，塞进：

- commands
- tools
- mcpClients
- appState 读写能力
- abortController
- readFileState
- discoveredSkillNames
- attribution / fileHistory 更新器

这说明 `processUserInput(...)` 不是拿着孤立参数工作，而是拿着完整会话上下文工作。

## 第 5 步：处理 orphaned permission

如果存在 orphaned permission 且还没处理过，就会先走一轮专门处理。

这说明 QueryEngine 不只是 happy path 入口，也要负责一些历史状态修复。

## 第 6 步：调用 `processUserInput(...)`

接下来它把当前 prompt 丢给输入处理层。

返回结果里会带回：

- `messages`
- `shouldQuery`
- `allowedTools`
- `model`
- `resultText`

然后把这些新消息推进 `mutableMessages`。

这一步很重要，因为它说明：

> “用户说了一句话” 在 QueryEngine 看来，首先是“消息数组发生了变化”。

## 第 7 步：先写 transcript，再进 query loop

这段代码特别值得学习。

它在真正进入 query loop 之前，会先把用户消息写进 transcript。

注释也解释得很清楚：

- 如果用户刚发完消息，API 还没返回，进程就被杀掉
- 但 transcript 没提前写
- 那么 `--resume` 就可能找不到这次对话

这是一种很成熟的工程思维：

> 不要只考虑理想流程，要考虑“中途崩掉时能不能恢复”。

## 4. 这段方法最值得学的几个范式

## 4.1 wrapper 注入横切逻辑

`wrappedCanUseTool` 是一个很好的例子。

## 4.2 prompt 组装层独立存在

system prompt 不是写死在 query loop 里，而是在进入前完成组合。

## 4.3 上下文对象集中构造

不是把十几个散参一路往下传，而是先做一个 `processUserInputContext`。

## 4.4 先持久化，再继续昂贵路径

为了恢复能力，先写 transcript，再继续走后面的 API 路径。

## 5. 初学者最该带走的一句话

> `submitMessage()` 最像一个“会话 turn 编排器”：它不直接负责所有底层执行，但它决定了这一轮输入在进入 query loop 之前要先经过哪些关键准备步骤。
