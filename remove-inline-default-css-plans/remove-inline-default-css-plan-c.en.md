# remove-inline-default-css plan-c: Resource Guarding Tests (wave-2)



> **Implementation status**: ✅ Implemented — 2026-10-05 full review: documentation self-report matches code artifacts.

> Depends on plan-a (cached cases) and plan-b (AST scan requiring `yate/**` to have zero inline CSS),

> so it executes serially in wave-2.



## 1. Goal



Solidify the issue convention into a regression-prevention guard: any widget class under `yate/` may only have its `DEFAULT_CSS` set to `load_tcss("<name>.tcss")`; inline string literals are permanently forbidden;

while also preserving the loader's caching and fail-fast contract.



## 2. Specific Changes



Extend `tests/test_app_css.py` (the existing 2 app.tcss cases are retained), update the module docstring to "guard the resource-based loading of all Textual stylesheets", and add 4 new cases:



### 1. `test_widget_default_css_comes_from_load_tcss`



- **Verification point**: issue IKJHPH point 1 (zero inline CSS in py).

- **Prerequisite**: no fixture needed; AST-parse all `*.py` under `yate/`

  (implementation follows the traversal pattern in `tests/test_architecture.py`).

- **Action**: traverse each `ast.ClassDef`'s `DEFAULT_CSS` assignment node and assert:

  the value is an `ast.Call`, the callee name is `load_tcss`, with exactly one `str` constant argument;

  and that the `yate/resources/<arg>` file referenced by that argument actually exists

  (statically catch misspelled resource names, without waiting for runtime fail-fast).

- **Assertion failure message**: include `file:line` and the violation shape.



### 2. `test_bundled_tcss_resources_are_nonempty`



- **Verification point**: issue point 2 (styles unified in the resource directory and genuinely valid).

- **Action**: `importlib.resources.files("yate.resources")` glob `*.tcss`,

  `read_text` each one, assert it is non-blank and contains `{` (at least one rule).

- **Boundary**: if some tcss is emptied/deleted, this case alerts before the UI smoke test.



### 3. `test_load_tcss_returns_cached_string`



- **Verification point**: issue point 3 (loaded only once, consumed in memory) — the `lru_cache` from plan-a.

- **Action/assertion**: `a = load_tcss("app.tcss"); b = load_tcss("app.tcss");

  assert a is b` (lru_cache hit returns the same object; `str` is immutable, identity assertion is safe).



### 4. `test_load_tcss_missing_resource_raises_runtime_error`



- **Verification point**: `load_tcss`'s fail-fast contract (`yate/paths.py:66-72`) does not regress after caching is introduced (exception is not cached by lru_cache, thrown on every miss).

- **Action/assertion**: wrap `load_tcss("no-such-stylesheet.tcss")` with `pytest.raises(RuntimeError, match="could not be read")`.



## 3. Negative Drill (Repository Guard Convention)



Temporarily change any component's (e.g. `yate/editor_view/statusbar.py`) `DEFAULT_CSS` back to a string literal → running case 1 must fail (non-zero exit) → revert → rerun all green.

Write the drill result (command and exit code) back into §5 of this document.



## 4. Acceptance Commands (run at worktree root)



```powershell

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

.venv\Scripts\python.exe -m pytest tests/test_app_css.py tests/test_explorer.py tests/test_architecture.py -q

.venv\Scripts\python.exe -m pytest tests/ -q

```



Pass criteria: pyright zero diagnostics; all three pytest segments exit 0 (guard cases + moved-content equivalence regression + architecture guard without unexpected coupling).



## 5. Execution Result Writeback



(to be filled after execution: negative drill command output summary, exit code, full gate numbers.)



## 6. Commit



`test(css): guard that widget default css is loaded from bundled tcss`
