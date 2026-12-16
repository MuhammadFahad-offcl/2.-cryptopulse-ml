# System Architecture & Design Decisions
## CryptoPulse ML — End-to-End ML Pipeline

**Version:** 1.3 — proposed implementation baseline (team approval required)  
**Revision date:** 2026-12-15  
**Companion:** [PRD_v1.3.md](PRD_v1.3.md)  
**Scope:** BTC/USDT spot direction classification; ETH/USDT zero-shot only; no real orders. **[Optional]** reference-price paper simulation and hourly worker.  
**Scope update:** 2026-12-16. See [SCOPE.md](SCOPE.md). Items marked **[Optional]** are specified but not required for release.

## 1. Architecture and invariants

```mermaid
flowchart TD
  A[Binance public OHLCV] --> B[Ingestion and UTC validation]
  B --> C[Shared causal feature engine]
  B --> D[Offline target generation]
  C --> E[Purged walk-forward trainer]
  D --> E
  E --> F[Freeze candidates, calibrators and champion]
  F --> G[Locked BTC evaluation and aligned ETH evaluation]
  G --> R[Saved reports]
  R --> M[Read-only Streamlit dashboard]
  C --> P[On-demand inference and signal policy]
  F --> P
  P --> M
  G -.-> H[Optional: reference backtest]
  C -.-> I[Optional: hourly BTC worker]
  F -.-> I
  I -.-> J[Optional: position policy]
  J -.-> K[Optional: SQLite evidence and state]
  B -.-> L[Optional: reconciler]
  L -.-> K
  K -.-> M
```

Solid lines are core; dotted lines are optional.

1. Single feature implementation and canonical bounded input context in offline/live paths. Labels generated offline; shared pure domain return/class functions only accept already-available prices and are allowed in reconciliation. Live model inference must not import offline labeling or training.
2. Full regular hourly decision index before invalid sample filtering. Test data/labels may not influence training, hyperparameters, calibration, threshold or champion selection.
3. Class prediction, confidence-gated signal, portfolio action, fixed-horizon outcome and simulated trade P&L are separate concepts. Signal code is shared between evaluation and the dashboard. **[Optional]** Signal and strategy code shared between backtest and worker.
4. The dashboard reads only. **[Optional]** One independent hourly worker calls a reconciliation library. Persistence is SQLite with append-only audit history and transactional derived state. CSV is an export, not a second source of truth.
5. The on-demand prediction is made after its reference open and is never a fill. **[Optional]** Primary paper results are **idealized reference-price** results, not fillable quotes or real execution. A five-second grace and network/compute latency make the opening reference earlier than actual inference. The benchmark remains useful for a consistent research target; it does not prove trade feasibility. No prospective quote-based mode is required in v1.3.

## 2. Data ingestion (`src/data/fetcher.py`)

| Field | Contract |
|---|---|
| Exchange / symbols | Binance public spot OHLCV via CCXT; `BTC/USDT`, `ETH/USDT`; live inference (and the **[Optional]** worker) is BTC only. No alternate exchange substitution. |
| Interval / timestamp | 1h; UTC timezone-aware candle **open** timestamp; unique, sorted, exactly aligned to hour. End = open + 1h. |
| OHLCV | finite positive O/H/L/C; finite volume >=0; High >= max(Open, Close), Low <= min(Open, Close), High >= Low. Invalid rows are explicitly flagged. |
| Snapshot | Immutable versioned Parquet raw responses and canonical grid, source/symbol/timeframe, requested and returned bounds, retrieval UTC, data quality, SHA-256 and schema version. |
| History | Freeze exact UTC decision start/end before fitting (approx. 24 months, ~17,520 slots per asset; measure actual). Fetch up to 300 preceding warm-up slots and up to four subsequent reference slots where available; these are context, not extra scored decisions. |

Backfill uses paginated requests with bounded timeout, rate-limit-aware retry/backoff, monotonic cursor and no-progress detection. Deduplicate identical observations; conflicting duplicates require same-source refetch, otherwise quarantine/invalidate and log. Reindex to complete UTC hourly grid. Refetch gaps; do not forward/backward-fill, fabricate bars, compress timeline or silently mix sources. Validate finalized OHLCV before use; fresh cached Binance data is allowed only for exact requested timestamp and source, with the finalized bar retrieved after its end plus grace. Cache cannot make stale data current.

Closed feature row is eligible only at `as_of_utc >= candle_end + grace_seconds` and when source validation succeeds. Active bar fields never enter features.

**[Optional]** Separate `get_reference_open(asset, open_time, as_of_utc)` returns a validated positive open (including the newly started bar's Open once available), its source and observed-at timestamp, or unavailable; it must not expose active High/Low/Close/Volume to feature generation. A late or revised exchange observation is logged with source provenance; snapshots already used for frozen experiments remain immutable. First accepted reference open is recorded with retrieval metadata and never silently overwritten.

Offline and live fixtures include missing, malformed, flat, duplicate, conflicting and active rows. Provider exceptions are classified (timeout, rate limit, invalid response, missing data) and do not trigger alternate-source substitution.

## 3. Target engineering (`src/domain/target.py`, `src/data/labeling.py`)

Decision candle `t` opens at `T`; scheduled decision = `T + 1h`. Entry reference = Open[t+1] at `T + 1h`; exit reference = Open[t+4] at `T + 4h` (three elapsed hours). Example: candle 09:00–10:00; entry reference 10:00; scheduled exit 13:00. A 10:00:08 prediction cannot guarantee a 10:00:00 fill.

`R_gross = Open[t+4] / Open[t+1] - 1`.

`SELL = 0` when R < -tau; `HOLD = 1` for -tau <= R <= +tau; `BUY = 2` when R > +tau. Default tau 0.0040. Use one pure `classify_return` implementation; calculate from positive price values using their canonical decimal-string representation and Decimal arithmetic, treating values within the configured return-space absolute tolerance (1e-12) of either boundary as HOLD. Exact +/-tau therefore map to HOLD. Store both integer mapping and names; validate model/calibrator classes.

Labels require valid closed decision bar, valid complete bars t+1 through t+3 and a valid Open[t+4]; t+4 need not be closed. Missing or invalid required bars/open invalidate target. `target_end_utc` is t+4 open time. Last four decisions without future data remain unlabeled; if outcome buffer exists, label only the predeclared decisions with mature data. Feature invalidity and label invalidity remain separate flags. Offline `build_labels(grid, decision_index, config)` returns entry/exit references, target end, gross return, class and status aligned to original index. It never affects feature calculation.

Cost defaults: f=0.001 taker fee per side, s=0.0005 adverse slippage per side, minimum net-edge buffer=0.001. Approximate round-trip friction 0.003, threshold 0.004. For quote-notional fees, fully invested net return is `(P_exit*(1-s)*(1-f))/(P_entry*(1+s)*(1+f))-1`. Gross +0.4% yields about +0.099% net under base assumptions. Fees/slippage are illustrative, configurable, verified/disclosed and stress-tested; a gross class or confidence score does not guarantee profit.

## 4. Feature engineering (`src/features/pipeline.py`)

All feature rows are based on the current **closed** candle and past valid candles only. No raw OHLCV fields in X. Scale normalization is not a proof of stationarity.

| # | Feature | Exact definition / convention |
|---|---|---|
| 1 | ret_1h | ln(C[t]/C[t-1]) |
| 2 | ret_4h | ln(C[t]/C[t-4]) |
| 3 | ret_12h | ln(C[t]/C[t-12]) |
| 4 | ret_24h | ln(C[t]/C[t-24]) |
| 5 | rsi_14 | Wilder average gains/losses, 14 changes; 100-100/(1+RS); positive gain and zero loss => 100, reverse => 0, both zero => 50 |
| 6 | macd_hist_norm | (EMA12-EMA26-EMA9(EMA12-EMA26))/C[t] |
| 7 | dist_ema_12 | (C[t]-EMA12)/EMA12 |
| 8 | dist_ema_26 | (C[t]-EMA26)/EMA26 |
| 9 | dist_ema_50 | (C[t]-EMA50)/EMA50 |
| 10 | ema_spread_12_26 | (EMA12-EMA26)/EMA26 |
| 11 | atr_14_norm | ATR14/C[t]; true range=max(H-L, abs(H-prevC), abs(L-prevC)) |
| 12 | bb_pct_b | (C[t]-lower)/(upper-lower); SMA20 +/-2 population stds |
| 13 | bb_width | (upper-lower)/SMA20 |
| 14 | vol_zscore_24 | (V[t]-mean24)/(population_std24+epsilon) |
| 15 | body_ratio | (C[t]-O[t])/(H[t]-L[t]); valid flat candle => 0 |
| 16 | hour_sin | sin(2*pi*UTC open hour/24) |
| 17 | hour_cos | cos(2*pi*UTC open hour/24) |

**Canonical context:** For every decision row, select at most the last W=300 expected slots ending at t, discard everything before the most recent invalid/missing row, and require at least M=250 contiguous valid candles including t. Both W and M are artifact-bound configuration; W>=M>=250. Calculate recursive indicators from the start of this exact bounded contiguous suffix for every row. Training must not compute EMA/RSI/ATR from full history if serving uses only a suffix. Optimization is allowed only with proof of numerical equivalence. If t is invalid, no earlier row may substitute for it.

EMA: recursive `ewm(span=n, adjust=False, min_periods=n)` initialized with first valid value of suffix; MACD signal EMA starts at first valid MACD line. Wilder RSI uses simple average of first 14 price changes as seed, then `(prev*13 + current)/14`; ATR seeds with mean of first 14 true ranges (first bar TR=H-L), then same recursion. SMA and rolling std windows end at t, ddof=0. Volume epsilon defaults to 1e-12 in input volume units. Near-zero denominators are invalid except volume epsilon and valid flat candle handling. For range flatness use relative tolerance 1e-12 times max(abs(O),abs(H),abs(L),abs(C)); all OHLC must agree within tolerance and pass ingestion validation. For Bollinger width near-zero use tolerance relative to SMA20; other price denominators must be finite and positive. Do not manufacture infinity or impute gaps. Set invalid features/status on warm-up/undefined values; never pass non-finite X to model.

`FEATURE_COLS` single ordered constant; `FeaturePipeline.transform(grid)` returns indexed ordered features and validity metadata (metadata is not part of X). `transform_latest(grid, expected_open)` uses the same row kernel and either returns that exact row or an invalid reason. Artifact stores names/order, numeric conventions, feature version and W/M. Validate exact 17 columns, finite numeric values and class schema at inference. Test actual historical transform vs live latest-row output with relative/absolute tolerance 1e-9, future perturbation, gap resets, constant data, zero denominator and flat bars.

## 5. Temporal training (`src/models/`)

### 5.1 Splits and freeze boundary

Define complete decision index (not warm-up or outcome buffer) before invalid filtering. Last 15% by timeline is locked BTC test (choose integer boundary `floor(0.85*N)`); development precedes it. Purge decisions whose target endpoint >= next boundary. At any boundary starting index j, last permitted preceding target decision j-5 (exit j-1), conservatively excluding j-4 through j-1. Construct five expanding folds on complete development grid via `TimeSeriesSplit(n_splits=5, gap=4)`; filter within folds only afterward. Timestamp-aware fallback if regular grid cannot be constructed. Test feature context may include preceding candles, not future information. Every development label, including OOF, calibration and selection, must have `target_end_utc < test_start_utc`. Validation rows whose endpoints cross the following fold/role boundary are excluded from that role. Record complete indices, actual timestamps, all filtered counts, class frequencies and source hashes. No locked labels or test metrics in iterative development or CI. Persist separate development and locked snapshot/index manifests; trainer receives only permitted development feature/label rows and preceding context, not test labels or prices needed to calculate them. B keeps locked evaluation inputs/commands separate until the reviewed freeze (use restricted storage if available, otherwise documented procedural isolation; not a claim of enforced blinding).

### 5.2 Primary candidates

| Candidate | Initial fixed parameters |
|---|---|
| Multinomial Logistic Regression | Pipeline(StandardScaler(), LogisticRegression(C=0.1, max_iter=2000, solver=lbfgs, class_weight=None, random_state=42)); confirm multinomial behavior in pinned version. |
| Random Forest | n_estimators=300, max_depth=6, min_samples_leaf=25, max_features=sqrt, class_weight=None, n_jobs=-1, random_state=42 |
| XGBoost | n_estimators=400, max_depth=4, learning_rate=0.03, subsample=0.8, colsample_bytree=0.8, objective=multi:softprob, num_class=3, eval_metric=mlogloss, reg_alpha=1.0, reg_lambda=2.0, random_state=42 |

Encode target 0/1/2 for all; map columns using actual `classes_` and validate exact set. Primary models unweighted; fit scaler only on current training rows. Optional weighted variants explicitly separate, weights training-fold-only, calibration on natural distribution. No binary `scale_pos_weight` substitute. If a required training/calibration slice lacks a class or enough valid observations, report failure; do not silently remap/drop classes. No tuning on ETH/test. Fit all candidates using common valid samples and fixed seeds; record versions and thread settings.

### 5.3 Concrete OOF calibration and champion protocol

1. Use folds 1–2 for the required, predeclared, development-only hyperparameter comparison. Record the grid (`models.tuning_grid` in config) before running and report every configuration's score. The parameters in 5.2 are the starting point and are part of the grid. Choose per-model parameters by mean fold multiclass log-loss, ties simpler config then stable order. Do not use later folds for hyperparameter changes.
2. Generate strictly chronological OOF predictions on folds 3, 4, 5 using frozen candidate parameters, fold-local preprocessing and the purge. Training for each fold can use earlier valid development labels; each OOF row is unseen by its base model. Purge labels crossing subsequent role boundaries.
3. For each candidate, fit a single multiclass temperature calibrator on naturally distributed OOF probabilities of folds 3–4. Fixed default: clip p to epsilon=1e-12, normalize, use `softmax(log(p)/T)`; choose T by minimizing multiclass log-loss on bounded T in [0.05,20], deterministic scalar optimization. Persist T, class mapping and fitting date range. Identity (T=1) is baseline reporting only unless predeclared as a separate candidate; numerical/calibration failure disables that candidate's calibrated signal. Fold 5 labels never fit the calibrator.
4. On fold 5 calibrated predictions, apply argmax-first policy. For each candidate threshold compute combined directional precision, coverage, BUY/SELL precision/counts. Feasibility: coverage >=0.10 and total signals >=100. Choose maximum combined directional precision, ties higher coverage then higher threshold; record all grid scores. Preferred 0.42–0.45 and 10–15% coverage are exploratory, not selection constraints. Report BUY-specific weakness even when combined precision is high.
5. Choose champion among feasible frozen candidates by lowest fold-5 calibrated multiclass log-loss, ties higher combined directional precision, higher coverage, then simpler model order LR/RF/XGB. This is a predictive objective, not an optimization of strategy profit. If none feasible, choose lowest-log-loss successfully calibrated candidate for probability-only demonstration (no threshold/entries); if none calibrates, stop release and report failure. Infeasible individual candidates have coverage 0, precision N/A, strategy disabled. Report raw vs calibrated class metrics for successfully fitted models.
6. Refit each frozen base estimator on all permitted development rows; preserve its fitted OOF calibrator and selected threshold unchanged. OOF-to-full-fit calibration transfer is not guaranteed; report locked-test reliability and shift, never adjust on test. Freeze all candidates, mappings, thresholds, champion and evaluation plan in reviewed manifest before opening test. Do not reselect after evaluating test. A substantive post-test correction requires a new protocol/new untouched future test or labeling the revised analysis exploratory.

### 5.4 Signal policy (`src/domain/signal.py`)

Validate finite nonnegative probabilities, sum approximately 1 (tolerance 1e-9), class labels correct; reject malformed output. Record the calibrated argmax class before confidence gating (null/ambiguous for ties), calibrated probabilities, emitted signal and reason; uncalibrated probabilities may be retained separately for research diagnostics. If tied within 1e-12, emit HOLD with reason TIE; otherwise emit BUY or SELL only if directional winner and p >= candidate theta. Neutral winner => HOLD/NEUTRAL; directional winner below theta => HOLD/LOW_CONFIDENCE; missing feasible theta => HOLD/DISABLED. Invalid features/model => no prediction (not HOLD). A portfolio action is separate; signal does not imply a trade. Same policy offline/live.

### 5.5 Artifact (`src/models/bundle.py`)

Trusted local versioned joblib bundle plus JSON manifest: actual fitted base estimator/pipeline, actual fitted calibrator (temperature and method), feature names/order/version/hash and W/M, target/version and class encoding, threshold grid/constraints/selection results/selected threshold or null, model candidate/parameters/weighting, OOF roles and dates, train decision range/last target endpoint, source and symbol, config/data hash, git commit, dependency/runtime versions, seed, development metrics, experiment/freeze ID and artifact SHA-256. Put hash in external manifest (not recursive self-hash). Keep test metrics in immutable separate report referencing frozen artifact hash, not rewritten bundle. Validate expected schema/config/model compatibility and hash; do not load untrusted serialized artifacts. No fabricated metrics. **[Optional]** Manual promotion at cycle boundary only when FLAT and no pending intent; preserve older per-prediction target settings for reconciliation.

## 6. Evaluation (`src/evaluation/`)

### Classification and explainability

Compare frozen candidates on identical valid BTC test timestamps; report coverage of valid vs expected grid and missing reasons. Metrics: confusion matrix with SELL/HOLD/BUY order, class counts/precision/recall/F1, macro/weighted F1, balanced accuracy, accuracy, macro OVR AUC (N/A absent class), multiclass log-loss, Brier = mean of sum over three classes of squared probability error (range 0–2), reliability diagrams, directional precision/coverage and per-direction counts/precision. Undefined denominator => N/A, not fake zero. Show sequential time segments and raw vs calibrated. Baselines: most-frequent training class, training empirical prior probability predictor, and predeclared past-return momentum (classify prior 3h gross close return with tau; no future values; deterministic one-hot classification only, not probability-quality comparison). Do not claim causal validity from correlations. Feature ablation optional development-only experiment.

SHAP TreeExplainer for RF/XGB where pinned versions support it; document raw margin vs probability output and validated background/perturbation choice, use development-only background. Explain LR with standardized coefficients and/or held-out permutation importance. No SHAP-based tuning on locked test.

ETH zero-shot: apply frozen BTC champion and same pipeline/calibrator/threshold without ETH retraining, tuning or calibration. Use exactly BTC locked UTC decision interval; earlier ETH data context only. Report ETH valid coverage and separately comparable timestamp intersection if missingness differs. No broad generalization claim.

### Uncertainty

Use paired moving-block bootstrap over original chronological hourly grid, retaining invalid slots/masks (do not compress gaps). Primary block length 24 hours, sensitivity 4 and 72 hours, 2,000 repetitions, seed 42, percentile 95% CI. Draw same blocks for paired candidates; ignore invalid samples after resampling; disclose degenerate replicates (e.g. missing classes). Classification metric differences are primary, as are **[Optional]** mean hourly strategy equity-return differences. Resampled return sequences are not new executable strategies; do not claim independent trades or precise drawdown uncertainty from arbitrary stitching. McNemar optional supplementary only; overlapping labels undermine its independence assumptions and it is not a test of AUC differences.

### [Optional] Reference-price strategy (`src/domain/strategy.py`, `src/evaluation/backtest.py`)

This whole subsection is optional. To report it on the locked test, its code and cost scenarios must be merged and predeclared in the freeze manifest before the test is opened; a backtest run on the locked period afterwards is labelled exploratory.

Use one state machine for backtest and live simulation. It consumes timestamped signals, clock ticks, valid reference opens and explicit events; never reads future prices when deciding. States: FLAT, PENDING_ENTRY, LONG, PENDING_EXIT. Entry/exit intent contains intended reference time, associated prediction ID if any, trade ID, frozen cost/config version and reason. Historical replay processes each chronological decision/clock tick, even when prediction features are invalid.

| Current state | Event | Action |
|---|---|---|
| FLAT | Valid BUY and no same-reference-time exit | Create entry intent for next open; enter PENDING_ENTRY; fill when valid reference observed. |
| FLAT | SELL/HOLD/no prediction | No action. |
| PENDING_ENTRY | Price available before expiry | Record reference fill, quantity/cost; enter LONG with deadline reference entry +3h. |
| PENDING_ENTRY | Missing reference | Retry bounded; ignore new signals; cancel at reference time +2h if still unresolved (expiry check before fill); return FLAT, log reason. No retroactive new signal. |
| LONG | Clock >= deadline | Create mandatory exit at deadline reference timestamp even if no model prediction or worker was down. |
| LONG | SELL before deadline | Create exit intent for signal's next open; enter PENDING_EXIT. |
| LONG | BUY/HOLD/no prediction before deadline | Maintain; never add. |
| PENDING_EXIT | Valid intended reference price | Record reference exit; return FLAT; do not enter again at same reference timestamp. |
| PENDING_EXIT | Price missing | Stay pending, block new entries and keep reconciliation/status warning. Do not cancel into FLAT or invent a fill. Escalate after 24h for manual investigation; unresolved exposure is disclosed. |

Timeout is clock-based in UTC elapsed hours, not count of successful predictions. Forced exit takes priority over discretionary signal. If a pending entry resolves late, age the position from its reference time and check timeout immediately; ignore signals during unresolved entry. A pending earlier exit is not overwritten by a later timeout; log delay/exposure and reconcile original intent. All retroactively observed reference fills include actual record time and `REFERENCE_ONLY` flag. Reference exits can be reconciled after downtime because deadline was known at entry; no missed signal is reconstructed. Historical replay assumes reference prices observable at modeled schedule when valid; gaps use same pending/cancel rules. Late-observation behavior is tested separately with fake clock. Never claim actual execution or that deadline guarantees physical liquidation.

Fee basis = quote notional; adverse entry fill `P_ref*(1+s)`, exit `P_ref*(1-s)`. Entry budget = cash*position_fraction; qty = budget/(entry_fill*(1+f)); fee = qty*entry_fill*f; debit qty*entry_fill+fee. Exit credit qty*exit_fill*(1-f); exit fee qty*exit_fill*f. Use deterministic numeric precision; never overspend; rounding policy disclosed, no exchange lot-size claims. Cash compounds, no borrowing. Entry and exit net P&L uses the same qty. Initial capital 10,000 USDT and fraction 1.0. Mark equity on regular hourly grid = cash + qty*valid mark (closed candle close), explicitly disclose missing marks; do not silently fill price gaps. Pending exposure remains in ledger. For live forward evidence mark as-recognized state after cycle processing; late reference fills are recorded when recognized, and historical marks are not revised. Report delayed fills separately; forward as-recognized equity may differ from idealized historical replay. Use regular contiguous hourly equity returns for Sharpe (sqrt(8760), risk-free zero; N/A with missing required marks or zero variance); drawdown on available marks explicitly flagged if incomplete. Annualized return if reported uses elapsed hours and is illustrative. Turnover = sum of absolute simulated quote notionals / initial capital; exposure = fraction of elapsed hourly intervals in LONG/PENDING_EXIT with filled entry; separately disclose pending entry. Report net return, drawdown, Sharpe, annualized return if appropriate, trade count, win rate, profit factor, average net trade, turnover, exposure, fees and modeled slippage costs; undefined metrics N/A.

Start test FLAT. For normal fixed horizon, entry at t+1 and deadline at t+4. Predeclare common economic interval from the first test decision's next-open reference to the last test decision's next-open reference (terminal boundary). Score the final decision for classification, but do not initiate a new entry at the terminal boundary; process due exits and permitted SELL exits there, then mark remaining positions using that terminal reference Open and disclose open/pending state. Cancel still-pending entry intents at end and disclose; no new trades after window. Optional later liquidation is a separately labeled report. Compare cash-only, buy-and-hold (same initial capital, first reference entry and entry costs, same terminal mark convention and exit costs only if liquidated), and simple EMA12>EMA26 BUY / EMA12<EMA26 SELL / equality HOLD rule through same engine and dates. Begin equity at initial capital before first trade; mark intermediate hours with validated closed-candle closes, final equity with common terminal reference Open. If common start or terminal reference is invalid, report incomplete comparison rather than shift one benchmark silently. Base fees/slippage plus higher-cost scenario (0.20% fee, 0.10% slippage per side) and zero-cost diagnostic; preserve base selected model/signals/threshold. No latency-aware executable backtest claim; quote-based prospective mode and matching historical sub-hour replay future work.

## 7. Runtime and persistence (`app/`, `src/live/`, `src/storage/`)

Section 7.0 is core. Sections 7.1–7.3 are **[Optional]**.

### 7.0 Core dashboard and on-demand inference (`app/dashboard.py`)

Read-only Streamlit app with two views and no database.

1. **Saved results:** committed report files (class metrics, confusion matrix, reliability diagram, baselines, explainability, ETH), model version and hash, threshold or probability-only. Before the locked evaluation these are development results and are labelled so.
2. **Latest prediction:** on page load or refresh, take the expected latest closed BTC candle (`as_of >= candle_end + grace`), call `fetch_closed_window`, `transform_latest`, `predict_calibrated` and `emit_signal`. Show the probabilities, class, signal and reason, candle time, the 17 features, a price chart and the outcome window (scheduled decision to three hours later, which has already started).

The prediction is computed in memory, never stored, and labelled as not evidence and not advice. Stale, missing, invalid or unreachable data, or a missing or hash-mismatched artifact, shows the reason and no prediction; saved results stay visible. Page reruns never write, train or schedule.

**Deployment:** the model bundle stays out of Git. Fetch it from a team-controlled release or storage location and verify its SHA-256 against the committed manifest before loading. PR-10 chooses the host and must test that it can reach Binance public market data: some cloud and US-hosted servers receive HTTP 451 from `api.binance.com`. Binance documents `data-api.binance.vision` for public market data. Check that the host and its region comply with Binance's terms, and do not route around a restriction with a proxy.

### 7.1 [Optional] Timing and worker

One Linux host/process scheduler, UTC. Run once shortly after every hour (default grace 5s), bounded retries, exclusive non-overlap lock, no second reconciliation daemon. Worker uses injected clock/market provider. BTC only. `scheduled_decision_time_utc = feature_open + 1h`; actual generation and record times separately. Default deadline is scheduled +120s; only persist new predictions if correct expected closed candle, valid schema and probability, actual record time before deadline and fixed outcome maturity. A late/missed cycle is logged, never backfilled as live. No fallback to previous feature row. No auto-retraining. New models promoted only at flat/no pending state and cycle boundary after artifact validation.

Sequence:
1. Acquire lock, record attempt, identify expected hourly cycle; register missed cycles since prior run. Load trusted active artifact and durable state (artifact failure must not block existing trade reconciliation).
2. Fetch relevant source-consistent market data/opens with bounded deadlines; call `reconciler.reconcile_matured_outcomes` and pending trade reconciliation. Prioritize due exits and cap older-outcome work per cycle so a backlog cannot indefinitely block the new prediction or mandatory exit. Process mandatory due exit before any discretionary entry, even if no valid feature/model. Independent failures are logged; attempt what remains safe; carry unfinished reconciliation into a later cycle.
3. If prediction cycle already committed, do not regenerate or create new action; repair derived state only from committed events. Otherwise fetch/validate exact current closed features, infer, apply confidence policy; skip stale/late/invalid conditions with reason.
4. Atomically persist prediction, associated intent/event (or explicit NO_ACTION), and derived state. A newly observed reference may be filled in that transaction or later reconciliation; do not read it as feature. A timeout action can be independent of a prediction. Revalidate state and deadline in transaction; keep network operations outside transaction.
5. Append one hourly equity mark (or explicit unavailable mark) after the state updates and commit heartbeat/status and timing. Record actual observation/persistence times; a late reference fill changes equity when recognized, never silently rewrites old marks. Repeated runs check unique keys. If crash leaves an unfinished attempt, append recovery status and do not create a second prediction. Dashboard never invokes worker or reconciler.

Expected cycle identity `(exchange, asset, timeframe, scheduled_decision_time_utc)`; one successful prediction per cycle independent of model version. Prediction ID deterministically derived from cycle key. Intent/trade/event IDs deterministic by originating cycle or mandatory deadline + trade ID + event type. Reference outcome maturity = `feature_open+4h` (3h after scheduled decision); only calculate once required intervening closed bars and Open[t+4] available. Missing inputs remain pending, log retries; if inputs are still unavailable at reconciliation at or after maturity+24h, append terminal UNAVAILABLE outcome (no return/class) and disclose. If complete valid inputs are available at the first delayed reconciliation, record VALID with actual late observation time. Never replace terminal rows; a later correction is an explicit audit event and revised analysis is separate. Every prediction uses its own stored target version/tau and source (not current config). Outcome results include all emitted HOLD, ignored BUY/SELL and no-action predictions.

### 7.2 [Optional] SQLite contract (`src/storage/repository.py`)

Use stdlib sqlite3 with migrations, foreign keys enabled, WAL mode on local persistent disk, busy timeout and a single worker writer; dashboard read-only connection. Unique constraints plus transaction commit/rollback protect partial writes. Prediction/action/state atomicity, reconcile event/state atomicity, and idempotent retries tested with fault injection. Append-only audit tables never UPDATE/DELETE existing rows; mutable derived `position_state` is transactionally maintained and rebuildable from audit events. Snapshot exports read within a consistent transaction; no concurrent CSV writer. Back up DB using SQLite backup API and verify restore.

| Table | Minimum fields |
|---|---|
| predictions | prediction_id PK, unique cycle key, asset, exchange, timeframe, feature_open_utc, scheduled_decision_time_utc, generated_at_utc, recorded_at_utc, model_version/hash, feature_version, target_version, tau, p_sell/p_hold/p_buy, argmax_class, signal, signal_reason, theta nullable, data_status, feature_values_json, feature_vector_hash |
| outcomes | prediction_id PK/FK, status VALID/UNAVAILABLE, entry/exit_reference_time_utc, entry/exit_reference_price nullable, fixed_horizon_gross_return nullable, realized_class nullable, recorded_at_utc, failure_reason, reference_provenance |
| paper_trades | event_id PK, trade_id nullable for no-action events, prediction_id nullable FK (timeout has none), event_type INTENT/REFERENCE_FILL/CANCEL/NO_ACTION/WARNING, side nullable, reason, intended_reference_time_utc, reference_observed_at_utc nullable, recorded_at_utc, qty, reference_price, modeled_fill_price, quote_fee, modeled_slippage_cost, cash_after, position_state_after, cost/config_version, execution_mode=REFERENCE_ONLY |
| worker_status | status_event_id PK, cycle_key, attempt_id, scheduled_at_utc, started_at_utc, completed_at_utc nullable, status STARTED/SUCCESS/SKIPPED/FAILED/MISSED/RECOVERY, error_category, freshness, fetch/feature/inference/storage/total durations, detail |
| position_state | singleton per strategy run; state, trade_id, pending intent, qty, cash, entry reference timestamp, deadline, last exit reference time, config version; reconstructable |
| equity_marks | unique cycle key, observed_at_utc, recorded_at_utc, cash, filled_qty, mark_price nullable, equity nullable, state, mark_status VALID/UNAVAILABLE, reason; append-only, as-recognized live equity |
| audit_corrections | correction_id, original table/id, timestamp, reason, corrected data or operator note; append only |

Export four research files `predictions.csv`, `outcomes.csv`, `paper_trades.csv`, `worker_status.csv` and optional `equity_marks.csv`, corrections plus manifest. Store UTC timestamps consistently in ISO-8601 (Z), serialize prices consistently, enforce class/probability/cash constraints. Missing reference data remain explicit; do not label fixed-horizon gross return as trade net P&L. Keep a unique strategy run ID/config snapshot for separate staging, test and forward experiments; isolated DBs, not mixed ledgers.

### 7.3 [Optional] Worker evidence views on the dashboard

Read-only view of latest scheduled/actual valid prediction, stale warning if expected cycle missing, probabilities, argmax/signal/reason/action, theta and active model, BTC candle chart and selected 17 features (persist exact feature snapshot/hash alongside prediction; chart reads validated cached closed candles or a read-only snapshot, never recompute independent formulas), valid/pending/unavailable fixed-horizon outcomes, as-recognized reference-price equity from stored hourly marks and position state, costs, metrics, last heartbeat and missed/error cycles. Label reference fills, estimated costs, unclosed positions, no-feasible-threshold and N/A metrics. No writes, scheduling or trading from browser. Test dashboard reruns and DB read concurrency.

## 8. Proposed module contracts and repo layout

PR-01 must freeze signatures and types before parallel coding; names below are proposed normative interfaces. Use dataclasses/typed results, UTC-aware datetimes, validated config and explicit errors; no hidden global clock. Pure functions receive values, not API clients, where possible. Schema/interface changes require joint review.

| Module | Interface / responsibility |
|---|---|
| data/fetcher.py | `fetch_history(request) -> Snapshot`; `fetch_closed_window(asset, expected_open, as_of, config) -> CandleGrid`; **[Optional]** `get_reference_open(...) -> ReferenceOpenResult` |
| domain/target.py + data/labeling.py | `classify_return(entry, exit, tau) -> TargetResult`; `build_labels(grid, decision_index, config) -> LabelFrame` |
| data/splits.py | `make_splits(decision_index, target_end, config) -> SplitManifest` (complete-grid indices; validity filters afterward) |
| features/pipeline.py | `FeaturePipeline.transform(grid) -> FeatureFrame`; `transform_latest(grid, expected_open) -> FeatureRowResult` |
| models/trainer.py + calibration.py + bundle.py | `train_candidates(features, labels, splits, config) -> CandidateBundles`; `load_bundle(path, manifest) -> ModelBundle`; `predict_calibrated(bundle, feature_row) -> ProbabilityResult` |
| domain/signal.py | `emit_signal(probabilities, theta, config) -> SignalDecision` |
| domain/strategy.py | **[Optional]** `transition(state, event, config) -> (new_state, events)`; pure deterministic state machine |
| evaluation/metrics.py + explainability.py | evaluate frozen outputs; baseline/uncertainty/attribution reports |
| evaluation/backtest.py | **[Optional]** run replay using shared strategy |
| storage/repository.py | **[Optional]** migrate, atomic prediction/action/state and reconcile/event/state commit, read views, backup/export; IDs and constraints |
| live/reconciler.py | **[Optional]** `reconcile_matured_outcomes(...)`, `reconcile_pending_trades(...)`; no separate scheduler |
| live/worker.py | **[Optional]** `run_cycle(clock, provider, repository, bundle_loader, config) -> CycleResult` |
| app/dashboard.py | saved results, on-demand inference and charts; never writes (**[Optional]** database views and health) |

```text
cryptopulse-ml/
  README.md                 # setup, scope and release status
  CONTRIBUTING.md
  docs/                     # PRD, architecture, ownership, phases, PR plan
  .github/                  # PR template; CI workflow added in PR-01
  configs/config.example.yaml
  requirements.txt          # pinned in PR-01 after environment verification
  pyproject.toml            # tooling and package configuration
  src/
    domain/                 # types, target, signal; optional: strategy
    data/                   # fetcher, labeling, splits
    features/pipeline.py
    models/                 # trainer, calibration, bundle
    evaluation/             # metrics, explainability, report CLI; optional: backtest
    storage/repository.py    # optional
    live/                   # optional: worker, reconciler
  app/dashboard.py
  tests/{unit,integration,fixtures}/
  data/{raw,processed}/      # generated, ignored; versioned snapshot manifests
  artifacts/                # generated, ignored; trusted manifests/hashes
  reports/{figures,metrics}/ # generated; selected reproducible summaries committed
  runtime/                  # optional: SQLite, locks, exports; persistent, ignored
  deploy/                   # dashboard runbook (PR-10); optional scheduler setup (PR-11)
```

Config example is [../configs/config.example.yaml](../configs/config.example.yaml). Copy to environment config, validate and hash once; freeze semantic settings per experiment. Do not duplicate feature constants/thresholds across modules; artifact-bound config wins for inference/reconciliation. Model parameters above are initial defaults; the values used come from the required development-only comparison (5.3) and are then frozen. PR-01 establishes exact Python/dependency pins, CLI commands and config validation; avoid guessing version compatibility. Suggested command interfaces: `python -m src.data.fetcher`, `python -m src.models.trainer`, `python -m src.evaluation.report`, `streamlit run app/dashboard.py`, and **[Optional]** `python -m src.live.worker`; PRs must implement/document flags and exit codes. No actual code is shipped in this documentation baseline.

## 9. Verification and release gates

- Data: pagination/provenance, gap placeholders, conflicting duplicates, exact closure/as-of, no active-bar contamination, no stale cache.
- Label: exact +/-tau HOLD, 09:00 candle to 10:00/13:00 references, invalid gap/last rows, t+4 Open allowed only as reference, shared outcome mapping.
- Feature: 17 ordered finite columns for valid row; no future dependency; flat/invalid edges; gap warm-up; bounded suffix parity with actual offline/live computation.
- Split/training: boundary endpoint assertions for training, OOF roles, calibration and selection; test buffer excluded as decisions; fold-local fitting; natural priors; class mapping, no feasible threshold, calibration fitting disjoint from selection; frozen manifest before test. Perturb future labels and verify earlier training artifacts/predictions unchanged.
- Dashboard: on-demand prediction matches offline inference on the same window; stale, unreachable and bad-artifact states; reruns write nothing.
- **[Optional]** Strategy: exact three hours, early SELL, BUY while LONG, SELL while FLAT, no same-timestamp reentry, quote-fee budget, cost arithmetic, missing pending entry cancellation, unresolved exit, timeout without valid inference, downtime recovery; open end positions visible.
- **[Optional]** Persistence/worker: duplicate/concurrent cycle, crash after insert/before commit and after commit, restart idempotence, no stale or late prediction, independent timeout/reconcile on fetch/model failure, per-prediction target version, model promotion only flat, dashboard no writes.
- Evidence: offline CI green and deterministic fixtures, deployed dashboard smoke test, one locked BTC run + aligned ETH, actual metrics even if targets fail, no real orders. Release notes distinguish research/demo acceptance from economic success.
- **[Optional]** Forward evidence: staging smoke and rollback/backup restore; 72 consecutive on-time predictions with UTC recorded times and exactly one valid mature outcome per ID; keep running through final +3h maturity (and retry window if needed). If data gaps/failures prevent valid evidence, report incomplete or restart consecutive count; never fabricate.

## 10. Technical references

- CCXT OHLCV: https://docs.ccxt.com/#/?id=ohlcv-candlestick-charts
- scikit-learn TimeSeriesSplit: https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.TimeSeriesSplit.html
- scikit-learn calibration: https://scikit-learn.org/stable/modules/calibration.html
- SHAP TreeExplainer: https://shap.readthedocs.io/en/stable/generated/shap.TreeExplainer.html
- **[Optional]** Python sqlite3: https://docs.python.org/3/library/sqlite3.html
- Binance market-data-only endpoint: https://developers.binance.com/docs/binance-spot-api-docs/faqs/market_data_only

References support library behavior, not project accuracy or profitability. Test the selected dependency versions in PR-01. The project is a specification; measured performance and runtime correctness remain unverified until implemented.
