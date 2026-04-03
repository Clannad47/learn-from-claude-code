# `MEMORY_FRONTMATTER_EXAMPLE`：为什么连示例模板都值得代码化

## 1. 我们现在看的是哪里

文件路径：

- `restored-src/src/memdir/memoryTypes.ts`

当前聚焦的是文件尾部的：

- `MEMORY_FRONTMATTER_EXAMPLE`

## 2. 为什么我专门把它拎出来

因为这不只是一个“展示用字符串数组”。  
它其实是 memory system 的写入协议样板。

它明确规定了 memory 文件应该长成：

- `name`
- `description`
- `type`
- 正文结构提示

## 3. 为什么这种东西值得放在代码里

如果这种模板只存在于文档里，就容易：

- 和真实 prompt 规则脱节
- 多处复制后不一致

放进代码里以后，它就能直接被：

- prompt 构造逻辑
- 文档输出逻辑
- 其他 memory 引导逻辑

复用。

这是一种很典型的“把规范做成可复用常量”的思路。

## 4. 初学者最该带走的一句话

> 当一段模板已经是系统协议的一部分时，把它代码化，往往比只写进文档更可靠。
