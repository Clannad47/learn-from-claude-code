# state/ 目录：状态管理系统如何工作

## 1. 这是什么文件

文件路径：

- `restored-src/src/state/` 目录下的文件

## 2. 为什么这个目录值得深度拆解

因为它展示了状态管理的核心模式：

- **Store 创建**：创建外部 store
- **状态订阅**：selector-based 订阅
- **状态更新**：不可变更新
- **状态持久化**：持久化关键状态

## 3. 核心结构拆解

### 3.1 Store 创建

```ts
function createStore<T>(initialState: T): Store<T>
```

- 初始状态
- 订阅管理
- 状态更新

### 3.2 状态订阅

```ts
useSyncExternalStore(store.subscribe, selector(store.getState), selector(store.getState))
```

- selector 订阅
- 避免不必要重渲染
- 稳定引用

### 3.3 状态更新

- 不可变更新
- 批量更新
- 深度合并

### 3.4 状态持久化

- 关键状态持久化
- 恢复逻辑
- 版本迁移

## 4. 最值得学的几个设计点

### 4.1 Store 是外部的

不依赖 React useState，而是外部 store。

### 4.2 订阅是 selector-based 的

通过 selector 订阅状态切片。

### 4.3 更新是不可变的

使用不可变更新保证状态一致性。

## 5. 初学者最该带走的一句话

> 状态管理系统的价值在于它展示了"外部 Store + selector 订阅 + 不可变更新"的状态模式。
