# Smoke Test Improvement Plan



> **Implementation status**: ✅ Implemented — full audit on 2026-10-05: documentation claims are consistent with code artifacts.

>

> - The skeleton has been split per Task 3: under `tools/smoke_test/`, the

>   `cli.py` / `report.py` / `baselines.py` / `harness.py` / `testsuite.py`

>   + `scenarios/` (`core` / `edit` / `search` / `files` / `panes` / `explorer` /

>   `view` / `integration` / `regression` / `stress` / `aliases` / `_base`,

>   **after the 2026-10-05 expansion, the following were added: `diffview` / `guards` / `screensaver` /

>   `workspace_nav` / `vim_advanced`** — see

>   [`smoke-test-expansion-plan.md`](smoke-test-expansion-plan.md)),

>   `scenarios/__init__.py` aggregates each module's `SCENARIOS` and re-exports them.

> - `smoke_baselines/` has been added to the repo (`*.json`); the CLI now supports `--tag` / `--scenario` /

>   `--coverage` / `--json` / `--no-invariant` / `--repeat` / `--seed` /

>   `--svg*` / `--skip-slow` / `--no-color` / `--width` / `--quiet` /

>   `--fail-only` / `--report` and other options.

> - The product defects from Task 1 are fixed: vim keymap now supports `ctrl+/` to switch back to vsc; scenario entry points now use

>   F5 (in vsc mode `:` is not a bound key).

> - Total scenario count is **103** (original 59 + 14 added in the 2026-10-05 expansion); the global invariant hooks are wired in;

>   coverage has reached `commands 45/45`, `actions 66/66` (both 100%).



## Differences from current implementation (write-back, 2026-09-22)



- **§Current state inventory is outdated**: `theme_switch` / `help_modal` now use the F5 entry point,

  `keymap_toggle` is fixed; the baseline directory **already exists** (**verified 2026-09-28: path is

  `tools/smoke_test/smoke_baselines/`, not `tools/smoke_baselines/`; now 63 `.json` files**,

  originally recorded as 62), and `compare` no longer necessarily prints `no baselines`.

- **Report rendering**: no longer centralized in `testsuite.py::_print_table` (lines 232–249),

  it has been split into `tools/smoke_test/report.py`; `testsuite.py` only keeps `main` and the public re-exports.

- **File organization** (consistent with Task 3's recommendation): `cli.py` / `report.py` / `baselines.py` /

  `harness.py` / `testsuite.py` + `scenarios/` (13 modules), `SCENARIOS` is aggregated by

  `scenarios/__init__.py` in the order core → functional groups → regression/stress.

- **CLI options** provided: `--tag` / `--scenario` / `--coverage` / `--json` /

  `--report` / `--no-invariant` / `--repeat` / `--seed` / `--svg` /

  `--svg-rows` / `--skip-slow` / `--no-color` / `--width` / `--quiet` /

  `--verbose` / `--fail-only`.

- **Scenario count**: roughly 59–62 `Scenario(` definitions (including the R regression group and S stress group).



> Goal: make `python -m tools.smoke_test` go from "3 failures" to a fully green baseline, add scenarios covering high-frequency user paths, and turn the PASS/FAIL report into an at-a-glance, color-readable report.



---



## Current state inventory



`python -m tools.smoke_test run` current output (measured):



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



- 5 scenarios / 19 checks total, 3 failed.

- `tools/smoke_baselines/` **does not exist**, so the `compare` subcommand currently always prints `no baselines` and exits 2.

- Report rendering is centralized in `tools/smoke_test/testsuite.py::_print_table` (lines 232–249), plain `print` with no color, no summary, no timing.



---



## Task 1: Fix the 3 failing smoke tests



### 1.1 `theme_switch` / `help_modal` — in vsc mode `:` is not a bound key



**Root cause (located, not guessed):**



`yate/keymaps/vsc.py:88-91` has an explicit comment:



```python

# NOTE: ":" is intentionally not bound in vsc mode - it is typed

# literally. Reach the ex command line with F5 (or the command

# palette via alt+shift+p).

_k("<f5>", "command_prompt", "Ex command line (:w :q :e :! ...)", VIEW),

```



The smoke script, at lines 157 and 176, used `await pilot.press("colon")` to try to enter the command line; in vsc mode `:` is simply inserted as a literal character into the buffer, so the subsequent `theme latte` / `help` also go into the buffer, and `enter` just adds a newline — the command is never executed, so the theme stays `mocha` and the modal never opens.



The manual `yate/resources/manual.en.md:328` also states "`:` is not a vsc-mode binding".



**Measured evidence** (temporary probe script, deleted):



```

prompt mode: command                 # F5 after prompt_bar.active_mode

theme after :theme latte: latte      # F5 → "theme latte" → enter takes effect

stack after :help: 2                 # F5 → "help" → enter → HelpScreen

```



**Fix:** change the entry point of these two scenarios from `colon` to `f5` (keep the command text without the leading `:` — `PromptBar` displays the `:` prefix itself, and the input is the command name itself).



```python

# theme_switch

await pilot.press("f5")          # Originally: await pilot.press("colon")

await pilot.pause()

for ch in "theme latte":

    await pilot.press(ch)

```



`help_modal` is the same. `_type_save_find` uses `ctrl+f` (`find` is bound) and is unaffected; if vim scenarios are added later, in vim mode `:` is the valid entry point (`yate/keymaps/vim.py:392`).



**Verification:** `python -m tools.smoke_test run --scenario theme_switch --scenario help_modal` → both PASS.



---



### 1.2 `keymap_toggle` — vim keymap lacks the `ctrl+/` binding, so the toggle is one-way



**Root cause (located):**



- `yate/keymaps/vsc.py:99`: `_raw("\x1f", "toggle_keymap", "Toggle vsc/vim keymap (ctrl+/)", VIEW)` — vsc side has the binding.

- `yate/keymaps/vim.py`: the whole file has no `\x1f`, no `toggle_keymap` (grep only matches vsc.py).

- vim's `handle_key` (`vim.py:107`) only looks up the binding table for `_FUNCTION_KEYS` (F1–F12); other keys go through normal-mode dispatch; `\x1f` is not a printable character and is ultimately silently ignored.



**Measured evidence:** first `ctrl+/` → `vim`; second `ctrl+/` → still `vim`; using `:vsc` can switch back.



This contradicts the manual `manual.zh.md:242` / `manual.en.md:256`: "`Ctrl+/` toggles between the two keymaps" — **this is a product defect, not a wrongly written test**, so fixing the product is recommended over changing the test.



**Fix (recommended A):** add a raw-key branch at the start of `yate/keymaps/vim.py::VimKeymap.handle_key`, and add a help entry in `build_bindings()` (the F1 panel and `lookup` share this table; `\x1f` is not a single character, so it won't conflict with normal-mode single-key commands).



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



**Alternative B (not recommended):** change the scenario's second assertion to use the `:vsc` command to switch back (works in practice). This makes the test green but hides the defect that "the manual-promised two-way toggle is actually one-way".



**Verification:**



1. `python -m tools.smoke_test run --scenario keymap_toggle` → 3/3 PASS.

2. Add a `tests/` case: construct the vim keymap → dispatch `\x1f` → assert `app.keymap_name == "vsc"` (place it in `tests/test_app_textual.py`, same style as the existing headless tests).

3. `pytest -q` shows no regression.



---



## Task 2: Massively expand smoke scenarios (5 → ~59)



The existing 5 scenarios only cover "input/save/find", "quick open", "keymap toggle", "theme", and "help modal" — the main paths of editing semantics, selection, replacement, splits, file tree, command palette, and quit guards are all blank. Fill in **54 new scenarios** by functional area (P0 27 / P1 21 / P2 6), with two groups specifically set aside to "guard stability":



- **R group (regression guard):** pin each historically documented fix from `.trae/documents/` to a smoke test to prevent regressions.

- **S group (stability & invariants):** stress / boundary / random keypress scenarios, plus a set of **global invariant health checks that run automatically for every scenario**.



### 2.1 Tagging



Add a `tags: tuple[str, ...]` field to `Scenario`, paired with the `--tag` filter added in Task 3, to make it easy to run only one functional area (e.g. `run --tag explorer`) or only regressions (`run --tag regression`). Tag set: `edit` / `select` / `search` / `files` / `panes` / `explorer` / `command` / `view` / `integration` / `regression` / `stress`.



### 2.2 Scenario list



**A. Editing & history `edit`**



| # | Scenario | P | User path | Key assertion |
|---|---|---|---|---|
| A1 | `undo_redo` | P0 | input → `ctrl+z` → `ctrl+y` | `buffer.lines` returns to original / recovers; `doc.modified` |
| A2 | `duplicate_delete_line` | P0 | `ctrl+d` duplicate line, `ctrl+shift+k` delete line | line count, first-line content |
| A3 | `move_line_block` | P0 | `alt+↑` / `alt+↓` move lines | the two lines swap order |
| A4 | `indent_outdent` | P0 | `ctrl+]` indent, `shift+tab` outdent | leading whitespace count |
| A5 | `join_lines` | P0 | `ctrl+j` join lines | line count -1, joined text |
| A6 | `clipboard_roundtrip` | P0 | selection `ctrl+c` → move → `ctrl+v`; whole line `ctrl+x` | `buffer.selected_text()`, `has_selection()`, pasted text |
| A7 | `word_motion_bounds` | P1 | `ctrl+←/→` word jump, `home/end`, `ctrl+home/end` | `buffer.cursor` row/col |
| A8 | `autoindent_newline` | P1 | return on indented line keeps indent, `tab` inserts | new line leading spaces |
| A9 | `vim_modal_editing` | P0 | `:vim` → `i` insert → `esc` → `dd` → `:w` | buffer content, vim mode enum, written file |



**B. Selection `select`**



| # | Scenario | P | User path | Key assertion |
|---|---|---|---|---|
| B1 | `selection_extend_clear` | P1 | `shift+←` extend → `esc` clear | `has_selection()` True→False, `selected_text()` |
| B2 | `select_all_indent` | P1 | `ctrl+a` select all + indent | all lines indented, `anchor` cleared |



**C. Search / replace / jump `search`**



| # | Scenario | P | User path | Key assertion |
|---|---|---|---|---|
| C1 | `find_next_prev_wrap` | P0 | `ctrl+f` find, `f3` next, wrap-around | `search.query`, `search.index` wraps |
| C2 | `replace_single_all` | P0 | `f4` two inputs (find string / replace string), single + all | `buffer.lines` after replace |
| C3 | `goto_line_two_ways` | P0 | `ctrl+g` jump to line and `:42` | `buffer.cursor[0]` |
| C4 | `find_backward` | P1 | `?` reverse find (`find_back` mode) | `search.matches` hit direction, `index` |



**D. Files / tabs / quit `files`**



| # | Scenario | P | User path | Key assertion |
|---|---|---|---|---|
| D1 | `open_path_prompt` | P0 | `ctrl+o` input path to open | `doc.name`, `doc.path` |
| D2 | `save_as_flow` | P0 | `:w other.txt` save as | new file exists, `doc.path`/tab name updated, `modified=False` |
| D3 | `new_buffer_close_tab` | P0 | `ctrl+n` new → `ctrl+w` close | `len(app.docs)`, `doc_index` converges |
| D4 | `tab_cycle` | P0 | `ctrl+pgdn/pgup` switch between two files (or `:bn/:bp`) | `doc_index`, `doc.name` alternate |
| D5 | `welcome_screen` | P0 | welcome screen on launch with no target | buffer is welcome content, no path |
| D6 | `quit_guard_wq` | P0 | dirty buffer `:q` blocked → `:wq` save & quit / `:q!` force quit | still running + warn message when blocked; written to disk and exits after `:wq` |
| D7 | `filetype_override` | P0 | `.py` auto-detected → `:set filetype=md` → `auto` restore | `doc.filetype`, `filetype_override`, `app.mode_label()` |



**E. Splits `panes`**



| # | Scenario | P | User path | Key assertion |
|---|---|---|---|---|
| E1 | `split_vs_sp_only` | P0 | `:vs` / `:sp` / `:only` / `:close` | `app.panes.leaf_count` 1→3→1 |
| E2 | `split_with_file` | P1 | `:vs other.txt` split and open specified file | leaf count, active document name |
| E3 | `pane_focus_window_keys` | P1 | `ctrl+w` + direction/`ctrl+w` combo to move focus | focused leaf changes, hint on single pane |



**F. File tree `explorer`**



| # | Scenario | P | User path | Key assertion |
|---|---|---|---|---|
| F1 | `explorer_visibility_focus` | P0 | `ctrl+b` show/hide, `ctrl+e` focus, `ctrl+1` back to editor | `explorer_tree` visibility, focused widget |
| F2 | `explorer_crud` | P0 | prompt three segments: new file / rename / delete | disk file existence, `app.docs` path sync, tree refresh |
| F3 | `explorer_delete_open_folder` | P0 | delete a folder containing an open tab | tab closed, `app.docs` converges (**covers the just-fixed LSP `didClose` path**) |
| F4 | `explorer_hidden_toggle` | P1 | `:set show_hidden=on` | `workspace.show_hidden` and tree node count change |



**G. Command / modal / appearance `command` `view`**



| # | Scenario | P | User path | Key assertion |
|---|---|---|---|---|
| G1 | `command_palette_run` | P0 | `alt+shift+p` fuzzy-select command to run | panel open/close, command takes effect (e.g. theme name changes) |
| G2 | `theme_switch_invalid` | P0 | `:theme` with no arg lists, `:theme nope` invalid name | no switch on invalid and an error message shown |
| G3 | `command_history_recall` | P1 | up/down keys in command line to recall history | `prompt_bar` input value |
| G4 | `manual_changelog_modals` | P1 | `F8` manual, `:changelog` | `screen_stack` 2 → 1 (restored after return) |
| G5 | `set_options_matrix` | P1 | `:set keymap/theme/show_hidden/terminal_height`, including invalid values | each option takes effect, invalid values only warn and do not take effect |
| G6 | `status_mode_label` | P1 | status bar label on vim mode switch | `app.mode_label()` text changes with mode |



**H. Integration / boundary `integration` (P2, verify determinism before including)**



| # | Scenario | User path | Notes |
|---|---|---|---|
| H1 | `shell_command_output` | `F2` run `python -c "print(...)"` output overlay | Windows has no `echo` executable, use `sys.executable` uniformly |
| H2 | `terminal_panel_toggle` | `` ctrl+` `` toggle integrated terminal | spawns subprocess, slow and platform-dependent, mark `slow` |
| H3 | `diagnostics_empty_state` | `:diagnostics` behavior with LSP off | assert empty-state text, no real server needed |
| H4 | `large_file_scroll` | 2000-line file `page_down` paging | assert viewport top advances, avoid asserting specific rendering |



### 2.3 Coverage matrix (scenario group → module under test)



| Scenario group | Primary coverage |
|---|---|
| A / B | `editor_core/buffer.py`, `keymaps/vsc.py`, `keymaps/vim.py` |
| C | `editor_core/search.py`, `app.py` find/replace flow |
| D | `app.py` (save/quit/docs/tabs), `editor_core/document.py`, `editor_syntax/` |
| E | `editor_view/panes.py`, `app.py` pane commands |
| F | `app_features/explorer.py` (including the just-fixed LSP `didClose`), `editor_view/explorer.py` |
| G | `app_features/commands.py`, `editor_view/commandline.py`, `palette.py`, `manual.py`, `editor_view/theme.py` |
| H | `app_features/terminal.py`, `diagnostics.py`, `editor_view/editor.py` |



### 2.4 Authoring rules



- All run headless under `pilot.run_test()`, no real terminal.

- Side effects disabled: `YATE_PYTHON_LSP=off` (already `setdefault` at top of testsuite), no font installation, no network; shell/terminal scenarios limited to P2 and use `sys.executable -c`.

- Only use `pilot.pause()` to advance, never `sleep` to gamble on timing; if genuinely waiting for async completion, use a polling helper (reuse `wait_until` from `tests/test_app_textual.py:32`).

- Assertions always read app state (`app.doc` / `app.buffer` / `app.docs` / `app.panes` / `app.search` / `app.prompt_bar` / `app.screen_stack` / `theme.active()`); screenshots are only for svg baselines.

- Target < 3s per scenario, < 60s for the full suite; `pause()` after each keystroke.

- Each scenario uses its own `tmp` subdirectory with fixed filenames and content (avoid path-sort/time effects on baselines).

- **Global singleton state must be restored**: theme, keymap, `show_hidden`, etc. must be explicitly reset at scenario end (the existing `theme_switch` already does this), otherwise results depend on execution order.



### 2.5 Implementation notes



1. Write each scenario as `async def _xxx(tmp: Path) -> ScenarioResult`, reusing the `Check(label, expected, actual)` + `_snapshot(app, tmp)` structure.

2. Add a `tags` field to `Scenario` and append to `SCENARIOS` (`testsuite.py:189`); once the count grows, it is recommended to split scenarios by tag into `scenarios/` submodules (see file split in Task 3).

3. After adding all, run `python -m tools.smoke_test snapshot` uniformly to generate baselines `*.json`.

   **(verified 2026-09-28)** the baseline directory is now **`tools/smoke_test/smoke_baselines/`**

   (the default output directory is `baselines.default_baseline_dir()`), already in the repo, now **63** `.json`;

   you can also specify another with `--outdir DIR`.

4. Command names follow the registry at `yate/app_features/commands.py:67-278` (`w/write`, `q/quit`, `q!`, `wq`, `e/edit`, `sp/split`, `vs/vsplit`, `only`, `close`, `bn/bp`, `bd`, `set`, `theme`, `filetype`, `help`, `manual`, `changelog`, `explorer`, `diagnostics`…), and action names follow `yate/actions.py:64-168` — do not invent.



### 2.6 R group: regression guard `regression` (prevent historical fixes from regressing)



The fixes accumulated in `.trae/documents/` are all real pitfalls that have been hit, but **none of them is covered by smoke tests** — breakage would go unnoticed. Pin them one by one:



| # | Scenario | P | Fix guarded | User path & assertion |
|---|---|---|---|---|
| R1 | `regress_wq_multi_tab` | P0 | `wq-safety-plan` (multiple dirty tabs silently dropped) | two tabs, after saving only current tab `:wq` → **should not quit**; assert still running, `len(app.docs)` not lost, warn shown |
| R2 | `regress_unicode_save` | P0 | `wq-safety-plan` (`UnicodeEncodeError` uncaught → process terminates) | saving a buffer with chars the current encoding cannot represent → assert app did not crash, `doc.modified` still True, error message shown |
| R3 | `regress_typing_flicker` | P0 | `typing-flicker-debounce-plan` + `highlight-comment-flicker-plan` | type 20 chars continuously → assert highlight token cache does not fully decolor the screen after each keystroke (`_tokens_for` non-empty, `content_version` monotonic) |
| R4 | `regress_split_panes` | P0 | `split-panes-plan` | `:vs`/`:sp`/`:only` leaf count and focus stable (different angle from E1: here assert **focus bound to document**, no cross-talk) |
| R5 | `regress_tab_click` | P1 | `scrollbar-tab-click-plan` | click an inactive tab on `#tabbar` to switch document (first confirm `pilot.click()` works in this Textual version) |
| R6 | `regress_overlay_theme` | P1 | `overlay-theme-consistency-plan` | switch to latte then open F1/F8/output overlay, assert overlay tokens share the same source as the main theme |
| R7 | `regress_completion_staleness` | P1 | `completion-staleness-check-plan` | trigger completion then keep typing → no stale item pops up / is accepted (with LSP off, take the buffer-words path) |
| R8 | `regress_diagnostics_cmd` | P1 | `diag-command-plan` | `:diagnostics` with LSP off does not crash and gives an empty-state hint |
| R9 | `regress_theme_expansion` | P1 | `themes-expansion-plan` | iterate `theme.available()` switching each then restoring, assert no exception and final state is mocha |



> The value of the R group is not "testing a few more paths" but **turning incidents into assertions**: every time a historical fix is added, add a row to this table. It is recommended to keep a separate `HISTORY_FIXES` comment outside `tests/`, marking the plan document each row corresponds to, for traceability.



### 2.7 S group: stability & invariants `stress`



| # | Scenario | P | User path | Assertion |
|---|---|---|---|---|
| S1 | `stress_key_fuzz` | P1 | fixed-seed pseudo-random 200 keypresses (printable chars + few edit keys) | app still running, buffer saveable, cursor valid, no uncaught exception |
| S2 | `stress_many_tabs` | P1 | open 20 files in a row then close one by one | `app.docs` converges to 1, `doc_index` valid, no residue |
| S3 | `stress_rapid_toggles` | P1 | rapidly toggle theme / keymap / file tree 10 times each | final state consistent (theme mocha, keymap vsc, tree visibility restored), no exception midway |
| S4 | `stress_reopen_same_file` | P1 | open → modify without saving → close → reopen | what is read is the disk content, not an in-memory residue |
| S5 | `stress_large_file` | P2 | 5000-line file: open → insert at end → save | line count matches disk, acceptable time |
| S6 | `stress_long_line` | P2 | single line of 10000 chars: render + cursor move | no crash, cursor within bounds |



**Global invariant hook (runs through all scenarios, including the existing 5)** — this is the highest cost-performance step for "adding cases to keep stability":



The runner automatically appends a hidden set of checks `assert_invariants(app)` after each scenario; any failure makes that scenario FAIL:



1. Cursor valid: `0 <= row < len(buffer.lines)` and `0 <= col <= len(buffer.lines[row])`;

2. Stack clean: in non-modal scenarios, `len(app.screen_stack) == 1`;

3. No uncaught exception: the scenario never entered a crash state (`app.return_code is None` and nothing thrown to pilot);

4. Global singleton restored: theme / keymap / `show_hidden` return to their pre-scenario values (runner auto-snapshots → restores → compares);

5. Save consistency: for any scenario that asserted `saved`, re-read disk and compare with `buffer.lines`;

6. Edit reversible: before edit-type scenarios end, `undo` to the bottom of the stack and assert the initial text can be restored.



### 2.8 Coverage metrics (turn "how much is tested" into a quantifiable indicator)



Scenario count alone is not enough to indicate stability. Add two counting hooks to the runner:



- Wrap `app.run_command`: record command names executed by smoke tests;

- Wrap `app.execute_action`: record action names triggered.



The report adds `--coverage`: output `commands 28/33 (85%)`, `actions 24/48 (50%)` and the **uncovered list** (compared against `CommandRegistry.names()` / `ActionRegistry.names()`). Goal: first reach command coverage ≥ 60%, action coverage ≥ 50%, then fill scenarios by gap. This way new scenarios are no longer added by feel but targeted at gaps.



---



## Task 3: Make the output report more beautiful and intuitive



### Existing readability problems



`_print_table` (`testsuite.py:232-249`) currently: plain text with no color; failures and successes mixed flat with no hierarchy; `expected=.. actual=..` all laid out flat; svg rows printed with `[:100]!r` repr noise; no timing, no summary, no progress; `compare`'s `MATCH/DRIFT` and diff also unhighlighted.



### Redesign (Rich — already brought in with textual, no new dependency)



1. **Header overview Panel**: yate version, `python` / `textual` version, terminal width, start time, total scenario count.

2. **Runtime progress**: `rich.progress.Progress` or `console.status(...)` showing "running 3/15 split_panes" to avoid long no-output gaps.

3. **Result Table** (columns: scenario / status / check count / time):

   - Status column `✔ PASS` (green) / `✘ FAIL(1)` (red);

   - Check count cell renders `7/8`, the cell turns red on failure;

   - Table `box=rich.box.SIMPLE_HEAVY`, `overflow="fold"`, no breakage on narrow terminals.

4. **Failure details expanded by default, success collapsed by default**: only render failed `Check` as two lines (`expected` / `actual`), with red-background highlight on the first differing character (`rich.text.Text` segments); successful items are listed one by one only under `--verbose`, otherwise only the count is shown.

5. **SVG row visualization**: put into a `Panel`, sorted by y, clipped to terminal width, drop the `!r`; `--svg` defaults to 6 rows, add `--svg-rows N` to adjust.

6. **Tail summary**: total check pass rate + progress bar (`█░` or `BarColumn`), total time, exit code hint (`exit 1` explained in red).

7. **`compare` coloring**: `MATCH` green / `DRIFT` red; diff lines use `+` (added, green), `-` (missing, red), `~` (drift, yellow), and `~` rows render baseline / current side-by-side.

8. **Group subtotals**: once scenario count grows from 5 to ~42, a single table is too long — render multiple Tables grouped by `tag`, each with a subtotal row (`edit 9/9`, `explorer 4/4`), with failing groups first.

9. **Coverage block**: under `--coverage`, render command/action coverage and the uncovered list as a separate section (see 2.8), highlighting gaps to fill scenarios against.

10. **New CLI options**: `--tag` (filter by functional area, repeatable) / `--no-color` / `--json PATH` (for CI consumption) / `--quiet` / `--fail-only` / `--svg-rows N` / `--width N` / `--skip-slow` (skip P2) / `--repeat N` (run N times to check flakiness) / `--seed N` (fuzz scenario seed). Keep exit code semantics (0 all passed, 1 some failed, 2 no baseline).

10. **Optional**: `--report out.html` uses `console.save_html()` to export an archivable color report.



### Code organization (recommended, near-required once scenarios grow)



`testsuite.py` is already 324 lines; adding 37 more scenarios would bloat it to 1200+. Split it:



```

tools/smoke_test/

  scenarios/           # one file per tag: edit.py / files.py / panes.py / explorer.py / ...

  report.py            # Rich rendering (header / grouped tables / failure details / summary)

  baselines.py         # snapshot + compare + diff

  cli.py               # argparse subcommands

  testsuite.py         # keep only main and public re-exports (compatible with existing import paths)

```



`python -m tools.smoke_test` and `from .testsuite import main` stay unchanged.



---



## Implementation order (commit locally after each step completes)



**Commit convention**: follow `.trae/rules/git-commit-message.md` (`type(scope): subject`, subject and body in English); each step is an **atomic commit** — containing only that step's changes, with that step's verification items run before commit; only `commit`, no `push`. This way any problem in any step can be precisely located and reverted individually.



| Step | Content | Pre-commit verification | Commit message |
|---|---|---|---|
| 1 | **Fix failures**: 1.1 change both scenarios to `f5`; 1.2 `vim.py` add `\x1f` branch + `tests/` add case | `run --scenario keymap_toggle` 3/3; `pytest -q` all pass | `fix(smoke): reach the command line with f5 and bind ctrl+/ in vim keymap` |
| 2 | **Build skeleton**: add `tags` to `Scenario`; split `testsuite.py` into `scenarios/ + report.py + baselines.py + cli.py`, move the original 5 scenarios | `python -m tools.smoke_test run` output identical to before split; `--help` unchanged | `refactor(smoke): split harness into scenarios/report/baselines/cli and tag scenarios` |
| 3 | **Prettify report**: Rich header/grouped tables/failure details/summary, including `compare` coloring | full `run` result unchanged; 80-col narrow terminal no breakage | `feat(smoke): render results with rich (grouped tables, failure diffs, summary)` |
| 4 | **Hooks**: global invariant health check + command/action coverage counting | existing 5 scenarios all invariants green; deliberately breaking one spot triggers FAIL | `feat(smoke): add per-scenario invariant checks and command/action coverage` |
| 5 | **R group regression scenarios** (9, before A–H) | `run --tag regression` all PASS | `test(smoke): add regression scenarios pinned to past fixes` |
| 6 | **A–H P0 scenarios** (about 23) | `run --tag edit --tag files --tag explorer` etc. groups all PASS | `test(smoke): add P0 functional scenarios (edit, files, panes, explorer)` |
| 7 | **A–H P1 scenarios** (about 17) | corresponding `--tag` all PASS; `--repeat 3` no flake | `test(smoke): add P1 navigation, selection, option and modal scenarios` |
| 8 | **P2 integration & stress** (6) | skippable under `--skip-slow`; full `--repeat 3` consistent | `test(smoke): add P2 integration and stress scenarios` |
| 9 | **Wrap up**: `snapshot` generate baselines + `compare` review, update docstrings and manual | `compare` all MATCH (exit 0) | `chore(smoke): regenerate baselines and refresh harness docs` |



Supplementary notes:



- Step 1 changes both product code (`keymaps/vim.py`) and tests, still within **one commit**, with the body split into two paragraphs: "product behavior change" and "test entry fix".

- If a batch in steps 5–8 is too large (e.g. 23 P0 at once), split further by tag into multiple commits (e.g. `test(smoke): add file and buffer scenarios` / `… explorer scenarios`), keeping each commit reviewable.

- After each step's commit, if a regression introduced by that step is found, use `git revert <that step's commit>` to precisely undo it, rather than stacking a fix commit on top.



## Verification checklist



- [ ] `python -m tools.smoke_test run` → `Total: N ok, 0 fail`, exit 0

- [ ] `python -m tools.smoke_test run --scenario keymap_toggle` → 3/3

- [ ] `run --tag explorer` / `--tag files` etc. group filtering works, output includes group subtotals

- [ ] P2 integration scenarios skipped under `--skip-slow`, and no flake on full run (`--repeat 3` results consistent)

- [ ] Invariant hooks pass for all existing 5 scenarios (proves the hooks themselves have no false positives)

- [ ] Deliberately breaking one spot of state (e.g. not restoring theme within a scenario) → invariant hook judges it FAIL (proves the hook is effective, not decorative)

- [ ] `--coverage` outputs command coverage ≥ 60%, action coverage ≥ 50%, uncovered list exportable

- [ ] `pytest -q` all pass (including the added vim `ctrl+/` case)

- [ ] pyright strict zero diagnostics (`tools` is within the `include` at `pyproject.toml:46`)

- [ ] `snapshot` → writes baselines; then `compare` → all `MATCH`, exit 0

- [ ] Full suite time < 60s (single scenario < 3s)

- [ ] View the color output once each in PowerShell and a narrow terminal (80 cols) to confirm no line breaks, no overflow



## Risk analysis



| Risk | Probability | Impact | Mitigation |
|---|---|---|---|
| vim's new `\x1f` branch conflicts with residual `pending`/`count` state | Low | Medium | Place the branch at the very front of `handle_key` and explicitly clear `pending`, `count_str` |
| New binding enters the F1 help table, causing help panel SVG baseline drift | Medium | Low | Re-run `snapshot` after the change to refresh baselines |
| New scenario timing flake (screenshot/worker not finished) | Medium | Medium | Uniform `pilot.pause()` advance, assertions only read app state; use `wait_until` polling when necessary (reuse the helper at `tests/test_app_textual.py:32`) |
| Total time grows as scenario count increases (42 × ~1s avg) | Medium | Medium | Report adds per-scenario timing + `--tag` / `--scenario` / `--skip-slow` filtering + progress bar; run files in parallel if needed (each subprocess independent `run_test`, needs to first verify Textual pilot can run concurrently) |
| New scenarios pollute each other's global singletons (theme/keymap/options) | Medium | High | Explicit reset at scenario end; at `run` end uniformly `theme.set_theme("mocha")` as a fallback; record theme-related assertions in baselines |
| Wrong assertion (invented command name / action name / API) causing scenario to always fail | Medium | Low | Command names follow `commands.py:67-278`, action names follow `actions.py:64-168`; run single scenario first before entering baselines |
| Invariant hook false positive (valid scenario judged FAIL) | Medium | Medium | First verify hooks all green on the existing 5 scenarios; enable hook checks one by one in grayscale, can temporarily bypass with `--no-invariant` |
| Fuzz scenario (S1) unstable, occasional failure | Medium | High | Fixed `--seed`, default only 200 lightweight keypresses; print the full keypress sequence on failure for reproduction; separate `stress` tag, included by default on full run but filterable |
| Coverage hook (`run_command` / `execute_action` wrapper) changes behavior or misses counts | Low | Medium | Only wrap inside the smoke runner, never in product code; count instead of replace, preserving original semantics |
| R group assertion inconsistent with product behavior (historical fix has evolved) | Medium | Low | Each R scenario's comment marks the corresponding plan document and expected behavior; run once on landing to confirm current behavior before fixing the assertion |
| Rich not coloring / width anomaly on some Windows consoles | Medium | Low | `Console(soft_wrap=True)`, table `overflow="fold"`, provide `--no-color` / `--width` |
| `snapshot` baselines in repo cause frequent conflicts | Low | Medium | Baselines store only checks (no svg) or explicitly `.gitignore`; `compare` keeps exit 2 hint when baseline missing |



---



## Follow-up suggestions



1. Wire `python -m tools.smoke_test compare` into CI (exit code already directly usable), together with `--json` for machine-readable results.

2. Scenarios overlap with `tests/test_app_textual.py`; long-term, consider reusing stable smoke scenarios back as pytest cases to avoid the two sets of assertions drifting.

3. After the report is stable, add `--since`/`--history`, appending each `run`'s JSON into a trend file to observe time and pass-rate changes.
