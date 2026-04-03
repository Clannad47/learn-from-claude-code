# context/stats.tsx：统计 Store 如何实现指标收集和分位数计算

## 1. 这是什么文件

文件路径：

- `restored-src/src/context/stats.tsx`

## 2. 为什么这个文件值得学

因为它展示了一个完整的指标收集系统：

- **计数器**：increment / set
- **直方图**：observe（带 reservoir sampling）
- **集合**：add（唯一值收集）
- **分位数**：p50 / p95 / p99
- **持久化**：退出时保存到项目配置

## 3. 最值得学的几个设计点

### 3.1 Reservoir Sampling（算法 R）

```ts
if (h.reservoir.length < RESERVOIR_SIZE) {
  h.reservoir.push(value)
} else {
  const j = Math.floor(Math.random() * h.count)
  if (j < RESERVOIR_SIZE) {
    h.reservoir[j] = value
  }
}
```

这是一种流式采样算法，可以在不知道总数据量的情况下，均匀采样固定数量的数据。

### 3.2 分位数计算

```ts
function percentile(sorted: number[], p: number): number {
  const index = p / 100 * (sorted.length - 1)
  const lower = Math.floor(index)
  const upper = Math.ceil(index)
  if (lower === upper) return sorted[lower]!
  return sorted[lower]! + (sorted[upper]! - sorted[lower]!) * (index - lower)
}
```

使用线性插值计算分位数。

### 3.3 退出时持久化

```ts
useEffect(() => {
  const flush = () => {
    const metrics = store.getAll()
    if (Object.keys(metrics).length > 0) {
      saveCurrentProjectConfig(current => ({
        ...current,
        lastSessionMetrics: metrics
      }))
    }
  }
  process.on("exit", flush)
  return () => process.off("exit", flush)
}, [store])
```

### 3.4 便利 Hook

- `useCounter(name)` → 返回 increment 函数
- `useGauge(name)` → 返回 set 函数
- `useTimer(name)` → 返回 observe 函数

## 4. 初学者最该带走的一句话

> Stats Store 的价值在于它展示了"流式采样 + 分位数计算 + 退出持久化"的完整指标收集系统。
