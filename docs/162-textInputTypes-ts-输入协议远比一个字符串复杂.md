# `types/textInputTypes.ts`：输入协议远比一个字符串复杂

## 1. 这是什么文件

文件路径：

- `restored-src/src/types/textInputTypes.ts`

一句话：

> 它定义了 Claude Code 输入层的共享协议：普通输入、Vim 输入、队列输入、提示模式、ghost text、粘贴内容等。

## 2. 为什么这份文件特别值得学

因为它会彻底打破一个简单认知：

> 输入框的输入就是一个 string。

在这个项目里，输入协议至少还要考虑：

- ghost text
- cursor offset
- pasted text / images
- Vim mode
- prompt mode
- queued command
- slash command 跳过开关
- orphaned permission

这说明“输入层”本身就是一个小协议系统。

## 3. 最值得学的点

### 3.1 `BaseTextInputProps`

这不是普通组件 props，而是一整套输入行为协议。

### 3.2 `VimTextInputProps / VimInputState`

它把 Vim 这种模式化输入扩展进了同一套输入体系。

### 3.3 `PromptInputMode`

说明输入并不总是“普通 prompt”，还可能是：

- bash
- orphaned-permission
- task-notification

### 3.4 `QueuedCommand`

这里尤其重要，因为它展示了队列输入并不只有 `value`，还会带：

- priority
- uuid
- pastedContents
- preExpansionValue
- skipSlashCommands

## 4. 初学者最该带走的一句话

> 只要一个输入系统要支撑普通文本、粘贴、Vim、命令队列和附件，它就已经不是“输入框”，而是一套输入协议。
