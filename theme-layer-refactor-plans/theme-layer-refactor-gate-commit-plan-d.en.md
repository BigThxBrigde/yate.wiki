# Plan SP3 — Final Gates, Calibration Backfill, and Commits

> Status: ⏳ **Pending implementation** · Prerequisite: [Plan SP1](theme-layer-refactor-decouple-plan-b.md) ✅ + [Plan SP2](theme-layer-refactor-guard-docs-plan-c.md) ✅ · Successor: none
> Effort: S · Steps: S3.1 → S3.2 → S3.3
> Gates: pyright 0 diagnostics repo-wide · pytest full suite green in two consecutive rounds (guards
> against timing flakiness, a project convention) · smoke fully green.

---

## 1. Step Table

| Step | Action | Input | Output | Acceptance |
|---|---|---|---|---|
| S3.1 | Full gates (commands in §2): pyright repo-wide + pytest full suite **two rounds** + smoke `--fail-only` | All code and documentation steps | Measured numbers | All three gates green; numbers match the SP0 baseline (2 new cases → collected +2) |
| S3.2 | Calibration record backfill: this Plan's "Execution Record" + [README §9](overview.md#9-校准记录回填区) (SP0 baseline / S1.5 audit conclusions / S2.2 negative-verification evidence / S3.1 gate numbers / deviations and rationale); check off [README §8](overview.md#8-交付前自检清单) item by item | S3.1 | Complete backfill | Corresponds item by item with the self-check checklist; no blank placeholders remain in any Plan's execution record |
| S3.3 | Two commits (each independently revertable): ① `refactor(config): decouple yaterc loader from editor_view.theme` (config.py + cli.py + test patches and new cases); ② `docs(arch): enforce UI-free config layer and record N30 decision` (test_architecture.py + 4 documentation spots + all plan documents in this directory) | S3.1–S3.2 | Clean working tree | `git status` clean; commit messages follow the git-commit-message convention (English, conversation template); pushing is left to the user |

## 2. Gate Commands (Windows PowerShell, run from the worktree root)

```powershell
.venv\Scripts\python.exe -m pyright yate/ tests/ tools/
.venv\Scripts\python.exe -m pytest tests/ -q     # first round
.venv\Scripts\python.exe -m pytest tests/ -q     # second round (guards against timing flakiness)
.venv\Scripts\python.exe -m tools.smoke_test run --fail-only
```

## 3. Risk Notes (specific to the closing phase)

| Risk | Mitigation |
|---|---|
| Timing flakiness across the two pytest rounds (pilot/debounce-style cases) | Re-run the single failing case first to confirm before drawing conclusions; never modify assertions directly (same as subagent discipline §三.3) |
| Commit splitting mixes guards/docs with decoupling code | Split strictly by file domain per S3.3: tests/test_architecture.py and `.trae/**` go only into commit ② |

---

## Execution Record (backfilled 2026-09-26)

- S3.1 gates (each round recorded separately):
  - `pyright yate/ tests/ tools/` → **0 errors, 0 warnings, 0 informations**
  - `pytest tests/ -o addopts= -q` first round → **1218 passed / 7 skipped / exit 0** (183.72s);
    second round → **1218 passed / 7 skipped / exit 0** (173.45s), zero timing flakiness
  - `python -m tools.smoke_test run --fail-only` → **88/88 scenarios · 917/917 checks · exit 0** (71.68s)
  - Delta vs. SP0 baseline: only collected +2 (two new headless contract cases), as expected
- S3.2 backfill confirmation: README §8 self-check checklist **5/5** checked; SP0–SP3 execution
  records all complete with no placeholders.
- S3.3 commits:
  - ① `bd1c2cf` refactor(config): decouple yaterc loader from editor_view.theme
    (3 files, +128/−20)
  - ② `066ae12` docs(arch): enforce UI-free config layer and record N30 decision
    (5 files, +44/−9)
  - ③ This commit: plan-directory execution-record backfill (5 files, SP0/SP1/SP2/SP3 records + README §8/§9)
- Deviations from plan and rationale:
  1. Gate commands uniformly carry `-o addopts=` (the addopts stacking issue recorded in SP0,
     effective from S3.1 onward).
  2. Planned commits ①② were originally to be made together in SP3; per the user's instruction to
     "commit after each portion is done", ① was moved to the end of SP1 and ② to the end of SP2,
     and this commit is ③ (content unchanged, only timing moved earlier).
  3. Planned commit ① originally included the SP2 guard (test_architecture.py) — actually split by
     file domain: test_architecture.py was committed with commit ② (docs(arch)), while commit ①
     contains purely the decoupling code and test patches.
