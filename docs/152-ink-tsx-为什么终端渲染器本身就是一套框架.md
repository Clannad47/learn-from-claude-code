# `ink/ink.tsx`：为什么终端渲染器本身就是一套框架

## 1. 这是什么文件

文件路径：

- `restored-src/src/ink/ink.tsx`

一句话：

> 这不是一个普通组件文件，而是 Claude Code 自己的终端渲染宿主框架核心之一。

## 2. 为什么它特别值得学

因为它会让你看到：

- 终端 UI 不是“React + console.log”
- 真正的终端渲染器需要自己管理 frame、screen buffer、selection、search highlight、alt screen、cursor、resize、mouse tracking

这已经是一个小框架，不只是一个页面层。

## 3. 最值得学的点

### 3.1 `Ink` 是宿主类

它内部持有：

- terminal
- renderer
- rootNode
- focusManager
- front/back frame
- selection state
- search highlight state
- alt screen 状态

这说明它不是单次 render，而是持续维护终端 UI runtime。

### 3.2 frame/screen buffer 思维

这里大量逻辑都在围绕：

- 当前 frame
- 上一帧
- diff 输出

这说明终端 UI 的核心优化之一就是：

> 不要每次整屏重绘，而是做 frame diff。

### 3.3 alt screen / cursor / selection 都是第一等状态

这也说明真正可用的终端 UI 要考虑：

- 鼠标选择
- 搜索高亮
- 恢复 SIGCONT 后的重绘
- IME / screen reader 依赖的真实 cursor 位置

## 4. 初学者最该带走的一句话

> 当你看到一个终端 UI 看起来“像网页一样好用”时，背后通常不是简单组件，而是一整套渲染宿主框架在兜底。
