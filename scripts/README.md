# Scripts

Install dependencies with `python -m pip install -r requirements.txt`. Run `run_spectral.py` from the repository root:

```bash
python scripts/run_spectral.py \
  --curves /path/to/train_curves.csv \
  --n-clusters 20 \
  --gamma 1.0 \
  --output-dir /path/to/output \
  --train-start 2020-01-01 \
  --train-end 2023-12-31
```

The command writes a registered ranked factor set together with cluster assignments, method metadata, method-specific arrays and audit receipts. Affinity and distance arrays are saved as NPY files. Outputs belong outside the repository or under an ignored output directory.
