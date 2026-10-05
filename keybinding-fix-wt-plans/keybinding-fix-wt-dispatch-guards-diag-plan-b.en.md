# SP2 — Dispatch-layer Regression Guard (ctrl+p / ctrl+1 / ctrl+shift+e) + Unmapped-key Diagnostic Log



> **Implementation status**: ✅ Implemented — 2026-10-05 full audit: documentation statements are consistent with code artifacts.

> Estimate: 40min　|　Exclusive files: `yate/editor.py`, `tests/test_app_textual.py`

> **(2026-09-28 audit note: line numbers have drifted — `Editor.handle_key` is now at `editor.py:604`, the three event.key global branches

> are now at `editor.py:690` (`ctrl+shift+e`) / `:693` (`ctrl+1`) / `:696` (`ctrl+p`);

> D2 diagnostic log is now at `editor.py:706`; module-level `log` is now at `editor.py:74`.)**



## Goal



1. Use a pilot guard to lock down the `event.key` branches in `Editor.handle_key` (`editor.py:618-626`) — the `ctrl+p` fix (along with the existing `ctrl+1`/`ctrl+shift+e`) that this refactor incidentally fixed will no longer regress due to future refactoring;

2. Implement the D2 decision: add a debug log at the silent key-drop point where `raw is None`, so terminal key-mapping issues can be evidenced.



## Implementation Steps



### Step 2.1　Diagnostic Log (D2)



File `yate/editor.py`, lines 629-632 (current):



```python

        raw = event_to_raw(event.key, event.character)

        if raw is None:

            return False

        return self.handle_raw_key(raw)

```



Change the `if raw is None:` branch to:



```python

        raw = event_to_raw(event.key, event.character)

        if raw is None:

            # Unmapped names are normal (mouse-less widgets, exotic terminals),

            # so this stays a debug log: YATE_TRACE turns it into evidence.

            log.debug("unmapped key event: %s (character=%r)", event.key, event.character)

            return False

        return self.handle_raw_key(raw)

```



(`log` already exists at `editor.py:73`; no new imports added.)



### Step 2.2　Pilot Guard Test



File `tests/test_app_textual.py`. Reuse the existing template `test_type_save_find_help_keymap` (L93-98:

`tmp_path` creates a file → `YateApp` → `app.run_test(size=(100, 30))`). Add a new test function

(named following `test_<behavior>_<condition>_<expected>`), completing three assertions within a single `run_test`:



1. `await pilot.press("ctrl+p")` → assert the file panel appears (following the existing palette assertion style in that file:

   check whether the palette screen / input box is visible via `app.screen` — refer to `test_explorer_open_file` (L353) and other

   existing cases for how they query overlay/palette);

2. After closing the panel (`pilot.press("escape")`), `await pilot.press("ctrl+1")` →

   assert `isinstance(app.focused, EditorView)` (focus_editor semantics);

3. `await pilot.press("ctrl+shift+e")` → assert focus moves to the explorer (`app.focused is app.editor.explorer_tree`,

   attribute name to be verified against the actual `yate/editor.py` at implementation time).



> Note: `pilot.press` synthesizes canonical `Key` events and cannot exercise the terminal byte layer (which is exactly why the Issue only surfaces on real machines).

> The guard targets the **dispatch branch**; the terminal byte layer is covered by SP1's mapping unit tests + SP5's real-machine matrix — the two layers complement each other.

> The test docstring must state this boundary explicitly (following the file's comment style).



## Tests (run immediately after completion; all green required before commit)



```powershell

.venv\Scripts\python.exe -m pytest tests\test_app_textual.py -q

.venv\Scripts\python.exe -m pyright yate tests

```



## Acceptance Criteria



- [ ] New guard test passes; **run a reverse drill once**: temporarily comment out the `ctrl+p` branch at `editor.py:624` → guard goes red → restore (confirm the guard is effective);

- [ ] Full `pytest tests/ -q` shows no regression (pilot tests have a history of concurrency interference; if it fails, rerun to confirm before locating the cause);

- [ ] pyright 0 diagnostics.



## Rollback



Single commit revert; the diagnostic log and the guard test are independent and may be committed separately (recommended: 2.1 one commit, 2.2 one commit).
