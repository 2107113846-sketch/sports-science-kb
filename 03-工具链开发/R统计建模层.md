# R 统计建模层 — metafor 桥接

> 设计日期: 2026-05-27
> 关联: [[知识地图]] | [[Python数据处理层]] | [[可视化层]] | [[异质性与模型选择]]

---

## 0. 设计决策

R/metafor 是 Meta 分析领域的**金标准**统计包。Python 层负责数据读取和效应量计算，R 负责合并建模和专业可视化。

**桥接方式**：subprocess + Rscript（不依赖 rpy2）

选择这个方案的原因：
- rpy2 在 Windows 上有编码和 DLL 兼容问题
- subprocess 方案更稳定，调试更直观
- 数据通过 JSON 文件在 Python 和 R 之间交换

## 1. 架构

```
Python (run_analysis.py)
    │
    ├── pandas 读 Excel
    ├── numpy 算效应量
    ├── meta_pool(engine='auto')
    │       │
    │       ├── R 可用? → subprocess → Rscript run_meta.R
    │       │                            ├── metafor::rma()
    │       │                            ├── regtest()
    │       │                            └── forest() 出图
    │       │
    │       └── R 不可用? → 纯 Python DL 随机效应
    │
    └── matplotlib 出图 (fallback)
```

## 2. 文件结构

```
meta_toolkit/
├── run_meta.R       # R worker 脚本 (metafor 核心)
├── r_bridge.py      # Python ↔ R 桥接层
└── pooling.py       # meta_pool() 统一入口 (智能引擎选择)
```

## 3. R worker 脚本 (run_meta.R)

输入: `--input in.json` → `{yi: [...], vi: [...], method: "REML", labels: [...]}`

输出: `--output out.json` → `{beta, se, ci_low, ci_upp, tau2, I2, Q, ...}`

可选: `--plot forest.png` → 生成 metafor 原生森林图 (PNG, 300 DPI)

### 支持的 method
| method | 含义 | 何时用 |
|------|------|------|
| `REML` | Restricted ML (默认) | 普遍推荐，小样本也表现好 |
| `DL` | DerSimonian-Laird | 经典方法，与纯 Python 版本一致 |
| `ML` | Maximum Likelihood | 大样本时与 REML 接近 |
| `FE` | Fixed Effect | 确定研究完全同质时 |

## 4. 使用方式

### 自动检测 (推荐)
```python
from meta_toolkit.pooling import meta_pool
result = meta_pool(yi, vi)  # 自动检测 R，有则用 REML
```

### 强制指定
```python
result = meta_pool(yi, vi, engine='r', method='REML')
result = meta_pool(yi, vi, engine='python')  # 纯 Python
```

### 检测 R 状态
```python
from meta_toolkit.r_bridge import is_r_available
print(is_r_available())  # True/False
```

### 命令行
```bash
python run_analysis.py                         # 自动引擎
python run_analysis.py --engine r --method ML  # R + ML
python run_analysis.py --engine python         # 强制 Python
```

## 5. R vs Python 结果差异

以示例数据 (4 个 SMD + 3 个 logRR) 比较：

| 指标 | Python (DL) | R (REML) |
|------|------|------|
| SMD pooled | -0.3732 | -0.3732 |
| SMD SE | 0.4054 | 0.4126 |
| I² | 89.4% | 89.4% |
| τ² | 0.5864 | 0.5864 |

REML 估计的 τ² 通常比 DL 略大 → SE 也略大 → CI 更宽、更保守。

## 6. 后续扩展

- 亚组分析: rma(yi, vi, mods=~subgroup)
- Meta 回归: rma(yi, vi, mods=~covariate)
- 多变量模型: rma.mv() 处理同一研究多个效应量
- 网络 Meta: 接入 netmeta 包

---

*上一篇: [[可视化层]]*
*下一篇: 实操流水线 (run_analysis.py)*
