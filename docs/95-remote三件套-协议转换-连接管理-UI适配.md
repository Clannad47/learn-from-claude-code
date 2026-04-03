# Remote 三件套：协议转换、连接管理、UI 适配

## 1. 这三份文件分别是谁

文件路径：

- `restored-src/src/remote/sdkMessageAdapter.ts`
- `restored-src/src/remote/RemoteSessionManager.ts`
- `restored-src/src/hooks/useRemoteSession.ts`

这三份文件放一起看，能非常清楚地看到 remote 层怎么分层。

一句话：

> Remote 不是“WebSocket 直接进 UI”，而是 adapter → manager → hook 三段式。

## 2. `sdkMessageAdapter.ts`：协议转换层

它的职责非常纯：

- 把 SDKMessage 转成 REPL 能理解的内部消息格式

它会处理：

- assistant
- stream_event
- result
- system
- tool_progress
- user 消息里的 tool_result 特判

这说明 adapter 层关注的是：

> 两套消息协议之间怎么转换。

它不负责：

- 建连接
- 管重连
- 改 UI 状态

## 3. `RemoteSessionManager.ts`：连接与会话控制层

这个类负责：

- 持有 `SessionsWebSocket`
- connect / disconnect / reconnect
- 发送 HTTP message
- 接收并分发 WS 消息
- 管理 pending permission requests
- 响应远端权限请求
- 发出 interrupt

这说明 manager 层关注的是：

> 远程会话怎么被可靠地管理起来。

它处理的是会话控制和协议流程，而不是 React UI。

## 4. `useRemoteSession.ts`：UI 适配层

这个 hook 负责把 remote 层接进 REPL。

它要处理的事情非常多：

- 初始化 `RemoteSessionManager`
- 接消息时清除 timeout
- 过滤 echo 回来的用户消息
- 处理 init slash commands
- 跟踪远端 background task 数量
- 跟踪 compaction 状态
- 把 tool_use / tool_result 映射到本地 UI 状态
- 调 `convertSDKMessage(...)`
- 更新 message 列表
- 更新 loading / streaming / spinner / in-progress tool IDs

这说明 hook 层不是薄薄一层 glue，而是远程体验的真正 UI 适配器。

## 5. 为什么这三层拆得好

### 5.1 协议转换和连接管理分开

adapter 不关心网络；manager 不关心 UI。

### 5.2 连接管理和 React 状态分开

manager 是普通类；hook 才负责 React 生命周期与状态对接。

### 5.3 UI 适配层集中处理“本地体验”

例如：

- echo 去重
- timeout 警告
- 本地 message 列表更新
- spinner / in-progress 状态

这些都很适合放在 hook，而不是塞进 manager。

## 6. 这三件套最值得学的工程范式

### 6.1 适配器模式

`sdkMessageAdapter.ts` 是很标准的 adapter。

### 6.2 会话管理器模式

`RemoteSessionManager` 是很标准的 manager。

### 6.3 Hook 作为 UI 接缝层

`useRemoteSession.ts` 是典型的“把非 React 世界接进 React”的地方。

## 7. 初学者最该带走的一句话

> 网络消息不要直接灌进 UI。先做协议转换，再做连接管理，最后再通过 hook 把它们适配进界面，这才是大型系统里更稳定的写法。
