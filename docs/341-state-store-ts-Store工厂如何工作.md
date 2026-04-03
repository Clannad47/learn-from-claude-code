# state/store.ts：Store 工厂如何工作

## 1. 这是什么文件

文件路径：

- `restored-src/src/state/store.ts`

## 2. 为什么这个文件值得深度拆解

因为它展示了 Store 工厂的核心模式：

- **Store 创建**：创建可订阅的状态 store
- **订阅管理**：管理订阅者列表
- **状态更新**：不可变更新状态
- **通知订阅者**：状态变化时通知所有订阅者

## 3. 核心结构拆解

### 3.1 Store 接口

```ts
interface Store<T> {
  getState(): T
  setState(updater: (state: T) => T): void
  subscribe(listener: () => void): () => void
}
```

### 3.2 createStore 实现

```ts
function createStore<T>(initialState: T): Store<T> {
  let state = initialState
  const listeners = new Set<() => void>()
  
  return {
    getState: () => state,
    setState: (updater) => {
      state = updater(state)
      listeners.forEach(l => l())
    },
    subscribe: (listener) => {
      listeners.add(listener)
      return () => listeners.delete(listener)
    }
  }
}
```

## 4. 最值得学的几个设计点

### 4.1 Store 是轻量的

只有 getState、setState、subscribe 三个方法。

### 4.2 订阅是 Set 管理的

使用 Set 管理订阅者，避免重复。

### 4.3 更新是函数式的

setState 接收 updater 函数，保证不可变更新。

## 5. 初学者最该带走的一句话

> Store 工厂的价值在于它展示了"轻量接口 + Set 订阅管理 + 函数式更新"的 Store 模式。
