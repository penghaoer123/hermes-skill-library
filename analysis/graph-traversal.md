---
name: graph-traversal
description: 通用图遍历——支持BFS多层扩散、拓扑排序、PageRank中心度、最短路径、循环检测、异常扩散检测
category: analysis
tags:
  - graph
  - traversal
  - bfs
  - pagerank
  - analysis
type: skill
---

# 图遍历 · Graph Traversal

> 被动接收图JSON，运行多种遍历算法后返回结果。

## 协议层

| Use when | 需要分析实体间关系、依赖链追踪、重要性排序、路径优化、循环依赖检测 |
| Do NOT use when | 简单点查询、关系图谱建设（非查询） |
| Delegate to | Data Agent(关系分析) |
| Reads knowledge | 图算法、遍历模式 |
| Done when | 遍历结果返回，或输入图格式不正确返回错误 |

## §输入格式

```json
{
  "nodes": [
    {"id": "A", "properties": {"type": "service"}},
    {"id": "B", "properties": {"type": "database"}}
  ],
  "edges": [
    {"source": "A", "target": "B", "label": "depends_on", "weight": 0.8}
  ]
}
```

## §算法速查

| 问题 | 算法 |
|------|------|
| X依赖什么？/什么依赖X？ | BFS（入/出边） |
| 部署顺序？ | 拓扑排序 |
| 最核心的节点？ | PageRank |
| 两节点间最短路径？ | 最短路径 |
| 哪些节点孤立？ | 连通分量 |
| 有循环依赖吗？ | 循环检测 |
| X宕机会波及哪些？ | 异常扩散 |

## §算法详情

### 1. BFS 多层扩散

**用途**：从起点出发，逐层找到所有可达节点。

```json
{
  "algorithm": "bfs",
  "params": {
    "start_nodes": ["A"],
    "max_depth": 3,
    "edge_filter": {"label": "depends_on"},
    "direction": "outgoing"
  }
}
```

返回按深度分组的节点 + 路径追踪。

### 2. 拓扑排序

**用途**：按依赖顺序排序——什么必须先做。

返回线性有序节点（仅适用于无环图）。

### 3. PageRank / 中心度

**用途**：找出图中最"重要"的节点。

```json
{
  "algorithm": "pagerank",
  "params": {"damping_factor": 0.85, "max_iterations": 100}
}
```

返回按中心度排序的节点。

### 4. 最短路径

**用途**：两节点间最高效路径。

返回路径（节点序列）+ 总代价。

### 5. 连通分量

**用途**：找出孤立系统——哪些节点互联，哪些独立。

返回分量分组。

### 6. 循环检测

**用途**：发现循环依赖。

返回所有循环及参与节点。

### 7. 异常扩散检测

**用途**：追踪一个节点的故障如何传播到其他节点。

```json
{
  "algorithm": "anomaly_diffusion",
  "params": {
    "start_nodes": ["A"],
    "max_depth": 3,
    "first_hop_exempt": true
  }
}
```

返回按跳数分组的受影响节点。

## §输出格式

```json
{
  "algorithm": "bfs",
  "result": {
    "depth_0": ["A"],
    "depth_1": ["B", "C"],
    "unreachable": ["G"]
  },
  "stats": {
    "nodes_visited": 3,
    "total_nodes": 5,
    "coverage": "60%"
  }
}
```

## 陷阱

| 陷阱 | 对策 |
|------|------|
| 无界图大小 | 设置 max_depth 和 max_nodes 限制 |
| 双向边导致死循环 | 跟踪已访问节点；确保终止 |
| 孤立节点不出现在BFS | 报告为"不可达"（不是"不存在"） |
| 加权最短路径缺权值 | 默认无权；标记缺失权值 |
| 异常扩散首跳免检 | 首跳"显而易见"——跳过以发现隐藏影响 |
