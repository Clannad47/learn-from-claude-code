# TodoWriteTool：任务列表工具如何跟踪进度

## 1. 这是什么文件

文件路径：

- `restored-src/src/tools/TodoWriteTool/TodoWriteTool.ts`

## 2. 为什么这个文件值得学

因为它不是"写个 todo 列表"那么简单。  
它必须处理：

- **任务状态跟踪**：pending → in_progress → completed
- **任务优先级**：high / medium / low
- **任务去重**：避免重复添加相同任务
- **UI 渲染**：在终端中显示进度
- **进度通知**：向用户展示当前进度

这意味着 TodoWriteTool 是一个**轻量级任务跟踪器**。

## 3. 最值得学的架构分层

### 第 1 层：输入 schema

```ts
inputSchema = z.object({
  todos: z.array(z.object({
    content: z.string(),
    status: z.enum(['pending', 'in_progress', 'completed']),
    priority: z.enum(['high', 'medium', 'low']),
  }))
})
```

这说明任务列表是整体替换式的，不是增量式的。

### 第 2 层：任务状态管理

- 接收完整的 todo 列表
- 替换当前任务列表
- 触发 UI 更新

### 第 3 层：UI 渲染

- 在终端中显示任务列表
- 用不同颜色标记不同状态
- 显示进度百分比

## 4. 最值得学的几个设计点

### 4.1 整体替换式更新

不是增量添加/删除，而是每次传入完整列表。这简化了状态管理。

### 4.2 状态枚举是显式的

不是用布尔值，而是用明确的枚举值。这让意图更清晰。

### 4.3 优先级是可选的

不是每个任务都必须有优先级，但有优先级时会影响显示顺序。

## 5. 初学者最该带走的一句话

> TodoWriteTool 之所以简单而有效，是因为它用"整体替换"代替了"增量操作"，用"显式枚举"代替了"隐式布尔值"。
