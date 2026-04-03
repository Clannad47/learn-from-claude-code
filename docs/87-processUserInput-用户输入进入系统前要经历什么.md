# `processUserInput.ts`：用户输入进入系统前要经历什么

## 1. 这是什么文件

文件路径：

- `restored-src/src/utils/processUserInput/processUserInput.ts`

这个文件非常重要，因为它处在真正的“用户输入入口”上。

一句话：

> 它负责把原始用户输入，变成系统真正能消费的消息和控制结果。

## 2. 为什么它重要

初学者很容易以为：

> 用户输入一段文字，直接丢给模型就行了。

但在 Claude Code 这种系统里，输入在真正进入查询引擎之前，可能还要经历：

- slash command 识别
- 图像处理
- pasted content 处理
- IDE 选区处理
- hook 执行
- 附加上下文注入
- 是否继续 query 的决定

这就是 `processUserInput.ts` 的位置。

## 3. 这份文件里最值得先看的两个函数

## 3.1 `processUserInput(...)`

这是外层总入口。

它主要做三件事：

1. 调 `processUserInputBase(...)` 做基础处理
2. 如果基础处理决定“不继续 query”，就直接返回
3. 如果要继续 query，再执行 `UserPromptSubmit hooks`

这说明它本身是一个两阶段入口：

- 第一阶段：整理输入
- 第二阶段：进入 hooks / continuation 决策

## 3.2 `processUserInputBase(...)`

虽然这部分我们当前只读到了前半段，但已经能看出它承担的是“原始输入正规化”职责。

从参数就能看出来它要处理的复杂度非常高：

- 字符串输入或内容块输入
- PromptInputMode
- pastedContents
- ideSelection
- messages
- slash command 开关
- bridgeOrigin
- isMeta
- skipAttachments

这说明输入根本不是一个简单 `string`。

## 4. 这份文件最值得学的几个点

## 4.1 输入不是单一文本，而是“输入包”

这个文件告诉你，真实系统里的输入往往包括：

- 文本
- 图片
- 粘贴内容
- IDE 选区
- 元消息
- 远程桥接来源

所以一个成熟系统不会把“输入”建模成单一字符串。

## 4.2 `shouldQuery` 是非常重要的控制位

返回结果里有：

- `messages`
- `shouldQuery`
- `allowedTools?`
- `model?`
- `effort?`
- `resultText?`
- `nextInput?`

这说明输入处理并不总是为了“直接进入模型”。

有些输入处理完以后会决定：

- 不查询
- 切换工具范围
- 覆盖模型
- 预置后续输入

这是一种很强的控制能力。

## 4.3 Hook 执行发生在真正查询之前

外层函数会执行 `UserPromptSubmit hooks`，并处理：

- 阻断
- preventContinuation
- additionalContexts
- 额外消息注入

这说明 hook 不是“查询之后的附属品”，而是 prompt 生命周期的一部分。

## 4.4 它非常重视可见与不可见输入的区别

代码里对 `isMeta` 有明确处理。

这说明系统区分：

- 用户可见输入
- 用户不可见但模型可见的系统生成输入

这类区分在代理系统里非常重要。

## 5. 这份文件体现了什么工程范式

### 5.1 输入预处理层独立存在

而不是把所有解析逻辑塞进 QueryEngine。

### 5.2 两阶段入口

- 基础正规化
- hook 和 continuation 控制

### 5.3 输入结构比你想象的更丰富

这是大型代理系统和普通聊天框最大的差别之一。

## 6. 初学者最该带走的一句话

> 在代理系统里，“用户输入”不是一行文字，而是一整套会影响命令、附件、hook、上下文和查询流的复杂事件。
