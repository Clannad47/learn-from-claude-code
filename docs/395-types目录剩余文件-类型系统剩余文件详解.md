# types/ 目录剩余文件：类型系统剩余文件详解

## 1. 这是什么文件

文件路径：

- `restored-src/src/types/` 目录下剩余文件

## 2. 为什么这个目录值得深度拆解

因为它展示了类型系统的完整实现：

- **command.ts**：命令协议
- **hooks.ts**：Hook 协议
- **ids.ts**：品牌 ID 类型
- **logs.ts**：日志协议
- **permissions.ts**：权限类型
- **plugin.ts**：插件类型
- **textInputTypes.ts**：输入协议

## 3. 核心结构拆解

### 3.1 command.ts

- PromptCommand
- LocalCommand
- LocalJSXCommand
- CommandBase
- 命令上下文
- 命令完成回调
- 命令可用性

### 3.2 hooks.ts

- syncHookResponseSchema
- hookJSONOutputSchema
- HookCallback
- HookResult
- AggregatedHookResult

### 3.3 ids.ts

- SessionId（品牌类型）
- AgentId（品牌类型）
- asSessionId / asAgentId
- toAgentId

### 3.4 logs.ts

- SerializedMessage
- Session metadata
- Session summary
- Session title
- Session tag
- Worktree state
- Content replacement
- Attribution
- Context collapse commit

### 3.5 permissions.ts

- PermissionMode
- PermissionRule
- PermissionUpdate
- PermissionDecision
- PermissionResult
- ToolPermissionContext
- ClassifierResult
- ClassifierBehavior
- YoloClassifierResult
- RiskLevel
- PermissionExplanation

### 3.6 plugin.ts

- BuiltinPluginDefinition
- LoadedPlugin
- PluginError

### 3.7 textInputTypes.ts

- BaseTextInputProps
- VimTextInputProps
- VimInputState
- PromptInputMode
- QueuedCommand
- PastedContents

## 4. 最值得学的几个设计点

### 4.1 类型是共享的

多个模块共享同一类型定义。

### 4.2 类型是品牌化的

使用 branded type 防止 ID 混淆。

### 4.3 类型是协议化的

类型定义了模块间的通信协议。

## 5. 初学者最该带走的一句话

> types/ 目录的价值在于它展示了"共享定义 + 品牌化 ID + 协议化通信"的类型系统模式。
