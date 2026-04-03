# `useVimInput.ts`：hook 如何把纯状态机接进 UI

## 1. 这是什么文件

文件路径：

- `restored-src/src/hooks/useVimInput.ts`

一句话：

> 它是把 `vim/types + vim/transitions + vim/operators` 这套纯逻辑接进 React/Ink 输入框的适配层。

## 2. 为什么这个文件特别值得学

因为它正好展示了一个非常优雅的结构：

- 纯状态机逻辑在 `vim/*`
- UI 适配放在 hook 里

这就是前面提到过的：

> 先做纯逻辑，再用 hook 把它接进界面。

## 3. 最值得学的点

### 3.1 `vimStateRef + persistentRef`

这里把：

- 当前 vim 状态
- 跨命令持久状态

分别存进 ref，而不是全塞 React state。

这说明作者清楚：

- 有些东西是内部状态机状态
- 不需要每次变化都触发重渲染

### 3.2 `switchToInsertMode / switchToNormalMode`

这两个函数把模式切换显式化，不让逻辑散落在各种分支里。

### 3.3 `replayLastChange()`

它把 dot-repeat 变成对 `RecordedChange` 的重放。

这非常漂亮，因为它说明：

- dot-repeat 不是“记某次按键”，而是“记一次规范化的变更记录”

### 3.4 `handleVimInput(...)`

真正的 hook 适配就在这里：

- 处理 escape/return/arrow keys
- 在 NORMAL 模式下把箭头映射成 `hjkl`
- 调 `transition(...)`
- 根据 `result.execute / result.next` 更新状态

这正是 hook 作为 UI 接缝层的典型样子。

## 4. 初学者最该带走的一句话

> 当纯状态机已经写好以后，hook 的最佳职责不是重写它，而是负责把键盘事件翻译进状态机，并把结果回写到 UI 所需的最小状态上。
