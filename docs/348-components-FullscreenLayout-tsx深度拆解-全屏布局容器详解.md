# components/FullscreenLayout.tsx 深度拆解：全屏布局容器详解

## 1. 这是什么文件

文件路径：

- `restored-src/src/components/FullscreenLayout.tsx`

## 2. 为什么这个文件值得深度拆解

因为它是 REPL 全屏模式下的布局壳层，负责：

- 滚动状态管理
- 未读分隔线管理
- modal 覆盖层
- sticky prompt 头部
- pill UI（新消息提示）
- 底部浮动输入区

## 3. 核心结构拆解

### 3.1 Props 接口

```ts
interface FullscreenLayoutProps {
  scrollable: React.ReactNode
  bottom: React.ReactNode
  overlay?: React.ReactNode
  bottomFloat?: React.ReactNode
  modal?: React.ReactNode
  scrollRef: React.RefObject<HTMLElement>
  dividerYRef: React.RefObject<number>
  hidePill: boolean
  hideSticky: boolean
  newMessageCount: number
  onPillClick: () => void
}
```

### 3.2 布局结构

- 主滚动区（scrollable）
- 底部输入区（bottom）
- 覆盖层（overlay）
- 底部浮动（bottomFloat）
- Modal（modal）

### 3.3 未读分隔线

- dividerYRef：分隔线 Y 坐标
- newMessageCount：新消息数量
- onPillClick：点击 pill 跳转

## 4. 最值得学的几个设计点

### 4.1 布局是组合式的

通过 props 组合不同区域，而不是硬编码。

### 4.2 滚动状态是外部的

滚动状态由外部管理，布局只负责展示。

### 4.3 未读提示是精确的

只统计有可见文本的 assistant turn。

## 5. 初学者最该带走的一句话

> FullscreenLayout.tsx 的价值在于它展示了"组合式布局 + 外部滚动状态 + 精确未读提示"的布局模式。
