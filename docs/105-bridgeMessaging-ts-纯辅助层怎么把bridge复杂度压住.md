# `bridge/bridgeMessaging.ts`：纯辅助层怎么把 bridge 复杂度压住

## 1. 这是什么文件

文件路径：

- `restored-src/src/bridge/bridgeMessaging.ts`

这个文件非常值得学，因为它的目标很明确：

> 把 bridge 传输层里可复用、可纯化的那部分逻辑抽出来。

源码开头就直接说明了：

- 这里是 shared transport-layer helpers
- 一切都尽量纯
- 不闭包 bridge-specific state

这就是一种非常好的工程意识。

## 2. 这份文件主要做哪几类事

### 2.1 类型守卫

例如：

- `isSDKMessage(...)`
- `isSDKControlResponse(...)`
- `isSDKControlRequest(...)`

这说明 bridge 层要经常处理“未知原始消息”，必须靠 type guard 先把边界收紧。

### 2.2 消息筛选与标题提取

例如：

- `isEligibleBridgeMessage(...)`
- `extractTitleText(...)`

这说明桥接层并不是所有消息都转发，它还要理解：

- 哪些消息应该发过去
- 哪些消息值得用来生成 session title

### 2.3 ingress 路由

`handleIngressMessage(...)` 非常关键。

它负责：

- 解析入站 WebSocket 文本
- 规范化 control message keys
- 区分 control_response / control_request / SDKMessage
- 做 echo dedup 和 inbound dedup
- 最后把消息路由给不同 handler

也就是说，这个函数就是 bridge 的入站分流闸门。

### 2.4 处理服务端 control_request

`handleServerControlRequest(...)` 会处理：

- initialize
- set_model
- set_max_thinking_tokens
- 以及 outbound-only 模式下的拒绝响应

这说明 bridge 不只是转消息，还要参与一套控制协议。

## 3. 为什么这个文件特别值得学

因为它完美体现了：

> 复杂系统里的“纯辅助层”能显著降低主文件复杂度。

如果没有它，这些逻辑就会散落在：

- `replBridge.ts`
- `bridgeMain.ts`
- `remoteBridgeCore.ts`

主文件会变得更难维护。

## 4. 这份文件最值得学的范式

### 4.1 用 type guard 把未知输入收窄

### 4.2 用纯函数承接协议层细节

### 4.3 桥接层也要做去重与过滤，而不是盲转发

### 4.4 控制协议处理与业务 UI 分离

## 5. 初学者最该带走的一句话

> 当一个子系统越来越复杂时，最好的减压方式之一，就是把“纯协议辅助逻辑”抽成独立、无状态的工具层。
