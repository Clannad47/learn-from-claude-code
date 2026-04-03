# `entrypoints/init.ts`：运行时 bootstrap 不是“随便初始化一下”

## 1. 这是什么文件

文件路径：

- `restored-src/src/entrypoints/init.ts`

一句话：

> 它负责把 Claude Code 这个进程级运行环境准备好。

这不是“业务初始化”，而是更底层的运行时 bootstrap。

## 2. 为什么这个文件非常值得学

因为它很好地展示了一个成熟系统在启动时会考虑什么：

- 配置合法性
- 安全环境变量
- TLS / 代理
- 遥测初始化时机
- 异步预热
- graceful shutdown
- 清理注册

也就是说，它思考的是：

> 程序在真正干活之前，运行环境要先满足哪些条件。

## 3. `init = memoize(async () => ...)` 这个写法很重要

这里不是普通 async 函数，而是：

- `memoize(async () => ...)`

这说明作者想保证：

- 初始化逻辑只真正跑一次
- 后面重复调用不会把整套 init 重跑一遍

这是运行时初始化里非常典型、非常重要的模式。

## 4. 这份文件的主线可以拆成 8 步

### 第 1 步：启用配置系统并校验配置

- `enableConfigs()`

如果配置解析失败，还会区分：

- 非交互模式：直接 stderr + 退出
- 交互模式：弹 `InvalidConfigDialog`

这说明启动时的错误处理不是一刀切，而是看运行模式。

### 第 2 步：先应用“安全的”环境变量

- `applySafeConfigEnvironmentVariables()`
- `applyExtraCACertsFromConfig()`

这里特别值得学的是“safe env vars first”的思路。

因为在 trust dialog 之前，不能随便把所有环境变量都应用进去。

### 第 3 步：注册 graceful shutdown

- `setupGracefulShutdown()`

这说明退出路径不是最后才补，而是启动早期就准备好。

### 第 4 步：异步预热一些不阻塞主流程的东西

例如：

- first-party event logging
- GrowthBook refresh hook
- OAuth account info
- JetBrains 检测
- 当前仓库检测

这是一种很成熟的启动优化思路：

> 能并行预热的，就不要全部串行卡在主路径上。

### 第 5 步：提前初始化 remote settings / policy loading promise

这个点非常有工程味。

它不是马上强制把远程设置都拉完，而是先把“加载承诺”初始化出来，让其他系统可以 await。

这能避免：

- 死锁
- 时机错乱

### 第 6 步：配置网络层

- `configureGlobalMTLS()`
- `configureGlobalAgents()`
- `preconnectAnthropicApi()`

这说明网络环境的准备是 init 的核心职责之一。

### 第 7 步：条件性初始化 remote/upstream proxy 能力

如果在 remote 场景下，还会动态 import upstream proxy 相关模块。

这里很值得学的是：

- feature / env 保护
- lazy import
- fail-open

也就是说，如果这块失败了，也不会让整个进程直接死掉。

### 第 8 步：注册清理与补充基础设施

例如：

- `registerCleanup(shutdownLspServerManager)`
- team cleanup
- scratchpad 目录初始化

这说明初始化不仅是“创建”，还同时考虑“以后怎么清理”。

## 5. `initializeTelemetryAfterTrust()` 说明了什么

这个函数非常重要，因为它明确展示了：

> 遥测初始化不是想什么时候开就什么时候开，而是和 trust / remote settings 时机强绑定。

如果有 remote managed settings，还会：

- 等设置加载
- 重新应用 env
- 然后再初始化 telemetry

这说明遥测配置依赖运行时环境状态，不能拍脑袋提前开。

## 6. 这份文件最值得学的范式

### 6.1 初始化也要分层

配置、网络、遥测、清理都被分清楚了。

### 6.2 启动路径要主动并发预热

### 6.3 错误处理要感知运行模式

### 6.4 初始化和清理要成对思考

## 7. 初学者最该带走的一句话

> 运行时 bootstrap 的价值，不是“先做一堆杂事”，而是系统化地保证：程序真正开始工作前，环境、网络、配置、清理路径都已经站稳了。
