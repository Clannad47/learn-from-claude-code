# SkillTool：技能工具如何动态加载和执行技能

## 1. 这是什么文件

文件路径：

- `restored-src/src/tools/SkillTool/SkillTool.ts`
- `restored-src/src/tools/SkillTool/prompt.ts`
- `restored-src/src/tools/SkillTool/UI.tsx`
- `restored-src/src/tools/SkillTool/constants.ts`

## 2. 为什么这个文件值得学

因为它展示了技能系统的运行时入口：

- **技能加载**：按需加载技能定义
- **技能执行**：执行技能指令
- **技能发现**：动态发现可用技能

## 3. SkillTool 在做什么

### 输入

- 技能名称
- 技能参数

### 处理

1. 查找技能定义
2. 验证参数
3. 执行技能指令
4. 返回结果

### 输出

- 执行结果
- 技能状态

## 4. 最值得学的几个设计点

### 4.1 技能是动态加载的

不是启动时全部加载，而是需要时才加载。

### 4.2 技能有独立的 prompt

每个技能可以有自己的 prompt 指令。

### 4.3 技能执行是隔离的

每个技能执行在独立的上下文中。

## 5. 初学者最该带走的一句话

> SkillTool 的价值在于它把"技能定义"和"技能执行"桥接成一个动态加载、隔离执行的运行时入口。
