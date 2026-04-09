# Writing Scorer - 写作质量评分系统

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Claude Code](https://img.shields.io/badge/Claude_Code-Plugin-blue.svg)](https://claude.ai/claude-code)

基于 [NLPM](https://github.com/xiaolai/nlpm-for-claude) 设计理念构建的中文写作质量评分系统。

100分制评分，覆盖结构、内容、可读性、格式、示例五个维度，43条评分规则。

## ✨ 特性

- 🎯 **100分制评分** - 确定性惩罚原则，公平透明
- 📊 **5个评分维度** - 结构、内容、可读性、格式、示例
- 📋 **43条评分规则** - 覆盖写作质量的各个方面
- 🔍 **模糊词汇检测** - 自动识别并建议替换模糊表达
- 📈 **改进建议** - 按优先级提供具体改进方法
- 🚀 **批量处理** - 支持单文件、目录、git变更评分
- 🔧 **可配置** - 支持自定义评分规则和阈值

## 📦 安装

### 方法1: 克隆仓库

```bash
cd ~/.claude
git clone https://github.com/hongxiaojun/writing-score.git

# 创建符号链接
ln -s ~/.claude/writing-score/writing-scorer-rubric.md ~/.claude/skills/writing-scorer/
ln -s ~/.claude/writing-score/writing-scorer-agent.md ~/.claude/agents/
ln -s ~/.claude/writing-score/writing-scorer-command.md ~/.claude/commands/
```

### 方法2: 手动安装

```bash
# 创建目录
cd ~/.claude
mkdir -p skills/writing-scorer agents commands

# 复制文件
cp writing-score/writing-scorer-rubric.md skills/writing-scorer/
cp writing-score/writing-scorer-agent.md agents/writing-scorer.md
cp writing-score/writing-scorer-command.md commands/writing-score.md

# 创建配置
cat > writing-scorer.local.md << 'EOF'
---
score_threshold: 75
article_type: auto
target_audience: general
check_plagiarism: false
vague_word_limit: 20
---
EOF
```

## 🚀 使用

### 评分单篇文章

```bash
/writing-score ~/my-article.md
```

### 评分整个目录

```bash
/writing-score ~/articles/
```

### 只评分修改的文件

```bash
/writing-score --changed
```

## 📊 评分维度

| 维度 | 分值 | 检查内容 |
|------|------|----------|
| 结构完整性 | 20分 | 标题、段落、逻辑、开头结尾 |
| 内容质量 | 30分 | 观点、论证、价值、原创性、准确性 |
| 可读性 | 20分 | 句长、模糊词汇、冗余、流畅度 |
| 格式规范 | 15分 | Markdown、列表、代码块、强调 |
| 示例与实践 | 15分 | 示例存在、质量、可操作性 |

### 评分等级

| 分数 | 等级 | 发布建议 |
|------|------|----------|
| 90-100 | 优秀 | ✅ 可直接发布 |
| 80-89 | 良好 | ✅ 修复小问题后发布 |
| 70-79 | 合格 | ⚠️ 建议改进后发布 |
| 60-69 | 较弱 | ❌ 需要重大修订 |
| <60 | 重写 | ❌ 重新撰写 |

## 📋 规则示例

### 模糊词汇检测 (W21)

```yaml
规则: 检测模糊词汇
检查: 一些、若干、相关、适当的、合理的、充分的、有效的
惩罚: -2分/个，上限-20分

Bad: "使用一些方法"
Good: "使用3种方法"
```

### 示例要求 (W40)

```yaml
规则: 技术类文章必须有示例
检查: 是否包含代码示例或实际案例
惩罚: -10分

Fix: "添加2-3个代码示例展示实际应用"
```

## 📖 文档

- [快速开始指南](writing-scorer-quickstart.md) - 5分钟上手
- [NLPM设计分析](nlpm-design-analysis.md) - 深度理解设计理念
- [评分标准详解](writing-scorer-rubric.md) - 完整的43条规则
- [评分Agent逻辑](writing-scorer-agent.md) - 评分执行逻辑
- [命令接口文档](writing-scorer-command.md) - 用户命令详解
- [完整总结](writing-scorer-summary.md) - 系统总结

## 🎯 输出示例

```markdown
### my-article.md — 82/100 (GOOD)

**类型**: 技术教程
**字数**: 2,345

**评分细项**:
- 结构: 18/20
- 内容: 25/30
- 可读性: 17/20
- 格式: 13/15
- 示例: 9/15

**发布状态**: ✅ 修复小问题后发布

**主要问题**:
1. [LOW] W21 - "一些" (第15行) (-2分)
   Fix: 替换为具体数字，如"3个"

2. [MEDIUM] W40 - 示例不足 (第30行) (-10分)
   Fix: 添加2-3个代码示例展示实际应用

**改进建议**:
🟠 P1: 添加示例 (+10分)
🟡 P2: 替换模糊词汇 (+4分)
```

## 🔧 配置

创建 `.writing-scorer.local.md` 自定义配置：

```yaml
---
score_threshold: 75           # 及格线
article_type: auto            # 文章类型
target_audience: general      # 目标读者
check_plagiarism: false       # 抄袭检查
vague_word_limit: 20          # 模糊词汇上限
rule_overrides:
  W21: { penalty: 1 }         # 自定义规则
---
```

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

## 📄 许可证

[MIT License](LICENSE)

## 🙏 致谢

本项目基于 [xiaolai/nlpm-for-claude](https://github.com/xiaolai/nlpm-for-claude) 的设计理念构建。

## 📮 联系

- GitHub: [@hongxiaojun](https://github.com/hongxiaojun)
- 项目: [writing-score](https://github.com/hongxiaojun/writing-score)

---

**让写作质量可量化、可改进、可追踪** 📝✨
