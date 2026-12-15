# Pull request implementation plan

These are planned work packages, not existing GitHub PRs. Create a GitHub issue for each and link it from the actual PR. A = Data & ML Lead; B = Strategy & Runtime Lead. The other person is reviewer. Merge dependencies are strict; fixture-based drafting can start earlier. All PRs include appropriate unit/integration tests, docs, green CI and peer approval. If one work package becomes too large, split it into sequential sub-PRs without weakening its gate.

## PR-01 — Bootstrap repository and contracts
**Owner:** A | **Reviewer:** B | **Depends on:** approved v1.3 docs  
**Branch:** `chore/01-bootstrap`

- Establish src/app/tests/config/deploy layout and Python package setup; agree on Python and pin verified dependencies (CCXT, pandas, numpy, pyarrow, sklearn, XGBoost, scipy, SHAP, Streamlit, pytest and tooling as needed).
- Implement typed domain contracts: CandleGrid, ReferenceOpenResult, LabelFrame, SplitManifest, FeatureRowResult, SignalDecision, StrategyState/Event, ModelBundle/ProbabilityResult, Clock/MarketProvider/Repository; schema, UTC/as-of, class order and config validation; deterministic fixture factories.
- Add offline GitHub Actions CI with distinct check names (`lint`, `unit-tests`, `integration-tests` or agreed equivalents), no exchange network, no test labels, no trained production artifact. Document exact local install/test commands and exit codes. Set up protected main if plan allows.
- Acceptance: clean checkout installs pinned environment; lint/tests run; malformed config/UTC/class contract rejected; both approve signatures. No placeholder production implementation exposed as working.

## PR-02 — Historical and live candle ingestion
**Owner:** A | **Reviewer:** B | **Depends on:** 01  
**Branch:** `feat/02-market-data`

- Implement CCXT adapter, pagination, retries, raw/canonical Parquet snapshots/manifests and exact UTC decision range/buffers; capture BTC/ETH same source and time bounds. Separate current reference-open getter from closed-window getter.
- Acceptance: mocked API tests for unsorted/duplicate/conflicting/invalid bars, missing grid slots, pagination no progress, timeouts, no alternate source, grace/active candles and exact freshness; real network smoke is explicit/manual, snapshot counts/hashes recorded. No test results viewed.

## PR-03 — Three-class labels and purged splits
**Owner:** B | **Reviewer:** A | **Depends on:** 01  
**Branch:** `feat/03-target-splits`

- Implement pure reference-return/classification helper, offline label builder, full-index 85/15 holdout and five folds with gap=4; purge target endpoints across all role boundaries. Record split manifest and invalid reasons.
- Acceptance: t+1 to t+4 example; threshold equality inclusive; missing intermediate/open; final buffer; regular index before filtering; last train endpoint < next boundary; no locked outcome in dev calibration/selection; labels independent of features. Use fixtures without real exchange.

## PR-04 — Shared causal feature pipeline
**Owner:** A | **Reviewer:** B | **Depends on:** 01, 02  
**Branch:** `feat/04-feature-pipeline`

- Implement exact 17 ordered formulas, fixed trailing 300/max and 250/min contiguous context, documented Wilder/EMA seeds and numeric edge handling; indexed feature outputs and latest-row parity.
- Acceptance: hand-calculated return/indicator fixtures, flat and malformed bars, gap rewarm, undefined denominators, causality under future perturbation, identical offline/live rows within tolerance, bounded-window parity and schema order. No labeling imported by features.

## PR-05 — Shared signal and reference position engine
**Owner:** B | **Reviewer:** A | **Depends on:** 01  
**Branch:** `feat/05-signal-strategy`

- Implement calibrated probability validation, class mapping, argmax/tie/reject/disabled reasons and pure FLAT/PENDING_ENTRY/LONG/PENDING_EXIT engine with reference intents, exact fee accounting, timeout/cancel rules and no same-timestamp reentry.
- Acceptance: BUY/SELL/HOLD/tie/threshold boundary; malformed probabilities; no feasible threshold; quote-fee budget and net-return numeric examples; repeated BUY no pyramiding, SELL while flat no short, early SELL, 3h expiry, timeout without inference, pending entry expiry, unresolved exit and idempotent state events. Fake clock/prices only.

## PR-06 — Model training, OOF calibration and versioned bundle
**Owner:** A | **Reviewer:** B | **Depends on:** 01, 02, 03, 04, 05  
**Branch:** `feat/06-trainer-calibration`

- Implement primary LR/RF/XGB candidates, fold-local scaler, natural priors, tuning folds 1–2, OOF temperature fit folds 3–4, threshold/champion on fold 5, final refit with unchanged calibrator/threshold. Persist actual fitted components and manifests/hashes. Separate optional weighting experiments.
- Acceptance: all label encodings/probability columns mapped; fit timestamps and endpoint guards; OOF calibration disjoint from selection; grid selection/feasibility/tie rules; no feasible threshold => probability-only; missing class explicit failure; final bundle roundtrip/hash mismatch rejection; synthetic deterministic smoke; real development-only experiment command. Locked test stays unopened.

## PR-07 — Stateful reference backtest and economic baselines
**Owner:** B | **Reviewer:** A | **Depends on:** 03, 04, 05  
**Branch:** `feat/07-reference-backtest`

- Replay chronological clock/events using shared strategy engine, not independent per-row trade P&L. Implement cost-aware equity, cash, buy-and-hold, EMA baseline, higher-cost/zero-cost sensitivity and final mark/unresolved-position reporting.
- Acceptance: hand-calculated round-trip/quantity/fees, no overlapping positions, exact timeout under invalid predictions, early exit, gap handling, same interval/terminal convention, no new entry at final boundary, no hidden open exposure, metric N/A cases and reproducible fixture report. Real development data only at this stage.

## PR-08 — Classification evaluation, uncertainty, explainability and report runner
**Owner:** A | **Reviewer:** B | **Depends on:** 03, 04, 06, 07  
**Branch:** `feat/08-evaluation-reports`

- Implement classification/calibration reports, class-prior/majority/momentum baselines, paired chronological block bootstrap, SHAP/linear explanation, ETH aligned-date runner and report orchestration calling backtest. Frozen artifact mode must reject missing freeze manifest for locked runs.
- Acceptance: metric denominators and class order; AUC/precision/profit-factor undefined cases; 4/24/72h block tests retaining invalid mask; paired resampling; fixture ETH same dates/no refit; documented SHAP output space and development background; report identifies artifact/config/snapshot hashes. Test the runner with synthetic holdout, not actual locked BTC/ETH.

## PR-09 — SQLite persistence and outcome/trade reconciliation
**Owner:** B | **Reviewer:** A | **Depends on:** 03, 05  
**Branch:** `feat/09-storage-reconciliation`

- Implement schema/migrations, unique keys, foreign keys, transactions, append-only events, derived state rebuild, exports/backup, fixed outcome maturity/terminal unavailable using per-prediction tau, pending reference fill handling and append-only equity marks.
- Acceptance: every prediction including HOLD reconciles; fixed-horizon P&L distinct from early exit; t+4 open/required bars; terminal missing handling; crash before/after commit and duplicates; concurrent attempts; atomic prediction/action/state; backup restore; CSV export snapshot and independent correction event. Use temp SQLite files and fake source/clock.

## PR-10 — Read-only Streamlit dashboard
**Owner:** A | **Reviewer:** B | **Depends on:** 01, 09  
**Branch:** `feat/10-dashboard`

- Implement read-only DB views, probability/argmax/signal/action distinctions, latest timestamps, chart and exact persisted feature snapshot, outcome/position history, as-recognized reference equity, status and stale/pending/unavailable warnings.
- Acceptance: empty DB, invalid/no signal, low confidence, stale/missed cycles, pending/unavailable outcomes, open position and no-feasible-threshold UI states; reruns do not write or schedule; dashboard read-only connection works while worker writes. Develop with fixture DB before worker is complete.

## PR-11 — Hourly worker, runtime integration and staging deployment
**Owner:** B | **Reviewer:** A | **Depends on:** 02, 04, 05, 06, 09, 10  
**Branch:** `feat/11-worker-deployment`

- Integrate clock/provider/model/repository/strategy; independent mandatory exits/reconciliation, exact expected closed row, grace/deadline, non-overlap and unique cycles; scheduler on one Linux host, read-only UI, persistent disk, backup/rollback and CLI/runbook.
- Acceptance: fake-clock multi-hour replay, missing API/model/feature at timeout, missed cycles without backfill, invalid/late/stale input skips, same-cycle retry and crash recovery, one prediction across model versions, safe promotion only FLAT, dashboard closed while worker runs; local feature+inference latency measured. Deploy staging using separate fixture/development DB/artifact; no production/locked results. Record smoke test and restore/rollback evidence.

## PR-12 — Pre-test freeze manifest (no locked results)
**Owner:** A | **Reviewer:** B | **Depends on:** 06, 07, 08  
**Branch:** `research/12-freeze-manifest`

- Run/finalize development experiments only. Freeze exact UTC decision/split ranges, development target endpoints, all candidates, champion/calibrators/thresholds, config, data/feature/commit/dependency/artifact hashes, separate locked input manifest, predeclared metrics/baselines/cost scenarios/bootstrap and ETH test dates.
- Acceptance: both inspect development evidence and endpoint assertions; manifest complete, signed off and merged BEFORE actual locked evaluation. If none feasible, document probability-only policy. Preserve artifact bytes outside Git with verified hash and access instructions. No test metrics in this PR.

## PR-13 — Locked BTC + zero-shot ETH evaluation
**Owner:** A | **Reviewer:** B | **Depends on:** 12  
**Branch:** `research/13-locked-evaluation`

- B independently verifies freeze hash before A runs evaluation (or witnesses run). Evaluate all frozen valid candidates on common BTC timestamps, champion on aligned ETH, reference backtest/cost baselines, calibration/uncertainty/SHAP as predeclared. Commit immutable actual summary and artifact references; preserve failed targets.
- Acceptance: one locked run linked to reviewed freeze; no changed candidate/threshold/config; exact evaluation interval, invalid coverage, all required metrics/N/A and limitations. No model reselection from test; substantive fix requires new untouched test or exploratory report label.

## PR-14 — Final staging promotion and 72-hour forward evidence
**Owner:** B | **Reviewer:** A | **Depends on:** 11, 12, 13  
**Branch:** `ops/14-forward-test`

- Promote frozen champion in fresh isolated forward-run DB, record model hash, UTC start, schedule and host. Run 72 consecutive hourly prediction cycles, keep worker running through final outcome maturity (+3h after last scheduled decision) and bounded reconciliation if needed. If no feasible threshold, demonstrate probabilities with trading disabled.
- Acceptance: timestamps before outcomes, one prediction per cycle, all 72 valid outcomes for full evidence, no unexplained failures, no fabricated signals, no duplicated events, read-only UI, reference paper positions/fees and status visible. Export audit manifests; report interruptions/incomplete evidence explicitly. Fixes via separate reviewed PRs; a changed model/config starts a new forward-run ID.

## PR-15 — Final documentation, evidence and release
**Owner:** A (B authors runtime/backtest sections) | **Reviewer:** B  
**Depends on:** 13, 14 | **Branch:** `docs/15-final-release`

- Complete reproducible README/setup/CLI, method and actual results, baseline comparisons, negative findings, limitations, demo guide, operational logs, known issues and future work. Remove dead code/secrets and ensure artifact access without committing large binaries. Both review final report and tag approved commit (e.g. `v0.1.0-research`).
- Acceptance: clean-checkout reproduction/smoke, tests green, artifact manifest verified, actual evidence attached, release gates met or clearly marked incomplete, no commercial/real-money claims. Do not amend historical test records to hide errors.

## Suggested first actions

1. Both review and approve docs; create issues PR-01 through PR-15 (planning labels) and assign A/B.
2. A opens PR-01; B reviews the data/domain contracts and contributes tests via agreed patch or separate PR.
3. After merge, A starts PR-02; B starts PR-03 and then PR-05; use fixtures and avoid waiting on network/model training.
4. Keep one active substantial PR per developer and a small queue of independent tasks. Merge according to dependencies; open draft PRs for early feedback.
