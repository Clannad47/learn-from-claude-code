# services/mcp/client.ts 深度拆解：MCP 客户端运行时详解

## 1. 这是什么文件

文件路径：

- `restored-src/src/services/mcp/client.ts`

## 2. 为什么这个文件值得深度拆解

因为它是 MCP 客户端的核心，负责：

- 多种 transport 连接（stdio / SSE / streamable HTTP / websocket）
- OAuth / 401 / session expired 处理
- MCP tool 暴露
- MCP resource 暴露
- tool result 截断/持久化
- 图片 resize/downsample
- IDE 集成与 code indexing 检测
- auth cache

## 3. 核心结构拆解

### 3.1 错误类型分层

```ts
// McpAuthError
// McpSessionExpiredError
// McpToolCallError...
```

### 3.2 多 transport 并存

```ts
// stdio
// SSE
// streamable HTTP
// websocket
```

### 3.3 auth cache 和 refresh 逻辑内建

```ts
// 不是"有错再说"
// 而是主动维护认证状态
```

## 4. 最值得学的几个设计点

### 4.1 客户端是小型运行时

不是简单的"请求包装器"，而是完整的运行时。

### 4.2 错误类型是恢复策略驱动的

不同类型的错误有不同的恢复策略。

### 4.3 transport 是抽象隔离的

不同 transport 实现被抽象隔离。

## 5. 初学者最该带走的一句话

> MCP client.ts 的价值在于它展示了"小型运行时 + 恢复策略驱动 + 抽象隔离"的客户端模式。
