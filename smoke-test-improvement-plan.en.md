# Smoke Test Improvement Plan

> **Implementation status**: ✅ Implemented — 2026-10-05 full review: document narrative is consistent with code artifacts.

>

> - Skeleton split per Task 3: under `tools/smoke_test/`

>   `cli.py` / `report.py` / `baselines.py` / `harness.py` / `testsuite.py`

> - `scenarios/` (`core` / `edit` / `search` / `files` / `panes` / `explorer` /

>   `view` / `integration` / `regression` / `stress` / `aliases` / `_base`,

>   **after 2026-10-05 expansion added `diffview` / `guards` / `screensaver` /

>   `workspace_nav` / `vim_advanced`**, see

>   [`smoke-test-expansion-plan.md`](smoke-test-expansion-plan.md)),

>   `scenarios/__init__.py` aggregates each module's `SCENARIOS` and re-exports them.

> - `smoke_baselines/` has been committed (`*.json`); CLI supports `--tag` / `--scenario` /

>   `--coverage` / `--json` / `--no-invariant` / `--repeat` / `--seed` /

>   `--svg*` / `--skip-slow` / `--no-color` / `--width` / `--quiet` /

>   `--fail-only` / `--report` and other options.

> - Product defects from Task 1 fixed: vim keymap now supports `ctrl+/` to switch back to vsc; scenario entry switched to

>   F5 (`:` is not a bound key in vsc mode).

> - Total scenario count **103** (original 59 + 14 added in 2026-10-05 expansion), global invariant hooks wired in;

>   coverage reached `commands 45/45`, `actions 66/66` (both 100%).

## Differences from Current Implementation (write-back, 2026-09-22)

- **§Inventory is outdated**: `theme_switch` / `help_modal` now use F5 entry,

  `keymap_toggle` is fixed; baseline directory **exists** (**2026-09-28 review: path is

  `tools/smoke_test/smoke_baselines/`, not `tools/smoke_baselines/`; now 63 `.json`**,

  originally recorded as 62), `compare` no longer necessarily outputs `no baselines`.

- **Report rendering**: no longer centralized in `testsuite.py::_print_table` (lines 232–249),

  split into `tools/smoke_test/report.py`; `testsuite.py` keeps only main and public re-exports.

- **File organization** (consistent with Task 3 proposal): `cli.py` / `report.py` / `baselines.py` /

  `harness.py` / `testsuite.py` + `scenarios/` (13 modules), `SCENARIOS` aggregated by

  `scenarios/__init__.py` in order core→feature groups→regression/stress.

- **CLI options** provided: `--tag` / `--scenario` / `--coverage` / `--json` /

  `--report` / `--no-invariant` / `--repeat` / `--seed` / `--svg` /

  `--svg-rows` / `--skip-slow` / `--no-color` / `--width` / `--quiet` /

  `--verbose` / `--fail-only`.

- **Scenario count**: about 59–62 `Scenario(` definitions (including R-group regression and S-group stress).

> Goal: `python -m tools.smoke_test` goes from "3 failures" to a fully green baseline, add scenarios covering high-frequency user paths, and turn the PASS/FAIL report into an at-a-glance readable color report.

---

## Current State Inventory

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

- 5 scenarios / 19 checks total, 3 failures.

- `tools/smoke_baselines/` **does not exist**, `compare` subcommand currently always outputs `no baselines` and exits 2.

- Report rendering centralized in `tools/smoke_test/testsuite.py::_print_table` (lines 232–249), plain `print` with no color, no summary, no timing.

---

## Task 1: Fix 3 Failing Smoke Tests

### 1.1 `theme_switch` / `help_modal` — `:` is not a bound key in vsc mode

**Root cause (located, not guessed):**

`yate/keymaps/vsc.py:88-91` has an explicit comment:

```python

# NOTE: ":" is intentionally not bound in vsc mode - it is typed

# literally. Reach the ex command line with F5 (or the command

# palette via alt+shift+p).

_k("<f5>", "command_prompt", "Ex command line (:w :q :e :! ...)", VIEW),

```

The smoke script at lines 157 and 176 uses `await pilot.press("colon")` to enter the command line; in vsc mode `:` is only inserted as a literal character into the buffer, and the subsequent `theme latte` / `help` also go into the buffer, `enter` just adds a newline — the command is never executed, so the theme stays `mocha` and the modal never opens.

Manual `yate/resources/manual.en.md:328` also states "`:` is not a vsc-mode binding".

**Measured evidence** (temporary probe script, since deleted):

```

prompt mode: command                 # after F5, prompt_bar.active_mode

theme after :theme latte: latte      # F5 → "theme latte" → enter takes effect

stack after :help: 2                 # F5 → "help" → enter → HelpScreen

```

**Fix:** change the entry for these two scenarios from `colon` to `f5` (keep command text without leading `:` — `PromptBar` displays the `:` prefix itself, the input content is the command name itself).

```python

# theme_switch

await pilot.press("f5")          # originally: await pilot.press("colon")

await pilot.pause()

for ch in "theme latte":

    await pilot.press(ch)

```

`help_modal` is the same. `_type_save_find` uses `ctrl+f` (`find` is bound) and is unaffected; if vim scenarios are added later, `:` is the valid entry in vim mode (`yate/keymaps/vim.py:392`).

**Verification:** `python -m tools.smoke_test run --scenario theme_switch --scenario help_modal` → both fully PASS.

---

### 1.2 `keymap_toggle` — vim keymap lacks `ctrl+/` binding, switching is one-way

**Root cause (located):**

- `yate/keymaps/vsc.py:99`: `_raw("\x1f", "toggle_keymap", "Toggle vsc/vim keymap (ctrl+/)", VIEW)` — vsc side has the binding.

- `yate/keymaps/vim.py`: the whole file has no `\x1f`, no `toggle_keymap` (grep only hits vsc.py).

- vim's `handle_key` (`vim.py:107`) only looks up the binding table for `_FUNCTION_KEYS` (F1–F12), other keys go through normal-mode dispatch; `\x1f` is not a printable character and is eventually silently ignored.

**Measured evidence:** first `ctrl+/` → `vim`; second `ctrl+/` → still `vim`; using `:vsc` can switch back.

This contradicts the manual `manual.zh.md:242` / `manual.en.md:256` "`Ctrl+/` toggles between the two keymaps" — **this is a product defect, not a wrongly written test**, so fixing the product is recommended over changing the test.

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

The `toggle_keymap` action is registered in `yate/actions.py:168`, `YateApp.toggle_keymap()` is in `app.py:584`, callable directly.

**Alternative B (not recommended):** change the scenario's second assertion to use the `:vsc` command to switch back (measured to work). This makes the test green but hides the defect "the manual promises two-way toggle but it's actually one-way".

**Verification:**

1. `python -m tools.smoke_test run --scenario keymap_toggle` → 3/3 PASS.

2. Add a `tests/` case: construct vim keymap → dispatch `\x1f` → assert `app.keymap_name == "vsc"` (placed in `tests/test_app_textual.py`, same style as existing headless tests).

3. `pytest -q` no regressions.

---

## Task 2: Large-Scale Expansion of Smoke Scenarios (5 → ~59)

The existing 5 scenarios only cover "input/save/find", "quick open", "keymap toggle", "theme", "help modal" — edit semantics, selection, replace, split panes, file tree, command palette, quit guard and other main paths are all blank. Fill in **54 new scenarios** by feature surface (P0 27 / P1 21 / P2 6), with two dedicated groups for "stability guarding":

- **R group (regression guard)**: pin each historically recorded fix in `.trae/documents/` to a smoke test to prevent regressions.

- **S group (stability & invariants)**: stress / boundary / random key presses, plus a set of **global invariant health checks auto-executed for every scenario**.

### 2.1 Tagging

Add a `tags: tuple[str, ...]` field to `Scenario`, working with the `--tag` filter added in Task 3, to easily run only one feature surface (e.g. `run --tag explorer`) or only regressions (`run --tag regression`). Tag set: `edit` / `select` / `search` / `files` / `panes` / `explorer` / `command` / `view` / `integration` / `regression` / `stress`.

### 2.2 Scenario List

**A. Edit & history `edit`**

| # | Scenario | P | User path | Key assertions |
|---|---|---|---|---|
| A1 | `undo_redo` | P0 | input → `ctrl+z` → `ctrl+y` | `buffer.lines` returns to original / restores; `doc.modified` |
| A2 | `duplicate_delete_line` | P0 | `ctrl+d` duplicate line, `ctrl+shift+k` delete line | line count, first line content |
| A3 | `move_line_block` | P0 | `alt+↑` / `alt+↓` move lines | two lines swap order |
| A4 | `indent_outdent` | P0 | `ctrl+]` indent, `shift+tab` outdent | leading-space count |
| A5 | `join_lines` | P0 | `ctrl+j` join lines | line count -1, joined text |
| A6 | `clipboard_roundtrip` | P0 | selection `ctrl+c` → move → `ctrl+v`; whole line `ctrl+x` | `buffer.selected_text()`, `has_selection()`, pasted text |
| A7 | `word_motion_bounds` | P1 | `ctrl+←/→` word jump, `home/end`, `ctrl+home/end` | `buffer.cursor` row/col |
| A8 | `autoindent_newline` | P1 | indented line return keeps indent, `tab` inserts | new line prefix spaces |
| A9 | `vim_modal_editing` | P0 | `:vim` → `i` insert → `esc` → `dd` → `:w` | buffer content, vim mode enum, persisted file |

**B. Selection `select`**

| # | Scenario | P | User path | Key assertions |
|---|---|---|---|---|
| B1 | `selection_extend_clear` | P1 | `shift+←` extend → `esc` clear | `has_selection()` True→False, `selected_text()` |
| B2 | `select_all_indent` | P1 | `ctrl+a` select all + indent | all lines indented, `anchor` cleared |

**C. Search / Replace / Jump `search`**

| # | Scenario | P | User path | Key assertions |
|---|---|---|---|---|
| C1 | `find_next_prev_wrap` | P0 | `ctrl+f` find, `f3` next, wrap-around | `search.query`, `search.index` wraps |
| C2 | `replace_single_all` | P0 | `f4` two inputs (find str / replace str), single + all | `buffer.lines` after replace |
| C3 | `goto_line_two_ways` | P0 | `ctrl+g` go to line and `:42` | `buffer.cursor[0]` |
| C4 | `find_backward` | P1 | `?` reverse find (`find_back` mode) | `search.matches` hit direction, `index` |

**D. File / Tab / Quit `files`**

| # | Scenario | P | User path | Key assertions |
|---|---|---|---|---|
| D1 | `open_path_prompt` | P0 | `ctrl+o` input path to open | `doc.name`, `doc.path` |
| D2 | `save_as_flow` | P0 | `:w other.txt` save as | new file exists, `doc.path`/tab name updated, `modified=False` |
| D3 | `new_buffer_close_tab` | P0 | `ctrl+n` new → `ctrl+w` close | `len(app.docs)`, `doc_index` converges |
| D4 | `tab_cycle` | P0 | `ctrl+pgdn/pgup` between two files (or `:bn/:bp`) | `doc_index`, `doc.name` alternate |
| D5 | `welcome_screen` | P0 | welcome screen on startup with no target | buffer is welcome content, no path |
| D6 | `quit_guard_wq` | P0 | dirty buffer `:q` blocked → `:wq` save & quit / `:q!` force quit | still running + warn msg when blocked; `:wq` persists and quits |
| D7 | `filetype_override` | P0 | `.py` auto-detect → `:set filetype=md` → `auto` restore | `doc.filetype`, `filetype_override`, `app.mode_label()` |

**E. Split panes `panes`**

| # | Scenario | P | User path | Key assertions |
|---|---|---|---|---|
| E1 | `split_vs_sp_only` | P0 | `:vs` / `:sp` / `:only` / `:close` | `app.panes.leaf_count` 1→3→1 |
| E2 | `split_with_file` | P1 | `:vs other.txt` split and open specified file | leaf count, active doc name |
| E3 | `pane_focus_window_keys` | P1 | `ctrl+w` + direction / `ctrl+w` combo to move focus | focused leaf changes, hint in single-pane |

**F. File tree `explorer`**

| # | Scenario | P | User path | Key assertions |
|---|---|---|---|---|
| F1 | `explorer_visibility_focus` | P0 | `ctrl+b` toggle, `ctrl+e` focus, `ctrl+1` back to editor | `explorer_tree` visibility, focused widget |
| F2 | `explorer_crud` | P0 | prompt three steps: new file / rename / delete | disk file existence, `app.docs` path sync, tree refresh |
| F3 | `explorer_delete_open_folder` | P0 | delete folder containing an open tab | tab closed, `app.docs` converges (**covers the just-fixed LSP `didClose` path**) |
| F4 | `explorer_hidden_toggle` | P1 | `:set show_hidden=on` | `workspace.show_hidden` and tree node count change |

**G. Command / Modal / Appearance `command` `view`**

| # | Scenario | P | User path | Key assertions |
|---|---|---|---|---|
| G1 | `command_palette_run` | P0 | `alt+shift+p` fuzzy-select command to run | panel toggle, command takes effect (e.g. theme name change) |
| G2 | `theme_switch_invalid` | P0 | `:theme` with no arg lists, `:theme nope` invalid name | no switch on invalid + error message |
| G3 | `command_history_recall` | P1 | up/down keys in command line recall history | `prompt_bar` input value |
| G4 | `manual_changelog_modals` | P1 | `F8` manual, `:changelog` | `screen_stack` 2 → 1 (restored after return) |
| G5 | `set_options_matrix` | P1 | `:set keymap/theme/show_hidden/terminal_height`, including invalid values | each option takes effect, invalid value only warns, no effect |
| G6 | `status_mode_label` | P1 | status bar label on vim mode switch | `app.mode_label()` text changes with mode |

**H. Integration / Boundary `integration` (P2, validate determinism before including)**

| # | Scenario | User path | Notes |
|---|---|---|---|
| H1 | `shell_command_output` | `F2` run `python -c "print(...)"` output overlay | Windows has no `echo` executable, uniformly use `sys.executable` |
| H2 | `terminal_panel_toggle` | `` ctrl+` `` toggle integrated terminal | spawns subprocess, slow and platform-dependent, can be marked `slow` |
| H3 | `diagnostics_empty_state` | `:diagnostics` behavior with LSP off | assert empty-state text, don't depend on a real server |
| H4 | `large_file_scroll` | 2000-line file `page_down` paging | assert viewport top advances, avoid asserting specific rendering |

### 2.3 Coverage Matrix (scenario group → tested module)

| Scenario group | Main coverage |
|---|---|
| A / B | `editor_core/buffer.py`, `keymaps/vsc.py`, `keymaps/vim.py` |
| C | `editor_core/search.py`, `app.py` find/replace flow |
| D | `app.py` (save/quit/docs/tabs), `editor_core/document.py`, `editor_syntax/` |
| E | `editor_view/panes.py`, `app.py` pane commands |
| F | `app_features/explorer.py` (incl. the just-fixed LSP `didClose`), `editor_view/explorer.py` |
| G | `app_features/commands.py`, `editor_view/commandline.py`, `palette.py`, `manual.py`, `editor_view/theme.py` |
| H | `app_features/terminal.py`, `diagnostics.py`, `editor_view/editor.py` |

### 2.4 Authoring Rules

- All run headless under `pilot.run_test()`, no touching the real terminal.

- Side effects disabled: `YATE_PYTHON_LSP=off` (testsuite already `setdefault`s it), no font installation triggered, no network; shell/terminal scenarios limited to P2 and use `sys.executable -c`.

- Only use `pilot.pause()` to advance, no `sleep` to gamble on timing; if genuinely waiting for async completion use a polling helper (reuse `tests/test_app_textual.py:32`'s `wait_until`).

- Assertions always read app state (`app.doc` / `app.buffer` / `app.docs` / `app.panes` / `app.search` / `app.prompt_bar` / `app.screen_stack` / `theme.active()`), screenshots only for svg baselines.

- Single scenario target < 3s, full suite < 60s; `pause()` after each key press.

- Each scenario owns an exclusive `tmp` subdirectory, with fixed file names and content (avoid path sort/time affecting baselines).

- **Global singleton state must be restored**: theme, keymap, `show_hidden` etc. explicitly reset at scenario end (existing `theme_switch` already does this), otherwise results depend on execution order.

### 2.5 Implementation Notes

1. Each scenario written as `async def _xxx(tmp: Path) -> ScenarioResult`, reusing the `Check(label, expected, actual)` + `_snapshot(app, tmp)` structure.

2. `Scenario` gets a `tags` field and is appended to `SCENARIOS` (`testsuite.py:189`); once scenario count grows, recommend splitting by tag into `scenarios/` submodules (see Task 3 file split).

3. After all are added, run `python -m tools.smoke_test snapshot` to generate baselines `*.json`.

   **(2026-09-28 review)** baseline directory is now **`tools/smoke_test/smoke_baselines/`**

   (default output dir is `baselines.default_baseline_dir()`), committed, now **63** `.json`;

   can also specify with `--outdir DIR`.

4. Command names follow the registry in `yate/app_features/commands.py:67-278` (`w/write`, `q/quit`, `q!`, `wq`, `e/edit`, `sp/split`, `vs/vsplit`, `only`, `close`, `bn/bp`, `bd`, `set`, `theme`, `filetype`, `help`, `manual`, `changelog`, `explorer`, `diagnostics`…), action names follow `yate/actions.py:64-168`, avoid making them up.

### 2.6 R group: regression guard `regression` (prevent historical fixes from regressing)

The fixes accumulated in `.trae/documents/` are all real pitfalls, but **none is covered by smoke** — breakage goes unnoticed. Pin each one:

| # | Scenario | P | Guarded fix | User path and assertions |
|---|---|---|---|---|
| R1 | `regress_wq_multi_tab` | P0 | `wq-safety-plan` (multiple dirty tabs silently discarded) | two tabs, save only current tab then `:wq` → **should not quit**; assert still running, `len(app.docs)` not lost, warn hint present |
| R2 | `regress_unicode_save` | P0 | `wq-safety-plan` (`UnicodeEncodeError` uncaught → process terminates) | save buffer with chars the current encoding can't represent → assert app not crashed, `doc.modified` still True, error message present |
| R3 | `regress_typing_flicker` | P0 | `typing-flicker-debounce-plan` + `highlight-comment-flicker-plan` | type 20 chars consecutively → assert highlight token cache doesn't fully decolor on keystroke (`_tokens_for` non-empty, `content_version` monotonic) |
| R4 | `regress_split_panes` | P0 | `split-panes-plan` | `:vs`/`:sp`/`:only` leaf count and focus stable (different angle from E1: here assert **focus is bound to document**, no cross-talk) |
| R5 | `regress_tab_click` | P1 | `scrollbar-tab-click-plan` | click inactive tab on `#tabbar` to switch doc (first confirm `pilot.click()` works in this Textual version) |
| R6 | `regress_overlay_theme` | P1 | `overlay-theme-consistency-plan` | switch to latte then open F1/F8/output overlay, assert overlay tokens share the same source as the main theme |
| R7 | `regress_completion_staleness` | P1 | `completion-staleness-check-plan` | trigger completion then keep typing → no stale item pops up/accepted (LSP off takes buffer words path) |
| R8 | `regress_diagnostics_cmd` | P1 | `diag-command-plan` | `:diagnostics` with LSP off doesn't crash and gives empty-state hint |
| R9 | `regress_theme_expansion` | P1 | `themes-expansion-plan` | iterate `theme.available()` switching each then restoring, assert no exception and final state is mocha |

> The value of the R group is not "test a few more paths" but **turning incidents into assertions**: every new historical fix adds a row to this table. Recommend a `HISTORY_FIXES` comment separate from `tests/`, marking the plan doc each row corresponds to, for traceability.

### 2.7 S group: stability & invariants `stress`

| # | Scenario | P | User path | Assertions |
|---|---|---|---|---|
| S1 | `stress_key_fuzz` | P1 | fixed-seed pseudo-random 200 key presses (printable + few edit keys) | app still running, buffer savable, cursor valid, no uncaught exception |
| S2 | `stress_many_tabs` | P1 | open 20 files consecutively then close one by one | `app.docs` converges to 1, `doc_index` valid, no residue |
| S3 | `stress_rapid_toggles` | P1 | rapidly toggle theme / keymap / file tree 10 times each | final state consistent (theme mocha, keymap vsc, tree visibility restored), no exception midway |
| S4 | `stress_reopen_same_file` | P1 | open → modify without save → close → reopen | reads disk content, not in-memory residue |
| S5 | `stress_large_file` | P2 | 5000-line file: open → insert at end → save | line count matches disk, acceptable time |
| S6 | `stress_long_line` | P2 | single line 10000 chars: render + cursor move | no crash, cursor in bounds |

**Global invariant hooks (run through all scenarios, incl. the existing 5)** — this is the highest ROI step for "add cases to guarantee stability":

The runner automatically appends a hidden set of checks `assert_invariants(app)` after each scenario; any failure marks that scenario FAIL:

1. Cursor valid: `0 <= row < len(buffer.lines)` and `0 <= col <= len(buffer.lines[row])`;

2. Stack clean: in non-modal scenarios `len(app.screen_stack) == 1`;

3. No uncaught exception: scenario never entered crash state (`app.return_code is None` and not thrown to pilot);

4. Global singletons restored: theme / keymap / `show_hidden` return to pre-scenario values (runner auto snapshots → restores → compares);

5. Save consistency: any scenario that asserted `saved` re-reads disk vs `buffer.lines`;

6. Edit reversible: edit-class scenarios `undo` to stack bottom before end, assert can return to initial text.

### 2.8 Coverage Metrics (turn "how much tested" into a quantifiable indicator)

Scenario count alone is insufficient to show stability. Add two counting hooks to the runner:

- Wrap `app.run_command`: record command names executed by smoke;

- Wrap `app.execute_action`: record action names triggered.

Report adds `--coverage`: output `commands 28/33 (85%)`, `actions 24/48 (50%)` and the **uncovered list** (against `CommandRegistry.names()` / `ActionRegistry.names()`). Goal: first reach command coverage ≥ 60%, action coverage ≥ 50%, then fill scenarios by gap. This way new scenarios are no longer by feel, but fill against gaps.

---

## Task 3: Make the Output Report More Beautiful and Intuitive

### Existing Appearance Problems

`_print_table` (`testsuite.py:232-249`) currently: plain text no color; failures and successes mixed with no hierarchy; `expected=.. actual=..` all flat; svg lines printed with `[:100]!r` repr noise; no timing, no summary, no progress; `compare`'s `MATCH/DRIFT` and diff also unhighlighted.

### Redesign (Rich — already pulled in with textual, no new dependency)

1. **Header overview Panel**: yate version, `python` / `textual` version, terminal width, start time, total scenario count.

2. **Runtime progress**: `rich.progress.Progress` or `console.status(...)` showing "running 3/15 split_panes", avoid long no-output gaps.

3. **Result Table** (columns: scenario / status / checks / time):

   - Status column `✔ PASS` (green) / `✘ FAIL(1)` (red);

   - Checks column renders `7/8`, red cell on failure;

   - Table `box=rich.box.SIMPLE_HEAVY`, `overflow="fold"`, narrow terminals don't break layout.

4. **Failure details expanded by default, success collapsed by default**: only render failed `Check` as two lines (`expected` / `actual`), with red-background highlight on the first differing character (`rich.text.Text` segments); success items listed one by one only under `--verbose`, otherwise only the count is shown.

5. **SVG line visualization**: put in a `Panel`, sorted by y, clipped by terminal width, drop `!r`; `--svg` defaults to 6 lines, new `--svg-rows N` adjustable.

6. **Tail summary**: total check pass rate + progress bar (`█░` or `BarColumn`), total time, exit-code hint (`exit 1` explained in red).

7. **`compare` coloring**: `MATCH` green / `DRIFT` red; diff lines use `+` (added, green), `-` (missing, red), `~` (drift, yellow), `~` line renders baseline / current two-line comparison.

8. **Group subtotals**: after scenario count grows from 5 to ~42, a single table is too long — render multiple Tables grouped by `tag`, each with a subtotal row (`edit 9/9`, `explorer 4/4`), failure groups first.

9. **Coverage block**: under `--coverage`, render command/action coverage and uncovered list as a separate section (see 2.8), highlight gap items for easy scenario filling.

10. **New CLI options**: `--tag` (filter by feature surface, repeatable) / `--no-color` / `--json PATH` (for CI machines) / `--quiet` / `--fail-only` / `--svg-rows N` / `--width N` / `--skip-slow` (skip P2) / `--repeat N` (run N times to check jitter) / `--seed N` (fuzz scenario seed). Keep exit-code semantics (0 all pass, 1 has failures, 2 no baseline).

11. **Optional**: `--report out.html` use `console.save_html()` to export an archivable color report.

### Code Organization (recommended, nearly mandatory once scenarios grow)

`testsuite.py` is already 324 lines, adding 37 scenarios would bloat it to 1200+. Split into:

```

tools/smoke_test/

  scenarios/           # split by tag: edit.py / files.py / panes.py / explorer.py / ...

  report.py            # Rich rendering (header / grouped table / failure details / summary)

  baselines.py         # snapshot + compare + diff

  cli.py               # argparse subcommands

  testsuite.py         # keep only main and public re-exports (compatible with existing import paths)

```

`python -m tools.smoke_test` and `from .testsuite import main` remain unchanged.

---

## Implementation Order (commit locally upon each step's completion)

**Commit convention**: follow `.trae/rules/git-commit-message.md` (`type(scope): subject`, subject and body in English); each step is an **atomic commit** — only that step's changes, run that step's verification before committing; only `commit`, don't `push`. This way any step's problem can be precisely located and individually reverted.

| Step | Content | Verification before commit | Commit message |
|---|---|---|---|
| 1 | **Fix failures**: 1.1 change two scenarios to `f5`; 1.2 `vim.py` add `\x1f` branch + `tests/` add case | `run --scenario keymap_toggle` 3/3; `pytest -q` all pass | `fix(smoke): reach the command line with f5 and bind ctrl+/ in vim keymap` |
| 2 | **Scaffold**: `Scenario` add `tags`; split `testsuite.py` into `scenarios/ + report.py + baselines.py + cli.py`, move original 5 scenarios | `python -m tools.smoke_test run` output identical to before split; `--help` unchanged | `refactor(smoke): split harness into scenarios/report/baselines/cli and tag scenarios` |
| 3 | **Report beautify**: Rich header/grouped table/failure details/summary, incl. `compare` coloring | full `run` result unchanged; 80-col narrow terminal doesn't break | `feat(smoke): render results with rich (grouped tables, failure diffs, summary)` |
| 4 | **Hooks**: global invariant health check + command/action coverage counting | existing 5 scenarios invariants all green; deliberately breaking one can judge FAIL | `feat(smoke): add per-scenario invariant checks and command/action coverage` |
| 5 | **R group regression scenarios** (9, prior to A–H) | `run --tag regression` all PASS | `test(smoke): add regression scenarios pinned to past fixes` |
| 6 | **A–H P0 scenarios** (~23) | `run --tag edit --tag files --tag explorer` etc. groups all PASS | `test(smoke): add P0 functional scenarios (edit, files, panes, explorer)` |
| 7 | **A–H P1 scenarios** (~17) | corresponding `--tag` all PASS; `--repeat 3` no jitter | `test(smoke): add P1 navigation, selection, option and modal scenarios` |
| 8 | **P2 integration & stress** (6) | `--skip-slow` can skip; full `--repeat 3` consistent | `test(smoke): add P2 integration and stress scenarios` |
| 9 | **Wrap-up**: `snapshot` generate baselines + `compare` review, update docstrings and manual | `compare` all MATCH (exit 0) | `chore(smoke): regenerate baselines and refresh harness docs` |

Additional notes:

- Step 1 changes both product code (`keymaps/vim.py`) and tests, still within **one commit**, with the body split into two paragraphs: "product behavior change" and "test entry fix".

- If a batch in steps 5–8 is too large (e.g. P0 23 at once), split into multiple commits by tag (e.g. `test(smoke): add file and buffer scenarios` / `… explorer scenarios`), keep each commit reviewable.

- After each step's commit, if a regression is found introduced by that step, use `git revert <that step's commit>` to precisely undo, rather than piling a fix commit on top.

## Verification Checklist

- [ ] `python -m tools.smoke_test run` → `Total: N ok, 0 fail`, exit 0

- [ ] `python -m tools.smoke_test run --scenario keymap_toggle` → 3/3

- [ ] `run --tag explorer` / `--tag files` etc. group filtering works, output includes group subtotals

- [ ] P2 integration scenarios skipped under `--skip-slow`, and don't flake on full run (`--repeat 3` consistent)

- [ ] Invariant hooks pass for all existing 5 scenarios (proves hooks have no false positives)

- [ ] Deliberately break one state (e.g. don't restore theme in a scenario) → invariant hook judges it FAIL (proves hook is effective, not decorative)

- [ ] `--coverage` outputs command coverage ≥ 60%, action coverage ≥ 50%, uncovered list exportable

- [ ] `pytest -q` all pass (incl. new vim `ctrl+/` case)

- [ ] pyright strict zero diagnostics (`tools` is in `pyproject.toml:46`'s `include`)

- [ ] `snapshot` → writes baselines; then `compare` → all `MATCH`, exit 0

- [ ] full suite time < 60s (single scenario < 3s)

- [ ] view color output once each in PowerShell and narrow terminal (80 cols), confirm no line breaks, no overflow

## Risk Analysis

| Risk | Probability | Impact | Mitigation |
|---|---|---|---|
| vim new `\x1f` branch conflicts with `pending`/`count` state residue | Low | Medium | place branch at very front of `handle_key` and explicitly clear `pending`, `count_str` |
| new binding enters F1 help table, causing help panel SVG baseline drift | Medium | Low | rerun `snapshot` after change to refresh baseline |
| new scenario timing flake (screenshot/worker incomplete) | Medium | Medium | unify `pilot.pause()` advance, assertions only read app state; use `wait_until` polling if needed (reuse `tests/test_app_textual.py:32` helper) |
| total time grows after scenario count increases (42 × avg 1s) | Medium | Medium | report adds per-scenario time + `--tag` / `--scenario` / `--skip-slow` filtering + progress bar; run files in parallel if needed (each subprocess independent `run_test`, must first verify Textual pilot concurrency) |
| new scenarios pollute global singletons (theme/keymap/options) | Medium | High | explicitly reset at scenario end; `run` end uniformly `theme.set_theme("mocha")` as fallback; record theme-related assertions in baseline |
| assertion written wrong (made-up command/action/API names) causing scenario to always fail | Medium | Low | command names follow `commands.py:67-278`, action names follow `actions.py:64-168`; run single scenario before baselining |
| invariant hook false positive (valid scenario judged FAIL) | Medium | Medium | first verify hooks all green on the existing 5 scenarios; toggle hook checks one by one in grayscale, can `--no-invariant` temporarily bypass |
| fuzz scenario (S1) unstable, occasional failure | Medium | High | fixed `--seed`, default only 200 lightweight key presses; print full key sequence on failure for reproduction; separate `stress` tag, default full run but filterable |
| coverage hook (`run_command` / `execute_action` wrapping) changes behavior or misses counts | Low | Medium | only wrap inside smoke runner, not in product code; use counting not replacing, preserve original semantics |
| R group assertion inconsistent with product behavior (historical fix evolved) | Medium | Low | each R scenario annotates the corresponding plan doc and expected behavior in comments; run once on landing to confirm current behavior before fixing assertions |
| Rich not coloring/width anomaly on some Windows consoles | Medium | Low | `Console(soft_wrap=True)`, table `overflow="fold"`, provide `--no-color` / `--width` |
| `snapshot` baseline commit causes frequent conflicts | Low | Medium | baseline only stores checks (no svg) or explicit `.gitignore`; `compare` keeps exit 2 hint when baseline missing |

---

## Follow-up Suggestions

1. Wire `python -m tools.smoke_test compare` into CI (exit code already directly usable), with `--json` for machine-readable results.

2. Scenarios overlap with `tests/test_app_textual.py`; long-term consider reusing stable smoke scenarios as pytest cases in reverse, to avoid two sets of assertions drifting.

3. After report stabilizes, add `--since`/`--history`, appending each `run`'s JSON into a trend file to observe time and pass-rate changes.
