# bootstrap/state.ts 深度拆解：Bootstrap 全局状态详解

## 1. 这是什么文件

文件路径：

- `restored-src/src/bootstrap/state.ts`

## 2. 为什么这个文件值得深度拆解

因为它是进程级全局状态中心，源码明确警告：

> DO NOT ADD MORE STATE HERE - BE JUDICIOUS WITH GLOBAL STATE

## 3. 核心结构拆解

### 3.1 State 类型

极其明确的状态字段声明：

- cwd / projectRoot / sessionId
- model / token / telemetry / tracing
- prompt cache 相关状态
- hooks 注册
- session 级 flags
- plan mode / auto mode 的一次性提示 latch
- 远程模式、channel allowlist 等运行时开关

### 3.2 getInitialState()

集中初始化：

- 规范化 cwd
- 初始化各种计数器、Map、Set、布尔开关和默认值

### 3.3 STATE 单例

```ts
const STATE: State = getInitialState()
```

模块级单例状态容器。

### 3.4 getter / setter 函数

- getSessionId()
- switchSession(...)
- getOriginalCwd()
- setProjectRoot(...)
- addToToolDuration(...)

### 3.5 switchSession(...)

不只是改 sessionId，还一起处理：

- 旧 plan slug cache 清理
- sessionProjectDir 同步切换
- 发出 sessionSwitched 信号

## 4. 最值得学的几个设计点

### 4.1 全局状态要少，但要集中

不是到处散落全局变量，而是集中在一个地方。

### 4.2 初始化入口唯一化

getInitialState() 是唯一的初始化入口。

### 4.3 状态修改通过显式 API 进行

不直接修改 STATE，而是通过 getter/setter 函数。

### 4.4 同步维护一致性

switchSession 同时维护相关状态的一致性。

## 5. 初学者最该带走的一句话

> bootstrap/state.ts 的价值在于它展示了"谨慎全局状态 + 唯一初始化 + 显式 API 访问 + 一致性维护"的启动状态模式。
