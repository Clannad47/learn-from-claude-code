# server/ 目录：Direct Connect 服务器如何工作

## 1. 这是什么文件

文件路径：

- `restored-src/src/server/directConnectManager.ts`
- `restored-src/src/server/createDirectConnectSession.ts`
- `restored-src/src/server/types.ts`

## 2. 为什么这个目录值得学

因为它展示了 Direct Connect 服务器的核心模式：

- **会话创建**：通过 HTTP 创建会话
- **连接管理**：管理 WebSocket 连接
- **类型定义**：服务器类型定义

## 3. 最值得学的几个设计点

### 3.1 会话创建是 HTTP 的

通过 HTTP POST 创建会话，返回连接配置。

### 3.2 连接管理是 WebSocket 的

使用 WebSocket 进行实时通信。

### 3.3 类型定义是完整的

服务器相关的所有类型都有明确定义。

## 4. 初学者最该带走的一句话

> Direct Connect 服务器的价值在于它展示了"HTTP 创建 + WebSocket 通信 + 完整类型"的服务器模式。
