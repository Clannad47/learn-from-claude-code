# commands/ 目录剩余文件：命令系统剩余文件如何工作

## 1. 这是什么文件

文件路径：

- `restored-src/src/commands/` 目录下剩余文件

## 2. 为什么这个目录值得学

因为它展示了命令系统的完整实现：

- **plan/**：plan 命令
- **memory/**：memory 命令
- **config/**：config 命令
- **mcp/**：mcp 命令
- **auth/**：auth 命令
- **resume/**：resume 命令
- **review/**：review 命令
- **compact/**：compact 命令
- **skills/**：skills 命令
- **worktrees/**：worktrees 命令

## 3. 最值得学的几个设计点

### 3.1 命令是注册执分离的

index.ts 注册，实现文件执行。

### 3.2 命令是 lazy load 的

需要时才加载实现。

### 3.3 命令是子系统调用的

调用对应的子系统完成功能。

## 4. 初学者最该带走的一句话

> 命令系统的价值在于它展示了"注册执行分离 + lazy load + 子系统调用"的命令模式。
