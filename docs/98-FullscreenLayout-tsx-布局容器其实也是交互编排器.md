# `FullscreenLayout.tsx`：布局容器其实也是交互编排器

## 1. 这是什么文件

文件路径：

- `restored-src/src/components/FullscreenLayout.tsx`

这个文件一眼看上去像“布局组件”。

但如果仔细看，它承担的事情远不止布局。

一句话：

> 它是 REPL 全屏模式下的布局壳，同时也是滚动、未读分隔、modal、sticky prompt、pill UI 的协调器。

## 2. 为什么这个文件不只是布局

从导入和导出的内容可以直接看出，它在处理：

- `ScrollChromeContext`
- `useUnseenDivider(...)`
- `countUnseenAssistantTurns(...)`
- `computeUnseenDivider(...)`
- `FullscreenLayout(...)`

这说明它不仅负责摆放组件，还负责：

- 滚动状态
- 新消息提示
- 未读分隔线
- modal 覆盖层
- sticky prompt 头部

## 3. `useUnseenDivider(...)` 为什么特别值得学

这个 hook 很像一个小型交互状态机。

它维护：

- `dividerIndex`
- `dividerYRef`
- `onScrollAway`
- `onRepin`
- `jumpToNew`
- `shiftDivider`

也就是说，它不是单纯“记录一下位置”，而是在管理：

- 用户何时第一次滚离底部
- 新消息分隔线应该插在哪里
- 回到底部后如何清理
- prepend 历史消息后如何修正 divider

这说明作者把“未读分隔线”当成一个完整交互问题来处理，而不是一个 if 判断。

## 4. `countUnseenAssistantTurns(...)` 也很有意思

它不是简单地统计 assistant message 数量，而是更贴近用户感知：

- 只统计真正有可见文本的 assistant turn
- tool-use-only 的 assistant entry 不算作新的“消息轮次”

这是一种非常值得学习的产品感：

> 内部消息结构不等于用户感知结构。

## 5. `FullscreenLayout(...)` 真正在协调什么

从 props 就能看出它承接了很多 REPL UI 接缝：

- `scrollable`
- `bottom`
- `overlay`
- `bottomFloat`
- `modal`
- `scrollRef`
- `dividerYRef`
- `hidePill`
- `hideSticky`
- `newMessageCount`
- `onPillClick`

这说明它其实是：

> 把主滚动区、底部输入区、浮层、modal、未读 pill 一起编排起来的容器。

## 6. 这个文件最值得学的范式

### 6.1 布局组件也可以承载交互协议

### 6.2 复杂滚动状态用 hook 单独抽离

### 6.3 用户感知逻辑和内部消息逻辑分开建模

### 6.4 ref + 订阅组合降低重渲染成本

注释里多次强调：

- 某些值放 ref 而不是 state
- 某些滚动信息通过订阅读取

这反映了非常明确的性能意识。

## 7. 初学者最该带走的一句话

> 真正成熟的布局组件，不只是“把东西排好”，而是把滚动、浮层、未读提示、modal 和性能约束一起组织成稳定的交互外壳。
