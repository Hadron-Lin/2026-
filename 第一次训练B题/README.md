# 第一次模拟训练 B 题


## 问题一：主要因素、函数关系与预测

### 1.1 数据预处理

将 2025 年 1 月至 2026 年 3 月共 15 个月数据合并为统一长表。修复自然时间戳：

$$
T_t = 
\begin{cases}
D_t + h_t, & h_t \in \{7,9,11,13,15,17,19,21,23\} \\
D_t + h_t + 24, & h_t \in \{1,3,5\}
\end{cases}
$$

| 指标 | 结果 |
|------|------|
| 合并记录 | 5460 行，455 个运行工作日 |
| 工作日完整性 | 无整日缺失，5 个单点缺失 |
| 训练目标（2025-01 ~ 2026-01） | 4747 点，均为正，偏度 7.13 |
| 目标分布 | 中位数 0.29，90% 分位 0.67，最大值 11.9 |

### 1.2 主要因素筛选

采用 **Spearman-FDR + 偏相关 + Elastic Net 稳定筛选** 联合方法：

$$
\min_{\beta_0,\beta} \left\{ \frac{1}{2n}\sum_{t=1}^{n}(z_t - \beta_0 - \sum_{j=1}^{p}x_{tj}\beta_j)^2 + \lambda\left[\frac{1-\alpha}{2}\sum_{j=1}^{p}\beta_j^2 + \alpha\sum_{j=1}^{p}|\beta_j|\right] \right\}
$$

入选 6 个主要因素：

| 因素 | 代表性动态特征 | 选择频率 | GAM 方向 | 稳健效应占比 | 删一因素 RMSE 增量 |
|------|---------------|:---:|:---:|:---:|:---:|
| **FILT. NTU** | 当前值 | 100% | 总体正向 | **60.04%** | **+0.083** |
| R/W NTU | 12h 滚动均值 | 50% | 总体正向 | 13.41% | -0.005 |
| R/W CLR | 12h 滚动均值 | 75% | 总体负向 | 10.87% | -0.008 |
| RIVER LEVEL | 12h 滞后 | 50% | 总体正向 | 8.96% | +0.016 |
| T/W FLOW | 12h 滚动均值 | 100% | 总体正向 | 5.96% | +0.010 |
| R/W FLOW | 6h 滚动均值 | 50% | 倒 U 形 | 0.77% | -0.001 |

### 1.3 GAM 解释模型

$$
z_t = \ln(1+y_t), \qquad z_t = \beta_0 + \sum_{j=1}^{6}s_j(u_{j,t}) + s_h(h_t) + s_d(d_t) + \gamma E_t + \varepsilon_t
$$

> 响应变量经滚动验证确定为 `log1p(NTU)` 高斯方案，训练期偏差解释率 **56.06%**。


### 1.4 模型验证与锁定


按**综合规则**（6.5 节）锁定模型：

> "GAM 的滚动平均 RMSE（0.4471）与最优模型 LightGBM（0.4340）的差距为 **3.0%**，小于预设的 **5% 容差带**；在性能接近时，优先锁定**可解释性更强**的 GAM 作为正式预测模型。"

因此，正式预测采用 **Selected GAM**。

### 1.5 2026年2月指定日期预测（GAM，NTU）

| 时刻 | 2026-02-01 | 2026-02-10 | 2026-02-20 |
|:---:|:---:|:---:|:---:|
| 07:00 | 0.3139 | 0.4027 | 0.2876 |
| 09:00 | 0.3775 | 0.3960 | 0.2980 |
| 11:00 | 0.3528 | 0.4032 | 0.2491 |
| 13:00 | 0.3303 | 0.4068 | 0.2809 |
| 15:00 | 0.3154 | 0.4120 | 0.3487 |
| 17:00 | 0.2770 | 0.4178 | 0.3251 |
| 19:00 | 0.2705 | 0.4105 | 0.3005 |
| 21:00 | 0.2740 | 0.3824 | 0.2598 |
| 23:00 | 0.2736 | 0.3868 | 0.3142 |
| 01:00 | 0.2705 | 0.4023 | 0.2934 |
| 03:00 | 0.2642 | 0.4111 | 0.2856 |
| 05:00 | 0.2704 | 0.3917 | 0.2860 |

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


### 为什么要改回 GAM？

| 对比维度 | GAM | LightGBM |
|----------|:---:|:---:|
| RMSE 差距 | 仅比最优高 **3.0%**（< 5% 容差带） | 最优 |
| 可解释性 | ✅ 输出部分效应曲线、置信带 | ❌ 黑箱 |
| 函数关系 | ✅ 直接给出 | ❌ 需 SHAP 间接推断 |
| 与解释模型一致性 | ✅ 同一模型 | ❌ 不同模型 |

**综合规则下，性能接近时优先锁定可解释性更强的 GAM。**
> 完整 336 个时点见 `output/question1/february_full_predictions.csv`


## 问题二：滤后水浊度的分布滞后 ARX 模型

### 2.1 模型结构

$$
y_t = c + \sum_{r=1}^{4}\alpha_r y_{t-r} + \sum_{j}\sum_{\ell \in L_j^*}\beta_{j\ell}x_{j,t-\ell} + \gamma^\top z_t + \varepsilon_t
$$

### 2.2 响应变量选择

| 方案 | 平均 RMSE | 平均 MAE | 结论 |
|------|:---:|:---:|:---:|
| 原始尺度（raw） | **0.221** | **0.084** | ✅ 更优 |
| 对数变换（log1p） | 0.244 | 0.096 | |

### 2.3 有效滞后集合

经 Elastic Net 稳定筛选（阈值 60%）：

| 输入变量 | 有效滞后 | 选择频率 |
|----------|:---:|:---:|
| R/W NTU（原水浊度） | 0h, 2h | 100% |
| R/W PH（原水 pH） | 8h | 100% |
| ALUM（矾投加量） | 2h | 100% |
| R/W FLOW（原水流量） | 12h | 80% |
| FILT. NTU 自回归 | AR(4) | — |

### 2.4 时滞参数

| 输入变量 | 开始作用时滞 | 峰值作用时滞 | 加权平均时滞 | 累计效应 |
|----------|:---:|:---:|:---:|:---:|
| R/W NTU | 0h | 0h | 0.86h | +0.0004 |
| R/W PH | 8h | 8h | 8.00h | +0.0183 |
| **ALUM** | **2h** | **2h** | **2.00h** | **+0.7300** |
| R/W FLOW | 12h | 12h | 12.00h | +0.0014 |

> 矾投加量累计效应最大（0.730 NTU），响应起点 2h，与实际工艺一致。

### 2.5 模型验证

| 模型 | 验证月 | MAE | RMSE | R² |
|------|--------|:---:|:---:|:---:|
| 拓展 ARX | 2025-10 | 0.109 | 0.217 | 0.618 |
| 拓展 ARX | 2025-11 | **0.026** | **0.030** | -11.122 |
| 拓展 ARX | 2025-12 | 0.134 | 0.421 | 0.609 |
| 拓展 ARX | 2026-01 | 0.066 | 0.218 | 0.480 |

**汇总**：平均 MAE = 0.084，平均 RMSE = 0.221

### 2.6 残差诊断

| 检验 | 滞后 | p值 | 结论 |
|------|:---:|:---:|:---|
| Ljung-Box | 6 | < 0.001 | 残差仍有自相关 |
| Ljung-Box | 12 | < 0.001 | 残差仍有自相关 |

尝试 ARMAX(p,0,1) 后 RMSE（0.310）反而高于 ARX（0.218），**不加 MA 项**，采用块 Bootstrap 处理残差相关性。


## 问题三：RTD 动态预测、残差学习与敏感性

### 3.1 混合动态模型

$$
y_{t+h} = \max\left\{0, \; y_{t+h}^{\text{RTD}} + \widehat{e}_{t+h}\right\}, \qquad h=1,2,\ldots,6
$$

**RTD 机理层**（Gamma 分布近似清水池停留时间分布）：

$$
V_t = a_0 + a_1 \frac{H_t - \bar{H}}{s_H}, \qquad \bar{\tau}_t = \frac{V_t}{Q_t/\text{median}(Q)+\varepsilon}
$$

$$
y_{t+h}^{\text{RTD}} = \sum_{r=0}^{K} w_{t+h,r} \cdot F_{t+h-r}^{\text{in}} \cdot \exp(-k \cdot r \cdot \Delta t)
$$

### 3.2 最终 RTD 参数

| 参数 | 估计值 | 含义 |
|------|--------|------|
| $K$ | 9 | 覆盖 18 小时历史 |
| $\nu$ | 1.0 | 接近完全混合 |
| $a_0$ | 5.058 | 基准有效容积 |
| $a_1$ | 1.400 | 水位-容积系数 |
| $k$ | 0.016 | 一阶衰减系数 |
| 平均停留时间 | 4.84h | 浊度通过清水池平均延迟 |

### 3.3 残差校正模型选择

| 步长 | 最优模型 | 验证 RMSE |
|:---:|:---:|:---:|
| 2h | RTD+XGBoost | 0.216 |
| 4h | **RTD+GRU** | **0.199** |
| 6h | **RTD+GRU** | **0.224** |
| 8h | RTD+XGBoost | 0.220 |
| 10h | **RTD+GRU** | **0.218** |
| 12h | RTD+XGBoost | 0.251 |

### 3.4 2026年2月指定日期预测（07:00起报，NTU）

| 日期 | 2h | 4h | 6h | 8h | 10h | 12h |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 2026-02-01 | 0.430 | 0.473 | 0.461 | 0.442 | 0.379 | 0.360 |
| 2026-02-10 | 0.592 | 0.453 | 0.380 | 0.480 | 0.606 | 0.534 |
| 2026-02-20 | 0.211 | 0.369 | 0.425 | 0.279 | 0.368 | 0.296 |

> 完整 126 个预测值见 `output/question3/specified_dates_07_to_19_forecasts.csv`

### 3.5 敏感性分析

沿工艺链传播扰动：**扰动 → 第二问 ARX → FILT.NTU → 第三问 RTD+残差 → 出厂 NTU**

| 扰动情景 | 响应起点 | 峰值步长 | 最大变化 | 局部敏感度 |
|---------|:---:|:---:|:---:|:---:|
| 原水浊度 +10%（6h 脉冲） | 2h | 4h | +0.0027 | 1.14×10⁻⁵ /% |
| 原水浊度 +1SD（6h 脉冲） | 2h | 4h | +0.0456 | 1.94×10⁻⁴ /SD |
| 投矾量 +10%（持续 12h） | 2h | 12h | +0.0133 | 6.68×10⁻¹ /% |
| 投矾量 -10%（持续 12h） | 2h | 12h | -0.0134 | 6.60×10⁻¹ /% |

> 投矾量敏感度远高于原水浊度，操作变量调整对出厂浊度影响更直接。


## 问题四三个代码结果对应的文件位置

| 代码结果 | 对应文件 | 路径 |
|----------|----------|------|
| **①** 各指标5%/95%分位数、组内熵权与收缩熵权；η留一月稳定性比较 | `risk_model_parameters.json`（分位数+熵权）<br>`eta_sensitivity.csv`（η比较）<br>`leave_one_month_stability.csv`（留一月检验） | `output/question4/risk_model_parameters.json`<br>`output/question4/eta_sensitivity.csv`<br>`output/question4/leave_one_month_stability.csv` |
| **②** 三个边界(c₁,c₂,c₃)、各日S_d/P_d/R_d及最终等级、保护规则触发天数 | `daily_risk_classification.csv`（各日S_d/P_d/R_d+等级）<br>`risk_model_parameters.json`（三个边界+保护阈值） | `output/question4/daily_risk_classification.csv`<br>`output/question4/risk_model_parameters.json` |
| **③** 2月各日Π_{d,g}分布、主等级G_d^*、置信度C_d、保守等级G_d^cons、边界风险日 | `february_uncertainty_summary.csv` | `output/question4/february_uncertainty_summary.csv` |

---

## 快速查看命令

```bash
# 查看三个边界和熵权
cat output/question4/risk_model_parameters.json

# 查看各日S_d/P_d/R_d
cat output/question4/daily_risk_classification.csv

# 查看2月不确定性
cat output/question4/february_uncertainty_summary.csv
```

## 关键决策汇总

| 决策点 | 结论 | 依据 |
|--------|------|------|
| 第一问响应变量 | **log1p(NTU)** | 滚动验证中 Gamma(0.373) vs log1p(0.280) |
| 第二问响应变量 | **原始 FILT.NTU** | 滚动验证中 raw(0.221) vs log1p(0.244) |
| 第二问是否加 MA | **否** | ARMAX(0.310) > ARX(0.218) |
| 第二问有效滞后 | R/W NTU(0,2h), R/W PH(8h), ALUM(2h), R/W FLOW(12h) | Elastic Net 稳定筛选 |
| 第三问 RTD 参数 | K=9, ν=1.0, a₀=5.058, a₁=1.400, k=0.016 | 滚动验证择优 |
| 第三问残差模型 | 2/8/12h→XGBoost, 4/6/10h→GRU | 分步长比较 |


## 输出文件索引

| 题目 | 文件 | 说明 |
|------|------|------|
| 问题一 | `output/question1/cleaned_long_table.csv` | 5460 行清洗后长表 |
| 问题一 | `output/question1/february_full_predictions.csv` | 2026-02 全月 336 个时点预测 |
| 问题一 | `output/question1/specified_dates_predictions.csv` | 指定日期 36 个时点预测 |
| 问题二 | `output/question2/selected_structure.csv` | AR阶数4、有效滞后集合 |
| 问题二 | `output/question2/lag_effect_summary.csv` | 各变量时滞参数与累计效应 |
| 问题二 | `output/question2/rolling_validation_metrics.csv` | 逐月验证指标 |
| 问题二 | `output/question2/arx_coefficients.csv` | 系数 + 块 Bootstrap 置信区间 |
| 问题三 | `output/question3/rtd_final_parameters.csv` | RTD 参数 |
| 问题三 | `output/question3/specified_dates_07_to_19_forecasts.csv` | 126 个预测值 |
| 问题三 | `output/question3/sensitivity_summary.csv` | 敏感性汇总 |
| 问题四 | `output/question4/daily_risk_classification.csv` | 2026年1-3月逐日风险分类 |
| 问题四 | `output/question4/march_2026_detailed_classification.csv` | 2026年3月31天详细分类 |


## 运行方式

从项目目录依次运行：

```bash
jupyter notebook question1.ipynb
jupyter notebook question2.ipynb
jupyter notebook question3.ipynb
jupyter notebook question4.ipynb
```