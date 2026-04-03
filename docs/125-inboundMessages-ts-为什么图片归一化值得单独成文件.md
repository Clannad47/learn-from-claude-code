# `inboundMessages.ts`：为什么图片归一化值得单独成文件

## 1. 这是什么文件

文件路径：

- `restored-src/src/bridge/inboundMessages.ts`

这是一个非常小的文件，但它很有代表性。

一句话：

> 它专门负责把 bridge 入站用户消息提取成系统可消费的字段，并修正图片 block 的格式差异。

## 2. 它在解决什么问题

bridge 来的入站消息不是永远干净一致的。  
尤其是图片 block，可能出现：

- `mediaType`（camelCase）
- `media_type`（snake_case）
- 甚至字段缺失

如果不在这里做归一化，后面整个 session 都可能被一个坏 block 污染。

## 3. 最值得学的点

### `extractInboundMessageFields(...)`

它负责：

- 只接受 user message
- 过滤空内容
- 提取 uuid
- 对数组内容调用 `normalizeImageBlocks(...)`

### `normalizeImageBlocks(...)`

它采用了非常好的策略：

- 先 fast-path 扫描
- 如果没问题，直接返回原数组引用
- 只有发现 malformed image block 时才新建映射结果

这说明作者既考虑了正确性，也考虑了零开销 happy path。

## 4. 初学者最该带走的一句话

> 外部输入归一化最好在边界层一次做干净，而不是把兼容逻辑散到后续所有处理流程里。
