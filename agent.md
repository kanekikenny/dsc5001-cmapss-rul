# DSC5001 项目成员 A 的任务

以本地正式提案 `Team-LoveAC1-Proposal.pdf` 第 2–4 节和课程说明 `DSC5001_Project instruction.pdf` 为依据。实验命令见 [README](README.md)，已完成事项和版本差异见 [进度记录](progress.md)。

## 研究与分工

研究在完整 FD002 发动机寿命轨迹有限时，加入 FD001 数据是否降低目标域 RUL 预测误差，以及收益如何随目标训练发动机数量变化。三组采用随机森林回归。

| 方案标识 | 训练数据 | 负责人 |
| --- | --- | --- |
| `source_only`（A1） | FD001 官方训练集 | A。用同一个模型评估 FD001 和 FD002 官方测试集。 |
| `target_only`（A2） | 每档每次从 FD002 官方训练集抽取的完整发动机轨迹 | A。每次独立拟合，在 FD002 官方测试集评价。 |
| `source_target` | FD001 官方训练集加上 A2 同档同次的 FD002 发动机 | B。复用共用流程，在 FD002 官方测试集评价。 |

A 已完成数据、标签、特征、发动机分组、重复抽样、端点评价和两组基线。汇报中 A 负责研究问题、数据和设计，并汇集两人的实验源代码到课程附录。B 负责联合训练、学习曲线、迁移收益和波动分析、结果汇报及最终幻灯片。

## 共用实验口径

- 发动机按 `(subset, split, engine_id)` 区分，轨迹内按周期排列。完整训练轨迹标签为失效周期减当前周期，保留原始周期数。输入为当前周期、3 个工况变量、21 个传感器读数，以及近 10 个周期内各传感器的均值和总体标准差。短历史使用已观测的部分。
- FD002 的 5、10、20 台档各抽样 10 次。名单内的 `role` 是组内验证分工。验证时只用目标名单的 `train` 角色参加拟合，`validation` 在各自失效周期 60% 处向下取整，截断后预测。正式 A2 使用同组全部名单重新拟合。B 使用相同的目标发动机和分组。
- 官方测试每台发动机在最后观测周期预测一次，匹配官方 RUL，单位为周期。FD001 有 100 个端点，FD002 有 259 个。三组在同一 FD002 端点集上按发动机等权计算 MAE 和 RMSE。固定源域模型另在 FD001 得到域内参照。
- B 按 `budget,repeat` 配对计算 `target_only` 误差减去 `source_target` 误差。分别报告两种指标的收益和重复抽样波动。

## 交接文件

| 文件 | 用途 |
| --- | --- |
| [实验配置](config/experiment.json) | 特征、随机森林参数、预算、分组规则、种子和原始数据 SHA-256 |
| [共用模块](scripts/cmapss_common.py) | 轨迹和特征、名单读取、模型和端点评价接口 |
| [固定抽样与验证分组](data/splits/fd002_target_samples.csv) | 30 组的 `budget,repeat,engine_id,role` |
| [基线运行入口](scripts/run_baselines.py) · [独立验收](scripts/verify_results.py) | 从原始数据生成 A 的预测和指标，并逐次核对 |
| [逐次指标](results/metrics.csv) · [A2 汇总](results/target_only_summary.csv) | A1 两个测试评价和 A2 30 次测试结果 |
| [A1 预测](results/predictions/source_only.csv) · [A2 预测](results/predictions/target_only.csv) | 共用字段 `strategy,eval_subset,budget,repeat,engine_id,cycle,y_true,y_pred`。A1 的预算和重复号为空。 |
| [基线汇报说明](baseline_report.md) · [完整运行记录](results/run_info.json) | 结果读法、数据与依赖版本、配置和名单指纹 |

## A 的 Appendix 源代码

以下是 A 实际运行的完整源码范围，版本对应[已验收基线提交](https://github.com/kanekikenny/dsc5001-cmapss-rul/commit/6dea17b11a9b79a2fcb20cae10c9c3cd3cf69354)。交接更新见[工作分支](https://github.com/kanekikenny/dsc5001-cmapss-rul/tree/dsc5001/member-a-baselines)。合并团队附录时保留文件路径和完整源码。B 的联合训练与分析以其实际运行的代码为准。

| 源码 | A 实验中的作用 |
| --- | --- |
| [`scripts/inspect_cmapss_source.py`](scripts/inspect_cmapss_source.py) | 下载或复用 NASA 档案，检查压缩包，解包并记录数据来源、校验值和结构。 |
| [`scripts/cmapss_common.py`](scripts/cmapss_common.py) | 由运行入口导入，处理输入文件 SHA-256、轨迹和 RUL 标签、历史特征、抽样名单、随机森林和端点评价。 |
| [`scripts/run_baselines.py`](scripts/run_baselines.py) | 运行小实验和 A1、A2 正式基线，生成逐台预测、逐次指标和 A2 汇总。 |
| [`scripts/verify_results.py`](scripts/verify_results.py) | 独立核对原始数据、抽样分组和测试覆盖，复算指标及汇总，并比较复跑文件。 |

复现时同时参考[运行配置](config/experiment.json)和[依赖版本](requirements.txt)。

## Canvas 提交入口

团队已确认以下入口。具体文件名和上传方式以各作业详情页为准。

| Canvas 入口 | 团队材料 |
| --- | --- |
| `Project Slides` | 最终幻灯片 |
| `Project Presentation` | 汇报录像 |
| `Appendix` | 项目使用的源代码附录 |
