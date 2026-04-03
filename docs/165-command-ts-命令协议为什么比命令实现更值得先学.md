# `types/command.ts`：命令协议为什么比命令实现更值得先学

## 1. 这是什么文件

文件路径：

- `restored-src/src/types/command.ts`

一句话：

> 它定义了会话内命令系统的共享协议：prompt command、local command、local-jsx command、上下文、完成回调、可用性等。

## 2. 为什么这份文件特别值得先学

因为它会告诉你：Claude Code 里的“命令”不是一个统一函数，而是多种执行形态共享一套协议框架。

## 3. 最值得学的点

### `PromptCommand`

说明有些命令本质上是把内容转成 prompt 再送进模型。

### `LocalCommand`

说明有些命令本质上是本地逻辑命令。

### `LocalJSXCommand`

说明有些命令还带有 JSX 展示层。

### `CommandBase`

则把这些命令共有的元信息统一起来：

- availability
- description
- isEnabled
- isHidden
- aliases
- isSensitive
- immediate
- userFacingName

## 4. 初学者最该带走的一句话

> 在成熟命令系统里，最重要的不是某条命令怎么实现，而是先把“命令有哪些形态、共享哪些元信息、在什么上下文里运行”讲清楚。
