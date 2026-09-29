# SP2 — Dispatch-Layer Regression Guards (ctrl+p / ctrl+1 / ctrl+shift+e) + Unmapped-Key Diagnostic Log

> Prerequisite: SP1 committed
> Estimate: 40min　|　Exclusive files: `yate/editor.py`, `tests/test_app_textual.py`
> **(2026-09-28 verification note: line numbers have drifted — `Editor.handle_key` is now `editor.py:604`, the three
> global event.key branches are now `editor.py:690` (`ctrl+shift+e`) / `:693` (`ctrl+1`) / `:696` (`ctrl+p`);
> the D2 diagnostic log is now `editor.py:706`; the module-level `log` is now `editor.py:74`.)**

## Goals

1. Lock the event.key branches of `Editor.handle_key` (`editor.py:618-626`) with pilot guards — the
   `ctrl+p` fixed in passing by this refactor and the existing `ctrl+1`/`ctrl+shift+e` must no longer
   regress due to future refactors;
2. Land the D2 decision: add a debug log where `raw is None` silently drops keys, so terminal keymap
   issues can be evidenced.

## Implementation Steps

### Step 2.1　Diagnostic log (D2)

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

(`log` already exists at `editor.py:73`, no new imports.)

### Step 2.2　Pilot guard test

File `tests/test_app_textual.py`. Follow the existing template `test_type_save_find_help_keymap` (L93-98:
`tmp_path` creates a file → `YateApp` → `app.run_test(size=(100, 30))`). Add one test function
(named per `test_<behavior>_<condition>_<expected>`), completing three assertion segments within a
single `run_test`:

1. `await pilot.press("ctrl+p")` → assert the file panel appears (follow the file's existing palette
   assertion style: check whether the palette screen / input box is visible on `app.screen` — refer to
   `test_explorer_open_file` (L353) and other existing cases for how overlay/palette is queried);
2. After closing the panel (`pilot.press("escape")`), `await pilot.press("ctrl+1")` →
   assert `isinstance(app.focused, EditorView)` (focus_editor semantics);
3. `await pilot.press("ctrl+shift+e")` → assert focus moved to the explorer (`app.focused is app.editor.explorer_tree`,
   verify the actual attribute name in `yate/editor.py` during implementation).

> Note: `pilot.press` synthesizes canonical `Key` events and cannot reach the terminal byte layer
> (which is exactly why the Issue only surfaces on real machines); the guard target is the
> **dispatch branches**. The terminal byte layer is covered by SP1's mapping unit tests + SP5's
> real-machine matrix; the two layers complement each other.
> The test docstring must state this boundary (following the file's comment style).

## Tests (run immediately after completion; all green before committing)

```powershell
d:\Programming\yate\.venv\Scripts\python.exe -m pytest tests\test_app_textual.py -q
d:\Programming\yate\.venv\Scripts\python.exe -m pyright yate tests
```

## Acceptance Criteria

- [ ] The new guard test passes; **run a negative exercise once**: temporarily comment out the `ctrl+p`
  branch at `editor.py:624` → guard goes red → restore (confirms the guard works);
- [ ] Full `pytest tests/ -q` shows no regressions (pilot tests have a history of concurrency
  interference; if a failure occurs, re-run to confirm before locating it);
- [ ] pyright 0 diagnostics.

## Rollback

Single commit revert; the diagnostic log and the guard test are independent of each other and can be
split into two commits (recommended: 2.1 as one commit, 2.2 as one commit).
