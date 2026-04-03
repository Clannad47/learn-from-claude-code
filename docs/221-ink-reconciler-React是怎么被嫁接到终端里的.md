# 221 · ink reconciler：React 是怎么被嫁接到终端里的

## 文件路径

```
D:\code\claude-code-sourcemap-main\restored-src\src\ink\
  reconciler.ts            — React reconciler 适配（核心）
  dom.ts                   — DOM 节点定义（终端版 DOM）
  renderer.ts              — 渲染器（把 DOM 树转为终端输出）
  render-node-to-output.ts — 节点到字符串的转换
  screen.ts                — 屏幕缓冲区管理
  ink.tsx                  — 宿主类（见 doc 152）
  styles.ts                — 样式系统（Yoga layout）
  layout/                  — Yoga 布局引擎适配层
  measure-text.ts          — 终端文本测量
  focus.ts                 — 焦点管理
  events/                  — 事件系统（dispatcher）
```

## 一句话定位

ink 的 `reconciler.ts` 是把 React 18/19 的协调器（Fiber reconciler）接入终端 DOM 的桥接层——它实现了 `react-reconciler` 的 Host Config 接口，让 React 的 diff 算法可以操作自定义的"终端 DOM 树"，而不是浏览器 DOM。

---

## 核心概念：react-reconciler 的 Host Config 模式

React 核心（Fiber）是一个通用的 diff + 调度引擎，它不知道"渲染到哪里"。`react-reconciler` 提供了一个 **Host Config 接口**，让第三方实现可以接入：

```typescript
import createReconciler from 'react-reconciler'

const reconciler = createReconciler<
  ElementNames,  // 节点类型名（'ink-box', 'ink-text' 等）
  Props,         // 节点属性
  DOMElement,    // 容器（根节点）
  DOMElement,    // 实例类型
  TextNode,      // 文本节点类型
  DOMElement,    // 悬挂容器
  unknown,       // Hydration context
  unknown,       // FormState
  DOMElement,    // PublicInstance
  HostContext,   // 宿主上下文（当前是否在文本节点内）
  null,          // UpdatePayload（React 19 不用）
  NodeJS.Timeout,// 定时器
  -1,            // NoTimeout
  null           // TransitionStatus
>({ /* Host Config 实现 */ })
```

Host Config 就是一组回调函数，告诉 React 如何：
- 创建节点（`createInstance`）
- 插入/删除/移动节点（`appendChild`, `removeChild`, `insertBefore`）
- 更新属性（`commitUpdate`）
- 提交完成后触发渲染（`resetAfterCommit`）

---

## 终端 DOM 节点定义（dom.ts）

ink 定义了自己的"DOM 节点类型"：

```typescript
export type ElementNames =
  | 'ink-root'          // 文档根节点
  | 'ink-box'           // 容器（对应 <Box> 组件）
  | 'ink-text'          // 文本节点（对应 <Text> 组件）
  | 'ink-virtual-text'  // 虚拟文本（不占 Yoga 布局空间）
  | 'ink-link'          // 链接（终端 OSC 8 超链接）
  | 'ink-progress'      // 进度条
  | 'ink-raw-ansi'      // 原始 ANSI 转义序列输出
```

核心节点结构：

```typescript
export type DOMElement = {
  nodeName: ElementNames
  attributes: Record<string, DOMNodeAttribute>
  childNodes: DOMNode[]

  // Yoga 布局节点（用于计算终端字符坐标）
  yogaNode?: LayoutNode

  // 脏标记：true 表示需要重新渲染
  dirty: boolean

  // 事件处理器（与 attributes 分开存储！）
  // 原因：handler identity 变化不应触发 dirty，避免破坏 blit 优化
  _eventHandlers?: Record<string, unknown>

  // 滚动状态
  scrollTop?: number
  pendingScrollDelta?: number  // 累积未应用的滚动量
  scrollClampMin?: number      // 防止滚动跳帧的夹紧范围
  scrollClampMax?: number

  // 调试
  debugOwnerChain?: string[]   // 创建此节点的 React 组件链（CLAUDE_CODE_DEBUG_REPAINTS）
}
```

**关键设计**：事件处理器与 `attributes` 分开存储。原因是 React 的函数组件每次渲染都会创建新的函数对象，如果 handler identity 变化触发 `dirty`，就会破坏 blit（增量更新）优化。将 handler 放入 `_eventHandlers` 后，reconciler 可以更新 handler 引用而不触发视觉重绘。

---

## Yoga 布局引擎的接入

ink 不自己实现布局算法，而是接入了 Facebook 的 **Yoga** 布局引擎（CSS Flexbox 在 WASM 里的实现）：

```typescript
export const createNode = (nodeName: ElementNames): DOMElement => {
  const needsYogaNode =
    nodeName !== 'ink-virtual-text' &&
    nodeName !== 'ink-link' &&
    nodeName !== 'ink-progress'

  const node = {
    nodeName,
    yogaNode: needsYogaNode ? createLayoutNode() : undefined,
    // ...
  }

  // 文本节点需要测量函数：Yoga 需要知道文本占多少字符宽/行
  if (nodeName === 'ink-text') {
    node.yogaNode?.setMeasureFunc(measureTextNode.bind(null, node))
  } else if (nodeName === 'ink-raw-ansi') {
    node.yogaNode?.setMeasureFunc(measureRawAnsiNode.bind(null, node))
  }
}
```

Yoga 处理弹性盒布局的计算（哪个节点应该在终端的第几行第几列），ink 的渲染器再把 Yoga 的计算结果转为 ANSI 转义序列输出。

---

## `resetAfterCommit`：React 提交后的关键入口

React 每次完成 DOM 更新（commit phase）后调用 `resetAfterCommit`。这是 ink 触发实际终端重绘的时机：

```typescript
resetAfterCommit(rootNode) {
  // 1. 记录性能指标
  _lastCommitMs = ...

  // 2. 触发 Yoga 布局计算
  if (typeof rootNode.onComputeLayout === 'function') {
    rootNode.onComputeLayout()   // 重新计算所有节点的坐标
  }

  // 3. 触发实际渲染（把 DOM 树转为 ANSI 输出）
  rootNode.onRender?.()           // 写到终端
}
```

这两个回调（`onComputeLayout`、`onRender`）在 `ink.tsx` 里注册，分别对应 Yoga 布局计算和 `render-node-to-output.ts` 的字符串生成。

---

## 性能调试基础设施

reconciler.ts 内嵌了完整的性能调试工具：

```typescript
// 环境变量控制调试日志
const COMMIT_LOG = process.env.CLAUDE_CODE_COMMIT_LOG

// 记录每次 commit 的耗时
if (gap > 30 || reconcileMs > 20 || _createCount > 50) {
  appendFileSync(COMMIT_LOG, `gap=${gap}ms reconcile=${reconcileMs}ms creates=${_createCount}\n`)
}

// Yoga 布局耗时
if (layoutMs > 20) {
  const c = getYogaCounters()
  appendFileSync(COMMIT_LOG, `SLOW_YOGA ${layoutMs}ms visited=${c.visited} measured=${c.measured} hits=${c.cacheHits}\n`)
}
```

这让开发者可以通过设置 `CLAUDE_CODE_COMMIT_LOG` 和 `CLAUDE_CODE_DEBUG_REPAINTS` 来诊断渲染性能问题，而不需要修改代码。

---

## `HostContext`：上下文传递的最小单元

```typescript
type HostContext = {
  isInsideText: boolean
}
```

Host Context 在 reconciler 里向下传递，用于在创建节点时检测约束：

```typescript
createInstance(originalType, newProps, root, hostContext) {
  // 终端 DOM 的结构约束：<Box> 不能嵌套在 <Text> 里
  if (hostContext.isInsideText && originalType === 'ink-box') {
    throw new Error(`<Box> can't be nested inside <Text> component`)
  }
}
```

这比浏览器 DOM 更严格——终端布局模型不允许块级元素（Box）出现在行内文本（Text）内部。

---

## 依赖关系

**reconciler.ts 依赖**：
- `react-reconciler`（React 核心协调器）
- `dom.ts`（终端 DOM 节点操作）
- `layout/`（Yoga 布局引擎适配）
- `events/dispatcher.ts`（事件系统）
- `styles.ts`（样式应用到 Yoga）

**被依赖**：
- `ink.tsx`（`reconciler.create()` 在这里调用）
- 整个 React 组件树通过 reconciler 与终端连接

---

## 值得学的开发范式

### 范式：`react-reconciler` 的 Host Config 模式

React 的 DOM renderer（`react-dom`）、Native renderer（`react-native`）、ink 终端 renderer 都是同一个 Host Config 模式的不同实现。

**核心洞察**：React 核心的 Fiber 算法（diff、优先级调度、并发模式）是完全通用的——它对"渲染目标"一无所知。Host Config 就是一个插件接口，把通用的 diff 算法接入任意渲染目标。

这个模式的教学价值在于：它证明了即使是非常复杂的框架，也可以通过精心设计的接口实现核心与目标的完全解耦。

---

## 初学者最该带走的一句话

**ink 的 reconciler.ts 展示了"把 React 嫁接到终端"的本质：不是重新实现 React，而是实现 `react-reconciler` 的 Host Config 接口——提供"创建节点"、"更新属性"、"提交后渲染"这几个回调，React 的 Fiber 引擎就会驱动你的自定义 DOM。**
