# MD → HTML 转换工具

Agent 输出 Markdown，自动转换成美观的 HTML 页面，支持交互式评论。

## 文件结构

```
md-to-html/
├── README.md               # 本文件
├── interactive.html        # 交互式预览器（推荐）
├── viewer.html             # 简化版预览器
├── template.html           # 原版编辑器
├── render.py               # 自动转换脚本（Agent 调用）
├── md2html.py              # MD → HTML 转换核心
├── setup.py                # Windows 文件关联设置
└── examples\
    ├── demo.md             # 基础示例
    ├── interactive_demo.md # 交互示例
    └── *.html              # 生成的 HTML
```

## 核心功能

### 1. 自动转换（Agent 使用）

```bash
# 转换并打开浏览器
python render.py input.md

# 从剪贴板读取
python render.py -c
```

### 2. 交互式评论（用户使用）

**流程：**
```
展开折叠块 → 点击「💬 评论」→ 写评论 → 评论自动保存
    ↓
点击「✅ Commit」
    ↓
生成格式化报告 → 复制到剪贴板
    ↓
用户粘贴给 Agent
    ↓
Agent 根据评论迭代内容
```

**交互式预览器功能：**
- 默认只显示 HTML 预览
- 每个折叠块有「💬 评论」按钮
- 评论保存到 localStorage
- 「✅ Commit」生成反馈报告并复制到剪贴板
- 「🗑️ 清空评论」删除所有评论

### 3. Windows 文件关联

```bash
# 设置双击 .md 文件自动转换并打开
python setup.py
```

## MD 格式约定

Agent 输出的 MD 需要给每个折叠块加 ID：

```markdown
# 报告标题

内容...

<details id="block-001">
<summary>📊 核心指标</summary>

内容...

</details>

<details id="block-002">
<summary>🔍 检测规则</summary>

内容...

</details>
```

## Commit 报告格式

用户点击 Commit 后，生成的报告格式：

```markdown
# 用户反馈报告

## 块：📊 核心指标
评论：这个数据需要更新，加上最近一周的

## 块：📝 示例
评论：需要更多反面示例

---

请根据以上反馈迭代内容。
```

## 场景 2：目录模式

Agent 只输出目录，用户按需展开评论：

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

## Token 节省

- 直接输出 HTML：~500 tokens
- 输出 MD + 脚本转换：~250 tokens + 0 token（本地转换）
- 节省比例：约 **30%-50%**

## 快速开始

1. **试用自动转换：**
   ```bash
   python render.py examples/demo.md
   ```

2. **试用交互式预览：**
   ```bash
   start interactive.html
   ```

3. **试用交互示例：**
   ```bash
   start examples/interactive_demo.html
   ```

## 许可

MIT License