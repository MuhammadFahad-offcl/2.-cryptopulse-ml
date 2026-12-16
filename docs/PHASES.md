# Implementation phases and release gates

Use PR IDs in [PR_PLAN.md](PR_PLAN.md) as planning IDs; GitHub assigns its own issue and PR numbers. Dependencies below are merge requirements, not rigid calendar estimates. Two developers can work on independent branches using agreed fixtures. A new phase does not require waiting for all unrelated work; gates apply to integrated readiness.

Core and optional packages are defined in [SCOPE.md](SCOPE.md). Exit gates cover core work only.

| Phase | Goal | A (Data & ML) | B (Strategy & Runtime) | Core exit gate | [Optional] |
|---|---|---|---|---|---|
| 0 — Foundation | Freeze documentation and contracts | PR-01 bootstrap/config/CI | Review contracts and test fixtures | Both approve v1.3; offline CI works; typed contracts agreed | — |
| 1 — Core domain and data | Reliable input/labels/features | PR-02 data, PR-04 feature engine | PR-03 target/splits, PR-05 signal policy | Synthetic data and historical sample pass; exact timeline/parity/signal tests | — |
| 2 — Modeling and evaluation | Tuned, reproducible candidates | PR-06 trainer/calibration; PR-08 evaluation/report | Review | Dev-only candidate metrics and tuning record; test still unopened | PR-07 position engine and backtest |
| 3 — Dashboard | Deployed demo | PR-10 dashboard and deployment (fixture-first) | Review | Deployed smoke test with a development artifact | PR-09 DB/reconciler; PR-11 worker |
| 4 — Freeze and evaluate | Produce final research evidence | PR-12 freeze; PR-13 locked report | Verify freeze and locked run | Frozen artifacts and one locked BTC run; aligned ETH; report failures honestly | Backtest on locked period, only if predeclared |
| 5 — Final delivery | Release | PR-15 final report and dashboard | Review | Final tag, results deployed and limitations | PR-14 72h forward evidence |

```mermaid
flowchart TD
  P1[01 Bootstrap and contracts] --> P2[02 Data A]
  P1 --> P3[03 Labels and splits B]
  P1 --> P5[05 Signal policy B]
  P2 --> P4[04 Features A]
  P2 --> P6[06 Trainer A]
  P3 --> P6
  P4 --> P6
  P5 --> P6
  P3 --> P8[08 Evaluation A]
  P4 --> P8
  P6 --> P8
  P6 --> P10[10 Dashboard A]
  P8 --> P10
  P6 --> P12[12 Freeze A]
  P8 --> P12
  P12 --> P13[13 Locked evaluation A]
  P10 --> P15[15 Release A]
  P13 --> P15
  P3 -.-> P7[07 Optional: backtest B]
  P4 -.-> P7
  P5 -.-> P7
  P7 -.-> P9[09 Optional: SQLite B]
  P9 -.-> P11[11 Optional: worker B]
  P10 -.-> P11
  P11 -.-> P14[14 Optional: forward test B]
  P13 -.-> P14
```

The diagram omits some indirect dependencies; [PR_PLAN.md](PR_PLAN.md) has the full list.

## Integration strategy

- Each PR: local offline tests, lint/type checks agreed in PR-01, CI and peer approval. A PR may be merged only when its stated dependencies are merged and public contracts are compatible.
- Development/test runs use synthetic fixtures or development snapshots; locked test labels and metrics never appear in ordinary CI or development PRs. Full training is an explicit reproducible experiment, not a required per-PR CI job.
- Phase 1: merge validated modules, not a deployment of an incomplete dashboard. Phase 2: run local development experiments. Phase 3: deploy the dashboard with a clearly designated development artifact. Phase 4: freeze/evaluate; never alter the champion based on test performance. Phase 5: deploy the frozen champion and locked results. **[Optional]** Start a clean forward run, collect evidence for at least 72 scheduled hourly cycles plus final horizon maturity/reconciliation; do not count staging predictions as final evidence.
- Deploy an integrated working revision after appropriate PRs, not necessarily after every library change. Pin artifact, config and hashes. **[Optional]** For the worker, use separate staging and final run state, persistent disk and a single scheduler. If deployment or predictive targets fail, retain the evidence and fix engineering failures through reviewed PRs; do not claim a revised test is untouched.

## Definition of done

A phase is done only when dependencies, acceptance tests, docs and independent review pass. The research-demo release can report weak/negative ML and economic findings; that is not an engineering failure if methods/evidence are valid. Invalid inputs, unhandled crashes, untraceable results, leakage and untruthful claims are release blockers. **[Optional]** If 72h continuity or outcome reconciliation cannot complete, state the exact incomplete condition, not a fabricated pass.
