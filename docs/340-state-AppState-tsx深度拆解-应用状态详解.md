# state/AppState.tsx 深度拆解：应用状态详解

## 1. 这是什么文件

文件路径：

- `restored-src/src/state/AppState.tsx`

## 2. 为什么这个文件值得深度拆解

因为它是整个应用状态的核心，负责：

- 创建 AppState store
- 提供 AppStateProvider
- 暴露 useAppState(selector)
- 暴露 useSetAppState()
- 暴露 useAppStateMaybeOutsideOfProvider()

## 3. 核心结构拆解

### 3.1 AppStoreContext

```ts
const AppStoreContext = createContext<Store<AppState> | null>(null)
```

### 3.2 AppStateProvider

- 创建 store
- 防止嵌套 provider
- 根据 remote settings 修正 bypass permissions
- 注册 settings change 响应
- 包装 MailboxProvider 和 VoiceProvider

### 3.3 useAppState(selector)

- 使用 useSyncExternalStore 订阅
- selector 不要返回新对象
- 避免 Object.is 判断变化

### 3.4 useSetAppState()

- 只暴露 setState
- 不订阅任何状态
- 读写分离

### 3.5 useAppStateMaybeOutsideOfProvider()

- 安全读取
- 不在 provider 里不报错
- 组件复用边界考虑

## 4. 最值得学的几个设计点

### 4.1 外部 store + React 订阅桥接

不把所有状态塞进 React，而是外部 store + useSyncExternalStore。

### 4.2 selector-based 订阅

只订阅需要的状态切片，避免不必要重渲染。

### 4.3 读写分离 hook

useAppState 只读，useSetAppState 只写。

### 4.4 provider 里处理环境修正

remote settings 修正 bypass permissions。

## 5. 初学者最该带走的一句话

> AppState.tsx 的价值在于它展示了"外部 store + selector 订阅 + 读写分离 + 环境修正"的应用状态模式。
