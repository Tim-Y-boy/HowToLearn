---
name: technical-tutorial-writing
description: Use when creating learning/tutorial documents, knowledge guides, or educational MD files. Triggers on requests like "write a tutorial", "create a guide", "整理一份教程", "出一份xxx文档".
---

# Technical Tutorial Writing Skill

A structured method for producing high-quality technical learning documents that are beginner-friendly, practical, and consistent.

## Overview

Write tutorials that a complete beginner can follow. Every document follows the same structure: **one-sentence hook → concepts → code → scenarios → reference table**.

## Document Structure (Required)

Every tutorial MUST follow this section order:

```
一、XXX 是什么              ← 一句话说明 + 生活类比 + **痛点场景与诞生背景** + 现实应用
二、安装与环境               ← 安装命令 + 验证方法
三、核心概念                 ← 用表格和ASCII图解释
四、基础操作/入门             ← 可运行的代码示例
五、进阶用法                 ← 更复杂的代码示例
六、完整实战案例              ← 从0到1的端到端示例
七、常见场景速查              ← 场景→方案对照表
八、工具/方案选型             ← 对比表格 + 决策指引
九、注意事项/常见问题         ← 踩坑和解决方案
十、学习资源/扩展阅读（可选）  ← 链接和路线建议
```

Adjust section count to topic needs. Keep numbering sequential.

## Writing Rules

### 1. Open With a One-Sentence Explanation

```markdown
## 一、XXX 是什么

XXX 是一个 **简洁说明** —— 一句话概括它解决什么问题。
```

Always before any technical detail. A reader who knows nothing should understand what this thing IS after reading one line.

### 2. Tell the Origin Story — What Pain Drove the Creation

Every technology was created to solve a specific, concrete problem. Open the "是什么" section with a vivid origin story:

```markdown
### 这个技术是怎么来的 —— 痛点与诞生背景

**2003 年，JPMorgan（摩根大通）的交易大厅。**
他们有一个问题：每天有成千上万笔交易……（具体场景描述）
**痛点在哪儿？**（列出具体的痛苦，不是抽象概念）
**所以 XXX 解决的核心痛点是：**（一句话总结）
```

Requirements for the origin story:
- Use a **specific company, year, team** (not "某公司" — give it a name, even if reconstructed from public knowledge)
- Describe the **concrete scenario before** the technology existed (what people had to endure)
- List pain points as **observable symptoms** (systems crashing, money lost, weeks of waiting), not abstract problems
- End with one sentence: **"所以 XXX 解决的核心痛点是：..."**

Every technology has an origin story. Tell it. Readers remember stories — they forget feature lists.

### 3. Use Life Analogies for Every Abstract Concept

```markdown
| 框架 | 类比 | 特点 |
|------|------|------|
| Flask | 自行车 | 轻量灵活，自己选配件 |
| FastAPI | 电动车 | 又快又现代 |
| Django | 汽车 | 全配齐全，开箱即用 |
```

Every comparison table should include a relatable analogy column. Abstract concepts MUST have a concrete comparison before the technical explanation.

### 4. Draw ASCII Diagrams for Architecture and Flow

```markdown
```
用户请求 → 框架接收 → 处理逻辑 → 返回结果
```
```

Use ASCII for:
- Architecture diagrams (boxes + arrows)
- Data flow (step-by-step pipeline)
- Comparison layouts (side by side)

NOT for: reference data (use tables), code (use code blocks).

### 5. Show Before/After or Bad/Good Comparisons

```markdown
❌ 低效做法：
  一次引用 20 个文件 → "帮我重构整个项目"

✅ 高效做法：
  先引用核心文件 → "分析一下项目结构"
  然后分步骤 → "先重构 models.py"
```

Every tip should contrast wrong vs right approach. Readers learn more from mistakes than perfect examples.

### 6. Make Every Code Example Runnable

Requirements for code blocks:
- Include import statements
- Include pip install command if non-standard library
- Include comments for WHY (not WHAT)
- Use realistic data (not "foo bar baz")
- Show expected output after the code

```markdown
```python
import pandas as pd  # pip install pandas

df = pd.read_csv("data.csv")
print(df.shape)  # 输出: (1000, 5)
```
```

### 7. Include a Decision Flowchart for "Which One to Pick"

Every document that compares options MUST include a decision guide:

```markdown
你要做什么？
├── 场景A → 推荐方案X
├── 场景B → 推荐方案Y
└── 场景C → 推荐方案Z
```

Never list options without telling the reader which to choose.

### 8. End With a Quick-Reference Table

Every document should have a lookup table readers can scan in 10 seconds:

```markdown
| 操作 | 命令 | 说明 |
|------|------|------|
| 启动 | `docker compose up -d` | 后台启动 |
| 查看日志 | `docker compose logs -f` | 实时追踪 |
```

### 9. Include a "Complete Real-World Example" Section

At least one end-to-end example that:
- Starts from raw data / empty project
- Goes through every step
- Produces a working result
- Shows expected output at each stage

This is the most valuable section. Prioritize making it work.

### 10. Tie to the User's Project When Possible

If the user has an active project, reference it:

```markdown
### 你的项目为什么选了 FastAPI

你的 UDS_ASSISTANT 项目就是用 FastAPI 写的：
```dockerfile
CMD ["uvicorn", "src.uds_agent.api:app", ...]
```

This makes abstract knowledge concrete and immediately useful.

### 11. Use Chinese for Chinese-Speaking Users

Default to Chinese when the user communicates in Chinese:
- Section headers: `## 一、基础概念`
- Table headers: `| 对比项 | 说明 |`
- Comments: `# 安装依赖`
- Keep technical terms in English: Docker, FastAPI, PyTorch

## Formatting Standards

| Element | Format |
|---------|--------|
| Section headers | `## 一、中文名称` (Chinese numeral + title) |
| Sub-sections | `### 1.1 中文名称` (arabic numeral) |
| Key terms | **bold** on first mention |
| Warnings | `> ⚠️ 危险命令：xxx` |
| Tips | `> 简单记忆：一句话总结` |
| Code blocks | Specify language: ` ```python ` |
| File references | Markdown link: `[filename](path)` |

## Quality Checklist

Before delivering a tutorial, verify:

- [ ] Opens with one-sentence explanation + pain-point origin story (specific company/year/scenario) + life analogy
- [ ] Has at least 2 comparison tables
- [ ] Has at least 1 ASCII diagram
- [ ] Has at least 1 runnable code example with output
- [ ] Has a complete real-world example section
- [ ] Has a quick-reference / speed-lookup table
- [ ] Has a "how to choose" decision guide (if comparing options)
- [ ] Has a common mistakes / FAQ section
- [ ] Uses consistent formatting throughout
- [ ] A complete beginner could follow it without asking questions

## Anti-Patterns (Avoid These)

| Anti-Pattern | Why Bad | Instead |
|-------------|---------|---------|
| Wall of text without visual breaks | Readers scan, they don't read | Use tables, diagrams, code blocks every 10-15 lines |
| No analogy for abstract concepts | Beginners can't anchor | Always compare to something familiar |
| Jumping straight to features without origin story | Reader doesn't know WHY this exists | Tell the pain point: "2003年某公司遇到了X问题，所以造了Y" |
| "Simple" examples with foo/bar | Not relatable | Use realistic domain data (cars, users, products) |
| Only showing final result | How did you get there? | Show step-by-step with intermediate outputs |
| Listing options without recommending | Reader is more confused | Always include a decision flowchart |
| No comparison to what reader already knows | No mental bridge | "与 Windows 对比" / "类似 XXX" |
| Code without comments | Reader doesn't know why | Comment the WHY not the WHAT |
| Skipping installation steps | Reader stuck at step 0 | Always include install + verify commands |
