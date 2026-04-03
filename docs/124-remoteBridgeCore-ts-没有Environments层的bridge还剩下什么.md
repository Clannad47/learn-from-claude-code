# `remoteBridgeCore.ts`：没有 Environments 层的 bridge 还剩下什么

## 1. 这是什么文件

文件路径：

- `restored-src/src/bridge/remoteBridgeCore.ts`

一句话：

> 它实现的是 env-less remote control bridge：不再经过 Environments API 分发层，直接连 session ingress / CCR v2 worker 路径。

## 2. 为什么它特别值得学

因为它把一个复杂系统“减掉一层”之后，剩下的核心结构暴露得很清楚。

源码开头已经给出主线：

1. `POST /v1/code/sessions`
2. `POST /v1/code/sessions/{id}/bridge`
3. `createV2ReplTransport(...)`
4. token refresh scheduler
5. 401 后 rebuild transport

这说明 env-less 模式不是完全不同系统，而是：

> 去掉环境注册/轮询分发层后，保留了 session + transport + refresh 这条更直接的核心链。

## 3. 它和 `replBridge.ts` 的关键区别

### `replBridge.ts`

偏 env-based bridge core，有 environment registration / poll / ack / stop。

### `remoteBridgeCore.ts`

偏 session-based direct bridge，没有环境分发层。

所以你可以把它理解成：

- `replBridge.ts`：带工作分发层的桥接 runtime
- `remoteBridgeCore.ts`：更直接的 session 桥接 runtime

## 4. 初学者最该带走的一句话

> 理解一个复杂系统最好的办法之一，就是看它“去掉一层后还剩什么”——剩下来的那部分通常就是更本质的骨架。
