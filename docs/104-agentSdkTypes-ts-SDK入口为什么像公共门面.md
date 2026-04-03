# `entrypoints/agentSdkTypes.ts`：SDK 入口为什么像公共门面

## 1. 这是什么文件

文件路径：

- `restored-src/src/entrypoints/agentSdkTypes.ts`

一句话：

> 这是 Claude Code Agent SDK 的公共类型与函数门面文件。

## 2. 为什么说它是“门面”

因为它自己并没有实现真正的 SDK 行为，而是在做两类事情：

1. **统一 re-export**
2. **声明 SDK 入口函数签名**

比如它会 re-export：

- `sdk/coreTypes.ts`
- `sdk/runtimeTypes.ts`
- `sdk/toolTypes.ts`
- `settingsTypes.generated.ts`

这说明它在对外提供一个稳定入口，而不是让外部用户到处 import 深层文件。

## 3. 为什么里面很多函数都 `throw new Error('not implemented')`

这点非常值得学。

像这些函数：

- `tool(...)`
- `createSdkMcpServer(...)`
- `query(...)`
- `unstable_v2_createSession(...)`
- `listSessions(...)`

都只是声明了签名和语义，但当前还原源码里并没有直接实现。

这说明这个文件的职责不是“提供运行实现”，而更像：

> 为打包后的 SDK API 形状提供公开契约。

## 4. 这份文件最值得学的点

### 4.1 公共入口要收口

对外 API 最好从一个明确门面暴露，而不是让使用者深入内部目录结构。

### 4.2 类型门面和运行时实现可以分离

即使当前实现不在这个文件里，它依然可以清楚定义公共 API 形状。

### 4.3 SDK 不是单个 query 函数，而是一整组会话与工具能力

从导出的函数就能看出，它想承载的能力包括：

- 单次 query
- 持久 session
- session 读取/重命名/打 tag/fork
- SDK 内置 MCP server
- 定时任务相关类型

## 5. 初学者最该带走的一句话

> 好的 SDK 入口文件像一个公共门面：先把外部世界看到的 API 形状统一起来，再把真正实现藏在更深层。
