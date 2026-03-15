# Data Package

This directory is the repo-facing artifact bundle for the public replication repository.

## Layout

- `inputs/`: raw input traces used by replay.
- `live/`: exported live deployment trace data.
- `replay-remodel-2025-llm-det-passive/`: canonical replay artifact set with original filenames referenced by the manuscript and scripts.
- `supplementary/`: renamed `S1`-`S7` files for supplementary-material packaging.
- `tables/`: reduced CSVs used to populate manuscript tables.
- `supporting/`: JSON companions and validation artifacts that support, but do not directly populate, manuscript tables.

## Supplementary Mapping

- `S1_2025_uniswap_graph_ethusdc_hourly_observations.csv`
  2025 hourly ETH/USDC observation trace used as replay input.
- `S2_2025_replay_policy_results.csv`
  Primary replay results for LLM, deterministic, and passive policies.
- `S3_2025_replay_ablation_results.csv`
  Gating-sensitivity and deterministic-fallback ablation results.
- `S4_2025_replay_analysis_metadata.json`
  Replay configuration, provenance, and validation metadata.
- `S5_2025_replay_decision_trace_appendix.csv`
  Decision-level appendix export used for auditability and schema review.
- `S6_2025_replay_equity_curves.csv`
  Equity-curve time series used for the replay figure.
- `S7_2025_replay_cost_decomposition.csv`
  Cost-decomposition table used for the replay figure.

## Manuscript Table Sources

- `tables/2025_replay_outcomes_and_costs_table_source.csv`
  Supports the scoped replay outcomes and replay costs tables.
- `tables/2025_replay_pairwise_deltas_table_source.csv`
  Supports the pairwise-delta table.
- `tables/2025_replay_risk_ci_table_source.csv`
  Supports the risk / confidence-interval table.
- `tables/2025_replay_gating_ablation_table_source.csv`
  Supports the targeted gating-sensitivity table.

## Notes

- The copied `analysis_metadata.json` was sanitized to replace local absolute input paths with the repo-relative path `data/inputs/2025_uniswap_graph_ethusdc_hourly_observations.csv`.
- The canonical replay artifact folder preserves the original filenames used in the manuscript (`replay_policy_results.csv`, `ablation_results.csv`, `analysis_metadata.json`, etc.).
