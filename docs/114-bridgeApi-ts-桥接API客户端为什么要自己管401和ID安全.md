# `bridgeApi.ts`：桥接 API 客户端为什么要自己管 401 和 ID 安全

## 1. 这是什么文件

文件路径：

- `restored-src/src/bridge/bridgeApi.ts`

一句话：

> 它是 bridge 子系统与远端 HTTP API 对接的客户端边界层。

## 2. 这份文件在解决什么问题

bridge 主循环不应该直接到处写 axios 请求。  
它需要一个专门的 API 客户端，统一处理：

- headers
- OAuth token
- trusted device token
- 401 refresh retry
- fatal error 分类
- ID 安全校验

这就是 `bridgeApi.ts` 的职责。

## 3. 最值得学的几个点

### 3.1 `validateBridgeId(...)`

这个函数很小，但非常重要。

它明确限制：

- server 返回的 ID 只能匹配安全字符模式

这样做是为了防止：

- path traversal
- URL path segment 注入

这是一种很成熟的安全意识：

> 只要某个字符串要被拼进 URL/path，就要先验证。

### 3.2 `BridgeFatalError`

它把 fatal bridge error 单独建成一个错误类型，并保留：

- `status`
- `errorType`

这让上层可以区分：

- 可重试错误
- 不该重试的 fatal error

### 3.3 `withOAuthRetry(...)`

这是整个文件最值得学的结构之一。

它的策略是：

1. 先用当前 token 请求
2. 如果 401 且有 `onAuth401`
3. 触发刷新
4. 刷新成功后只重试一次

这说明作者不是“碰到 401 就无脑无限重试”，而是：

> 单次受控重试。

## 4. 这份文件体现了什么范式

### 4.1 API 客户端作为错误与认证边界层

### 4.2 认证重试逻辑集中，不散落到业务代码

### 4.3 安全校验前置到客户端层

## 5. 初学者最该带走的一句话

> 一个成熟的 API 客户端不只是“发请求”，而是认证、重试、错误分类和安全校验的统一边界层。
