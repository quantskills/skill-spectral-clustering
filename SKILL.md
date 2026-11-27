---
name: skill-spectral-clustering
description: Select representative factors with train-only spectral clustering on a factor-similarity graph. Use
  when an agent needs graph-based clusters that need not be linearly separable in the original factor embedding.
  Do not silently accept a non-finite or degenerate affinity matrix; fail with explicit diagnostics.
quantSkills:
  schema_version: 2.0.0
  organization: quantskills
  organization_url: https://github.com/quantskills
  repository: skill-spectral-clustering
  repository_url: https://github.com/quantskills/skill-spectral-clustering
  project_type: skill
  license: GPL-3.0-only
  maintainer: X-Tech-group
  collection: factor-research
  catalog:
    category: '02'
    subcategory: 02.factor-selection
  workflow:
    primary_stage: factor-screening
    workflow_stages:
    - factor-screening
    - evaluation
  tags:
  - factor-selection
  - spectral-clustering
  - affinity-graph
  - representative-factor
  requires: []
  summary_zh: 由训练期因子相似度构造 affinity graph 并执行谱聚类。
  summary_en: Train-only spectral clustering from a factor-similarity affinity graph.
  status: active
  validation_level: runnable
  maintainer_type: community
  platforms:
  - cursor
  - claude-code
  - codex
  - hermes
  - openclaw
  interface:
    mode: hybrid
    envelope:
      name: quantskills-envelope
      version: 1.0.0
    inputs: []
    outputs:
    - profile: ranked-factor-set
      version: 1.0.0
    adapters: []
---
# Spectral Factor Clustering

Select representative factors with train-only spectral clustering on a factor-similarity graph.

## Use This Skill When

- Use when an agent needs graph-based clusters that need not be linearly separable in the original factor embedding.
- Do not silently accept a non-finite or degenerate affinity matrix; fail with explicit diagnostics.
- Treat all outputs as quantitative research artifacts, not investment advice or production approval.

## Inputs

- A schema-compatible factor panel with stable factor identifiers.
- Optional market bars or labels when the declared factor-curve construction needs them.
- Explicit Train/Valid/OOS boundaries, universe rules, method parameters, and output directory.

Read `references/protocol.md` before preparing inputs or interpreting outputs.

## Method Decisions

- Convert the Train correlation distance into RBF affinity with a frozen gamma.
- Freeze the cluster count and report graph diagnostics; select real representatives with 0.80 quality plus 0.20 centrality.

## Workflow

1. Validate the factor panel, candidate manifest, keys, finite values, and non-overlapping time boundaries.
2. Freeze candidate identifiers, parameters, preprocessing, seed, and failure policy before computation.
3. Fit preprocessing, similarities, distances, embeddings, or graphs on Train only.
4. Run the declared method and record convergence, outliers, exclusions, and assignments.
5. Select real candidate representatives with a deterministic score and tie-break.
6. Freeze the ranked factor set before any OOS access.
7. Use Valid only for a predeclared comparison; keep OOS diagnostic and non-confirmatory.

## Output Contract

- Emit a QuantSkills `quantskills-envelope` with profile `ranked-factor-set` version `1.0.0`.
- Preserve a resolved configuration, candidate outcomes, method diagnostics, date boundaries, seed, and input/output SHA256 receipts.
- Never silently drop failed factors, non-finite distances, degenerate affinities, outliers, or non-converged runs.

## Research Invariants

- Train may determine preprocessing, structure, clustering, and representatives.
- Valid may be used only by a comparison or selection rule declared before it is read.
- OOS data must not influence construction, tuning, selection, stopping, or method choice.
- Every selected representative must be a traceable member of the original candidate pool.
- Record data provenance, assumptions, limitations, and all deviations from the declared protocol.

## Research Disclosure

- Data source: use only public data, user-provided local data, or material the user has the right to use; record provenance.
- Assumptions: document time semantics, universe construction, factor direction, missing-value handling, and label availability.
- Parameters: persist every threshold, seed, split boundary, preprocessing option, and method setting.
- Limitations: disclose sample dependence, instability, approximation, missingness, and any untested operating regime.
- Risk boundary: outputs are research evidence only and are not investment advice, promised returns, or production approval.

## Runnable Implementation

Install dependencies with `python -m pip install -r requirements.txt` and run:

```bash
python scripts/run_spectral.py \
  --curves /path/to/train_curves.csv \
  --n-clusters 20 \
  --gamma 1.0 \
  --output-dir /path/to/output \
  --train-start 2020-01-01 \
  --train-end 2023-12-31
```

The CLI writes `ranked_factor_set.json` using the registered `ranked-factor-set` 1.0.0 profile together with method-specific audit artifacts. Generate synthetic smoke inputs from `examples/` and run `python -m pytest -q` before release.

## Optional qsh-form

```json qsh-form
{"version": 1, "task": {"placeholder": "Describe the Spectral Factor Clustering research task and attach the required local inputs", "required": true}, "fields": [], "prompt_template": "Handle this task: {{task}}. Attachments: {{#attachments}}"}
```

## References

- `references/protocol.md`: input, temporal, output, and validation contract.
- `references/source_boundary.md`: source, licensing, privacy, and research boundaries.
