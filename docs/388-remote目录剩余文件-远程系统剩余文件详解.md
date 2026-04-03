# remote/ 目录剩余文件：远程系统剩余文件详解

## 1. 这是什么文件

文件路径：

- `restored-src/src/remote/` 目录下剩余文件

## 2. 为什么这个目录值得深度拆解

因为它展示了远程系统的完整实现：

- **SessionsWebSocket.ts**：WebSocket 连接管理
- **RemoteSessionManager.ts**：远程会话管理
- **sdkMessageAdapter.ts**：SDK 消息适配
- **remotePermissionBridge.ts**：远程权限桥接

## 3. 核心结构拆解

### 3.1 SessionsWebSocket.ts

- WebSocket 连接
- 认证处理
- ping/pong 保活
- 重连逻辑
- 关闭码策略

### 3.2 RemoteSessionManager.ts

- 连接管理
- 消息分发
- 权限请求处理
- 中断发送
- 会话状态跟踪

### 3.3 sdkMessageAdapter.ts

- SDK 消息解析
- 内部消息转换
- 消息类型映射
- 错误处理

### 3.4 remotePermissionBridge.ts

- 远程权限请求
- 本地权限响应
- 权限状态同步
- 超时处理

## 4. 最值得学的几个设计点

### 4.1 WebSocket 是重连感知的

连接断开时自动重连。

### 4.2 会话管理是状态机的

远程会话有明确的状态和转换规则。

### 4.3 消息适配是双向的

SDK 消息和内部消息双向转换。

### 4.4 权限桥接是安全的

远程权限请求安全处理。

## 5. 初学者最该带走的一句话

> remote/ 目录的价值在于它展示了"重连感知 WebSocket + 状态机会话管理 + 双向消息适配 + 安全权限桥接"的远程系统模式。
