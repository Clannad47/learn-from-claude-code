# tasks.ts 深度拆解：任务注册表详解

## 1. 这是什么文件

文件路径：

- `restored-src/src/tasks.ts`

## 2. 为什么这个文件值得深度拆解

因为它是任务系统的注册中心，负责：

- 引入具体任务实现
- 根据 feature gate 决定是否包含某些任务
- 通过 getAllTasks() 返回当前全部任务
- 通过 getTaskByType(type) 按类型查找任务

## 3. 核心结构拆解

### 3.1 任务引入

```ts
import { LocalShellTask } from './tasks/LocalShellTask/LocalShellTask.js'
import { LocalAgentTask } from './tasks/LocalAgentTask/LocalAgentTask.js'
import { RemoteAgentTask } from './tasks/RemoteAgentTask/RemoteAgentTask.js'
// ... 更多任务
```

### 3.2 getAllTasks()

返回所有可用任务：

- 根据 feature gate 条件包含
- 根据平台能力条件包含
- 根据用户类型条件包含

### 3.3 getTaskByType(type)

按类型查找任务：

- 遍历所有任务
- 匹配任务类型
- 返回匹配的任务

## 4. 最值得学的几个设计点

### 4.1 任务注册是条件性的

不是所有任务都始终可用。

### 4.2 查找是线性的

简单遍历匹配，适合任务数量少的场景。

### 4.3 注册和实现分离

注册表不负责实现，只负责聚合。

## 5. 初学者最该带走的一句话

> tasks.ts 的价值在于它展示了"条件注册 + 线性查找 + 注册实现分离"的任务注册模式。
