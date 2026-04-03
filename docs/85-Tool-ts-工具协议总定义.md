# `Tool.ts`：工具协议总定义

## 1. 这是什么文件

文件路径：

- `restored-src/src/Tool.ts`

如果说 `tools.ts` 是“工具注册表”，那 `Tool.ts` 更像：

> 整个工具系统的协议说明书。

这个文件非常重要，因为它决定了“一个工具在系统里到底是什么”。

## 2. 为什么这种文件很关键

如果没有这种中心协议文件，大型工具系统很容易变成这样：

- 每个工具长得不一样
- 调度层不知道能依赖哪些字段
- 权限层不知道上下文长什么样
- UI 层不知道进度结构长什么样

而 `Tool.ts` 的作用就是把这些边界统一下来。

## 3. 这份文件里最值得先看的两个类型

## 3.1 `ToolPermissionContext`

这个类型描述的是“工具执行时的权限上下文”。

从结构看，它至少包含：

- 当前模式 `mode`
- 额外工作目录
- allow / deny / ask 规则
- bypass 能力
- auto mode 可用性
- 是否避免权限弹窗
- plan mode 前的模式备份

这说明权限系统不是一个简单布尔值，而是一整套上下文。

### 为什么值得学

它说明大型项目里的权限设计通常不是：

```ts
canRun: boolean
```

而更像：

```ts
当前模式 + 多来源规则 + 特殊策略 + 会话状态
```

## 3.2 `ToolUseContext`

这是整个文件最核心的类型之一。

它定义了工具执行时，运行时到底会给工具什么信息。

这里面内容非常多，但你可以先按 6 组来理解：

### A. 配置选项

在 `options` 里会带上：

- commands
- tools
- mainLoopModel
- thinkingConfig
- mcpClients / mcpResources
- 是否非交互模式
- budget / prompt 相关信息

### B. 状态读写能力

- `getAppState()`
- `setAppState(...)`
- `setAppStateForTasks?`

### C. 与 UI 的连接点

- `setToolJSX?`
- `addNotification?`
- `appendSystemMessage?`
- `sendOSNotification?`
- `setStreamMode?`

### D. 与执行流的连接点

- `abortController`
- `setInProgressToolUseIDs(...)`
- `setResponseLength(...)`
- `setSDKStatus?`

### E. 与文件/消息/历史的连接点

- `messages`
- `readFileState`
- `updateFileHistoryState(...)`
- `contentReplacementState?`

### F. 与高级能力的连接点

- `handleElicitation?`
- `requestPrompt?`
- `queryTracking?`
- `agentId?`
- `agentType?`

## 4. 这说明了什么

这说明 Claude Code 的工具不是“孤立函数”，而是运行在一个非常完整的上下文里。

也就是说，一个工具随时可能需要：

- 看当前模式
- 看会话消息
- 写 UI
- 发通知
- 修改状态
- 响应中断
- 接入 MCP

这就是为什么工具系统必须有总协议文件。

## 5. `ValidationResult` 为什么也值得注意

```ts
type ValidationResult =
  | { result: true }
  | { result: false; message: string; errorCode: number }
```

这是一个很简单但很漂亮的联合类型。

它比直接返回 `boolean` 好得多，因为失败时还会带上：

- 错误消息
- 错误码

这是一种“成功路径简单，失败路径信息完整”的设计。

## 6. `getEmptyToolPermissionContext()` 说明了什么

这个函数提供了一个“最小默认权限上下文”。

这类函数的价值在于：

- 避免到处手写默认对象
- 保证默认值结构统一
- 集中管理初始语义

这也是很值得学习的工程习惯。

## 7. 这份文件体现了什么优秀范式

## 7.1 先定义协议，再铺开实现

大型系统要稳定，先把协议定义清楚很关键。

## 7.2 上下文对象统一承载跨层依赖

而不是让每个函数都接十几个参数。

## 7.3 复杂系统靠类型把边界钉住

这里的大量类型不是“为了炫技”，而是为了把执行边界讲清楚。

## 8. 初学者最该记住的一句话

> 在大型 TypeScript 工程里，协议定义文件往往比单个实现文件更能暴露系统真正的设计思想。
