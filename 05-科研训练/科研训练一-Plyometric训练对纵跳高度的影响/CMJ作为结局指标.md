# CMJ 作为结局指标

> 学习日期: 2026-05-27
> 关联: [[知识地图]] | [[科研训练一-项目主页]] | [[Plyometric训练基础]] | [[论文纳入排除标准]] | [[文献检索实操指南]]

---

## 什么是 CMJ

**Countermovement Jump (反向纵跳/下蹲跳)**：站立→ 快速下蹲（反向动作）→ 立即全力向上跳起。

**中文译名**：反向纵跳、下蹲跳、反向动作跳跃

### 为什么 CMJ 是 Gold Standard

| 理由 | 说明 |
|------|------|
| **标准化程度最高** | 手叉腰、无摆臂，排除了上肢摆动的干扰 |
| **测量 SSC 能力** | 反向动作利用了牵张-缩短周期 |
| **可靠性极高** | ICC > 0.95（重测信度） |
| **敏感于训练效果** | plyometric 训练后 CMJ 通常改善 5-20% |
| **设备要求低** | 测力台/跳跃垫/手机APP 都能测 |

### CMJ vs 其他跳跃测试

| 测试 | 英文 | 反向动作 | 摆臂 | 测量什么 |
|------|------|:---:|:---:|---------|
| **CMJ** | Countermovement Jump | ✅ | ❌ | 下肢爆发力 + SSC |
| **CMJA** | CMJ with Arms | ✅ | ✅ | 下肢 + 上肢协调 |
| **SJ** | Squat Jump | ❌ | ❌ | 纯向心收缩力 |
| **DJ** | Drop Jump | ✅ | ❌ | 快速 SSC / 反应力量 |
| **SLJ** | Standing Long Jump | ✅ | ✅ | 水平爆发力 |
| **ABK** | Abalakov Jump | ✅ | ✅ | 同 CMJA |

### 你的纳入标准

**主结局**：CMJ 高度 (cm)
- 关键词：`countermovement jump` `counter-movement jump` `CMJ` `jump height` `vertical jump height`
- **注意**：`vertical jump` 可能是 CMJ 也可能是 SJ，需要看 Methods 里具体描述

**如果文章只报了 DJ/SJ/SLJ 但没有 CMJ** → 排除

**如果文章同时报了 CMJ + SJ + DJ** → 纳入，只提取 CMJ 数据

---

## 如何在摘要中识别 CMJ

### 明确提到 CMJ 的模式
- "countermovement jump (CMJ) height was measured..."
- "CMJ performance improved significantly..."
- "vertical jump height was assessed using a countermovement jump..."

### 模糊表述，需要看全文
- "jump height" → 可能是 CMJ，也可能是 SJ
- "vertical jump performance" → 需确认是否 CMJ
- "jumping ability" → 太模糊，标记为不确定

### 明确不是 CMJ
- "drop jump height" → DJ 高度，除非也测了 DJ 的 CMJ 部分
- "squat jump" → SJ，不是 CMJ
- "standing long jump" → 水平跳跃

---

## CMJ 数据的报告格式（提取时注意）

期刊论文通常报告：

| 指标 | 格式 |
|------|------|
| CMJ 高度 | Mean ± SD (cm) |
| 样本量 | n (每组人数) |
| 变化值 | Pre vs Post Mean ± SD |
| 效应量 | Cohen's d / Hedges' g / η² |

**你的 Excel 模板需要的列**：
- 组别名称
- 基线 CMJ Mean ± SD
- 干预后 CMJ Mean ± SD
- 变化值（如有）
- 每组 n
