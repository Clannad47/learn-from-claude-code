# services/mcp/vscodeSdkMcp.ts：VSCode SDK MCP 服务如何工作

## 1. 这是什么文件

文件路径：

- `restored-src/src/services/mcp/vscodeSdkMcp.ts`

## 2. 为什么这个文件值得深度拆解

因为它展示了 VSCode 集成的核心模式：

- **文件更新通知**：通知 VSCode 文件已更新
- **SDK 暴露**：暴露 SDK 功能给 VSCode
- **MCP 桥接**：桥接 MCP 和 VSCode

## 3. 核心结构拆解

### 3.1 文件更新通知

- 检测文件更新
- 发送通知到 VSCode
- VSCode 刷新文件状态

### 3.2 SDK 暴露

- 定义 SDK 接口
- 实现 SDK 功能
- 注册到 VSCode

### 3.3 MCP 桥接

- MCP 工具暴露给 VSCode
- VSCode 命令桥接到 MCP
- 状态同步

## 4. 最值得学的几个设计点

### 4.1 通知是实时的

文件更新后立即通知 VSCode。

### 4.2 SDK 是接口定义的

有明确的 SDK 接口定义。

### 4.3 桥接是双向的

MCP ↔ VSCode 双向桥接。

## 5. 初学者最该带走的一句话

> VSCode SDK MCP 服务的价值在于它展示了"实时通知 + 接口定义 + 双向桥接"的编辑器集成模式。
