# utils/errors.ts：错误工具如何统一错误处理

## 1. 这是什么文件

文件路径：

- `restored-src/src/utils/errors.ts`

## 2. 为什么这个文件值得学

因为它展示了错误处理的统一模式：

- **错误类型**：定义自定义错误类型
- **错误检查**：检查错误类型
- **错误消息**：格式化错误消息

## 3. 最值得学的几个设计点

### 3.1 错误类型是自定义的

```ts
class AbortError extends Error {}
class ShellError extends Error {}
```

### 3.2 错误检查是类型守卫的

```ts
function isENOENT(error: unknown): boolean
```

### 3.3 错误消息是格式化的

统一的错误消息格式化函数。

## 4. 初学者最该带走的一句话

> 错误工具的价值在于它展示了"自定义类型 + 类型守卫 + 格式化消息"的错误处理模式。
