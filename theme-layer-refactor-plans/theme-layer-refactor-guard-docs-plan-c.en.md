# Plan SP2 — Architecture Guard + Rules and Ledger Documentation Backfill

> Status: ✅ **Completed (implemented and backfilled on 2026-09-26; status header truthfully added on 2026-10-01)** · Prerequisite: [Plan SP1](theme-layer-refactor-decouple-plan-b.md) ✅ · Follow-up: [Plan SP3](theme-layer-refactor-gate-commit-plan-d.md)

> Effort: M · Steps: S2.1 → S2.2 → S2.3 in series; S2.4 / S2.5 / S2.6 are pure documentation with no mutual dependencies, can run in parallel

> Decision basis (inject callback vs. sink down): [README §2](overview.md#2-方案比选与决策).

---

## 1. Step Table

| Step | Action | Input | Output | Acceptance |
|---|---|---|---|---|
| S2.1 | test_architecture.py `UI_FREE_FILES` add `"config.py"` (comment noting N30 source) | SP1 done | Guard in effect | `pytest tests/test_architecture.py -q` → **13 passed** (no new cases added, only broadening coverage of existing R4 case) |
| S2.2 | **Negative verification**: temporarily re-add lazy `from yate.editor_view import theme` in config.py → `test_keymaps_services_and_models_stay_ui_free` must fail → revert | S2.1 | Guard effectiveness evidence | Red output archived in "Execution Record"; after revert 13 passed |
| S2.3 | architecture-boundaries.md: R4 file list add `config.py`; §4 "Cross-module Interaction" table add row "L0 needs UI capability → constructor param injects Callable (N30 pattern: `load_config(register_theme=..., load_theme_paths=...)`)"; §6 note that case count stays at 13 with rationale | S2.2 | Rules doc updated | Rules consistent with actual code |
| S2.4 | app-layering-refactoring-plans/overview.md add decision record section (inject callback rather than sink down, citing [README §2.2](overview.md#22-方案-b-的否决理由关键证据) as the rejection basis) | README §2 | README record section | Cross-reference reachable |
| S2.5 | code-review-fix-plans/code-review-fix-nice-to-have-plan-c.md: N30 row ⏸ → ✅ + status section added and linked to this directory | S2.3 | Ledger updated | Link reachable, consistent with rules |
| S2.6 | .trae/issues/review.md: N30 entry backfilled ✅ + measured evidence | S2.5 | review.md updated | Consistent with P2 ledger |

> Cross-reference relationship: the rules (S2.3) are the anchor for the other three documents, do it first; S2.4/S2.5/S2.6 run in parallel and are then reviewed for consistency by the main agent.

## 2. Exclusive File Domain

| File | Nature |
|---|---|
| `tests/test_architecture.py` | Code (guard expansion), only this Plan touches it |
| `.trae/rules/architecture-boundaries.md` | Rules doc |
| `.trae/documents/app-layering-refactoring-plans/overview.md` | Prior refactoring master plan (append record section) |
| `.trae/documents/code-review-fix-plans/code-review-fix-nice-to-have-plan-c.md` | P2 ledger |
| `.trae/issues/review.md` | Issue ledger |

---

## Execution Record (backfilled 2026-09-26)

- S2.1: `UI_FREE_FILES` add `"config.py"` (tests/test_architecture.py:68-73, comment noting N30);

  measured **13 passed** (no new cases added on expansion, consistent with plan).

- S2.2 negative verification: temporarily re-add inside `load_config`

  `from yate.editor_view import theme as themes` →

  `test_keymaps_services_and_models_stay_ui_free` **FAILED**:

  `AssertionError: (WindowsPath('.../yate/config.py'), 'yate.editor_view')` (1 failed, EXIT=1)

  → after revert **13 passed** (1.60s), `git diff config.py` is empty.

- S2.3: R4 clause (:35-37, including injection pattern description), §4 interaction table new row (:85 "L0 needs UI capability"),

  §6 R4 guard list (:123-124, noting negative verification) — three updates.

- S2.4: app-layering README adds new **§11 Subsequent Decision Record: config layer decoupling (N30, 2026-09-26)**

  (:231-247), cross-linking P2 ledger / theme-layer README §2 / this directory.

- S2.5: P2 ledger in three places — status header (N30 split out ⏸), N30 table row ✅ (with plan and gate summary),

  decision gate section "N30 → landed (✅, 2026-09-26)".

- S2.6: review.md N30 entry `[ ]` → `[x]`, append ✅ landing section (plan, guard, gate measured numbers, links).

- Four-document consistency review: R4 file list consistent across four places (rules / test_architecture.py /

  review.md / P2 ledger); gate numbers uniformly taken from S3.1 measured values; relative links all verified reachable

  (review.md → `../documents/...`, P2 ledger → `../theme-layer-refactor-plans/...`).
