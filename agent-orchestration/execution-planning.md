---
name: execution-planning
description: Agent 执行规划——prepare_execution() + AgentExecutionSpec + Router 强制前置闸门
category: agent-orchestration
tags:
  - planning
  - agent-creation
  - routing
  - safety
type: skill
---

# 执行规划 · Execution Planning

> 创建生产级 Agent 的确定性流程——包含执行规格、资源预算、可验证完成标准。

## 协议层

| Use when | 需要创建自主Agent执行任务、配置Agent的预算/超时/完成标准、设计Cron任务 |
| Do NOT use when | 简单单步任务、交互式对话 |
| Delegate to | Router(强制前置) → create_agent() |
| Reads knowledge | Agent 架构、资源预算、重试策略 |
| Done when | Agent创建并返回执行结果，或Router判定不应创建Agent |

## §核心流程

```
请求创建 Agent
  ↓
Router（强制前置闸门）
  ├── 检查：安全性、范围、依赖、幂等性
  ├── 不通过 → 拒绝并说明原因
  └── 通过 → 进入 prepare_execution()
              ↓
       prepare_execution() → AgentExecutionSpec
              ↓
       create_agent() → AIAgent
              ↓
       执行 → 完成/失败/超时
```

## §Router 闸门检查项

| 检查 | 规则 |
|------|------|
| 安全性 | 无破坏性操作（删除/覆盖）不经过确认 |
| 范围 | 在预算范围内（时间和费用） |
| 依赖 | 所需输入已就绪 |
| 幂等性 | 重复执行安全 |
| 边界 | 不产生未受控的外部副作用 |

## §AgentExecutionSpec

```yaml
agent_execution_spec:
  task_id: uuid
  goal: "单一、明确的目标陈述"
  context:
    background: "相关背景信息"
    constraints:
      - "约束1"
      - "约束2"
    reference_files:
      - "/path/to/参考文件"

  budget:
    max_runtime_seconds: 300
    max_tokens: 16000

  completion_criteria:
    - "条件1（可验证：文件存在、测试通过等）"
    - "条件2"

  output_spec:
    format: "file | json | report"
    location: "/path/to/输出"
    structure: "输出结构描述"
```

## §预算维度

| 维度 | 默认值 | 上限 | 何时调整 |
|------|--------|------|---------|
| 最大运行时间 | 300s | 600s | 复杂推理、多步工作流 |
| 最大输出Token | 4000 | 16000 | 长文生成 |
| 最大子代理深度 | 1 | 3 | 层次化分解 |
| 成本预算 | 自动 | 显式 | 生产环境成本控制 |

## §Agent生命周期

```
Created (规格就绪)
  ↓
Scheduled (排队中)
  ↓
Running (执行中)
  ├── Completed (产出已验证)
  └── Failed (出错/超时/预算耗尽)
       ├── 可重试 → 重新排队
       └── 致命错误 → 记录日志、通知
```

## §幂等性规则

| 执行类型 | 重试安全性 |
|----------|-----------|
| 只读查询 | 始终安全 |
| 追加操作 | 带有去重键时安全 |
| 写操作 | 需要幂等键 |
| 外部副作用 | 重试前必须验证状态 |

## 陷阱

| 陷阱 | 对策 |
|------|------|
| 预算太紧→Agent完不成 | 记录实际用量；按任务类型调整默认值 |
| 预算太松→浪费 | 硬上限 + 定期预算审查 |
| 完成标准太模糊 | 必须可验证："文件存在"不是"工作完成" |
| Agent完成但不返回句柄 | Spec中包含输出路径；调用方验证 |
| 过度隔离（Agent缺上下文） | Spec中包含参考文件 + 背景信息 |
