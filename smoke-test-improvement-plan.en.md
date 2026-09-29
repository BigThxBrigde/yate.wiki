# Smoke Test Improvement Plan

> **Implementation status (verified 2026-09-22): ✅ Implemented.**
>
> - The skeleton has been split per Task 3: under `tools/smoke_test/`,
>   `cli.py` / `report.py` / `baselines.py` / `harness.py` / `testsuite.py`
>   + `scenarios/` (`core` / `edit` / `search` / `files` / `panes` / `explorer` /
>   `view` / `integration` / `regression` / `stress` / `aliases` / `_base`);
>   `scenarios/__init__.py` aggregates each module's `SCENARIOS` and re-exports them.
> - `smoke_baselines/` is committed (as `*.json`); the CLI supports the
>   `--tag` / `--scenario` /
>   `--coverage` / `--json` / `--no-invariant` / `--repeat` / `--seed` /
>   `--svg*` / `--skip-slow` / `--no-color` / `--width` / `--quiet` /
>   `--fail-only` / `--report` options.
> - The product defect from Task 1 has been fixed: the vim keymap now supports
>   `ctrl+/` to switch back to vsc; scenario entry points now use
>   F5 (`:` is not a bound key in vsc mode).
> - The total number of scenarios is about 59 (including the R regression group and
>   the S stress group), and the global invariant hook is wired in.

## Differences from the current implementation (write-back, 2026-09-22)

- **The §Status Inventory section is outdated**: `theme_switch` / `help_modal` now use the F5 entry point,
  `keymap_toggle` has been fixed; the baseline directory **now exists** (**verified 2026-09-28: the path is
  `tools/smoke_test/smoke_baselines/`, not `tools/smoke_baselines/`; it now holds 63 `.json` files**,
  previously recorded as 62), and `compare` no longer necessarily prints `no baselines`.
- **Report rendering**: no longer concentrated in `testsuite.py::_print_table` (lines 232–249);
  it has been split out to `tools/smoke_test/report.py`; `testsuite.py` keeps only main and the outward re-exports.
- **File organization** (consistent with Task 3's recommendation): `cli.py` / `report.py` / `baselines.py` /
  `harness.py` / `testsuite.py` + `scenarios/` (13 modules), with `SCENARIOS` aggregated by
  `scenarios/__init__.py` in core → feature-group → regression/stress order.
- **CLI options** are provided: `--tag` / `--scenario` / `--coverage` / `--json` /
  `--report` / `--no-invariant` / `--repeat` / `--seed` / `--svg` /
  `--svg-rows` / `--skip-slow` / `--no-color` / `--width` / `--quiet` /
  `--verbose` / `--fail-only`.
- **Scenario count**: about 59–62 `Scenario(` definitions (including the R regression group and the S stress group).

> Goal: turn `python -m tools.smoke_test` from "3 failures" into an all-green baseline, add scenarios covering high-frequency user paths, and turn the PASS/FAIL report into a colorful, at-a-glance readable report.

---

## Status Inventory

Current output of `python -m tools.smoke_test run` (measured):

```
type_save_find  PASS
file_palette    PASS
keymap_toggle   FAIL (1)
  [XX] back_to_vsc: expected='vsc' actual='vim'
theme_switch    FAIL (1)
  [XX] latte_theme: expected='latte' actual='mocha'
help_modal      FAIL (1)
  [XX] modal_open: expected=2 actual=1

Total: 16 ok, 3 fail     (exit 1)
```

- 5 scenarios / 19 checks in total, with 3 failures.
- `tools/smoke_baselines/` **does not exist**; the `compare` subcommand currently always prints `no baselines` and exits with 2.
- Report rendering is concentrated in `tools/smoke_test/testsuite.py::_print_table` (lines 232–249), plain `print` with no color, no summary, and no timing.

---

## Task 1: Fix the 3 Failing Smoke Tests

### 1.1 `theme_switch` / `help_modal` — `:` is not a bound key in vsc mode

**Root cause (located, not guessed):**

`yate/keymaps/vsc.py:88-91` carries an explicit comment:

```python
# NOTE: ":" is intentionally not bound in vsc mode - it is typed
# literally. Reach the ex command line with F5 (or the command
# palette via alt+shift+p).
_k("<f5>", "command_prompt", "Ex command line (:w :q :e :! ...)", VIEW),
```

Lines 157 and 176 of the smoke script use `await pilot.press("colon")` to try to reach the command line; in vsc mode `:` is only inserted into the buffer as a literal character, and the subsequent `theme latte` / `help` also land in the buffer, while `enter` just inserts a newline — the command is never executed, so the theme stays `mocha` and the modal never opens.

The manual `yate/resources/manual.en.md:328` likewise states that "`:` is not a vsc-mode binding".

**Measured evidence** (temporary probe script, since deleted):

```
prompt mode: command                 # prompt_bar.active_mode after F5
theme after :theme latte: latte      # F5 → "theme latte" → enter takes effect
stack after :help: 2                 # F5 → "help" → enter → HelpScreen
```

**Fix:** Change the entry key for these two scenarios from `colon` to `f5` (the command text stays without a leading `:` — `PromptBar` displays the `:` prefix itself, and the typed content is the command name).

```python
# theme_switch
await pilot.press("f5")          # was: await pilot.press("colon")
await pilot.pause()
for ch in "theme latte":
    await pilot.press(ch)
```

Same for `help_modal`. `_type_save_find` uses `ctrl+f` (`find` is bound) and is unaffected; if a vim scenario is added later, `:` is the legitimate entry point in vim mode (`yate/keymaps/vim.py:392`).

**Verification:** `python -m tools.smoke_test run --scenario theme_switch --scenario help_modal` → both PASS.

---

### 1.2 `keymap_toggle` — the vim keymap lacks a `ctrl+/` binding, so the toggle is one-way

**Root cause (located):**

- `yate/keymaps/vsc.py:99`: `_raw("\x1f", "toggle_keymap", "Toggle vsc/vim keymap (ctrl+/)", VIEW)` — the vsc side has the binding.
- `yate/keymaps/vim.py`: the whole file contains neither `\x1f` nor `toggle_keymap` (grep only hits vsc.py).
- vim's `handle_key` (`vim.py:107`) only consults the binding table for `_FUNCTION_KEYS` (F1–F12); all other keys go through normal-mode dispatch; `\x1f` is not a printable character and ends up silently ignored.

**Measured evidence:** the first `ctrl+/` → `vim`; the second `ctrl+/` → still `vim`; switching back works with `:vsc`.

This contradicts the manual's `manual.zh.md:242` / `manual.en.md:256` claim that "`Ctrl+/` toggles between the two keymaps" — **this is a product defect, not a test bug**, so the recommended fix is to the product, not the test.

**Fix (option A recommended):** add a raw-key branch at the top of `yate/keymaps/vim.py::VimKeymap.handle_key`, and add a help entry in `build_bindings()` (the F1 panel shares that table with `lookup`; `\x1f` is not a single character, so it cannot conflict with normal-mode single-key commands).

```python
def handle_key(self, ctx: ActionContext, key: str) -> bool:
    if key == "\x1f":                     # ctrl+/ : back to vsc
        self.pending = ""
        self.count_str = ""
        ctx.app.toggle_keymap()
        return True
    if key in _FUNCTION_KEYS:
        ...
```

```python
# end of build_bindings() (HLP category)
KeyBinding("\x1f", "toggle_keymap", "Toggle vim/vsc keymap (ctrl+/)", HLP),
```

The `toggle_keymap` action is already registered at `yate/actions.py:168`, and `YateApp.toggle_keymap()` is at `app.py:584`, so it can be called directly.

**Option B (not recommended):** change the scenario's second assertion to switch back with the `:vsc` command (verified to work). This makes the test green but masks the defect that "the bidirectional switch promised by the manual is actually one-way".

**Verification:**

1. `python -m tools.smoke_test run --scenario keymap_toggle` → 3/3 PASS.
2. Add a `tests/` case: build the vim keymap → dispatch `\x1f` → assert `app.keymap_name == "vsc"` (put it in `tests/test_app_textual.py`, in the same style as the existing headless tests).
3. `pytest -q` shows no regressions.

---

## Task 2: Massively Expand Smoke Scenarios (5 → about 59)

The existing 5 scenarios only cover "type/save/find", "quick open", "keymap toggle", "theme", and "help modal"; editing semantics, selection, replace, splits, the file tree, the command palette, quit guards, and other main paths are entirely blank. Fill the gap with **54 new scenarios** by feature area (P0 27 / P1 21 / P2 6), of which two groups are set aside specifically to "guard stability":

- **R group (regression guard)**: pin each historical fix recorded in `.trae/documents/` to a smoke test to prevent regressions.
- **S group (stability and invariants)**: stress / boundary / random keypresses, plus a set of **global invariant checks run automatically for every scenario**.

### 2.1 Tagging

Add a `tags: tuple[str, ...]` field to `Scenario`, working with the `--tag` filter added in Task 3, so you can run only one feature area (e.g. `run --tag explorer`) or only the regressions (`run --tag regression`). Tag set: `edit` / `select` / `search` / `files` / `panes` / `explorer` / `command` / `view` / `integration` / `regression` / `stress`.

### 2.2 Scenario List

**A. Editing and history `edit`**

| # | Scenario | P | User path | Key assertions |
|---|---|---|---|---|
| A1 | `undo_redo` | P0 | type → `ctrl+z` → `ctrl+y` | `buffer.lines` back to original / restored again; `doc.modified` |
| A2 | `duplicate_delete_line` | P0 | `ctrl+d` duplicate line, `ctrl+shift+k` delete line | line count, first-line content |
| A3 | `move_line_block` | P0 | `alt+↑` / `alt+↓` move lines | the two lines swap order |
| A4 | `indent_outdent` | P0 | `ctrl+]` indent, `shift+tab` outdent | leading-space count |
| A5 | `join_lines` | P0 | `ctrl+j` join lines | line count -1, joined text |
| A6 | `clipboard_roundtrip` | P0 | selection `ctrl+c` → move → `ctrl+v`; whole line `ctrl+x` | `buffer.selected_text()`, `has_selection()`, pasted text |
| A7 | `word_motion_bounds` | P1 | `ctrl+←/→` word motion, `home/end`, `ctrl+home/end` | `buffer.cursor` row/col |
| A8 | `autoindent_newline` | P1 | enter on indented line keeps indent, `tab` insert | new line's prefix spaces |
| A9 | `vim_modal_editing` | P0 | `:vim` → `i` insert → `esc` → `dd` → `:w` | buffer content, vim mode enum, written file |

**B. Selection `select`**

| # | Scenario | P | User path | Key assertions |
|---|---|---|---|---|
| B1 | `selection_extend_clear` | P1 | `shift+←` extend → `esc` clear | `has_selection()` True→False, `selected_text()` |
| B2 | `select_all_indent` | P1 | `ctrl+a` select all + indent | all lines indented, `anchor` cleared |

**C. Search / replace / go-to `search`**

| # | Scenario | P | User path | Key assertions |
|---|---|---|---|---|
| C1 | `find_next_prev_wrap` | P0 | `ctrl+f` find, `f3` next, wrap around | `search.query`, `search.index` wrap |
| C2 | `replace_single_all` | P0 | `f4` two-stage input (find string / replace string), single + all | `buffer.lines` after replace |
| C3 | `goto_line_two_ways` | P0 | `ctrl+g` go-to-line and `:42` | `buffer.cursor[0]` |
| C4 | `find_backward` | P1 | `?` backward find (`find_back` mode) | `search.matches` hit direction, `index` |

**D. Files / tabs / quit `files`**

| # | Scenario | P | User path | Key assertions |
|---|---|---|---|---|
| D1 | `open_path_prompt` | P0 | `ctrl+o` type a path to open | `doc.name`, `doc.path` |
| D2 | `save_as_flow` | P0 | `:w other.txt` save as | new file exists, `doc.path`/tab name updated, `modified=False` |
| D3 | `new_buffer_close_tab` | P0 | `ctrl+n` new → `ctrl+w` close | `len(app.docs)`, `doc_index` converges |
| D4 | `tab_cycle` | P0 | `ctrl+pgdn/pgup` between two files (or `:bn/:bp`) | `doc_index`, `doc.name` alternate |
| D5 | `welcome_screen` | P0 | welcome page started without a target | buffer is the welcome content, no path |
| D6 | `quit_guard_wq` | P0 | dirty buffer `:q` blocked → `:wq` save-and-quit / `:q!` force quit | still running + warn message when blocked; after `:wq` written to disk and exits |
| D7 | `filetype_override` | P0 | `.py` auto-detected → `:set filetype=md` → `auto` restore | `doc.filetype`, `filetype_override`, `app.mode_label()` |

**E. Splits `panes`**

| # | Scenario | P | User path | Key assertions |
|---|---|---|---|---|
| E1 | `split_vs_sp_only` | P0 | `:vs` / `:sp` / `:only` / `:close` | `app.panes.leaf_count` 1→3→1 |
| E2 | `split_with_file` | P1 | `:vs other.txt` split and open the given file | leaf count, active document name |
| E3 | `pane_focus_window_keys` | P1 | `ctrl+w` + arrows / `ctrl+w` combos to move focus | focused leaf changes, hint when single pane |

**F. File tree `explorer`**

| # | Scenario | P | User path | Key assertions |
|---|---|---|---|---|
| F1 | `explorer_visibility_focus` | P0 | `ctrl+b` toggle visibility, `ctrl+e` focus, `ctrl+1` back to editor | `explorer_tree` visibility, focused widget |
| F2 | `explorer_crud` | P0 | prompt three stages: create file / rename / delete | on-disk file existence, `app.docs` path sync, tree refresh |
| F3 | `explorer_delete_open_folder` | P0 | delete a folder containing an open tab | tab is closed, `app.docs` converges (**covers the just-fixed LSP `didClose` path**) |
| F4 | `explorer_hidden_toggle` | P1 | `:set show_hidden=on` | `workspace.show_hidden` and tree node count change |

**G. Commands / modals / appearance `command` `view`**

| # | Scenario | P | User path | Key assertions |
|---|---|---|---|---|
| G1 | `command_palette_run` | P0 | `alt+shift+p` fuzzy-select a command and run it | palette open/close, command takes effect (e.g. theme name changes) |
| G2 | `theme_switch_invalid` | P0 | `:theme` no-arg listing, `:theme nope` invalid name | no switch on invalid input, and an error message |
| G3 | `command_history_recall` | P1 | arrow keys on the command line recall history | `prompt_bar` input value |
| G4 | `manual_changelog_modals` | P1 | `F8` manual, `:changelog` | `screen_stack` 2 → 1 (restored after going back) |
| G5 | `set_options_matrix` | P1 | `:set keymap/theme/show_hidden/terminal_height`, including invalid values | each option takes effect, invalid values only warn and don't apply |
| G6 | `status_mode_label` | P1 | status bar label on vim mode switches | `app.mode_label()` text changes with the mode |

**H. Integration / boundary `integration` (P2, verify determinism first before including)**

| # | Scenario | User path | Notes |
|---|---|---|---|
| H1 | `shell_command_output` | `F2` runs `python -c "print(...)"` with an output overlay | Windows has no `echo` executable; use `sys.executable` uniformly |
| H2 | `terminal_panel_toggle` | `` ctrl+` `` toggles the integrated terminal | spawns a subprocess, slow and platform-dependent; may be tagged `slow` |
| H3 | `diagnostics_empty_state` | `:diagnostics` behavior with LSP off | assert the empty-state text, without depending on a real server |
| H4 | `large_file_scroll` | 2000-line file, `page_down` paging | assert the viewport top advances, avoid asserting concrete rendering |

### 2.3 Coverage Matrix (scenario group → modules under test)

| Scenario group | Main coverage |
|---|---|
| A / B | `editor_core/buffer.py`, `keymaps/vsc.py`, `keymaps/vim.py` |
| C | `editor_core/search.py`, the find/replace flow in `app.py` |
| D | `app.py` (save/quit/docs/tabs), `editor_core/document.py`, `editor_syntax/` |
| E | `editor_view/panes.py`, pane commands in `app.py` |
| F | `app_features/explorer.py` (including the just-fixed LSP `didClose`), `editor_view/explorer.py` |
| G | `app_features/commands.py`, `editor_view/commandline.py`, `palette.py`, `manual.py`, `editor_view/theme.py` |
| H | `app_features/terminal.py`, `diagnostics.py`, `editor_view/editor.py` |

### 2.4 Authoring Conventions

- Everything runs headless under `pilot.run_test()`, never touching a real terminal.
- Disable side effects: `YATE_PYTHON_LSP=off` (already `setdefault` at the top of the testsuite), no font installation, no network; shell/terminal scenarios are limited to P2 and use `sys.executable -c`.
- Only use `pilot.pause()` to advance; never gamble on timing with `sleep`; where async completion must be awaited, use a polling helper (reuse the `wait_until` at `tests/test_app_textual.py:32`).
- Assertions always read app state (`app.doc` / `app.buffer` / `app.docs` / `app.panes` / `app.search` / `app.prompt_bar` / `app.screen_stack` / `theme.active()`); screenshots are only for svg baselines.
- Target < 3s per scenario, < 60s for the whole suite; `pause()` after every keypress.
- Each scenario owns an exclusive `tmp` subdirectory, with fixed file names and contents (avoiding baseline impact from path sorting/timing).
- **Global singleton state must be restored**: theme, keymap, `show_hidden`, etc. must be explicitly reset at scenario end (the existing `theme_switch` already does this), otherwise results depend on execution order.

### 2.5 Implementation Notes

1. Write each scenario as `async def _xxx(tmp: Path) -> ScenarioResult`, reusing the `Check(label, expected, actual)` + `_snapshot(app, tmp)` structure.
2. Add a `tags` field to `Scenario` and append scenarios to `SCENARIOS` (`testsuite.py:189`); once the scenario count grows, split them into `scenarios/` submodules by tag (see the file split in Task 3).
3. After everything is added, run `python -m tools.smoke_test snapshot` once to generate baseline `*.json` files.
   **(verified 2026-09-28)** the baseline directory is now **`tools/smoke_test/smoke_baselines/`**
   (the default output directory is exactly `baselines.default_baseline_dir()`), committed, currently **63** `.json` files;
   you can also specify another one with `--outdir DIR`.
4. Command names follow the registry at `yate/app_features/commands.py:67-278` (`w/write`, `q/quit`, `q!`, `wq`, `e/edit`, `sp/split`, `vs/vsplit`, `only`, `close`, `bn/bp`, `bd`, `set`, `theme`, `filetype`, `help`, `manual`, `changelog`, `explorer`, `diagnostics`…), and action names follow `yate/actions.py:64-168`, to avoid inventing them.

### 2.6 R Group: Regression Guard `regression` (prevent historical fixes from regressing)

The fixes accumulated in `.trae/documents/` are all real pits that were stepped in, yet **none of them is covered by a smoke test** — nothing catches it if broken again. Pin each one:

| # | Scenario | P | Fix being guarded | User path and assertions |
|---|---|---|---|---|
| R1 | `regress_wq_multi_tab` | P0 | `wq-safety-plan` (multi-tab dirty buffers silently dropped) | two tabs, save only the current tab, then `:wq` → **must not quit**; assert still running, `len(app.docs)` not lost, warn message present |
| R2 | `regress_unicode_save` | P0 | `wq-safety-plan` (`UnicodeEncodeError` not caught → process termination) | save a buffer containing characters not representable in the current encoding → assert the app did not crash, `doc.modified` still True, error message present |
| R3 | `regress_typing_flicker` | P0 | `typing-flicker-debounce-plan` + `highlight-comment-flicker-plan` | type 20 characters in a row → assert the highlight token cache does not decolor the whole screen after a keystroke (`_tokens_for` non-empty, `content_version` monotonic) |
| R4 | `regress_split_panes` | P0 | `split-panes-plan` | leaf count and focus stay stable after `:vs`/`:sp`/`:only` (different angle from E1: here we assert **focus and document binding** do not cross wires) |
| R5 | `regress_tab_click` | P1 | `scrollbar-tab-click-plan` | clicking an inactive tab on `#tabbar` switches documents (first confirm `pilot.click()` works in this Textual version) |
| R6 | `regress_overlay_theme` | P1 | `overlay-theme-consistency-plan` | switch to latte, then open F1/F8/the output overlay; assert the modal tokens come from the same source as the main theme |
| R7 | `regress_completion_staleness` | P1 | `completion-staleness-check-plan` | trigger completion then keep typing → no popup / no acceptance of stale items (uses the buffer-words path when LSP is off) |
| R8 | `regress_diagnostics_cmd` | P1 | `diag-command-plan` | with LSP off, `:diagnostics` does not crash and gives an empty-state hint |
| R9 | `regress_theme_expansion` | P1 | `themes-expansion-plan` | iterate `theme.available()`, switch through each and restore; assert no exceptions and the final state is mocha |

> The R group's value is not "testing a few more paths" but **turning incidents into assertions**: every time a historical fix is added, add a row to this table. Suggested to keep a separate `HISTORY_FIXES` comment outside `tests/`, noting the plan document each row corresponds to, for easy backtracking.

### 2.7 S Group: Stability and Invariants `stress`

| # | Scenario | P | User path | Assertions |
|---|---|---|---|---|
| S1 | `stress_key_fuzz` | P1 | fixed-seed pseudo-random 200 keypresses (printable characters + a few editing keys) | app still running, buffer savable, cursor legal, no uncaught exceptions |
| S2 | `stress_many_tabs` | P1 | open 20 files in a row then close them one by one | `app.docs` converges to 1, `doc_index` legal, nothing left over |
| S3 | `stress_rapid_toggles` | P1 | rapidly toggle theme / keymap / file tree 10 times each | final state consistent (theme mocha, keymap vsc, tree visibility restored), no exceptions midway |
| S4 | `stress_reopen_same_file` | P1 | open → modify without saving → close → reopen | reads the disk content, not memory leftovers |
| S5 | `stress_large_file` | P2 | 5000-line file: open → insert at end → save | line count matches disk, acceptable duration |
| S6 | `stress_long_line` | P2 | single line of 10000 characters: render + cursor movement | no crash, cursor stays in bounds |

**Global invariant hook (applies across all scenarios, including the existing 5)** — this is the highest value-for-effort step of "adding cases to guard stability":

after each scenario finishes, the runner automatically appends a set of hidden checks `assert_invariants(app)`; failing any one marks that scenario FAIL:

1. Cursor legal: `0 <= row < len(buffer.lines)` and `0 <= col <= len(buffer.lines[row])`;
2. Clean stack: in non-modal scenarios `len(app.screen_stack) == 1`;
3. No uncaught exceptions: the scenario never entered a crash state (`app.return_code is None` and nothing propagated to the pilot);
4. Global singletons restored: theme / keymap / `show_hidden` back to their pre-scenario values (the runner automatically snapshots → restores → compares);
5. Save consistency: any scenario that asserted `saved` gets one more disk read compared against `buffer.lines`;
6. Edits reversible: editing scenarios end by `undo`-ing to the bottom of the stack, asserting the initial text is reachable.

### 2.8 Coverage Measurement (turn "how much did we test" into a quantifiable metric)

Scenario count alone does not demonstrate stability. Give the runner two counting hooks:

- Wrap `app.run_command`: record every command name executed by the smoke run;
- Wrap `app.execute_action`: record every action name triggered.

The report gains `--coverage`: it prints `commands 28/33 (85%)`, `actions 24/48 (50%)`, and the **uncovered list** (against `CommandRegistry.names()` / `ActionRegistry.names()`). Goal: first reach command coverage ≥ 60% and action coverage ≥ 50%, then fill scenarios by the gaps. That way new scenarios are no longer added by feel but targeted at the gaps.

---

## Task 3: Make the Output Report Nicer and More Intuitive

### Current Cosmetic Problems

`_print_table` (`testsuite.py:232-249`) currently: plain text without color; failures and successes mixed flat with no hierarchy; `expected=.. actual=..` all printed flat; svg lines printed with `[:100]!r` repr noise; no timing, no summary, no progress; `compare`'s `MATCH/DRIFT` and diffs equally unhighlighted.

### Redesign (Rich — already pulled in by textual, no new dependency)

1. **Header overview Panel**: yate version, `python` / `textual` versions, terminal width, start time, total scenario count.
2. **Runtime progress**: `rich.progress.Progress` or `console.status(...)` showing "running 3/15 split_panes" to avoid long silent stretches.
3. **Results Table** (columns: scenario / status / checks / duration):
   - status column `✔ PASS` (green) / `✘ FAIL(1)` (red);
   - checks column rendered as `7/8`, with the cell highlighted red on failure;
   - table with `box=rich.box.SIMPLE_HEAVY`, `overflow="fold"`, so narrow terminals don't blow up the layout.
4. **Failure details expanded by default, successes collapsed**: render only failed `Check`s as two lines (`expected` / `actual`), and highlight the first differing character with a red background (`rich.text.Text` spans); successes are listed item by item only under `--verbose`, otherwise just the count.
5. **SVG line visualization**: put it in a `Panel`, sorted by y, clipped to terminal width, without `!r`; `--svg` defaults to 6 rows, and the new `--svg-rows N` makes it adjustable.
6. **Trailing summary**: total check pass rate + progress bar (`█░` or `BarColumn`), total duration, exit-code hint (explain `exit 1` in red).
7. **`compare` coloring**: `MATCH` green / `DRIFT` red; diff lines keep `+` (added, green), `-` (missing, red), `~` (drift, yellow), with `~` lines rendering baseline / current as a two-line comparison.
8. **Group subtotals**: once scenarios grow from 5 to about 42, a single table is too long — render multiple Tables grouped by `tag`, each with a subtotal row (`edit 9/9`, `explorer 4/4`), failing groups first.
9. **Coverage block**: with `--coverage`, render command/action coverage and the uncovered list as a separate section (see 2.8), highlighting the gaps for targeted scenario writing.
10. **New CLI options**: `--tag` (filter by feature area, repeatable) / `--no-color` / `--json PATH` (for CI machines) / `--quiet` / `--fail-only` / `--svg-rows N` / `--width N` / `--skip-slow` (skip P2) / `--repeat N` (run N times to detect flakiness) / `--seed N` (seed for fuzz scenarios). Keep the exit-code semantics (0 all pass, 1 has failures, 2 no baselines).
10. **Optional**: `--report out.html` uses `console.save_html()` to export an archivable colorful report.

### Code Organization (a suggestion, nearly a necessity once scenarios multiply)

`testsuite.py` is already 324 lines; adding 37 scenarios would balloon it to 1200+ lines. Split into:

```
tools/smoke_test/
  scenarios/           # one file per tag: edit.py / files.py / panes.py / explorer.py / ...
  report.py            # Rich rendering (header / grouped tables / failure details / summary)
  baselines.py         # snapshot + compare + diff
  cli.py               # argparse subcommands
  testsuite.py         # only main and outward re-exports (keeps existing import paths)
```

`python -m tools.smoke_test` and `from .testsuite import main` stay unchanged.

---

## Implementation Order (commit locally as each step completes)

**Commit convention**: follow `.trae/rules/git-commit-message.md` (`type(scope): subject`, subject and body in English); each step is an **atomic commit** — containing only that step's changes, with that step's verification run before committing; only `commit`, never `push`. This way any step that goes wrong can be precisely located and individually reverted.

| Step | Content | Verification before commit | Commit message |
|---|---|---|---|
| 1 | **Fix failures**: 1.1 switch the two scenarios to `f5`; 1.2 add the `\x1f` branch to `vim.py` + add a `tests/` case | `run --scenario keymap_toggle` 3/3; `pytest -q` all pass | `fix(smoke): reach the command line with f5 and bind ctrl+/ in vim keymap` |
| 2 | **Build the skeleton**: add `tags` to `Scenario`; split `testsuite.py` into `scenarios/ + report.py + baselines.py + cli.py`, migrating the original 5 scenarios | `python -m tools.smoke_test run` output identical to before the split; `--help` unchanged | `refactor(smoke): split harness into scenarios/report/baselines/cli and tag scenarios` |
| 3 | **Beautify the report**: Rich header/grouped tables/failure details/summary, including `compare` coloring | full `run` results unchanged; no layout blowup on an 80-column narrow terminal | `feat(smoke): render results with rich (grouped tables, failure diffs, summary)` |
| 4 | **Hooks**: global invariant checks + command/action coverage counting | existing 5 scenarios all green on invariants; deliberately breaking one thing is judged FAIL | `feat(smoke): add per-scenario invariant checks and command/action coverage` |
| 5 | **R regression scenarios** (9, prioritized before A–H) | `run --tag regression` all PASS | `test(smoke): add regression scenarios pinned to past fixes` |
| 6 | **P0 scenarios of A–H** (about 23) | grouped runs like `run --tag edit --tag files --tag explorer` all PASS | `test(smoke): add P0 functional scenarios (edit, files, panes, explorer)` |
| 7 | **P1 scenarios of A–H** (about 17) | corresponding `--tag` runs all PASS; `--repeat 3` shows no flakiness | `test(smoke): add P1 navigation, selection, option and modal scenarios` |
| 8 | **P2 integration and stress** (6) | `--skip-slow` can skip them; full run with `--repeat 3` consistent | `test(smoke): add P2 integration and stress scenarios` |
| 9 | **Wrap-up**: `snapshot` to generate baselines + `compare` re-check, update docstrings and manual | `compare` all MATCH (exit 0) | `chore(smoke): regenerate baselines and refresh harness docs` |

Additional notes:

- Step 1 touches both product code (`keymaps/vim.py`) and tests, still within **one commit**, with the body explaining "product behavior change" and "test entry fix" in two paragraphs.
- If a batch in steps 5–8 is too large (e.g. 23 P0 scenarios at once), split it further into multiple commits by tag (e.g. `test(smoke): add file and buffer scenarios` / `… explorer scenarios`), keeping each commit reviewable.
- If a step is later found to have introduced a regression, use `git revert <that step's commit>` to precisely undo it rather than stacking a fix commit on top.

## Verification Checklist

- [ ] `python -m tools.smoke_test run` → `Total: N ok, 0 fail`, exit 0
- [ ] `python -m tools.smoke_test run --scenario keymap_toggle` → 3/3
- [ ] grouped filters like `run --tag explorer` / `--tag files` work, with group subtotals in the output
- [ ] P2 integration scenarios are skipped under `--skip-slow` and don't flake in full runs (`--repeat 3` gives identical results)
- [ ] the invariant hook passes for all existing 5 scenarios (proving the hook itself has no false positives)
- [ ] deliberately break one piece of state (e.g. not restoring the theme inside a scenario) → the invariant hook judges it FAIL (proving the hook works, not just decoration)
- [ ] `--coverage` prints command coverage ≥ 60%, action coverage ≥ 50%, with an exportable uncovered list
- [ ] `pytest -q` all pass (including the new vim `ctrl+/` case)
- [ ] pyright strict with zero diagnostics (`tools` is inside the `include` at `pyproject.toml:46`)
- [ ] `snapshot` → writes baselines; then `compare` → all `MATCH`, exit 0
- [ ] full suite takes < 60s (< 3s per scenario)
- [ ] view the colorful output once each in PowerShell and a narrow terminal (80 columns), confirming no line breaks, no overflow

## Risk Analysis

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| the new vim `\x1f` branch conflicts with leftover `pending`/`count` state | low | medium | place the branch at the very top of `handle_key` and explicitly clear `pending` and `count_str` |
| the new binding enters the F1 help table, causing the help panel SVG baseline to drift | medium | low | re-run `snapshot` after the change to refresh baselines |
| new scenarios flake on timing (screenshots/worker not finished) | medium | medium | uniformly advance with `pilot.pause()`, assert only app state; use a `wait_until` poll where needed (reuse the helper at `tests/test_app_textual.py:32`) |
| total runtime grows as scenario count rises (42 × ~1s each) | medium | medium | add per-scenario timing to the report + `--tag` / `--scenario` / `--skip-slow` filters + progress bar; if needed, run files in parallel (each subprocess with its own `run_test`; first verify Textual pilot can be concurrent) |
| new scenarios pollute each other's global singletons (theme/keymap/options) | medium | high | explicitly reset at scenario end; `run` ends with a blanket `theme.set_theme("mocha")` fallback; record theme-related assertions in baselines |
| wrong assertions (invented command names/action names/APIs) make scenarios fail forever | medium | low | command names per `commands.py:67-278`, action names per `actions.py:64-168`; run a scenario alone before adding it to baselines |
| invariant hook false positives (legal scenarios judged FAIL) | medium | medium | first verify the hook is all green on the existing 5 scenarios; gray-release each hook check individually, with `--no-invariant` as a temporary bypass |
| fuzz scenario (S1) unstable, occasional failures | medium | high | fix `--seed`, default to 200 lightweight keypresses; on failure print the full key sequence for reproduction; tag it `stress`, run in full by default but filterable |
| coverage hooks (wrapping `run_command` / `execute_action`) change behavior or undercount | low | medium | wrap only inside the smoke runner, never in product code; count rather than replace, keeping the original semantics |
| R-group assertions disagree with product behavior (historical fixes have evolved) | medium | low | annotate each R scenario's comments with its plan document and expected behavior; on landing, run once to confirm current behavior before fixing assertions |
| Rich fails to color / mis-measures width on some Windows consoles | medium | low | `Console(soft_wrap=True)`, tables with `overflow="fold"`, provide `--no-color` / `--width` |
| committing `snapshot` baselines causes frequent conflicts | low | medium | store only checks in baselines (no svg) or explicitly `.gitignore`; `compare` keeps exit 2 with a hint when baselines are missing |

---

## Follow-up Suggestions

1. Wire `python -m tools.smoke_test compare` into CI (the exit code is directly usable), paired with `--json` for machine-readable results.
2. Scenarios overlap with `tests/test_app_textual.py`; in the long run, consider reusing stable smoke scenarios back as pytest cases to avoid two assertion sets drifting apart.
3. Once the report is stable, add `--since`/`--history`, appending each `run`'s JSON to a trend file to watch duration and pass-rate changes.
