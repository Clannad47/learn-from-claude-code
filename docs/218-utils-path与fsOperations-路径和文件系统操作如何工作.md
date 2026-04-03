# utils/path.ts 与 utils/fsOperations.ts：路径和文件系统操作如何工作

## 1. 这是什么文件

文件路径：

- `restored-src/src/utils/path.ts`
- `restored-src/src/utils/fsOperations.ts`

## 2. 为什么这两个文件值得学

因为它们展示了路径和文件系统操作的基础设施：

- **路径展开**：展开 `~` 等路径
- **路径规范化**：规范化路径格式
- **文件系统抽象**：跨平台文件系统操作

## 3. 最值得学的几个设计点

### 3.1 路径展开是统一的

```ts
function expandPath(path: string): string
// → ~/foo → /Users/bar/foo
```

### 3.2 文件系统操作是抽象的

通过 `getFsImplementation()` 获取跨平台的文件系统实现。

### 3.3 路径处理是安全的

考虑 Windows 和 Unix 的路径差异。

## 4. 初学者最该带走的一句话

> 路径和文件系统工具的价值在于它们展示了"统一展开 + 跨平台抽象 + 安全处理"的路径管理模式。
