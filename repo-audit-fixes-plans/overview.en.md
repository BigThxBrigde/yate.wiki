# repo-audit-fixes Sub-plan Overview

> Main plan: [`../repo-audit-fixes-plan.md`](../repo-audit-fixes-plan.md) (disposition decisions / selection rationale / risks / readiness checklist are all governed by the main plan).

> Source review: [`../../reviews/2026-10-07-repo-architecture-audit.md`](../../reviews/2026-10-07-repo-architecture-audit.md).



## Wave Table (sole basis for scheduling; no in-execution reordering after approval)



| Wave | Sub-plan | Executor | A Items | Serialization Basis |
|---|---|---|---|---|
| wave-1 | plan-a rules and docstring revisions | Main agent | A3, A11, A18, A20 registration | — |
| wave-1 | plan-b test guard and coverage notes | Sub-agent | A6, A17 | — |
| wave-1 | plan-c Chinese translation payoff | Sub-agent | A5-① | — |
| wave-1 | plan-d documentation asset migration | Sub-agent | A15 | — |
| wave-2 | plan-b re-export documented exceptions and convergence | Main agent | A1 | Touches editor.py/flows import surface; precedes wave-3 |
| wave-2 | plan-b keyproto hierarchy convergence | Main agent | A2 | Does not overlap with the former file |
| wave-3 | plan-c flows/ migration and naming unification | Main agent | A10, §六 | Depends on wave-2 completion (editor.py import surface) |
| wave-3 | plan-c user documentation division of labor write-up | Main agent | A16 | Does not overlap with migration files |
| wave-4 | plan-d config domain refactoring | Main agent | A8, A9, A20 review | Depends on wave-3 (prompt_completion.py new path) |
| wave-4 | plan-d extension semi-registration mechanism | Main agent | A13 | Does not overlap with config domain files |
| wave-5 | plan-e CI gate completion | Sub-agent | A4, A14, A5-② | Depends on wave-1 plan-c (only after payoff is complete can --require-zh be enabled) |
| wave-5 | plan-e giant test split | Sub-agent | A7 | Does not overlap with CI files |
| wave-6 | Wrap-up | Main agent | Full gate + backfill + commit | After all sub-plans pass acceptance |



```mermaid

flowchart LR

    W1["wave-1: a∥b∥c∥d"] --> W2["wave-2: e∥f"] --> W3["wave-3: g∥h"] --> W4["wave-4: i∥j"] --> W5["wave-5: k∥l"] --> W6["wave-6 收尾"]

```



## Index



- [repo-audit-fixes-rules-docstring-plan-a.md](repo-audit-fixes-rules-docstring-plan-a.md) (wave-1, main agent)

- [repo-audit-fixes-tests-guard-plan-a.md](repo-audit-fixes-tests-guard-plan-a.md) (wave-1, sub-agent)

- [repo-audit-fixes-changelog-zh-plan-a.md](repo-audit-fixes-changelog-zh-plan-a.md) (wave-1, sub-agent)

- [repo-audit-fixes-assets-plan-a.md](repo-audit-fixes-assets-plan-a.md) (wave-1, sub-agent)

- [repo-audit-fixes-reexports-plan-b.md](repo-audit-fixes-reexports-plan-b.md) (wave-2, main agent)

- [repo-audit-fixes-keyproto-plan-b.md](repo-audit-fixes-keyproto-plan-b.md) (wave-2, main agent)

- [repo-audit-fixes-flows-package-plan-c.md](repo-audit-fixes-flows-package-plan-c.md) (wave-3, main agent)

- [repo-audit-fixes-docs-split-plan-c.md](repo-audit-fixes-docs-split-plan-c.md) (wave-3, main agent)

- [repo-audit-fixes-config-options-plan-d.md](repo-audit-fixes-config-options-plan-d.md) (wave-4, main agent)

- [repo-audit-fixes-extension-rollback-plan-d.md](repo-audit-fixes-extension-rollback-plan-d.md) (wave-4, main agent)

- [repo-audit-fixes-ci-plan-e.md](repo-audit-fixes-ci-plan-e.md) (wave-5, sub-agent)

- [repo-audit-fixes-test-split-plan-e.md](repo-audit-fixes-test-split-plan-e.md) (wave-5, sub-agent)
