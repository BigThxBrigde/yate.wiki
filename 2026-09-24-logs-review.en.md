# yate Code Review — Review Addendum (logs.py) — 2026-09-24

## Review Addendum (logs.py) — 2026-09-24

> Source: 2 improvement items reported by the external review tool, both pointing to
> `yate/logs.py`; the main agent read the code on-site and confirmed both,
> registered them here, **neither fixed**.

- [x] **`warn()` degrades to writing stdout when `sys.stderr` is `None`, contradicting the docstring promise (Low, maintainability)** —
  [`logs.py:85-87`](../../yate/logs.py#L85-L87)
  Under GUI environments such as `pythonw`, `sys.stderr` is `None`, while `print(..., file=None)` falls back to
  `sys.stdout` per Python semantics: the warning text gets printed onto the TUI screen, and the docstring's "Print ``yate: <message>`` to stderr" claim becomes untrue.
  **Fix**: `if sys.stderr is not None:` before `print(...)` — silently drop when stderr is unavailable, consistent with the
  "Never raises" promise.
  *✅ Fixed (2026-09-25, P2 wave 2 SP7): `warn()` entry point has `if sys.stderr is None: return`, docstring documents the pythonw behavior; guard `test_warn_silently_drops_output_when_stderr_is_none` (monkeypatch stderr=None, assert no exception and both stdout/stderr empty).*

- [x] **Crash report / trace log file names only have second-level precision; concurrent starts within the same second overwrite or interleave with each other (Low, functionality)** —
  [`logs.py:396-401`](../../yate/logs.py#L396-L401), [`logs.py:522-523`](../../yate/logs.py#L522-L523)
  `build_err_path` generates `crash-YYYYMMDD-HHMMSS.err`, and [`logs.py:319`](../../yate/logs.py#L319) opens it in
  `"w"` mode: two processes started one after another within the same second — the latter truncates the former's header, and the two processes then write to the same file interleaved,
  ruining each other's crash reports (faulthandler's fd also points to the truncated file). Trace logs
  ([`logs.py:523`](../../yate/logs.py#L523)) also use second-level naming, but `mode="a"`
  ([`logs.py:221`](../../yate/logs.py#L221)) only interleaves, never overwrites — the session headers of two processes in the same second get mixed into the same file.
  *Pre-existing issue, not newly introduced; multiple yate instances share the same data directory, so the scenario is real but the trigger probability is low.*
  **Fix**: append pid to the file name (`crash-YYYYMMDD-HHMMSS-<pid>.err`) or switch to microsecond-precision timestamps; same for trace.
  *✅ Fixed (2026-09-24) — [logs.py](../../yate/logs.py) both `build_err_path` and the trace file name now append a pid suffix (`crash-YYYYMMDD-HHMMSS-<pid>.err`; same for trace); guard: monkeypatch `os.getpid` (111/222), call `build_err_path` twice within the same second and assert the paths differ; side-effect record: two existing assertions in test_crash.py (file name literal and regex) happened to encode the very collision defect being fixed, and have been updated in sync to equivalent assertions that include the pid.*
