# `types/permissions.ts`：权限类型词汇表为什么会这么长

## 1. 这是什么文件

文件路径：

- `restored-src/src/types/permissions.ts`

一句话：

> 它是权限系统的共享类型词汇表，负责把模式、规则、更新、决策、结果这些概念统一起来。

## 2. 为什么会这么长

因为权限系统真的不是一个布尔值。  
它需要同时表达：

- mode
- behavior
- rule source
- rule value
- update destination
- working directories
- allow/ask/deny decision
- passthrough result
- pending classifier

这说明作者在这里建模的其实是一套权限语言，而不是几个枚举。

## 3. 最值得学的点

### `PermissionMode`

区分：

- external user-facing mode
- internal mode

### `PermissionRule`

把来源、行为、规则值分开。

### `PermissionUpdate`

把“修改权限配置”的动作本身也建模成类型。

### `PermissionDecision / PermissionResult`

allow / ask / deny / passthrough 都有自己的结构化载荷。

这说明权限系统最终产出的不是 `true/false`，而是一种协议化决策结果。

## 4. 初学者最该带走的一句话

> 当一个系统的权限逻辑开始跨越设置、运行时、对话框和自动分类器时，最好把它建模成一套完整的类型语言，而不是散落的几个布尔值。
