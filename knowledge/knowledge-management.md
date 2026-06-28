---
name: knowledge-management
description: 知识管理——外部信息摄入（RSS监控）+ 结构化知识提炼和持久化
category: knowledge
tags:
  - knowledge
  - curation
  - rss
  - information
type: skill
---

# 知识管理 · Knowledge Management

> 双工作流系统：监控外部信息源 + 提取并持久化高价值知识。

## 协议层

| Use when | 需跟踪特定领域的外部信息源、萃取关键知识并持久化、构建知识库 |
| Do NOT use when | 一次性信息查询（用搜索）、纯对话并无需扩展知识 |
| Delegate to | Research Agent(信息监控与提取) |
| Reads knowledge | 信息源配置、知识图谱节点 |
| Done when | 知识项成功提取并持久化，或信息源确认无更新 |

## §工作流1：信息监控（被动摄入）

```
订阅源（RSS/Atom）
  ↓
定时轮询（每日，错峰）
  ↓
相关性扫描 ← 兴趣画像
  ↓
得分 < 6 → 丢弃
得分 ≥ 6 → 摘要（150字内）→ 投递到主频道
```

### 相关性评分

| 标准 | 权重 | 说明 |
|------|------|------|
| 领域匹配 | 30% | 匹配跟踪的兴趣领域 |
| 新颖度 | 25% | 未在知识库中覆盖 |
| 权威性 | 20% | 源可信度 |
| 可操作性 | 15% | 能否实际使用 |
| 时效性 | 10% | 是否当前 |

### 源健康管理

- 跟踪源失败率
- 连续5次失败自动禁用
- 30天内0相关文章→标注待审查

## §工作流2：知识萃取（主动收集）

当用户明确要求保存知识，或跨来源出现模式时触发。

```
原始信息
  ↓
提取关键事实：主张？证据？来源？
  ↓
归类：架构？API？测试？约定？
  ↓
关联已有知识：冲突/扩展/取代？
  ↓
持久化：记忆(结构化) / 参考文件(详细)
```

## §持久化格式

### 简短事实（记忆存储）

```yaml
key: "auth-method"
value: "JWT with RS256"
category: "architecture"
confidence: 0.9
source: "RFC 7519"
```

### 详细知识（参考文件）

```markdown
## OAuth 2.0 PKCE Flow (2025-03-15)

### 核心主张
PKCE for mobile apps using OAuth 2.0 is mandatory.

### 证据
- RFC 7636
- Implemented in Auth0 SDK v3.2

### 关系
- 取代：Implicit Flow for mobile
- 相关：OAuth 2.1 mandates PKCE for all flows
```

## §知识图谱集成

- **节点**：概念、工具、模式、人物
- **边**：`depends_on`, `conflicts_with`, `extends`, `supersedes`
- **元数据**：置信度、最后验证日期、来源

## §日常维护

| 任务 | 频率 | 操作 |
|------|------|------|
| 删除过期项 | 月 | 删除90天未访问的条目 |
| 验证置信度 | 月 | 降低来自废弃来源的条目 |
| 合并重复 | 周 | 按内容哈希去重 |
| 修剪低置信度 | 月 | 移除置信度 < 0.3 的条目 |

## 陷阱

| 陷阱 | 对策 |
|------|------|
| 知识腐烂（旧条目被视为当前） | 显式 last_verified 日期；>3个月未验证显示警告 |
| 摄入一切（噪声） | 相关性阈值 ≥6 |
| 知识条目矛盾 | 两方都存，标注冲突 |
| 知识库无限增长 | 软上限；最旧-最少访问优先淘汰 |
