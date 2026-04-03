# `toolLimits.ts` 与 `apiLimits.ts`：预算常量不是魔法数字

## 1. 为什么把这两个文件放一起看

文件路径：

- `restored-src/src/constants/toolLimits.ts`
- `restored-src/src/constants/apiLimits.ts`

它们都在定义“系统预算”。

一句话：

> 这些常量不是随便挑的数字，而是在把上下文预算、媒体大小、PDF 页数、工具结果体积这些硬约束显式化。

## 2. `toolLimits.ts` 在约束什么

例如：

- 单个 tool result 最大字符数
- tool result token 上限
- per-message 聚合 tool results 字符上限
- summary 最大长度

这说明工具系统非常清楚：

- 单工具不能无限吐内容
- 并发工具聚合后也不能无限膨胀

## 3. `apiLimits.ts` 在约束什么

例如：

- 图片 base64 最大大小
- 图片 resize 尺寸
- PDF 原始大小、页数和 extraction 阈值
- 单次请求最大媒体数量

这说明媒体处理层不是“出了错再说”，而是提前按服务端硬限制设计。

## 4. 初学者最该带走的一句话

> 真正成熟的系统会把预算和上限显式常量化，因为这些约束本身就是设计的一部分，而不是偶然报错后的补丁。
