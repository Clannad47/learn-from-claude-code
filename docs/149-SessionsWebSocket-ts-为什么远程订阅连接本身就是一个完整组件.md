# `SessionsWebSocket.ts`：为什么远程订阅连接本身就是一个完整组件

## 1. 这是什么文件

文件路径：

- `restored-src/src/remote/SessionsWebSocket.ts`

一句话：

> 它是远程 session 订阅的独立 WebSocket 组件，负责连接、鉴权、ping、重连和关闭码策略。

## 2. 为什么它值得单独拆开

因为一个真正可用的 WebSocket 连接远不只是：

- new WebSocket(url)

它还必须处理：

- Bun / ws 两套运行时差异
- header 鉴权
- ping/pong 保活
- close code 分类
- 瞬时故障重连
- session-not-found 的有限重试窗口

这已经是一个完整的小组件了。

## 3. 最值得学的点

### 3.1 `isSessionsMessage(...)`

采取的是宽松类型守卫：

- 只要求有 string `type`

把更细的类型判断留给下游。  
这是一种对后端演进更友好的边界设计。

### 3.2 close code 策略

它没有把所有 close 都当成一样：

- `4003` 直接认为永久拒绝
- `4001` 给短暂重试窗口
- 其他情况走有限重连次数

说明作者把 close code 当成协议语义，而不是普通整数。

### 3.3 reconnect 是组件内建行为

这说明上层不需要每次都手写一遍重连逻辑。

## 4. 初学者最该带走的一句话

> 一个成熟的远程连接组件，不只是“能连上”，而是要把运行时差异、保活、重连和错误语义都一起包起来。
