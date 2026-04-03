# utils/Shell.ts 与 utils/ShellCommand.ts：Shell 执行如何封装

## 1. 这是什么文件

文件路径：

- `restored-src/src/utils/Shell.ts`
- `restored-src/src/utils/ShellCommand.ts`

## 2. 为什么这两个文件值得学

因为它们展示了 Shell 命令执行的封装：

- **Shell 执行**：执行 shell 命令
- **命令解析**：解析命令结果
- **超时处理**：命令超时处理
- **信号处理**：处理中断信号

## 3. 最值得学的几个设计点

### 3.1 Shell 执行是封装的

不是直接调用 `child_process.exec`，而是有统一的封装。

### 3.2 超时处理是优雅的

超时后优雅地终止子进程。

### 3.3 结果是结构化的

返回包含 stdout、stderr、exit code 的结构化结果。

## 4. 初学者最该带走的一句话

> Shell 执行封装的价值在于它展示了"统一封装 + 超时处理 + 结构化结果"的命令执行模式。
