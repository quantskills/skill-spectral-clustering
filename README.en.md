# Spectral Factor Clustering

[Simplified Chinese](README.md) | English

`skill-spectral-clustering` is an independent QuantSkills Community Project. Select representative factors with train-only spectral clustering on a factor-similarity graph.

## Scope

- Use when an agent needs graph-based clusters that need not be linearly separable in the original factor embedding.
- Do not silently accept a non-finite or degenerate affinity matrix; fail with explicit diagnostics.
- Valid and OOS or holdout data must follow the freeze and leakage rules in `SKILL.md`.

## Method

Spectral clustering is useful when factor groups are not linearly separable in the original curve space. The implementation standardizes each factor's Train-period daily IC and layer-spread series, averages their pairwise correlations, and constructs:

```text
distance(i, j) = clip(1 - mean(corr(IC_i, IC_j), corr(spread_i, spread_j)), 0, 2)
affinity(i, j) = exp(-gamma * distance(i, j)^2)
```

The full affinity matrix is passed to `SpectralClustering` with precomputed affinity, `assign_labels=kmeans`, `n_init=20`, and a frozen random seed. Non-finite affinity values and matrices whose off-diagonal affinities are all equal fail closed.

## Train-only preprocessing and representatives

1. Input requires `date`, `factor`, `ic`, and `layer_spread`, with optional `layer_N` columns.
2. Only the declared Train interval is loaded; duplicate keys, invalid dates, and undeclared factors fail.
3. Factors with negative Train mean IC are reoriented; layer order is reversed when layer columns exist.
4. Incomplete curves are rejected unless `--impute-missing` explicitly enables Train-median imputation.
5. Robust quality combines annual ICIR, annual layer-spread stability, and layer monotonicity.
6. A real representative is selected per cluster with `0.80 × robust quality + 0.20 × within-cluster centrality`.

## Key parameters

| Parameter | Meaning |
|---|---|
| `--n-clusters` | Predeclared target cluster count; may be repeated |
| `--gamma` | RBF affinity decay; larger values emphasize local neighbors |
| `--random-state` | Seed for K-Means label assignment after spectral embedding |
| `--manifest` | Optional frozen factor universe |
| `--impute-missing` | Explicit Train-median imputation; disabled by default |

## Main outputs

| File | Contents |
|---|---|
| `ranked_factor_set.json` | QuantSkills `ranked-factor-set` 1.0.0 output |
| `cluster_assignments.csv` | Cluster, quality, centrality, and representative flags |
| `method_metadata.json` | Gamma, affinity diagnostics, representative rule, and input audit |
| `affinity.npy` | Train-period RBF affinity matrix |
| `train_distance.npy` | Train-period correlation-distance matrix |
| `audit_receipt.json` | Parameters, date boundaries, and SHA256 receipts |

## Uses and limitations

- Useful for non-convex or graph-like factor similarity structure.
- Requires a predeclared cluster count; this implementation does not select K.
- Gamma materially changes affinity geometry and must be frozen before OOS access.
- Pairwise matrices require `O(N^2)` memory.
- Statistical curve similarity is not evidence of economic causality or future returns.

## Research disclosure

- Data source: use only public data, user-provided local data, or material the user has the right to use, and record provenance.
- Assumptions: state time semantics, universe construction, factor direction, missing-value handling, and label availability.
- Parameters: persist thresholds, seeds, split boundaries, preprocessing, and method settings.
- Limitations: disclose sample dependence, instability, approximations, missingness, and untested regimes.
- Risk boundary: all artifacts are for quantitative research and education only.

## Current status

- Catalog: `02.factor-selection`
- Workflow: `factor-screening`
- Validation: `runnable`
- License: `GPL-3.0-only`

The repository contains an execution-tested Python CLI, independent dependencies, a synthetic fixture generator, and pytest smoke tests.

## Runnable implementation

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

The primary structured output is `ranked_factor_set.json` using the `ranked-factor-set` 1.0.0 profile. Additional artifacts provide method-specific audit evidence.

## Entrypoints

- `SKILL.md`: canonical Skill instructions and QuantSkills frontmatter.
- `references/protocol.md`: temporal boundary, input audit, and output acceptance contract.
- `references/source_boundary.md`: data, licensing, privacy, and research-risk boundary.

## Disclaimer

This project is for quantitative research and education only. It is not investment advice, a return guarantee, or production approval.
