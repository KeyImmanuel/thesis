# Experiments

Configuration and logs for the controlled comparative experiment.

| Path | Contents |
|------|----------|
| `configs/` | Pinned tool versions, analyzer configs, run scripts, replication plan |
| `prompt-diary/` | Standard prompt templates + per-cycle logs (AI-assisted track) |

## Replication plan

- 3 independent replications per track (different developers/sessions), **or** a crossover
  design (2 developers × 2 apps).
- Both codebases must reach functional parity against `spec/` before any measurement.
- Capture metrics at two checkpoints: post-MVP, and after one week of stabilization.

## Run order

1. Verify parity (see `spec/README.md`).
2. Run analyzers (`analysis/`) → `results/raw/`.
3. Aggregate → `results/tables/`.
4. Statistics + plots (`scripts/`) → `results/figures/`.
