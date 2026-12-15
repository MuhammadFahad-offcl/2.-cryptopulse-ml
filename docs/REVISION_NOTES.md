# v1.2 -> v1.3 revision notes

Proposed decisions for both developers to approve before implementation. v1.2 remains unchanged; v1.3 supersedes it as the active baseline once accepted. Core assets, timeframe, 17 features, three classes and models, 85/15 holdout, 5 folds, 4-row purge, 0.40% label threshold, confidence grid, spot-only simulation and dashboard remain intact.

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
