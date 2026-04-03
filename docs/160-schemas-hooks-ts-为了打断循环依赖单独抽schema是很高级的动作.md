# `schemas/hooks.ts`：为了打断循环依赖，单独抽 schema 是很高级的动作

## 1. 这是什么文件

文件路径：

- `restored-src/src/schemas/hooks.ts`

一句话：

> 它把 hook 相关 schema 独立出来，核心目的不是“整理代码”，而是打断 import cycle。

## 2. 为什么这特别值得学

源码注释已经说得很清楚：

- 这些 schema 原本在 `utils/settings/types.ts`
- 现在抽出来，是为了打断 `settings/types.ts` 和 `plugins/schemas.ts` 的循环依赖

这说明这个文件存在的根本原因不是“分类好看”，而是：

> 结构性解耦

## 3. 这份文件最值得学的点

### 3.1 schema 工厂化

`buildHookSchemas()` 会统一构造：

- command hook
- prompt hook
- http hook
- agent hook

### 3.2 `HookCommandSchema`

再通过 `z.discriminatedUnion('type', ...)` 把它们收口成一个总 schema。

### 3.3 `HooksSchema`

最后再做：

- 事件名 → matcher 数组

这说明 schema 也是分层组织的。

## 4. 初学者最该带走的一句话

> 当循环依赖开始出现时，把“共享协议定义”抽到一个更中立的位置，往往是比硬绕 import 更成熟的解决办法。
