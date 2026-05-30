# Python 数据处理层 — pandas + numpy 实现

> 设计日期: 2026-05-27
> 关联: [[知识地图]] | [[Excel模板设计]] | [[效应量全解]] | [[异质性与模型选择]]

---

## 0. 设计决策

在 R 和 rpy2 暂未安装的情况下，先用**纯 Python (numpy/pandas)** 实现整个数据处理层。等 R 环境搭好后，只需把 `pooling.py` 的合并部分换成 rpy2 调用 metafor，其余代码不变。

## 1. 模块结构

```
meta_toolkit/
├── __init__.py     # 导出简洁 API
├── reader.py       # 读 Excel → DataFrame
├── effects.py      # 原始数据 → 效应量 (yi, vi, sei)
├── pooling.py      # 效应量 → 合并结果 (固定/随机效应)
└── output.py       # 结果 → 格式化输出
```

## 2. 关键数学实现

### 2.1 效应量计算 (effects.py)

| 效应量 | 公式 | 特殊处理 |
|------|------|------|
| **MD** | $M = \bar{X}_E - \bar{X}_C$ | $SE = SD_{pooled} \times \sqrt{1/n_E + 1/n_C}$ |
| **SMD** | $g = J \times d$ | Hedges' g 修正: $J = 1 - 3/(4 \cdot df - 1)$ |
| **logOR** | $\ln(OR) = \ln a - \ln b - \ln c + \ln d$ | 零单元格: Haldane +0.5 修正 |
| **logRR** | $\ln(RR) = \ln(a/(a+b)) - \ln(c/(c+d))$ | 同上 |
| **RD** | $RD = p_E - p_C$ | 不需 log 变换，直接计算 |

### 2.2 合并模型 (pooling.py)

**固定效应**: $w_i = 1/v_i$, $M = \sum w_i y_i / \sum w_i$

**随机效应 (DerSimonian-Laird)**:
1. 算 Q 统计量: $Q = \sum w_i(y_i - M_{fixed})^2$
2. 估计 $\tau^2$: $\tau^2 = \max(0, (Q - (k-1)) / C)$ 其中 $C = \sum w_i - \sum w_i^2 / \sum w_i$
3. 新权重: $w_i^* = 1 / (v_i + \tau^2)$
4. 重新合并

### 2.3 异质性统计量

- $I^2 = \max(0, (Q - df) / Q) \times 100\%$
- $H^2 = Q / df$
- 预测区间: $M \pm t_{k-2, 0.975} \times \sqrt{SE^2 + \tau^2}$

## 3. 与 R/metafor 的关系

当前 Python 实现可以**独立完成全流程**。后续接入 R/metafor 的好处：
- `rma()` 支持 REML 估计（比 DL 更准确）
- 自动生成森林图、漏斗图
- 支持多变量模型、Meta 回归

接入方式（只需改 pooling.py）:
```python
# 将来可以替换为:
from rpy2.robjects import r
r('library(metafor)')
r(f'res <- rma(yi=c({yi_str}), vi=c({vi_str}), method="REML")')
```

## 4. 验证结果

用示例数据跑通后的输出:
- 连续型: SMD = -0.37 (p=0.36), I²=89.4% → 体脂率和 VO2max 方向相反，异质性高（正常）
- 二分类: RR = 0.66 (p=0.43), I²=77.9% → 运动损伤合并不显著

---

*上一篇: [[Excel模板设计]]*
*下一篇: 可视化层 (森林图 + 漏斗图)*
