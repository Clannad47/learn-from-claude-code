# `bootstrap/state.ts`：为什么大型项目需要谨慎的全局状态

## 1. 这是什么文件

文件路径：

- `restored-src/src/bootstrap/state.ts`

这个文件非常关键，也非常危险。

为什么说危险？

因为它是全局状态中心之一，而全局状态一旦失控，就会把整个系统变得很难维护。

这个文件最醒目的提示其实已经写在源码里了：

- `DO NOT ADD MORE STATE HERE - BE JUDICIOUS WITH GLOBAL STATE`

这句话本身就值得你记住。

## 2. 这份文件在系统里的位置

它更像一个：

> 进程级 / 会话级全局运行时状态仓库

它里面放的不是 UI 细节，而是那些贯穿整个会话的大状态，比如：

- cwd / projectRoot / sessionId
- model / token / telemetry / tracing
- prompt cache 相关状态
- hooks 注册
- session 级 flags
- plan mode / auto mode 的一次性提示 latch
- 远程模式、channel allowlist 等运行时开关

## 3. 为什么这里的状态和 `AppState` 不一样

这是一个非常关键的区分。

### `AppState`

更偏交互层 / React 订阅层。

### `bootstrap/state.ts`

更偏进程级运行时状态。

也就是说：

- `AppState` 更关心“UI 如何响应变化”
- `bootstrap/state.ts` 更关心“整个会话与运行时现在处于什么配置和元状态”

## 4. 这份文件最值得学的几个点

## 4.1 `State` 类型极其明确

尽管字段很多，但每个字段都在集中声明。

这有两个好处：

- 你能一次看到这个全局状态仓库到底承载了什么
- 修改时不容易偷偷把隐式状态塞进别处

## 4.2 `getInitialState()` 集中初始化

这个函数会：

- 规范化 cwd
- 初始化各种计数器、Map、Set、布尔开关和默认值

这是一种很成熟的写法：

> 全局状态必须有唯一、可审查的初始化入口。

## 4.3 `STATE` 是模块级单例

```ts
const STATE: State = getInitialState()
```

这说明这个文件本质上就是一个模块单例状态容器。

这类设计的优点是简单直接，但风险也很大，所以源码才会不断提醒“谨慎添加状态”。

## 4.4 getter / setter / mutator 函数把访问边界显式化

后面你会看到大量函数，例如：

- `getSessionId()`
- `switchSession(...)`
- `getOriginalCwd()`
- `setProjectRoot(...)`
- `addToToolDuration(...)`

这说明作者没有鼓励外部直接乱改 `STATE`，而是通过显式函数来改。

这能让：

- 语义更清楚
- 调用点更容易追踪
- 某些约束可以集中维护

## 5. `switchSession(...)` 特别值得学

这个函数不只是改 sessionId，还一起处理：

- 旧 plan slug cache 清理
- sessionProjectDir 同步切换
- 发出 `sessionSwitched` 信号

这说明好的状态修改函数不会只改一个字段，而会把相关一致性一起维护掉。

## 6. 这份文件体现了什么优秀范式

### 6.1 全局状态要少，但要集中

### 6.2 初始化入口唯一化

### 6.3 状态修改通过显式 API 进行

### 6.4 同步维护一致性，不让相关字段漂移

## 7. 初学者最该带走的一句话

> 大型项目并不是不能有全局状态，而是全局状态必须被明确约束、集中初始化、谨慎扩张，并通过清晰的 getter/setter API 访问。
