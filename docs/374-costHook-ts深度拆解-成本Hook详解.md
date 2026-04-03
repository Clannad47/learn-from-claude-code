# costHook.ts 深度拆解：成本 Hook 详解

## 1. 这是什么文件

文件路径：

- `restored-src/src/costHook.ts`

## 2. 为什么这个文件值得深度拆解

因为它在查询中注入成本跟踪：

- **查询前注入**：在查询前注入成本跟踪
- **查询后收集**：在查询后收集成本信息
- **成本更新**：更新成本状态
- **UI 同步**：同步成本到 UI

## 3. 核心结构拆解

### 3.1 查询前注入

```ts
function injectCostTracking(queryContext) {
  queryContext.costTracker = createCostTracker()
}
```

### 3.2 查询后收集

```ts
function collectCostInfo(queryResult) {
  return {
    inputTokens: queryResult.usage.input_tokens,
    outputTokens: queryResult.usage.output_tokens,
    cost: calculateCost(queryResult.model, ...)
  }
}
```

### 3.3 成本更新

- 更新会话成本
- 更新累计成本
- 触发 UI 更新

### 3.4 UI 同步

- 成本显示更新
- 成本趋势更新
- 预警状态更新

## 4. 最值得学的几个设计点

### 4.1 Hook 是无侵入的

不修改查询逻辑，只注入跟踪。

### 4.2 收集是自动的

查询完成后自动收集成本。

### 4.3 同步是实时的

成本变化时实时同步到 UI。

## 5. 初学者最该带走的一句话

> costHook.ts 的价值在于它展示了"无侵入注入 + 自动收集 + 实时同步"的 Hook 模式。
