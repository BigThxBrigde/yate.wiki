# plan SP0 — Reconnaissance and Baseline (Main Agent, Serial Prerequisite)

> Subordinate to the [Overview](overview.md). **Read-only reconnaissance wave: no product files are changed, no commits.**
> Deliverables: baseline numbers recorded, zero-warning proof of the SyntaxWarning guard, and a precise landing list and count of @override sites (for D1 decision-making).

## 1. Input

Overview §1, current state of F1–F11.

## 2. Steps and Commands (Windows PowerShell, interpreter uniformly `.venv\Scripts\python.exe`)

1. **Baseline number recording** (for gate comparison):
   - `.venv\Scripts\python.exe -m pytest tests/ -q` → record total test count
   - `.venv\Scripts\python.exe -m pyright yate tests tools` → record diagnostic count (should be 0)
   - `.venv\Scripts\python.exe -m tools.smoke_test run --fail-only` → record exit 0 and checks count
2. **SyntaxWarning guard trial run** (first prove zero warnings on the current venv 3.13.2; these warnings must be zero in the context of the 3.12 upgrade):
   - `.venv\Scripts\python.exe -W error::SyntaxWarning -m compileall -q yate tools tests`
   - `.venv\Scripts\python.exe -m pytest tests/ -q -W error::SyntaxWarning`
3. **reportImplicitOverride trial census**:
   - Temporarily add `reportImplicitOverride = "error"` to the [pyproject.toml](../../../pyproject.toml) `[tool.pyright]` section;
   - `.venv\Scripts\python.exe -m pyright yate tests tools` collects all diagnostics (file:line:symbol) and counts them;
   - **Restore pyproject** (this change does not enter any commit).
4. **D1 decision**: count ≤ 150 → Branch A (full decoration + rule solidification); > 150 → Branch B (decorate core chain only).
   Record the decision result and its rationale into the Overview §5 calibration log.

## 3. Output and Acceptance

- **Output**: precise @override landing list (file:line:method) + count + baseline numbers → backfilled into the Overview calibration log.
- **Acceptance**: the list and count are reviewed by the main agent (based on actual command run outputs; remembered or relayed values are not accepted).
