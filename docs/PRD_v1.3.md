# Product Requirements Document (PRD)
## CryptoPulse ML — Cryptocurrency Trend Prediction & Automated Signal System

**Version:** 1.3 — proposed implementation baseline (team approval required)  
**Revision date:** 2026-12-15  
**Companion:** [ARCHITECTURE_v1.3.md](ARCHITECTURE_v1.3.md)  
**Scope update:** 2026-12-16. See [SCOPE.md](SCOPE.md). Items marked **[Optional]** are specified but not required for release.  
**Delivery:** Two-person ML semester project; research/demo, not a commercial financial service.

## 1. Problem and proposed solution

Financial time series are noisy, non-stationary and temporally dependent. Random splits, raw-price memorization, future data, uncalibrated probabilities and optimistic fill assumptions can produce misleading results. CryptoPulse ML compares three supervised classifiers using causal hourly BTC/USDT features, forecasts a three-hour reference-price outcome, and shows confidence-gated signals with an honest evaluation of their quality. A simple deployed Streamlit dashboard displays the saved evaluation results and an on-demand prediction. **[Optional]** A separate cost-aware long-only reference-price paper strategy, and a scheduled worker that records evidence without a browser session.

The BUY, HOLD and SELL classes denote directional market outcomes, not investment instructions. SELL can close an existing long or leave the strategy flat; it never opens a short. A reference-price simulation is not evidence that a price could have been executed after inference.

## 2. Scope

### In scope: core
- Binance public spot OHLCV through CCXT, approximately 24 months of hourly decisions per asset, plus documented warm-up and outcome buffers. BTC/USDT is the only training and live-inference asset. ETH/USDT is reserved for locked zero-shot evaluation on matching UTC dates.
- Exactly 17 ordered causal features, three-class labels, Logistic Regression, Random Forest and XGBoost; natural class frequencies in the primary comparison.
- Regular hourly indexing, five purged expanding development folds, a locked final 15% BTC holdout, development-only calibration and threshold/model selection.
- Classification, probability quality, statistical uncertainty, explainability and classification baselines.
- A predeclared, development-only hyperparameter comparison for all three models.
- One simple read-only Streamlit dashboard, deployed; reproducible reports and documented failures.

### In scope: optional
- Stateful reference-price backtesting, cost sensitivity and economic baselines.
- One hourly BTC worker, separate prediction/outcome/trade/status records in a local SQLite database; CSV exports for research evidence.
- At least 72 consecutive valid scheduled prediction cycles, followed by outcome reconciliation.

### Out of scope
Real orders, private exchange keys, wallets, derivatives, shorts, leverage, pyramiding, portfolio allocation, ETH live trading, HFT, deep sequence models, paid accounts, subscriptions, multi-tenant/cloud scaling, real-time broker execution, and commercial launch. A genuinely prospective quote-based fill mode and historical sub-hour execution replay are future work; do not mix their results with the reference-price strategy. No automatic model retraining in this release.

## 3. Users

| User | Need |
|---|---|
| Academic evaluator | Inspect causal features, split boundaries, precommitted selection, reproducible results and limitations. |
| Student developer | Implement against stable contracts, run offline tests, reproduce training and review changes in small PRs. |
| Demo operator | View saved results, the latest prediction and its confidence, and see when data is stale or unavailable. **[Optional]** Reference-price equity, pending outcomes and worker failures without generating duplicate writes. |

## 4. Functional requirements and acceptance

| ID | Requirement | Acceptance criteria |
|---|---|---|
| FR-1 | Historical and live data | Paginated source-specific snapshots, UTC hourly grid, positive finite prices, consistent OHLC, finite nonnegative volume, explicit gaps, deterministic handling of duplicates/conflicts, no incomplete bars in features. Refetch or invalidate; never mix exchanges or fabricate data. |
| FR-2 | Shared causal features | Exactly the architecture's 17 columns. Each row is calculated using a maximum trailing 300-slot window and at least 250 contiguous valid candles (configurable, frozen per run). Identical canonical windows yield matching training and serving values. A valid flat candle yields body_ratio=0. Future-bar perturbation cannot change earlier features. |
| FR-3 | Three-class reference target | Entry Open[t+1], exit Open[t+4], gross return; BUY if above +0.004, SELL if below -0.004, otherwise HOLD including equality. Missing/invalid required candles or opens invalidate labels. No label from information beyond its allowed boundary. Label generator is offline-only; pure return/class mapping may be reused by reconciliation after maturity. |
| FR-4 | Temporal evaluation | Split full regular decision grid before filtering. Final 15% locked; five development folds, gap=4. All development target endpoints (including calibration/selection labels) strictly precede test start; validation-role boundaries are purged too. Fit learned transformations within the appropriate training fold. |
| FR-5 | Model and confidence policy | Three unweighted primary candidates. Freeze model configurations using development only; calibrate on chronological OOF folds 3–4, select threshold/champion on fold 5, then refit base estimators on allowed development rows and preserve fitted calibrators. Argmax first; ties abstain. Threshold grid, coverage >=10%, minimum 100 directional signals; separate BUY/SELL precision/counts. No feasible threshold means probability-only: no BUY/SELL signals (and no **[Optional]** strategy entries). |
| FR-6 | Evaluation | Preselect champion before opening test. Report all frozen candidates on common valid BTC timestamps, same dates for ETH zero-shot. Report class metrics, calibration, block-bootstrap uncertainty, explainability and baseline comparisons (plus **[Optional]** reference strategy metrics). Record failed targets, not just successes. |
| FR-7 | **[Optional]** Long-only reference paper strategy | Shared pure strategy engine for replay and worker; at most one long. Explicit pending entry/exit, both-side fees/slippage, sizing and exact three-hour maximum reference-holding deadline; mandatory exit independent of prediction success. Reference fills, actual record times and pending/unresolved events distinguished. |
| FR-8 | **[Optional]** Audit and persistence | SQLite is canonical; atomic transactions, unique IDs, foreign keys and durable state. Prediction/outcome/trade/worker-status and as-recognized equity-mark history append-only. CSV exports of consistent snapshots. All predictions (including HOLD) get a fixed-horizon outcome or terminal unavailable status; trade P&L stays separate. |
| FR-9 | **[Optional]** Hourly worker | BTC only. One run per UTC hour, default 5-second grace, prediction committed within 120 seconds of scheduled decision or cycle skipped. Exact expected closed candle only. Reconcile/handle mandatory exits even if new prediction fails. No historical live-prediction backfill; retries/restarts must not duplicate records. |
| FR-10 | Read-only dashboard | Shows saved evaluation results, model version and threshold (or probability-only), and an on-demand prediction from the latest closed BTC candles: probabilities, class, signal and reason, candle time, outcome window, features and price chart. Labelled as not stored, not evidence and not advice. Stale, missing or unreachable data shows a reason and no prediction. Never trains, writes, schedules or trades. Deployed with a recorded smoke test. |
| FR-11 | Reproducible delivery | Pinned runtime/dependencies, configs and snapshot hashes, pre-test freeze manifest, trusted model bundle, offline CI, clean setup instructions and dashboard deployment smoke test. **[Optional]** Persistent volume and restart recovery. |
| FR-12 | **[Optional]** Worker evidence views | Latest scheduled/actual prediction time, signal/action distinctions, status/freshness, outcomes, pending positions, reference-price equity and costs. Warnings for gaps and unavailable metrics; read from the database, with no worker calls or writes. |

## 5. Fixed target and policy

For decision candle `t` (timestamp = open time), its close and the next bar's scheduled open are the same UTC boundary. The reference outcome is `(Open[t+4] / Open[t+1]) - 1`, measured over three hourly intervals. Default gross threshold `tau=0.004`; fee `f=0.001` and modeled slippage `s=0.0005` per side; approximate round-trip cost 0.30% and net-edge buffer 0.10%. These are illustrative assumptions, not guaranteed fills or fee tiers. Threshold labels are gross; actual simulated P&L is net of costs.

The calibrated winning class must be directional and meet the selected threshold to emit BUY/SELL; otherwise emit HOLD (neutral, rejected, tie or disabled reason is recorded). Candidate thresholds: 0.35, 0.38, 0.40, 0.42, 0.45, 0.48, 0.50, 0.55, 0.60, 0.65. Starting candidate 0.42, exploratory preferred range 0.42–0.45, desired coverage 10–15%; no guarantee. Full selection procedure and tie-breaks are normative in the architecture.

**[Optional]** Default capital 10,000 USDT, maximum fraction 1.0, no leverage. A BUY while flat can enter, SELL while long may exit early, maximum three-hour holding triggers an exit even without a signal, and BUY while long cannot add. Do not re-enter at the same reference timestamp as an exit. The simulation uses historical candle opens as reference marks, including deterministic retrospective timeout reconciliation. It must not be marketed as a prospective execution system. Missing prices do not become invented fills.

## 6. Non-functional requirements

- Causal and reproducible: UTC, explicit as-of times, deterministic feature policy, pinned dependencies and data/model/config/commit hashes; no locked-test tuning. Bitwise reproducibility is not promised across hardware.
- Reliability: bounded retries/timeouts, validated fresh cache only. **[Optional]** Lock against concurrent worker runs, transaction-safe writes, restart reconciliation and explicit missed cycles.
- Latency: target <2 seconds for local latest-row feature computation plus inference, measured separately from fetch and dashboard latency (and **[Optional]** storage and overall worker latency). Record environment, measurements and failures.
- Security: public data only, no private trading credentials or wallets, trusted local artifacts only (joblib is not safe for untrusted inputs), secrets/runtime DB not committed, read-only UI. Do not expose the database or internal worker publicly.
- Maintainability: module contracts, pure shared domain functions, dependency injection for clock/data access, unit/integration (and **[Optional]** replay) tests, small reviewed PRs, documented CLI and deployment/rollback.

## 7. Success metrics (experimental, not guarantees)

| Layer | Goal / required report |
|---|---|
| Classification | Directional precision >=55% exploratory; report directional coverage and both counts; macro/weighted F1, per-class precision/recall/F1, balanced accuracy, accuracy, confusion matrix. |
| Discrimination | Macro OVR ROC-AUC >0.56 and +0.03 vs Logistic Regression exploratory; undefined when class absent. |
| Probability quality | Multiclass log-loss, Brier score and reliability diagrams, raw vs calibrated on locked test only as predeclared reports. |
| Uncertainty | Paired 95% block-bootstrap intervals; 24-hour primary block, 4/72-hour sensitivity, 2,000 repeats; disclose limitations. |
| **[Optional]** Economic simulation | Exploratory net return >0% and profit factor >1.15; also drawdown, hourly-equity Sharpe, trade count, win rate, turnover, exposure, average net trade, total costs; compare cash and cost-aware buy-and-hold plus simple rule baseline. |
| Cross-asset | Same locked UTC dates, no ETH training/tuning; separate ETH metrics, no promised score. |
| **[Optional]** Operational | 72 consecutive on-time valid predictions (one per hour); failed/missed cycles visible; final horizon matured and all 72 outcomes valid for full evidence, otherwise explicitly incomplete. |

Directional precision = correct directional signals / all emitted directional signals, with true HOLD counted as a miss; coverage = emitted directional signals / valid decisions. If there are no signals, precision is undefined and coverage is zero. **[Optional]** Profit factor uses positive net trade P&L divided by absolute negative net trade P&L; undefined if no losses or no completed trades (disclose). State the hourly return frequency and 8,760 annualization factor for Sharpe; no guaranteed profitability.

## 8. Risks and mitigation

| Risk | Mitigation |
|---|---|
| Regime change / weak edge | Baselines, chronological folds, sequential test segments and calibration (plus **[Optional]** forward evidence); report negative results. |
| Leakage / overlapping labels | Complete grid, endpoint assertions across every split/OOF role, future perturbation and test freeze. |
| **[Optional]** Misleading paper returns | Explicit idealized reference mode, adverse costs and stress scenarios; no claim that next-open fills are available after prediction. |
| Missing candles or data delay | Strict quality and freshness, skip signal. **[Optional]** Reconcile reference outcomes and mandatory exits independently. |
| Training-serving skew | Fixed trailing context, shared computation, artifact schema hash and replay parity. |
| **[Optional]** Worker crash / duplicated state | SQLite atomic commits, deterministic cycle/event IDs, locks, replay tests and append-only events. |
| Two-person integration conflicts | PR-01 shared contracts, ownership plan, one independent reviewer and CI; see delivery docs. |

## 9. Deliverables and release gates

Deliver the source/config, versioned raw snapshot manifests and processed features, training/OOF evidence, frozen candidates and champion artifact, locked BTC and aligned ETH reports, explainability, CI test output, the deployed dashboard with its deployment runbook and final limitations. **[Optional]** Reference backtest/benchmarks, SQLite export evidence, worker runbook and 72-hour evidence. Store large runtime outputs outside Git and document their retrieval/hash. The release is a research demo even if the predictive/economic targets fail; in that case do not claim a successful trading strategy. A missing feasible operating point is a valid research result and disables BUY/SELL signals (and so any **[Optional]** strategy entries).

Implementation phases and ownership: [PHASES.md](PHASES.md), [TEAM_OWNERSHIP.md](TEAM_OWNERSHIP.md), [PR_PLAN.md](PR_PLAN.md). Release checklist and exact technical contracts: [ARCHITECTURE_v1.3.md](ARCHITECTURE_v1.3.md). If an implementation decision changes these requirements, update both docs/config through an approved PR before experiments.
