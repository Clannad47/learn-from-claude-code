# 179 · tools/ 目录小结：buildTool 协议下的工具生态

## 覆盖范围

本小结归纳了 `docs/174` 到 `docs/178` 以及 `docs/176` 的工具层拆解成果。

---

## 统一协议：`buildTool({...})`

所有工具都通过 `buildTool()` 构建（见 doc 85），共享同一套接口骨架：

```
name                     → 工具标识
description()            → 给模型的简短描述
prompt()                 → 给模型的完整使用说明（运行时生成）
inputSchema              → Zod schema（模型输入验证）
outputSchema             → Zod schema（工具结果验证）
validateInput()          → 前置语法/语义校验
checkPermissions()       → 权限决策
call()                   → 实际执行
userFacingName()         → UI 显示名称
getToolUseSummary()      → 工具调用摘要（状态栏显示）
preparePermissionMatcher → hooks 系统的命令匹配器
isReadOnly()             → 标记只读（影响并发调度）
isConcurrencySafe()      → 标记并发安全
renderToolUseMessage     → 工具调用 UI 渲染
renderToolResultMessage  → 工具结果 UI 渲染
```

---

## 各工具的核心特征对比

| 工具 | 最复杂的部分 | 核心设计决策 |
|---|---|---|
| BashTool | 三道安全门（validateInput + checkPermissions + AST） | fail-closed 白名单；内部字段对模型不可见 |
| FileReadTool | 多格式支持（文本/图片/PDF/Notebook） | token 预算守门；设备文件拦截 |
| FileWriteTool | 安全校验链（secret/deny/UNC 路径） | `backfillObservableInput` 确保展开路径被 hooks 看到 |
| FileEditTool | `findActualString` 模糊匹配 | quote 归一化；乐观锁并发保护 |
| AgentTool | 四条执行路径路由 | 子代理资源所有权；动态 inputSchema；递归递防护 |
| TodoWriteTool | `verificationNudgeNeeded` 行为引导 | `shouldDefer`；全量写入（旧版） |
| TaskCreateTool | hooks 集成 + 回滚 | 原子操作；task-created hook 失败→删除任务 |
| GrepTool | 分页（head_limit + offset） | 只在真正截断时报告 `appliedLimit` |

---

## 跨工具的通用范式

### 1. Fail-Closed 安全设计（BashTool / ast.ts）
白名单比黑名单更安全。未知的不放行，而不是未知的放行。

### 2. Schema 即安全边界（FileWriteTool / BashTool）
内部字段对外 schema 隐藏（`_simulatedSedEdit`、`backfillObservableInput`）。暴露接口就是暴露攻击面。

### 3. 输出 Schema 是审计日志（FileWriteTool / FileEditTool）
输出 schema 不只服务于调用方，还服务于权限系统、历史记录、UI 渲染、git diff 等下游消费者。

### 4. AI 友好的分页信号（GrepTool）
只在截断时才报告上限，避免模型做无意义的翻页循环。

### 5. 递归系统的资源所有权（AgentTool）
父代理的资源借用给子代理；子代理自己创建的资源由子代理负责清理。

---

## 下一步

工具系统剩余未拆透的工具：
- `SkillTool` — 技能系统入口
- `ReadMcpResourceTool` / `ListMcpResourcesTool` — MCP 资源工具
- `AskUserQuestionTool` — 提问工具
- `GlobTool` — 已拆（doc 82）
- `WebFetchTool` / `WebSearchTool` — 网络工具

建议按需拆解，不必全部覆盖。
