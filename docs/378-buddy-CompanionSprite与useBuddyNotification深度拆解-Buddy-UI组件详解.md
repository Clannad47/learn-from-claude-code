# buddy/CompanionSprite.tsx 与 useBuddyNotification.tsx：Buddy UI 组件详解

## 1. 这是什么文件

文件路径：

- `restored-src/src/buddy/CompanionSprite.tsx`
- `restored-src/src/buddy/useBuddyNotification.tsx`

## 2. 为什么这两个文件值得深度拆解

因为它们展示了 Buddy 系统的 UI 层：

- **CompanionSprite**：Buddy 精灵渲染组件
- **useBuddyNotification**：Buddy 通知管理 Hook

## 3. CompanionSprite.tsx 核心结构

### 3.1 精灵渲染

- 帧动画渲染
- 状态驱动动画
- 布局适配

### 3.2 动画时序

- 动作切换
- 过渡效果
- 循环控制

### 3.3 全屏状态

- 全屏模式适配
- 位置调整
- 尺寸缩放

## 4. useBuddyNotification.tsx 核心结构

### 4.1 通知管理

- 通知队列
- 通知显示
- 通知清除

### 4.2 通知样式

- 通知位置
- 通知动画
- 通知样式

### 4.3 通知交互

- 点击处理
- 自动清除
- 手动关闭

## 5. 最值得学的几个设计点

### 5.1 渲染是状态驱动的

根据 Buddy 状态驱动动画。

### 5.2 通知是队列化的

多个通知排队显示。

### 5.3 动画是时序控制的

精确控制动画时序。

## 6. 初学者最该带走的一句话

> Buddy UI 组件的价值在于它们展示了"状态驱动渲染 + 队列化通知 + 时序控制动画"的 UI 模式。
