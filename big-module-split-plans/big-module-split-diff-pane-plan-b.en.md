# Wave b: diffview → diff_pane (issue IKK5F7)



## Goal



`yate/editor_view/diffview.py` (1035 lines) is split into:



- New `yate/editor_view/diff_pane.py` (~490 lines):

  - Pure data / pure computation: `PaneDiffState` (orig. 79–94), `_BADGES` (203–209),

    `_TINTS` (211–218), `_line_background` (221–230), `_in_spans` (507–509);

  - Edit-key table region (97–195): `_undo`, `_vim_arm_dd`, `_vim_insert_at`,

    `_vim_append_at`, `_vim_open_below`, `_vim_word_end`, `_vim_inert`,

    `_VSC_EDIT_KEYS`, `_VIM_EDIT_KEYS`, `_VIM_INSERT_KEYS`;

  - Widget: the entire `DiffPane` class (233–504, including the `PaneChanged` message, theme subscription,

    `render_line`, edit-key dispatch, `_reveal_cursor`).

- `diffview.py` slimmed down (~600 lines): docstring rewritten from a screen perspective; retain

  `MAX_DIFF_LINES` (65–70, depended on by overlay_flows), `RECOMPUTE_DEBOUNCE_SECONDS`

  (72–76), `_2WAY_ROLES`/`_3WAY_ROLES` (516–517), the entire `DiffScreen` class

  (520–1035, file is 1035 lines total).



## import Direction (acyclic)



`diffview.py → from .diff_pane import DiffPane, PaneDiffState` (one-way).

`diff_pane.py` depends on textual/rich + `yate.editor_core.{buffer,document,

textobjects}` + the same package's `.theme` / `.scrollbars`; it does not import `yate.editor` /

`yate.app` (R3 ✓); `asyncio`, `yate.editor_core.diff`,

`yate.keymaps` are no longer needed (only the screen uses them).



## External import Surface Sync (4 sites for DiffPane)



`tests/test_diffview.py`, `tests/test_diff_integration.py`,

`tests/test_command_path_args.py`, `tools/smoke_test/scenarios/diffview.py`

change to import `DiffPane` from `yate.editor_view.diff_pane` (paths for `DiffScreen` /

`MAX_DIFF_LINES` unchanged). Verify the module list at `tests/test_architecture.py:168`

and the comment at `yate/resources/diff-view.tcss:2`.



## Architecture Guard



No new `editor_view` import surface (internal split within the same package), `UI_FROZEN_FILES` unchanged;

the existing frozen entry `yate.editor_view.diffview` in `flows/overlay_flows.py`

(`tests/test_architecture.py:165–173`, overlay_flows only takes `DiffScreen` /

`MAX_DIFF_LINES`, both of which stay in diffview.py) has been verified to need no change.



## Rule-Side Sync



- Remove `editor_view/diffview.py` from the line-count guard exemption set (`tests/test_architecture.py`);

- Synchronously remove the `editor_view/diffview.py` entry from the exemption list in `.trae/rules/architecture-boundaries.md` §三.7.



## Acceptance Commands



```powershell

.venv\Scripts\python.exe -m pyright yate/editor_view/

.venv\Scripts\python.exe -m pytest tests/test_diffview.py tests/test_diff_integration.py tests/test_command_path_args.py tests/test_architecture.py -q

```



## Estimate



`diff_pane.py` ~490; `diffview.py` ~600.
