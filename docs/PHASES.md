# Implementation phases and release gates

Use PR IDs in [PR_PLAN.md](PR_PLAN.md) as planning IDs; GitHub assigns its own issue and PR numbers. Dependencies below are merge requirements, not rigid calendar estimates. Two developers can work on independent branches using agreed fixtures. A new phase does not require waiting for all unrelated work; gates apply to integrated readiness.

| Phase | Goal | A (Data & ML) | B (Strategy & Runtime) | Exit gate |
|---|---|---|---|---|
| 0 — Foundation | Freeze documentation and contracts | PR-01 bootstrap/config/CI | Review contracts and test fixtures | Both approve v1.3; offline CI works; typed contracts agreed |
| 1 — Core domain and data | Reliable input/labels/features | PR-02 data, PR-04 feature engine | PR-03 target/splits, PR-05 signal/strategy | Synthetic data and historical sample pass; exact timeline/parity/state tests |
| 2 — Modeling and simulation | Reproducible candidates; independent evaluation | PR-06 trainer/calibration; PR-08 evaluation/report | PR-07 backtest | Dev-only candidate metrics; deterministic replay; test still unopened |
| 3 — Application and persistence | Integrate live service | PR-10 dashboard (fixture-first) | PR-09 DB/reconciler; PR-11 worker/deploy | End-to-end fake-clock smoke, restart/no-duplicate tests, staging ready |
| 4 — Freeze and evaluate | Produce final research evidence | PR-12 freeze; PR-13 locked report | Review manifest and verify isolated evaluation/backtest | Frozen artifacts and one locked BTC run; aligned ETH; report failures honestly |
| 5 — Forward test and final delivery | Demonstrate operations | Audit predictions and final report in PR-15 | PR-14 staging/72h evidence, contribute PR-15 | 72 consecutive valid predictions and outcomes or explicitly incomplete; final tag and limitations |

```mermaid
flowchart TD
  P1[01 Bootstrap and contracts] --> P2[02 Data A]
  P1 --> P3[03 Labels and splits B]
  P1 --> P5[05 Signal and strategy B]
  P2 --> P4[04 Features A]
  P3 --> P6[06 Trainer A]
  P4 --> P6
  P5 --> P6
  P3 --> P7[07 Backtest B]
  P4 --> P7
  P5 --> P7
  P6 --> P8[08 ML evaluation A]
  P7 --> P8
  P3 --> P9[09 SQLite and reconciler B]
  P5 --> P9
  P9 --> P10[10 Dashboard A]
  P2 --> P11[11 Worker B]
  P4 --> P11
  P6 --> P11
  P9 --> P11
  P10 --> P11
  P8 --> P12[12 Freeze A]
  P12 --> P13[13 Locked evaluation A]
  P11 --> P14[14 Forward test B]
  P13 --> P14
  P14 --> P15[15 Release A and B]
```

## Integration strategy

- Each PR: local offline tests, lint/type checks agreed in PR-01, CI and peer approval. A PR may be merged only when its stated dependencies are merged and public contracts are compatible.
- Development/test runs use synthetic fixtures or development snapshots; locked test labels and metrics never appear in ordinary CI or development PRs. Full training is an explicit reproducible experiment, not a required per-PR CI job.
- Phase 1: merge validated modules, not a deployment of an incomplete dashboard. Phase 2: run local development experiment and replay. Phase 3: deploy a smoke-testable staging service using fixtures or a clearly designated development artifact, separate from final evidence DB. Phase 4: freeze/evaluate; never alter the champion based on test performance. Phase 5: promote frozen champion and start a clean forward run, collect evidence for at least 72 scheduled hourly cycles, plus final horizon maturity/reconciliation. Do not count staging predictions as final evidence.
- Deploy an integrated working revision after appropriate PRs, not necessarily after every library change. Use separate staging and final run state, pinned artifact/config/hash, persistent disk and single scheduler. If deployment or predictive targets fail, retain the evidence and fix engineering failures through reviewed PRs; do not claim a revised test is untouched.

## Definition of done

A phase is done only when dependencies, acceptance tests, docs and independent review pass. The research-demo release can report weak/negative ML and economic findings; that is not an engineering failure if methods/evidence are valid. Invalid inputs, unhandled crashes, untraceable predictions, leakage and untruthful fill claims are release blockers. If 72h continuity or outcome reconciliation cannot complete, state the exact incomplete condition, not a fabricated pass.
