# utils/notebook.ts：Notebook 文件如何读取

## 1. 这是什么文件

文件路径：

- `restored-src/src/utils/notebook.ts`

## 2. 为什么这个文件值得学

因为它展示了 Jupyter Notebook 文件的读取和映射：

- **Notebook 读取**：读取 .ipynb 文件
- **Cell 映射**：将 cell 映射为工具结果
- **格式处理**：处理不同 cell 类型

## 3. 最值得学的几个设计点

### 3.1 Notebook 读取是 JSON 的

.ipynb 是 JSON 格式，直接解析。

### 3.2 Cell 映射是类型感知的

根据 cell 类型（code/markdown）映射为不同结果。

### 3.3 输出是结构化的

返回结构化的 notebook 内容。

## 4. 初学者最该带走的一句话

> Notebook 工具的价值在于它展示了"JSON 解析 + 类型感知映射 + 结构化输出"的 notebook 处理模式。
