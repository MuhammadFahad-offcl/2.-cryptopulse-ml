# CryptoPulse ML

A reproducible, leakage-controlled, calibrated ML research pipeline for hourly cryptocurrency direction classification, with a read-only dashboard. A cost-aware, long-only reference-price paper simulation is [optional](docs/SCOPE.md).

**Status:** Documentation baseline only. No application code, trained artifacts, validated returns, or deployed service yet. No real order execution. Review and approve v1.3 before opening implementation PRs.

## Start here

| Document | Purpose |
|---|---|
| [Scope](docs/SCOPE.md) | What is core and what is optional |
| [PRD v1.3](docs/PRD_v1.3.md) | Product scope, requirements and acceptance criteria |
| [Architecture v1.3](docs/ARCHITECTURE_v1.3.md) | End-to-end technical contracts, formulas, data/ML/runtime invariants |
| [Revision notes](docs/REVISION_NOTES.md) | Decisions introduced since v1.2 and their trade-offs |
| [Team ownership](docs/TEAM_OWNERSHIP.md) | Two-person responsibilities and integration boundaries |
| [Phases](docs/PHASES.md) | Parallel execution, phase dependencies and release gates |
| [PR plan](docs/PR_PLAN.md) | Individual implementation work packages with acceptance tests |
| [Contributing](CONTRIBUTING.md) | Git, reviews, CI, staging and release workflow |
| [Config example](configs/config.example.yaml) | Proposed common configuration contract |

## Getting started

1. Accept the repository invitation, read the documents above and approve the v1.3 scope. Agree on roles A/B.
2. The repository is currently public. Check university/IP and data-use restrictions, and make it private if they require it.
3. Work from the GitHub issues (one per package in the PR plan). Issue numbers for PR-01–15 are #1–#15; pull requests get their own numbers.
4. Begin PR-01 (bootstrap/contracts/CI). Only after it merges should both contributors build against the approved interfaces. Add actual setup/run commands, pins and test instructions in PR-01. No commands for nonexistent application modules are presented as already working.
5. Develop via short-lived branches, peer review, required checks where available and squash merges. Do not deploy a partial broken application.

## Research limitations

The fixed outcome references the opening price of the next candle, which may precede actual inference. Any reference-price simulation (optional) is idealized, not a prospective executable fill. No claim of market edge or profitability until measured evidence; no real-money trading. A probability-only demo is acceptable if no confidence threshold satisfies the predeclared feasibility constraints. The locked test is opened only after the reviewed freeze manifest.
