# Two-person team ownership

**Proposed split:** Developer A = repository owner / Data & ML Lead (you). Developer B = collaborator / Strategy & Runtime Lead (your friend). Swap roles if skills differ. Ownership means author and first responder, not exclusive knowledge. See [SCOPE.md](SCOPE.md) for core and optional work. Each PR is reviewed by the other developer; both agree on shared contracts and release gates. In core scope, A owns more packages than B (PR-01, 02, 04, 06, 08, 10, 12, 13, 15 against PR-03, 05); rebalance by agreement in a reviewed PR before work starts.

| Area | Scope | Primary | Reviewer | Primary files / deliverables |
|---|---|---|---|---|
| Bootstrap/config/CI/shared contracts | Core | A | B | pyproject, requirements, configs, domain types, fixtures, CI |
| Source data and validation | Core | A | B | src/data/fetcher.py, snapshot manifests |
| Targets and temporal split integrity | Core | B | A | src/domain/target.py, src/data/labeling.py, src/data/splits.py |
| Causal features | Core | A | B | src/features/pipeline.py, parity tests |
| Shared confidence (signal) policy | Core | B | A | src/domain/signal.py |
| Training, tuning, calibration, bundle | Core | A | B | src/models/*, OOF evidence, freeze artifacts |
| ML evaluation, statistics, SHAP, ETH | Core | A | B | src/evaluation/metrics.py, explainability.py, report.py |
| Read-only dashboard and its deployment | Core | A | B | app/dashboard.py, UI fixtures, deploy runbook |
| Freeze and locked evaluation | Core | A authors freeze and reports; B verifies isolation and runs/witnesses holdout | Other developer | manifests, immutable results |
| Final report/release | Core | A | B | README, limitations, release notes |
| Position engine, backtest/accounting | [Optional] | B | A | src/domain/strategy.py, src/evaluation/backtest.py |
| SQLite and reconciliation | [Optional] | B | A | src/storage/*, src/live/reconciler.py, migrations/exports |
| Worker, scheduler, deploy/runbook | [Optional] | B | A | src/live/worker.py, deploy/*, integration tests |
| 72h forward evidence | [Optional] | B operates; A independently audits evidence | A | logs/export, continuity report |

## Parallel work rules

- Both developers start PR-01 with a short joint contract review. A authors, B reviews; do not wait until integration to agree on candle timestamps, class labels, probabilities, pending states and data types.
- After PR-01, A can implement fetcher/features while B implements targets/splits and the signal policy against synthetic canonical fixtures. B does not need actual Binance data or a trained model to unit-test them. A does not need the worker to test feature parity.
- Use mocked `MarketProvider`, `Clock` and `ModelBundle` (and **[Optional]** `Repository`) interfaces. PR-01 defines their typed result and error contracts; test fixtures shared by both developers.
- For shared file changes (config, domain types, schema, CI), open a small interface PR first or coordinate one owner. Do not independently change the same contract on two branches. Document breaking changes and migrate tests together.
- A owns model semantics; B owns signal (and **[Optional]** strategy) semantics. `emit_signal` is B's shared implementation, with A reviewing model class mappings. `classify_return` is B's pure domain function, with A verifying label/ML integration. No copy-pasted formulas in the dashboard or **[Optional]** worker.
- A must not inspect locked test metrics while selecting candidates; B verifies the reviewed manifest first. No candidate changes after test access without a new untouched test or explicit exploratory designation. Both review release readiness.
- If a PR is blocked, move to an independent fixture/test/documentation task; avoid merging stub production behavior just to unblock a dependency. Stubs/fakes may be test-only.

## Working agreement

One issue and one short-lived branch per work package. Use draft PRs early for interface visibility. Author provides implementation, tests and evidence; reviewer independently checks causality, failure cases, reproducibility and contract consistency. Reviewer should not push changes to the author's branch without coordination, especially when most-recent-push review rules apply. If unavailable, wait for review rather than silently self-approve. Both participate in the final demo and can reproduce each other's modules.
