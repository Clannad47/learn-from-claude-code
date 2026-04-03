# hooks/useVoiceIntegration.tsx：语音集成如何桥接语音系统和输入框

## 1. 这是什么文件

文件路径：

- `restored-src/src/hooks/useVoiceIntegration.tsx`（677 行）

## 2. 为什么这个文件值得学

因为它展示了语音系统与输入框之间的复杂桥接：

- **按键检测**：长按空格/特定键激活语音
- **临时转录插入**：语音识别结果实时插入输入框
- **锚点管理**：记录语音开始时的光标位置
- **间隙处理**：在语音光标位置插入空格
- **用户编辑保护**：检测用户手动编辑，避免覆盖
- **自动重复检测**：区分长按和快速打字

## 3. 最值得学的几个设计点

### 3.1 长按检测有阈值

```ts
const RAPID_KEY_GAP_MS = 120
const HOLD_THRESHOLD = 5
const WARMUP_THRESHOLD = 2
```

需要连续 5 次快速按键才算长按，2 次开始显示预热反馈。

### 3.2 临时转录插入是锚点式的

```ts
const voicePrefixRef = useRef<string | null>(null)
const voiceSuffixRef = useRef<string>('')
```

记录语音开始时的前后文本，转录结果插入中间。

### 3.3 用户编辑保护

```ts
const lastSetInputRef = useRef<string | null>(null)
```

如果用户手动编辑了输入框，语音转录不会覆盖。

### 3.4 键盘事件匹配是精确的

```ts
function matchesKeyboardEvent(e: KeyboardEvent, target: ParsedKeystroke): boolean
```

处理了空格、回车、修饰键等特殊情况。

## 4. 初学者最该带走的一句话

> useVoiceIntegration 的价值在于它展示了"长按检测 + 锚点插入 + 用户编辑保护 + 间隙处理"的复杂桥接模式。
