# constants/ 目录剩余文件：常量系统剩余文件详解

## 1. 这是什么文件

文件路径：

- `restored-src/src/constants/` 目录下剩余文件

## 2. 为什么这个目录值得深度拆解

因为它展示了常量系统的完整实现：

- **prompts.ts**：系统提示汇编
- **xml.ts**：XML 标签词汇表
- **toolLimits.ts**：工具结果预算
- **apiLimits.ts**：API 媒体上限
- **outputStyles/**：输出风格配置
- **product/**：产品配置
- **querySource.ts**：查询来源定义
- **files.ts**：文件相关常量
- **messages.ts**：消息相关常量

## 3. 核心结构拆解

### 3.1 prompts.ts

- 系统提示片段
- 动态边界标记
- 提示组合函数

### 3.2 xml.ts

- 内部标签词汇表
- 标签用途说明
- 标签使用规则

### 3.3 toolLimits.ts

- 单个 tool result 最大字符数
- tool result token 上限
- per-message 聚合 tool results 字符上限
- summary 最大长度

### 3.4 apiLimits.ts

- 图片 base64 最大大小
- 图片 resize 尺寸
- PDF 原始大小、页数和 extraction 阈值
- 单次请求最大媒体数量

### 3.5 outputStyles/

- 风格配置
- 主题定义
- 样式常量

### 3.6 product/

- 产品名称
- 版本信息
- 功能开关

### 3.7 querySource.ts

- 查询来源枚举
- 来源标识
- 来源追踪

## 4. 最值得学的几个设计点

### 4.1 常量是分类的

不同类型的常量放在不同的文件中。

### 4.2 常量是有语义的

不是魔法数字，而是有明确语义的常量。

### 4.3 常量是可追踪的

常量变更可以被追踪。

## 5. 初学者最该带走的一句话

> constants/ 目录的价值在于它展示了"分类管理 + 语义化常量 + 可追踪变更"的常量系统模式。
