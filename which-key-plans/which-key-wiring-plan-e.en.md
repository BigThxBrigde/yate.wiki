# which-key Subplan e: L3 Wiring and Built-in Tables (Editor Assembly + actions/commands + Guard Registration)

wave-3 (serial, depends on wave-2 plan-d `WhichKeyFlows` acceptance passing;
plan-a / plan-c deliverables must also be in place). Self-contained task brief.

**Cross-architecture-boundary subplan**: triggers R9 / R11 / R5 / R7 / §三.8, see clause mapping at end.

## Inputs (Investigation Facts)

- Per-keystroke refresh channel: [editor.py](../../../yate/editor.py)

  `handle_raw_key` (:698-711) dispatches then always calls `refresh_ui()` (:561-567) →

  `_refresh_chrome` (:578-582); but `handle_key` (:592-696) has the

  `try_window_prefix` hit branch (:656-657) that directly `return True` without refreshing.

- L2 component mount point: `#bottom` Vertical composition point [editor.py](../../../yate/editor.py)

  :466-470; attribute declaration area :336-370; status_bar construction inside `_build_widgets` :156-159;

  tail of `_build_pane_stack` `ed.explorer_tree.window_prefix = ...` (near :313,

  window_flows already exists).

- Built-in table landing points: [actions.py](../../../yate/actions.py) `populate` (:26,

  help at :226), [commands.py](../../../yate/commands.py)

  `register_commands` (:156, `list-extensions` report mode at :457).

- Report output channel: [overlay_flows.py](../../../yate/flows/overlay_flows.py)

  `show_output(title, text)` (:108-111) → `OutputScreen` ([modals.py:102](../../../yate/editor_view/modals.py)).

- Architecture guard registration surface: [test_architecture.py](../../../tests/test_architecture.py)

  `UI_FROZEN_FILES` (:196-252), the test assertion comment for flows key count is at :799-803

  (sync the number after registration).

- §三.8 integration checklist steps 2-5 (class attribute / factory construction / assembly order comment / R11 registration)

  are all within this plan's `editor.py` and `test_architecture.py` surfaces; step 1 naming and

  the module body were landed with plan-d, step 6 rule checklist sync belongs to plan-f.

## Goals

1. `Editor` assembles panel and flow: attribute declaration, `_build_widgets` constructs panel (id=

   `which-key`, R9), `_build_pane_stack` constructs `WhichKeyFlows`, compose into

   `#bottom`, per-key refresh + ctrl+w branch extra refresh (§三.8 steps 2-4).

2. Built-in table registers `toggle_whichkey` action and `:check-keys` command (R5/R7).

3. Architecture guard registers `flows/whichkey_flows.py`'s editor_view frozen coupling (R11,

   §三.8 step 5), including negative exercise.

4. Full gate green again (pyright + full pytest + 35 architecture guards with no `-k`) and manual smoke.

## Non-Goals

- Do not modify `EditorView` / `statusbar.py` (panel independent of status bar, R14 exception surface not expanded);

- Do not modify `flows/whichkey_flows.py` (plan-d exclusive) and panel component (plan-c exclusive);

- Do not add Protocol / shared context types; do not add yaterc config items;

- Do not write rule text / manual (belongs to plan-f).

## Exclusive File List

| File | Action |

|---|---|

| `yate/editor.py` | Modify (import / attribute / two constructions / composition / two refreshes, ~7 small spots) |

| `yate/actions.py` | Modify (+1 registration) |

| `yate/commands.py` | Modify (+1 registration) |

| `tests/test_architecture.py` | Modify (whitelist +1 key, comment count sync) |

## Specific Changes

### 1. [editor.py](../../../yate/editor.py) — Seven Small Spots

1a. Import area (:47 flows group): `from yate.flows.whichkey_flows import WhichKeyFlows`;

`from yate.editor_view.whichkey import WhichKeyPanel`.

1b. Attribute declaration area (near :355, after status_bar):

`which_key_panel: WhichKeyPanel`, `whichkey: WhichKeyFlows`.

1c. `_build_widgets` (after status_bar construction at :156-159):

`ed.which_key_panel = WhichKeyPanel(id="which-key")` (R9: id passed by Editor).

1d. Tail of `_build_pane_stack` (after :313 `ed.explorer_tree.window_prefix = ...`,

window_flows already exists):

```python

ed.whichkey = WhichKeyFlows(

    keymaps=ed.keymaps,

    window_pending=lambda: ed.window_flows.window_pending,

    panel=ed.which_key_panel,

    message=ed.message,

)

```

1e. `Editor.__init__` assembly order comment (§三.8 step 4, append one line per existing comment format,

noting whichkey depends on keymaps / window_flows / which_key_panel being ready).

1f. Composition (:466-470): first `yield self.which_key_panel` inside `#bottom`

(above statusbar, above prompt).

1g. Two refresh hooks:

- `_refresh_chrome` (:578-582) append `self.whichkey.refresh()`;

- ctrl+w hit branch in `handle_key` (:656-657) changed to

  `if self.window_flows.try_window_prefix(event):`

  &nbsp;&nbsp;`self.whichkey.refresh()` / `return True` (indent per existing style).

### 2. [actions.py](../../../yate/actions.py) — next to help registration in `populate` (:226)

```python

reg("toggle_whichkey", lambda ctx: editor.whichkey.toggle(),

    "Toggle the which-key panel")

```

### 3. [commands.py](../../../yate/commands.py) — inside `register_commands`

(near `list-extensions` :457, same area)

```python

def _check_keys(args: str) -> None:

    editor.overlays.show_output("key conflicts", editor.whichkey.conflicts_report())



reg("check-keys", _check_keys, "report key binding conflicts")

```

### 4. [test_architecture.py](../../../tests/test_architecture.py) — Two Spots

- `UI_FROZEN_FILES` (:196-252) append:

  `"flows/whichkey_flows.py": {"yate.editor_view", "yate.editor_view.whichkey"}`;

- :799-803 assertion comment's flows key count "nine" changed to "ten" (and check whether

  this test case embeds a count assertion; if so sync to the actual key count).

## Acceptance Commands (worktree venv)

```text

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q --cov-fail-under=0

.venv\Scripts\python.exe -m pyright yate/ tests/

.venv\Scripts\python.exe -m pytest tests/ -q --cov-fail-under=0

```

Pass criterion: all three commands exit code 0 (pyright strict zero diagnostics; 35 architecture guards all green,

no `-k` exclusion, `test_collaborators_keep_widget_coupling_frozen` carries the new whitelist key).

Guard negative exercise (done by executor): temporarily delete whitelist key → architecture test red → green after restore.

Manual smoke (UI, cannot automate): `.venv\Scripts\python.exe -m yate` open text →

under vim keymap press `d`: panel appears above status bar and lists `dd` / `d{motion}`;

disappears after `esc`; `<f9>` pins the full table, press again to dismiss; under vsc press `<ctrl+w>` (vim only,

vsc should have no auto-popup), `<f9>` pins the grouped full table; `:check-keys` pops up report overlay.

## Architecture Clause Mapping

| Clause | Touched | Disposition / Guard |

|---|---|---|

| R9 | New widget id `#which-key` | `Editor` passes id; style component self-held (`#statusbar` precedent, tcss delivered by plan-c); outer `app.tcss` needs no change; rule R9 checklist writeback follows plan-f |

| R11 | flows adds editor_view import | `UI_FROZEN_FILES` registered in this plan; guard `test_collaborators_keep_widget_coupling_frozen` (includes negative exercise) |

| R5/R7 | action / command go through built-in tables | `actions.py` / `commands.py` each +1 registration, outer load path unchanged; guards `test_editor_does_not_import_action_tables` / `test_shell_loads_the_builtin_tables` |

| §三.8 | flow module integration | steps 2-4 (class attribute / factory / order comment) + step 5 (whitelist) in this plan; guards `test_flow_modules_hold_no_app_handle` / naming guard |

## Risks and Rollback

- R11 whitelist missing registration / comment count not synced → acceptance command 1 intercepts directly.

- ctrl+w branch extra refresh may double-refresh (raw path already refreshed): idempotent rendering, no correctness risk;

  existing `handle_key` regression cases covered by full pytest.

- `<f9>` unreachable on some terminals: action name and `:check-keys` command are dual-channel redundancy;

  noted in manual (plan-f).

- Rollback: revert `editor.py` seven small spots one by one (1 import / 1 attribute / 2 constructions / 1 order comment /

  1 composition / 2 refreshes) + delete one section from each of the two tables + remove whitelist key; `git checkout --

  yate/editor.py yate/actions.py yate/commands.py tests/test_architecture.py`

  returns to wave-2 state (`whichkey_flows.py` becomes consumer-less dead code, may be kept or

  rolled back with the wave).
