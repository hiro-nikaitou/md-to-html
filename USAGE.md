# MD → HTML 交互式报告工具使用规范

> 本文档面向 Agent，说明如何使用此工具生成可交互的 HTML 报告。

## 工具概述

这是一个 **MD → HTML 交互式网页生成器**。

- **输入**：Agent 输出的 Markdown 文件（带 ID 的折叠块）
- **输出**：带交互功能的 HTML 页面（支持评论、回复、commit）

**Agent 只需要写 MD，不需要写任何代码。**

## 快速开始

### 1. 输出 MD 文件

Agent 将内容保存为 `.md` 文件，格式见下方规范。

### 2. 调用 render.py 转换

```bash
# 转换并打开浏览器（推荐）
python render.py content.md

# 只转换不打开
python render.py content.md -n

# 指定输出文件名
python render.py content.md -o output.html

# 不保存到 archive/ 目录
python render.py content.md --no-archive
```

### 3. 用户交互

用户打开生成的 HTML 后：
1. 展开折叠块查看详情
2. 点击「💬 评论」按钮写评论
3. 点击「💬 回复」按钮回复（支持短回复/长回复）
4. 点击「✅ Commit」生成反馈报告
5. 将报告粘贴给 Agent

## MD 格式规范

### 基本结构

```markdown
# 报告标题

简要说明...

<details id="block-001">
<summary>📊 核心指标</summary>

内容...

</details>

<details id="block-002">
<summary>🔍 检测规则</summary>

内容...

</details>
```

### 必须遵守的规则

1. **每个折叠块必须有唯一 ID**
   - 格式：`id="block-XXX"`（XXX 是三位数字）
   - 示例：`id="block-001"`、`id="block-002"`

2. **使用标准 Markdown 语法**
   - 标题：`#`、`##`、`###`
   - 列表：`-` 或 `1.`
   - 粗体：`**文本**`
   - 代码块：` ```语言 ``` `
   - 表格：`| 列1 | 列2 |`
   - 引用：`> 引用文本`

3. **折叠块使用 HTML 标签**
   - `<details>` 和 `<summary>` 是 HTML 标签，直接写在 MD 中
   - MD 解析器会保留这些标签

### 可选元素

**提示框：**
```markdown
<div class="tip">💡 提示内容</div>
<div class="warning">⚠️ 警告内容</div>
<div class="danger">🚨 危险内容</div>
```

**分隔线：**
```markdown
---
```

## 完整示例

```markdown
# Lightnovelizer 分析报告

## 概览

这是一个轻小说风格检测工具，用于分析文本是否符合轻小说写作规范。

<details id="block-001">
<summary>📊 核心指标</summary>

| 指标 | 数值 | 说明 |
|------|------|------|
| 句子数 | 1,247 | 总计 |
| 平均句长 | 28 字符 | 正常范围 |
| 对话占比 | 45% | 符合轻小说特征 |
| 心理描写 | 12% | 偏低，建议增加 |

</details>

<details id="block-002">
<summary>🔍 检测规则</summary>

- **短句优先**：单句不超过 50 字符
- **对话密集**：每 10 句至少 3 句对话
- **心理穿插**：每 5 句对话穿插 1 句心理描写

</details>

<details id="block-003">
<summary>📝 示例对比</summary>

**正确示例：**
> 她轻轻叹了口气，眼神中带着一丝无奈。

**错误示例：**
> 她深深地叹了一口气，眼神当中透露着一丝无可奈何的情绪。

</details>

## 改进建议

<div class="tip">💡 增加心理描写比例，当前 12% 偏低，建议提升至 15%-20%</div>

<div class="warning">⚠️ 对话标签过于单一，建议增加动作描写</div>

---

*报告生成时间：2026-05-30*
```

## 回复功能

### 回复类型

| 类型 | 显示方式 | 用途 |
|------|----------|------|
| 短回复 | 直接在评论下方显示 | 简单确认、状态更新 |
| 长回复 | 显示链接，点击跳转新报告 | 详细分析、迭代内容 |

### 用户回复流程

1. 点击「💬 回复」按钮
2. 输入回复内容
3. 选择「短回复」或「长回复」
4. 保存

### Agent 回复流程

1. 用户 commit 报告
2. Agent 收到报告，生成新报告
3. Agent 回复原报告：
   - 短回复：直接在评论下方显示
   - 长回复：显示新报告链接

### 回复数据格式

```json
{
  "block-001": {
    "title": "📊 核心指标",
    "comments": [
      {
        "id": "c001",
        "author": "user",
        "content": "这个数据需要更新",
        "timestamp": 1717047600000,
        "replies": [
          {
            "id": "r001",
            "author": "agent",
            "type": "short",
            "content": "已更新，详见下方",
            "link": null,
            "timestamp": 1717047700000
          }
        ]
      }
    ]
  }
}
```

## 用户反馈报告格式

用户点击 Commit 后，生成的报告格式：

```markdown
# 用户反馈报告

## 块：📊 核心指标
用户：这个数据需要更新
  └─ Agent：已更新，详见下方
  └─ Agent（长回复）：详细分析见新报告
    → 报告链接：report_v2.html

## 块：📝 示例对比
用户：需要更多反面示例

---

请根据以上反馈迭代内容。
```

## 目录模式（可选）

Agent 可以只输出目录，用户按需展开评论：

```markdown
# 请选择感兴趣的块

<details id="block-001">
<summary>📊 核心指标</summary>

_点击展开查看详情_

</details>

<details id="block-002">
<summary>🔍 检测规则</summary>

_点击展开查看详情_

</details>
```

用户展开感兴趣的块 → 评论 → commit → Agent 只详细说明该块。

## 报告管理

### 自动归档

每次运行 `render.py` 时，报告会自动保存到 `archive/` 目录：
```
archive/
├── report_20260530_100000.html
├── report_20260530_103000.html
└── ...
```

### 查看所有报告

运行 `index.py` 生成索引页面：
```bash
python index.py
```

这会生成 `index.html`，列出所有报告，点击即可打开。

### 文件结构

```
md-to-html/
├── USAGE.md              # 本文件（使用规范）
├── README.md             # 项目说明
├── render.py             # 核心脚本（调用这个）
├── md2html.py            # MD → HTML 转换器
├── index.py              # 索引页面生成器
├── interactive.html      # 通用 MD 编辑器（可选）
├── setup.py              # Windows 文件关联设置
├── archive/              # 报告归档目录
└── examples/             # 示例文件
```

## 常见问题

### Q: Agent 需要写 JavaScript 或 CSS 吗？

A: 不需要。Agent 只写 MD，render.py 自动添加交互功能。

### Q: 折叠块的 ID 可以自定义吗？

A: 可以，但建议使用 `block-XXX` 格式（如 `block-001`），方便管理。

### Q: 如果没有折叠块怎么办？

A: 可以不写 `<details>`，直接写普通 MD 内容。render.py 会正常处理。

### Q: 如何生成静态 HTML（无交互功能）？

A: 使用 `--static` 参数：`python render.py --static content.md`

### Q: 如何查看所有生成的报告？

A: 运行 `python index.py` 生成索引页面。

## Token 节省

- 直接输出 HTML：~500 tokens
- 输出 MD + 脚本转换：~250 tokens + 0 token（本地转换）
- 节省比例：约 **30%-50%**

---

*最后更新：2026-05-30*