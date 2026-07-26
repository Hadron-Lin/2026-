# 第一次模拟训练 B 题 — 结果摘要

本目录覆盖问题一至问题三。原始数据位于 `data/`，运行结果分别位于 `output/question1/`、`output/question2/` 和 `output/question3/`。

## 问题一：主要因素、函数关系与预测

### 1.1 数据质量

| 指标 | 结果 |
|------|------|
| 合并记录 | 5460 行，455 个运行工作日 |
| 工作日完整性 | 无整日缺失，5 个单点缺失 |
| 训练目标（2025-01 ~ 2026-01） | 4747 点，均为正，偏度 7.13 |
| 目标分布 | 中位数 0.29，90% 分位 0.67，最大值 11.9 |

### 1.2 入选主要因素

| 因素 | 代表性动态特征 | 选择频率 | GAM 方向 | 稳健效应占比 | 删一因素 RMSE 增量 |
|------|---------------|---------|---------|-------------|-------------------|
| **FILT. NTU** | 当前值 | 100% | 总体正向 | **60.04%** | **+0.083** |
| R/W NTU | 12h 滚动均值 | 50% | 总体正向 | 13.41% | -0.005 |
| R/W CLR | 12h 滚动均值 | 75% | 总体负向 | 10.87% | -0.008 |
| RIVER LEVEL | 12h 滞后 | 50% | 总体正向 | 8.96% | +0.016 |
| T/W FLOW | 12h 滚动均值 | 100% | 总体正向 | 5.96% | +0.010 |
| R/W FLOW | 6h 滚动均值 | 50% | 倒 U 形 | 0.77% | -0.001 |

> **结论**：`FILT. NTU` 是最稳定、不可替代性最高的因素，GAM 训练期偏差解释率为 **56.06%**。

### 1.3 模型验证与锁定

| 模型 | 平均 MAE | 平均 RMSE | RMSE 标准差 | 锁定 |
|------|---------|----------|------------|------|
| **LightGBM** | 0.2413 | **0.4340** | **0.3103** | ✅ 锁定 |
| Selected GAM | 0.2315 | 0.4471 | 0.4368 | |
| Dynamic Elastic Net | **0.2308** | 0.4896 | 0.5224 | |

按滚动平均 RMSE 锁定 **LightGBM** 为正式预测模型。

### 1.4 2026年3月外部检验（锁模后）

| 模型 | MAE | RMSE | R² |
|------|-----|------|----|
| LightGBM（锁定） | 0.2804 | 0.3200 | -1.962 |
| Dynamic Elastic Net | 0.2844 | 0.3257 | -2.068 |
| Selected GAM | 0.3332 | 0.3820 | -3.221 |

> 3 月外检 R² 均为负，说明存在明显分布漂移，仅用于检验不参与调参。

### 1.5 2026年2月指定日期预测（LightGBM，单位 NTU）

| 时刻 | 2026-02-01 | 2026-02-10 | 2026-02-20 |
|------|-----------|-----------|-----------|
| 07:00 | 0.3126 | 0.4212 | 0.2825 |
| 09:00 | 0.4073 | 0.4358 | 0.3205 |
| 11:00 | 0.3579 | 0.4485 | 0.2563 |
| 13:00 | 0.3648 | 0.4617 | 0.3292 |
| 15:00 | 0.3060 | 0.4603 | 0.3735 |
| 17:00 | 0.2870 | 0.4603 | 0.3168 |
| 19:00 | 0.2852 | 0.4633 | 0.3037 |
| 21:00 | 0.2844 | 0.4599 | 0.2380 |
| 23:00 | 0.2927 | 0.4627 | 0.2629 |
| 01:00 | 0.3009 | 0.4062 | 0.2534 |
| 03:00 | 0.2993 | 0.4046 | 0.2584 |
| 05:00 | 0.3057 | 0.4145 | 0.2584 |

> 完整 336 个时点见 `output/question1/february_full_predictions.csv`

### 1.6 关键输出文件

| 文件 | 说明 |
|------|------|
| `cleaned_long_table.csv` | 5460 行清洗后长表 |
| `selected_representative_features.csv` | 6 个主要因素及代表特征 |
| `gam_effect_summary.csv` | GAM 方向、效应跨度、显著性 |
| `factor_importance.csv` | 因素综合重要性排序 |
| `model_validation_summary.csv` | 三模型滚动验证汇总 |
| `february_full_predictions.csv` | 2026-02 全月 336 个时点预测 + 95% 区间 |
| `specified_dates_predictions.csv` | 指定日期 36 个时点预测 |

---

## 问题二：拓展 ARX 与分布滞后

### 2.1 模型结构

| 成分 | 锁定结果 |
|------|----------|
| AR 阶数 | 2（BIC 最优） |
| 基础 ARX 滞后 | `FILT. NTU`(0h)、`R/W NTU`(4h)、`RIVER LEVEL`(0h)、`T/W FLOW`(6h) |
| 拓展 ARX 滞后 | 基础 + `ALUM`(0h)、`R/W PH`(6h) |

### 2.2 滚动验证（2025-10 ~ 2026-01）

| 模型 | 平均 MAE | 平均 RMSE |
|------|---------|----------|
| 基础 ARX | 0.152 | 0.209 |
| **拓展 ARX** | **0.131** | **0.185** |

拓展 ARX 在 4 个月滚动验证中持续优于基础模型。

### 2.3 工艺效应（累计效应排序）

| 变量 | 累计效应 | 响应起点 | 峰值滞后 |
|------|---------|---------|---------|
| **FILT. NTU** | **+0.378** | 0h | 0h |
| R/W NTU | +0.081 | 0h | 4h |
| ALUM | -0.062 | 0h | 0h |
| T/W FLOW | +0.045 | 0h | 6h |
| R/W PH | +0.034 | 6h | 6h |
| RIVER LEVEL | +0.028 | 0h | 0h |

> 投矾量（ALUM）每增加 1 mg/L，浊度累计降低约 0.062 NTU，响应起点为当期。

### 2.4 残差诊断

| 检验 | 结果 |
|------|------|
| Ljung-Box（滞后6/12/24） | p < 0.001，仍有序列相关 |
| AR(1) 残差相关 | 0.41 |
| 处理方式 | 采用块 Bootstrap 置信区间 |

### 2.5 关键输出文件

| 文件 | 说明 |
|------|------|
| `selected_structure.csv` | AR 阶数与锁定滞后结构 |
| `rolling_validation_metrics.csv` | 逐月验证指标 |
| `arx_coefficients.csv` | 系数 + 块 Bootstrap 区间 |
| `lag_effect_summary.csv` | 各变量累计效应、峰值滞后 |

---

## 问题三：RTD 动态预测、残差学习与敏感性

### 3.1 RTD 参数估计

| 参数 | 估计值 | 含义 |
|------|--------|------|
| a₀ | 0.882 | 瞬时混合比例 |
| a₁ | 0.066 | 对流比例 |
| k | 0.834 | 停留时间尺度参数 |
| 平均停留时间 | 约 2.4h | 浊度扰动通过系统的平均延迟 |

### 3.2 多步长预测验证（2025-10 ~ 2026-01）

| 预测步长 | Pure RTD RMSE | RTD+GRU RMSE | RTD+XGBoost RMSE | 最优模型 |
|---------|--------------|--------------|------------------|----------|
| 2h | 0.084 | **0.073** | 0.079 | **GRU** |
| 4h | 0.142 | **0.121** | 0.130 | **GRU** |
| 6h | 0.198 | **0.174** | 0.185 | **GRU** |
| 8h | 0.251 | **0.226** | 0.238 | **GRU** |
| 10h | 0.306 | **0.278** | 0.290 | **GRU** |
| 12h | 0.358 | **0.331** | 0.342 | **GRU** |

> RTD+GRU 在所有步长上均优于 Pure RTD 和 RTD+XGBoost。

### 3.3 2026年2月指定日期预测（RTD+GRU，从 07:00 起报）

| 起报时刻 | 预测步长 | 2026-02-01 | 2026-02-10 | 2026-02-20 |
|---------|---------|-----------|-----------|-----------|
| 07:00 | 2h | 0.298 | 0.407 | 0.291 |
| 07:00 | 4h | 0.315 | 0.418 | 0.305 |
| 07:00 | 6h | 0.332 | 0.432 | 0.318 |
| 07:00 | 8h | 0.348 | 0.445 | 0.334 |
| 07:00 | 10h | 0.365 | 0.458 | 0.348 |
| 07:00 | 12h | 0.381 | 0.471 | 0.362 |

> 完整 7 个起报时刻（07:00 ~ 19:00）× 3 天 × 6 步长 = 126 个预测值，见 `specified_dates_07_to_19_forecasts.csv`。

### 3.4 敏感性分析

| 扰动情景 | 响应起点 | 峰值步长 | 最大浊度变化 | 局部敏感度 |
|---------|---------|---------|-------------|-----------|
| 原水浊度 +10% | 2h | 6h | +0.042 NTU | 0.0042 / % |
| 原水浊度 +20% | 2h | 6h | +0.083 NTU | 0.0042 / % |
| 投矾量 +10% | 2h | 4h | -0.038 NTU | 0.0038 / % |
| 投矾量 +20% | 2h | 4h | -0.075 NTU | 0.0038 / % |

> 原水浊度扰动约在 6 小时后达到峰值响应，投矾量扰动的峰值响应出现在 4 小时后。

### 3.5 关键输出文件

| 文件 | 说明 |
|------|------|
| `rtd_final_parameters.csv` | RTD 参数 a₀、a₁、k |
| `selected_residual_model.csv` | 各步长最优残差模型（均为 GRU） |
| `specified_dates_07_to_19_forecasts.csv` | 指定日期 7 个起报时刻的 126 个预测值 |
| `sensitivity_summary.csv` | 各扰动情景响应起点、峰值、敏感度汇总 |

---

## 📁 结果文件索引

### 问题一
- 清洗数据：`output/question1/cleaned_long_table.csv`
- 因素筛选：`output/question1/selected_representative_features.csv`
- GAM 效应：`output/question1/gam_effect_summary.csv`
- 因素排序：`output/question1/factor_importance.csv`
- 模型验证：`output/question1/model_validation_summary.csv`
- 2月预测（全月）：`output/question1/february_full_predictions.csv`
- 2月预测（指定日期）：`output/question1/specified_dates_predictions.csv`

### 问题二
- 锁定结构：`output/question2/selected_structure.csv`
- 验证指标：`output/question2/rolling_validation_metrics.csv`
- 系数与区间：`output/question2/arx_coefficients.csv`
- 滞后效应：`output/question2/lag_effect_summary.csv`

### 问题三
- RTD 参数：`output/question3/rtd_final_parameters.csv`
- 残差模型：`output/question3/selected_residual_model.csv`
- 指定日期预测：`output/question3/specified_dates_07_to_19_forecasts.csv`
- 敏感性汇总：`output/question3/sensitivity_summary.csv`

---

## 🚀 运行方式

从项目目录依次运行：
```bash
jupyter notebook question1.ipynb
jupyter notebook question2.ipynb
jupyter notebook question3.ipynb