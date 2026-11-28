# DSC5001｜C-MAPSS 跨工况 RUL 基线

本项目研究在目标工况只有少量完整发动机寿命记录时，旧工况的数据能否改善剩余使用寿命（RUL）预测。FD001 为源域，FD002 为目标域。A1 用 FD001 拟合一个随机森林，分别评价 FD001 和 FD002。A2 按固定名单仅用少量 FD002 发动机拟合。队友可复用名单、特征和评价代码，使用 FD001 与同一批 FD002 发动机完成联合训练。

## 环境

以下命令从项目根目录在 PowerShell 中运行。实测使用 Python 3.14.7 和 [requirements.txt](requirements.txt) 中的依赖版本。

```powershell
py -3.14 -m venv .venv
$python = ".\.venv\Scripts\python.exe"
& $python -m pip install -r requirements.txt
```

## 数据获取与校验

[数据下载与核验脚本](scripts/inspect_cmapss_source.py) 从 NASA 获取数据，将压缩包和解包文件保存在 `data/raw/cmapss/`，并写入[数据核验摘要](data/cmapss_source_summary.json)。已有可读的外层压缩包时，脚本直接复用。若手动下载，将外层压缩包保存为 `data/raw/cmapss/NASA_Turbofan_Engine_Degradation.zip`，再运行脚本解包。以下命令列出两个压缩包的 SHA-256 供对照，并逐一检查配置记录的六个原始文本文件。[NASA 下载](https://phm-datasets.s3.amazonaws.com/NASA/6.+Turbofan+Engine+Degradation+Simulation+Data+Set.zip)

```powershell
& $python scripts/inspect_cmapss_source.py
Get-FileHash -Algorithm SHA256 -LiteralPath data/raw/cmapss/NASA_Turbofan_Engine_Degradation.zip,data/raw/cmapss/CMAPSSData.zip
$config = Get-Content -Raw -LiteralPath config/experiment.json | ConvertFrom-Json
foreach ($entry in $config.data_sha256.PSObject.Properties) {
    $path = Join-Path data/raw/cmapss $entry.Name
    $hash = (Get-FileHash -Algorithm SHA256 -LiteralPath $path -ErrorAction Stop).Hash
    if ($hash -ne $entry.Value) { throw "SHA-256 mismatch: $path" }
}
```

| 压缩包 | 核对用 SHA-256 |
| --- | --- |
| `NASA_Turbofan_Engine_Degradation.zip` | `c9c5dec12a945a82e8bb4446589d7fb3cc057b5e5d81fa1a12e25ee9912ad3b2` |
| `CMAPSSData.zip` | `74bef434a34db25c7bf72e668ea4cd52afe5f2cf8e44367c55a82bfd91a5a34f` |

| 子集 | 工况数 | 官方训练发动机 | 官方测试发动机 |
| --- | ---: | ---: | ---: |
| FD001 | 1 | 100 | 100 |
| FD002 | 6 | 260 | 259 |

数据署名为 A. Saxena and K. Goebel (2008), *Turbofan Engine Degradation Simulation Data Set*, NASA Prognostics Data Repository, NASA Ames Research Center。内层压缩包的 MD5 与 NASA 在 Zenodo 依 CC BY 4.0 发布的档案一致。转发该数据时须保留署名、许可链接并注明改动。仓库提供数据校验和下载流程。结果表的 `y_true` 使用官方末周期标签，`y_pred` 由本项目模型生成。[NASA 数据目录](https://www.nasa.gov/intelligent-systems-division/discovery-and-systems-health/pcoe/pcoe-data-set-repository/) · [NASA 下载](https://phm-datasets.s3.amazonaws.com/NASA/6.+Turbofan+Engine+Degradation+Simulation+Data+Set.zip) · [NASA 存档](https://doi.org/10.5281/zenodo.15346912) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

## 实验设置

- [实验配置](config/experiment.json) 固定 FD002 的 5、10、20 台发动机档位，每档独立抽样 10 次。每组均从官方训练发动机中无放回抽样，随机种子为 `5001 + 1000 * budget + repeat`。预留每组 20% 的发动机做验证，验证发动机计入档位预算。
- 完整训练轨迹在第 `t` 周期的标签为 `fail_cycle - t`。每行使用当前周期、3 个工况变量、21 个当前传感器值，以及各传感器截至当前周期的最近 10 个周期的均值和总体标准差，共 67 个特征。前 9 个周期使用当时可用的全部历史。特征保留原始量纲，RUL 使用原始周期数。
- 三种方案共用特征定义和随机森林设置。A 的模型使用 64 棵树，`min_samples_leaf=5`、`max_features=0.5`、`random_state=15001`、`n_jobs=1`。A 各次拟合均使用这组预先固定的参数。
- 每个验证发动机在其失效周期的 60% 处向下取整，只在这个截断点预测一次。正式 A2 在验证后用该组全部入选发动机重新拟合。官方测试只在每台发动机的最后观测周期评价，使用官方 RUL 按发动机等权计算 MAE 和 RMSE。

## 小实验与正式实验

小实验取 5 台档的第 1 次抽样，从 FD002 官方训练集中选出 4 台拟合、1 台验证。验收程序从原始轨迹核对一台验证发动机的标签、训练与验证分组，以及预测文件重算的 MAE 和 RMSE。

```powershell
& $python scripts/run_baselines.py --phase pilot --output results/pilot
& $python scripts/verify_results.py --phase pilot --output results/pilot
```

实际用发动机 18、55、117、161 拟合。在验证发动机 200 的第 136 周期预测，原始数据的失效周期为 227，RUL 为 91。预测为 45.968862，单台验证的 MAE 与 RMSE 均为 45.031138 周期。参见[小实验逐台预测](results/pilot/predictions/validation.csv)和[小实验指标](results/pilot/validation_metrics.csv)。

正式实验包括一次 A1 拟合和 30 次 A2 正式拟合。A1 的同一模型导出 FD001 和 FD002 的测试结果。A2 每档汇总 10 次 FD002 测试的指标。验收程序核对测试覆盖、运行次数，并从预测复算逐次及汇总指标。

```powershell
& $python scripts/run_baselines.py --phase full --output results
& $python scripts/verify_results.py --phase full --output results
```

首次复跑时，将名单从种子重新生成到单独路径，并将输出写入单独目录。验收比较小实验的预测和指标，再核对 30 组名单的 SHA-256。

```powershell
& $python scripts/run_baselines.py --phase pilot --manifest tmp/replay_manifest.csv --output tmp/replay
& $python scripts/verify_results.py --phase pilot --output results/pilot --compare tmp/replay
$original = (Get-FileHash -Algorithm SHA256 data/splits/fd002_target_samples.csv).Hash
$replayed = (Get-FileHash -Algorithm SHA256 tmp/replay_manifest.csv).Hash
if ($original -ne $replayed) { throw "Replayed sample manifest SHA-256 differs." }
```

## 结果文件

| 路径 | 用途 |
| --- | --- |
| [共用实验模块](scripts/cmapss_common.py) | 数据读取、RUL 和特征生成、发动机分组及端点评价 |
| [固定抽样名单](data/splits/fd002_target_samples.csv) | 30 组抽样，字段为 `budget,repeat,engine_id,role` |
| [验证预测](results/predictions/validation.csv) · [验证指标](results/validation_metrics.csv) | 正式实验中按组留出的 FD002 训练集端点及其误差 |
| [A1 预测](results/predictions/source_only.csv) | FD001 测试 100 行，FD002 测试 259 行 |
| [A2 预测](results/predictions/target_only.csv) | 30 次运行，每次 259 行 FD002 测试预测 |
| [逐次测试指标](results/metrics.csv) | 按方案、测试集、档位和重复号记录 MAE 与 RMSE |
| [A2 汇总](results/target_only_summary.csv) | 三档的 10 次测试均值和样本标准差 |
| [小实验运行记录](results/pilot/run_info.json) · [正式运行记录](results/run_info.json) | 配置、固定清单和输入文件的 SHA-256，以及 Python 和依赖版本 |
| [基线汇报说明](baseline_report.md) | 结果读法、关键数值和适用范围 |
| [任务分工](agent.md) · [进度](progress.md) | 实验分工、正式配置和验收记录 |

## B 接手

1. 按[数据获取与校验](#数据获取与校验)下载并核对原始数据。直接使用已交付的 [A 基线指标](results/metrics.csv)。如需检查基线，运行 `& $python scripts/verify_results.py --phase full --output results`，从现有预测复算指标。

2. 从同在 `scripts/` 下的 `cmapss_common.py` 导入共用函数。`read_target_samples()` 默认读取[固定名单](data/splits/fd002_target_samples.csv)，按 `budget,repeat` 筛出该组的 `engine_id,role`。验证时，FD001 训练轨迹与目标域的 `role=train` 轨迹用于拟合，`role=validation` 轨迹用于评价。

3. 将[实验配置](config/experiment.json)读为 `config`。用 `load_trajectories(RAW_DIR, subset, split, config["features"]["window"])` 读取轨迹，返回按发动机编号索引的字典。正式拟合时，将 FD001 训练轨迹与该组全部入选的 FD002 轨迹合成列表，交给 `training_arrays(trajectories)` 取 `X, y`，调用 `new_model(config).fit(X, y)`。如需验证，将 FD002 训练轨迹字典 `target` 和验证发动机编号 `val_ids` 传给 `validation_endpoints(target, val_ids, config["validation_cutoff_fraction"])` 获得验证端点。

4. 用 `official_endpoints(RAW_DIR, "FD002", target_test)` 获得 259 台官方测试发动机的末周期及真值，`target_test` 为 FD002 的 `test` 轨迹字典。逐组用 `predict_endpoints(model, endpoints, "source_target", "FD002", budget, repeat)` 生成预测，再用 `metrics_for(rows)` 计算该组指标。汇齐 30 组后分别调用一次 `write_csv(path, fields, rows)`，写入两个文件。

   - `results/predictions/source_target.csv` 用 `PREDICTION_FIELDS`，字段为 `strategy,eval_subset,budget,repeat,engine_id,cycle,y_true,y_pred`。
   - `results/source_target_metrics.csv` 用 `METRIC_FIELDS`，字段为 `strategy,eval_subset,budget,repeat,n_engines,mae,rmse`。

5. 从 `results/metrics.csv` 筛出 `strategy=target_only`、`eval_subset=FD002` 的 30 行。确认它们和联合方案的 FD002 指标具有相同且各自唯一的 `(budget, repeat)`，再按这两个字段一对一合并。逐组分别计算 `A2 MAE − 联合 MAE` 和 `A2 RMSE − 联合 RMSE`。正值表示误差降低。A1 的 FD002 指标作为固定参照。
