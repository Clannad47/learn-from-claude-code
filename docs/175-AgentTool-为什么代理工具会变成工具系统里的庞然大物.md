# AgentTool：为什么代理工具会变成工具系统里的庞然大物

## 1. 这是什么文件

文件路径：

- `restored-src/src/tools/AgentTool/AgentTool.tsx`（1398 行）
- `restored-src/src/tools/AgentTool/prompt.ts`（287 行）
- `restored-src/src/tools/AgentTool/runAgent.ts`（973 行）
- `restored-src/src/tools/AgentTool/agentToolUtils.ts`
- `restored-src/src/tools/AgentTool/forkSubagent.ts`
- `restored-src/src/tools/AgentTool/built-in/` — 内建代理定义
- `restored-src/src/tools/AgentTool/UI.tsx` — UI 渲染
- `restored-src/src/tools/AgentTool/constants.ts` — 常量
- `restored-src/src/tools/AgentTool/loadAgentsDir.ts` — 目录加载
- `restored-src/src/tools/AgentTool/agentColorManager.ts` — 颜色管理
- `restored-src/src/tools/AgentTool/agentMemory.ts` — 代理记忆
- `restored-src/src/tools/AgentTool/agentMemorySnapshot.ts` — 记忆快照
- `restored-src/src/tools/AgentTool/resumeAgent.ts` — 代理恢复
- `restored-src/src/tools/AgentTool/agentDisplay.ts` — 显示辅助
- `restored-src/src/tools/AgentTool/builtInAgents.ts` — 内建代理注册

## 2. 为什么 AgentTool 是整个工具系统里最复杂的

因为它不是"调一个函数"，而是：

- **启动一个完整的子代理运行时**
- 管理 MCP 服务器继承和隔离
- 处理 fork 子代理（共享 prompt cache）
- 处理 teammate 生成（swarm 模式）
- 处理远程代理（CCR 模式）
- 处理后台/前台调度
- 管理 worktree 隔离
- 管理系统提示装配
- 管理输出持久化和进度追踪

这意味着 AgentTool 不是"工具"，而是**代理系统的总入口**。

## 3. 最值得学的架构分层

### 第 1 层：工具定义（`AgentTool.tsx`）

负责：

- `buildTool({...})` 创建工具对象
- 输入输出 schema 定义（base + multi-agent + isolation）
- `call(...)` 主执行入口
- teammate 生成路由
- fork 子代理路由
- 远程代理路由
- 同步/异步代理调度

### 第 2 层：prompt 装配（`prompt.ts`）

负责：

- 代理列表格式化
- fork 语义说明（当 gate 开启时）
- prompt 写作指南
- 示例装配
- 代理列表附件注入优化

### 第 3 层：代理运行（`runAgent.ts`）

负责：

- MCP 服务器初始化和清理
- 系统提示装配
- 文件状态缓存克隆
- hook 注册和清理
- 转录子目录管理
- `query()` 调用（真正的代理执行）
- 消息记录和归档

### 第 4 层：fork 子代理（`forkSubagent.ts`）

负责：

- fork 消息构建
- worktree 通知构建
- fork 状态检测

### 第 5 层：工具辅助（`agentToolUtils.ts`）

负责：

- 代理工具结果 schema
- 异步代理生命周期管理
- 进度发射
- 部分结果提取

## 4. 最值得学的几个设计点

### 4.1 输入 schema 是分层合并的

```ts
const baseInputSchema = z.object({ description, prompt, subagent_type, model, run_in_background })
const multiAgentInputSchema = z.object({ name, team_name, mode })
const fullInputSchema = baseInputSchema().merge(multiAgentInputSchema).extend({ isolation, cwd })
```

这说明代理输入不是扁平的，而是按能力层叠加的。

### 4.2 输出 schema 是 discriminated union

```ts
z.union([
  syncOutputSchema,    // status: 'completed'
  asyncOutputSchema    // status: 'async_launched'
])
```

这说明代理执行结果有明确的同步/异步分支。

### 4.3 fork 子代理共享 prompt cache

当 fork gate 开启时，子代理继承父代理的完整对话上下文，而不是从零开始。这是一种非常高效的缓存策略。

### 4.4 teammate 生成是独立路径

当 `team_name && name` 都设置时，走 `spawnTeammate()` 而不是普通代理路径。这说明 swarm 模式有独立的执行管线。

### 4.5 MCP 服务器可以按代理定义

代理可以在 frontmatter 里定义自己的 MCP 服务器，这些服务器在代理启动时连接，在代理结束时清理。

## 5. 初学者最该带走的一句话

> AgentTool 之所以复杂，不是因为它"启动一个子进程"，而是因为它必须在"继承上下文"和"隔离执行"之间建立一整套可配置、可追踪、可恢复的代理运行时。
