# 最终总结：从 Claude Code 源码中学到的 10 个核心开发范式

## 1. 协议先行

几乎所有子系统都先定义协议（类型、schema、接口），再实现功能。

**例子**：
- `Tool.ts` 定义工具协议
- `Task.ts` 定义任务协议
- `types/` 目录定义所有共享类型

**启示**：先定义"是什么"，再实现"怎么做"。

## 2. 分层清晰

入口层、交互层、调度层、能力层、基础层，层次分明。

**例子**：
- `main.tsx` → 入口层
- `screens/REPL.tsx` → 交互层
- `QueryEngine.ts` → 调度层
- `tools/` → 能力层
- `utils/` → 基础层

**启示**：每层有明确的职责边界。

## 3. 小抽象解决大问题

`lazySchema`、`buildTool`、`createStore` 等小抽象大幅降低了复杂度。

**例子**：
- `lazySchema.ts`：8 行代码解决 schema 延迟加载
- `buildTool({...})`：统一工具创建协议
- `createStore(initialState)`：轻量状态管理

**启示**：好的小抽象比大的复杂设计更有价值。

## 4. 安全是内建的

不是事后补丁，而是从设计开始就考虑安全。

**例子**：
- BashTool 的 AST 安全分析
- UNC 路径安全处理
- 团队记忆密钥保护

**启示**：安全不是附加功能，而是设计的一部分。

## 5. 错误处理是结构化的

不是简单的 `try/catch`，而是结构化的错误类型和处理流程。

**例子**：
- `McpAuthError`、`McpSessionExpiredError` 等分类错误
- `PermissionResult` 结构化权限结果
- `ValidationResult` 结构化验证结果

**启示**：错误应该被分类、结构化、可追踪。

## 6. 状态管理是响应式的

外部 store + selector 订阅 + 读写分离。

**例子**：
- `AppState.tsx`：外部 store + useSyncExternalStore
- `useAppState(selector)`：selector 订阅
- `useSetAppState()`：只写 hook

**启示**：状态管理不需要第三方库，原生模式就够用。

## 7. 工具系统是统一的

所有工具都遵循 `buildTool` 协议。

**例子**：
- BashTool、AgentTool、FileReadTool 等都使用同一协议
- 统一的 inputSchema/outputSchema
- 统一的 checkPermissions/validateInput

**启示**：统一协议让系统可扩展、可维护。

## 8. 命令系统是注册的

命令注册和实现分离，支持动态扩展。

**例子**：
- `commands.ts`：命令注册表
- `commands/*/index.ts`：命令注册
- `commands/*/*.tsx`：命令实现

**启示**：注册表模式让系统可插拔。

## 9. 渲染框架是定制的

终端渲染不是简单用现有库，而是定制了完整的渲染框架。

**例子**：
- `ink/reconciler.ts`：React reconciler 适配
- `ink/screen.ts`：双缓冲屏幕
- `ink/frame.ts`：帧管理和 diff

**启示**：特殊场景需要定制解决方案。

## 10. 文档是代码的一部分

prompt、配置、规则都是代码化的，不是散落的文档。

**例子**：
- `constants/prompts.ts`：系统提示汇编
- `constants/xml.ts`：XML 标签词汇表
- `memdir/memoryTypes.ts`：记忆类型和规则

**启示**：把规范做成可复用常量，而不是散落的文档。

---

## 给 TypeScript 初学者的最终建议

1. **先理解结构，再看实现**：不要一上来就逐行读代码，先理解系统结构。
2. **关注协议，而不是实现**：协议定义了系统的边界，实现只是协议的填充。
3. **学习小抽象**：小抽象（如 `lazySchema`）往往比大模块更有学习价值。
4. **模仿写法**：学到好的写法后，模仿到自己的项目中。
5. **思考为什么**：不仅要看"怎么写"，更要思考"为什么这么写"。

> Claude Code 的源码不只是一个产品的实现，而是一本 TypeScript 工程实践的教科书。
