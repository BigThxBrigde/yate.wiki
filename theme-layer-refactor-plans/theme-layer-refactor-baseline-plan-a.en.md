# Plan SP0 — Environment Preparation (worktree baseline)

> Status: ⏳ **Pending** · Prerequisites: none · Follow-up: [Plan SP1](theme-layer-refactor-decouple-plan-b.md)
> Effort: S · Steps: S0.1 → S0.2
> Purpose: get the worktree's isolated venv ready + record the **baseline numbers of the four gates** for SP3's final comparison (proving the changes themselves cause zero regression).

---

## S0.1 Create venv and install dev dependencies

| Item | Content |
|---|---|
| Input | Clean worktree (only the untracked `.trae/documents/theme-layer-refactor-plans/`) |
| Action | `python -m venv .venv`; `.venv\Scripts\python.exe -m pip install -e ".[dev]"` |
| Output | `.venv\` ready at the worktree root |
| Acceptance | `.venv\Scripts\python.exe -c "import yate.config, yate.cli"` runs without exceptions |

## S0.2 Record gate baselines ×4

| Item | Content |
|---|---|
| Input | S0.1 |
| Action | Run in order: ① `pytest tests/test_architecture.py -q`; ② `pyright yate/ tests/ tools/`; ③ `pytest tests/ -q`; ④ `python -m tools.smoke_test run --fail-only` (interpreter is always `.venv\Scripts\python.exe`) |
| Output | The four measured numbers written into the "Execution Record" below |
| Acceptance | Architecture **13 passed**; pyright **0 errors**; pytest exit 0; smoke exit 0. Reference values (measured in the main workspace with the same code state on 2026-09-26): full pytest 1231 collected / 7 skipped, smoke 88/88 scenarios · 917/917 checks — **the worktree's own measurements take precedence** |

---

## Execution Record (backfilled 2026-09-26)

- S0.1: 2026-09-26, `python -m venv .venv` + `pip install -e ".[dev]"` passed in one go (EXIT=0,
  only a pip upgrade notice); `import yate.config, yate.cli` ok.
- S0.2 baselines:
  - `pytest tests/test_architecture.py -q` → **13 passed** (3.14s)
  - `pyright yate/ tests/ tools/` → **0 errors, 0 warnings, 0 informations**
  - `pytest tests/ -q` → **1216 passed / 7 skipped / exit 0** (201.65s; the gap of 8 vs the main
    workspace reference of 1231 collected = the new release-tool branch cases not present at the master basepoint, as expected)
  - `python -m tools.smoke_test run --fail-only` → **88/88 scenarios · 917/917 checks · exit 0** (93.20s)
- Items deviating from the reference values, with reasons:
  1. **dev extras must include `ts`**: after the first install of `.[dev]`, pyright reported 6 errors (tests/test_ts_backend.py
     and the `tree_sitter` import in languages.py unresolvable) — the optional dependency group `ts` is a **de facto requirement** for the
     pyright/test baselines; after installing `.[dev,ts]`, it went to zero. Later Plans citing this record should use `.[dev,ts]` directly.
  2. Problem of the pytest summary line being swallowed: pyproject's `addopts = "-q"` combined with the command-line `-q` produced double quiet;
     gate commands should uniformly use `-o addopts= -q` instead (or judge by the exit code + the last two lines of progress).
