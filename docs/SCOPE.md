# Scope: core and optional

**Updated:** 2026-12-16 (proposed; both developers approve)

**Core** is what must be delivered. **[Optional]** work stays specified but is not required for release. Start it only when the core work it depends on is merged and both developers agree. Core acceptance never depends on optional work.

## Core

The goal is to classify the direction of BTC/USDT over three hours (BUY, HOLD or SELL), measure how good that classification is, and show it in a deployed dashboard. It does not predict an exact price.

| Area | Work packages |
|---|---|
| Setup, contracts, CI | PR-01 |
| Data download, validation and preprocessing | PR-02 |
| Labels and leakage-safe time splits | PR-03 |
| The 17 features | PR-04 |
| Signal (confidence) policy | PR-05 |
| Three models, hyperparameter comparison, calibration, selection | PR-06 |
| Evaluation: accuracy, precision, recall, F1, confusion matrix, log-loss, Brier, ROC-AUC, baselines, uncertainty, explainability, ETH zero-shot | PR-08 |
| Read-only dashboard, on-demand prediction, deployment | PR-10 |
| Freeze, then one locked test | PR-12, PR-13 |
| Final report and release | PR-15 |

## Optional

| Item | Where |
|---|---|
| Position engine, reference backtest, costs and economic baselines | PR-07 |
| SQLite audit history, outcome reconciliation, CSV exports | PR-09 |
| Hourly worker and its server deployment | PR-11 |
| 72-hour forward evidence | PR-14 |
| Database views on the dashboard | part of PR-10, after PR-09 |
| Reference-open getter; strategy and repository contracts | parts of PR-01 and PR-02 |
| Backtest in reports, freeze and locked evaluation | parts of PR-08, PR-12, PR-13 |

The `costs`, `backtest` and `worker` settings in the config example serve optional work, except `worker.local_feature_inference_target_seconds` (core latency target) and `worker.auto_retrain: false` (applies to everything).

## One rule to remember

The locked test is opened once. A backtest reported on that period must have its code and cost scenarios merged and listed in the freeze manifest (PR-12) **before** the test is opened. Otherwise label it exploratory.
