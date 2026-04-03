# components/App.tsx 深度拆解：顶层 Provider 壳层详解

## 1. 这是什么文件

文件路径：

- `restored-src/src/components/App.tsx`

## 2. 为什么这个文件值得深度拆解

因为它是整个 UI 树的顶层壳层，负责：

- 包裹 FpsMetricsProvider
- 包裹 StatsProvider
- 包裹 AppStateProvider
- 渲染 children

## 3. 核心结构拆解

```tsx
function App({ children }) {
  return (
    <FpsMetricsProvider>
      <StatsProvider>
        <AppStateProvider>
          {children}
        </AppStateProvider>
      </StatsProvider>
    </FpsMetricsProvider>
  )
}
```

## 4. 最值得学的几个设计点

### 4.1 Provider 顺序是固定的

FpsMetrics → Stats → AppState，顺序有语义。

### 4.2 App 不是业务组件

它只负责 Provider 装配，不包含业务逻辑。

### 4.3 children 是最内层的

所有业务组件都在 Provider 内部。

## 5. 初学者最该带走的一句话

> App.tsx 的价值在于它展示了"固定 Provider 顺序 + 纯装配 + children 内嵌"的顶层壳层模式。
