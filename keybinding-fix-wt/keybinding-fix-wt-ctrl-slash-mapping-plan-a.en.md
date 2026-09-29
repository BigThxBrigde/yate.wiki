# SP1 — `ctrl+/` All-Platform Fix + Help Display Fix

> Prerequisites: none (first executable sub-plan)
> Estimate: 30min　|　Exclusive files: `yate/keyproto/legacy.py`, `yate/keymaps/base.py`, `tests/test_app_textual.py`, `tests/test_key_notation.py`
> **(2026-09-28 verification correction: originally written as `yate/editor_view/keys.py` — that module was migrated wholesale into
> `yate/keyproto/legacy.py` and deleted by PB1 (`5cd97d1`) after SP1; the "lines 12-14 `\_CTRL_PUNCT`" in step 1.1 below is now at `legacy.py:23-36`.)**

## Goals

1. `\x1f` (the C0 byte shared by ctrl+/ and ctrl+_, named `ctrl+underscore` by Textual) can be mapped back to the raw `\x1f`,
   so that the `toggle_keymap` of both vsc/vim keymaps (the raw bindings at `vsc.py:102` and `vim.py:113`) works on all legacy terminals;
2. `key_name("\x1f")` returns `<ctrl-/>`, eliminating the garbled display in the help panel.

## Implementation Steps

### Step 1.1　Add an entry to `_CTRL_PUNCT`

File `yate/keyproto/legacy.py` (originally `yate/editor_view/keys.py`, migrated into the package as of the 2026-09-28 verification), at that time lines 12-14 (current):

```python
# Ctrl+punctuation raw bytes. Ctrl+/ is 0x1F (the vsc keymap's keymap
# toggle); without this entry Textual's "ctrl+/" could never reach it.
_CTRL_PUNCT = {"[": 0x1B, "\\": 0x1C, "]": 0x1D, "/": 0x1F}
```

Change to:

```python
# Ctrl+punctuation raw bytes. Ctrl+/ is 0x1F (the vsc keymap's keymap
# toggle); without these entries it could never reach it -- legacy
# terminals deliver \x1f as Textual's "ctrl+underscore", kitty CSI-u
# ones as "ctrl+slash", so both spellings must map to the same byte.
_CTRL_PUNCT = {"[": 0x1B, "\\": 0x1C, "]": 0x1D, "/": 0x1F, "underscore": 0x1F}
```

### Step 1.2　Add a display alias to `KEY_ALIASES`

File `yate/keymaps/base.py`, lines 83-84 (end of the dict, after `"\x1b[Z": "shift-tab",`), append one line:

```python
    "\x1f": "ctrl-/",
```

(So that `key_name("\x1f")` (L128-131) returns `<ctrl-/>`.)

### Step 1.3　Test assertions

- In `tests/test_app_textual.py`, `test_ctrl_and_alt` (L70, next to the existing `ctrl+/` assertion at L74), append:
  ```python
  assert textual_key_to_raw("ctrl+underscore") == "\x1f"
  ```
- In `tests/test_key_notation.py`: pick any case near a `key_name` assertion and append:
  ```python
  assert key_name("\x1f") == "<ctrl-/>"
  ```

## Tests (run immediately after completion; all green before committing)

```powershell
d:\Programming\yate\.venv\Scripts\python.exe -m pytest tests\test_app_textual.py tests\test_key_notation.py tests\test_keymap_set.py tests\test_vim_keymap.py -q
d:\Programming\yate\.venv\Scripts\python.exe -m pyright yate tests
```

## Acceptance Criteria

- [ ] The 2 new assertions pass; the existing `textual_key_to_raw("ctrl+/") == "\x1f"` (L74) does not regress (the coexistence of both names is intentional design);
- [ ] pyright 0 diagnostics;
- [ ] Smoke test (optional): pressing `ctrl+/` in `python -m yate` toggles between vim/vsc successfully (consistent behavior in conhost and WT).

## Rollback

A single commit revert suffices; both tables are pure lookup entries, with no state and no migration.
