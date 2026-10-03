# Plan SP0 — Environment Preparation (worktree baseline)



> Status: ✅ **Completed (implemented and backfilled on 2026-09-26; status header truthfully annotated on 2026-10-01)** · Predecessor: none · Successor: [Plan SP1](theme-layer-refactor-decouple-plan-b.md)

> Effort: S · Steps: S0.1 → S0.2

> Purpose: standalone worktree venv ready + **baseline figures recorded** for the four gates, for comparison at SP3 wrap-up (to prove the changes themselves are zero-regression).



---



## S0.1 Create venv and install dev dependencies



| Item | Content |

|---|---|

| Input | Clean worktree (only the untracked `.trae/documents/theme-layer-refactor-plans/`) |

| Action | `python -m venv .venv`；`.venv\Scripts\python.exe -m pip install -e ".[dev]"` |

| Output | worktree root `.venv\` ready |

| Acceptance | `.venv\Scripts\python.exe -c "import yate.config, yate.cli"` no exception |



## S0.2 Baseline gate recording ×4



| Item | Content |

|---|---|

| Input | S0.1 |

| Action | Run in sequence: ① `pytest tests/test_architecture.py -q`; ② `pyright yate/ tests/ tools/`; ③ `pytest tests/ -q`; ④ `python -m tools.smoke_test run --fail-only` (interpreter: `.venv\Scripts\python.exe` for all) |

| Output | The four measured figures written to "Execution Record" below |

| Acceptance | Architecture **13 passed**; pyright **0 errors**; pytest exit 0; smoke exit 0. Reference values (measured on 2026-09-26 in the main workspace with the same code state): pytest full run 1231 collected / 7 skipped, smoke 88/88 scenarios · 917/917 checks — **worktree measured values take precedence** |



---



## Execution Record (backfilled on 2026-09-26)



- S0.1: 2026-09-26, `python -m venv .venv` + `pip install -e ".[dev]"` passed on first try (EXIT=0, only pip upgrade notice); `import yate.config, yate.cli` ok.

- S0.2 baseline:

  - `pytest tests/test_architecture.py -q` → **13 passed** (3.14s)

  - `pyright yate/ tests/ tools/` → **0 errors, 0 warnings, 0 informations**

  - `pytest tests/ -q` → **1216 passed / 7 skipped / exit 0** (201.65s; differs from main workspace reference of 1231 collected by 8 = new test cases in the release-tool branch absent from the master baseline, expected)

  - `python -m tools.smoke_test run --fail-only` → **88/88 scenarios · 917/917 checks · exit 0** (93.20s)

- Items deviating from reference values and their causes:

  1. **dev extras must include `ts`**: After first installing `.[dev]`, pyright reported 6 errors (the `tree_sitter` imports in tests/test_ts_backend.py and languages.py could not be resolved) — the optional dependency group `ts` is a **de facto requirement** for the pyright/test baseline; after installing `.[dev,ts]` additionally, errors dropped to zero. Subsequent Plans referencing this record should use `.[dev,ts]` directly.

  2. Issue of pytest summary line being swallowed: pyproject `addopts = "-q"` combined with the command-line `-q` resulted in double quiet; gate commands uniformly switched to `-o addopts= -q` (or accept exit code + last two lines progress determination).
