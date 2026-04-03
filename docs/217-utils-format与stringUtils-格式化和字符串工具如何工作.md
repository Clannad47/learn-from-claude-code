# utils/format.ts 与 utils/stringUtils.ts：格式化和字符串工具如何工作

## 1. 这是什么文件

文件路径：

- `restored-src/src/utils/format.ts`
- `restored-src/src/utils/stringUtils.ts`

## 2. 为什么这两个文件值得学

因为它们展示了格式化和字符串处理的基础设施：

- **文件大小格式化**：字节 → 人类可读
- **字符串截断**：带省略号的截断
- **字符串计数**：字符计数
- **全角空格规范化**：CJK 空格处理

## 3. 最值得学的几个设计点

### 3.1 文件大小格式化是分级的

```ts
function formatFileSize(bytes: number): string
// → "1.5 KB", "2.3 MB", "1.0 GB"
```

### 3.2 字符串截断是安全的

考虑 Unicode 字符边界。

### 3.3 全角空格处理是 CJK 感知的

识别并规范化全角空格。

## 4. 初学者最该带走的一句话

> 格式化和字符串工具的价值在于它们展示了"分级格式化 + 安全截断 + CJK 感知"的字符串处理模式。
