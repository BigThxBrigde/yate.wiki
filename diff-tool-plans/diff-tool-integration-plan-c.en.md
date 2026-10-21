# diff-tool-integration-plan-c（wave-3: L3/L4 integration + architecture guard registration）

> **Implementation status**: ✅ Implemented — 2026-10-05 full reconciliation: document self-description is consistent with code artifacts.

Prerequisite: wave-1, wave-2 acceptance passed (`DiffScreen` can be constructed and run independently).

## Input

- Design decisions D7/D8 (placement table, startup timing); facts F1/F2/F9/F10.

- Boundary clauses touched: **R11** (overlays.py newly adding `editor_view` import must be registered), R5/R7 (commands one-way import editor; table installation still only in app.py), R1 (cli changes add no new app importer), R12 (new code goes through tracing lazy %).

## Exclusive file list

| File | Action |

|---|---|

| `yate/overlays.py` | Modified (add `open_diff`) |

| `yate/commands.py` | Modified (add `:diff`) |

| `yate/cli.py` | Modified (add `--diff` / `--3way` / `--2way`) |

| `yate/app.py` | Modified (CLI request handoff + on_mount trigger) |

| `tests/test_architecture.py` | Modified (R11 registration + R4 guard surface expanded) |

| `tests/test_cli.py` | Modified (CLI validation cases) |

| `tests/test_diff_integration.py` | New (pilot integration smoke) |

## Specific modifications

### 1. ](../../../yate/overlays.py) — `OverlayFlows.open_diff`

- Import section (:11-28) adds: `from yate.editor_view.diffview import DiffScreen` and `from yate.editor_core.document import Document`. The former triggers **R11 registration** (see step 5); `Workspace.is_text_file` is already available (`Workspace` already imported at :28).

- New method placed between `open_command_palette` (:111-114) and `_palette`:

```python

def open_diff(self, paths: list[Path]) -> None:

    """Open the two- or three-way diff overlay for *paths*.



    Mode is derived from the count (2 -> 2way, 3 -> 3way with the

    base/local/remote order).  Missing, non-text or oversized files are

    refused on the message line; the screen never opens half-configured.

    """

```

Behavior (fixed order):

1. `if not self._mounted(): return`; `if isinstance(self._current_screen(), DiffScreen): return` (reuse the reentrancy-prevention pattern of `_open_doc` :102).

2. Count validation: `len(paths)` not 2/3 → `self._message("usage: :diff [--3way] FILE1 FILE2 [FILE3]", "warn")` and return.

3. Per path: not existing → message `"no such file: <p>"` return; `Workspace.is_text_file(p)` false → `"not a text file: <name>"` return.

4. `docs = [Document.open(p) for p in paths]` (synchronous disk read; risk R-2 covered by the next line); any `doc.buffer.line_count > MAX_DIFF_LINES` (constant exported by plan-b) → message `"file too large for diff view: <name> (>20000 lines)"` return.

5. `self.push(DiffScreen(docs, mode="3way" if len(docs) == 3 else "2way", keymaps=self.keymaps, labels=[...role labels base/local/remote or left/right]))`.

- No new injected dependencies: push_screen/prompt/message/mounted/current_screen/keymaps are all existing constructor parameters (:34-70) — the capability injection clause (IKJB0Q) needs no new edge.

### 2. ](../../../yate/commands.py) — `:diff`

- After the "explorer / terminal / diagnostics" section (:272-295), add a "diff" subsection:

```python

def _diff(args: str) -> None:

    tokens = args.split()

    three = False

    names: list[str] = []

    for token in tokens:

        if token in ("-3", "--3way"):

            three = True

        else:

            names.append(token)

    if len(names) == 2 and three:

        editor.message("--3way needs three files", kind="warn")

        return

    if len(names) not in (2, 3):

        editor.message("usage: :diff [--3way] FILE1 FILE2 [FILE3]", kind="warn")

        return

    editor.overlays.open_diff([Path(p) for p in names])



reg("diff", _diff, "compare files in a diff view (:diff [--3way] F1 F2 [F3])")

```

- R5/R7 unaffected: still only imports editor (:13); app.py remains the sole table installer (the importer assertion of guard `test_shell_loads_the_builtin_tables` does not involve commands internals).

### 3. ](../../../yate/cli.py) — `--diff`

- `build_parser()` (:38-174) appends after `--diag` (:168-173):

```python

diff_group = parser.add_mutually_exclusive_group()

diff_group.add_argument("--2way", dest="two_way", action="store_true",

    help="with --diff: force two-way compare (default)")

diff_group.add_argument("--3way", dest="three_way", action="store_true",

    help="with --diff: three-way compare (base local remote)")

parser.add_argument("--diff", dest="diff_files", nargs="+", metavar="FILE",

    help="open the diff view instead of the editor: 2 files = two-way, "

         "3 files = three-way (base local remote)")

```

- epilog (:44-63) appends an example line: `yate --diff old.py new.py    compare two files in the diff view`.

- `main()` appends validation after `args = parser.parse_args(argv)` (:194) (reusing parser.error → exit code 2):

```python

if args.diff_files:

    if args.path:

        parser.error("--diff cannot be combined with a startup path argument")

    if len(args.diff_files) not in (2, 3):

        parser.error("--diff expects 2 or 3 files")

    if len(args.diff_files) == 2 and args.three_way:

        parser.error("--3way requires three files")

    if len(args.diff_files) == 3 and args.two_way:

        parser.error("--2way requires exactly two files")

```

- `YateApp(...)` two constructors (--diag branch :326-334 and normal branch :340-348) both add keyword: `diff_files=[Path(p) for p in args.diff_files] if args.diff_files else None` (the --diag branch also passes it to keep the construction path consistent, but diag does not enter the TUI and does not trigger a push).

- R1 unchanged: still only cli.py imports yate.app.

### 4. ](../../../yate/app.py) — Handoff and trigger

- `__init__` (:85-95) signature appends `diff_files: list[Path] | None = None` (`--3way` semantics already carried by file count, no boolean passed); stores `self._diff_files = diff_files`.

- `on_mount` (:180-200) appends after `await self.editor.on_mount()` (:200):

```python

if self._diff_files:

    self.call_after_refresh(

        self.editor.overlays.open_diff, self._diff_files

    )

```

`call_after_refresh` ensures the base screen has completed its first layout pass before push (same safety level as poll_idle's screen type judgment).

### 5. ](../../../tests/test_architecture.py) — Guard registration

- `UI_FROZEN_FILES["overlays.py"]` (:141-148) set adds `"yate.editor_view.diffview"` (R11: register before use, `test_collaborators_keep_widget_coupling_frozen` takes effect automatically).

- `UI_FREE_PACKAGES` (:98) appends `"editor_core"` (R4 guard surface expanded: `editor_core/diff.py` and the whole package are from now on scanned by the two guards "do not import editor_view / do not import textual.app"). Execution order: first run the architecture tests to confirm the existing `editor_core` is clean, then commit the table (rollback = delete this entry).

- The R4 line in the module docstring (:16-17, :93-97) adds a sentence explaining `editor_core` is now under management (documentation sync obligation).

### 6. `tests/test_cli.py` add cases (reusing the existing parser test style of this file)

| Case | act | assert |

|---|---|---|

| `test_cli_diff_two_files_defaults_two_way` | `build_parser().parse_args(["--diff", "a", "b"])` | `args.diff_files == ["a", "b"]`; `args.three_way is False` |

| `test_cli_diff_three_files_with_flag_parses` | `parse_args(["--diff", "a", "b", "c", "--3way"])` | `args.diff_files == ["a", "b", "c"]`; `args.three_way is True` |

| `test_cli_diff_rejects_positional_conflict` | `pytest.raises(SystemExit)` wrapping `parse_args(["f", "--diff", "a", "b"])` | `exc.value.code == 2` |

| `test_cli_diff_rejects_wrong_file_count` | `parse_args(["--diff", "a"])` inside raises | exit code 2 |

| `test_cli_three_way_requires_three_files` | `parse_args(["--diff", "a", "b", "--3way"])` | exit code 2 |

| `test_cli_two_way_rejects_three_files` | `parse_args(["--diff", "a", "b", "c", "--2way"])` | exit code 2 |

| `test_cli_two_and_three_way_mutually_exclusive` | `parse_args(["--diff", "a", "b", "--2way", "--3way"])` | exit code 2 |

### 7. `tests/test_diff_integration.py` (new, pilot end-to-end)

Host: `YateApp(target=tmp_path)` + `app.run_test(size=(100, 30))` (referencing the YateApp driver style of tests/test_app_textual.py); temporary file fixture same as plan-b.

| Case | act | assert |

|---|---|---|

| `test_command_diff_opens_two_way_screen` | `app.editor.run_command(f"diff {f1} {f2}")`; `pilot.pause()` | `isinstance(app.screen, DiffScreen)`; `len(app.screen.query(DiffPane)) == 2` |

| `test_command_diff_three_files_open_three_panes` | `run_command(f"diff {f_base} {f_local} {f_remote}")` | 3 DiffPanes; regions contain conflict |

| `test_command_diff_bad_arg_count_stays_on_base` | `run_command("diff onlyone")` | `len(app.screen_stack) == 1`; prompt line text contains "usage" |

| `test_command_diff_missing_file_reports_and_stays` | `run_command(f"diff {f1} {nope}")` | screen stack unchanged; prompt line contains "no such file" |

| `test_cli_boot_diff_flag_opens_screen_after_mount` | `YateApp(diff_files=[f1, f2])` run_test; `pilot.pause()` | `isinstance(app.screen, DiffScreen)` |

| `test_diff_close_returns_keys_to_editor` | open diff → `press("escape")` ×2 → `press("x")` | screen stack back to 1; main buffer cursor line contains `"x"` (proves no key residue / double dispatch after modal close, F4+R10) |

| `test_copy_persisted_via_command_flow` | `run_command` open then `press("alt+right")` → `press("ctrl+s")` | f2 on disk == f1 (copy + save full chain) |

## Verification plan (this plan + full gate)

```powershell

.venv\Scripts\python.exe -m pytest tests/test_diff_integration.py tests/test_cli.py -q

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q

python -m pyright yate/ tests/ tools/

.venv\Scripts\python.exe -m pytest tests/ -q

```

- Pass criterion: all exit codes 0; architecture tests still all-green with 22 cases after the guard surface expansion (case count unchanged, guard surface expanded).

- Manual verification (real terminal): `yate --diff a.txt b.txt` visually check two-pane background/navigation/copy/edit/Ctrl+S; `yate --diff base local remote --3way` three-pane with conflict badge; `:diff` with no args shows usage; Esc secondary-confirm text.

## Risks and rollback

- R-6 CLI parsing ambiguity: positional conflict → error immediately (cases lock it); `nargs="+"` swallowing all subsequent positional args is expected behavior.

- R-7 guard surface expansion causing collateral damage: `editor_core` is currently UI-free (buffer/document/search/textobjects all do not import textual/editor_view), run full architecture tests before committing the table to confirm.

- R-4/R-5 same as the main plan risk table; integration cases cover key fallback after close.

- Rollback: this plan is a single commit (`feat(diff): wire diff view into commands, overlays and cli`); revert exits the integration as a whole; plan-a/b artifacts are not broken (guard registration rolls back one line).

## Execution log (2026-10-02, plan-executor actual backfill)

### Actual changes (file:line level, all committed in this worktree)

| File | Change |

|---|---|

| `yate/overlays.py` | Import section :20/:23 adds `yate.editor_core.document.Document` and `yate.editor_view.diffview.MAX_DIFF_LINES, DiffScreen`; `open_diff` :118-158 (placed between `open_command_palette` and `_palette`, reentrancy/count/existence/text-type/line-count validation order per plan) |

| `yate/commands.py` | "diff" subsection :297-316: `_diff` (`-3`/`--3way` stripping, 2-file+flag rejection, count usage prompt, handoff to `open_diff`) + `reg("diff", ...)` |

| `yate/cli.py` | epilog example line :59; `--2way`/`--3way` mutually exclusive group + `--diff` arg :175-195; `main()` validation block :218-228 (`parser.error` ×4); --diag branch :368-370 and normal branch :385-387 both `YateApp` constructors pass `diff_files=` |

| `yate/app.py` | `__init__` signature `diff_files: list[Path] \| None = None` :95, stores `self._diff_files` :166-168; `on_mount` after `await self.editor.on_mount()` does `call_after_refresh(self.editor.overlays.open_diff, self._diff_files)` :205-211 |

| `tests/test_architecture.py` | docstring R4 line adds `editor_core` management note :15-18; `UI_FREE_PACKAGES` comment + set appends `"editor_core"` :95-108 (before committing table, run full architecture tests + grep evidence of 0 `editor_view`/`textual` imports inside editor_core package); `UI_FROZEN_FILES["overlays.py"]` appends `"yate.editor_view.diffview"` :154 |

| `tests/test_cli.py` | `--diff` section :147-192: 7 cases (named and asserted per plan table) + `_expect_cli_error` helper |

| `tests/test_diff_integration.py` | New: host `YateApp(target=tmp_path)` / `YateApp(diff_files=...)` + `run_test(size=(100, 30))`, 7 pilot cases per plan table; file header sets `YATE_PYTHON_LSP=off` same as test_app_textual |

### Acceptance command actual results (all exit code 0)

| Command | Result |

|---|---|

| `.venv\Scripts\python.exe -m pytest tests/test_diff_integration.py tests/test_cli.py -q` | 45 passed (7 + 38), EXIT=0 |

| `.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q` | 22 passed (case count unchanged, all-green after guard surface expansion), EXIT=0 |

| `python -m pyright yate/ tests/ tools/` | 0 errors, 0 warnings, 0 informations, EXIT=0 |

| `.venv\Scripts\python.exe -m pytest tests/ -q` | **1608 passed, 7 skipped** in 264.86s, EXIT=0 |

(Prerequisite evidence for guard surface expansion: before `UI_FREE_PACKAGES` included `editor_core`, the architecture tests had only 1 R11 failure — the pending registration `overlays.py → yate.editor_view.diffview`, all others passed; grep evidence across the whole package showed 0 `editor_view` / `textual` imports inside `editor_core/`, then the table was committed.)

### Deviation log (all with actual evidence, no silent design change)

1. **Working directory positioning**: The execution environment started in the main repo directory (master); the feat/diff-tool worktree referenced in the task document was actually `<worktree>`; all changes and acceptance commands were executed inside that worktree (file contents and branch HEAD verified correct).

2. **test_cli.py cases 3-6 act landed as `main(argv)`**: The plan table writes `parse_args([...])` inside `pytest.raises(SystemExit)`, but per the section 3 spec code style, positional conflict/count/flag-combination validation lives in `main()`'s `parser.error` — argparse parses `["f", "--diff", "a", "b"]`, `["--diff", "a"]`, `["--diff", "a", "b", "--3way"]`, `["--diff", "a", "b", "c", "--2way"]` all normally without raising (verified). Landed as `main(argv)` + assert exit code 2 (assertion target unchanged); case 7 (`--2way --3way`) is thrown natively by argparse's mutually exclusive group at `parse_args`, keeping the table literal.

3. **test_diff_integration.py case 7 key sequence expanded to `alt+down → alt+right → tab → ctrl+s`**: Table abbreviated as `alt+right → ctrl+s`; determined by plan-b's existing verified behavior — when `_current` starts at -1, `_copy` rejects directly (must first `alt+down` to select a hunk, see `tests/test_diffview.py::test_alt_right_copies_hunk_and_diff_recomputes`), and `ctrl+s` only saves the focused pane (must first `tab` to focus the modified target side, see `tests/test_diffview.py::test_ctrl_s_saves_focused_pane_document`). All are plan-b locked behaviors, not new designs; assertion (f2 on disk == f1) unchanged.

4. **Oversize message line value interpolated with `MAX_DIFF_LINES`**: Plan literal `(>20000 lines)`, landed as `f"...(>{MAX_DIFF_LINES} lines)"` — current value is 20000, semantically consistent, and unified with plan-b `check_sizes`'s dynamic message style.
