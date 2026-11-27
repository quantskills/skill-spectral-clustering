# Spectral Factor Clustering

简体中文 | [English](README.en.md)

`skill-spectral-clustering` 是一个独立的 QuantSkills Community Project，用于执行 `Spectral Factor Clustering` 方法，并按冻结的时间边界输出可审计的研究结果。

## 适用边界

- 适用于：使用本仓库声明的 `Spectral Factor Clustering` 方法处理本地因子面板。
- 方法专属的排除条件和失败规则见 `SKILL.md`。
- Valid 和 OOS/holdout 不得违反 `SKILL.md` 中的冻结与防泄漏规则。

## 方法原理

谱聚类适合识别在原始曲线空间中并非线性可分的因子群组。本实现先在训练区间内对每个因子的每日 IC 和 layer spread 分别做时间序列标准化，再计算两类曲线相关性的均值，并构造相关距离：

```text
distance(i, j) = clip(1 - mean(corr(IC_i, IC_j), corr(spread_i, spread_j)), 0, 2)
affinity(i, j) = exp(-gamma * distance(i, j)^2)
```

随后将完整 affinity 矩阵交给 `SpectralClustering`，使用预计算 affinity、`assign_labels=kmeans`、`n_init=20` 和固定随机种子得到指定数量的簇。非有限或所有非对角元素完全相同的退化 affinity 会直接失败，不生成结果。

## 训练期预处理与代表因子

1. 输入至少包含 `date`、`factor`、`ic` 和 `layer_spread`，也可包含 `layer_1`、`layer_2` 等分层收益列。
2. 只读取 `train-start` 到 `train-end`；重复键、非法日期和未声明因子会失败。
3. 若训练期平均 IC 为负，则统一翻转 IC 和 layer spread；存在分层列时同步反转层序。
4. 默认拒绝不完整曲线；只有显式指定 `--impute-missing` 时才使用训练期因子/通道中位数填补。
5. 稳健质量分由年度 ICIR、年度 layer-spread 稳定性和分层单调性组成。
6. 每簇代表分数为 `0.80 × 稳健质量 + 0.20 × 簇内中心性`，最终代表必须是原始真实因子。

## 关键参数

| 参数 | 含义 |
|---|---|
| `--n-clusters` | 预先声明的目标簇数，可重复传入多个候选值 |
| `--gamma` | RBF affinity 的衰减系数；越大越强调局部近邻 |
| `--random-state` | 谱嵌入后 K-Means 标签分配的随机种子 |
| `--manifest` | 可选冻结因子清单，用于限制并固定候选集合 |
| `--impute-missing` | 显式允许训练期中位数填补；默认关闭 |

## 主要输出

| 文件 | 内容 |
|---|---|
| `ranked_factor_set.json` | QuantSkills `ranked-factor-set` 1.0.0 标准输出 |
| `cluster_assignments.csv` | 每个因子的簇、质量、中心性和代表标记 |
| `method_metadata.json` | gamma、affinity 范围、代表规则和输入审计 |
| `affinity.npy` | 训练期 RBF affinity 矩阵 |
| `train_distance.npy` | 训练期相关距离矩阵 |
| `audit_receipt.json` | 参数、日期边界、输入及输出 SHA256 收据 |

## 适用场景与限制

- 适合可能存在弯曲边界、非凸结构或图结构的因子去冗余。
- 必须预先给定簇数，当前实现不自动选择 K。
- gamma 会显著影响 affinity 结构，应在读取 OOS 前冻结。
- affinity 和距离矩阵的内存复杂度为 `O(N^2)`，大因子池需先评估资源。
- 本方法衡量统计曲线相似性，不证明因子具有经济因果关系或未来收益。

## 研究披露

- 数据来源：仅使用公开数据、用户提供的本地数据或用户有权使用的材料，并记录数据血缘。
- 假设：明确时间语义、股票池、因子方向、缺失值和标签可用性。
- 参数：保存阈值、随机种子、时间切分、预处理和方法设置。
- 限制：披露样本依赖、不稳定性、近似计算、数据缺失和未覆盖的市场环境。
- 风险边界：所有产物仅用于量化研究与教育。

## 当前状态

- Catalog: `02.factor-selection`
- Workflow: `factor-screening`
- Validation: `runnable`
- License: `GPL-3.0-only`

当前仓库包含经过 smoke 测试的 Python CLI、独立依赖、合成示例和 pytest 测试。

## 可运行实现

```bash
python -m pip install -r requirements.txt
python scripts/run_spectral.py \
  --curves /path/to/train_curves.csv \
  --n-clusters 20 \
  --gamma 1.0 \
  --output-dir /path/to/output \
  --train-start 2020-01-01 \
  --train-end 2023-12-31
python -m pytest -q
```

核心结构化输出为 `ranked_factor_set.json`，其 Profile 为 `ranked-factor-set` 1.0.0；其余文件用于方法审计与复现。

## 入口

- `SKILL.md`：权威 Skill 指令和 QuantSkills frontmatter。
- `references/protocol.md`：时间边界、输入审计和输出验收。
- `references/source_boundary.md`：数据、许可证、隐私和研究风险边界。

## 声明

本项目仅用于量化研究与教育，不构成投资建议、收益保证或生产上线批准。
