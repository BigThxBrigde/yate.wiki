# remove-inline-default-css plan-c: Resource Guard Tests (wave-2)


> See [overview.md](overview.md) for the master plan. Exclusive file list: `tests/test_app_css.py`.

> Depends on plan-a (cache cases) and plan-b (AST scan requires `yate/**` to have zero inline CSS),

> hence executed serially in wave-2.


## I. Goals


Solidify the issue's conventions into a regression-prevention guard: any widget class under `yate/` must have a `DEFAULT_CSS` that

can only be `load_tcss("<name>.tcss")`; inline string literals are permanently forbidden;

while also preserving the loader's caching and fail-fast contract.


## II. Specific Changes


Extend `tests/test_app_css.py` (the existing 2 app.tcss cases are retained), update the module docstring

to "guard the resource-based loading of all Textual stylesheets", and add 4 new cases:


### 1. `test_widget_default_css_comes_from_load_tcss`


- **Verification point**: Issue IKJHPH point 1 (zero inline CSS in py).

- **Prerequisite**: No fixture needed; AST-parse all `*.py` under `yate/`

  (implementation follows the traversal pattern in `tests/test_architecture.py`).

- **Action**: Traverse each `ast.ClassDef`'s `DEFAULT_CSS` assignment node and assert:

  the value is an `ast.Call`, the called name is `load_tcss`, with exactly one `str` constant argument;

  and the file `yate/resources/<arg>` pointed to by that argument actually exists

  (statically catch misspelled resource names, without waiting for a runtime fail-fast).

- **Assertion failure message**: include `file:line` and the violation shape.


### 2. `test_bundled_tcss_resources_are_nonempty`


- **Verification point**: Issue point 2 (styles unified in the resource directory and genuinely valid).

- **Action**: `importlib.resources.files("yate.resources")` glob `*.tcss`,

  `read_text` for each, assert non-blank and contains `{` (at least one rule).

- **Boundary**: If a tcss is emptied/deleted, this case alarms before any UI smoke test.


### 3. `test_load_tcss_returns_cached_string`


- **Verification point**: Issue point 3 (loaded only once, in-memory consumption) — the `lru_cache` from plan-a.

- **Action/Assertion**: `a = load_tcss("app.tcss"); b = load_tcss("app.tcss");

  assert a is b` (lru_cache hit returns the same object; `str` is immutable, so identity assertion is safe).


### 4. `test_load_tcss_missing_resource_raises_runtime_error`


- **Verification point**: `load_tcss`'s fail-fast contract (`yate/paths.py:66-72`) does not regress after caching is introduced

  (exceptions are not cached in lru_cache, every miss raises).

- **Action/Assertion**: `pytest.raises(RuntimeError, match="could not be read")`

  wrapping `load_tcss("no-such-stylesheet.tcss")`.


## III. Negative Drill (Repository Guard Convention)


Temporarily change any component's (e.g. `yate/editor_view/statusbar.py`) `DEFAULT_CSS` back to

a string literal → running case 1 must fail (exit non-zero) → revert → rerun all green.

Write the drill result (command and exit code) back into §V of this document.


## IV. Acceptance Commands (run at worktree root)


```powershell

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

.venv\Scripts\python.exe -m pytest tests/test_app_css.py tests/test_explorer.py tests/test_architecture.py -q

.venv\Scripts\python.exe -m pytest tests/ -q

```


Pass criteria: pyright zero diagnostics; all three pytest segments exit 0 (guard cases + moved-content equivalence

regression + architecture guard with no unexpected coupling).


## V. Execution Result Backfill


(To be filled after execution: negative drill command output summary, exit code, full gate numbers.)


## VI. Commit


`test(css): guard that widget default css is loaded from bundled tcss`
