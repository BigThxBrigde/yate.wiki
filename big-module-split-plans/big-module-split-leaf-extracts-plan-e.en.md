# Wave e: Leaf-package extraction of words + palette + keys (issue IKK5F7)


## Goal 1: `editor_core/buffer.py` (888) → `words.py`


- Add `yate/editor_core/words.py` (~85 lines): relocate `_WORD_CHARS` (38),
  `_is_word`, `next_word_start`, `prev_word_start`, `word_end`, `word_span`
  (46–109); depends only on `re`, zero in-yate dependencies (L0 leaf retained).

  Independent consumers: `textobjects.py` (5 sites), `keymaps/vim.py`,
  `flows/mouse_flows.py`, `tests/test_editor_core.py` reference these free functions directly.

- `buffer.py` (~822 lines, still >800 → maintain A11 single-responsibility exemption and update line count):
  add to the header

  `from yate.editor_core.words import next_word_start, prev_word_start, word_end`

  —— there are empirically 4 word-function call sites within `buffer.py` (`delete_back`→`prev_word_start`
  (:578), `delete_forward`→`word_end` (:598), `move_left`→
  `prev_word_start` (:609), `move_right`→`next_word_start` (:625)),
  not dead code; `word_span` is consumed only externally and is not invoked by the buffer body.

  **`MAX_UNDO_STEPS` (40–43) belongs to undo responsibility and stays in buffer.py**.

- import updates (clean approach, no re-exports left behind): `editor_core/textobjects.py`,
  `yate/keymaps/vim.py`, `yate/flows/mouse_flows.py`,
  `tests/test_editor_core.py` change imports to come from `yate.editor_core.words`.


Rationale: `word_span` has zero coupling with the buffer body (does not touch `_Snapshot`/`_Edit`/
`TextBuffer`); the word functions are stateless pure functions whose consumers are in textobjects/vim/
mouse_flows (inside buffer only 4 motion/deletion methods call them), forming an A11 responsibility block that must be split.


## Goal 2: `editor_term/emulator.py` (861) → `palette.py` + `keys.py`


- Add `yate/editor_term/palette.py` (~50 lines): `type RGB` (28), `_ANSI_16`
  (41–47), `_hex_rgb` (50–52), `ANSI_16_RGB` (55–56), `palette_color`
  (59–74); zero in-project dependencies.

- Add `yate/editor_term/keys.py` (~80 lines): `_NAMED` (105–118), shared-table
  comments (120–123), `key_to_terminal` (126–168); depends on
  `yate.keyproto.legacy` (consistent with the original direction, no cycle).

- `emulator.py` (~775 lines): retain `Cell`, `_char_width`, state constants,
  `ResponseFn`, `MAX_SCROLLBACK`, and the entire `TerminalEmulator` class; change the header to
  `from .palette import ANSI_16_RGB, RGB, palette_color` and
  `from .keys import key_to_terminal`.

- `editor_term/__init__.py`: the re-export of `key_to_terminal` is changed to come from `.keys` (line count unchanged).

- Sync tests: in `tests/test_terminal_emulator.py`, `ANSI_16_RGB`,
  `palette_color` are imported from `yate.editor_term.palette`.


Rationale: the palette and key mapping are independent responsibilities unrelated to the VT state machine (input mapping vs. output parsing are the two opposing responsibilities declared in the docstring); the class body (185–861) with 20+ methods shares the same set of mutable state, maintaining the A11 state-machine singleton exemption.


## Architecture guard


All are internal splits within L0 leaf packages, adding no new UI dependencies.


## Rule-side sync


- Line-count guard exemption set (`tests/test_architecture.py`): remove
  `editor_term/emulator.py`; `editor_core/buffer.py` keeps its exemption,
  with the line count updated to the post-split measured value;

- `.trae/rules/architecture-boundaries.md` §三.7 exemption list sync: remove the
  `editor_term/emulator.py` entry, update the registered line count for `editor_core/buffer.py`.


## Acceptance commands


```powershell

.venv\Scripts\python.exe -m pyright yate/editor_core/ yate/editor_term/

.venv\Scripts\python.exe -m pytest tests/test_editor_core.py tests/test_terminal_emulator.py tests/test_terminal.py tests/test_vim_keymap.py tests/test_app_mouse.py -q

```


`tests/test_app_mouse.py` covers the import update of `flows/mouse_flows.py`
(double-click selection goes through `word_span`, the import source at `mouse_flows.py:18` is changed to
`yate.editor_core.words`).


## Estimate


`words.py` ~85; `buffer.py` ~822 (exempt); `palette.py` ~50; `keys.py` ~80;
`emulator.py` ~775.
