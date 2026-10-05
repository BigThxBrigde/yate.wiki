# plan SP0 — Survey and Baseline (main agent, serial pre-step)


> **Implementation status**: ✅ Implemented — 2026-10-05 full verification: documented claims are consistent with code artifacts.

> Produces three things: baseline numbers retained, SyntaxWarning guard zero-alert proof, and the precise @override placement list with counts (for D1 decision-making).


## 1. Input


Overview §一 F1–F11 current state.


## 2. Steps and Commands (Windows PowerShell, interpreter unified as `.venv\Scripts\python.exe`)


1. **Baseline numbers retained** (for gate comparison):

   - `.venv\Scripts\python.exe -m pytest tests/ -q` → record total test count

   - `.venv\Scripts\python.exe -m pyright yate tests tools` → record diagnostic count (should be 0)

   - `.venv\Scripts\python.exe -m tools.smoke_test run --fail-only` → record exit 0 and number of checks

2. **SyntaxWarning guard trial run** (first prove zero alerts on current venv 3.13.2; this warning must be zero under the 3.12 upgrade context):

   - `.venv\Scripts\python.exe -W error::SyntaxWarning -m compileall -q yate tools tests`

   - `.venv\Scripts\python.exe -m pytest tests/ -q -W error::SyntaxWarning`

3. **reportImplicitOverride trial placement check**:

   - Temporarily add `reportImplicitOverride = "error"` to [pyproject.toml](../../../pyproject.toml) under `[tool.pyright]`;

   - `.venv\Scripts\python.exe -m pyright yate tests tools` to collect all diagnostics (file:line:symbol) and count them;

   - **Revert pyproject** (this change does not enter any commit).

4. **D1 decision**: count ≤150 → Branch A (full decoration + rule hardening); >150 → Branch B (decorate only the core chain).

   Record the decision result and rationale in the Overview §五 calibration log.


## 3. Output and Acceptance


- **Output**: precise @override placement list (file:line:method) + count + baseline numbers → backfill into the Overview calibration log.

- **Acceptance**: the list and counts are reviewed by the main agent (based on actual command output; memory values or paraphrased values are not trusted).
