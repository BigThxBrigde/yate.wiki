# Plan E — Gates, Smoke Baselines, and Documentation Backfill

> **Implementation status**: ✅ Implemented — 2026-10-05 full verification: document self-description is consistent with code artifacts.

> Exclusive files: `tools/smoke_test/smoke_baselines/*.json` (2), `.trae/issues/review_ui_refine_20260927.md`,

> `.trae/documents/theme-ownership-plan.md`

> Gates: Master Plan §1.2 full table (pyright 0 / pytest green / run + compare both exit 0)

---

## E.1 Gate Execution

| Gate | Measured Result |
|---|---|
| `pyright yate/ tests/ tools/` | **0 errors, 0 warnings, 0 informations** |
| `pytest tests/ -q` | Fully green (platform-only skips) |
| `pytest tests/test_architecture.py -q` | 20 passed |
| `tools.smoke_test run --skip-slow` | 882/882 checks, 84/84 scenarios, exit 0 |
| `tools.smoke_test compare --skip-slow` | First run exit 1 (2 DRIFTs, see §E.4) → after attribution + re-snapshot, **exit 0** |

## E.2 Review Documentation Backfill

[review_ui_refine_20260927.md](../../reviews/2026-09-27-ui-refine.md) synced in three places:

- §四 title "To be refactored" → "Governed"; T1/T2 each appended a "✅ Governance Result" section (pointing to each Plan in this directory);
- §五 remediation items struck through and marked complete;
- The status of two tensions changed from "Evaluated" to "Governed + guard solidified".

## E.3 Plan Document Migration

The content of the original single-file plan `theme-ownership-plan.md` was split into this directory per the app-layering-plans spec (README master plan + Plan A–E sub-volumes); the original file was changed to a **pointer stub** to avoid dual sources of truth.

## E.4 Smoke Baseline Drift: Discovery → Attribution → Closure

### Discovery

`compare` first run exit 1 (checks themselves all passed 882/882; the drift was in the **baseline comparison layer**):

| Scenario | Drift Content |
|---|---|
| `set_options_matrix` | Baseline missing 3 new checks (`readonly` / `readonly_kept` / `readonly_off`) — check items added by master merge, baseline not re-snapshotted |
| `stress_key_fuzz` | Saved content differs by one character substitution (`3b3d2c` vs `3b32dc`), fuzz sequence output changed |

### Attribution (Proof by Contradiction)

Ran the same scenarios on the **pre-refactor** parent branch `enh/ui-refine` (worktree `<worktree>`):

- Both drifts **reproduced one by one**, and the fuzz sequence matched character-by-character → the drift was inherited from the master merge (keyproto behavior change + readonly scenario expansion), **not introduced by this refactor**.

### Closure

```powershell

python -m tools.smoke_test snapshot --scenario set_options_matrix --scenario stress_key_fuzz

python -m tools.smoke_test compare --skip-slow   # exit 0, 882/882

```

### Process Lesson (Solidified)

The risk table explicitly required "run compare after S3 to record visual drift", but only `run` was executed at the time — the **missed run was caught by audit item 6 in Master Plan §10**. The lesson, together with "plan before execute", was solidified into [`plan-before-execute.md`](../../rules/plan-before-execute.md) (compare forced at the closing step).

## E.5 Commit Partitioning

| Commit | Content |
|---|---|
| `046fcff` | Plan A/B/C product code |
| `1b49208` | Plan D guard |
| `47567db` | Review backfill |
| `766b266` | Sub-plan split (this directory) + 2 baseline re-snapshots |

**Not pushed** (user instruction); branch `ref/theme-ownership`, baseline `enh/ui-refine`.
