# query.ts 深度拆解：单轮查询循环详解

## 1. 这是什么文件

文件路径：

- `restored-src/src/query.ts`

## 2. 为什么这个文件值得深度拆解

因为它是整个查询系统的执行引擎，负责：

- 消息流处理
- 自动压缩
- 工具执行
- 停止钩子
- 最大输出 token 恢复
- 查询循环状态推进

## 3. 核心函数拆解

### 3.1 query()

外层包装函数：

- 创建 consumedCommandUuids 数组
- 调用 queryLoop()
- 标记命令为完成

### 3.2 queryLoop()

核心查询循环：

- 建立循环状态
- 准备上下文
- 消息预处理
- 构造系统提示
- 进入模型流式循环
- 处理流式 fallback
- 工具使用和 follow-up 控制
- 各种恢复与限制机制

## 4. 查询循环状态拆解

### 4.1 状态对象

```ts
const state = {
  messages,
  toolUseContext,
  autoCompactTracking,
  maxOutputTokensRecoveryCount,
  pendingToolUseSummary,
  turnCount,
  transition
}
```

### 4.2 状态推进

每次循环迭代推进状态：

- skill discovery prefetch
- stream_request_start
- queryTracking 初始化
- 消息预处理
- 模型调用
- 工具执行
- 状态更新

## 5. 最值得学的几个设计点

### 5.1 循环是生成器的

使用 generator 函数实现可暂停的循环。

### 5.2 状态是集中的

所有循环状态集中在一个对象中。

### 5.3 恢复路径是内建的

各种恢复路径内建在循环中。

### 5.4 工具执行是编排的

工具执行经过编排层。

## 6. 初学者最该带走的一句话

> query.ts 的价值在于它展示了"生成器循环 + 集中状态 + 内建恢复 + 编排执行"的查询循环模式。
