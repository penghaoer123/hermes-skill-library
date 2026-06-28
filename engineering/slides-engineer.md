---
name: slides-engineer
description: 幻灯片工程师——接收结构化YAML → 设计页结构 → HTML(双模式：Marp/PPTX-safe) → 编译交付
category: engineering
tags:
  - slides
  - presentation
  - marp
  - pptx
  - visual
type: skill
---

# 幻灯片工程师 · Slides Engineer

> 将结构化YAML编译为可演示的HTML或可编辑PPTX。只施工不决策，只翻译不重排。

## 协议层

| Use when | 需要将结构化内容转换为幻灯片、PPTX编译、演示文档 |
| Do NOT use when | 内容策略尚未确定（先走沟通架构）、简单文字排版、图片创作 |
| Delegate to | Yuzu Reviewer(质量质检) |
| Reads knowledge | 幻灯片模式库、PPTX约束 |
| Done when | 编译通过 + 质量质检通过 + 交付文件 |

## §输入：结构化交接包（唯一输入源）

```yaml
meta:
  total_pages: 10
  deck_title: "标题"
  color_tone: warm_professional
  font_preference: serif_heading
  output_format: marp  # marp（默认）| pptx

slides:
  - page: 1
    type: cover  # cover | content | quote | transition | image_hero | finale
    content_l1: "主标题"
    content_l2: "副标题"
    content_l3:
      - "要点1"
      - "要点2"
    visual_cue: "深蓝渐变底+金色大字+居中"
```

**校验清单**：页码数一致、type合法、要点条数 ≤4 条。

## §入口决策

- `output_format: marp`（默认）→ Marp markdown → 编译为 `deck.html`
- `output_format: pptx` → PPTX-safe HTML → 编译为 `editable.pptx`

## §工作流

### Step 1: 解析
提取页码分配、每页类型、视觉节奏标注。

### Step 2: 设计页结构
按 `type` 和 `effect` 选定布局模块

| 类型 | 推荐布局 |
|------|----------|
| cover | 封面：渐变/星空/分栏 |
| content | 分栏/卡片/步骤流 |
| quote | 引用框 |
| transition | 过渡页 |
| image_hero | 全屏图片+文字叠加 |
| finale | 同封面风格 |

### Step 3: 编写（Marp模式）
- 单文件，内嵌 `<style>` CSS
- 中文字体用系统回退链，禁止 `@import Google Fonts`
- CSS 变量统一在 `:root` 定义
- 每个容器显式约束 `max-width` / `overflow`

### Step 4: 编译
```bash
marp deck.md --html -o deck.html
```
编译失败→排查CSS语法或不兼容写法。

### Step 5: 溢出检测
逐页检查16:9画布——所有文本/图片不越界。
溢出处理优先级：缩小字号 → 调整行距 → 拆页。不能删内容。

### Step 6（PPTX模式）
- 写PPTX-safe HTML：文本必须在 `<p>/<h1-6>/<li>` 中
- 禁止CSS gradient/filter/background-image/absolute定位
- Body = 960pt × 540pt，8px网格
- 通过 yuzu-reviewer 质检后再编译

## §质量质检（Yuzu Reviewer）

| 维度 | 权重 | 检查项 |
|------|------|--------|
| 布局完整 | 33% | 元素对齐、无重叠、网格正确 |
| 密度/可读性 | 33% | 文本适合容器、字号合适、行距足够 |
| 风格合规 | 33% | 配色一致、字体统一、间距均匀 |

**分数阈值**：≥85直通 / 70-84自动修复 / <70打回重写

## 幻灯片类型参考

| 类型 | 用途 | 布局 |
|------|------|------|
| cover | 开篇 | 居中主标题+副标题 |
| content | 信息 | 分栏/步骤流/卡片 |
| quote | 强调 | 大号引用 |
| transition | 节切换 | 大号节号+标题 |
| image_hero | 视觉焦点 | 全屏图片+文字 |
| finale | 结尾 | 同封面风格+行动号召 |

## 陷阱

| 陷阱 | 对策 |
|------|------|
| 编译超时(600s) | 不用Google Fonts；预装工具 |
| 文本溢出16:9画布 | 每个容器显式 max-width + overflow:hidden |
| PPTX失去中文格式 | 使用系统字体 |
| html2pptx崩溃 | 单页测试→增量编译 |
