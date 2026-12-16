# Contributing and GitHub workflow

Two-person workflow: the repository owner (A) invites collaborator B with write access. Both contribute on short-lived feature branches; `main` remains the stable integrated baseline. Repository visibility and university/IP permission must be agreed before publication. No real trading credentials are needed.

## Repository settings

Configure branch protection/ruleset on `main` where supported: pull request required, 1 approving reviewer (the other developer), required successful CI checks, resolve review conversations, dismiss stale approvals or require independent approval of latest push, block force pushes/deletions and avoid admin bypass. Require up-to-date branch with main if practical; use squash merge and delete branch after merge. Do not require 2 approvals with only 2 people or blanket CODEOWNERS requirements that make the sole other reviewer unable to approve. Add status checks after CI has produced named checks; do not invent check names before PR-01.

Branch protection for private repositories and deployment-environment features depend on GitHub plan. Check actual repository settings and plan. If unavailable, enforce the same one-review/green-CI/no-direct-push convention manually; do not claim it is technically enforced. Official docs:
- https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches
- https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments

## Issues and branches

Create one issue per planned PR in `docs/PR_PLAN.md`, assign A/B and add labels such as `core`, `optional`, `phase-1`, `data`, `ml`, `runtime`, `testing`, `blocked`. Use GitHub issue/PR links rather than assuming planned IDs equal GitHub's numeric IDs. Suggested project board: Backlog -> Ready -> In Progress -> Review -> Merged -> Verified. A dependency must be merged before its consumer merges; develop against test fakes while blocked.

```bash
git switch main
git pull --ff-only origin main
git switch -c feat/02-market-data
# implement and run documented checks
git add <changed-files>
git commit -m "feat(data): validate and backfill hourly candles"
git push -u origin feat/02-market-data
```

Open a draft PR from your branch to main, then mark ready when tests/evidence are present. Reference the actual issue with `Closes #<issue-number>`. Use conventional-style messages (`feat`, `fix`, `test`, `docs`, `chore`, `refactor`). Keep one coherent change per PR and split large changes. Update branch with latest main before merge according to agreed workflow; never rewrite another person's branch without coordination.

## Quality gate for every PR

- Author: implement acceptance criteria, add regression tests for failure cases, update docs/config if behavior changed, run local checks and attach actual command results. Do not claim tests ran if they did not.
- Reviewer: inspect diff and interfaces; reproduce relevant tests independently; verify no leakage, hidden future fields, probability mapping bugs, duplicate state, untracked assumptions, secret/data commits or misleading claims. Request changes if necessary.
- CI: PR-01 adds pinned dependency install, lint and offline unit/integration tests. No live exchange dependency, locked test labels, costly training or secrets in ordinary pull-request jobs. Use separate explicit experiment and smoke workflows/commands. Pin action versions and minimal permissions; never execute untrusted PR code with secrets.
- Merge only after dependencies, required checks, approval and resolved comments. Squash merge, delete branch, verify main CI; fix failures with reviewed revert/fix PR.

## Staging and deployment

Do not automatically deploy incomplete modules after each PR. Early PRs validate via CI. PR-10 deploys the dashboard with a labelled development artifact; PR-15 deploys the frozen champion and locked results after the reviewed freeze and locked report. Deploy only reviewed green main revisions. Verify the artifact hash, record a smoke test and roll back by redeploying the previous commit. Exact host choice and setup commands are implemented/tested in PR-10. If no feasible trading threshold, deploy probability-only. No automatic real orders, paid service or unreviewed auto-retraining.

### [Optional] Worker deployment and forward test

Once PR-11 provides an integrated worker, deploy only reviewed green main revisions to staging; use an isolated DB, fixture/development bundle and no final-evidence counters. Use one Linux host with persistent SQLite storage, one hourly scheduler, dashboard separate from worker, and documented backup/rollback. Never run two workers against the same ledger. If GitHub environments are supported, use staging/final environment controls; otherwise manually record independent deployment approval.

Promotion for the final forward test requires reviewed frozen artifact, manifest and locked report. Capture commit/artifact/config hashes, host and UTC start; verify health/heartbeat, database restore and read-only dashboard. Stop old worker before replacing code; keep DB schema compatible with rollback or restore tested backup. Do not rewrite historical audit events. Rollback during forward testing is documented as interruption or new run where config/model changes.

## Data, artifact and test discipline

Commit code, small synthetic fixtures, approved configs, schema/migration files, documentation, reproducibility manifests and selected measured reports. Keep raw/processed large data, serialized artifacts, runtime DB/WAL/SHM, logs, credentials and local env out of Git; use approved shared storage with hashes and access instructions. Avoid exposing locked test values before freeze; B reviews freeze manifest before actual test evaluation. After locked results are opened, any substantive model/data/threshold change needs a new untouched future holdout or clearly exploratory reporting. Do not erase failures.

## Definition of done

Issue acceptance criteria satisfied; contract updated if needed; unit/integration tests and relevant smoke evidence pass; independent review complete; main green; reproducibility and limitation notes present. Deployment verification applies to PR-10, PR-15 and the optional worker PRs. Record blockers and failures accurately. Use `docs/SCOPE.md`, `docs/PHASES.md` and `docs/PR_PLAN.md` as delivery authority alongside approved PRD/architecture.
