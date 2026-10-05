# Plan SP0 — Environment Preparation (worktree baseline)



> **Implementation status**: ✅ Implemented — 2026-10-05 full check: documented self-description is consistent with code artifacts.

> Effort: S · Steps: S0.1 → S0.2

> Purpose: independent worktree venv ready + **baseline numbers archived** for the four gates, for comparison at SP3 closure (to prove the changes themselves cause zero regression).



---



## S0.1 Create venv and install dev dependencies



| Item | Content |

|---|---|

| Input | Clean worktree (only untracked `.trae/documents/theme-layer-refactor-plans/`) |

| Action | `python -m venv .venv`; `.venv\Scripts\python.exe -m pip install -e ".[dev]"` |

| Output | worktree root `.venv\` ready |

| Acceptance | `.venv\Scripts\python.exe -c "import yate.config, yate.cli"` with no exception |



## S0.2 Baseline gate archiving ×4



| Item | Content |

|---|---|

| Input | S0.1 |

| Action | Run in order: ① `pytest tests/test_architecture.py -q`; ② `pyright yate/ tests/ tools/`; ③ `pytest tests/ -q`; ④ `python -m tools.smoke_test run --fail-only` (all using interpreter `.venv\Scripts\python.exe`) |

| Output | Four measured numbers written to "Execution Record" below |

| Acceptance | Architecture **13 passed**; pyright **0 errors**; pytest exit 0; smoke exit 0. Reference values (same-code-state main workspace, measured 2026-09-26): pytest full 1231 collected / 7 skipped, smoke 88/88 scenarios · 917/917 checks — **worktree measured values take precedence** |



---



## Execution Record (backfilled 2026-09-26)



- S0.1: 2026-09-26, `python -m venv .venv` + `pip install -e ".[dev]"` passed on first try (EXIT=0,

  only pip upgrade notice); `import yate.config, yate.cli` ok.

- S0.2 baseline:

  - `pytest tests/test_architecture.py -q` → **13 passed** (3.14s)

  - `pyright yate/ tests/ tools/` → **0 errors, 0 warnings, 0 informations**

  - `pytest tests/ -q` → **1216 passed / 7 skipped / exit 0** (201.65s; differs from main workspace reference

    1231 collected by 8 = release-tool branch new cases not on master basepoint, expected)

  - `python -m tools.smoke_test run --fail-only` → **88/88 scenarios · 917/917 checks · exit 0** (93.20s)

- Items deviating from reference values and their reasons:

  1. **dev extras must include `ts`**: after first installing `.[dev]`, pyright reported 6 errors (the `tree_sitter` import in tests/test_ts_backend.py

     and languages.py could not be resolved) — the optional dependency group `ts` is a **de-facto requirement** for the pyright/test

     baseline; after installing `.[dev,ts]` additionally it dropped to zero. Subsequent Plans referencing this record should use `.[dev,ts]` directly.

  2. pytest summary line swallowed issue: pyproject `addopts = "-q"` combined with command-line `-q` yields double quiet;

     gate commands uniformly switched to `-o addopts= -q` (or accept exit code + last two lines progress judgment).
