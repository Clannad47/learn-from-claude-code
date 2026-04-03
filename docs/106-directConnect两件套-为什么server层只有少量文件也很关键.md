# Direct Connect 两件套：为什么 server 层只有少量文件也很关键

## 1. 我们看的是哪两个文件

文件路径：

- `restored-src/src/server/createDirectConnectSession.ts`
- `restored-src/src/server/directConnectManager.ts`

`server/` 目录并不大，但这两个文件已经足够说明 direct connect 这条链怎么分层。

## 2. `createDirectConnectSession.ts`：建连前的 HTTP 会话创建

这个文件负责：

- 向 `${serverUrl}/sessions` 发 POST
- 携带 `cwd` 和可选 `dangerously_skip_permissions`
- 校验返回结构
- 生成 `DirectConnectConfig`

它最重要的价值是：

> 在真正建立 WebSocket 之前，先通过 HTTP 创建/协商出一个会话。

### 为什么它值得学

它把错误来源分得很清楚：

- 网络错误
- HTTP 状态错误
- 响应 schema 错误

并统一封装成：

- `DirectConnectError`

这是一种很干净的边界设计。

## 3. `directConnectManager.ts`：建连后的 WebSocket 会话管理

这个类负责：

- 打开 WebSocket
- 监听 open / message / close / error
- 解析 `StdoutMessage`
- 分发 control request 和 SDK message
- 发送用户消息
- 响应权限请求
- 发送 interrupt

也就是说：

- `createDirectConnectSession.ts` 负责“先拿到连接配置”
- `directConnectManager.ts` 负责“拿到配置后持续管理连接”

## 4. 为什么这两个文件配合得好

因为它们把两个阶段拆开了：

### 阶段 1：会话协商

HTTP POST 创建 session，校验 config。

### 阶段 2：会话运行

WebSocket 持续收发消息和控制事件。

这比把“创建 + 连接 + 消息处理”塞进一个文件清楚得多。

## 5. 这组文件最值得学的范式

### 5.1 会话创建和会话管理分层

### 5.2 对外部响应一律先做 schema 校验

### 5.3 连接管理器专注于生命周期，不掺 UI

## 6. 初学者最该带走的一句话

> network/session 系统里，一个很好的分层原则是：先协商出连接配置，再把持续连接交给专门的 manager 管理。
