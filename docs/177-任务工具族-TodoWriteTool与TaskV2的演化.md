# 177 · 任务工具族：TodoWriteTool vs TaskCreate/List/Stop 的演化

## 文件路径

```
D:\code\claude-code-sourcemap-main\restored-src\src\tools\
  TodoWriteTool/
    TodoWriteTool.ts    — 旧版 todo 工具（全量写入）
    constants.ts
    prompt.ts
  TaskCreateTool/
    TaskCreateTool.ts   — 新版：创建单个任务
    constants.ts
    prompt.ts
  TaskListTool/
    TaskListTool.ts     — 新版：列出任务列表
    constants.ts
    prompt.ts
  TaskGetTool/          — 新版：获取单个任务详情
  TaskUpdateTool/       — 新版：更新任务状态
  TaskStopTool/         — 新版：停止任务
  TaskOutputTool/       — 新版：读取任务输出
```

## 一句话定位

任务工具族是 Claude Code 的任务清单管理系统在工具层的体现：旧版（TodoWrite）用全量写入管理 todo 列表；新版（TaskV2）拆分成多个原子操作工具，让模型可以独立创建、查询、更新、停止任务。两个版本通过 `isTodoV2Enabled()` 特性开关互斥。

---

## TodoWriteTool vs TaskV2：一次 API 设计演化

### 旧版设计（TodoWriteTool）

```typescript
// 全量写入：每次调用都传入完整的 todos 数组
inputSchema: z.strictObject({
  todos: TodoListSchema()  // 完整列表
})

// 实现逻辑：
call({ todos }, context) {
  const oldTodos = appState.todos[todoKey] ?? []
  const allDone = todos.every(_ => _.status === 'completed')
  const newTodos = allDone ? [] : todos  // 全部完成 → 清空
  context.setAppState(prev => ({
    ...prev,
    todos: { ...prev.todos, [todoKey]: newTodos }
  }))
}
```

**问题**：模型每次更新 todo 状态都要传整个列表。这浪费 token，而且列表越长越贵。

### 新版设计（TaskV2）：原子操作拆分

| 工具 | 操作 | 输入 |
|---|---|---|
| TaskCreate | 创建任务 | subject, description, activeForm?, metadata? |
| TaskList | 列出所有任务 | 无 |
| TaskGet | 获取单任务详情 | taskId |
| TaskUpdate | 更新状态/属性 | taskId, status?, subject?, blocks?, blockedBy? |
| TaskStop | 停止背景任务 | taskId |
| TaskOutput | 读取任务输出 | taskId, block?, timeout? |

每次操作只传必要的字段。列表长度不影响单次调用开销。

---

## TodoWriteTool 的两个有趣细节

### 细节一：`shouldDefer: true`

```typescript
export const TodoWriteTool = buildTool({
  shouldDefer: true,
  // ...
})
```

`shouldDefer` 表示这个工具调用应该被推迟到其他工具执行完后再执行。原因是 todo 状态更新只是状态记录，不应该插队到实际执行工作的工具前面。

### 细节二：验证 nudge 机制

```typescript
// 当所有任务都标记完成时，检查是否有验证步骤
let verificationNudgeNeeded = false
if (
  feature('VERIFICATION_AGENT') &&
  !context.agentId &&   // 只对主线程触发（不对子代理）
  allDone &&
  todos.length >= 3 &&
  !todos.some(t => /verif/i.test(t.content))  // 没有验证步骤
) {
  verificationNudgeNeeded = true
}
```

当 Claude 把 3 个以上的 todo 全部勾选完成，但列表里没有任何"验证"相关的步骤时，系统会在结果里设置 `verificationNudgeNeeded: true`，提示 Claude 应该加一个验证步骤。这是一个**行为引导机制**，通过工具结果来影响模型的下一步行动。

---

## TaskCreateTool 的 hooks 集成

TaskCreateTool 的 `call()` 比 TodoWrite 更复杂，因为它集成了 hooks 系统：

```typescript
async call({ subject, description, activeForm, metadata }, context) {
  // 1. 创建任务（持久化到 task store）
  const taskId = await createTask(getTaskListId(), {
    subject, description, activeForm, status: 'pending',
    blocks: [], blockedBy: [],
  })

  // 2. 执行 task-created hooks（可能被 hooks 配置拦截）
  const blockingErrors: string[] = []
  for await (const result of executeTaskCreatedHooks(taskId, subject, ...)) {
    if (result.blockingError) {
      blockingErrors.push(getTaskCreatedHookMessage(result.blockingError))
    }
  }

  // 3. 如果 hook 报错 → 回滚（删除刚创建的任务）
  if (blockingErrors.length > 0) {
    await deleteTask(getTaskListId(), taskId)
    throw new Error(blockingErrors.join('\n'))
  }

  // 4. 自动展开任务列表 UI
  context.setAppState(prev =>
    prev.expandedView === 'tasks' ? prev : { ...prev, expandedView: 'tasks' }
  )
}
```

**回滚模式**：如果 hooks 报错，就删除刚创建的任务。这保证了"任务只在 hooks 不拦截时才真正存在"的不变量。

---

## 互斥开关

```typescript
// TodoWriteTool
isEnabled() {
  return !isTodoV2Enabled()  // TaskV2 开启时，这个工具关闭
}

// TaskCreateTool, TaskListTool, etc.
isEnabled() {
  return isTodoV2Enabled()   // TodoV2 开启时，这些工具才出现
}
```

两个版本不会同时出现在模型的工具列表里。

---

## 依赖关系

**共同依赖**：
- `buildTool`（Tool.ts）
- `lazySchema`（utils/lazySchema.ts）
- `utils/tasks.ts`（任务存储操作）

**TaskCreateTool 额外依赖**：
- `utils/hooks.js`（`executeTaskCreatedHooks`）
- `utils/teammate.ts`（`getAgentName`, `getTeamName`）

**被依赖**：
- `tools.ts`（工具注册表）
- 任何需要追踪任务进度的工作流

---

## 值得学的开发范式

### 范式：原子操作 API 优于全量写入 API

TodoWriteTool → TaskV2 的演化方向：
- **全量写入**：简单实现，但每次调用成本随数据量增长
- **原子操作**：每个操作只传最小必要数据，成本恒定

在 AI 系统里，这个区别尤其重要，因为 token 是实际成本。系统从全量写入迁移到原子操作，直接降低了每次任务状态更新的 token 消耗。

---

## 初学者最该带走的一句话

**任务管理工具的 V1→V2 演化揭示了一个普遍规律：把"全量状态替换"重构为"原子操作集合"，既降低了每次调用的开销，也让每个操作的意图更清晰——这个规律同样适用于任何需要管理可变状态的 API 设计。**
