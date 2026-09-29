# Plan SP2 — Architecture Guard + Rule and Ledger Document Backfill

> Status: ⏳ **Pending implementation** · Prerequisite: [Plan SP1](theme-layer-refactor-decouple-plan-b.md) ✅ · Successor: [Plan SP3](theme-layer-refactor-gate-commit-plan-d.md)
> Effort: M · Steps: S2.1 → S2.2 → S2.3 serial; S2.4 / S2.5 / S2.6 are pure-doc steps with no mutual dependencies, parallelizable
> Decision basis (injected callbacks vs sinking): [README §2](overview.md#2-方案比选与决策).

---

## 1. Step Table

| Step | Action | Input | Output | Acceptance |
|---|---|---|---|---|
| S2.1 | test_architecture.py `UI_FREE_FILES` adds `"config.py"` (comment notes the N30 origin) | SP1 done | Guard in effect | `pytest tests/test_architecture.py -q` → **13 passed** (membership expansion adds no new cases, only widens the existing R4 case's coverage) |
| S2.2 | **Negative validation**: temporarily add the lazy `from yate.editor_view import theme` back into config.py → `test_keymaps_services_and_models_stay_ui_free` must go red → restore | S2.1 | Evidence of guard effectiveness | Red output archived in the 「Execution Record」; 13 passed after restoration |
| S2.3 | architecture-boundaries.md: add `config.py` to the R4 file list; §四 「Cross-Module Interaction」 table gains a row 「L0 needs UI capability → constructor-parameter injected Callable (N30 pattern: `load_config(register_theme=..., load_theme_paths=...)`)」; §六 keeps the case count at 13 with rationale | S2.2 | Rule doc updated | Rules match the actual code |
| S2.4 | app-layering-refactoring-plans/overview.md gains a decision-record section (injected callbacks rather than sinking, citing [README §2.2](overview.md#22-方案-b-的否决理由关键证据) rejection rationale) | README §2 | README record section | Cross-references reachable |
| S2.5 | code-review-fix-plans/code-review-fix-nice-to-have-plan-c.md: N30 row ⏸ → ✅ + status section appends a note and links this directory | S2.3 | Ledger updated | Links reachable, consistent with the rules |
| S2.6 | .trae/issues/review.md: N30 entry backfilled with ✅ + measured evidence | S2.5 | review.md updated | Consistent with the P2 ledger |

> Cross-reference relationship: the rules (S2.3) are the anchor for the other three documents and go
> first; after S2.4/S2.5/S2.6 run in parallel, the main agent does a unified consistency review.

## 2. Exclusive File Domain

| File | Nature |
|---|---|
| `tests/test_architecture.py` | Code (guard membership expansion), touched only by this Plan |
| `.trae/rules/architecture-boundaries.md` | Rule document |
| `.trae/documents/app-layering-refactoring-plans/overview.md` | Prior refactoring master plan (append record section) |
| `.trae/documents/code-review-fix-plans/code-review-fix-nice-to-have-plan-c.md` | P2 ledger |
| `.trae/issues/review.md` | Issue ledger |

---

## Execution Record (backfilled 2026-09-26)

- S2.1: `UI_FREE_FILES` adds `"config.py"` (tests/test_architecture.py:68-73, comment notes N30);
  measured **13 passed** (membership expansion adds no new cases, matching the plan).
- S2.2 negative validation: temporarily re-added
  `from yate.editor_view import theme as themes` inside `load_config` →
  `test_keymaps_services_and_models_stay_ui_free` **FAILED**:
  `AssertionError: (WindowsPath('.../yate/config.py'), 'yate.editor_view')` (1 failed, EXIT=1)
  → **13 passed** after restoration (1.60s), `git diff config.py` empty.
- S2.3: three updates — the R4 clause (:35-37, including the injection-pattern explanation),
  a new row in the §四 interaction table (:85 「L0 needs UI capability」),
  and the §六 R4 guard list (:123-124, noting the negative validation).
- S2.4: app-layering README gains **§11 Follow-up Decision Record: config layer decoupling (N30, 2026-09-26)**
  (:231-247), with cross-links to the P2 ledger / theme-layer README §2 / this directory.
- S2.5: three spots in the P2 ledger — status header (N30 split out ⏸), N30 table row ✅
  (with option and gate summary), decision-gate section 「N30 → landed (✅, 2026-09-26)」.
- S2.6: review.md N30 entry `[ ]` → `[x]`, appended ✅ landing section (option, guard, measured gate
  numbers, links).
- Four-document consistency review: the R4 file list is stated consistently in all four places
  (rules / test_architecture.py / review.md / P2 ledger); gate numbers uniformly taken from the
  S3.1 measurements; all relative links verified reachable
  (review.md → `../documents/...`, P2 ledger → `../theme-layer-refactor-plans/...`).
