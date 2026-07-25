# 第一次模拟训练 B 题：问题一

本目录当前只说明问题一。建模代码为 [question1.ipynb](source/question1.ipynb)，原始数据位于 `data/`，运行结果位于 `output/question1/`。

## 题目要求与输出口径

问题一原文为：

> 建立数学模型进行定量分析，筛选影响自来水浊度（NTU）的主要因素，解释各因素的作用机制，并建立主要因素之间的函数关系，通过预测附件中 2026 年 2 月 1 日、2 月 10 日、2 月 20 日的水浊度来检验模型效果。

本文将附件字段 `NTU` 解释为待预测的出厂水浊度。题面没有指定三个日期内的具体钟点，因此按附件每天原有的 12 个记录时点逐点输出，共形成 36 个预测值。原表每个工作日从 07:00 记录至次日 05:00，其中 01:00、03:00、05:00 在时滞计算中归入下一自然日，但最终答案仍保持原工作日标签与原表顺序。

## 核心结果快速入口

- [question1_results.xlsx](output/question1/question1_results.xlsx)：当前第一问核心结果的汇总工作簿。
- [specified_dates_predictions.csv](output/question1/specified_dates_predictions.csv)：2 月 1、10、20 日共 36 个指定时点的三模型预测和当前提交预测。
- [model_validation_metrics.csv](output/question1/model_validation_metrics.csv)：2026 年 1 月整月时序留出验证指标。
- [selected_representative_features.csv](output/question1/selected_representative_features.csv)：当前筛选出的主要因素及代表性动态特征。
- [gam_effect_summary.csv](output/question1/gam_effect_summary.csv)：GAM 条件关系方向与稳健跨度。
- [gam_partial_effects.png](output/question1/gam_partial_effects.png)：7 个主要因素的 GAM 条件函数曲线。

> 当前结果属于第一问的阶段性完整运行结果，但尚未覆盖 `module/第一问建模过程.docx` 规定的全部检验。特别是当前使用轻量 GBDT 后备模型而非正式 LightGBM，置换重要性还存在预测尺度未反变换的问题，因此不能把现有“因素重要性”文件作为正式结论。

## 结果文件说明

| 结果文件 | 内容与用途 |
| --- | --- |
| [cleaned_long_table.csv](output/question1/cleaned_long_table.csv) | 2025 年 1 月至 2026 年 3 月合并、统一字段并清洗后的 5460 行建模长表；包含工作日、原表时刻、自然时间戳、来源信息、缺失标记、事件标记和 Hampel 异常标记。 |
| [data_quality.csv](output/question1/data_quality.csv) | 各字段的总体非空数、缺失率和唯一值数；当前没有 module 要求的逐月取值范围和具体异常日期清单。 |
| [timestamp_quality_by_month.csv](output/question1/timestamp_quality_by_month.csv) | 逐月行数、工作日数、重复时间戳数和非 2 小时间隔数，用于检查时间序列连续性。 |
| [spearman_dynamic_features.csv](output/question1/spearman_dynamic_features.csv) | 候选动态特征与 `NTU` 的 Spearman 系数、样本量、原始 p 值及 BH-FDR 校正结果，只用于相关性初筛。 |
| [elastic_net_stability.csv](output/question1/elastic_net_stability.csv) | 5 个递增训练截止月份下，Elastic Net 对各动态特征的选择频率、平均标准化系数和符号稳定性。 |
| [selected_representative_features.csv](output/question1/selected_representative_features.csv) | 7 个当前主要因素各自保留的代表性当前值、时滞项或滚动特征。 |
| [january_validation_predictions.csv](output/question1/january_validation_predictions.csv) | 2026 年 1 月 372 个时点的实测 `NTU` 与 Elastic Net、GAM、轻量 GBDT 的逐点预测。 |
| [model_validation_metrics.csv](output/question1/model_validation_metrics.csv) | 三类模型在 2026 年 1 月整月时序留出集上的样本数、MAE、RMSE 和样本外 R²。 |
| [january_validation.png](output/question1/january_validation.png) | 2026 年 1 月实测值与当前最优模型预测值的时间序列对比图。 |
| [february_full_predictions.csv](output/question1/february_full_predictions.csv) | 2026 年 2 月全月 336 个时点的三模型预测；`submitted_prediction` 是当前阶段锁定模型的预测列。 |
| [specified_dates_predictions.csv](output/question1/specified_dates_predictions.csv) | 从 2 月全月结果中提取的三个指定工作日、每天 12 个时点的预测，是题面要求的直接结果。 |
| [march_external_metrics.csv](output/question1/march_external_metrics.csv) | 模型锁定后在 2026 年 3 月外部测试集上的三模型误差，用于检查跨月分布漂移。 |
| [gam_partial_effects.csv](output/question1/gam_partial_effects.csv) | 其余变量固定为训练中位数时，各主要因素在自身 5%–95% 样本区间内的条件预测曲线数值。 |
| [gam_partial_effects.png](output/question1/gam_partial_effects.png) | 7 个主要因素的 GAM 条件函数曲线图；当前图没有置信带和样本密度。 |
| [gam_effect_summary.csv](output/question1/gam_effect_summary.csv) | 各条件函数的总体方向、原 NTU 尺度稳健跨度和曲线单调性系数。 |
| [factor_permutation_importance.csv](output/question1/factor_permutation_importance.csv) | 当前树模型的因素级置换重要性。代码直接把对数尺度模型输出与原 NTU 比较，尺度不一致，当前数值无效，暂不引用。 |
| [factor_importance.png](output/question1/factor_importance.png) | 上述置换重要性条形图；继承同一尺度错误，暂不用于论文。 |
| [question1_results.xlsx](output/question1/question1_results.xlsx) | 当前核心结果汇总，含指定日期预测、模型验证、外部检验、主要因素和 GAM 曲线等工作表；其中“因素重要性”工作表暂不可靠。 |

## 当前建模结果

### 数据口径

- 合并记录数：5460。
- 工作日数：455。
- `NTU` 已知观测数：5119。
- 2026 年 2 月待预测数：336。
- 正式预测模型没有使用目标 `NTU` 自身的滞后项，只使用当前或过去可获得的解释变量，避免整月递归预测误差。

### 当前函数模型

当前 Notebook 采用对数变换高斯加性模型，没有完成 Gamma 对数链接方案的对照：

$$
z_t=\ln(1+\mathrm{NTU}_t)
$$

$$
z_t=\beta_0+\sum_{j=1}^{m}s_j(u_{j,t})
+\beta_h^\top H_t+\beta_d^\top D_t+\beta_TT_t+\varepsilon_t
$$

其中 `u` 表示筛选后的代表性动态特征，`H` 和 `D` 分别表示小时、年内周期项，`T` 表示长期趋势。各因素与 `NTU` 的具体关系由 [gam_partial_effects.csv](output/question1/gam_partial_effects.csv) 和 [gam_partial_effects.png](output/question1/gam_partial_effects.png) 给出，不应把非线性曲线简化为单个线性系数。

### 主要因素、方向与当前影响跨度

`lag6` 表示滞后 6 个采样点，即 12 小时；`roll3` 表示最近 3 个采样点，即 6 小时窗口。下表“跨度”是变量在自身主要样本区间内变化时，GAM 条件预测值在原 NTU 尺度上的 5%–95% 变化范围；“占比”是将这 7 个跨度归一化后的当前近似比较值。它们不是因果系数，也还不是 module 要求的删除因素 RMSE 增量。

| 因素 | 代表性动态特征 | 选择频率 | 当前条件关系 | 条件预测跨度 | 跨度占比 |
| --- | --- | ---: | --- | ---: | ---: |
| `FILT. NTU` | 当前值 | 100% | 整体上升 | 0.3122 | 56.32% |
| `R/W CLR` | 6 小时滚动均值 | 100% | 整体下降 | 0.0680 | 12.26% |
| `R/W NTU` | 12 小时滞后值 | 40% | 非线性、区间性 | 0.0463 | 8.35% |
| `T/W FLOW` | 12 小时滞后值 | 100% | 非线性、区间性 | 0.0390 | 7.03% |
| `C/W WELL LEVEL` | 6 小时滚动标准差 | 40% | 整体上升 | 0.0378 | 6.81% |
| `RIVER LEVEL` | 6 小时滚动标准差 | 80% | 非线性、区间性 | 0.0285 | 5.14% |
| `R/W FLOW` | 6 小时滚动均值 | 80% | 非线性、区间性 | 0.0227 | 4.09% |

当前结果表明 `FILT. NTU` 是最强的预测因素。其可能机制是滤后水作为出厂水的直接上游水质状态，会随清水池停留、混合和后续工艺传递至出厂端。`R/W NTU` 的 12 小时滞后关系可能反映原水颗粒负荷沿处理链传递；`R/W FLOW`、`T/W FLOW` 和清水池水位波动可能通过处理负荷、停留时间和混合状态影响出厂浊度；河流水位波动可能代理水源水文条件变化。

`R/W CLR` 当前呈条件下降关系，更可能混合了药剂调整、工况响应和共线性影响，不能解释成“原水色度上升会导致出厂浊度下降”。所有方向均是控制当前模型其他变量与时间项后的统计关联，不构成严格因果结论。

### 2026 年 1 月时序留出验证

当前代码只完成了 2025 年 1–12 月训练、2026 年 1 月整月留出的单次验证，不能替代 module 要求的多个滚动月份误差均值和波动性。

| 模型 | MAE | RMSE | 样本外 R² |
| --- | ---: | ---: | ---: |
| 轻量 GBDT 后备模型 | **0.1119** | **0.1732** | **0.2988** |
| 动态 Elastic Net | 0.1469 | 0.1922 | 0.1367 |
| GAM | 0.1503 | 0.2191 | -0.1217 |

按这一个留出月的 RMSE，当前 Notebook 暂时选择轻量 GBDT 后备模型生成 2 月预测。由于尚未使用正式 LightGBM，也未完成多个滚动月份验证，因此这里应称为“当前阶段模型”，不宜称为完全按 module 锁定的最终模型。

### 2026 年 3 月锁模后外部检验

| 模型 | MAE | RMSE | 样本外 R² |
| --- | ---: | ---: | ---: |
| 动态 Elastic Net | 0.2860 | 0.3272 | -2.0961 |
| GAM | 0.5354 | 0.5731 | -8.5016 |
| 轻量 GBDT 后备模型 | 0.2968 | 0.3371 | -2.2875 |

三个模型的外部 R² 均为负，说明 2026 年 3 月存在明显分布漂移。3 月数据没有参与变量筛选、调参或当前模型选择。

### 2026 年 2 月指定日期预测

下表为当前轻量 GBDT 后备模型的预测值，单位为 NTU。原表的 01:00、03:00、05:00 实际属于下一自然日。

| 原表时刻 | 2026-02-01 | 2026-02-10 | 2026-02-20 |
| --- | ---: | ---: | ---: |
| 07:00 | 0.361283 | 0.405321 | 0.320357 |
| 09:00 | 0.382982 | 0.405321 | 0.320357 |
| 11:00 | 0.382982 | 0.405321 | 0.320357 |
| 13:00 | 0.364815 | 0.405321 | 0.326820 |
| 15:00 | 0.361283 | 0.405321 | 0.354402 |
| 17:00 | 0.358170 | 0.405321 | 0.344487 |
| 19:00 | 0.358170 | 0.405321 | 0.344487 |
| 21:00 | 0.358170 | 0.405321 | 0.323385 |
| 23:00 | 0.358170 | 0.405321 | 0.320357 |
| 01:00 | 0.358170 | 0.405321 | 0.267025 |
| 03:00 | 0.358170 | 0.405321 | 0.267025 |
| 05:00 | 0.358170 | 0.405321 | 0.267025 |

三个候选模型的全部 36 个结果见 [specified_dates_predictions.csv](output/question1/specified_dates_predictions.csv)，2 月全月结果见 [february_full_predictions.csv](output/question1/february_full_predictions.csv)。

## 与第一问 module 的对应情况

| module 要求的结果 | 当前状态 | 当前证据或尚缺内容 |
| --- | --- | --- |
| 清洗长表、自然时间和质量控制 | 部分完成 | 已有长表、总体字段质量和逐月时间质量；尚缺逐月取值范围、具体整日/单点异常日期、原始值与清洗值并存、PCHIP 规则及完整泵组合变量。 |
| Gamma GAM 与对数高斯 GAM 比较 | 未完成 | 当前只实现对数变换高斯加性模型和 smearing 反变换，没有两种分布方案的月块验证及残差对照。 |
| 相关、时滞、共线性和稳定筛选 | 部分完成 | 已有 Spearman、FDR 和 Elastic Net 稳定表；尚缺偏相关/残差相关、相关聚类、VIF，候选时滞也缺少 module 指定的 8、10 小时。 |
| 最终主要因素及代表性动态特征 | 当前已生成 | 已得到 7 个当前因素及选择频率，但因共线性和完整滚动验证尚未补齐，应称为“当前筛选结果”。 |
| GAM 函数关系及作用机制 | 部分完成 | 已有条件函数曲线、方向和跨度；尚缺置信带、样本密度、有效自由度、显著性、偏差解释率、共曲率和跨截止月份曲线稳定性。 |
| 阶段性变量拓展解释模型 | 未完成 | 尚未在同一可观测样本上检验 `ALUM、PH、CL2、泵工况、F/RIDE` 的额外解释力。 |
| 影响程度综合排序 | 部分完成 | 已有原 NTU 尺度条件预测跨度和本 README 的归一化占比；尚缺删除因素后的滚动 RMSE 增量及基于完整证据的综合排序。 |
| LightGBM-SHAP 交叉核验 | 未完成 | 当前是轻量 GBDT 置换重要性，不是 LightGBM-SHAP；现有置换重要性还存在尺度错误。 |
| GAM 残差与结构诊断 | 未完成 | 尚缺残差时序图、ACF、Ljung–Box、是否需要 AR(1) 误差、时间块 Bootstrap 等结果。 |
| 多滚动月份及高浊度验证 | 未完成 | 当前只有 2026 年 1 月单次留出和 3 月外部检验；尚缺多个滚动月份误差均值/波动性、分月误差和高浊度样本 MAE。 |
| 三个指定日期共 36 个预测值 | 当前已生成 | 已先预测 2 月全月，再按附件每天 12 个原表时点提取三个工作日；预测值仍需在完整 module 流程完成后重新锁模生成。 |

## 正式提交前的补充顺序

1. 补齐 8、10 小时时滞、偏相关、相关聚类和 VIF，再重新确认主要因素。
2. 比较 Gamma 对数链接 GAM 与对数变换高斯 GAM，并补充置信带、有效自由度、共曲率和残差诊断。
3. 在相同可观测样本上建立阶段性变量拓展模型，判断药剂、pH 和泵工况是否有稳定增量。
4. 计算删除每个因素后的滚动 RMSE 增量，并正确实现 LightGBM-SHAP 因素级对照。
5. 完成多个滚动月份、分月和高浊度样本验证后重新选择模型，再更新 2 月全月及三个指定日期预测。

## 运行方式与依赖

从头运行 [question1.ipynb](source/question1.ipynb) 即可重新生成 `output/question1/` 中的当前结果。Notebook 会从当前目录向上自动定位项目根目录，不依赖个人绝对路径。

核心依赖：

```text
numpy
pandas
scipy
matplotlib
openpyxl
xlrd>=2.0
```

若要严格完成 module 规定的 LightGBM-SHAP 交叉核验，还需要安装并实际调用：

```text
lightgbm
shap
```
