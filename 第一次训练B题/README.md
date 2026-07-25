# 第一次模拟训练 B 题：问题一

本目录只包含问题一的信息。完整建模代码为 [question1.ipynb](source/question1.ipynb)，原始数据位于 `data/`，运行结果位于 `output/question1/`。Notebook 已从头执行完毕，代码单元格均有输出且无报错。

## 结果文件说明

下面列出 `output/question1/` 当前每一个结果文件及其用途。

### 数据整理与质量控制

| 文件 | 内容 |
| --- | --- |
| [cleaned_long_table.csv](output/question1/cleaned_long_table.csv) | 2025-01 至 2026-03 的 5460 行统一长表；保留原值、清洗值、插补标记、自然时间戳、泵组合、事件与 Hampel 标记。 |
| [data_quality_by_month.csv](output/question1/data_quality_by_month.csv) | 各字段逐月的观测数、覆盖率、唯一值、最小值、最大值及缺失类型。 |
| [workday_timestamp_quality.csv](output/question1/workday_timestamp_quality.csv) | 455 个运行工作日逐日的 12 时点完整性、单点/多点缺失、重复时点和 2 小时间隔检查。 |
| [target_distribution.csv](output/question1/target_distribution.csv) | 训练目标 `NTU` 的样本量、分位数、均值、标准差、偏度和正值检查。 |
| [target_distribution.png](output/question1/target_distribution.png) | 原始 `NTU` 与 `log1p(NTU)` 的分布对比图。 |

### 因素筛选与共线性

| 文件 | 内容 |
| --- | --- |
| [factor_precheck.csv](output/question1/factor_precheck.csv) | 连续候选因素的观测数、唯一值、众数占比、1%–99% 范围及近常量剔除结果。 |
| [spearman_partial_fdr.csv](output/question1/spearman_partial_fdr.csv) | 所有动态特征的 Spearman 相关、控制月份/小时/趋势后的残差相关及 BH-FDR 结果。 |
| [correlation_clusters.csv](output/question1/correlation_clusters.csv) | 按绝对 Spearman 相关不低于 0.80 得到的候选动态特征相关簇。 |
| [elastic_net_tuning_by_fold.csv](output/question1/elastic_net_tuning_by_fold.csv) | 各滚动筛选折的 Elastic Net 最优 `alpha`、`l1_ratio` 和对数尺度验证 RMSE。 |
| [elastic_net_stability.csv](output/question1/elastic_net_stability.csv) | 动态特征选择频率、平均标准化系数、系数方向稳定性及相关检验结果。 |
| [factor_stability.csv](output/question1/factor_stability.csv) | 原始因素层面的滚动选择频率和综合稳定分数。 |
| [selected_representative_features.csv](output/question1/selected_representative_features.csv) | 最终 6 个主要因素及每个因素唯一的代表性动态特征。 |
| [selected_feature_vif.csv](output/question1/selected_feature_vif.csv) | 最终代表性特征的 VIF，用于复核共线性。 |

### GAM 规格、函数关系与影响程度

| 文件 | 内容 |
| --- | --- |
| [gam_specification_by_fold.csv](output/question1/gam_specification_by_fold.csv) | Gamma-对数链接与 `log1p` 高斯 GAM 在不同惩罚和趋势规格下的逐折结果。 |
| [gam_specification_summary.csv](output/question1/gam_specification_summary.csv) | GAM 候选规格的滚动平均/波动误差及最终排序。 |
| [gam_fit_summary.csv](output/question1/gam_fit_summary.csv) | 最终解释 GAM 的偏差解释率、总有效自由度、AIC、AICc 和 GCV。 |
| [gam_partial_effects.csv](output/question1/gam_partial_effects.csv) | 主要因素的部分效应、95% 置信带、取值网格和样本密度。 |
| [gam_partial_effects.png](output/question1/gam_partial_effects.png) | 部分效应曲线、95% 置信带和样本密度图。 |
| [gam_effect_summary.csv](output/question1/gam_effect_summary.csv) | 作用方向、有效自由度、近似显著性、稳健效应跨度和相对跨度占比。 |
| [gam_curve_stability.csv](output/question1/gam_curve_stability.csv) | 不同训练截止月份下曲线与最终曲线的相关性和方向一致性。 |
| [gam_concurvity.csv](output/question1/gam_concurvity.csv) | 用其他因素贡献解释当前因素贡献得到的近似共曲率。 |
| [leave_one_factor_out.csv](output/question1/leave_one_factor_out.csv) | 每个因素逐月删一后的 GAM RMSE 及相对完整模型的增量。 |
| [factor_importance.csv](output/question1/factor_importance.csv) | 结合 GAM 稳健跨度占比与删一因素 RMSE 增量的因素级排序。 |
| [factor_importance.png](output/question1/factor_importance.png) | GAM 稳健跨度占比和删一因素 RMSE 增量的并列图。 |

### 模型诊断、拓展模型与 SHAP

| 文件 | 内容 |
| --- | --- |
| [gam_training_residuals.csv](output/question1/gam_training_residuals.csv) | 最终解释 GAM 在训练期的拟合值与原尺度残差。 |
| [gam_residual_diagnostics.csv](output/question1/gam_residual_diagnostics.csv) | Ljung–Box、AR(1) 残差相关系数、时间块长度和区间方法。 |
| [gam_residual_timeseries.png](output/question1/gam_residual_timeseries.png) | GAM 残差时间序列。 |
| [gam_residual_acf.png](output/question1/gam_residual_acf.png) | GAM 残差 ACF 及显著性界限。 |
| [extension_validation_metrics.csv](output/question1/extension_validation_metrics.csv) | 基础与阶段性变量拓展模型在完全相同可观测样本上的逐月验证指标。 |
| [extension_effects.csv](output/question1/extension_effects.csv) | `ALUM`、pH、`CL2`、`F/RIDE` 和泵工况的条件效应方向与近似显著性。 |
| [lightgbm_shap_feature_importance.csv](output/question1/lightgbm_shap_feature_importance.csv) | 真实 LightGBM 各输入特征的平均绝对 SHAP 值。 |
| [lightgbm_shap_factor_importance.csv](output/question1/lightgbm_shap_factor_importance.csv) | 按原始因素汇总的 SHAP 占比、依赖方向及与 GAM 的方向对照。 |
| [lightgbm_shap_dependence.png](output/question1/lightgbm_shap_dependence.png) | 6 个主要因素的 SHAP 依赖散点和分位箱中位趋势。 |

### 验证、外部检验与正式预测

| 文件 | 内容 |
| --- | --- |
| [model_validation_metrics.csv](output/question1/model_validation_metrics.csv) | 2025-09 至 2026-01 五个滚动整月中三模型的 MAE、RMSE、R² 和高浊度 MAE。 |
| [model_validation_summary.csv](output/question1/model_validation_summary.csv) | 三模型滚动指标的均值与标准差，并据此锁定正式预测模型。 |
| [rolling_validation_predictions.csv](output/question1/rolling_validation_predictions.csv) | 五个滚动月的逐时点实测值、高浊度标记和三模型预测。 |
| [rolling_validation.png](output/question1/rolling_validation.png) | 五个滚动验证月的实测与三模型预测时序图。 |
| [march_external_predictions.csv](output/question1/march_external_predictions.csv) | 锁模后 2026-03 的逐时点实测值和三模型外部预测。 |
| [march_external_metrics.csv](output/question1/march_external_metrics.csv) | 锁模后 2026-03 的三模型外部检验指标。 |
| [model_lock_and_uncertainty.csv](output/question1/model_lock_and_uncertainty.csv) | 最终模型、GAM 规格、残差相关、区间方法、训练窗口和无目标滞后声明。 |
| [february_full_predictions.csv](output/question1/february_full_predictions.csv) | 2026-02 全月 336 个时点的点预测、95% 时间块 Bootstrap 区间和模型名。 |
| [february_prediction.png](output/question1/february_prediction.png) | 2026-02 全月点预测和 95% 区间图。 |
| [specified_dates_predictions.csv](output/question1/specified_dates_predictions.csv) | 2 月 1、10、20 日各 12 个原表时点，共 36 个正式预测结果。 |

### 汇总与清单

| 文件 | 内容 |
| --- | --- |
| [question1_results.xlsx](output/question1/question1_results.xlsx) | 当前完整运行结果的 13 张关键表汇总工作簿。 |
| [result_manifest.csv](output/question1/result_manifest.csv) | Notebook 应生成的模型结果文件及字节数核验清单。 |

## 题目口径

问题一要求筛选影响自来水浊度 `NTU` 的主要因素，解释作用机制，建立函数关系，并预测
2026 年 2 月 1、10、20 日浊度。题面未指定每天的单一时刻，因此按附件每天原有的
12 个两小时时点输出，共 36 个结果。

运行工作日从当日 07:00 到次日 05:00。自然时间戳为

$$
T=
\begin{cases}
D+h, & h\ge 7,\\
D+24+h, & h<7.
\end{cases}
$$

01:00、03:00、05:00 在时滞计算中归入下一自然日，正式结果仍保留原工作日标签和原表顺序。

## 完整建模流程与 module 对应

| module 要求 | 实现情况 |
| --- | --- |
| 合并、日期修复、原值/清洗值、缺失标记 | 已完成；长表覆盖 2025-01 至 2026-03。 |
| 工作日 12 时点、整日/单点缺失和重复检查 | 已完成；逐日清单见 `workday_timestamp_quality.csv`。 |
| 单点线性、稳定双点 PCHIP、结构性缺失不长插 | 已完成；仅在月内自然时间连续的 1—2 点缺口插补。 |
| 泵组合标准化、泵数、泵号和事件标签 | 已完成。 |
| 0、2、4、6、8、10、12 小时时滞及滚动/差分 | 已完成。 |
| Spearman-FDR、偏相关、相关聚类和 VIF | 已完成。 |
| 滚动 Elastic Net 稳定筛选及每因素一个代表特征 | 已完成。 |
| Gamma-对数链接与 `log1p` 高斯 GAM 比较 | 已完成；按整月滚动误差选择后者。 |
| 周期时间项、部分效应、置信带、EDF、显著性、偏差解释率 | 已完成。 |
| 共曲率和不同训练截止月的曲线稳定性 | 已完成。 |
| 同一可观测样本上的阶段性变量拓展模型 | 已完成；结果不稳定，因此不列为稳定主要因素。 |
| 稳健效应跨度、相对占比、删一因素 RMSE 增量 | 已完成。 |
| 真实 LightGBM-SHAP 因素级交叉核对 | 已完成，没有使用后备 GBDT 或置换重要性。 |
| 残差时序、ACF、Ljung–Box 和相关修正 | 已完成；采用移动时间块残差 Bootstrap 区间。 |
| 多月滚动验证、高浊度 MAE、1 月模拟和 3 月锁模外检 | 已完成。 |
| 2 月全月预测和指定 36 个时点 | 已完成；正式模型没有使用目标 `NTU` 自身滞后。 |

## 数据质量结果

- 合并记录：5460 行，455 个运行工作日。
- 工作日完整性：无整日缺失、5 个单点缺失、无多点缺失、无重复时间戳。
- 局部插补：`RIVER LEVEL` 18 点、`R/W FLOW` 7 点、`R/W NTU` 1 点、`R/W CLR` 1 点、
  `C/W WELL LEVEL` 2 点、`CLR` 2 点、`CL2` 1 点、`ALUM` 1 点、`T/W FLOW` 7 点。
- 2025-01 至 2026-01 的已知训练目标为 4747 点；2026-02 待预测 336 点；2026-03 外检 372 点。
- 训练目标均为正，偏度为 7.132，明显右偏；中位数 0.29，90% 分位 0.67，最大值 11.9。

## 主要因素与函数关系

`CLR` 在训练期有 99.29% 的观测等于 5，1%–99% 分位范围为 0，已在动态筛选前按近常量
规则剔除。滚动 Elastic Net 从其余变量中保留稳定分数最高的 6 个因素。解释 GAM 选定
`log1p(NTU)` 高斯方案、平滑惩罚 15、不加入长期趋势，训练期偏差解释率为 0.5606。

解释模型为

$$
z_t=\ln(1+y_t),
$$

$$
z_t=\beta_0+\sum_{j=1}^{6}f_j(u_{j,t})
+f_h(h_t)+f_s(d_t)+\gamma E_t+\varepsilon_t.
$$

| 因素 | 代表性动态特征 | 因素选择频率 | GAM 条件关系 | 稳健跨度占比 | 删一因素平均 RMSE 增量 |
| --- | --- | ---: | --- | ---: | ---: |
| `FILT. NTU` | 当前值 | 100% | 总体正向 | 60.04% | 0.08318 |
| `R/W NTU` | 12 小时滚动均值 | 50% | 总体正向 | 13.41% | -0.00515 |
| `R/W CLR` | 12 小时滚动均值 | 75% | 总体负向 | 10.87% | -0.00790 |
| `RIVER LEVEL` | 12 小时滞后值 | 50% | 总体正向 | 8.96% | 0.01610 |
| `T/W FLOW` | 12 小时滚动均值 | 100% | 总体正向 | 5.96% | 0.01013 |
| `R/W FLOW` | 6 小时滚动均值 | 50% | 倒 U 形/中间高 | 0.77% | -0.00100 |

`FILT. NTU` 是最稳定且不可替代性最高的因素。它是出厂端之前最接近目标的水质状态，
其正向关系具有清晰的工艺传递含义。`R/W NTU` 的 12 小时滚动水平和 `RIVER LEVEL` 的
12 小时滞后可能反映原水颗粒负荷与水文条件沿处理链传递；`T/W FLOW` 与 `R/W FLOW`
反映处理负荷、停留时间和混合状态；`R/W CLR` 还可能混合原水状态与投药响应。

代表特征的 VIF 为 1.07—4.55，未超过常用的 5；但 `R/W NTU`、`R/W CLR`、`R/W FLOW`
和 `T/W FLOW` 的近似共曲率约为 0.56—0.59，表明它们共享部分工况信息。因此
`R/W NTU` 和 `R/W CLR` 虽有较大条件效应跨度，删一因素 RMSE 增量为负，不能称为不可替代。
除 `R/W FLOW` 外，各因素在不同训练截止月的曲线方向均保持一致；`R/W FLOW` 的曲线相关性
较低，应按“可能存在区间效应”表述。

LightGBM-SHAP 同样把 `FILT. NTU` 排在首位，因素级 SHAP 占比为 51.33%；随后为
`RIVER LEVEL` 20.97% 和 `R/W CLR` 9.80%。GAM 与 SHAP 对 `FILT. NTU`、`RIVER LEVEL`、
`R/W NTU` 和 `R/W CLR` 的总体方向一致；`R/W FLOW` 在 SHAP 中总体正向、GAM 中呈倒 U 形，
说明交互或共线性会影响局部方向，因此正文以 GAM 条件函数为主、SHAP 仅作交叉核对。

所有方向均表示控制其他因素和时间项后的统计关联，不构成严格因果结论。

## 阶段性变量拓展模型

拓展模型加入 `ALUM`、`R/W PH`、`PH`、`CL2`、`F/RIDE` 及泵工况，并在完全相同的真实
可观测样本上与基础模型比较。共同样本主要从 2025-11 开始，短训练窗不足以识别年周期，
因此两种模型都保留小时周期但不拟合年周期和长期趋势。

| 验证月 | 基础模型 RMSE | 拓展模型 RMSE | 结论 |
| --- | ---: | ---: | --- |
| 2025-12 | 0.3376 | 0.3657 | 拓展模型反而变差 |
| 2026-01 | 0.2165 | 0.2050 | 拓展模型小幅改善 |

增量没有跨月稳定下降，因此这些阶段性变量只说明可能存在工况依赖性，不列为稳定主要因素；
由于 2 月 `F/RIDE` 也并非整月完整，拓展模型不用于正式预测。

## 模型验证与锁模

三种模型在 2025-09 至 2026-01 五个完整月份滚动验证，均不使用目标 `NTU` 的滞后。

| 模型 | 平均 MAE | MAE 标准差 | 平均 RMSE | RMSE 标准差 | 平均高浊度 MAE |
| --- | ---: | ---: | ---: | ---: | ---: |
| LightGBM | 0.2413 | 0.1336 | **0.4340** | **0.3103** | 0.6476 |
| 选定 GAM | 0.2315 | 0.1773 | 0.4471 | 0.4368 | 0.6834 |
| Dynamic Elastic Net | **0.2308** | **0.1213** | 0.4896 | 0.5224 | **0.6127** |

按预先规定的滚动平均 RMSE，正式预测模型锁定为 LightGBM。最接近 2 月整月缺失情形的
2026-01 验证中，LightGBM 的 MAE/RMSE/R² 为 0.1276/0.1952/0.1097；该月 GAM 的
RMSE 为 0.1760，但不能用单月结果推翻已规定的多月平均规则。

GAM 残差 Ljung–Box 在 6、12、24 个两小时间隔均显著，AR(1) 残差相关约为 0.787。
因此不把残差当作独立白噪声，正式区间使用长度 12 个采样点（约 24 小时）的移动时间块
残差 Bootstrap。

模型锁定后在 2026-03 外检：

| 模型 | MAE | RMSE | R² |
| --- | ---: | ---: | ---: |
| LightGBM（已锁定） | 0.2804 | 0.3200 | -1.9622 |
| Dynamic Elastic Net | 0.2844 | 0.3257 | -2.0683 |
| 选定 GAM | 0.3332 | 0.3820 | -3.2212 |

三种模型外检 R² 均为负，说明 3 月相对训练期存在明显分布漂移。3 月只用于锁模后检验，
没有反向参与模型选择或参数调整。

## 2026 年 2 月指定日期预测

下表为锁定的 LightGBM 点预测，单位为 NTU。每个点的 95% 时间块 Bootstrap
区间见 [specified_dates_predictions.csv](output/question1/specified_dates_predictions.csv)。

| 原表时刻 | 2026-02-01 | 2026-02-10 | 2026-02-20 |
| --- | ---: | ---: | ---: |
| 07:00 | 0.312595 | 0.421189 | 0.282528 |
| 09:00 | 0.407345 | 0.435753 | 0.320453 |
| 11:00 | 0.357939 | 0.448547 | 0.256341 |
| 13:00 | 0.364775 | 0.461660 | 0.329218 |
| 15:00 | 0.305954 | 0.460315 | 0.373468 |
| 17:00 | 0.287038 | 0.460315 | 0.316824 |
| 19:00 | 0.285235 | 0.463314 | 0.303727 |
| 21:00 | 0.284431 | 0.459895 | 0.237957 |
| 23:00 | 0.292655 | 0.462676 | 0.262880 |
| 01:00 | 0.300931 | 0.406233 | 0.253379 |
| 03:00 | 0.299347 | 0.404579 | 0.258437 |
| 05:00 | 0.305661 | 0.414533 | 0.258437 |

2 月全月 336 个点见 [february_full_predictions.csv](output/question1/february_full_predictions.csv)。

## 运行方式与依赖

从项目目录打开并从头运行 [question1.ipynb](source/question1.ipynb)。Notebook 会自动定位
`data/`，重建第一问的 CSV、PNG 和结果清单。

核心依赖：

```text
numpy
pandas
scipy
matplotlib
scikit-learn
statsmodels
pygam
lightgbm
shap
openpyxl
xlrd>=2.0
```
