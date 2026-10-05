# Plan SP3 — Closing Gate, Calibration Backfill, and Commit

> **Implementation status**: ✅ Implemented — full verification on 2026-10-05: document self-description is consistent with code artifacts.

> Effort: S · Steps: S3.1 → S3.2 → S3.3

> Threshold: pyright repo-wide 0 diagnostics · pytest full run two rounds all green (to prevent intermittent timing issues, a project convention) · smoke test all green.

---

## 1. Step Table

| Step | Action | Input | Output | Acceptance |
|---|---|---|---|---|
| S3.1 | Full gate (commands in §2): pyright repo-wide + pytest full run **two rounds** + smoke `--fail-only` | All code and documentation steps | Measured numbers | All three gates green; numbers consistent with SP0 baseline (2 new cases added → collected +2) |
| S3.2 | Calibration record backfill: this Plan's "Execution Record" + [README §9](overview.md#9-校准记录回填区) (SP0 baseline / S1.5 audit conclusion / S2.2 negative verification evidence / S3.1 gate numbers / deviations and reasons); [README §8](overview.md#8-交付前自检清单) checked item by item | S3.1 | Backfill complete | Corresponding item by item with the self-check list; no blank placeholders in each Plan's execution record |
| S3.3 | Two commits (each individually revertible): ① `refactor(config): decouple yaterc loader from editor_view.theme` (config.py + cli.py + test fixes and new cases); ② `docs(arch): enforce UI-free config layer and record N30 decision` (test_architecture.py + 4 documentation locations + all plan docs in this directory) | S3.1–S3.2 | Clean working tree | `git status` clean; commit messages follow git-commit-message convention (English, conversation template); whether to push is up to the user |

## 2. Gate Commands (Windows PowerShell, run from worktree root)

```powershell

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

.venv\Scripts\python.exe -m pytest tests/ -q     # 第一轮

.venv\Scripts\python.exe -m pytest tests/ -q     # 第二轮（防时序偶发）

.venv\Scripts\python.exe -m tools.smoke_test run --fail-only

```

## 3. Risk Notes (specific to the closing phase)

| Risk | Countermeasure |
|---|---|
| Intermittent timing in two-round pytest (pilot/debounce cases) | First re-run in isolation to confirm, then conclude; do not directly change assertions (same as subagent discipline §三.3) |
| Commit split mixing guards/docs with decoupling code | Strictly separate by file domain per S3.3: tests/test_architecture.py and `.trae/**` only go into commit ② |

---

## Execution Record (backfilled 2026-09-26)

- S3.1 gate (each of the two rounds recorded):

  - `pyright yate/ tests/ tools/` → **0 errors, 0 warnings, 0 informations**

  - `pytest tests/ -o addopts= -q` round 1 → **1218 passed / 7 skipped / exit 0** (183.72s);

    round 2 → **1218 passed / 7 skipped / exit 0** (173.45s), zero timing intermittents

  - `python -m tools.smoke_test run --fail-only` → **88/88 scenarios · 917/917 checks · exit 0** (71.68s)

  - Difference from SP0 baseline: only collected +2 (two new headless contract cases), consistent with expectations

- S3.2 backfill confirmation: README §8 self-check list **5/5** checked; SP0–SP3 execution records all complete with no placeholders.

- S3.3 commits:

  - ① `bd1c2cf` refactor(config): decouple yaterc loader from editor_view.theme

    (3 files, +128/−20)

  - ② `066ae12` docs(arch): enforce UI-free config layer and record N30 decision

    (5 files, +44/−9)

  - ③ This commit: plan directory execution record backfill (5 files, SP0/SP1/SP2/SP3 records + README §8/§9)

- Deviations from plan and reasons:

  1. Gate commands uniformly carry `-o addopts=` (the addopts stacking issue recorded in SP0, effective from S3.1).

  2. Planned commits ①② were originally to be submitted together in SP3; per the user's instruction to "commit after each part is executed," changed to commit ① at end of SP1, commit ② at end of SP2, and this is commit ③ (content unchanged, only earlier in timing).

  3. Planned commit ① originally included the SP2 guard (test_architecture.py) — actually split by file domain: test_architecture.py was committed with commit ② (docs(arch)), commit ① being pure decoupling code and test fixes.
