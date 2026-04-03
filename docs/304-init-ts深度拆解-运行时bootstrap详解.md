# init.ts 深度拆解：运行时 bootstrap 详解

## 1. 这是什么文件

文件路径：

- `restored-src/src/entrypoints/init.ts`

## 2. 为什么这个文件值得深度拆解

因为它是运行时初始化的核心，负责：

- 启用配置系统并校验配置
- 应用安全环境变量
- 配置额外 CA 证书
- 设置优雅退出
- 异步预热一些不阻塞主流程的东西
- 提前初始化远程设置和 policy 加载承诺
- 配置 mTLS / 代理 agent
- 预连接 API
- Windows shell 设置
- 注册 LSP 清理

## 3. 核心流程拆解

### 3.1 配置启用和校验

```ts
// enableConfigs()
// 配置解析失败时区分运行模式处理
```

### 3.2 安全环境变量应用

```ts
// applySafeConfigEnvironmentVariables()
// applyExtraCACertsFromConfig()
// trust dialog 之前不能应用所有环境变量
```

### 3.3 优雅退出注册

```ts
// setupGracefulShutdown()
// 退出路径不是最后才补，而是启动早期就准备好
```

### 3.4 异步预热

```ts
// first-party event logging
// GrowthBook refresh hook
// OAuth account info
// JetBrains 检测
// 当前仓库检测
```

### 3.5 远程设置预初始化

```ts
// 不是马上强制拉完远程设置
// 而是先初始化"加载承诺"
// 让其他系统可以 await
```

### 3.6 网络层配置

```ts
// configureGlobalMTLS()
// configureGlobalAgents()
// preconnectAnthropicApi()
```

### 3.7 条件性 remote/upstream proxy 初始化

```ts
// feature / env 保护
// lazy import
// fail-open（失败不阻塞主流程）
```

### 3.8 清理注册

```ts
// registerCleanup(shutdownLspServerManager)
// team cleanup
// scratchpad 目录初始化
```

## 4. 最值得学的几个设计点

### 4.1 初始化是分层的

配置 → 网络 → 遥测 → 清理，分层清晰。

### 4.2 预热是并行的

能并行预热的不串行卡主路径。

### 4.3 错误处理是模式感知的

非交互模式直接 stderr + 退出，交互模式弹对话框。

## 5. 初学者最该带走的一句话

> init.ts 的价值在于它展示了"分层初始化 + 并行预热 + 模式感知错误处理"的运行时 bootstrap 模式。
