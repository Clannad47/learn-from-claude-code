# `bridge/replBridge.ts`：桥接主核心为什么这么长，但依然有清晰骨架

## 1. 这是什么文件

文件路径：

- `restored-src/src/bridge/replBridge.ts`

这是 bridge 子系统里最核心的大文件之一。

一句话：

> 它承接了 bridge 的无状态核心主循环：环境注册、session 创建、poll loop、ingress WS、teardown。

## 2. 为什么它会这么长

因为它承接的是一条完整生命周期，而不是单一动作：

- 注册 bridge environment
- 创建 bridge session
- 写消息 / 写 SDK 消息
- 发送控制请求/响应
- 轮询 work
- 处理 ingress
- 做 reconnect/backoff
- 做 cleanup

这种文件变长是合理的，但关键要看它有没有骨架。

## 3. 它的骨架其实非常清楚

### 第 1 层：类型与 handle 定义

比如：

- `ReplBridgeHandle`
- `BridgeState`
- `BridgeCoreParams`
- `BridgeCoreHandle`

这说明文件一开始先定义了“桥接核心到底对外暴露什么”。

### 第 2 层：初始化参数统一化

`BridgeCoreParams` 特别值得学。

它把原本分散在 bootstrap / auth / title / messages / poll config 里的依赖，全都显式收口进一个参数对象。

这说明作者非常清楚：

> 核心模块越纯，越不能偷偷读全局环境，应该通过参数把依赖钉死。

### 第 3 层：`initBridgeCore(...)`

这是真正的总入口。

注释已经给出了主线：

- env registration
- session creation
- poll loop
- ingress WS
- teardown

这就是整份文件的主骨架。

## 4. 为什么 `BridgeCoreParams` 很值得初学者反复看

因为它展示了一个大型核心模块如何把复杂依赖参数化：

- `getAccessToken`
- `createSession`
- `archiveSession`
- `toSDKMessages`
- `onAuth401`
- `getPollIntervalConfig`
- `onInboundMessage`
- `onPermissionResponse`
- `onSetPermissionMode`
- `onUserMessage`

这说明 bridge 核心并没有直接绑定某一种宿主环境，而是通过参数获得宿主提供的能力。

这是一种非常高级的“宿主注入”思路。

## 5. 这份文件最值得学的范式

### 5.1 大核心文件也可以保持结构清晰

关键是先把生命周期骨架讲清楚。

### 5.2 核心层通过参数注入宿主依赖

### 5.3 桥接系统本质上是一个长生命周期 runtime

不是简单函数调用，而是带连接、轮询、状态、重连、收尾的运行时。

## 6. 初学者最该带走的一句话

> 当一个模块必须很大时，真正决定它是否“还能读”的，不是行数，而是它有没有把生命周期骨架和依赖注入边界讲清楚。
