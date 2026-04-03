# `plan` 命令：注册与执行是怎么分开的

## 1. 这一组文件是哪两个

我们看的是：

- `restored-src/src/commands/plan/index.ts`
- `restored-src/src/commands/plan/plan.tsx`

这两个文件很适合拿来学：

> 命令注册层和命令执行层，为什么应该分开。

## 2. `index.ts` 做的事情非常少，但非常关键

`index.ts` 只有几行：

```ts
const plan = {
  type: 'local-jsx',
  name: 'plan',
  description: 'Enable plan mode or view the current session plan',
  argumentHint: '[open|<description>]',
  load: () => import('./plan.js'),
}
```

它主要做了 5 件事：

1. 告诉系统命令类型是 `local-jsx`
2. 告诉系统名字叫 `plan`
3. 给出描述
4. 给出参数提示
5. 用 `load()` 延迟加载真正实现

这说明：

> 注册文件的任务不是执行业务，而是告诉命令系统“这里有一个命令”。

## 3. 为什么 `load: () => import(...)` 很重要

这是一种 lazy load 模式。

它的价值是：

- 命令目录可以先注册
- 但具体实现不用在启动时全部加载

这对大型项目很重要，因为命令很多时：

- 启动成本会变高
- 不必要的模块会被提前初始化

## 4. `plan.tsx` 才是执行层

真正的行为都在 `call(...)` 里。

它的流程大致是：

### 情况 A：当前还不在 plan mode

那就：

- 触发 `handlePlanModeTransition`
- 更新 `toolPermissionContext`
- 把当前模式切到 `plan`
- 通过 `onDone(...)` 给出结果

如果用户还提供了描述参数，还会触发继续查询。

### 情况 B：已经在 plan mode

那就：

- 读取当前 plan 内容
- 读取 plan 文件路径

如果还没有 plan，就告诉用户还没写。

### 情况 C：用户输入 `/plan open`

那就：

- 打开外部编辑器
- 把 plan 文件打开

### 情况 D：普通查看当前 plan

那就：

- 生成 `PlanDisplay` 组件
- `renderToString(...)`
- 通过 `onDone(...)` 输出字符串结果

## 5. 为什么这里是 `local-jsx`

这点很值得注意。

`plan` 命令不是纯文本命令，而是可以返回 JSX 结构，再渲染成输出。

这说明 Claude Code 的命令系统并不只有一种执行风格，而是区分：

- 纯逻辑本地命令
- 带 JSX 展示能力的本地命令

这也是为什么命令类型需要在注册阶段就声明出来。

## 6. `PlanDisplay` 的存在说明了什么

`PlanDisplay` 组件负责显示：

- 标题
- 路径
- plan 内容
- 编辑器提示

这说明即使命令本质上是逻辑命令，它的展示层也被单独拆出来了。

这是一个很好的习惯：

- 状态切换逻辑在 `call`
- 展示布局在组件

## 7. 这组文件最值得学的 4 个点

## 7.1 注册与执行分离

`index.ts` 负责注册，`plan.tsx` 负责执行。

这会让命令系统更容易：

- 汇总
- lazy load
- 维护

## 7.2 状态切换通过共享上下文完成

plan mode 不是一个孤立变量，而是写进 `toolPermissionContext`。

这说明命令系统和权限/模式系统是联动的。

## 7.3 命令并不总是“执行动作”

`plan` 命令既能：

- 切模式
- 读 plan
- 开编辑器
- 展示 UI

这说明“命令”是用户意图入口，不是单一技术动作。

## 7.4 渲染与输出分开

即使生成了 React 组件，最终依然通过 `renderToString(...)` 再交给命令输出系统。

这种分层很清晰。

## 8. 初学者真正该带走什么

看完这组文件，你最该学到的是：

> 一个成熟命令系统里，命令不是散落的函数，而是“注册描述 + 延迟加载 + 执行入口 + 展示层”的组合体。
