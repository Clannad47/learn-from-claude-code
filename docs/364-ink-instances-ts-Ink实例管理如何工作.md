# ink/instances.ts：Ink 实例管理如何工作

## 1. 这是什么文件

文件路径：

- `restored-src/src/ink/instances.ts`

## 2. 为什么这个文件值得深度拆解

因为它管理 Ink 渲染实例：

- **实例创建**：创建新的 Ink 实例
- **实例查找**：查找现有实例
- **实例清理**：清理不需要的实例
- **stdout 关联**：关联到标准输出

## 3. 核心结构拆解

### 3.1 实例管理

```ts
const instances = new Map<Writable, Ink>()

function getOrCreateInstance(stdout: Writable): Ink {
  if (instances.has(stdout)) {
    return instances.get(stdout)!
  }
  const instance = createInkInstance(stdout)
  instances.set(stdout, instance)
  return instance
}
```

### 3.2 实例清理

- 输出关闭时清理
- 进程退出时清理
- 手动清理

### 3.3 stdout 关联

- stdout 关联
- stderr 关联
- 自定义 Writable 关联

## 4. 最值得学的几个设计点

### 4.1 实例是单例的

每个 stdout 对应一个 Ink 实例。

### 4.2 清理是自动的

输出关闭时自动清理实例。

### 4.3 关联是灵活的

支持多种输出流关联。

## 5. 初学者最该带走的一句话

> instances.ts 的价值在于它展示了"单例实例管理 + 自动清理 + 灵活关联"的实例模式。
