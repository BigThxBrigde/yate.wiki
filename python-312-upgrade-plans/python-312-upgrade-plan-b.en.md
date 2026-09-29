# plan SP1 — Declarative-Surface Bump (mechanical, 8 files)

> Subordinate to the [master plan](overview.md); prerequisite: SP0 complete. **Once this wave lands, the performance gains in the master plan §3 (3.11 ~1.25× + 3.12 +5%) take full effect.**

## 1. Exclusive File List (change only the following files, touch nothing else)

| # | File | Change |
|---|---|---|
| 1 | [pyproject.toml](../../../pyproject.toml) | L10 `requires-python = ">=3.10"` → `">=3.12"`; L47 `pythonVersion = "3.10"` → `"3.12"` |
| 2 | [.github/workflows/test.yml](../../../.github/workflows/test.yml) | `python-version: '3.11'` → `'3.12'` (if the matrix has multiple versions, ensure the lowest leg is ≥3.12) |
| 3 | [.workflow/test.yml](../../../.workflow/test.yml) | Gitee Go `pythonVersion: '3.11'` → `'3.12'`; sync the L48 comment (if the build machine has no 3.12 image, stop and report → D2) |
| 4 | [overview.md](../../../README.md) | `Python ≥ 3.10` → `≥ 3.12` |
| 5 | [README.zh.md](../../../README.zh.md) | Same as above |
| 6 | [manual.en.md](../../../yate/resources/manual.en.md) | Same as above (user manual packaged into the wheel) |
| 7 | [manual.zh.md](../../../yate/resources/manual.zh.md) | Same as above |
| 8 | [python-coding-style.md](../../rules/python-coding-style.md) | **Zero action** — the version number in §Scope already landed ahead of time with 4fe388c |

## 2. Non-Touched Items

- Version constraints of the `ts`/`dev`/`build` extras; the `tree-sitter<0.26` upper bound and its comment (see the pyproject comment, unrelated to this upgrade);
- `3.10+` mentions in historical documents such as `review.md` (historical records);
- Clause-level content of `python-coding-style.md` (belongs to SP2, already landed).

## 3. Verification Commands (gate)

```powershell
.venv\Scripts\python.exe -m pyright yate tests tools        # 0 diagnostics
.venv\Scripts\python.exe -m pytest tests/ -q                # two consecutive all-green runs
.venv\Scripts\python.exe -m tools.smoke_test run --fail-only # exit 0
```

If the pythonVersion bump changes type semantics, the repo-wide pyright gate will catch it.

## 4. Commit

- Single commit: `chore(project): raise python floor to 3.12`
- Message body key points: floor 3.10→3.12 (2 places in pyproject + both CI legs + README/manual in sync);
  zero behavior change; performance motivation references the master plan §3 (3.11 ~1.25× mean speedup).
