# cost-tracker.ts 深度拆解：成本跟踪器详解

## 1. 这是什么文件

文件路径：

- `restored-src/src/cost-tracker.ts`

## 2. 为什么这个文件值得深度拆解

因为它管理 API 调用成本跟踪：

- **成本计算**：根据模型和 token 数计算成本
- **累计跟踪**：跟踪累计成本
- **成本展示**：提供成本展示接口
- **成本预警**：成本超限时预警

## 3. 核心结构拆解

### 3.1 成本计算

```ts
function calculateCost(model: string, inputTokens: number, outputTokens: number): number {
  const pricing = getModelPricing(model)
  return pricing.inputPrice * inputTokens + pricing.outputPrice * outputTokens
}
```

### 3.2 累计跟踪

- 会话成本累计
- 按模型分类累计
- 按时间分段累计

### 3.3 成本展示

- 当前会话成本
- 累计历史成本
- 成本趋势

### 3.4 成本预警

- 阈值设置
- 超限检测
- 预警通知

## 4. 最值得学的几个设计点

### 4.1 成本是精确计算的

根据实际定价模型计算。

### 4.2 跟踪是多维度的

按会话、模型、时间多维度跟踪。

### 4.3 预警是主动的

主动检测超限并通知。

## 5. 初学者最该带走的一句话

> cost-tracker.ts 的价值在于它展示了"精确成本计算 + 多维度跟踪 + 主动预警"的成本模式。
