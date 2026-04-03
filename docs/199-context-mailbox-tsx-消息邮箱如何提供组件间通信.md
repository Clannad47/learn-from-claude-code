# context/mailbox.tsx：消息邮箱如何提供组件间通信

## 1. 这是什么文件

文件路径：

- `restored-src/src/context/mailbox.tsx`
- `restored-src/src/utils/mailbox.js`（底层实现）

## 2. 为什么这个文件值得学

因为它展示了最简单的 Context 模式：

- **Provider**：创建并注入 Mailbox 实例
- **useMailbox**：获取 Mailbox 实例

## 3. 最值得学的几个设计点

### 3.1 Mailbox 是单例的

```ts
const mailbox = useMemo(() => new Mailbox(), [])
```

使用 useMemo 确保整个组件树共享同一个 Mailbox 实例。

### 3.2 Context 是类型安全的

```ts
const MailboxContext = createContext<Mailbox | undefined>(undefined)
```

### 3.3 useMailbox 有错误检查

```ts
export function useMailbox(): Mailbox {
  const mailbox = useContext(MailboxContext)
  if (!mailbox) {
    throw new Error("useMailbox must be used within a MailboxProvider")
  }
  return mailbox
}
```

## 4. 初学者最该带走的一句话

> Mailbox Context 的价值在于它展示了"单例注入 + 类型安全 + 错误检查"的最简 Context 模式。
