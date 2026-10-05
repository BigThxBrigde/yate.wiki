# SP7 — services and logging (N27 N28 N31)



> **Implementation status**: ✅ Implemented — 2026-10-05 full reconciliation: document self-description and code artifacts are consistent.



## Exclusive file list



**Product (explicit per-file authorization from the task brief):**

- `yate/services/extensions.py` (N27, import ordering)

- `yate/services/trust.py` (N28, `Path | None` → `Optional[Path]`)

- `yate/logs.py` (N31, `warn()` silently discards when stderr is None)



**Tests:** `tests/test_extensions.py`, `tests/test_trust.py`, `tests/test_tracing.py` (only new additions;

N27 is pure ordering with no tests)



Do not touch any other files; report anything found out of scope to the main agent.



## Step 0: Current state review



Verify each P2 original anchor line by line (N27: the internal import group in extensions.py is not in alphabetical order — confirmed `yate.registries`

is misplaced after `yate.services.trust`; N28: three occurrences of `Path | None` in trust.py:45/68/115; N31: logs.py

`warn()` falls back to stdout via `print(file=None)` when `sys.stderr is None`). P1 had already modified trust.py

(S39 minimal hardening + returns bool) and logs.py (S36 filename pid); use the current code as the baseline.



## Item execution



### N27 — extensions.py import ordering



1. **Input**: P2 original N27 line.

2. **Step**: Only reorder items within the group into alphabetical order (`yate.registries` moved before `yate.services.trust`);

   do not merge groups, do not add or remove imports.

3. **Acceptance**: pyright 0 diagnostics; `test_extensions.py` all green; diff only shows import order.



### N28 — trust.py unify `Optional[X]`



1. **Input**: P2 original N28 line (spec §3.2: use `Optional[X]` instead of `X | None`).

2. **Step**: Replace the three signatures (`load_trusted_workspaces` / `trust_workspace` / `is_trusted`);

   if `Optional` is already imported, do not add a new import.

3. **Acceptance**: pyright 0 diagnostics; `test_trust.py` all green (including the `is True` / `is False` contract assertions backfilled by S39).



### N31 — `warn()` silently discards when stderr is unavailable



1. **Input**: P2 original N31 line (`if sys.stderr is not None:` then print, consistent with the docstring "Never raises").

2. **Step**: Read the current implementation of `warn()` and its docstring promise; add a guard branch; add a sentence to the docstring about behavior when stderr is unavailable.

3. **Output**: Under `sys.stderr = None` (pythonw scenario), `warn()` neither raises nor writes to stdout.

4. **Acceptance**: `test_tracing.py` new test case — monkeypatch `sys.stderr = None` → call `warn()`

   assert no exception and capsys shows no stdout output; existing tracing tests all green.



## Closing checklist



- [ ] `.venv\Scripts\python.exe -m pyright yate/services/extensions.py yate/services/trust.py yate/logs.py tests/test_extensions.py tests/test_trust.py tests/test_tracing.py` → 0 diagnostics

- [ ] `.venv\Scripts\python.exe -m pytest tests/test_extensions.py tests/test_trust.py tests/test_tracing.py -q` → exit 0

- [ ] Report: change list + actual commands run and results + calibration record



## Calibration record



(Implemented 2026-09-25)



- N28 line number drift: P2 original anchor `trust.py:27,50,71` are old line numbers before P1's changes; the actual three `Path | None`

  are at 45/68/115 (signatures located at 46/69/116 after implementation); added `from typing import Optional` import.

- N27 ordering scope expanded to full-group alphabetical order: moving only `registries` before `trust` would leave a secondary disorder with `services.trust`

  before `services.shell`; final order `paths → registries → shell → trust →

  workspace → session`, diff only shows import order.

- N31: `warn()` entry `if sys.stderr is None: return` + docstring noting pythonw behavior;

  guard `test_warn_silently_drops_output_when_stderr_is_none` (monkeypatch, capsys double-empty assertion).
