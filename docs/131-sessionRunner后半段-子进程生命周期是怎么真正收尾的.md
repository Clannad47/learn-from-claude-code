# `sessionRunner` 后半段：子进程生命周期是怎么真正收尾的

## 1. 我们现在看的是哪一段

文件路径：

- `restored-src/src/bridge/sessionRunner.ts`

当前聚焦的是后半段，也就是：

- 子进程真正 spawn 之后
- stdout/stderr 怎么接
- 活动怎么抽
- `done` Promise 怎么决议
- kill/forceKill/writeStdin/updateAccessToken` 怎么提供给外部

## 2. 为什么后半段特别值得学

因为很多人会停在“怎么 spawn”，但真正麻烦的其实是 spawn 之后：

- 进程什么时候算成功结束
- 什么时候算失败
- 如何优雅中断
- 如何强杀
- stdout/stderr 如何喂回 runtime
- token 刷新怎么传给子进程

这正是这段代码在解决的。

## 3. 最值得学的几个点

### 3.1 stdout 不是只拿来打印

这里会：

- 写 transcript
- 打 debug 日志
- 提取 activities
- 检测 `control_request`
- 检测 replayed first user message

说明 stdout 在这里是一个协议流，而不是普通文本流。

### 3.2 `done` Promise 把进程收尾语义统一了

它把 close/error 事件翻译成：

- completed
- failed
- interrupted

这是一种很好的“事件 -> 生命周期状态”桥接。

### 3.3 `kill()` 和 `forceKill()` 分开

这说明作者很清楚：

- 温和终止和强制终止不是一回事

尤其是在跨平台场景里，这种区别非常重要。

### 3.4 `updateAccessToken(...)`

这里不是直接改父进程某个变量就结束，而是通过 stdin 给子进程发送：

- `update_environment_variables`

这说明 token refresh 在多进程系统里一定要显式跨进程传播。

## 4. 初学者最该带走的一句话

> 子进程管理真正难的地方不在“启动”，而在“启动后怎样持续交互、怎样优雅收尾、怎样把刷新后的状态送进去”。
