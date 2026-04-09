---
name: writing-score
description: "对文章进行质量评分分析 — 100分制，覆盖结构、内容、可读性、格式、示例五个维度"
argument-hint: "[文章文件路径 | 目录路径 | --changed]"
allowed-tools: Read, Glob, Grep, Bash, Task
---

## User Input

```text
$ARGUMENTS
```

---

## Workflow

### Step 1: 加载配置

读取 `.writing-scorer.local.md`（如果存在）。

提取配置项：
```yaml
score_threshold: 75  # 默认及格线
article_type: auto   # auto | tutorial | opinion | news | guide
target_audience: general  # general | technical | beginner
check_plagiarism: true    # 是否检查抄袭
```

---

### Step 2: 解析参数

| 输入 | 行为 |
|------|------|
| (空) | 评分当前目录所有 .md / .txt 文件 |
| 文件路径 | 评分单个文件 |
| 目录路径 | 评分目录下所有 .md / .txt 文件 |
| --changed | 只评分git修改的文件 (`git diff --name-only HEAD`) |

---

### Step 3: 发现文章

**单文件模式**：
```bash
检查文件扩展名：.md, .txt, .markdown
如果不匹配 → "不支持的文件类型，请提供 .md 或 .txt 文件"
```

**目录模式**：
```bash
使用Glob查找：
- **/*.md
- **/*.txt
- **/*.markdown
```

**--changed模式**：
```bash
git diff --name-only HEAD | grep -E '\.(md|txt|markdown)$'
```

如果没有找到文件 → "未找到文章文件"。

---

### Step 4: 评分文章

Dispatch **writing-scorer** agent 对每篇文章进行评分。

传递给agent：
- 文件内容（Read工具读取）
- 文件路径
- 配置选项（如果有）

批量处理：每批最多5个文件，逐个评分。

---

### Step 5: 生成报告

```markdown
# 写作质量评分报告

生成时间: {timestamp}

## 总体概览

┌──────────────────────────────────────┐
│ 文件总数: {N}                         │
│ 平均分数: {avg}/100                   │
│ 等级: {OVERALL_LEVEL}                 │
│ 及格线: {threshold}分                 │
└──────────────────────────────────────┘

等级分布:
- 优秀 (90-100): {N} 篇
- 良好 (80-89): {N} 篇
- 合格 (70-79): {N} 篇
- 较弱 (60-69): {N} 篇
- 需重写 (<60): {N} 篇

---

## 文件详情

{for each file}
### {filename} — {score}/100 ({level})

**类型**: {article_type}
**字数**: {word_count}
**段落数**: {paragraph_count}

**评分细项**:
- 结构: {structure_score}/20
- 内容: {content_score}/30
- 可读性: {readability_score}/20
- 格式: {format_score}/15
- 示例: {example_score}/15

**发布状态**: {READY | RECOMMEND_IMPROVEMENTS | NOT_READY}

---

## 高优先级问题 (Top Issues)

1. [{SEVERITY}] {file}:{line} — {issue} (-{penalty}分)
2. ...

---

## 改进建议汇总

🔴 **需要立即修复** ({count}项):
- ...
(预计可提升 {points}分)

🟠 **高优先级改进** ({count}项):
- ...
(预计可提升 {points}分)

🟡 **中优先级优化** ({count}项):
- ...
(预计可提升 {points}分)

---

## 下一步行动

1. 修复P0问题 → 预计提升至 {target_score}分
2. 添加示例和改进结构 → 预计提升至 {target_score}分
3. 替换模糊词汇 → 预计提升至 {target_score}分

---

## 评分参考

| 分数 | 等级 | 含义 | 发布建议 |
|------|------|------|----------|
| 90-100 | 优秀 | 质量极佳 | ✅ 可直接发布 |
| 80-89 | 良好 | 有小瑕疵 | ✅ 修复小问题后发布 |
| 70-79 | 合格 | 基本可用 | ⚠️ 建议改进后发布 |
| 60-69 | 较弱 | 质量不足 | ❌ 需要重大修订 |
| <60 | 需重写 | 基础问题 | ❌ 重新撰写 |

当前及格线: {threshold}分
```

---

### Step 6: 错误处理

| 错误情况 | 处理 |
|----------|------|
| 文件无法读取 | 跳过并警告："跳过 {path}: 无法读取" |
| 文件为空 | 评分0/100，问题："空文件" |
| 非文本文件 | 跳过并说明："跳过 {path}: 非文本文件" |
| 检测到抄袭 | 评分0/100，标记抄袭警告 |

---

### Step 7: 保存历史（可选）

如果配置了追踪，保存评分历史：

```bash
# 创建历史文件
echo "{timestamp},{filename},{score},{level}" >> .writing-scorer-history.csv
```

使用 `/writing-score:trend` 查看趋势（未来功能）。

---

## Configuration File

创建 `.writing-scorer.local.md` 自定义配置：

```yaml
---
# 写作评分器本地配置

score_threshold: 75           # 及格线 (默认: 70)

# 文章类型（auto = 自动检测）
article_type: auto            # auto | tutorial | opinion | news | guide

# 目标读者
target_audience: general      # general | technical | beginner | expert

# 抄袭检查
check_plagiarism: false       # true | false (需要外部API)

# 模糊词汇上限
vague_word_limit: 20          # 模糊词汇最大扣分（默认: 20）

# 规则覆盖
rule_overrides:
  W21: { penalty: 1 }         # 降低模糊词汇惩罚
  W40: { skip: true }         # 跳过示例检查（适用于纯观点文章）
---
```

---

## Examples

### 示例1: 评分单篇文章

```bash
/writing-score my-article.md
```

输出：
```markdown
# 写作质量评分报告

### my-article.md — 78/100 (ADEQUATE)

**类型**: 技术教程
**字数**: 2,345

**评分细项**:
- 结构: 15/20
- 内容: 22/30
- 可读性: 16/20
- 格式: 12/15
- 示例: 13/15

**发布状态**: RECOMMEND_IMPROVEMENTS

**主要问题**:
1. [MEDIUM] W21 - 模糊词汇 "一些" (第15行) (-2分)
...
```

---

### 示例2: 评分整个目录

```bash
/writing-score ./articles/
```

输出：批量评分报告，包含所有文件概览和汇总。

---

### 示例3: 只评分修改的文件

```bash
/writing-score --changed
```

输出：只显示git修改过的文件的评分。

---

## Integration with Git Hooks

在 `.git/hooks/pre-commit` 添加：

```bash
#!/bin/bash
# 提交前自动检查文章质量

echo "📝 检查文章质量..."

# 获取修改的文章文件
CHANGED_MD=$(git diff --cached --name-only | grep -E '\.(md|txt)$')

if [ -n "$CHANGED_MD" ]; then
  echo "发现修改的文章："
  echo "$CHANGED_MD"

  # 运行写作评分
  /writing-score --changed

  # 检查是否有低于阈值的文件
  # （需要解析输出结果）

  if [ $HAS_LOW_SCORE = true ]; then
    echo "❌ 文章质量低于及格线，请改进后再提交"
    exit 1
  fi

  echo "✅ 文章质量检查通过"
fi
```

---

## Future Enhancements

计划中的功能：

- `/writing-score:trend` - 查看质量趋势
- `/writing-score:fix` - 自动修复机械性问题
- `/writing-score:compare` - 对比两个版本的改进
- `/writing-score:benchmark` - 与同类文章对比
- `/writing-score:plagiarism` - 详细的抄袭检测
