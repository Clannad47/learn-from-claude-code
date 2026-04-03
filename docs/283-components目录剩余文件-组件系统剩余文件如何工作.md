# components/ 目录剩余文件：组件系统剩余文件如何工作

## 1. 这是什么文件

文件路径：

- `restored-src/src/components/` 目录下剩余文件

## 2. 为什么这个目录值得学

因为它展示了组件系统的完整实现：

- **App.tsx**：顶层 Provider 壳层
- **FullscreenLayout.tsx**：全屏布局容器
- **PromptInput**：核心输入框
- **Messages**：对话历史渲染
- 其他 UI 组件

## 3. 最值得学的几个设计点

### 3.1 组件是分层的

Provider 壳层 → 布局容器 → 具体组件。

### 3.2 组件是上下文感知的

通过 Context 获取状态，而不是 prop drilling。

### 3.3 组件是性能优化的

使用 selector 订阅避免不必要的重渲染。

## 4. 初学者最该带走的一句话

> 组件系统的价值在于它展示了"分层结构 + 上下文感知 + 性能优化"的组件模式。
