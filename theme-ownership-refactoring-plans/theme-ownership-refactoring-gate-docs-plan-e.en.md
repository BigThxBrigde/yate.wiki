# Plan E — Gates, Smoke Baselines, and Documentation Backfill

> Status: ✅ **Completed** (2026-09-27) · Prerequisites: [Plan A](theme-ownership-refactoring-theme-broadcast-plan-a.md)–[Plan D](theme-ownership-refactoring-architecture-guards-plan-d.md) all completed
> Exclusive files: `tools/smoke_test/smoke_baselines/*.json` (2 files), `.trae/issues/review_ui_refine_20260927.md`,
> `.trae/documents/theme-ownership-plan.md`
> Gates: master plan §1.2 full table (pyright 0 / pytest green / run + compare both exit 0)

---

## E.1 Gate Execution

| Gate | Measured Result |
|---|---|
| `pyright yate/ tests/ tools/` | **0 errors, 0 warnings, 0 informations** |
| `pytest tests/ -q` | Fully green (platform skips only) |
| `pytest tests/test_architecture.py -q` | 20 passed |
| `tools.smoke_test run --skip-slow` | 882/882 checks, 84/84 scenarios, exit 0 |
| `tools.smoke_test compare --skip-slow` | First run exit 1 (2 DRIFTs, see §E.4) → after attribution + resnapshot, **exit 0** |

## E.2 Review Document Backfill

Three updates to [review_ui_refine_20260927.md](../../reviews/2026-09-27-ui-refine.md):

- §4 heading "Pending Refactor" → "Governed", with "✅ Governance Result" paragraphs appended to T1/T2 (pointing to each Plan in this directory);
- §5 rectification items struck through as completed;
- The status of the two tensions changed from "assessed" to "governed + guards solidified".

## E.3 Plan Document Migration

The content of the original single-file plan `theme-ownership-plan.md` was split into this directory
per the app-layering-plans spec (README master plan + Plan A–E booklets); the original file was converted into a **pointer stub** to avoid dual sources of truth.

## E.4 Smoke Baseline Drift: Discovery → Attribution → Closure

### Discovery

`compare` first run exited 1 (checks themselves passed 882/882; the drift was at the **baseline comparison layer**):

| Scenario | Drift Content |
|---|---|
| `set_options_matrix` | Baseline missing 3 new checks (`readonly` / `readonly_kept` / `readonly_off`) — check items added by the master merge, baseline not resnapped |
| `stress_key_fuzz` | Saved content differs by one character transposition (`3b3d2c` vs `3b32dc`), fuzz sequence output changed |

### Attribution (Proof by Contradiction)

Ran the same scenarios on the **pre-refactor** parent branch `enh/ui-refine` (worktree `D:/Programming/yate-ui-refine-wt`):

- Both drifts **reproduced one by one**, and the fuzz sequences matched character by character → the drift was inherited from the master merge
  (keyproto behavior change + readonly scenario extension), **not introduced by this refactor**.

### Closure

```powershell
python -m tools.smoke_test snapshot --scenario set_options_matrix --scenario stress_key_fuzz
python -m tools.smoke_test compare --skip-slow   # exit 0, 882/882
```

### Process Lesson (Solidified)

The risk table explicitly required "run compare after S3 to record visual drift", but only `run` was executed —
**the missed step was caught by master plan §10 audit item 6**. The lesson, together with "plan before execute", was solidified as
[`plan-before-execute.md`](../../rules/plan-before-execute.md) (compare made mandatory in the wrap-up steps).

## E.5 Commit Breakdown

| Commit | Content |
|---|---|
| `046fcff` | Plan A/B/C product code |
| `1b49208` | Plan D guards |
| `47567db` | Review backfill |
| `766b266` | Sub-plan split (this directory) + 2 baseline resnapshots |

**Not pushed** (per user instruction); branch `ref/theme-ownership`, base `enh/ui-refine`.
