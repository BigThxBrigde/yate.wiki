# Plan SP3 — Closure Gate, Calibration Backfill, and Commits


> Status: ✅ **Completed (implemented and backfilled on 2026-09-26; status header amended truthfully on 2026-10-01)** · Prerequisites: [Plan SP1](theme-layer-refactor-decouple-plan-b.md) ✅ + [Plan SP2](theme-layer-refactor-guard-docs-plan-c.md) ✅ · Follow-ups: None

> Effort: S · Steps: S3.1 → S3.2 → S3.3

> Gate: pyright whole-repo 0 diagnostics · pytest full suite two rounds all green (guards against timing flakiness, project convention) · smoke test all green.


---


## 1. Step Table


| Step | Action | Input | Output | Acceptance |
|---|---|---|---|---|
| S3.1 | Full gate (commands in §2): pyright whole-repo + pytest full suite **two rounds** + smoke test `--fail-only` | All code and doc steps | Measured numbers | All three gates green; numbers consistent with SP0 baseline (2 new cases added → collected +2) |
| S3.2 | Calibration record backfill: this Plan's "Execution Record" + [README §9](overview.md#9-校准记录回填区) (SP0 baseline / S1.5 audit conclusion / S2.2 negative verification evidence / S3.1 gate numbers / deviations and reasons); [README §8](overview.md#8-交付前自检清单) checked item by item | S3.1 | Complete backfill | Mapped item by item against the self-check list; no blank placeholders in each Plan's execution record |
| S3.3 | Two commits (each independently revertible): ① `refactor(config): decouple yaterc loader from editor_view.theme` (config.py + cli.py + test patches and new cases); ② `docs(arch): enforce UI-free config layer and record N30 decision` (test_architecture.py + 4 doc locations + all plan docs in this directory) | S3.1–S3.2 | Clean working tree | `git status` clean; commit messages conform to git-commit-message spec (English, conversation template); pushing left to user's discretion |


## 2. Gate Commands (Windows PowerShell, run from worktree root)


```powershell

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

.venv\Scripts\python.exe -m pytest tests/ -q     # 第一轮

.venv\Scripts\python.exe -m pytest tests/ -q     # 第二轮（防时序偶发）

.venv\Scripts\python.exe -m tools.smoke_test run --fail-only

```


## 3. Risk Notes (specific to closure phase)


| Risk | Mitigation |
|---|---|
| Two-round pytest shows timing flakiness (pilot/debounce cases) | First rerun in isolation to confirm, then conclude; do not modify assertions directly (same as subagent discipline §三.3) |
| Commit split mixes guards/docs with decoupling code | Split strictly by file domain per S3.3: tests/test_architecture.py and `.trae/**` go only into commit ② |


---


## Execution Record (backfilled 2026-09-26)


- S3.1 gate (each of two rounds recorded):

  - `pyright yate/ tests/ tools/` → **0 errors, 0 warnings, 0 informations**

  - `pytest tests/ -o addopts= -q` first round → **1218 passed / 7 skipped / exit 0** (183.72s);

    second round → **1218 passed / 7 skipped / exit 0** (173.45s), zero timing flakiness

  - `python -m tools.smoke_test run --fail-only` → **88/88 scenarios · 917/917 checks · exit 0** (71.68s)

  - Difference vs SP0 baseline: only collected +2 (two new headless contract cases), as expected

- S3.2 backfill confirmed: README §8 self-check list **5/5** checked; SP0–SP3 execution records all complete with no placeholders.

- S3.3 commits:

  - ① `bd1c2cf` refactor(config): decouple yaterc loader from editor_view.theme

    (3 files, +128/−20)

  - ② `066ae12` docs(arch): enforce UI-free config layer and record N30 decision

    (5 files, +44/−9)

  - ③ This commit: plan directory execution record backfill (5 files, SP0/SP1/SP2/SP3 records + README §8/§9)

- Deviations from plan and reasons:

  1. Gate commands uniformly carry `-o addopts=` (SP0-recorded addopts stacking issue, effective from S3.1).

  2. Plan commits ① and ② were originally to be committed together in SP3; per the user's instruction "commit after each part is executed", changed to commit ① at end of SP1, commit ② at end of SP2, this commit being ③ (content unchanged, only timeline moved earlier).

  3. Plan commit ① originally included SP2 guard (test_architecture.py) — actually split by file domain: test_architecture.py committed with commit ② (docs(arch)), commit ① being pure decoupling code and test patches.
