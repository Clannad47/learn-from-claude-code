# Task.ts 深度拆解：任务协议详解

## 1. 这是什么文件

文件路径：

- `restored-src/src/Task.ts`

## 2. 为什么这个文件值得深度拆解

因为它是任务系统的协议基础，定义了：

- TaskType：任务类型枚举
- TaskStatus：任务状态枚举
- TaskStateBase：任务状态基类
- isTerminalTaskStatus：终止态判断函数
- generateTaskId：任务 ID 生成
- createTaskStateBase：任务状态创建器

## 3. 核心类型拆解

### 3.1 TaskType

```ts
enum TaskType {
  local_bash = 'local_bash',
  local_agent = 'local_agent',
  remote_agent = 'remote_agent',
  in_process_teammate = 'in_process_teammate',
  local_workflow = 'local_workflow',
  monitor_mcp = 'monitor_mcp',
  dream = 'dream'
}
```

### 3.2 TaskStatus

```ts
enum TaskStatus {
  pending = 'pending',
  running = 'running',
  completed = 'completed',
  failed = 'failed',
  killed = 'killed'
}
```

### 3.3 TaskStateBase

任务状态基类，包含：

- id：任务 ID
- type：任务类型
- status：任务状态
- description：任务描述
- toolUseId：工具调用 ID
- startTime：开始时间
- endTime：结束时间
- outputFile：输出文件
- outputOffset：输出偏移
- notified：是否已通知

### 3.4 generateTaskId

- 不同任务类型有不同前缀
- 使用 randomBytes(8) 生成
- 大小写无关安全的 alphabet
- 抵御暴力猜测式 symlink attack

## 4. 最值得学的几个设计点

### 4.1 任务是可追踪的

每个任务都有 ID、时间、输出文件。

### 4.2 状态是枚举的

明确的状态枚举，不是字符串。

### 4.3 ID 生成是安全的

考虑了安全因素，抵御攻击。

## 5. 初学者最该带走的一句话

> Task.ts 的价值在于它展示了"可追踪任务 + 枚举状态 + 安全 ID 生成"的任务协议模式。
