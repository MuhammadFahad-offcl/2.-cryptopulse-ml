# CryptoPulse ML

A reproducible, leakage-controlled, calibrated ML research pipeline for hourly cryptocurrency direction classification and a cost-aware, long-only reference-price paper simulation.

**Status:** Documentation baseline only. No application code, trained artifacts, validated returns, or deployed service yet. No real order execution. Review and approve v1.3 before opening implementation PRs.

## Start here

| Document | Purpose |
|---|---|
| [PRD v1.3](docs/PRD_v1.3.md) | Product scope, requirements and acceptance criteria |
| [Architecture v1.3](docs/ARCHITECTURE_v1.3.md) | End-to-end technical contracts, formulas, data/ML/runtime invariants |
| [Revision notes](docs/REVISION_NOTES.md) | Decisions introduced since v1.2 and their trade-offs |
| [Team ownership](docs/TEAM_OWNERSHIP.md) | Two-person responsibilities and integration boundaries |
| [Phases](docs/PHASES.md) | Parallel execution, phase dependencies and release gates |
| [PR plan](docs/PR_PLAN.md) | Individual implementation work packages with acceptance tests |
| [Contributing](CONTRIBUTING.md) | Git, reviews, CI, staging and release workflow |
| [Config example](configs/config.example.yaml) | Proposed common configuration contract |

## Initial repository setup

1. Extract this folder into the repository root, including the hidden `.github` folder and `.gitignore`. Keep v1.2 in history or an explicitly named archive; do not leave two competing active specifications.
2. Create a private repository if needed, add the second contributor with write permission, review documentation and agree on roles A/B. Repository visibility is a team decision; verify university/IP and data-use restrictions before publishing.
3. Commit this docs-only baseline and set up the pull-request workflow described in CONTRIBUTING. Create issues from PR_PLAN, assign owners and link dependencies. The PR numbers here are planning IDs, not actual GitHub PR numbers.
4. Begin PR-01 (bootstrap/contracts/CI). Only after it merges should both contributors build against the approved interfaces. Add actual setup/run commands, pins and test instructions in PR-01. No commands for nonexistent application modules are presented as already working.
5. Develop via short-lived branches, peer review, required checks where available, squash merges and staging smoke tests. Do not deploy a partial broken application or regenerate live historical signals.

## Research limitations

The fixed outcome references the opening price of the next candle, which may precede actual inference. Both historical and live reference-price simulations are idealized, not prospective executable fills. No claim of market edge or profitability until measured evidence; no real-money trading. A probability-only demo is acceptable if no confidence threshold satisfies the predeclared feasibility constraints. The locked test is opened only after the reviewed freeze manifest.
