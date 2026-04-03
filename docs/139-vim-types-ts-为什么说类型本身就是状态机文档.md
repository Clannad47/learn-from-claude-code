# `vim/types.ts`：为什么说类型本身就是状态机文档

## 1. 这是什么文件

文件路径：

- `restored-src/src/vim/types.ts`

一句话：

> 它用 TypeScript 联合类型把 Vim 输入状态机的完整形状直接写成了文档。

## 2. 为什么这个文件特别适合初学者学

因为源码注释已经明说了：

- The types ARE the documentation

这不是夸张，是真的。

只要你认真看这几个类型：

- `VimState`
- `CommandState`
- `PersistentState`
- `RecordedChange`

你就能看出整个 Vim 输入系统在跟踪什么。

## 3. 最值得学的点

### 3.1 `VimState`

先把大模式切成：

- INSERT
- NORMAL

### 3.2 `CommandState`

再把 NORMAL 模式细拆成多个子状态：

- idle
- count
- operator
- operatorCount
- operatorFind
- operatorTextObj
- find
- g
- operatorG
- replace
- indent

这就已经是一张非常清楚的状态图。

### 3.3 `PersistentState`

这部分说明“跨命令记忆”有哪些：

- lastChange
- lastFind
- register

### 3.4 `RecordedChange`

这部分则说明 dot-repeat 想重放什么。

## 4. 初学者最该带走的一句话

> 当一个系统天然就是状态机时，最好的文档方式之一，就是先把状态和状态携带的数据直接建模成清晰的联合类型。
