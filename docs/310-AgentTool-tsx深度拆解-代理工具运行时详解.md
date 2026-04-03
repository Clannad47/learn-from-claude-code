# AgentTool.tsx 深度拆解：代理工具运行时详解

## 1. 这是什么文件

文件路径：

- `restored-src/src/tools/AgentTool/AgentTool.tsx`（1398 行）

## 2. 为什么这个文件值得深度拆解

因为它是代理工具的核心，负责：

- 代理定义加载
- MCP 服务器过滤
- 权限模式传递
- 代理生成（同步/异步/远程/队友）
- worktree 隔离
- 进度追踪
- 结果聚合

## 3. 核心结构拆解

### 3.1 输入 schema 分层

```ts
// 基础 schema
const baseInputSchema = z.object({
  description: z.string(),
  prompt: z.string(),
  subagent_type: z.string().optional(),
  model: z.enum(['sonnet', 'opus', 'haiku']).optional(),
  run_in_background: z.boolean().optional()
})

// 多代理 schema
const multiAgentInputSchema = z.object({
  name: z.string().optional(),
  team_name: z.string().optional(),
  mode: permissionModeSchema().optional()
})

// 完整 schema = base + multiAgent + isolation + cwd
```

### 3.2 输出 schema 是 discriminated union

```ts
z.union([
  syncOutputSchema,    // status: 'completed'
  asyncOutputSchema    // status: 'async_launched'
])
```

### 3.3 队友生成是独立路径

当 `team_name && name` 时走 `spawnTeammate()`。

### 3.4 fork 子代理是实验性路由

当 fork gate 开启时走 fork 路径。

### 3.5 远程代理是条件性的

检查远程代理资格，通过后注册远程任务。

## 4. 最值得学的几个设计点

### 4.1 输入 schema 是分层合并的

base + multiAgent + isolation + cwd 分层合并。

### 4.2 输出 schema 是 discriminated union

同步/异步/队友/远程不同状态。

### 4.3 代理生成是多路径的

同步 → 异步 → 远程 → 队友，多路径路由。

### 4.4 MCP 过滤是需求驱动的

根据代理的 MCP 需求过滤可用服务器。

## 5. 初学者最该带走的一句话

> AgentTool.tsx 的价值在于它展示了"分层 schema + 多路径路由 + 需求驱动过滤"的代理运行时模式。
