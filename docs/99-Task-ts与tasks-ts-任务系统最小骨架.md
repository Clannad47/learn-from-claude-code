# `Task.ts` 与 `tasks.ts`：任务系统最小骨架

## 1. 为什么把这两个文件一起看

文件路径：

- `restored-src/src/Task.ts`
- `restored-src/src/tasks.ts`

这两个文件组合起来，正好构成任务系统的最小骨架：

- `Task.ts` 定义任务协议和公共状态结构
- `tasks.ts` 负责把具体任务实现装配成注册表

这很像前面我们看过的：

- `Tool.ts` + `tools.ts`
- `commands/*` + `commands.ts`

## 2. `Task.ts` 在定义什么

这个文件首先定义了任务系统的最基础概念：

### 2.1 `TaskType`

目前可见的任务类型包括：

- `local_bash`
- `local_agent`
- `remote_agent`
- `in_process_teammate`
- `local_workflow`
- `monitor_mcp`
- `dream`

这说明“任务”不是单一实现，而是一个统一框架下的多种执行形态。

### 2.2 `TaskStatus`

任务状态包括：

- `pending`
- `running`
- `completed`
- `failed`
- `killed`

这是一个很标准的生命周期状态集合。

### 2.3 `isTerminalTaskStatus(...)`

这个函数虽然很小，但特别值得学。

它把“终止态”定义集中起来，避免后面到处手写：

- `status === 'completed' || status === 'failed' || status === 'killed'`

这是一种非常好的小抽象。

## 3. `TaskStateBase` 为什么很重要

这个类型定义了所有任务状态共享的基础字段：

- `id`
- `type`
- `status`
- `description`
- `toolUseId?`
- `startTime`
- `endTime?`
- `outputFile`
- `outputOffset`
- `notified`

这说明任务系统不是“内存里有个状态就完了”，而是默认就考虑了：

- 生命周期时间
- 输出文件
- 输出读取偏移
- 通知状态

也就是说，任务天生就是“可追踪、可输出、可通知”的。

## 4. `generateTaskId(...)` 为什么也值得看

这里不是简单 `Math.random()`，而是：

- 不同任务类型有不同前缀
- 用 `randomBytes(8)`
- 用大小写无关安全的 alphabet 生成 ID

注释里还直接解释了原因：

- 组合数足够大
- 可以抵御暴力猜测式 symlink attack

这说明作者在任务 ID 上也考虑了安全与兼容性。

## 5. `createTaskStateBase(...)` 说明了什么

它是任务状态的统一创建器。

每个任务创建时都会自动获得：

- `status: 'pending'`
- `startTime`
- `outputFile`
- `outputOffset`
- `notified: false`

这是一种很典型的工程写法：

> 初始化逻辑集中到一个统一工厂，避免各处任务实现自己拼状态对象。

## 6. `tasks.ts` 在做什么

如果 `Task.ts` 是协议层，`tasks.ts` 就是任务注册表。

它的职责非常清晰：

- 引入具体任务实现
- 根据 feature gate 决定是否包含某些任务
- 通过 `getAllTasks()` 返回当前全部任务
- 通过 `getTaskByType(type)` 按类型查找任务

## 7. 为什么这两份文件特别适合初学者学

因为它们把一个系统抽成了非常经典的两层：

1. 协议与共享结构
2. 注册与分发

这是大型工程里反复出现的套路。

## 8. 初学者最该带走的一句话

> 任务系统真正的关键不是某个具体任务怎么跑，而是先统一“任务是什么”、再统一“任务从哪里被发现和分发”。
