# plan-e: L3 Flow / L4 Shell / services Fixes

- Wave: wave-3 (depends on wave-1 / wave-2 passing acceptance)

- Coverage: W-01 / W-02 / W-03 / S-01 / S-02 / S-03 / S-04 / S-05 / S-06

- Exclusive file list:

  - `yate/yaterc_options.py`

  - `yate/flows/prompt_flows.py`

  - `yate/flows/document_flows.py`

  - `yate/app.py`

  - `yate/editor.py`

  - `yate/config.py`

  - `yate/diagnostics.py`

  - `yate/editor_view/theme.py`

  - `yate/services/data_store.py`

  - `yate/services/user_setup.py`

  - `yate/services/extensions/api.py`

  - `tests/test_yaterc_options.py`

  - `tests/test_app_find.py`

  - `tests/test_app_textual.py`

  - `tests/test_app_explorer.py`

  - `tests/test_data_store.py`

  - `tests/test_user_setup.py`

  - `tests/test_theme_palettes.py`

- Only modify the files above; do not touch any other files.

## I. Input Facts (verified against source)

- W-01: [yaterc_options.py](../../yate/yaterc_options.py) lines 596-603

  `ft.lstrip(".")` does not strip whitespace.

- W-02: [prompt_flows.py](../../yate/flows/prompt_flows.py) lines 139-150

  The `n` branch increments `_confirm_done`; lines 183-190 use it to generate "replaced N".

- W-03: [document_flows.py](../../yate/flows/document_flows.py) lines 170-205

  Does not catch `OSError` from `session.open` / `open_async`.

- S-01: [app.py](../../yate/app.py) lines 104-110 pass `theme` verbatim to the exact-match

  `set_theme`; [theme.py](../../yate/editor_view/theme.py) lines 98-110 do not normalize.

- S-02: [config.py](../../yate/config.py) lines 65-66 and

  [diagnostics.py](../../yate/diagnostics.py) line 171 `Any` lacks a `# noqa` reason.

- S-03: [editor.py](../../yate/editor.py) lines 727-731 the ctrl+space branch sits before

  the `prompt_bar.active_mode` early return.

- S-04: [data_store.py](../../yate/services/data_store.py) lines 54-56 the drive-letter check

  only covers `C:` (len==2), missing `C:foo/bar`.

- S-05: [api.py](../../yate/services/extensions/api.py) lines 254-267

  `buffer` / `doc` / `workspace` lack return annotations.

- S-06: [user_setup.py](../../yate/services/user_setup.py) lines 274-275

  `any(base.iterdir())` is outside the try.

## II. Step-by-Step Changes

### Step E1: W-01 filetypes whitespace stripping

**File**: `yate/yaterc_options.py`

Change line 598 to:

```python

    filetypes = [ft.strip().lstrip(".") for ft in filetypes]

```

`_require_str_list` already rejects pure-whitespace items; after `.strip()` an empty result can only come from `"."`/`".."`,

so the existing rejection path at lines 599-603 is reused.

### Step E2: W-02 independent "replaced" counter

**File**: `yate/flows/prompt_flows.py`

1. After line 41 in `__init__`, add `self._confirm_replaced: int = 0`.

2. After line 114 in `_do_replace`, add `self._confirm_replaced = 0`.

3. `y` branch:

```python

            if self.session.search.replace_current(

                self.session.buffer, self._replacement

            ):

                self._confirm_done += 1

                self._confirm_replaced += 1

```

1. The `n` branch keeps `self._confirm_done += 1`, no longer indicating a replacement.

2. The closing message in `_finish_or_advance` uses `self._confirm_replaced`.

3. `_end_confirm` resets `self._confirm_replaced = 0`.

### Step E3: W-03 catch `OSError` when opening documents

**File**: `yate/flows/document_flows.py`

Sync path:

```python

        try:

            doc = self.session.open(path)

        except OSError as exc:

            self._report(f"cannot open {path.name}: {exc}", "warn")

            log.warning("open failed: %s (%s)", path, exc)

            return None

```

Async path:

```python

        try:

            doc = await self.session.open_async(path)

        except OSError as exc:

            self._report(f"cannot open {path.name}: {exc}", "warn")

            log.warning("open failed (async): %s (%s)", path, exc)

            return None

```

(Logs use lazy `%` placeholders.)

### Step E4: S-01 single-point theme name normalization

**File**: `yate/editor_view/theme.py`

At the start of `set_theme`, add:

```python

    name = name.strip().lower()

```

Add a docstring line: "name is normalized (stripped and lower-cased) before lookup".

**File**: `yate/app.py` (optional consistency cleanup)

Change line 105 to:

```python

        wanted_theme = (

            theme_name if theme_name is not None else self.config.theme

        ).strip().lower()

```

Keep the original `KeyError` report path.

### Step E5: S-02 `Any` annotation reasons

**File**: `yate/config.py`

```python

    initialization_options: Any = None  # noqa: Any - arbitrary LSP JSON

    settings: Any = None  # noqa: Any - arbitrary LSP JSON

```

**File**: `yate/diagnostics.py`

```python

def _kv(key: str, value: Any, *, width: int = 18) -> str:  # noqa: Any - probe values span arbitrary types

```

### Step E6: S-03 don't swallow ctrl+space when command line is active

**File**: `yate/editor.py`

Change the `nul_keys` branch to:

```python

        if event.key in nul_keys and not self.prompt_bar.active_mode:

            if editor_focused or event.key == "ctrl+space":

                self.completion.request(manual=True)

                return True

```

When `prompt_bar.active_mode` is set the key continues down (the subsequent `if self.prompt_bar.active_mode: return False` hands it to Input).

### Step E7: S-04 drive-letter relative paths

**File**: `yate/services/data_store.py`

```python

    drive_prefix = len(first) >= 2 and first[1] == ":"

```

(When `first` is empty, len is 0, so it is safe; `C:foo` is rejected on any platform.)

### Step E8: S-05 return annotations for three properties

**File**: `yate/services/extensions/api.py`

Add imports:

```python

from yate.editor_core.buffer import TextBuffer

from yate.editor_core.document import Document

```

(`Workspace` is already imported.) Change signatures to:

```python

    def buffer(self) -> TextBuffer:

    def doc(self) -> Document:

    def workspace(self) -> Workspace:

```

### Step E9: S-06 empty-directory detection fallback

**File**: `yate/services/user_setup.py`

```python

    base_removed = False

    try:

        empty = not any(base.iterdir())

    except OSError as exc:

        # Report instead of escaping from the error-collecting function.

        errors.append(f"{base.name}/: {exc}")

        empty = False

    if empty:

        try:

            base.rmdir()

            ...

```

## III. New Tests

### `tests/test_yaterc_options.py`

1. `test_extract_language_servers_strips_filetype_whitespace`

   - Input: `filetypes: [" py ", ".rs "]`

   - Assert: `spec.filetypes == ["py", "rs"]`, no config.errors.

### `tests/test_app_find.py`

1. `test_f4_confirm_loop_counts_only_actual_replacements`

   - Setup: text `"cat cat cat"`.

   - Action: after `_press_f4_replace(pilot, "cat", "dog")` press `y`, `n`, `y` in sequence.

   - Assert: text `"dog cat dog"`; message contains `"replaced 2 occurrence(s)"`.

### `tests/test_app_textual.py`

1. `test_open_document_reports_oserror_instead_of_crashing`

   - Setup: `monkeypatch.setattr(app.editor.session, "open", _raise_permission)`

     (raises `PermissionError("denied")`).

   - Action: `app.editor.document_flows.open_path(tmp_path / "x.txt")`

   - Assert: no exception raised; message line contains `"cannot open x.txt"` and `"denied"`.

2. `test_open_document_async_reports_oserror`

   - Setup: `monkeypatch.setattr(app.editor.session, "open_async", _raise_permission_async)`

   - Action: `await app.editor.document_flows.open_path_async(path)`

   - Assert: returns `False`; message line contains `"cannot open"`.

3. `test_ctrl_space_with_the_command_prompt_active_does_not_open_completion`

   - Setup: vim keymap, press `:` to open the command line and type `e`.

   - Action: `pilot.press("ctrl+space")`.

   - Assert: `app.editor.completion_popup.is_open is False`;

     `app.editor.prompt_bar.active_mode` is still `"command"`.

### `tests/test_theme_palettes.py`

1. `test_set_theme_normalizes_case_and_whitespace` (same name as item 6 in plan-d,

   implemented by this plan; plan-d does not add it again).

   - Action: `theme.set_theme("  MoChA  ")`; restore `"mocha"` in `finally`.

   - Assert: `theme.active().name == "mocha"`.

### `tests/test_data_store.py`

1. Add `"C:foo/bar"` and `"d:relative.json"` to the `name` list of the existing

   parameterized `test_rejects_absolute_and_traversal_names`.

### `tests/test_user_setup.py`

1. `test_cleanup_reports_an_unreadable_base_directory`

   - Setup: `_populate(base)`; `monkeypatch.setattr(Path, "iterdir", _raise_oserror)`

     (raises `OSError("access denied")`).

   - Action: `us.cleanup_defaults(force=True, include_data=True, base_dir=base)`

   - Assert: `report.base_removed is False`; `any("access denied" in e for e in report.errors)`.

### `tests/test_diagnostics.py` / `tests/test_config.py`

1. No new cases; `Any` annotations are covered by pyright strict and the `# noqa` text check.

## IV. Acceptance Commands

```powershell

.venv\Scripts\python.exe -m pytest tests/test_yaterc_options.py tests/test_app_find.py tests/test_app_textual.py tests/test_data_store.py tests/test_user_setup.py tests/test_theme_palettes.py -q

.venv\Scripts\python.exe -m pyright yate/yaterc_options.py yate/flows yate/app.py yate/editor.py yate/config.py yate/diagnostics.py yate/editor_view/theme.py yate/services tests/test_yaterc_options.py tests/test_app_find.py tests/test_app_textual.py tests/test_data_store.py tests/test_user_setup.py tests/test_theme_palettes.py

```

Pass criterion: both commands exit with code 0.

## V. Risks and Rollback

- W-02 only changes the counting semantics, not the termination condition of the confirm loop (`_confirm_done` still grows on y/n).

- W-03's `OSError` catch only wraps the `open` call; the existing `OSError` semantics for directory detection are unchanged.

- S-01 normalizes at the single point in `set_theme`, so `--theme " Mocha "` and the extension API both benefit;

  the name in the `KeyError` message is already normalized.

- S-03 only intercepts ctrl+space; all other global chords keep their original order.

- Rollback: this sub-plan is committed separately.
