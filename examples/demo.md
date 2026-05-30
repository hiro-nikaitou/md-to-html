# MD → HTML 转换示例

这是一个示例 Markdown 文件，展示所有支持的语法。

## 基础文本

普通段落文本，支持**加粗**和*斜体*，以及`行内代码`。

## 列表

### 无序列表

- 第一项
- 第二项
  - 子项目 A
  - 子项目 B
- 第三项

### 有序列表

1. 步骤一
2. 步骤二
3. 步骤三

## 代码块

```python
def hello():
    """这是一个 Python 函数"""
    print("Hello, World!")
    return True
```

```javascript
function greet(name) {
    return `Hello, ${name}!`;
}
```

## 引用

> 这是一段引用文字。
> 可以跨多行。
>
> 还可以有空行。

## 表格

| 功能 | 状态 | 说明 |
|------|------|------|
| 标题 | ✅ | 支持 h1-h6 |
| 列表 | ✅ | 有序/无序 |
| 代码块 | ✅ | 支持语言高亮标记 |
| 表格 | ✅ | 基础表格 |
| 折叠块 | ✅ | 使用 HTML 标签 |

## 折叠块

<details>
<summary>点击展开详情</summary>

这里是折叠的内容。

- 支持列表
- 支持**加粗**
- 支持`代码`

```python
# 代码块也能折叠
print("折叠块内的代码")
```

</details>

<details>
<summary>另一个折叠块</summary>

更多内容...

</details>

## 分隔线

---

## 提示框

<div class="tip">💡 这是一个提示框，用于展示有用的信息。</div>

<div class="warning">⚠️ 这是一个警告框，用于提醒注意事项。</div>

<div class="danger">🚨 这是一个危险框，用于警告潜在风险。</div>

## 链接

访问 [GitHub](https://github.com) 获取更多信息。

## 完整示例

下面是一个完整的折叠块示例，包含多种元素：

<details>
<summary>📊 详细数据分析</summary>

### 数据概览

| 指标 | 数值 | 变化 |
|------|------|------|
| 访问量 | 12,345 | +15% |
| 转化率 | 3.2% | +0.5% |
| 收入 | ¥45,678 | +22% |

### 代码分析

```python
# 数据处理脚本
import pandas as pd

data = pd.read_csv('analytics.csv')
summary = data.groupby('category').agg({
    'visits': 'sum',
    'conversion': 'mean'
})
print(summary)
```

### 关键发现

1. **访问量增长显著**：主要来自移动端
2. **转化率提升**：新 UI 设计效果明显
3. **收入增长**：季节性因素 + 营销活动

> 💡 建议：继续优化移动端体验，预计下月转化率可突破 4%

</details>

---

*文档结束*