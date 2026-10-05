# plan SP1 — Declared-surface Bump (Mechanical, 8 Files)

> **Implementation status**: ✅ Implemented — 2026-10-05 full audit: documentation self-report is consistent with code artifacts.

## 1. Exclusive File List (Only modify the files below, touch nothing else)

| # | File | Change |
|---|---|---|
| 1 | [pyproject.toml](../../../pyproject.toml) | L10 `requires-python = ">=3.10"` → `">=3.12"`; L47 `pythonVersion = "3.10"` → `"3.12"` |
| 2 | [.github/workflows/test.yml](../../../.github/workflows/test.yml) | `python-version: '3.11'` → `'3.12'` (if the matrix includes multiple versions, ensure the lowest leg ≥3.12) |
| 3 | [.workflow/test.yml](../../../.workflow/test.yml) | Gitee Go `pythonVersion: '3.11'` → `'3.12'`; sync L48 comment (if the build machine has no 3.12 image, stop and escalate → D2) |
| 4 | [overview.md](../../../README.md) | `Python ≥ 3.10` → `≥ 3.12` |
| 5 | [README.zh.md](../../../README.zh.md) | Same as above |
| 6 | [manual.en.md](../../../yate/resources/manual.en.md) | Same as above (user manual packaged into the wheel) |
| 7 | [manual.zh.md](../../../yate/resources/manual.zh.md) | Same as above |
| 8 | [python-coding-style.md](../../rules/python-coding-style.md) | **No action** — version number in §scope was already committed earlier via 4fe388c |

## 2. Items Not Touched

- Version constraints of the `ts`/`dev`/`build` extras; the `tree-sitter<0.26` upper bound and its comment (see pyproject comment, unrelated to this upgrade);

- The `3.10+` wording in historical documents such as `review.md` (belongs to history);

- The clause-level content of `python-coding-style.md` (deferred to SP2, already committed).

## 3. Verification Commands (Gate)

```powershell

.venv\Scripts\python.exe -m pyright yate tests tools        # 0 diagnostics

.venv\Scripts\python.exe -m pytest tests/ -q                # green twice in a row

.venv\Scripts\python.exe -m tools.smoke_test run --fail-only # exit 0

```

If type semantics change after the `pythonVersion` bump, the repo-wide pyright gate will catch it.

## 4. Commit

- Single commit: `chore(project): raise python floor to 3.12`

- Message body key points: floor 3.10→3.12 (2 places in pyproject + both CI legs + README/manual sync);

  zero behavioral change; performance motivation references the master plan §三 (3.11 ~1.25× average speedup).
