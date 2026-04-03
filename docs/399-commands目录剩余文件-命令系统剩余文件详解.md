# commands/ 目录剩余文件：命令系统剩余文件详解

## 1. 这是什么文件

文件路径：

- `restored-src/src/commands/` 目录下剩余文件

## 2. 为什么这个目录值得深度拆解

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

## 3. 核心结构拆解

### 3.1 命令注册模式

每个命令目录都有：

- index.ts：命令注册
- 实现文件：命令逻辑
- prompt.ts：命令描述
- UI.tsx：命令 UI

### 3.2 命令执行模式

- 注册与执行分离
- lazy load 实现
- 调用子系统完成功能

### 3.3 命令过滤模式

- availability 检查
- isEnabled 检查
- feature gate 检查

## 4. 最值得学的几个设计点

### 4.1 命令是注册执分离的

index.ts 注册，实现文件执行。

### 4.2 命令是 lazy load 的

需要时才加载实现。

### 4.3 命令是子系统调用的

调用对应的子系统完成功能。

### 4.4 命令是多来源统一的

内建、技能、插件、workflow 统一整合。

## 5. 初学者最该带走的一句话

> commands/ 目录的价值在于它展示了"注册执行分离 + lazy load + 子系统调用 + 多来源统一"的命令系统模式。
