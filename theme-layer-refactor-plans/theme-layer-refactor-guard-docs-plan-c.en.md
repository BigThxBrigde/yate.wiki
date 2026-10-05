# Plan SP2 — Architecture Guard + Rules and Account Document Backfill



> **Implementation Status**: ✅ Implemented — 2026-10-05 full verification: documentation claims consistent with code artifacts.

> Workload: M · Steps: S2.1 → S2.2 → S2.3 serial; S2.4 / S2.5 / S2.6 are pure documentation, mutually independent, can be parallelized

> Decision basis (inject callback vs. push-down): [README §2](overview.md#2-方案比选与决策).



---



## 1. Step Table



| Step | Action | Input | Output | Acceptance |
|---|---|---|---|---|
| S2.1 | test_architecture.py `UI_FREE_FILES` add `"config.py"` (comment notes N30 source) | SP1 complete | Guard takes effect | `pytest tests/test_architecture.py -q` → **13 passed** (expansion adds no new cases, only broadens coverage of existing R4 cases) |
| S2.2 | **Negative verification**: temporarily re-add lazy `from yate.editor_view import theme` in config.py → `test_keymaps_services_and_models_stay_ui_free` must turn red → revert | S2.1 | Guard validity evidence | Red output archived in "Execution Record"; 13 passed after revert |
| S2.3 | architecture-boundaries.md: add `config.py` to R4 file list; add row to §4 "Cross-module Interaction" table: "L0 needs UI capability → inject Callable via constructor params (N30 pattern: `load_config(register_theme=..., load_theme_paths=...)`)"; §6 explains why case count remains 13 | S2.2 | Rule doc updated | Rules consistent with actual code |
| S2.4 | app-layering-refactoring-plans/overview.md add decision record section (inject callback rather than push-down, citing [README §2.2](overview.md#22-方案-b-的否决理由关键证据) as rejection basis) | README §2 | README record section | Cross-reference reachable |
| S2.5 | code-review-fix-plans/code-review-fix-nice-to-have-plan-c.md: N30 row ⏸ → ✅ + add status section note and link to this directory | S2.3 | Account updated | Link reachable, consistent with rules |
| S2.6 | .trae/issues/review.md: backfill N30 entry ✅ + actual test evidence | S2.5 | review.md updated | Consistent with P2 account |



> Cross-reference relationship: the rule (S2.3) is the anchor for the other three documents, do it first; after S2.4/S2.5/S2.6 run in parallel, the main agent performs a unified consistency review.



## 2. Exclusive File Domain



| File | Nature |
|---|---|
| `tests/test_architecture.py` | Code (guard expansion), only touched by this Plan |
| `.trae/rules/architecture-boundaries.md` | Rule document |
| `.trae/documents/app-layering-refactoring-plans/overview.md` | Prior refactoring master plan (append record section) |
| `.trae/documents/code-review-fix-plans/code-review-fix-nice-to-have-plan-c.md` | P2 account |
| `.trae/issues/review.md` | Issue account |



---



## Execution Record (2026-09-26 backfill)



- S2.1: `UI_FREE_FILES` add `"config.py"` (tests/test_architecture.py:68-73, comment notes N30); actual run **13 passed** (expansion adds no new cases, consistent with plan).

- S2.2 negative verification: temporarily re-add in `load_config`

  `from yate.editor_view import theme as themes` →

  `test_keymaps_services_and_models_stay_ui_free` **FAILED**:

  `AssertionError: (WindowsPath('.../yate/config.py'), 'yate.editor_view')` (1 failed, EXIT=1)

  → **13 passed** after revert (1.60s), `git diff config.py` is empty.

- S2.3: R4 clause (:35-37, includes injection pattern description), new row in §4 interaction table (:85 "L0 needs UI capability"), §6 R4 guard list (:123-124, notes negative verification) — three updates.

- S2.4: app-layering README newly added **§11 Subsequent Decision Record: config layer decoupling (N30, 2026-09-26)** (:231-247), cross-links P2 account / theme-layer README §2 / this directory.

- S2.5: P2 account three places — status header (N30 split out ⏸), N30 table row ✅ (includes plan and gate summary), decision gate section "N30 → landed (✅, 2026-09-26)".

- S2.6: review.md N30 entry `[ ]` → `[x]`, append ✅ landing section (plan, guard, gate actual-test numbers, links).

- Four-document consistency review: R4 file list expressions consistent across four places (rules / test_architecture.py / review.md / P2 account); gate numbers uniformly taken from S3.1 actual test; relative links all verified reachable (review.md → `../documents/...`, P2 account → `../theme-layer-refactor-plans/...`).
