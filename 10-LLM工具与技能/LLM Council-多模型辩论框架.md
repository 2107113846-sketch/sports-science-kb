---
tags:
  - LLM
  - multi-agent
  - tool
created: 2026-05-29
---

# LLM Council — 多模型辩论框架

## 一句话概括

让多个 LLM 同时回答同一个问题 → 互相匿名评审 → 裁判模型综合答案。用"议会辩论"机制减少单一模型的偏见和盲点。

## 起源

由 Andrej Karpathy 于 2025 年首次开源 (`karpathy/llm-council`, ~10.1k stars)。核心思想：模型在辩论中会发展出不同"性格"，GPT 详尽但啰嗦，Claude 精炼克制，Gemini 结构化，Grok 直言不讳。互相批判能暴露盲点。

## 我们安装的版本

- **项目**: `sherifkozman/the-llm-council` (v0.7.16)
- **安装位置**: `体育科研项目/.omc/skills/llm-council/`
- **CLI 命令**: `council`
- **配置**: `council config --init`

### 主要子代理

| 子代理 | 模式 | 用途 |
|--------|------|------|
| `drafter` | impl / arch / test | 代码实现、架构设计、测试 |
| `critic` | review / security | 代码审查、安全分析 |
| `planner` | plan / assess | 执行计划、决策评估 |
| `researcher` | — | 技术/市场研究 |
| `router` | — | 任务分类和路由 |
| `synthesizer` | — | 合并最终输出 |

### 核心流程

```
任务输入 → 3个LLM同时独立回答 → 匿名互审 → 主席模型综合 → 最终输出
```

## 在我们的 Meta 分析中的应用

可以用 Council 进行：
- 论文筛选争议裁定（两个 LLM 意见不一致时，第三模型裁决）
- 文献质量评估（多模型独立评分后综合）
- 方法学决策（亚组分析方案、效应量选择等）
- PRISMA 流程图逻辑校验

## 常用命令

```bash
council run researcher "研究Plyometric训练对不同年龄段CMJ提升效果的差异"
council run critic --mode review "审查论文纳入排除标准"
council run planner --mode assess "随机效应模型 vs 固定效应模型的选择依据"
council doctor  # 检查提供商健康状态
```

## 关键配置

```bash
council config --show     # 查看当前配置
council doctor --deep     # 深度检查各提供商
```

## 相关资源

- 原版 Karpathy: https://github.com/karpathy/llm-council
- 官方文档: https://github.com/sherifkozman/the-llm-council
- CLI Agent 版本: https://github.com/yogirk/agent-council
