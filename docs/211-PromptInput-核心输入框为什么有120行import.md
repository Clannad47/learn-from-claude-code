# 211 · PromptInput：核心输入框为什么有 120 行 import

## 文件路径

```
D:\code\claude-code-sourcemap-main\restored-src\src\components\PromptInput\
  PromptInput.tsx               — 主组件（核心交互层）
  PromptInputFooter.tsx         — 底部状态栏
  PromptInputFooterLeftSide.tsx — 底部左侧（模型/权限模式）
  PromptInputFooterSuggestions.tsx — 建议项列表
  PromptInputModeIndicator.tsx  — 模式指示器（vim/paste等）
  PromptInputQueuedCommands.tsx — 排队命令展示
  PromptInputStashNotice.tsx    — 暂存提示
  HistorySearchInput.tsx        — 历史搜索输入
  Notifications.tsx             — 通知消息
  ShimmeredInput.tsx            — 模糊推测输入
  inputModes.ts                 — 输入模式（normal/paste/bash等）
  inputPaste.ts                 — 粘贴处理
  utils.ts                      — 辅助函数
  useMaybeTruncateInput.ts      — 超长输入截断 hook
  usePromptInputPlaceholder.ts  — 动态 placeholder
  useShowFastIconHint.ts        — Fast 图标提示
  useSwarmBanner.ts             — Swarm 横幅
```

## 一句话定位

PromptInput 是整个 Claude Code 终端 UI 的核心交互入口——它不只是一个文本框，而是一个包含 vim 模式、历史搜索、粘贴处理、slash 命令建议、队列命令管理、权限模式切换等数十个交互功能的超级输入区域。

---

## 为什么有 120 行 import？

PromptInput 的 Props 类型（共 35+ 个属性）揭示了它的真实角色：

```typescript
type Props = {
  // 状态输入
  input: string
  onInputChange: (value: string) => void
  mode: PromptInputMode            // normal | vim | paste | bash-mode 等
  vimMode: VimMode                 // vim 的内部状态
  messages: Message[]              // 整个对话历史（用于历史搜索）

  // 提交
  onSubmit: (input, helpers, speculationAccept?, options?) => Promise<void>
  onAgentSubmit?: (input, task, helpers) => Promise<void>

  // 权限与工具
  toolPermissionContext: ToolPermissionContext
  setToolPermissionContext: (ctx) => void

  // 暂存（stash）
  stashedPrompt: { text, cursorOffset, pastedContents } | undefined
  setStashedPrompt: (value) => void

  // 粘贴内容（图片/代码片段引用）
  pastedContents: Record<number, PastedContent>
  setPastedContents: React.Dispatch<...>

  // 对话 UI
  onShowMessageSelector: () => void
  onMessageActionsEnter?: () => void    // Shift+↑ 进入消息游标

  // 外部引用（命令式 API）
  insertTextRef?: React.MutableRefObject<{
    insert: (text: string) => void
    setInputWithCursor: (value: string, cursor: number) => void
    cursorOffset: number
  } | null>

  // 语音
  voiceInterimRange?: { start: number; end: number } | null
  // ... 更多
}
```

每一个属性背后都是一个独立的功能模块。PromptInput 是它们的**编排层**，而不是实现层。

---

## 核心子系统

### 1. 双输入控件（TextInput vs VimTextInput）

```typescript
// 根据 isVimModeEnabled() 切换底层控件
{isVimModeEnabled() ? (
  <VimTextInput ... />
) : (
  <TextInput ... />
)}
```

vim 模式下整套输入逻辑由 `VimTextInput` 接管，包括 normal/insert/visual 模式切换、motions 动作等。

### 2. 历史搜索（Ctrl+R）

```typescript
const { isSearchingHistory, setIsSearchingHistory } = props
// 触发 HistorySearchDialog
{isSearchingHistory && (
  <HistorySearchDialog onSelect={selectFromHistory} />
)}
```

历史搜索是独立的覆盖层（dialog），不干扰底层文本框状态。

### 3. Slash 命令 / @ 引用建议

```typescript
// 检测当前光标位置的 slash 命令位置
const slashPositions = findSlashCommandPositions(inputValue)
// 检测 @ 引用位置（Slack 频道、文件路径等）
const slackChannelPositions = findSlackChannelPositions(inputValue)
```

建议弹窗通过 `PromptInputFooterSuggestions` 渲染，不遮挡输入区。

### 4. 粘贴处理（图片/文件）

```typescript
// 图片粘贴（Ctrl+V）
const clipboard = await getImageFromClipboard()
if (clipboard) {
  const ref = await cacheImagePath(storeImage(clipboard))
  // 在文本里插入 @image_ref 引用，而不是嵌入原始 base64
  insert(formatImageRef(ref))
}
```

图片不嵌入文本，而是存为引用 ID，在提交时再展开。这控制了输入框的视觉大小，同时保留完整图片供后续处理。

### 5. 推测输入（Speculation）

```typescript
type ActiveSpeculationState = ...
// 当用户输入与推测匹配时，显示"幽灵文字"（ShimmeredInput）
// 按 Tab 可直接接受推测
const onSpeculationAccept = (state, timeSavedMs) => {
  onSubmit(input, helpers, { state, speculationSessionTimeSavedMs: timeSavedMs, setAppState })
}
```

### 6. 队列命令（Queued Commands）

```typescript
// 当有命令排队等待执行时，底部显示队列预览
<PromptInputQueuedCommands ... />
```

用户在 Claude 处理期间可以继续输入，这些输入排队等待。

### 7. 权限模式切换（Shift+Tab）

```typescript
// Shift+Tab 循环切换权限模式：ask → auto → plan → ...
const onShiftTab = () => cyclePermissionMode(toolPermissionContext, setToolPermissionContext)
```

---

## 暂存（Stash）机制

当前输入可以被"暂存"（stash），腾出输入框处理其他事情，完成后再恢复：

```typescript
type StashedPrompt = {
  text: string
  cursorOffset: number
  pastedContents: Record<number, PastedContent>
}
```

这在用户需要回答 Claude 的权限提示、而又不想丢失当前正在写的 prompt 时非常有用。

---

## 布局约束

```typescript
// 底部输入区最高占 50% 屏幕高度
// 预留底部空间（底栏 + 边框 + 状态行）
const PROMPT_FOOTER_LINES = 5
const MIN_INPUT_VIEWPORT_LINES = 3
```

这两个常量确保即使输入框内容很多，对话历史区域也至少有最小可视高度。

---

## 依赖关系

**PromptInput 依赖**（主要）：
- `TextInput` / `VimTextInput`（底层输入控件）
- `useArrowKeyHistory`（↑↓ 历史导航）
- `useInputBuffer`（多行输入缓冲）
- `useTypeahead`（类型提示）
- `keybindings/useKeybinding`（快捷键系统）
- `state/AppState`（全局状态读写）
- `utils/processUserInput`（提交前处理）
- `services/PromptSuggestion/speculation`（推测引擎）

**被依赖**：
- `screens/REPL.tsx`（REPL 屏幕的核心部分）
- `FullscreenLayout.tsx`（全屏布局里的输入区）

---

## 值得学的开发范式

### 范式：命令式 ref API 与声明式 props 的并存

```typescript
insertTextRef?: React.MutableRefObject<{
  insert: (text: string) => void
  setInputWithCursor: (value: string, cursor: number) => void
  cursorOffset: number
} | null>
```

PromptInput 既暴露了声明式接口（props 控制 input/mode），也通过 ref 暴露了命令式接口（`insert(text)`）。这是因为某些场景（语音输入向光标位置插入文字、快捷键向已有文本追加）更适合命令式调用，而不是每次都通过状态更新间接触发。**React 里不是所有事情都适合声明式——知道何时用 ref 是成熟度的体现。**

---

## 初学者最该带走的一句话

**PromptInput 的 120 行 import 揭示了一个设计决策：把"输入框"当作整个 CLI 交互层的编排中枢，而不是一个简单 UI 组件——这种集中编排使 REPL 屏幕层（REPL.tsx）保持简洁，代价是 PromptInput 自身成为复杂度汇集点。**
