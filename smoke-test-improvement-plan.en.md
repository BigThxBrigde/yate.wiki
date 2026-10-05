# Smoke Test Improvement Plan


> **Implementation status**: ✅ Implemented — 2026-10-05 full review: documentation claims are consistent with code artifacts.

>

> - Skeleton split per Task 3: under `tools/smoke_test/`,

>   `cli.py` / `report.py` / `baselines.py` / `harness.py` / `testsuite.py`

>   + `scenarios/` (`core` / `edit` / `search` / `files` / `panes` / `explorer` /

>   `view` / `integration` / `regression` / `stress` / `aliases` / `_base`),

>   `scenarios/__init__.py` aggregates each module's `SCENARIOS` and re-exports them.

> - `smoke_baselines/` is checked in (`*.json`); the CLI supports `--tag` / `--scenario` /

>   `--coverage` / `--json` / `--no-invariant` / `--repeat` / `--seed` /

>   `--svg*` / `--skip-slow` / `--no-color` / `--width` / `--quiet` /

>   `--fail-only` / `--report` and other options.

> - The product defects from Task 1 are fixed: vim keymap supports `ctrl+/` to switch back to vsc; scenario entries now use

>   F5 (`:` is an unbound key in vsc mode).

> - Total scenario count is about 59 (including the R regression group and S stress group); global invariant hooks are wired in.



## Divergence from Current Implementation (write-back, 2026-09-22)


- **The §current-state inventory is outdated**: `theme_switch` / `help_modal` now use the F5 entry,

  `keymap_toggle` is fixed; the baseline directory **exists** (**2026-09-28 check: path is

  `tools/smoke_test/smoke_baselines/`, not `tools/smoke_baselines/`; now 63 `.json`**,

  previously recorded as 62), and `compare` no longer necessarily prints `no baselines`.

- **Report rendering**: no longer centralized in `testsuite.py::_print_table` (lines 232–249),

  now split into `tools/smoke_test/report.py`; `testsuite.py` only keeps `main` and re-exports.

- **File organization** (consistent with Task 3's proposal): `cli.py` / `report.py` / `baselines.py` /

  `harness.py` / `testsuite.py` + `scenarios/` (13 modules), `SCENARIOS` aggregated by

  `scenarios/__init__.py` in the order core→feature groups→regression/stress.

- **CLI options** provided: `--tag` / `--scenario` / `--coverage` / `--json` /

  `--report` / `--no-invariant` / `--repeat` / `--seed` / `--svg` /

  `--svg-rows` / `--skip-slow` / `--no-color` / `--width` / `--quiet` /

  `--verbose` / `--fail-only`.

- **Scenario count**: about 59–62 `Scenario(` definitions (including the R regression group and S stress group).



> Goal: turn `python -m tools.smoke_test` from "3 failures" into a fully green baseline, add scenarios covering high-frequency user paths, and turn the PASS/FAIL report into an at-a-glance color report.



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



- 5 scenarios / 19 checks total, 3 failed.

- `tools/smoke_baselines/` **does not exist**; the `compare` subcommand currently always prints `no baselines` and exits 2.

- Report rendering is centralized in `tools/smoke_test/testsuite.py::_print_table` (lines 232–249), plain `print` with no color, no summary, no timing.



---



## Task 1: Fix the 3 Failing Smoke Tests



### 1.1 `theme_switch` / `help_modal` — `:` is not a bound key in vsc mode



**Root cause (located, not guessed):**



`yate/keymaps/vsc.py:88-91` has an explicit comment:



```python

# NOTE: ":" is intentionally not bound in vsc mode - it is typed

# literally. Reach the ex command line with F5 (or the command

# palette via alt+shift+p).

_k("<f5>", "command_prompt", "Ex command line (:w :q :e :! ...)", VIEW),

```



The smoke script at lines 157 and 176 used `await pilot.press("colon")` to try to enter the command line; in vsc mode `:` is only typed into the buffer as a literal character, so the subsequent `theme latte` / `help` text also goes into the buffer, and `enter` just inserts a newline — the command is never executed, so the theme stays `mocha` and the modal never opens.



The manual `yate/resources/manual.en.md:328` also states "`:` is not a vsc-mode binding".



**Measured evidence** (temporary probe script, since deleted):



```

prompt mode: command                 # prompt_bar.active_mode after F5

theme after :theme latte: latte      # F5 → "theme latte" → enter takes effect

stack after :help: 2                 # F5 → "help" → enter → HelpScreen

```



**Fix:** change the entry of these two scenarios from `colon` to `f5` (keep the command text without a leading `:` — `PromptBar` displays the `:` prefix itself, and the input content is the command name itself).



```python

# theme_switch

await pilot.press("f5")          # was: await pilot.press("colon")

await pilot.pause()

for ch in "theme latte":

    await pilot.press(ch)

```



`help_modal` is the same. `_type_save_find` uses `ctrl+f` (`find` is bound) and is unaffected; if vim scenarios are added later, `:` is the valid entry in vim mode (`yate/keymaps/vim.py:392`).



**Verification:** `python -m tools.smoke_test run --scenario theme_switch --scenario help_modal` → both PASS.



---



### 1.2 `keymap_toggle` — vim keymap lacks the `ctrl+/` binding, so switching is one-way



**Root cause (located):**



- `yate/keymaps/vsc.py:99`: `_raw("\x1f", "toggle_keymap", "Toggle vsc/vim keymap (ctrl+/)", VIEW)` — vsc side has the binding.

- `yate/keymaps/vim.py`: the whole file has no `\x1f`, no `toggle_keymap` (grep only hits vsc.py).

- vim's `handle_key` (`vim.py:107`) only looks up the binding table for `_FUNCTION_KEYS` (F1–F12); other keys go through normal-mode dispatch; `\x1f` is not a printable character and is ultimately silently ignored.



**Measured evidence:** first `ctrl+/` → `vim`; second `ctrl+/` → still `vim`; using `:vsc` can switch back.



This contradicts the manual `manual.zh.md:242` / `manual.en.md:256` "``Ctrl+/` toggles between the two keymaps" — **this is a product defect, not a wrongly written test**, so fixing the product is recommended over changing the test.



**Fix (recommended A):** add a raw-key branch at the start of `yate/keymaps/vim.py::VimKeymap.handle_key`, and add a help entry in `build_bindings()` (the F1 panel and `lookup` share this table; `\x1f` is not a single character, so it does not conflict with normal-mode single-key commands).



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



The `toggle_keymap` action is registered in `yate/actions.py:168`, and `YateApp.toggle_keymap()` is in `app.py:584`, so it can be called directly.



**Alternative B (not recommended):** change the scenario's second assertion to switch back via the `:vsc` command (measured to work). This makes the test green but hides the defect "the manual promises bidirectional switching but it is actually one-way".



**Verification:**



1. `python -m tools.smoke_test run --scenario keymap_toggle` → 3/3 PASS.

2. Add a `tests/` case: construct vim keymap → dispatch `\x1f` → assert `app.keymap_name == "vsc"` (place it in `tests/test_app_textual.py`, same style as the existing headless tests).

3. `pytest -q` with no regression.



---



## Task 2: Massively Expand Smoke Scenarios (5 → ~59)



The existing 5 scenarios only cover "input/save/find", "quick open", "keymap toggle", "theme", and "help modal". Editing semantics, selection, replace, split panes, file tree, command palette, quit guard, and other main paths are entirely blank. Fill in **54 new scenarios** by functional surface (P0 27 / P1 21 / P2 6), with two dedicated groups to "guard stability":



- **R group (regression guard)**: pin each historically documented fix from `.trae/documents/` to a smoke test to prevent regressions.

- **S group (stability & invariants)**: stress / boundary / random keypresses, plus a set of **automatic global invariant checks executed for every scenario**.



### 2.1 Tagging



Add a `tags: tuple[str, ...]` field to `Scenario`, paired with the `--tag` filter added in Task 3, to make it easy to run only one functional surface (e.g. `run --tag explorer`) or only regressions (`run --tag regression`). Tag set: `edit` / `select` / `search` / `files` / `panes` / `explorer` / `command` / `view` / `integration` / `regression` / `stress`.



### 2.2 Scenario List



**A. Editing & History `edit`**



| # | Scenario | P | User path | Key assertions |
|---|---|---|---|---|
| A1 | `undo_redo` | P0 | input → `ctrl+z` → `ctrl+y` | `buffer.lines` returns to original / restored; `doc.modified` |
| A2 | `duplicate_delete_line` | P0 | `ctrl+d` duplicate line, `ctrl+shift+k` delete line | line count, first-line content |
| A3 | `move_line_block` | P0 | `alt+↑` / `alt+↓` move line | two lines swap order |
| A4 | `indent_outdent` | P0 | `ctrl+]` indent, `shift+tab` outdent | leading-space count |
| A5 | `join_lines` | P0 | `ctrl+j` join lines | line count -1, joined text |
| A6 | `clipboard_roundtrip` | P0 | selection `ctrl+c` → move → `ctrl+v`; whole line `ctrl+x` | `buffer.selected_text()`, `has_selection()`, pasted text |
| A7 | `word_motion_bounds` | P1 | `ctrl+←/→` word jump, `home/end`, `ctrl+home/end` | `buffer.cursor` row/col |
| A8 | `autoindent_newline` | P1 | indented line Enter keeps indent, `tab` inserts | new-line prefix spaces |
| A9 | `vim_modal_editing` | P0 | `:vim` → `i` insert → `esc` → `dd` → `:w` | buffer content, vim mode enum, file on disk |

**B. Selection `select`**



| # | Scenario | P | User path | Key assertions |
|---|---|---|---|---|
| B1 | `selection_extend_clear` | P1 | `shift+←` extend → `esc` clear | `has_selection()` True→False, `selected_text()` |
| B2 | `select_all_indent` | P1 | `ctrl+a` select all + indent | all lines indented, `anchor` cleared |

**C. Search / Replace / Jump `search`**



| # | Scenario | P | User path | Key assertions |
|---|---|---|---|---|
| C1 | `find_next_prev_wrap` | P0 | `ctrl+f` find, `f3` next, wrap | `search.query`, `search.index` wraps |
| C2 | `replace_single_all` | P0 | `f4` two inputs (find str / replace str), single + all | `buffer.lines` after replace |
| C3 | `goto_line_two_ways` | P0 | `ctrl+g` jump to line and `:42` | `buffer.cursor[0]` |
| C4 | `find_backward` | P1 | `?` reverse find (`find_back` mode) | `search.matches` hit direction, `index` |

**D. File / Tab / Quit `files`**



| # | Scenario | P | User path | Key assertions |
|---|---|---|---|---|
| D1 | `open_path_prompt` | P0 | `ctrl+o` input path to open | `doc.name`, `doc.path` |
| D2 | `save_as_flow` | P0 | `:w other.txt` save as | new file exists, `doc.path`/tab name updated, `modified=False` |
| D3 | `new_buffer_close_tab` | P0 | `ctrl+n` new → `ctrl+w` close | `len(app.docs)`, `doc_index` converges |
| D4 | `tab_cycle` | P0 | `ctrl+pgdn/pgup` between two files (or `:bn/:bp`) | `doc_index`, `doc.name` alternate |
| D5 | `welcome_screen` | P0 | welcome screen on startup with no target | buffer is welcome content, no path |
| D6 | `quit_guard_wq` | P0 | dirty buffer `:q` blocked → `:wq` save & quit / `:q!` force quit | still running + warn message when blocked; `:wq` writes to disk and quits |
| D7 | `filetype_override` | P0 | `.py` auto-detected → `:set filetype=md` → `auto` restored | `doc.filetype`, `filetype_override`, `app.mode_label()` |

**E. Split Panes `panes`**



| # | Scenario | P | User path | Key assertions |
|---|---|---|---|---|
| E1 | `split_vs_sp_only` | P0 | `:vs` / `:sp` / `:only` / `:close` | `app.panes.leaf_count` 1→3→1 |
| E2 | `split_with_file` | P1 | `:vs other.txt` split and open specified file | leaf count, active doc name |
| E3 | `pane_focus_window_keys` | P1 | `ctrl+w` + direction/`ctrl+w` combo to move focus | focused leaf changes, hint shown for single pane |

**F. File Tree `explorer`**



| # | Scenario | P | User path | Key assertions |
|---|---|---|---|---|
| F1 | `explorer_visibility_focus` | P0 | `ctrl+b` show/hide, `ctrl+e` focus, `ctrl+1` back to editor | `explorer_tree` visibility, focused widget |
| F2 | `explorer_crud` | P0 | prompt three stages: new file / rename / delete | disk file existence, `app.docs` path sync, tree refresh |
| F3 | `explorer_delete_open_folder` | P0 | delete a folder containing an open tab | tab closed, `app.docs` converges (**covers the just-fixed LSP `didClose` path**) |
| F4 | `explorer_hidden_toggle` | P1 | `:set show_hidden=on` | `workspace.show_hidden` and tree node count change |

**G. Command / Modal / Appearance `command` `view`**



| # | Scenario | P | User path | Key assertions |
|---|---|---|---|---|
| G1 | `command_palette_run` | P0 | `alt+shift+p` fuzzy-select and run command | panel on/off, command takes effect (e.g. theme name changes) |
| G2 | `theme_switch_invalid` | P0 | `:theme` with no args lists, `:theme nope` invalid name | no switch on invalid, error message shown |
| G3 | `command_history_recall` | P1 | up/down keys in command line to recall history | `prompt_bar` input value |
| G4 | `manual_changelog_modals` | P1 | `F8` manual, `:changelog` | `screen_stack` 2 → 1 (restored after returning) |
| G5 | `set_options_matrix` | P1 | `:set keymap/theme/show_hidden/terminal_height`, including invalid values | each option takes effect, invalid value only warns and does not apply |
| G6 | `status_mode_label` | P1 | status bar label on vim mode switch | `app.mode_label()` text changes with mode |

**H. Integration / Boundary `integration` (P2, verify determinism before including)**



| # | Scenario | User path | Notes |
|---|---|---|---|
| H1 | `shell_command_output` | `F2` runs `python -c "print(...)"` output overlay | Windows has no `echo` executable, always use `sys.executable` |
| H2 | `terminal_panel_toggle` | `` ctrl+` `` toggle integrated terminal | spawns subprocess, slow and platform-dependent, can be marked `slow` |
| H3 | `diagnostics_empty_state` | `:diagnostics` behavior when LSP is off | assert empty-state text, no real server needed |
| H4 | `large_file_scroll` | 2000-line file `page_down` paging | assert viewport top advances, avoid asserting concrete rendering |

### 2.3 Coverage Matrix (scenario group → module under test)



| Scenario group | Main coverage |
|---|---|
| A / B | `editor_core/buffer.py`, `keymaps/vsc.py`, `keymaps/vim.py` |
| C | `editor_core/search.py`, `app.py` find/replace flow |
| D | `app.py` (save/quit/docs/tabs), `editor_core/document.py`, `editor_syntax/` |
| E | `editor_view/panes.py`, `app.py` pane commands |
| F | `app_features/explorer.py` (incl. the just-fixed LSP `didClose`), `editor_view/explorer.py` |
| G | `app_features/commands.py`, `editor_view/commandline.py`, `palette.py`, `manual.py`, `editor_view/theme.py` |
| H | `app_features/terminal.py`, `diagnostics.py`, `editor_view/editor.py` |

### 2.4 Authoring Conventions



- All run headless under `pilot.run_test()`, no real terminal touched.

- No side effects: `YATE_PYTHON_LSP=off` (already `setdefault` at top of testsuite), no font installation, no network; shell/terminal scenarios limited to P2 and use `sys.executable -c`.

- Only use `pilot.pause()` to advance; no `sleep` gambling on timing; when truly needing to wait for async completion, use a polling helper (reuse `wait_until` from `tests/test_app_textual.py:32`).

- Assertions always read app state (`app.doc` / `app.buffer` / `app.docs` / `app.panes` / `app.search` / `app.prompt_bar` / `app.screen_stack` / `theme.active()`); screenshots are only for svg baselines.

- Single-scenario target < 3s, full suite < 60s; `pause()` after each keypress.

- Each scenario uses its own `tmp` subdirectory, with fixed file names and content (avoid path-sort/time affecting baselines).

- **Global singleton state must be restored**: theme, keymap, `show_hidden`, etc. must be explicitly reset at scenario end (the existing `theme_switch` already does this), otherwise results depend on execution order.

### 2.5 Implementation Notes



1. Write each scenario as `async def _xxx(tmp: Path) -> ScenarioResult`, reusing the `Check(label, expected, actual)` + `_snapshot(app, tmp)` structure.

2. Add a `tags` field to `Scenario` and append to `SCENARIOS` (`testsuite.py:189`); once the scenario count grows, it is recommended to split by tag into `scenarios/` submodules (see Task 3 file split).

3. After all are added, run `python -m tools.smoke_test snapshot` to generate baselines `*.json`.

   **(2026-09-28 check)** The baseline directory is now **`tools/smoke_test/smoke_baselines/`**

   (the default output directory is `baselines.default_baseline_dir()`), checked in, now **63** `.json`;

   `--outdir DIR` can also be used to specify a different one.

4. Command names follow the registry in `yate/app_features/commands.py:67-278` (`w/write`, `q/quit`, `q!`, `wq`, `e/edit`, `sp/split`, `vs/vsplit`, `only`, `close`, `bn/bp`, `bd`, `set`, `theme`, `filetype`, `help`, `manual`, `changelog`, `explorer`, `diagnostics`…), and action names follow `yate/actions.py:64-168`, to avoid fabrication.

### 2.6 R Group: Regression Guard `regression` (prevent historical fixes from regressing)



The fixes accumulated in `.trae/documents/` are all real pitfalls that have been hit, but **none of them is covered by smoke** — breakage would go unnoticed. Pin each one:



| # | Scenario | P | Guarded fix | User path & assertions |
|---|---|---|---|---|
| R1 | `regress_wq_multi_tab` | P0 | `wq-safety-plan` (multi-tab dirty silently discarded) | two tabs, `:wq` after saving only the current tab → **should NOT quit**; assert still running, `len(app.docs)` not lost, warn shown |
| R2 | `regress_unicode_save` | P0 | `wq-safety-plan` (`UnicodeEncodeError` uncaught → process terminates) | save a buffer containing characters the current encoding cannot represent → assert app did not crash, `doc.modified` still True, error message shown |
| R3 | `regress_typing_flicker` | P0 | `typing-flicker-debounce-plan` + `highlight-comment-flicker-plan` | type 20 characters consecutively → assert highlight token cache does not fully decolor the screen after keystrokes (`_tokens_for` non-empty, `content_version` monotonic) |
| R4 | `regress_split_panes` | P0 | `split-panes-plan` | `:vs`/`:sp`/`:only` leaf count and focus stable (different angle from E1: here assert **focus is bound to the document** and does not cross over) |
| R5 | `regress_tab_click` | P1 | `scrollbar-tab-click-plan` | click a non-active tab on `#tabbar` to switch documents (first confirm `pilot.click()` works in this Textual version) |
| R6 | `regress_overlay_theme` | P1 | `overlay-theme-consistency-plan` | switch to latte then open F1/F8/output overlay, assert overlay tokens share the same source as the main theme |
| R7 | `regress_completion_staleness` | P1 | `completion-staleness-check-plan` | after triggering completion, keep typing → no stale items pop up / are accepted (buffer-words path when LSP off) |
| R8 | `regress_diagnostics_cmd` | P1 | `diag-command-plan` | `:diagnostics` does not crash and gives empty-state hint when LSP is off |
| R9 | `regress_theme_expansion` | P1 | `themes-expansion-plan` | iterate `theme.available()` switching one by one and restoring, assert no exception and final state is mocha |

> The value of the R group is not "testing a few more paths" but **turning incidents into assertions**: for each new historical fix, add a row to this table. It is recommended to keep a separate `HISTORY_FIXES` comment outside `tests/`, marking the plan document each row corresponds to, for easy traceability.

### 2.7 S Group: Stability & Invariants `stress`



| # | Scenario | P | User path | Assertions |
|---|---|---|---|---|
| S1 | `stress_key_fuzz` | P1 | fixed-seed pseudo-random 200 keypresses (printable chars + a few editing keys) | app still running, buffer saveable, cursor valid, no uncaught exception |
| S2 | `stress_many_tabs` | P1 | open 20 files consecutively then close one by one | `app.docs` converges to 1, `doc_index` valid, no residue |
| S3 | `stress_rapid_toggles` | P1 | rapidly toggle theme / keymap / file tree 10 times each | final state consistent (theme mocha, keymap vsc, tree visibility restored), no exception midway |
| S4 | `stress_reopen_same_file` | P1 | open → modify without saving → close → reopen | reads disk content, not in-memory residue |
| S5 | `stress_large_file` | P2 | 5000-line file: open → insert at end → save | line count matches disk, acceptable time |
| S6 | `stress_long_line` | P2 | single line 10000 chars: render + cursor move | no crash, cursor does not go out of bounds |

**Global invariant hook (runs through all scenarios, including the existing 5)** — this is the highest cost-performance step for "adding cases to ensure stability":



The runner automatically appends a hidden set of checks `assert_invariants(app)` after each scenario; failure of any one makes that scenario FAIL:



1. Cursor valid: `0 <= row < len(buffer.lines)` and `0 <= col <= len(buffer.lines[row])`;

2. Stack clean: in non-modal scenarios `len(app.screen_stack) == 1`;

3. No uncaught exception: the scenario never entered a crash state (`app.return_code is None` and not thrown to pilot);

4. Global singleton restored: theme / keymap / `show_hidden` return to the value before the scenario started (runner auto-snapshots → restores → compares);

5. Save consistency: for any scenario that asserted `saved`, re-read disk and compare with `buffer.lines`;

6. Editing reversible: before an editing-type scenario ends, `undo` to the bottom of the stack and assert it can return to the initial text.

### 2.8 Coverage Metrics (turn "how much was tested" into a quantifiable indicator)



Scenario count alone is not enough to show stability. Add two counting hooks to the runner:



- Wrap `app.run_command`: record command names executed by smoke;

- Wrap `app.execute_action`: record action names triggered.



The report adds `--coverage`: output `commands 28/33 (85%)`, `actions 24/48 (50%)` and the **uncovered list** (compared against `CommandRegistry.names()` / `ActionRegistry.names()`). Goal: first achieve command coverage ≥ 60%, action coverage ≥ 50%, then fill scenarios by the gap. This way new scenarios are no longer added by feel, but against the gap.

---



## Task 3: Make the Output Report More Beautiful and Intuitive



### Existing Visual Problems



`_print_table` (`testsuite.py:232-249`) currently: plain text no color; failures and successes mixed with no hierarchy; `expected=.. actual=..` all laid out flat; svg lines printed with `[:100]!r` repr noise; no timing, no summary, no progress; `compare`'s `MATCH/DRIFT` and diff are likewise unhighlighted.



### Redesign (Rich — already brought in with textual, no new dependency)



1. **Header overview Panel**: yate version, `python` / `textual` version, terminal width, start time, total scenario count.

2. **Run-time progress**: `rich.progress.Progress` or `console.status(...)` showing "running 3/15 split_panes" to avoid long periods with no output.

3. **Result Table** (columns: scenario / status / check count / time):

   - status column `✔ PASS` (green) / `✘ FAIL(1)` (red);

   - check-count column renders `7/8`, the cell turns red on failure;

   - table `box=rich.box.SIMPLE_HEAVY`, `overflow="fold"`, narrow terminals do not break layout.

4. **Failure details expanded by default, success collapsed by default**: only render failed `Check`s as two lines (`expected` / `actual`), with the first differing character highlighted with a red background (`rich.text.Text` segments); success items are listed one by one only under `--verbose`, otherwise only the count is shown.

5. **SVG line visualization**: put into a `Panel`, sorted by y, clipped to terminal width, with `!r` removed; `--svg` defaults to 6 lines, new `--svg-rows N` adjustable.

6. **Tail summary**: total check pass rate + progress bar (`█░` or `BarColumn`), total elapsed time, exit-code hint (`exit 1` explained in red).

7. **`compare` coloring**: `MATCH` green / `DRIFT` red; diff lines use `+` (added, green), `-` (missing, red), `~` (drift, yellow), with `~` lines rendering baseline / current dual-line comparison.

8. **Group subtotals**: after the scenario count grows from 5 to about 42, a single table is too long — render multiple Tables grouped by `tag`, each group with a subtotal row (`edit 9/9`, `explorer 4/4`), failure groups sorted first.

9. **Coverage block**: with `--coverage`, render the command/action coverage and uncovered list as a separate section (see 2.8), with gap items highlighted, for easy scenario filling.

10. **New CLI options**: `--tag` (filter by functional surface, repeatable) / `--no-color` / `--json PATH` (for CI machines) / `--quiet` / `--fail-only` / `--svg-rows N` / `--width N` / `--skip-slow` (skip P2) / `--repeat N` (run N times to check flakiness) / `--seed N` (fuzz scenario seed). Keep exit-code semantics (0 all pass, 1 has failures, 2 no baseline).

10. **Optional**: `--report out.html` exports an archivable color report via `console.save_html()`.

### Code Organization (recommended, nearly necessary once scenarios grow)



`testsuite.py` is already 324 lines; adding 37 more scenarios would bloat it to 1200+. Split into:



```

tools/smoke_test/

  scenarios/           # split by tag into files: edit.py / files.py / panes.py / explorer.py / ...

  report.py            # Rich rendering (header / grouped tables / failure details / summary)

  baselines.py         # snapshot + compare + diff

  cli.py               # argparse subcommands

  testsuite.py         # keep only main and re-exports (compatible with existing import paths)

```



`python -m tools.smoke_test` and `from .testsuite import main` remain unchanged.

---



## Implementation Order (commit locally upon each step)



**Commit convention**: follow `.trae/rules/git-commit-message.md` (`type(scope): subject`, subject and body in English); each step is an **atomic commit** — containing only that step's changes, with that step's verification run before committing; only `commit`, no `push`. This way any problem in any step can be precisely located and reverted individually.



| Step | Content | Verification before commit | Commit message |
|---|---|---|---|
| 1 | **Fix failures**: 1.1 change two scenarios to `f5`; 1.2 add `\x1f` branch in `vim.py` + add `tests/` case | `run --scenario keymap_toggle` 3/3; `pytest -q` all pass | `fix(smoke): reach the command line with f5 and bind ctrl+/ in vim keymap` |
| 2 | **Scaffold**: `Scenario` adds `tags`; split `testsuite.py` into `scenarios/ + report.py + baselines.py + cli.py`, migrate the original 5 scenarios | `python -m tools.smoke_test run` output identical to before split; `--help` unchanged | `refactor(smoke): split harness into scenarios/report/baselines/cli and tag scenarios` |
| 3 | **Report beautify**: Rich header/grouped tables/failure details/summary, incl. `compare` coloring | full `run` result unchanged; no break at 80-col narrow terminal | `feat(smoke): render results with rich (grouped tables, failure diffs, summary)` |
| 4 | **Hooks**: global invariant checks + command/action coverage counting | existing 5 scenarios all invariants green; deliberately breaking one can be judged FAIL | `feat(smoke): add per-scenario invariant checks and command/action coverage` |
| 5 | **R group regression scenarios** (9, prior to A–H) | `run --tag regression` all PASS | `test(smoke): add regression scenarios pinned to past fixes` |
| 6 | **P0 scenarios of A–H** (~23) | `run --tag edit --tag files --tag explorer` etc. groups all PASS | `test(smoke): add P0 functional scenarios (edit, files, panes, explorer)` |
| 7 | **P1 scenarios of A–H** (~17) | corresponding `--tag` all PASS; `--repeat 3` no flake | `test(smoke): add P1 navigation, selection, option and modal scenarios` |
| 8 | **P2 integration & stress** (6) | skippable under `--skip-slow`; full `--repeat 3` consistent | `test(smoke): add P2 integration and stress scenarios` |
| 9 | **Wrap-up**: `snapshot` generates baselines + `compare` review, update docstrings and manual | `compare` all MATCH (exit 0) | `chore(smoke): regenerate baselines and refresh harness docs` |

Supplementary notes:



- Step 1 changes both product code (`keymaps/vim.py`) and tests in **one commit**, with the body split into two paragraphs explaining "product behavior change" and "test entry fix".

- If a batch in steps 5–8 is too large (e.g. P0 of 23 at once), split into multiple commits by tag (e.g. `test(smoke): add file and buffer scenarios` / `… explorer scenarios`), keeping each commit reviewable.

- After each step's commit, if a regression introduced by that step is found, use `git revert <that step commit>` to precisely undo, rather than stacking a fix commit on top.

## Verification Checklist



- [ ] `python -m tools.smoke_test run` → `Total: N ok, 0 fail`, exit 0

- [ ] `python -m tools.smoke_test run --scenario keymap_toggle` → 3/3

- [ ] `run --tag explorer` / `--tag files` etc. group filtering works, output includes group subtotals

- [ ] P2 integration scenarios are skipped under `--skip-slow`, and do not flake on full run (`--repeat 3` results consistent)

- [ ] Invariant hooks pass for all existing 5 scenarios (shows the hook itself has no false positives)

- [ ] Deliberately breaking one state (e.g. not restoring theme within a scenario) → invariant hook judges it FAIL (proves the hook is effective, not decorative)

- [ ] `--coverage` outputs command coverage ≥ 60%, action coverage ≥ 50%, uncovered list exportable

- [ ] `pytest -q` all pass (incl. the new vim `ctrl+/` case)

- [ ] pyright strict zero diagnostics (`tools` is inside the `include` at `pyproject.toml:46`)

- [ ] `snapshot` → writes baselines; then `compare` → all `MATCH`, exit 0

- [ ] Full suite time < 60s (single scenario < 3s)

- [ ] View color output once each in PowerShell and a narrow terminal (80 cols), confirm no line break, no overflow

## Risk Analysis



| Risk | Probability | Impact | Mitigation |
|---|---|---|---|
| vim new `\x1f` branch conflicts with leftover `pending`/`count` state | Low | Medium | place branch at the very front of `handle_key` and explicitly clear `pending`, `count_str` |
| new binding enters F1 help table, causing help panel SVG baseline drift | Medium | Low | rerun `snapshot` to refresh baseline after change |
| new scenario timing flake (screenshot/worker not finished) | Medium | Medium | uniformly advance with `pilot.pause()`, assert only app state; use `wait_until` polling when necessary (reuse helper from `tests/test_app_textual.py:32`) |
| total time grows after scenario count increases (42 × avg 1s) | Medium | Medium | report adds per-scenario timing + `--tag` / `--scenario` / `--skip-slow` filtering + progress bar; split files to run in parallel if necessary (each subprocess independent `run_test`, need to verify Textual pilot can run concurrently first) |
| new scenarios pollute global singletons (theme/keymap/options) | Medium | High | explicitly reset at scenario end; unified `theme.set_theme("mocha")` fallback at `run` end; record theme-related assertions in baseline |
| assertion written wrong (fabricated command name/action name/API) causing scenario to always fail | Medium | Low | command names follow `commands.py:67-278`, action names follow `actions.py:64-168`; run single scenario first before baselining |
| invariant hook false positive (valid scenario judged FAIL) | Medium | Medium | first verify hook all green on the existing 5 scenarios; enable hook checks one by one in grayscale, can temporarily bypass with `--no-invariant` |
| fuzz scenario (S1) unstable, occasional failure | Medium | High | fixed `--seed`, default only 200 lightweight keypresses; print full keypress sequence on failure for reproduction; separate `stress` tag, run by default in full but filterable |
| coverage hook (`run_command` / `execute_action` wrapper) changes behavior or undercounts | Low | Medium | only wrap inside smoke runner, not in product code; count rather than replace, preserving original semantics |
| R group assertion inconsistent with product behavior (historical fix evolved) | Medium | Low | each R scenario marks the corresponding plan document and expected behavior in comments; run once on landing to confirm current behavior before fixing the assertion |
| Rich does not color / width abnormal on some Windows consoles | Medium | Low | `Console(soft_wrap=True)`, table `overflow="fold"`, provide `--no-color` / `--width` |
| baseline check-in causes frequent conflicts | Low | Medium | baseline stores only checks (no svg) or explicitly `.gitignore`; `compare` keeps exit 2 hint when baseline missing |

---



## Follow-up Suggestions



1. Wire `python -m tools.smoke_test compare` into CI (exit code is already directly usable), paired with `--json` for machine-readable results.

2. There is overlap between scenarios and `tests/test_app_textual.py`; long-term consider reusing stable smoke scenarios in reverse as pytest cases to avoid two sets of assertions drifting.

3. After the report is stable, add `--since`/`--history`, appending each `run`'s JSON into a trend file to observe changes in time and pass rate.
