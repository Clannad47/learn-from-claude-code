# TaskStopTool.ts 与 TaskExitTool.ts 深度拆解：任务停止和退出如何协调

## 1. 这是什么文件

文件路径：

- `restored-src/src/tools/TaskStopTool/TaskStopTool.ts`
- `restored-src/src/tools/TaskExitTool/TaskExitTool.ts`

## 2. 为什么这两个文件值得深度拆解

因为它们展示了任务生命周期的两个关键操作：

- **停止**：如何安全地终止一个运行中的任务
- **退出**：任务如何主动结束并返回结果

## 3. TaskStopTool 核心结构

### 3.1 输入

- 任务 ID

### 3.2 处理

1. 查找任务
2. 发送停止信号
3. 等待任务清理
4. 更新任务状态为 killed

### 3.3 输出

- 停止结果
- 任务最终状态

## 4. TaskExitTool 核心结构

### 4.1 输入

- 任务 ID
- 退出状态（成功/失败）
- 退出消息

### 4.2 处理

1. 查找任务
2. 更新任务状态
3. 记录退出信息
4. 通知父任务

### 4.3 输出

- 退出确认

## 5. 最值得学的几个设计点

### 5.1 停止是协作式的

不是强制杀死，而是发送信号让任务自己清理。

### 5.2 退出是主动式的

任务自己决定何时退出，而不是被外部强制。

### 5.3 状态转换是显式的

running → killed 或 running → completed/failed

## 6. 初学者最该带走的一句话

> TaskStop/TaskExit 的价值在于它们展示了"协作式停止 + 主动式退出 + 显式状态转换"的生命周期模式。
