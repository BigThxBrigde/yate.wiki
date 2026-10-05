# diff-tool-integration-plan-c (wave-3: L3/L4 integration + architecture guard registration)



> **Implementation status**: ✅ Implemented — 2026-10-05 full cross-check: documentation self-description is consistent with the code artifacts.

Prerequisite: wave-1 and wave-2 have passed acceptance (`DiffScreen` can be constructed and run independently).



## Input



- Design decisions D7/D8 (placement table, startup sequence); facts F1/F2/F9/F10.

- Boundary clauses touched: **R11** (new `editor_view` import in overlays.py must be registered), R5/R7 (commands imports editor unidirectionally; table loading still only in app.py), R1 (cli changes must not add new app importers), R12 (new code goes through tracing lazy %).



## Exclusive file list



| File | Action |
|---|---|
| `yate/overlays.py` | Modified (added `open_diff`) |
| `yate/commands.py` | Modified (added `:diff`) |
| `yate/cli.py` | Modified (added `--diff` / `--3way` / `--2way`) |
| `yate/app.py` | Modified (CLI request handoff + on_mount trigger) |
| `tests/test_architecture.py` | Modified (R11 registration + R4 guard surface expansion) |
| `tests/test_cli.py` | Modified (CLI validation cases) |
| `tests/test_diff_integration.py` | Added (pilot integration smoke test) |



## Specific changes



### 1. ](../../../yate/overlays.py) — `OverlayFlows.open_diff`



- Import section (:11-28) additions: `from yate.editor_view.diffview import DiffScreen` and `from yate.editor_core.document import Document`. The former triggers **R11 registration** (see step 5); `Workspace.is_text_file` is already available (`Workspace` is imported at :28).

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

1. `if not self._mounted(): return`; `if isinstance(self._current_screen(), DiffScreen): return` (reuses the reentrancy-prevention pattern of `_open_doc` :102).

2. Count validation: `len(paths)` not 2/3 → `self._message("usage: :diff [--3way] FILE1 FILE2 [FILE3]", "warn")` and return.

3. Per-path: does not exist → message `"no such file: <p>"` and return; `Workspace.is_text_file(p)` is false → `"not a text file: <name>"` and return.

4. `docs = [Document.open(p) for p in paths]` (synchronous disk read, risk R-2 covered by the next line); if any `doc.buffer.line_count > MAX_DIFF_LINES` (constant exported by plan-b) → message `"file too large for diff view: <name> (>20000 lines)"` and return.

5. `self.push(DiffScreen(docs, mode="3way" if len(docs) == 3 else "2way", keymaps=self.keymaps, labels=[... role labels base/local/remote or left/right]))`.

- No new injection dependencies: push_screen/prompt/message/mounted/current_screen/keymaps are all existing constructor parameters (:34-70) — the capability-injection clause (IKJB0Q) requires no new edges.



### 2. ](../../../yate/commands.py) — `:diff`



- Add a "diff" subsection after the "explorer / terminal / diagnostics" section (:272-295):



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



- R5/R7 unaffected: still only imports editor (:13), app.py remains the sole table loader (the importer assertion of guard `test_shell_loads_the_builtin_tables` does not concern commands internals).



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



- Both `YateApp(...)` constructions (--diag branch :326-334 and normal branch :340-348) add the keyword: `diff_files=[Path(p) for p in args.diff_files] if args.diff_files else None` (the --diag branch also passes it to keep the construction path consistent, but diag does not enter the TUI and does not trigger a push).

- R1 unchanged: still only cli.py imports yate.app.



### 4. ](../../../yate/app.py) — Handoff and trigger



- `__init__` (:85-95) signature adds `diff_files: list[Path] | None = None` (the `--3way` semantics is now carried by the file count, no boolean is passed); stores `self._diff_files = diff_files`.

- `on_mount` (:180-200) appends after `await self.editor.on_mount()` (:200):



```python

if self._diff_files:

    self.call_after_refresh(

        self.editor.overlays.open_diff, self._diff_files

    )

```



`call_after_refresh` ensures the base screen has completed its first layout pass before pushing (same-level safety as poll_idle's screen type check).



### 5. ](../../../tests/test_architecture.py) — Guard registration



- `UI_FROZEN_FILES["overlays.py"]` (:141-148) set adds `"yate.editor_view.diffview"` (R11: register before use; `test_collaborators_keep_widget_coupling_frozen` takes effect automatically).

- `UI_FREE_PACKAGES` (:98) adds `"editor_core"` (R4 guard surface expanded: `editor_core/diff.py` and the whole package are from now on scanned by two guards — "do not import editor_view / do not import textual.app"). Execution order: first run the architecture tests to confirm the existing `editor_core` is clean, then commit the table (rollback = remove this item).

- Add a sentence to the R4 line of the module docstring (:16-17, :93-97) explaining `editor_core` governance (documentation-sync obligation).



### 6. `tests/test_cli.py` appended cases (following the existing parser test form of that file)



| Case | act | assert |
|---|---|---|
| `test_cli_diff_two_files_defaults_two_way` | `build_parser().parse_args(["--diff", "a", "b"])` | `args.diff_files == ["a", "b"]`; `args.three_way is False` |
| `test_cli_diff_three_files_with_flag_parses` | `parse_args(["--diff", "a", "b", "c", "--3way"])` | `args.diff_files == ["a", "b", "c"]`; `args.three_way is True` |
| `test_cli_diff_rejects_positional_conflict` | `pytest.raises(SystemExit)` wraps `parse_args(["f", "--diff", "a", "b"])` | `exc.value.code == 2` |
| `test_cli_diff_rejects_wrong_file_count` | `parse_args(["--diff", "a"])` inside raises | exit code 2 |
| `test_cli_three_way_requires_three_files` | `parse_args(["--diff", "a", "b", "--3way"])` | exit code 2 |
| `test_cli_two_way_rejects_three_files` | `parse_args(["--diff", "a", "b", "c", "--2way"])` | exit code 2 |
| `test_cli_two_and_three_way_mutually_exclusive` | `parse_args(["--diff", "a", "b", "--2way", "--3way"])` | exit code 2 |



### 7. `tests/test_diff_integration.py` (new, pilot end-to-end)



Harness: `YateApp(target=tmp_path)` + `app.run_test(size=(100, 30))` (following the YateApp driving form in tests/test_app_textual.py); temporary file fixture is the same as plan-b.



| Case | act | assert |
|---|---|---|
| `test_command_diff_opens_two_way_screen` | `app.editor.run_command(f"diff {f1} {f2}")`; `pilot.pause()` | `isinstance(app.screen, DiffScreen)`; `len(app.screen.query(DiffPane)) == 2` |
| `test_command_diff_three_files_open_three_panes` | `run_command(f"diff {f_base} {f_local} {f_remote}")` | 3 DiffPanes; regions contain conflict |
| `test_command_diff_bad_arg_count_stays_on_base` | `run_command("diff onlyone")` | `len(app.screen_stack) == 1`; prompt line text contains "usage" |
| `test_command_diff_missing_file_reports_and_stays` | `run_command(f"diff {f1} {nope}")` | screen stack unchanged; prompt line contains "no such file" |
| `test_cli_boot_diff_flag_opens_screen_after_mount` | `YateApp(diff_files=[f1, f2])` run_test; `pilot.pause()` | `isinstance(app.screen, DiffScreen)` |
| `test_diff_close_returns_keys_to_editor` | open diff → `press("escape")` ×2 → `press("x")` | screen stack returns to 1; main buffer cursor line contains `"x"` (proving no key residue/secondary dispatch after modal closes, F4+R10) |
| `test_copy_persisted_via_command_flow` | after `run_command` opens `press("alt+right")` → `press("ctrl+s")` | f2 content on disk == f1 (copy + save full chain) |



## Verification plan (this plan + full gate)



```powershell

.venv\Scripts\python.exe -m pytest tests/test_diff_integration.py tests/test_cli.py -q

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q

python -m pyright yate/ tests/ tools/

.venv\Scripts\python.exe -m pytest tests/ -q

```



- Pass criterion: all exit codes 0; architecture tests still show 22 fully green cases after the new guard surface is added (case count unchanged, guard surface expanded).

- Manual verification (real terminal): `yate --diff a.txt b.txt` visually check two-pane background color/navigation/copy/edit/Ctrl+S; `yate --diff base local remote --3way` three panes and conflict badge; `:diff` with no args shows usage; Esc secondary confirmation text.



## Risks and rollback



- R-6 CLI parsing ambiguity: positional argument conflict errors immediately (cases locked); `nargs="+"` swallowing all subsequent positional arguments is expected behavior.

- R-7 guard surface expansion collateral damage: `editor_core` is currently UI-free (buffer/document/search/textobjects none import textual/editor_view), run the full architecture tests before committing the table to confirm.

- R-4/R-5 same as master plan risk table; integration cases cover key fallback after closing.

- Rollback: this plan is a single commit (`feat(diff): wire diff view into commands, overlays and cli`), revert means exiting the integration entirely; plan-a/b artifacts are not broken (guard registration rolls back one line).



## Execution record (2026-10-02, plan-executor actual fill-back)



### Actual changes (file:line level, all committed in this worktree)



| File | Change |
|---|---|
| `yate/overlays.py` | Import section :20/:23 adds `yate.editor_core.document.Document` and `yate.editor_view.diffview.MAX_DIFF_LINES, DiffScreen`; `open_diff` :118-158 (placed between `open_command_palette` and `_palette`, reentrancy/count/existence/text-type/line-count validation order per plan) |
| `yate/commands.py` | "diff" subsection :297-316: `_diff` (`-3`/`--3way` stripping, 2-file+flag rejection, count usage prompt, handoff to `open_diff`) + `reg("diff", ...)` |
| `yate/cli.py` | epilog example line :59; `--2way`/`--3way` mutually exclusive group + `--diff` argument :175-195; `main()` validation block :218-228 (`parser.error` ×4); --diag branch :368-370 and normal branch :385-387 both `YateApp` constructions pass `diff_files=` |
| `yate/app.py` | `__init__` signature `diff_files: list[Path] \| None = None` :95, stores `self._diff_files` :166-168; `on_mount` after `await self.editor.on_mount()` `call_after_refresh(self.editor.overlays.open_diff, self._diff_files)` :205-211 |
| `tests/test_architecture.py` | docstring R4 line adds `editor_core` governance description :15-18; `UI_FREE_PACKAGES` comment + set appends `"editor_core"` :95-108 (before committing the table, run the full architecture tests + grep to evidence 0 `editor_view`/`textual` imports within the editor_core package); `UI_FROZEN_FILES["overlays.py"]` appends `"yate.editor_view.diffview"` :154 |
| `tests/test_cli.py` | `--diff` section :147-192: 7 cases (named and asserted per the plan table) + `_expect_cli_error` helper |
| `tests/test_diff_integration.py` | Added: harness `YateApp(target=tmp_path)` / `YateApp(diff_files=...)` + `run_test(size=(100, 30))`, 7 pilot cases per the plan table; file header sets `YATE_PYTHON_LSP=off` same as test_app_textual |



### Acceptance command actual results (all exit codes 0)



| Command | Result |
|---|---|
| `.venv\Scripts\python.exe -m pytest tests/test_diff_integration.py tests/test_cli.py -q` | 45 passed (7 + 38), EXIT=0 |
| `.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q` | 22 passed (case count unchanged, all green after guard surface expansion), EXIT=0 |
| `python -m pyright yate/ tests/ tools/` | 0 errors, 0 warnings, 0 informations, EXIT=0 |
| `.venv\Scripts\python.exe -m pytest tests/ -q` | **1608 passed, 7 skipped** in 264.86s, EXIT=0 |



(Pre-evidence for guard surface expansion: before `UI_FREE_PACKAGES` included `editor_core`, the architecture tests had only 1 R11 failure — namely the pending `overlays.py → yate.editor_view.diffview` registration, all others passed; after grepping the whole package to evidence 0 `editor_view` / `textual` imports within `editor_core/`, the table was committed.)



### Deviation record (all with actual evidence, no silent design changes)



1. **Working directory location**: The execution environment started in the main repo directory (master); the feat/diff-tool worktree referenced in the task brief is actually `<worktree>`; all changes and acceptance commands were executed within that worktree (file contents verified against the branch HEAD).

2. **act of test_cli.py cases 3-6 landed as `main(argv)`**: The plan table wrote `parse_args([...])` inside `pytest.raises(SystemExit)`, but per the canonical code form in section 3, the positional-conflict/count/flag-combination validation lives in `main()`'s `parser.error` — argparse parses `["f", "--diff", "a", "b"]`, `["--diff", "a"]`, `["--diff", "a", "b", "--3way"]`, `["--diff", "a", "b", "c", "--2way"]` normally without raising (verified). Landed as `main(argv)` + assert exit code 2 (assertion target unchanged); case 7 (`--2way --3way`) is thrown natively by argparse's mutually exclusive group at `parse_args`, keeping the table literal.

3. **key sequence of test_diff_integration.py case 7 expanded to `alt+down → alt+right → tab → ctrl+s`**: The table abbreviated it as `alt+right → ctrl+s`; decided by plan-b's existing verified behavior — when `_current` is initially -1, `_copy` refuses directly (must first `alt+down` to select the hunk, see `tests/test_diffview.py::test_alt_right_copies_hunk_and_diff_recomputes`), and `ctrl+s` only saves the focused pane (must first `tab` to focus the modified target side, see `tests/test_diffview.py::test_ctrl_s_saves_focused_pane_document`). Both are behaviors already locked by plan-b, not new designs; the assertion (f2 == f1 on disk) is unchanged.

4. **the line-count value in the overflow message uses `MAX_DIFF_LINES` interpolation**: The plan literal was `(>20000 lines)`, landed as `f"...(>{MAX_DIFF_LINES} lines)"` — the current value is 20000, semantics are consistent, and it unifies with the dynamic message style of plan-b's `check_sizes`.
