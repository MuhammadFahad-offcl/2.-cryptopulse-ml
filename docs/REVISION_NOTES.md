# v1.2 -> v1.3 revision notes

Proposed decisions for both developers to approve before implementation. v1.3 supersedes v1.2 as the active baseline once accepted; v1.2 is not stored in this repository. Core assets, timeframe, 17 features, three classes and models, 85/15 holdout, 5 folds, 4-row purge, 0.40% label threshold, confidence grid, spot-only simulation and dashboard remain intact.

| Risk / ambiguity in v1.2 | v1.3 decision | Cost / trade-off |
|---|---|---|
| Next-open price predates prediction | Explicit reference-only research mode; no prospective fill claim; record observation and actual write time | Realistic prospective fills/sub-hour replay deferred, so economic conclusions are limited |
| Full-history vs recent EMA/RSI/ATR | Identical bounded 300-slot suffix per decision; min 250 contiguous; fixed seeds | More offline compute, acceptable for project; benchmark and optimize only after parity |
| Vague feature/data edge cases | Explicit validation, tolerances, conflicting duplicates and as-of contract | More fixtures; fewer silent errors |
| Calibration/threshold leakage across roles | Folds 1–2 tuning, 3–4 OOF temperature fit, 5 selection, purge all boundaries; freeze before test | Fewer role-specific rows; final-fit calibration transfer still empirical |
| No champion decision | Lowest fold-5 calibrated log-loss among feasible candidates, tie rules; probability-only fallback | Best classifier may not have best strategy return; report both separately |
| Ambiguous class and signal handling | Shared numeric class mapping, HOLD tie/reject reasons, invalid input skips prediction | Extra fields, reproducible behavior |
| ETH time ambiguity | Match locked BTC dates, earlier context only | Less ETH evaluation data, stronger temporal comparison |
| Duplicate backtest/live policy | Shared pure strategy/signal/return functions | Interface must be frozen in PR-01 |
| Missing reference prices / position timeouts | Four states; elapsed-time exit independent of model; entry expiry, pending exit warning | Explicit unresolved positions rather than invented fills |
| CSV multi-file crash risk | SQLite canonical transactions + append-only audit tables, CSV export | Small DB migration/backup work; no external DB infrastructure |
| Stale/replayed predictions | Exact expected candle, actual generation/persistence times, 120s deadline, unique cycle across model versions | Some predictions intentionally skipped; 72-hour continuity can fail |
| Unresolved outcomes | One terminal VALID or UNAVAILABLE row; retry up to 24h; correction append-only | Missing outcomes reduce valid evidence, disclosed |
| Unspecified baselines, uncertainty and accounting | Simple baselines, exact quote-fee accounting, stress costs, block sensitivity | More reports, no extra ML complexity |
| Two-person integration | Typed contracts, module ownership, PR dependencies, CI and reviewed release gates | Bootstrap before parallel work |

Unresolved empirical questions: Binance data availability and revisions, dependency version compatibility, actual class frequencies, calibration quality, strategy performance, local latency, data continuity and long-run market behavior. These cannot be eliminated by documentation; each has a test or reporting gate. Operational demo is not financial product readiness. Team must decide repository visibility, Python/package pins, deployment host and actual UTC experiment dates in PR-01/02. No implementation or deployment was performed while preparing these docs.

## Scope update (2026-12-16)

The team's focus is data preprocessing, model training, tuning and evaluation. The table above records the original v1.3 decisions; rows about the strategy, database or worker now apply to optional work.

| Change | Detail |
|---|---|
| Core and optional split | [SCOPE.md](SCOPE.md). Backtest, SQLite, worker and 72-hour evidence are optional, not removed |
| Tuning required | The folds 1–2 hyperparameter comparison was optional; it is now required, with a proposed grid in the config |
| Signal policy separated | PR-05 keeps the signal policy; the position engine moved to optional PR-07 |
| Core dashboard | No database or worker: saved results plus an on-demand prediction that is never stored (architecture 7.0) |
| Deployment | The dashboard is deployed in PR-10 and updated in PR-15 |
