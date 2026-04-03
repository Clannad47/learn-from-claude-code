# `permissions.ts` 后半段：权限原因树为什么是系统解释能力的关键

## 1. 我们现在聚焦哪里

文件路径：

- `restored-src/src/types/permissions.ts`

当前聚焦的是后半段，尤其是：

- `PermissionDecisionReason`
- classifier 相关类型
- permission explainer 类型
- `ToolPermissionContext`

## 2. 为什么这段特别值得学

因为它说明权限系统不仅要“做决定”，还要：

> 解释为什么这么决定。

## 3. 最值得学的点

### `PermissionDecisionReason`

这里非常像一棵原因树。  
可能的原因包括：

- rule
- mode
- subcommandResults
- permissionPromptTool
- hook
- asyncAgent
- sandboxOverride
- classifier
- workingDir
- safetyCheck
- other

这说明作者在权限系统里非常重视“原因可追踪”。

### classifier 类型族

后半段还定义了：

- `ClassifierResult`
- `ClassifierBehavior`
- `ClassifierUsage`
- `YoloClassifierResult`

这说明 classifier 不只是布尔判断，而是会带：

- confidence
- usage
- duration
- request id / message id
- stage1/stage2 细节

### `ToolPermissionContext`

它把权限运行时真正需要的上下文又统一收口了一次。

## 4. 初学者最该带走的一句话

> 成熟权限系统的高级之处，不只是能 allow/deny/ask，而是能把“为什么这么做”也建模成结构化原因树。
