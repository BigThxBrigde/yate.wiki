# abs-import-api-style Sub-plan Overview


> Issue IKKS4C: All packages must use absolute imports; check other Python code conventions.

> The overview is at [../abs-import-api-style-plan.md](../abs-import-api-style-plan.md) (goals / non-goals, alternatives, risks and rollback, decisions on three topics).


## Sub-plan Index



| Sub-plan | Wave | Exclusive file domain | Scale |
|---|---|---|---|
| [yate-abs-import-plan-a](abs-import-api-style-yate-abs-import-plan-a.md) | wave-1 | `yate/**` (47 files: 46 with relative imports + extensions.py import ordering alignment) | 72 rewrites |
| [tools-abs-import-plan-b](abs-import-api-style-tools-abs-import-plan-b.md) | wave-1 | `tools/**` (37 files) | 94 rewrites |
| [rules-and-guards-plan-c](abs-import-api-style-rules-and-guards-plan-c.md) | wave-2 | `../../rules/python-coding-style.md` + `tests/test_architecture.py` | rule persistence + new guard + review record |


## Execution Wave Table (sole basis for scheduling)



| Wave | Parallel group | Prerequisites | Acceptance |
|---|---|---|---|
| wave-1 | plan-a ∥ plan-b (zero file overlap, can be dispatched in the same batch per subagent-workflow) | none | each acceptance command exits 0 (rg zeroed + pyright + pytest) |
| wave-2 | plan-c (serial) | wave-1 **all** sub-plans accepted | pyright zero diagnostics + `pytest tests/test_architecture.py -q` 29 green + negative drill + full pytest |


Waves, once approved, must not be reordered mid-execution; if adjustment is truly needed, backfill this document with the measured basis.

## Dependencies



```mermaid

flowchart TD

    A[plan-a: yate/ 72 rewrites to absolute<br/>wave-1] --> C[plan-c: rule persistence + guard<br/>wave-2, serial]

    B[plan-b: tools/ 94 rewrites to absolute<br/>wave-1] --> C

    C --> D[full gate + plan backfill + commit]

    style A fill:#bbdefb,color:#0d47a1

    style B fill:#bbdefb,color:#0d47a1

    style C fill:#c8e6c9,color:#1a5e20

    style D fill:#fff3e0,color:#e65100

```



- plan-a and plan-b share no files and have no semantic dependency (each independently acceptable); their only commonality is that neither touches plan-c's files.

- plan-c's guard scans the entire `yate/` + `tests/` + `tools/` domain and must be added only after both packages' relative imports are zeroed, to avoid the guard going red mid-process.

## Mapping of Three Topics to Sub-plans



| Topic | Artifact | Placement |
|---|---|---|
| 1. Packages must use absolute imports | Rule §1.3 rewrite + 166 existing fixes + `test_no_relative_imports` guard | plan-a + plan-b (code), plan-c (rules and guard) |
| 2. No underscores on public members of the open API | Three-source cross-check (zero fixes) + §1.2 open API naming clause + exception registry | plan-c (review conclusion in main plan §二/§三.2) |
| 3. Review other conventions | §1.2 package-name line fix + extensions.py import-order alignment + 4 observation items | plan-c (rules), plan-a (code #4), main plan §二 table (record) |


## Execution Result Backfill (2026-10-10 wrap-up)



| Wave | Result | Commit |
|---|---|---|
| wave-1 | plan-a: 47 files 72 fixes ✅; plan-b: 37 files 94 fixes ✅ (relative imports zeroed across three directories) | `dd68645` / `b44dd86` |
| wave-2 | plan-c: rule persistence + `test_no_relative_imports` (29 green) + negative drill red→green ✅ | `6abd1db` |


The final values of the full gate (pyright / pytest / coverage / smoke) are recorded as the single source of truth in
[main plan §八](../abs-import-api-style-plan.md); per-sub-plan detail backfill is in each plan's §八/§七 "Execution Result Backfill".

Two scheduling deviations: wave-1 full pytest was run uniformly by the main agent after merge (to prevent concurrent interference);
the approval step was released under the user's unattended pre-authorization (a process deviation under plan-before-execute §二.3, not a content deviation).
