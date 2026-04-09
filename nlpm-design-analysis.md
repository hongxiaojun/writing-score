# NLPM 项目设计分析与反推提示词框架

## 📊 项目架构分析

### 核心设计思想

NLPM 遵循 **"Commands → Agents → Skills"** 的三层架构：

```
┌─────────────────────────────────────────────────┐
│  Commands (用户接口层)                            │
│  - 解析用户输入                                   │
│  - 分发 Agents                                    │
│  - 格式化输出                                     │
└─────────────────┬───────────────────────────────┘
                  │
┌─────────────────▼───────────────────────────────┐
│  Agents (执行层)                                  │
│  - 执行分析任务                                   │
│  - 应用判断                                       │
│  - 产生结构化输出                                 │
└─────────────────┬───────────────────────────────┘
                  │
┌─────────────────▼───────────────────────────────┐
│  Skills (知识库层)                                │
│  - 提供参考知识                                   │
│  - 评分标准                                       │
│  - 规则定义                                       │
└─────────────────────────────────────────────────┘
```

---

## 🔑 核心设计模式

### 1. 确定性评分系统

```python
score = 100 - sum(penalties)

# 特点：
- 从满分开始
- 只扣分，不加分
- 每个问题固定惩罚值
- 机械检查 + 启发式判断
```

**示例**：
```yaml
Skills:
  - name字段缺失: -25分
  - description缺失: -25分
  - 没有examples: -15分
  - 模糊词汇: -2分/个（上限-20）
```

### 2. 规则驱动设计

每条规则包含：
- **规则编号** (R01-R50)
- **检查内容**
- **触发条件**
- **惩罚值**
- **好/坏示例**

**规则模板**：
```markdown
**R01. 规则标题。** 规则描述。

Bad: "错误示例"
Good: "正确示例"

Penalty: -X points
```

### 3. 分层提示词结构

#### Command 层结构
```yaml
---
name: command-name
description: 清晰的触发描述
argument-hint: "[optional-arg]"
allowed-tools: [Tool1, Tool2]
---

## User Input
$ARGUMENTS

## Workflow
### Step 1: XXX
### Step 2: XXX
...

## Output Format
```markdown
具体输出模板
```
```

#### Agent 层结构
```yaml
---
name: agent-name
description: |
  多场景触发描述，包含3+个具体使用场景

  <example>
  Context: 具体场景
  user: "用户输入"
  assistant: "Agent响应"
  </example>
model: sonnet
tools: [Tool1, Tool2]
skills:
  - skill-name-1
  - skill-name-2
---

## Mission
一句话任务描述

## Instructions
1. 步骤1
2. 步骤2
...

## Output Format
具体输出结构
```

#### Skill 层结构
```yaml
---
name: skill-name
description: 触发关键词
version: 1.0.0
---

# Skill Title

## Overview
概述

## Scoring Rubric
| 检查项 | 条件 | 惩罚 |
|--------|------|------|
| ... | ... | ... |

## Examples
<examples>
示例1...
示例2...
</examples>
```

### 4. 模式与反模式库

```markdown
## Patterns (Use These)
- P1: 模式名称
  **Good:** xxx
  **Bad:** xxx
  **Rationale:** xxx

## Anti-Patterns (Avoid These)
- AP1: 反模式名称
  **Problem:** xxx
  **Solution:** xxx
```

---

## 🧠 作者的提示词设计心法

### 核心原则

1. **确定性 > 模糊性**
   - 能机械检查的绝不启发式判断
   - 标注 "(heuristic)" 区分需要AI判断的检查

2. **具体 > 抽象**
   - 用示例替代抽象描述
   - 用代码替代伪代码
   - 用数字替代"一些/多个"

3. **正向 > 负向**
   - "使用X" 而非 "不要使用Y"
   - Pink Elephant效应：禁止会让人关注禁止的事物

4. **结构化 > 散文**
   - 表格优于列表
   - 列表优于段落
   - 编号优于无序

5. **可测试 > 不可测试**
   - 每条规则必须可验证
   - 每个惩罚必须有明确依据

---

## 📋 创建评分系统的提示词模板

### Phase 1: 定义评分对象

```
你要评分的是什么？
- 文章？代码？设计稿？提示词？

对象特征：
- 结构：是否有固定格式
- 内容：文本/代码/混合
- 产出：谁在使用？用来做什么？
```

### Phase 2: 设计评分维度

```
基于对象的核心价值，确定评分维度：

示例：文章质量评分
维度1: 结构完整性 (25分)
维度2: 内容质量 (30分)
维度3: 可读性 (20分)
维度4: 技术准确性 (15分)
维度5: 示例丰富度 (10分)

总计: 100分
```

### Phase 3: 制定评分规则

```
每个维度包含多条规则：

规则模板：
R[编号]. [规则标题]. [规则描述]

Bad: "反例"
Good: "正例"

Check: [如何检查]
Condition: [触发条件]
Penalty: [惩罚值]
```

### Phase 4: 构建检查器

```
创建 Agent 提示词：

---
name: [名称]scorer
description: |
  评分[对象]。使用场景1，使用场景2，使用场景3

  <example>
  Context: 场景
  user: "输入"
  assistant: "响应"
  </example>
model: sonnet
tools: Read, Glob, Grep
skills:
  - [名称]:rubric
  - [名称]:patterns
---

## Mission
对[对象]进行[维度]评分

## Instructions
1. 识别对象类型
2. 应用评分标准
3. 计算最终分数
4. 列出所有问题

## Output Format
### {文件名} — {分数}/100

| # | Sev | Rule | Issue | Penalty |
|---|-----|------|-------|---------|
| 1 | HIGH | R01 | ... | -X |
```

### Phase 5: 构建规则库

```
创建 Skill 提示词：

---
name: [名称]rubric
description: 评分标准和规则
---

# Scoring Rubric

## Scoring Formula
base_score = 100
adjustments = sum(penalties)
final_score = max(0, min(100, base_score + adjustments))

## Dimension 1: [维度名]

| Rule | Check | Condition | Penalty |
|------|-------|-----------|---------|
| R01  | ...   | ...       | -X      |

## Calibration Examples
[校准用示例]
```

### Phase 6: 创建用户接口

```
创建 Command 提示词：

---
name: score
description: "对[对象]进行质量评分"
argument-hint: "[path]"
allowed-tools: Read, Glob, Grep, Bash, Task
---

## User Input
$ARGUMENTS

## Workflow

### Step 1: Load Config
读取配置文件

### Step 2: Parse Arguments
| Input | Behavior |
|-------|----------|
| (empty) | 评分当前目录所有对象 |
| directory | 评分指定目录 |
| file | 评分单个文件 |
| --changed | 只评分修改的文件 |

### Step 3: Discover Objects
发现所有评分对象

### Step 4: Score Objects
Dispatch [名称]scorer agent

### Step 5: Report
生成报告

## Output Format
[报告模板]
```

---

## 🎯 关键设计决策点

### 决策1: 评分范围

```
选择：
- 0-100分（NLPM选择）
- 1-5星
- A-F等级
- 通过/失败

考虑因素：
- 细粒度需求
- 用户理解成本
- 改进动力
```

### 决策2: 规则数量

```
NLPM: 50条规则

考虑：
- 覆盖面 vs 复杂度
- 可维护性
- Token成本

建议：
- MVP: 10-15条核心规则
- 成熟版: 30-50条规则
```

### 决策3: 机械 vs 启发式

```
机械检查（推荐）：
- 字段存在性
- 格式正确性
- 数量统计
- 关键词匹配

启发式检查（标注）：
- 语义理解
- 上下文判断
- 质量评估

建议：尽可能机械化，启发式标注"(heuristic)"
```

### 决策4: 惩罚 vs 奖励

```
NLPM选择：纯惩罚

优点：
- 简单直接
- 避免通胀
- 符合"默认应该是好的"假设

缺点：
- 不奖励优秀
- 可能打击积极性

考虑：是否需要bonus机制？
```

---

## 📦 可复用模板清单

基于NLPM分析，以下是可复用的提示词模板：

1. **Agent模板** - 通用评分代理
2. **Skill模板** - 评分标准知识库
3. **Command模板** - 用户命令接口
4. **Rule模板** - 单条规则格式
5. **Report模板** - 报告输出格式
6. **Config模板** - 配置文件格式

---

## 🚀 下一步：创建你的写作助手

基于以上分析，我将为你创建：
1. **写作助手评分技能框架**
2. **完整的规则体系**
3. **Agent/Command/Skill文件**
4. **配置和使用指南**

准备好了吗？
