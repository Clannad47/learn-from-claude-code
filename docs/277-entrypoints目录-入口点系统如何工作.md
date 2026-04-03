# entrypoints/ 目录：入口点系统如何工作

## 1. 这是什么文件

文件路径：

- `restored-src/src/entrypoints/init.ts`
- `restored-src/src/entrypoints/agentSdkTypes.ts`
- `restored-src/src/entrypoints/sdk/` 目录

## 2. 为什么这个目录值得学

因为它展示了入口点系统的核心模式：

- **运行时初始化**：init.ts 负责进程级初始化
- **SDK 类型**：agentSdkTypes.ts 定义 SDK 公共 API
- **SDK 入口**：sdk/ 目录定义 SDK 入口点

## 3. 最值得学的几个设计点

### 3.1 运行时初始化是分层的

配置、网络、遥测、清理分层初始化。

### 3.2 SDK 类型是门面模式的

通过门面文件统一暴露 SDK API。

### 3.3 SDK 入口是模块化的

不同 SDK 功能有独立的入口文件。

## 4. 初学者最该带走的一句话

> 入口点系统的价值在于它展示了"分层初始化 + 门面模式 + 模块化入口"的入口点模式。
