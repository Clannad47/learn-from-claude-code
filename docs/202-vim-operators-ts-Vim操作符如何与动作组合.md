# vim/operators.ts：Vim 操作符如何与动作组合

## 1. 这是什么文件

文件路径：

- `restored-src/src/vim/operators.ts`（556 行）

## 2. 为什么这个文件值得学

因为它展示了 Vim 操作符系统的核心：

- **操作符 + 动作 = 操作**：`d` + `w` = 删除单词
- **操作符 + 查找 = 操作**：`d` + `f` + `x` = 删除到 x
- **操作符 + 文本对象 = 操作**：`d` + `i` + `w` = 删除内部单词
- **行操作**：`dd`、`cc`、`yy`

## 3. 最值得学的几个设计点

### 3.1 操作符执行是统一的

```ts
export function executeOperatorMotion(op, motion, count, ctx) {
  const target = resolveMotion(motion, ctx.cursor, count)
  if (target.equals(ctx.cursor)) return
  const range = getOperatorRange(ctx.cursor, target, motion, op, count)
  applyOperator(op, range.from, range.to, ctx, range.linewise)
  ctx.recordChange({ type: 'operator', op, motion, count })
}
```

### 3.2 行操作是特殊的

`executeLineOp` 处理 `dd`、`cc`、`yy` 等行级操作，需要特殊处理换行符和寄存器。

### 3.3 字符操作考虑了 Unicode

```ts
// Advance by graphemes, not code units
let endCursor = ctx.cursor
for (let i = 0; i < count && !endCursor.isAtEnd(); i++) {
  endCursor = endCursor.right()
}
```

### 3.4 操作符有记录变更的能力

```ts
ctx.recordChange({ type: 'operator', op, motion, count })
```

这支持了 dot-repeat 功能。

## 4. 初学者最该带走的一句话

> Vim 操作符的价值在于它展示了"操作符 + 动作/查找/文本对象 = 可组合操作"的设计模式。
