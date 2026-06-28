# Hermes Skill Library

> 脱敏版智能体技能模式库。保留了原始 SKILL.md 结构（YAML frontmatter、协议层、决策树、核心流程、陷阱表），去除了个人/项目/路径/IP 等敏感信息。

14 个技能模式，覆盖 7 个领域，全部源自 175+ 真实技能的实战提炼与重构经验。

## 目录

### 🎯 Agent Orchestration · 多智能体编排

| 技能 | 说明 |
|------|------|
| [coordinator-workflow](agent-orchestration/coordinator-workflow.md) | 协调者工作流——任务拆解、并行委派、结果把关 |
| [execution-planning](agent-orchestration/execution-planning.md) | Agent 执行规划——Router+Spec+预算控制 |

### 🔍 Review Patterns · 评审模式

| 技能 | 说明 |
|------|------|
| [three-way-review](review-patterns/three-way-review.md) | 三审制——Mode A安全闸口 / Mode B三方出案 |
| [evaluator-optimizer](review-patterns/evaluator-optimizer.md) | 评审-优化回路——Generator↔Evaluator循环 |
| [roundtable](review-patterns/roundtable.md) | 两阶段圆桌——7人广度→3人深度+达尔文进化 |

### 📊 Analysis · 分析框架

| 技能 | 说明 |
|------|------|
| [prism](analysis/prism.md) | 五模式结构分析——系统/时间/关系/风险/生成 |
| [rrf-hybrid-search](analysis/rrf-hybrid-search.md) | RRF融合搜索——FTS5+图+向量 |
| [graph-traversal](analysis/graph-traversal.md) | 图遍历——BFS/拓扑排序/PageRank/最短路径 |

### 🧠 Knowledge · 知识管理

| 技能 | 说明 |
|------|------|
| [knowledge-management](knowledge/knowledge-management.md) | 外部信息摄入+结构化知识持久化 |
| [memory-management](knowledge/memory-management.md) | 三级内存架构——热层/工作层/冷层+自动维护 |

### ⚙️ Engineering · 工程工具

| 技能 | 说明 |
|------|------|
| [slides-engineer](engineering/slides-engineer.md) | 幻灯片编译器——Marp/PPTX双模式+质量质检 |
| [skill-creator](engineering/skill-creator.md) | 技能工程方法论——创建/审计/重构 |
| [cron-governance](engineering/cron-governance.md) | Cron治理——风险分级+生命周期+审计 |
| [self-reflection](engineering/self-reflection.md) | 持续自省——周/月/季三级复盘 |

### 💬 Conversation · 沟通模式

| 技能 | 说明 |
|------|------|
| [communication-architect](conversation/communication-architect.md) | 沟通架构——受众解码+四框架择优+媒介适配 |

## 技能结构

每个技能遵循标准格式：

```yaml
---
name: skill-name
description: 简短描述
category: domain
tags: [keyword1, keyword2]
---
```

后接：

1. **协议层** — 触发条件、反触发、委派目标
2. **入口决策** — Agent站在入口就知道走哪条路
3. **核心流程** — 最小执行体，步骤化呈现
4. **陷阱表** — 常见错误和对策

## 来源

这些技能是从一个运行中的多智能体系统中提取的脱敏版。原始系统包含 175+ 技能、31 个 SKILL.md 文件、42 个定时任务、11 个专用 Agent 角色。每个技能都经过至少一次重构（部分从 900+ 行压缩到 200 行以下）。

## 授权

MIT License。随便用，不用署名。
