# `workSecret.ts`：为什么桥接系统要有专门的 secret 协议

## 1. 这是什么文件

文件路径：

- `restored-src/src/bridge/workSecret.ts`

一句话：

> 它负责 bridge/CCR 工作项里的 secret 编解码、session URL 构造、sessionId 兼容比较，以及 worker 注册。

## 2. 这份文件为什么看起来“小而杂”

因为它承接的是一组很基础、但必须统一的桥接协议工具：

- `decodeWorkSecret(...)`
- `buildSdkUrl(...)`
- `sameSessionId(...)`
- `buildCCRv2SdkUrl(...)`
- `registerWorker(...)`

它们看起来分散，但本质上都围绕：

> bridge work item 和 session worker 协议边界

## 3. 最值得学的几个点

### 3.1 `decodeWorkSecret(...)`

它不会只做 base64 解码，而是继续验证：

- version
- `session_ingress_token`
- `api_base_url`

这说明 secret 不是“能解出来就算”，而是必须有协议校验。

### 3.2 `sameSessionId(...)`

这个函数很有代表性。

因为 bridge/CCR v1/v2 里，sessionId 可能有不同前缀（如 `session_*` / `cse_*`），但底层 UUID body 一样。

所以这里不是简单字符串相等，而是：

> 比较兼容层 ID 的底层主体是否相同。

这是一种非常工程化的兼容处理。

### 3.3 `registerWorker(...)`

它专门向 `.../worker/register` 发请求，并对 `worker_epoch` 做严格校验。

这说明 worker 注册本身也是一个需要显式协议函数的动作，而不是随便写个 POST。

## 4. 初学者最该带走的一句话

> 当系统里有 secret、tagged ID、worker 注册这些协议细节时，最好单独做一个协议工具文件，把格式和校验统一下来。
