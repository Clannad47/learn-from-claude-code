# `services/mcp/client.ts`：为什么 MCP 客户端会变成一个小型运行时

## 1. 这是什么文件

文件路径：

- `restored-src/src/services/mcp/client.ts`

一句话：

> 它不是一个简单的“请求包装器”，而是 MCP 连接、鉴权、工具暴露、资源读取、错误恢复的综合运行时。

## 2. 为什么这个文件会这么大

因为 MCP 客户端要处理的事情远远不只是“call tool”：

- 多种 transport（stdio / SSE / streamable HTTP / websocket）
- OAuth / 401 / session expired
- MCP tool 暴露
- MCP resource 暴露
- tool result 截断/持久化
- 图片 resize/downsample
- IDE 集成与 code indexing 检测
- auth cache

这意味着它本质上是：

> 一个外部协议子系统的宿主运行时。

## 3. 最值得学的几个点

### 3.1 错误类型分层

例如：

- `McpAuthError`
- `McpSessionExpiredError`
- `McpToolCallError...`

这说明成熟协议客户端不会只靠普通 `Error`，而是把恢复策略相关的错误类型显式区分开。

### 3.2 多 transport 并存

这个文件同时认识：

- stdio
- SSE
- streamable HTTP
- websocket

说明作者并没有把 MCP 绑定死到单一传输层。

### 3.3 auth cache 和 refresh 逻辑内建

这说明连接层不是“有错再说”，而是主动维护认证状态。

## 4. 初学者最该带走的一句话

> 只要一个客户端同时承担连接、鉴权、协议转换和能力暴露，它就已经不再是“普通 API 包装器”，而是一个小型运行时。
