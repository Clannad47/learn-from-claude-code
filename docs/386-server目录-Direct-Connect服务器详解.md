# server/ 目录：Direct Connect 服务器详解

## 1. 这是什么文件

文件路径：

- `restored-src/src/server/` 目录下的文件

## 2. 为什么这个目录值得深度拆解

因为它展示了 Direct Connect 服务器的实现：

- **directConnectManager.ts**：连接管理器
- **createDirectConnectSession.ts**：会话创建
- **types.ts**：类型定义

## 3. 核心结构拆解

### 3.1 directConnectManager.ts

- WebSocket 连接管理
- 消息分发
- 会话跟踪
- 错误处理
- 连接清理

### 3.2 createDirectConnectSession.ts

- HTTP POST 创建会话
- 会话配置生成
- 连接 URL 返回
- 错误处理

### 3.3 types.ts

- 连接响应 schema
- 服务器配置
- 会话状态
- 会话信息
- 会话索引

## 4. 最值得学的几个设计点

### 4.1 会话创建是 HTTP 的

通过 HTTP POST 创建会话，返回连接配置。

### 4.2 连接管理是 WebSocket 的

使用 WebSocket 进行实时通信。

### 4.3 类型定义是完整的

服务器相关的所有类型都有明确定义。

## 5. 初学者最该带走的一句话

> server/ 目录的价值在于它展示了"HTTP 创建会话 + WebSocket 实时通信 + 完整类型定义"的服务器模式。
