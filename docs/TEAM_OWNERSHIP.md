# Two-person team ownership

**Proposed split:** Developer A = repository owner / Data & ML Lead (you). Developer B = collaborator / Strategy & Runtime Lead (your friend). Swap roles if skills differ. Ownership means author and first responder, not exclusive knowledge. Each PR is reviewed by the other developer; both agree on shared contracts and release gates. Approximate effort is intentionally balanced by complexity, not line count.

| Area | Primary | Reviewer | Primary files / deliverables |
|---|---|---|---|
| Bootstrap/config/CI/shared contracts | A (B reviews) | B | pyproject, requirements, configs, domain types, fixtures, CI |
| Source data and validation | A | B | src/data/fetcher.py, snapshot manifests |
| Targets and temporal split integrity | B | A | src/domain/target.py, src/data/labeling.py, src/data/splits.py |
| Causal features | A | B | src/features/pipeline.py, parity tests |
| Shared confidence and position policy | B | A | src/domain/signal.py, src/domain/strategy.py |
| Training, calibration, bundle | A | B | src/models/*, OOF evidence, freeze artifacts |
| Reference backtest/accounting | B | A | src/evaluation/backtest.py, economic baselines |
| ML evaluation, statistics, SHAP, ETH | A | B | src/evaluation/metrics.py, explainability.py, report.py |
| SQLite and reconciliation | B | A | src/storage/*, src/live/reconciler.py, migrations/exports |
| Read-only dashboard | A | B | app/dashboard.py, UI fixtures |
| Worker, scheduler, deploy/runbook | B | A | src/live/worker.py, deploy/*, integration tests |
| Freeze and locked evaluation | A authors freeze and reports; B verifies isolation and runs/witnesses holdout | Other developer | manifests, immutable results |
| 72h forward evidence | B operates; A independently audits evidence | A | logs/export, continuity report |
| Final report/release | A authors ML sections, B authors runtime/backtest; both approve | Both | README, limitations, release notes |

## Parallel work rules

- Both developers start PR-01 with a short joint contract review. A authors, B reviews; do not wait until integration to agree on candle timestamps, class labels, probabilities, pending states and data types.
- After PR-01, A can implement fetcher/features while B implements targets/splits and shared strategy against synthetic canonical fixtures. B does not need actual Binance data or a trained model to unit-test strategy and storage. A does not need the final worker to test feature parity.
- Use mocked `MarketProvider`, `Clock`, `ModelBundle` and `Repository` interfaces. PR-01 defines their typed result and error contracts; test fixtures shared by both developers.
- For shared file changes (config, domain types, schema, CI), open a small interface PR first or coordinate one owner. Do not independently change the same contract on two branches. Document breaking changes and migrate tests together.
- A owns model semantics; B owns strategy semantics. `emit_signal` is B's shared implementation, with A reviewing model class mappings. `classify_return` is B's pure domain function, with A verifying label/ML integration. No copy-pasted formulas in the worker or dashboard.
- A must not inspect locked test metrics while selecting candidates; B verifies the reviewed manifest first. No candidate changes after test access without a new untouched test or explicit exploratory designation. Both review release readiness.
- If a PR is blocked, move to an independent fixture/test/documentation task; avoid merging stub production behavior just to unblock a dependency. Stubs/fakes may be test-only.

## Working agreement

One issue and one short-lived branch per work package. Use draft PRs early for interface visibility. Author provides implementation, tests and evidence; reviewer independently checks causality, failure cases, reproducibility and contract consistency. Reviewer should not push changes to the author's branch without coordination, especially when most-recent-push review rules apply. If unavailable, wait for review rather than silently self-approve. Both participate in the final demo and can reproduce each other's modules.
