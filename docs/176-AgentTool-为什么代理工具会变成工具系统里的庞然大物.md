# 176 · AgentTool：为什么代理工具会变成工具系统里的庞然大物

## 文件路径

```
D:\code\claude-code-sourcemap-main\restored-src\src\tools\AgentTool\
  AgentTool.tsx         — 工具主体（buildTool 入口，call() 的路由枢纽）
  runAgent.ts           — 子代理执行核心（query 循环 + MCP 初始化）
  agentToolUtils.ts     — 工具池装配、进度跟踪、结果提取
  forkSubagent.ts       — Fork 子代理实验（继承父对话上下文）
  loadAgentsDir.ts      — 代理定义加载（内置 + 文件系统）
  builtInAgents.ts      — 内置代理定义列表
  agentMemory.ts        — 子代理记忆快照管理
  agentMemorySnapshot.ts— 代理快照序列化
  agentColorManager.ts  — 多代理 UI 颜色管理
  agentDisplay.ts       — 代理显示名/颜色格式化
  constants.ts          — 工具名、内置类型列表
  prompt.ts             — 动态 prompt 生成（含代理列表）
  resumeAgent.ts        — 代理恢复逻辑
  UI.tsx                — 渲染层（含进度展示）
  built-in/             — 内置代理定义目录（generalPurposeAgent 等）
```

## 一句话定位

AgentTool 是"把 Claude 作为工具调用的工具"——它让父代理可以派生子代理执行子任务，而每个子代理本身又有完整的工具调用能力，形成递归代理树。这个工具因此成为工具系统里最复杂的一个。

---

## 核心问题：为什么 AgentTool 比其他工具复杂 10 倍？

其他工具（BashTool、FileReadTool）调用一次，返回一次结果，生命周期结束。

AgentTool 调用一次，可能触发：
- 一个完整的 query 循环（多轮对话）
- 子代理自己再调用 N 个工具
- 子代理再派生孙代理
- 可选：在独立 git worktree 里运行
- 可选：在后台异步运行（任务系统管理）
- 可选：通过 tmux 在独立进程里运行（Teammate 模式）
- 可选：在远程 CCR 环境运行（Remote 模式）

这就是它的复杂度来源。

---

## 四条执行路径

`AgentTool.call()` 是一个路由器，根据参数分发到不同路径：

```
call(input)
    │
    ├─ team_name && name → spawnTeammate()     [Multi-agent / Swarm 路径]
    │    └─ tmux / in-process 进程
    │
    ├─ isolation === 'remote' → registerRemoteAgentTask()  [远程 CCR 路径]
    │
    ├─ isForkSubagentEnabled() && !subagent_type → Fork 路径
    │    └─ 继承父代理完整对话上下文
    │
    └─ 标准路径（run_in_background / worktree / 普通同步）
         └─ runAsyncAgentLifecycle() 或 runAgent()
```

**outputSchema 同样是联合类型**，反映四条路径：
```typescript
z.union([
  syncOutputSchema,    // status: 'completed'（同步完成）
  asyncOutputSchema,   // status: 'async_launched'（后台启动）
  // + TeammateSpawnedOutput（status: 'teammate_spawned'，不在导出 schema 里）
  // + RemoteLaunchedOutput（status: 'remote_launched'）
])
```

---

## `runAgent.ts`：子代理执行的完整生命周期

```typescript
async function initializeAgentMcpServers(agentDefinition, parentClients) {
  // 子代理可以在 frontmatter 里定义自己的 MCP servers
  // 这些是额外的，叠加在父代理的 MCP clients 上
  // 内联定义（inline）的 server 会在代理结束时清理
  // 引用式（string name）的 server 与父共享，不会被清理
}
```

这个函数体现了**资源所有权**的设计思维：
- 父代理的 MCP 连接是共享的，子代理只是借用
- 子代理自己声明的 MCP server 才归子代理所有，生命周期与子代理绑定

`runAgent()` 的完整调用链（简化）：
```
runAgent(agentDef, prompt, toolUseContext, ...)
    │
    ├─ initializeAgentMcpServers()      → MCP 初始化
    ├─ assembleToolPool()               → 工具池装配
    ├─ buildEffectiveSystemPrompt()     → 系统提示构建
    ├─ registerFrontmatterHooks()       → frontmatter hooks 注册
    ├─ setAgentTranscriptSubdir()       → 对话记录路径隔离
    │
    └─ query(messages, systemPrompt, tools, ...) → 进入 query 循环
         │
         ├─ 每轮产生 AssistantMessage
         ├─ 调用工具（BashTool, FileEditTool, ...）
         └─ 直到 stop_reason === 'end_turn' 或 maxTurns 耗尽
```

---

## inputSchema 的动态裁剪

AgentTool 的 inputSchema 不是静态的，而是根据功能开关动态裁剪：

```typescript
const inputSchema = lazySchema(() => {
  const schema = feature('KAIROS')
    ? fullInputSchema()
    : fullInputSchema().omit({ cwd: true })  // KAIROS 关闭 → cwd 字段不存在

  return isBackgroundTasksDisabled || isForkSubagentEnabled()
    ? schema.omit({ run_in_background: true })  // 后台任务禁用 → 字段不存在
    : schema
})
```

这样模型看到的 schema 永远只包含当前环境里真正有效的参数，避免模型传入无效参数。

**`AgentToolInput` 类型的宽类型技巧**：
```typescript
// schema 可能省略某些字段，但 call() 的代码需要始终处理它们
// 通过显式 type 宽化解决：
type AgentToolInput = z.infer<ReturnType<typeof baseInputSchema>> & {
  name?: string
  isolation?: 'worktree' | 'remote'
  cwd?: string
  // ...
}
```

---

## prompt() 的动态生成

AgentTool 的 `prompt()` 方法比大多数工具复杂得多，因为它需要在运行时把**当前可用的代理列表**嵌入到 prompt 里：

```typescript
async prompt({ agents, tools, getToolPermissionContext, allowedAgentTypes }) {
  // 1. 过滤：只列出 MCP 需求已满足的代理
  const agentsWithMcpRequirementsMet = filterAgentsByMcpRequirements(agents, mcpServersWithTools)

  // 2. 过滤：去掉被权限规则禁止的代理
  const filteredAgents = filterDeniedAgents(agentsWithMcpRequirementsMet, ...)

  // 3. 生成包含代理列表的完整 prompt
  return getPrompt(filteredAgents, isCoordinator, allowedAgentTypes)
}
```

这意味着每个会话里，AgentTool 的 prompt 都是按当前 MCP 连接状态和权限配置**动态生成**的。

---

## Fork 子代理实验（forkSubagent.ts）

Fork 路径是一个有趣的实验性功能：

```typescript
// 不传 subagent_type → 隐式 fork
// fork 子代理继承父代理的完整对话上下文
export const FORK_AGENT = {
  agentType: 'fork',
  tools: ['*'],          // 继承父代理的精确工具池（cache-identical）
  model: 'inherit',      // 继承父代理的模型
  permissionMode: 'bubble', // 权限提示冒泡给父代理终端
  // getSystemPrompt: () => ''  // 不用！直接使用父代理已渲染的 systemPrompt bytes
}
```

关键设计：fork 子代理不重新调用 `getSystemPrompt()` 来生成 system prompt，而是直接复用父代理已经渲染的 bytes。原因是重新生成可能因 GrowthBook flag 状态不一致而产生不同内容，破坏 prompt cache。

**防递归分叉**：
```typescript
export function isInForkChild(messages: MessageType[]): boolean {
  return messages.some(m => {
    // 检查对话历史里是否有 FORK_BOILERPLATE_TAG
    // fork 子代理不能再 fork，避免无限递归
  })
}
```

---

## 代理隔离模式（isolation: 'worktree'）

```typescript
if (isolation === 'worktree') {
  // 1. 为子代理创建独立的 git worktree
  const { worktreePath, branchName } = await createAgentWorktree(agentId)

  // 2. 在 worktree 里运行 query 循环
  await runWithCwdOverride(worktreePath, async () => {
    await runAgent(...)
  })

  // 3. 结束后检查是否有变更
  const hasChanges = await hasWorktreeChanges(worktreePath)

  // 4. 根据结果决定保留还是删除 worktree
  if (!hasChanges) await removeAgentWorktree(worktreePath)
}
```

这让多个子代理可以并发修改同一个代码库，互不干扰——每个都有自己的独立分支。

---

## 依赖关系

**AgentTool 依赖**（主要）：
- `query.ts`（核心查询循环，让子代理运行）
- `tools.ts`（`assembleToolPool`：子代理的工具池装配）
- `tasks/LocalAgentTask/`（后台任务管理）
- `tasks/RemoteAgentTask/`（远程任务管理）
- `services/mcp/client.ts`（子代理 MCP 初始化）
- `utils/worktree.ts`（git worktree 隔离）
- `coordinator/coordinatorMode.ts`（协调器模式检测）
- `Tool.ts`（`buildTool`）

**依赖 AgentTool 的**：
- `tools.ts`（工具注册表）
- `toolExecution.ts`（执行调度）
- 任何调用 Agent 工具的用户请求

---

## 值得学的开发范式

### 范式一：递归工具系统的生命周期管理

AgentTool 展示了"工具调用工具"时的资源管理模式：
- 父代理的上下文（MCP clients、文件状态缓存）通过参数传递给子代理
- 子代理新创建的资源（MCP 连接、worktree、临时文件）在子代理结束时清理
- 共享资源（父代理的 MCP clients）不由子代理管理

这是**所有权清晰的树形资源管理**，每层只负责自己创建的资源。

### 范式二：输出联合类型对应执行路径

`outputSchema` 是 `z.union([syncOutput, asyncOutput])`，discriminant 是 `status` 字段。这不是偶然的——每条执行路径产生不同形状的结果，union 类型让调用方必须显式处理每种情况，而不是靠运行时猜测结果格式。

### 范式三：动态 prompt 让模型只"看见"有效选项

AgentTool 的 prompt 是动态的，只列出当前环境里真正可用的代理。如果你想让 Claude 自主选择用哪个子代理，最好的做法不是把所有可能性都告诉它，而是**根据运行时上下文过滤后再告诉它**。这样 Claude 不会选到一个因权限规则或 MCP 缺失而无法实际使用的代理。

---

## 初学者最该带走的一句话

**AgentTool 的复杂度不是因为它做了很多事，而是因为它把"运行一个 Claude 实例"这件事本身变成了一个可组合的工具——一旦允许递归，工具系统就必须处理完整的生命周期、资源隔离、并发执行和进度追踪。**
