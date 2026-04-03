# utils/effort.ts 与 utils/timeouts.ts：effort 和超时如何配置

## 1. 这是什么文件

文件路径：

- `restored-src/src/utils/effort.ts`
- `restored-src/src/utils/timeouts.ts`

## 2. 为什么这两个文件值得学

因为它们展示了系统配置的两个重要方面：

- **Effort 值**：控制模型推理深度
- **超时配置**：控制各种操作的超时时间

## 3. 最值得学的几个设计点

### 3.1 Effort 值是枚举的

```ts
type Effort = 'low' | 'medium' | 'high'
```

### 3.2 超时配置是分层的

- 默认超时
- 最大超时
- 按操作类型区分

### 3.3 配置是集中管理的

不是散在各个文件里，而是集中在 utils 中。

## 4. 初学者最该带走的一句话

> Effort 和超时配置的价值在于它们展示了"枚举值 + 分层配置 + 集中管理"的配置模式。
