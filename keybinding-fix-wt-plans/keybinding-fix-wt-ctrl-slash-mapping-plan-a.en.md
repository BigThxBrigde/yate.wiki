# SP1 — `ctrl+/` cross-platform fix + help display fix

> **Implementation status**: ✅ Implemented — full review on 2026-10-05: the document's self-description matches the code artifacts.

> Estimate: 30min | Exclusive files: `yate/keyproto/legacy.py`, `yate/keymaps/base.py`, `tests/test_app_textual.py`, `tests/test_key_notation.py`

> **(Review correction on 2026-09-28: originally written as `yate/editor_view/keys.py` — that module was migrated entirely into `yate/keyproto/legacy.py` along with PB1 (`5cd97d1`) after SP1 and then deleted; the "lines 12-14 `_CTRL_PUNCT`" from step 1.1 now resides at `legacy.py:23-36`.)**



## Goal



1. `\x1f` (the C0 byte shared by ctrl+/ and ctrl+_, named `ctrl+underscore` by Textual) can be mapped back to the raw `\x1f`,

   so that the `toggle_keymap` (raw bindings at `vsc.py:102`, `vim.py:113`) for both vsc/vim key bindings works on all legacy terminals;

2. `key_name("\x1f")` returns `<ctrl-/>`, eliminating garbled output in the help panel.



## Implementation Steps



### Step 1.1　Add entry to `_CTRL_PUNCT`



File `yate/keyproto/legacy.py` (originally `yate/editor_view/keys.py`, already re-packaged per the 2026-09-28 review), then lines 12-14 (current):



```python

# Ctrl+punctuation raw bytes. Ctrl+/ is 0x1F (the vsc keymap's keymap

# toggle); without this entry Textual's "ctrl+/" could never reach it.

_CTRL_PUNCT = {"[": 0x1B, "\\": 0x1C, "]": 0x1D, "/": 0x1F}

```



Changed to:



```python

# Ctrl+punctuation raw bytes. Ctrl+/ is 0x1F (the vsc keymap's keymap

# toggle); without these entries it could never reach it -- legacy

# terminals deliver \x1f as Textual's "ctrl+underscore", kitty CSI-u

# ones as "ctrl+slash", so both spellings must map to the same byte.

_CTRL_PUNCT = {"[": 0x1B, "\\": 0x1C, "]": 0x1D, "/": 0x1F, "underscore": 0x1F}

```



### Step 1.2　Add display alias to `KEY_ALIASES`



File `yate/keymaps/base.py`, lines 83-84 (end of dict, after `"\x1b[Z": "shift-tab",`) append a line:



```python

    "\x1f": "ctrl-/",

```



(Makes `key_name("\x1f")` (L128-131) return `<ctrl-/>`.)



### Step 1.3　Test assertions



- In `tests/test_app_textual.py`, `test_ctrl_and_alt` (L70, next to the existing L74 `ctrl+/` assertion) append:

  ```python

  assert textual_key_to_raw("ctrl+underscore") == "\x1f"

  ```

- In `tests/test_key_notation.py`: append to any nearby `key_name` assertion case:

  ```python

  assert key_name("\x1f") == "<ctrl-/>"

  ```



## Tests (run immediately after completion; only commit when all pass)



```powershell

.venv\Scripts\python.exe -m pytest tests\test_app_textual.py tests\test_key_notation.py tests\test_keymap_set.py tests\test_vim_keymap.py -q

.venv\Scripts\python.exe -m pyright yate tests

```



## Acceptance Criteria



- [ ] The 2 newly added assertions pass; the existing `textual_key_to_raw("ctrl+/") == "\x1f"` (L74) does not regress (the coexistence of both names is intentional design);

- [ ] pyright 0 diagnostics;

- [ ] Smoke test (optional): in `python -m yate`, pressing `ctrl+/` successfully toggles between vim/vsc (conhost and WT behave identically).



## Rollback



A single commit revert suffices; both tables are pure lookup entries — no state, no migration.
