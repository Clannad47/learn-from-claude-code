# 178 · GrepTool：一个搜索工具如何把 ripgrep 包装成 AI 友好的接口

## 文件路径

```
D:\code\claude-code-sourcemap-main\restored-src\src\tools\GrepTool\
  GrepTool.ts   — 工具主体
  prompt.ts     — 工具描述文本
  UI.tsx        — 渲染层
```

## 一句话定位

GrepTool 是对 `ripgrep（rg）` 的包装，它把 CLI 工具的参数体系翻译成 Zod schema，加入分页（offset/head_limit）、权限检查和 VCS 目录排除，让模型能安全、高效地搜索代码库。

---

## inputSchema：CLI 参数到 Zod 的直接映射

GrepTool 的 schema 几乎就是 `rg` 命令行参数的类型化版本：

```typescript
z.strictObject({
  pattern: z.string(),                    // 正则模式
  path: z.string().optional(),            // rg PATH
  glob: z.string().optional(),            // --glob
  output_mode: z.enum(['content',         // 完整匹配内容（含上下文行）
                        'files_with_matches', // 只显示文件路径（默认）
                        'count']),        // 每文件匹配次数
  '-B': semanticNumber(z.number().optional()),  // rg -B（前 N 行）
  '-A': semanticNumber(z.number().optional()),  // rg -A（后 N 行）
  '-C': semanticNumber(z.number().optional()),  // rg -C（前后 N 行）
  context: semanticNumber(...),           // -C 的别名
  '-n': semanticBoolean(...),             // 显示行号
  '-i': semanticBoolean(...),             // 大小写不敏感
  type: z.string().optional(),            // rg --type（js, py, rust...）
  head_limit: semanticNumber(...),        // 结果数量上限
  offset: semanticNumber(...),            // 跳过前 N 个结果（分页）
  multiline: semanticBoolean(...),        // rg -U（跨行匹配）
})
```

**`semanticNumber` / `semanticBoolean`** 的作用：模型可能传字符串 `"5"` 而非数字 `5`，或 `"true"` 而非布尔 `true`。这两个 Zod 预处理器在验证前做类型转换，让模型的"近似"输出不会报 schema 错误。

---

## 结果分页设计

GrepTool 引入了 `head_limit` + `offset` 组合，实现可分页的搜索结果：

```typescript
const DEFAULT_HEAD_LIMIT = 250

function applyHeadLimit<T>(items: T[], limit: number | undefined, offset: number = 0) {
  if (limit === 0) {
    // limit=0 是显式的"无限制"逃生阀
    return { items: items.slice(offset), appliedLimit: undefined }
  }
  const effectiveLimit = limit ?? DEFAULT_HEAD_LIMIT
  const sliced = items.slice(offset, offset + effectiveLimit)

  // 只在真正发生截断时才报告 appliedLimit，
  // 这样模型知道还有更多结果可以翻页
  const wasTruncated = items.length - offset > effectiveLimit
  return {
    items: sliced,
    appliedLimit: wasTruncated ? effectiveLimit : undefined,
  }
}
```

**outputSchema** 里也有对应字段：
```typescript
z.object({
  numFiles: z.number(),
  filenames: z.array(z.string()),
  content: z.string().optional(),     // output_mode: 'content' 时
  numLines: z.number().optional(),    // output_mode: 'content' 时
  numMatches: z.number().optional(),  // output_mode: 'count' 时
  appliedLimit: z.number().optional(),  // 触发截断时设置
  appliedOffset: z.number().optional(), // 使用了 offset 时设置
})
```

`appliedLimit` 只在真正截断时才出现，这让模型能判断"是否还有更多结果"，而不是每次都要猜。

---

## VCS 目录自动排除

```typescript
const VCS_DIRECTORIES_TO_EXCLUDE = [
  '.git', '.svn', '.hg', '.bzr', '.jj', '.sl'
]
```

这些目录在所有搜索中自动排除，不需要用户或模型手动指定 `--exclude-dir`。`.jj`（Jujutsu）和 `.sl`（Sapling）是 Meta 开发的版本控制工具，能出现在这里说明工具设计考虑了不同 VCS 生态。

---

## 权限检查的特殊处理

GrepTool 的 `checkPermissions` 不只检查单个文件，还要处理目录搜索：

```typescript
async checkPermissions(input, context) {
  const fullPath = expandPath(input.path ?? getCwd())
  return checkReadPermissionForTool(GrepTool, { file_path: fullPath }, context)
}
```

`preparePermissionMatcher` 则是对搜索模式本身做匹配，而不是对文件路径：
```typescript
async preparePermissionMatcher({ pattern }) {
  return rulePattern => matchWildcardPattern(rulePattern, pattern)
}
```

这让用户可以在 hooks 配置里控制哪些搜索模式需要询问权限——虽然实际上很少用，但接口保持了一致性。

---

## 只读工具的标记

```typescript
isConcurrencySafe() { return true }  // 只读 → 并发安全
isReadOnly()         { return true }  // 标记为只读工具
isSearchOrReadCommand() {
  return { isSearch: true, isRead: false }  // UI 折叠分类：搜索类
}
```

这三个标志影响工具调度器（toolOrchestration.ts）的并发决策：只读工具可以和其他只读工具并发运行，无需等待写操作完成。

---

## 依赖关系

**GrepTool 依赖**：
- `utils/ripgrep.ts`（`ripGrep`：实际调用 rg 二进制）
- `utils/permissions/filesystem.ts`（读权限检查）
- `buildTool`（Tool.ts）
- `lazySchema`（utils/lazySchema.ts）
- `semanticBoolean / semanticNumber`（Zod 预处理器）

**依赖 GrepTool 的**：
- `tools.ts`（工具注册表）
- 模型在代码搜索任务中会频繁调用

---

## 值得学的开发范式

### 范式：分页逻辑里的"沉默截断"陷阱

GrepTool 的分页设计有一个值得注意的细节：`appliedLimit` **只在真正截断时才出现**在结果里。

如果每次都返回 `appliedLimit: 250`（无论是否截断），模型会认为"永远有更多结果"，然后不停地调用 `offset=250`、`offset=500`... 直到得到空结果才停止——这是无意义的多轮调用。

只在截断时才报告上限，让模型能直接判断"当前调用是否返回了完整结果"，避免了这种无效循环。

**规律**：对 AI 模型暴露的 API，任何"是否还有更多数据"的信号都应该是**显式且精确**的，而不是让模型自己猜。

---

## 初学者最该带走的一句话

**GrepTool 展示了包装 CLI 工具时的正确思路：不只是翻译参数，还要加入 AI 友好的分页信号（appliedLimit 只在截断时出现）、默认排除噪音（VCS 目录）、并标记只读属性（让并发调度器做正确决策）。**
