# context/voice.tsx：语音上下文如何管理录音状态

## 1. 这是什么文件

文件路径：

- `restored-src/src/context/voice.tsx`

## 2. 为什么这个文件值得学

因为它展示了语音状态管理的标准模式：

- **状态定义**：录音状态、错误、临时转录、音频级别、预热状态
- **Store 模式**：使用自定义 store 而非 React useState
- **Selector 订阅**：通过 selector 订阅状态切片
- **读写分离**：useVoiceState（读）和 useSetVoiceState（写）分开

## 3. 最值得学的几个设计点

### 3.1 状态是结构化的

```ts
type VoiceState = {
  voiceState: 'idle' | 'recording' | 'processing'
  voiceError: string | null
  voiceInterimTranscript: string
  voiceAudioLevels: number[]
  voiceWarmingUp: boolean
}
```

### 3.2 Store 是外部创建的

使用 `createStore(DEFAULT_STATE)` 创建外部 store，而不是 React useState。

### 3.3 订阅是 selector-based 的

```ts
export function useVoiceState(selector) {
  const store = useVoiceStore()
  const get = () => selector(store.getState())
  return useSyncExternalStore(store.subscribe, get, get)
}
```

### 3.4 读写分离

- `useVoiceState(selector)` → 只读，订阅状态
- `useSetVoiceState()` → 只写，返回 setState
- `useGetVoiceState()` → 同步读取，不触发重渲染

## 4. 初学者最该带走的一句话

> 语音上下文的价值在于它展示了"外部 store + selector 订阅 + 读写分离"的标准模式。
