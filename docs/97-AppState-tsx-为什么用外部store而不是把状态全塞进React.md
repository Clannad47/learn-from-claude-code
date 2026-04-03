# `state/AppState.tsx`：为什么用外部 store，而不是把状态全塞进 React

## 1. 这是什么文件

文件路径：

- `restored-src/src/state/AppState.tsx`

这是交互层非常关键的文件。

一句话：

> 它把 AppState store 接进 React，并提供订阅、更新、provider 边界。

## 2. 它在做哪几件关键的事

## 2.1 定义 `AppStoreContext`

这说明 store 是通过 React Context 注入的，而不是全局单例直接到处 import。

## 2.2 `AppStateProvider`

这个 provider 负责：

- 创建 store
- 防止嵌套 provider
- 在挂载时根据 remote settings 修正 bypass permissions
- 注册 settings change 响应
- 包装 `MailboxProvider` 和 `VoiceProvider`

这说明它不是一个空壳，而是交互态 store 的真正装配器。

## 2.3 `useAppState(selector)`

这是最值得学的部分之一。

它使用：

- `useSyncExternalStore`

来订阅外部 store 的切片。

而且注释明确提醒：

- selector 不要返回新对象
- 否则 Object.is 会一直判断变化

这是一种非常成熟、非常实用的性能意识。

## 2.4 `useSetAppState()`

这个 hook 只暴露 `setState`，不订阅任何状态。

这意味着：

- 只需要写状态的组件不会因为状态变化而重渲染

这就是典型的“读写分离”思想。

## 2.5 `useAppStateMaybeOutsideOfProvider()`

这个函数也很值得注意。

它提供了一种更安全的读取方式：

- 如果不在 provider 里，也不会直接炸整个调用链

说明作者在考虑组件复用边界时，非常务实。

## 3. 为什么不用简单的 `useState` 全局传递

因为这个项目的交互状态很复杂，而且订阅点很多。

如果全部靠顶层 `useState` + props drilling，会很快遇到问题：

- 重渲染太多
- 传参链太长
- 非 React 代码不方便接入

而这里的模式是：

- 外部 store 持有状态
- React 通过 `useSyncExternalStore` 订阅切片
- provider 负责注入 store

这是一种更适合大型交互系统的做法。

## 4. 这个文件最值得学的范式

### 4.1 外部 store + React 订阅桥接

### 4.2 selector-based 订阅

### 4.3 读写分离 hook

### 4.4 provider 里处理环境修正和设置同步

## 5. 初学者最该带走的一句话

> 大型交互系统里，真正成熟的状态管理不一定来自第三方库，也可以是“自定义外部 store + `useSyncExternalStore` + 精细 selector”这种组合。
