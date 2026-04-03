# 236 · memory 命令：/memory 如何把 CLAUDE.md 编辑变成对话式 UI

## 文件路径

```
D:\code\claude-code-sourcemap-main\restored-src\src\commands\memory\
  memory.tsx   — memory 命令实现
  index.ts     — 命令注册入口
```

## 一句话定位

`/memory` 是一个 `LocalJSXCommandCall` 类型的命令，它不执行一次就结束，而是渲染一个 React 对话框（Dialog）让用户选择并编辑记忆文件（CLAUDE.md），体现了命令协议里"返回 JSX 而非字符串"的设计。

---

## 命令协议回顾

Claude Code 的命令分两种类型（见 doc 165）：
- `LocalCommandCall`：同步/异步函数，返回字符串结果
- `LocalJSXCommandCall`：返回 React 节点，渲染持久 UI 直到 `onDone()` 被调用

`memory` 使用第二种：

```typescript
export const call: LocalJSXCommandCall = async onDone => {
  // 预加载记忆文件列表（避免 Suspense fallback 闪烁）
  clearMemoryFileCaches()
  await getMemoryFiles()

  // 返回 React 组件，渲染一个选择对话框
  return <MemoryCommand onDone={onDone} />
}
```

`onDone(result, options)` 是命令系统传入的回调，调用它表示命令完成，可选地传一条显示消息。

---

## 核心流程

```
用户输入 /memory
    │
    ▼ call(onDone)
    │  └─ clearMemoryFileCaches()    → 刷新缓存
    │  └─ await getMemoryFiles()     → 预加载文件列表
    │  └─ return <MemoryCommand />   → 渲染对话框
    │
    ▼ 用户在 Dialog 里选择记忆文件
    │
    ▼ handleSelectMemoryFile(memoryPath)
    │  ├─ mkdir(~/.claude/, recursive: true)   → 确保目录存在
    │  ├─ writeFile(path, '', 'wx')             → 仅在不存在时创建
    │  │   └─ 捕获 EEXIST → 保留现有内容
    │  └─ editFileInEditor(memoryPath)          → 打开编辑器（$VISUAL > $EDITOR > 默认）
    │
    ▼ onDone('Opened memory file at ...', { display: 'system' })
        → 命令结束，显示系统消息
```

---

## 两个细节值得学

### 1. `'wx'` 文件创建标志

```typescript
await writeFile(memoryPath, '', { encoding: 'utf8', flag: 'wx' })
```

`wx` 是 `exclusive write`：只在文件**不存在**时创建，如果文件已存在则报 `EEXIST`。这保证了创建逻辑不会覆盖用户已有的记忆内容。

相比 `writeFile(path, '')` 直接覆盖，`wx` + 捕获 `EEXIST` 的模式更安全。

### 2. Suspense 预加载优化

```typescript
export const call: LocalJSXCommandCall = async onDone => {
  clearMemoryFileCaches()
  await getMemoryFiles()        // ← 在渲染前预加载
  return <MemoryCommand onDone={onDone} />
}
```

`getMemoryFiles()` 是一个异步函数，如果在 `MemoryFileSelector` 组件渲染时才调用，会触发 React Suspense 的 fallback（显示空白）。

通过在 `call()` 里提前 `await`，数据已经在缓存里，组件渲染时直接同步读取，避免了 fallback 闪烁。注释原文："Suspense handles the unprimed case, but awaiting here avoids a fallback flash on initial open."

---

## 编辑器选择逻辑

```typescript
let editorSource = 'default'
let editorValue = ''
if (process.env.VISUAL) {
  editorSource = '$VISUAL'
  editorValue = process.env.VISUAL
} else if (process.env.EDITOR) {
  editorSource = '$EDITOR'
  editorValue = process.env.EDITOR
}
```

遵循 Unix 惯例：`$VISUAL` > `$EDITOR` > 系统默认编辑器。结果消息会告知用户当前使用了哪个编辑器，以及如何修改。

---

## 依赖关系

**memory 命令依赖**：
- `commands.ts`（`LocalJSXCommandCall` 类型）
- `components/memory/MemoryFileSelector`（文件选择器 UI）
- `utils/claudemd.ts`（`getMemoryFiles`, `clearMemoryFileCaches`）
- `utils/promptEditor.ts`（`editFileInEditor`）
- `ink.js`（`Box`, `Text`, `Link`）

**被依赖**：
- `commands.ts`（命令注册表）
- `/memory` 斜杠命令触发

---

## 值得学的开发范式

### 范式：`LocalJSXCommandCall` 模式——命令也可以是 UI

大多数 CLI 工具的命令是"运行 → 输出文字 → 结束"。但 Claude Code 的命令协议支持"渲染 UI → 用户交互 → onDone() → 结束"，让命令可以是一个完整的交互流程。

`/memory` 的整个 UI（选择对话框、确认、编辑器调用）都封装在一个命令里，对外接口只有两个：`call(onDone)` 和 `onDone(result)`。

**规律**：命令协议里支持返回 JSX，让 CLI 命令也能有对话式 UI，而不必在主应用架构里开洞硬编码每个命令的 UI 逻辑。

---

## 初学者最该带走的一句话

**`/memory` 展示了 `LocalJSXCommandCall` 协议的核心价值：命令可以返回 React 组件而不是字符串，让命令拥有完整的交互式 UI 生命周期——这是 CLI 工具迈向"对话式操作系统"的一步。**
