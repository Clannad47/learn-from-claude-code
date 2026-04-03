# utils/uuid.ts 与 utils/sleep.ts：基础工具如何工作

## 1. 这是什么文件

文件路径：

- `restored-src/src/utils/uuid.ts`
- `restored-src/src/utils/sleep.ts`

## 2. 为什么这两个文件值得学

因为它们展示了最基础的工具函数：

- **UUID 生成**：生成唯一 ID
- **Sleep**：异步等待

## 3. 最值得学的几个设计点

### 3.1 UUID 生成是封装的

不是直接调用 `crypto.randomUUID()`，而是有统一的封装。

### 3.2 Sleep 是 Promise-based 的

```ts
function sleep(ms: number): Promise<void>
```

### 3.3 工具函数是纯的

没有副作用，输入决定输出。

## 4. 初学者最该带走的一句话

> 基础工具的价值在于它们展示了"封装 + Promise-based + 纯函数"的基础工具模式。
