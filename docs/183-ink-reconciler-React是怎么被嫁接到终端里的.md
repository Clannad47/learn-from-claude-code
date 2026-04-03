# ink reconciler：React 是怎么被嫁接到终端里的

## 1. 这是什么文件

文件路径：

- `restored-src/src/ink/reconciler.ts`
- `restored-src/src/ink/dom.ts`
- `restored-src/src/ink/renderer.ts`
- `restored-src/src/ink/render-node-to-output.ts`
- `restored-src/src/ink/screen.ts`
- `restored-src/src/ink/frame.ts`
- `restored-src/src/ink/selection.ts`
- `restored-src/src/ink/log-update.ts`
- `restored-src/src/ink/output.ts`
- `restored-src/src/ink/focus.ts`
- `restored-src/src/ink/terminal.ts`
- `restored-src/src/ink/optimizer.ts`

## 2. 为什么这个子系统值得学

因为它不是"用 React 写终端 UI"那么简单。  
它必须处理：

- **React reconciler 适配**：把 React 的 reconciler 嫁接到终端输出
- **DOM 节点定义**：定义终端特有的 DOM 节点类型
- **渲染管线**：从 React 组件树到终端字符输出
- **屏幕缓冲区**：双缓冲、cell 池、样式池
- **选择状态**：终端文本选择
- **日志更新**：终端内容更新机制
- **焦点管理**：焦点组件跟踪
- **终端抽象**：跨平台终端适配
- **优化器**：减少不必要的重绘

这意味着 ink 子系统是一个**完整的终端渲染框架**。

## 3. 最值得学的架构分层

### 第 1 层：reconciler（`reconciler.ts`）

负责：

- 适配 React reconciler 到终端环境
- 管理 fiber 树
- 处理 commit 阶段
- 触发渲染

### 第 2 层：DOM 节点（`dom.ts`）

负责：

- 定义终端 DOM 节点类型
- 节点创建和销毁
- 属性管理

### 第 3 层：渲染器（`renderer.ts`）

负责：

- 从 fiber 树生成输出
- 调度渲染
- 处理增量更新

### 第 4 层：输出（`output.ts`）

负责：

- 生成终端输出
- 处理样式
- 处理布局

### 第 5 层：屏幕缓冲区（`screen.ts`）

负责：

- 管理屏幕状态
- 双缓冲
- cell 池
- 样式池

### 第 6 层：frame（`frame.ts`）

负责：

- 帧管理
- 帧 diff
- 帧输出

### 第 7 层：选择（`selection.ts`）

负责：

- 选择状态
- 选择渲染
- 选择清除

### 第 8 层：日志更新（`log-update.ts`）

负责：

- 终端内容更新
- 清除上次输出
- 写入新输出

### 第 9 层：终端抽象（`terminal.ts`）

负责：

- 终端尺寸
- 终端能力检测
- 跨平台适配

### 第 10 层：焦点（`focus.ts`）

负责：

- 焦点组件跟踪
- 焦点切换

### 第 11 层：优化器（`optimizer.ts`）

负责：

- 减少不必要的重绘
- 批量更新
- 增量渲染

## 4. 最值得学的几个设计点

### 4.1 React reconciler 是适配的

不是直接用 React DOM reconciler，而是适配到终端环境。

### 4.2 DOM 节点是终端特有的

不是 HTML 元素，而是终端特有的节点类型（文本、框、样式等）。

### 4.3 渲染管线是分层的

从 React 组件树 → fiber 树 → 输出 → 屏幕缓冲区 → 终端输出。

### 4.4 屏幕缓冲区有双缓冲

不是直接写终端，而是先写到缓冲区，再 diff 输出。

### 4.5 选择状态是独立的

选择状态不影响渲染状态，是独立的子系统。

### 4.6 日志更新是增量式的

不是每次全量重写，而是清除上次输出，写入新输出。

## 5. 初学者最该带走的一句话

> ink reconciler 的价值在于它把 React 的组件化思维嫁接到终端环境，让终端 UI 也能享受组件化、状态管理、增量更新的好处。
