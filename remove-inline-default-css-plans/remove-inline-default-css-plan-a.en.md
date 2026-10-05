# remove-inline-default-css plan-a: load_tcss process-level caching (wave-1)



> **Implementation status**: ✅ Implemented — 2026-10-05 full verification: document self-description is consistent with code artifacts.



## I. Goal



`yate.paths.load_tcss` satisfies point 3 of the issue, "load only once, fetch from memory at consumption time":

Each stylesheet is read from disk at most once per process; repeated calls return the same string in memory.



## II. Specific Changes



### 1. `yate/paths.py`



- Import block (stdlib group, alphabetical order) adds:



  ```python

  from functools import lru_cache

  ```



- `load_tcss` (`yate/paths.py:54`) gains a decorator; signature and fail-fast behavior unchanged:



  ```python

  @lru_cache(maxsize=None)

  def load_tcss(name: str) -> str:

  ```



- Two updates to the `load_tcss` docstring:

  - The *name* description changes from "the shell's `app.tcss` + the screensaver's `screensaver.tcss`"

    to "`app.tcss` (shell) + one `<class>.tcss` per widget class (component styles)";

  - Append a sentence on caching semantics: Results are cached in-process — each stylesheet is

    read from disk at most once per Python process; later calls are served

    from memory (exceptions are not cached; missing resources fail-fast every time).

- The consumer list in the module docstring (`yate/paths.py:13-19`) is synchronized:

  "the shell's ``app.tcss`` and the screensaver's ``screensaver.tcss``"

  → "every Textual stylesheet ships as a bundled ``.tcss`` under

  ``yate/resources`` and is read through :func:`load_tcss` (the shell's

  ``app.tcss`` plus one ``<class>.tcss`` per widget class -- one public

  loader so every consumer shares the same fail-fast and

  single-read-per-process contract)".



### 2. `pyproject.toml` (comment only, `pyproject.toml:113-116`)



`resources/app.tcss` → `resources/*.tcss` (this comment is illustrative in nature; the mechanism is hatchling's automatic whole-package collection, so new tcss files require no registration).



## III. New Tests



None (plan-c lands the guard uniformly: `test_load_tcss_returns_cached_string` depends on this plan).



## IV. Acceptance Commands (run from worktree root)



```powershell

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

.venv\Scripts\python.exe -m pytest tests/ -q

```



Pass criteria: pyright zero diagnostics (exit 0), pytest all green (exit 0).

Also run an import probe (verify behavior unchanged after decoration):



```powershell

.venv\Scripts\python.exe -c "from yate.paths import load_tcss; a = load_tcss('app.tcss'); b = load_tcss('app.tcss'); print(a is b, len(a))"

```



Expected output `True <character count>`.



## V. Commit



`refactor(paths): cache bundled tcss reads in-process`
