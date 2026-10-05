# Code Coverage + Test Supplement Plan



> **Implementation Status**: ✅ Implemented — 2026-10-05 full verification: the document's self-description matches the code artifacts.



The current repository has fairly complete tests, but has two gaps:



1. **No line coverage**: `tests/` (25 files / 620 cases) has no line/branch coverage tool; the dev dependencies in `pyproject.toml` only include `pyright`+`pytest`, without `coverage.py`/`pytest-cov`.

2. **The smoke test's `--coverage` is "command/action registration usage rate"** (`tools/smoke_test/harness.py`'s `track_coverage`), which counts which `:command`s and actions are triggered by scenarios — **not line coverage** — these are two different semantics and must not be confused.



Goal: Introduce true **line coverage** (`coverage.py`) for unit tests, set a **report threshold** (overall ≥60%, exempting hard-to-test rendering/L4 shell layer); supplement **core pure-logic** unit tests prioritized by coverage; meanwhile retain and fine-tune smoke command coverage and add key smoke scenarios.



Decisions aligned with the user:



- **Coverage forms**: Both unit-test line coverage and smoke command/action coverage are wanted (two systems coexist, each presented separately).

- **Threshold strategy**: Set a report threshold (conservative overall ≥60%); rendering layer/`__init__`/shell may be exempted; only report, don't block the existing development flow too strictly.

- **Test supplement scope**: Prioritize core pure logic (`buffer` / `search` / `config` / `session` / `registries` / `diagnostics` / `trust` / `workspace`).



---



## I. Unit Test Line Coverage Infrastructure



### 1.1 Dependencies



Add to `pyproject.toml` `[project.optional-dependencies].dev`:



```toml

dev = ["pyright>=1.1.400", "pytest>=8.0", "pytest-cov>=5.0"]

```



### 1.2 Coverage Configuration (`[tool.pytest.ini_options]` + `[tool.coverage]`)



Add coverage config to `pyproject.toml` (avoid adding a new `.coveragerc` file — consistent with the repo's "clean root directory"):



```toml

[tool.pytest.ini_options]

testpaths = ["tests"]

addopts = "-q --cov=yate --cov-report=term-missing --cov-report=html --cov-branch --cov-fail-under=60"



[tool.coverage.run]

source = ["yate"]

branch = true

# Exempt: L4 shell entry / rendering layer (Textual widgets need pilot driving, belongs to smoke domain) / optional backends

omit = [

    "yate/app.py",

    "yate/cli.py",

    "yate/__main__.py",

    "yate/editor_view/editor.py",

    "yate/editor_view/palette.py",

    "yate/editor_view/completion.py",

    "yate/editor_view/terminal.py",

    "yate/editor_core/buffer_syntax_leaf.py",  # if it exists; verify against reality

]



[tool.coverage.report]

show_missing = true

skip_covered = true

# Report threshold placed separately here, kept consistent with addopts' fail-under and easy to manage centrally

fail_under = 60

```



**Notes**:

- `--cov-fail-under=60` is a hard threshold (running `pytest` below 60% exits 1). After excluding exemptions, the actual ratio should be higher than the threshold.

- HTML report outputs to `htmlcov/` (confirmed in `.gitignore`, no change needed).

- Branch coverage uses `--cov-branch` (branch=true), which better exposes untested branches, meeting the review goal.



### 1.3 Threshold Calibration



The first version targets overall ≥60% after exemptions. As a first implementation step, run once with `--cov=yate` to measure actually, **adjust the omit list and fail_under based on real numbers**, without backfilling paper numbers or misleading.



### 1.4 CI/Documentation



If the repo has CI config (`.github/workflows/` or equivalent), add a `pytest --cov` step; if not, skip and confirm during plan implementation.



---



## II. Prioritize Supplementing Core Pure-Logic Unit Tests



Comparing the current coverage status (`test_editor_core.py`(42) / `test_config.py`(70) / `test_diagnostics.py`(11) / `test_trust.py`(4) / `test_workspace_filter.py`(23) / `test_fonts.py`(5) / `test_crash.py`(12) / `test_syntax_engine.py`(9) …), the gaps concentrate in the following high-value pure logic; supplement in order:



### 2.1 `yate/editor_core/buffer.py` (TextBuffer core) — Priority



The existing `test_editor_core.py` already covers the basics; supplement:

- Vertical movement `_goal_col` expected-column crossing short lines / horizontal movement / editing / undo clearing (some already in this batch, complete the branches).

- `word_end`/`word_start` empty lines, whitespace-only lines, end-of-line punctuation boundaries.

- outdent/indent logout: whole Tab stripping, space-aligned tab stop, empty selection.

- undo stack `MAX_UNDO_STEPS` eviction, typing weight merging, `_restore` boundaries.



### 2.2 `yate/editor_core/search.py` (SearchEngine)



- `replace_all` cursor clamping (`min(c, len(line))`), anchor cleanup after replacement.

- empty pattern, multi-line search, case-sensitive/insensitive toggle, `replace_current`.

- re-add cursor and query retention on exit / no match.



### 2.3 `yate/config.py` (YateConfig validation)



The existing 70 cases are fairly complete; supplement boundaries: `tab_width` boundaries (1/16/bool), error collection without crashing, env override priority, `yaterc` missing fallback, EXEC exception isolation.



### 2.4 `yate/editor_core/session.py` and `yate/registries.py`



- `EditorSession`: tab add/remove, doc lifecycle, `on_closed` callback dispatch.

- `ActionRegistry` / `CommandRegistry`: registration, duplicate-name override, missing lookup, `register(..., allow_override)` semantics.



### 2.5 `yate/diagnostics.py` + `yate/services/trust.py` + `yate/services/workspace.py`



- diagnostics: empty/isolation boundaries, line mapping.

- trust: manifest read/write, comments/# comments, lenient path resolution (already in `test_trust.py`; supplement missing line coverage such as `is_trusted` for unadded paths, delete-line undo).

- workspace: `walk_files` sort semantics (directory-first/name.lower), symlink skip, filter case sensitivity, deep directory iteration (if iteration changed).



> New cases are uniformly placed in `tests/test_*.py`, following "naming `test_<behavior>_<condition>_<expected>` + docstring + `from __future__ import annotations`", pyright strict zero diagnostics.



---



## III. Smoke Test Supplement + Command Coverage Retention



### 3.1 Retain `track_coverage` (command/action usage rate)



Don't change its semantics — it belongs to "scenario coverage surface" and complements line coverage. Only clarify the distinction between the two in the plan to avoid confusion.



### 3.2 Supplement Smoke Scenarios (covering gaps per review items)



Under `tools/smoke_test/scenarios/` there are already `edit.py`(undo_redo/replace), `search.py`(replace_single_all), `files.py`, `explorer.py`, `regression.py`, etc. Supplement:

- **`workspace_trust`** (new scenario, tags `files`/`extensions`): untrusted workspace start → skip `./extensions` and show a message bar hint → `:trust` → extensions load. Reuse existing trust semantics.

- **`undo_redo_goal_col`**: vertical movement expected column + undo combination (covers this round's buffer change smoke round-trip).

- **`replace_all_clamp`**: cursor clamping after `replace_all` (if `replace_single_all` already exists, supplement the `replace_all` variant).

- Scenario definitions follow the existing `_base.py`/registration pattern, supplementing the `SCENARIOS` table in the corresponding `scenarios/*.py`.



### 3.3 Smoke Threshold



The smoke exit code is unchanged; `--coverage` remains an optional report. **Do not** add a coverage threshold to smoke (low command coverage doesn't mean the code isn't tested, to avoid false blocking).



---



## IV. Implementation Steps



1. **Measure baseline**: run `python -m pytest tests/ -q --cov=yate --cov-branch --cov-report=term-missing`, record each module's line/branch coverage, produce a real gap list, and set omit and fail_under based on it.

2. **Set up infrastructure**: modify `pyproject.toml` (dev deps + `[tool.pytest.ini_options]` + `[tool.coverage.*]`); install `pytest-cov`.

3. **Supplement 2.1–2.4 core pure-logic tests** (buffer/search/config/session/registries), get each module passing.

4. **Supplement 3.2 smoke scenarios**, run `python -m tools.smoke_test run` to verify.

5. **Calibrate based on real data**: adjust omit/threshold to honest ≥60%; confirm `.gitignore` already ignores `htmlcov/` and `.coverage`.

6. **CI**: if there's a workflow, append a `pytest --cov` step.



---



## V. Verification



- `python -m pyright yate/ tests/ tools/` → 0 diagnostics.

- `python -m pytest tests/ -q` → all green, and coverage ≥ threshold (exit 0).

- `python -m tools.smoke_test run` → all scenarios pass, `--coverage` outputs command/action coverage normally.

- `python -m tools.smoke_test run --tag files` etc. new scenarios verified individually.

- Confirm `htmlcov/` output exists, `git status` contains no dirty coverage artifacts.



---



## VI. Scope and What Not to Do



- **Not doing**: change existing `track_coverage` semantics; add a coverage threshold to smoke; this round does not fix issues (new problems found during investigation are only recorded in `review.md`).

- **Rendering layer exemption declared**: `app.py`/`cli.py`/`editor_view/editor.py` etc. Textual rendering/shell go through the smoke domain (pilot-driven), not forced line coverage, to avoid form fabrication.

- Thresholds and exemptions are based on **real first measurement**; prefer temporarily relaxing and recording over whitewashing numbers.



---



## VII. Implementation Record (2026-09-23)



### 7.1 Real Baseline (full suite, `--cov=yate --cov-branch`)



**82.5% lines (7958/9650) / 69.4% branches (2300/3312)**, combined 79.1%. Gap ranking (<80%):

`__main__.py` 0%, `editor_term/pty_proc.py` 33.8%, `services/fonts.py` 50.2%, `keymaps/vim.py` 50.6%,

`editor_term/shells.py` 61.4%, `services/shell.py` 63.0%, `editor_term/emulator.py` 70.9%,

`editor_core/search.py` 75.0%, `extensions/python_lsp.py` 75.6%, `editor_view/completion.py` 77.8%,

`prompt_completion.py` 78.2%, `editor_core/buffer.py` 79.6%.



### 7.2 Three Deviations from the Original Plan (all based on measurement)



| Plan original | Actual approach | Basis |
|---|---|---|
| omit `app.py` / `cli.py` / `editor_view/{editor,palette,completion,terminal}.py` | **omit keeps only `yate/__main__.py`** | These "rendering/shell" modules measured **98.1% / 87.0% / 94.1% / 92.7% / 77.8% / 85.0%**: already covered by pilot tests, exempting them would erase real numbers |
| omit `yate/editor_core/buffer_syntax_leaf.py` | remove that line | file does not exist (original noted "if it exists; verify against reality") |
| `--cov-fail-under=60` into `addopts`, `fail_under` into `[tool.coverage.report]` | threshold **only in CI command line**, value **75** | measured coverage applies `fail_under` to **any** `--cov` run: `pytest tests/test_paths.py --cov=yate` → `FAIL ... Total coverage: 0.12%`, exit 1, would freeze all local debugging |



### 7.3 Two Outdated Premises



- `ActionRegistry.register(..., allow_override)` **does not exist** (source only has `register(name, func, description)`); correct semantics is "same-name registration replaces".

- `services/trust.py` measured **100% lines + 100% branches**, "trust lacks coverage" is not true.



### 7.4 Unit Test Supplement Results



| Module | Baseline | Now | Note |
|---|---|---|---|
| `editor_core/buffer.py` | 79.6% | **96%** | remainder is defensive branches |
| `editor_core/search.py` | 75.0% | **95%** | remainder includes `_nearest_index`'s no-match guard (public API unreachable) |
| `editor_core/document.py` | 93.4% | **96%** | remainder is atomic-write-failure cleanup path |
| `session.py` / `registries.py` | 91.9 / 92.3% | **100 / 100%** | |
| `config.py` | 98.9% | **100%** | `show_hidden` boolean validation |
| `diagnostics.py` | 87.6% | **98%** | remainder is real-Windows console ANI enablement and non-Windows early return (platform-mutually-exclusive) |
| `services/workspace.py` | 86.1% | **99%** | remainder is 1 defensive arc on ignore parsing |
| `prompt_completion.py` | 78.2% | **97%** | remainder is `Path()` raising ValueError / `iterdir` raising OSError branches |
| `extensions/python_lsp.py` | 75.6% | **98%** | remainder is `shlex.split` returning-empty defensive arc |
| `services/shell.py` | 63.0% | **100%** | |
| `editor_term/shells.py` | 61.4% | **78% (Windows side)** | POSIX branch only covered on Linux CI (platform guards added) |
| `editor_term/emulator.py` | 70.9% | **93%** | 68 cases; remainder is state-machine defensive arcs |
| `keymaps/vim.py` | 50.6% | **99%** | 46 cases (added item, "prioritize core pure logic" principle of §2); remainder is `if key == "o": pass` dead code |



New/expanded test files: `test_session.py`, `test_registries.py`, `test_prompt_completion.py`,

`test_python_lsp_ext.py`, `test_shell.py`, `test_terminal_emulator.py`, `test_vim_keymap.py` (new),

`test_editor_core.py`, `test_config.py`, `test_diagnostics.py`, `test_workspace_filter.py` (expanded).



### 7.5 Smoke



Per §3.2, added three scenarios: `workspace_trust` (untrusted workspace skips `./extensions` and loads after `:trust`; trust store redirected to temp file, not touching user `~/.yate`),

`undo_redo_goal_col`, `replace_all_clamp`. Smoke went from **62/62 scenarios, 651 checks → 65/65 scenarios, 688 checks**

(**2026-09-28 check: now 89/89 scenarios, 932/932 checks**, `python -m tools.smoke_test run --fail-only` exit 0).



**One product fix deviating from §VI**: `replace_all_clamp` triggered the harness's `invariant:cursor_col`

("cursor must fall within the line"), root cause being `SearchEngine.replace_all` not clamping the cursor after shortening the line (§2.2 actually required this behavior to exist).

Treated per "gate must be green" as a 2-line fix: clamp with `min(col, len(line))` before recording the undo snapshot (undo can still restore the original cursor via `before`),

committed `fix(search): clamp the cursor after replace_all and cover it in smoke`.



### 7.6 Not Done / Leftover



- `track_coverage` (command/action usage rate) kept its original semantics, no threshold added (§3.1/§3.3); its "universe empty" snapshot defect was fixed in §7.8.

- Data-driven smoke scenario supplement (run `run --coverage` to find never-triggered commands) **completed in §7.10** (commands 43/43, actions 65/65).

- **Second-round supplement targets (executed in this section)**: `editor_term/pty_proc.py` 33.8% (263 lines missing, largest gap in repo),

  `services/fonts.py` 50.2% (121 lines missing, mock-heavy), `editor_view/completion.py` 77.8% (44 lines missing, Textual widget).

  None of the three is "easy pure logic to consume": `pty_proc` is cross-platform PTY (ConPTY / POSIX pty, two implementations, locally only half coverable),

  `fonts` needs registry and font-detection command stubs, `completion.py` is a widget (needs direct construction or pilot driving).

  Supplement results in §7.7.



### 7.7 Second-Round Supplement Results (2026-09-23)



Full suite basis (`pytest tests --cov=yate --cov-branch`, Windows local):



| Module | Baseline | Now | Commit | Note |
|---|---|---|---|---|
| `editor_term/pty_proc.py` | 33.8% | **80%** | `64e2dd4` | 78 lines remaining: POSIX `_UnixPty` block (207-305) unreachable locally on Windows, covered by Linux CI; Windows side only 3 defensive arcs (spawn-failure cleanup, `_close_pty` race, `GetExitCodeProcess` failure) |
| `services/fonts.py` | 50.2% | **99%** | `a6dcbef` | 1 loop back-edge arc remaining (315->312); tests inject an in-memory winreg stand-in via `sys.modules`, both platform legs run the Windows branch without touching the real registry |
| `editor_view/completion.py` | 77.8% | **99%** | `f01b713` | remaining `245->247` (no padding when exactly filling width) and `297-298` (`Path()` raising `ValueError` defensive branch) |



Suite total: **90% combined basis** (9650 lines / 791 missing; 3310 branches / 381 missing). New/expanded tests:

`tests/test_pty_proc.py` (35 cases, new), `tests/test_fonts.py` (5 → 46 cases), `tests/test_completion_popup.py` (30 cases, new).



### 7.8 Smoke `--coverage` 0/0 Defect and Fix (this round's wrap-up)



**Symptom**: `python -m tools.smoke_test run --coverage` reports `commands 0/0`, `actions 0/0` (command/action universe empty),

the coverage panel is effectively useless.



**Root cause**: `track_coverage` attaches the universe snapshot at the end of `Editor.__init__`, but the built-in command/action tables are loaded by the shell afterwards

(`YateApp.__init__`'s `populate(...)` / `register_commands(...)`, R7 layering requires the editor not to import the table modules in reverse) —

the registries were still empty at snapshot time.



**Fix** (`tools/smoke_test/harness.py`, unchanged semantics, only changed snapshot timing): wrap `YateApp.__init__`, snapshot

the two registries of `self.editor` at its end.



**Verification**:

- Directly construct `YateApp` to measure universe size 43 commands / 65 actions, consistent with the snapshot result;

- Full smoke `65/65` scenarios, `688/688` checks pass (exit 0), `--coverage` reports commands **27/43 (63%)**, actions **51/65 (78%)**.



**Also resolved**: the "no usable command-usage data" leftover from §7.6; after this section `--coverage` can serve as factual basis for supplementing scenarios (threshold still not added, see §3.3).



### 7.9 Threshold Review (not raised, with basis)



After the second round, Windows-local full measurement is 90% combined basis (79.1% at introduction). CI threshold **remains 75**, not raised:

the two platform legs each cover mutually-exclusive blocks (`pty_proc._UnixPty` vs `_WindowsPty`, `shells.py`'s platform branches),

the Linux-side total is only measurable on CI, with no local numbers for it; per §1.3 "prefer temporarily relaxing and recording over whitewashing numbers" until both-platform data exists.

`pyproject.toml`'s comments have been synced to current measured values, with the reason the threshold stays unchanged written down.



### 7.10 Data-Driven Smoke Scenario Supplement (2026-09-23, third round)



The §7.6 leftover "run `run --coverage` to find never-triggered commands" was finished this round: using the panel fixed in §7.8 to list gaps (16 commands, 14 actions),

split by file to 4 parallel subagents (team `cov-round3`, each exclusively owns one scenarios file, explicit `bypassPermissions`),

member outputs were re-run and verified by the main agent one by one before being counted:



| Member | Exclusive file | New scenarios | Coverage gap |
|---|---|---|---|
| files-scenarios | `scenarios/files.py` | `bnext_bprev_commands` `edit_command_path` `write_command_saves` `quit_command_clean` `filetype_command_aliases` `quit_action_ctrl_q` | commands `bnext` `bprev` `edit` `write` `quit` `filetype` `ft` `language` |
| panes-scenarios | `scenarios/panes.py` | `split_sp_vsplit` `terminal_termclose` | commands `sp` `vsplit` `terminal` `termclose` |
| edit-search-scenarios | `scenarios/edit.py`, `scenarios/search.py` | `delete_word_back` `vim_delete_to_line_start` `select_motion_variants` `vim_find_prev` | actions `delete_word_back` `delete_to_line_start` `select_left` `select_line_start` `select_line_end` `select_word_left` `find_prev` |
| view-scenarios | `scenarios/view.py` | `view_manual_command` `view_normal_command` `view_font_command` `view_page_up` `view_page_half_scroll` `view_palette_actions` `view_focus_editor_action` | commands `manual` `normal` `font`; actions `page_up` `page_half_down` `page_half_up` `quick_open` `command_palette` `focus_editor` |



The main agent filled the last two (the other 17 are member outputs): `explorer_toggle_command` (command `explorer`), `quit_action_dispatch` (action `quit`).

Both have non-obvious causes, recorded below:



- **Command `explorer` is never called**: ctrl+b goes through action `toggle_explorer` (already covered before), the command name itself is used by no scenario;

- **Action `quit` is unreachable in the UI** (two independent reasons; provided by members, verified true by main agent):

  ① ctrl+q is Textual's App-level priority binding (`YateApp.action_quit` → `Editor.quit`), the event never enters the editor keymap,

  `keymaps/vsc.py`'s `<ctrl+q>` binding is shadowed; ② the command palette deliberately de-duplicates actions that share a name with a same-named command (`palette.py::_rebuild_entries`),

  the `quit` command exists → the same-named action entry is discarded.

  Thus this registered entry is only reachable via `execute_action("quit")` (extension/test path); the two user-visible exit paths (ctrl+q, `:quit`) both have scenario coverage.

  This entry is "registration redundancy", recorded as Low in `.trae/issues/review.md` (product source not changed this round).



Results (full smoke, `run --coverage`):



| Metric | Before supplement | After supplement |
|---|---|---|
| Scenarios / checks | 65 / 688 | **86 / 889** (**2026-09-28 check: now 89 / 932**, scenarios keep growing thereafter) |
| Command coverage | 27/43 (63%) | **43/43 (100%)** |
| Action coverage | 51/65 (78%) | **65/65 (100%)** |



- 86/86 scenarios PASS, exit 0; `pyright yate/ tests/ tools/` 0 diagnostics; this round **did not change product source** (`yate/` zero diff).

- New scenarios never modify existing scenarios (avoid `compare` baseline drift); also did not write new scenarios into `smoke_baselines/`

  (`compare` SKIPs scenarios without a baseline, consistent with the approach of the recent three rounds of new scenarios).

- Four stubbing/workaround points worth recording: the `:font` scenario replaces `yate.services.fonts.ensure_font` with

  a `SimpleNamespace(detail=..., has_nerd_font=True)` stand-in and restores it in `finally` (never touches real fonts/registry);

  `quick_open` / `command_palette` / `focus_editor`'s key paths are intercepted directly by `Editor.handle_key` (not via the registry),

  scenarios reach them via `execute_action` and note so in the docstring;

  `:termclose` is only reachable via the ex command line when the panel is hidden (once the panel shows, `TerminalView.on_key` swallows all keys except the toggle key and forwards them to the shell),

  so `terminal_termclose` goes through the product-documented `terminal already hidden` warning branch, while the hidden main branch is covered by the existing `terminal_panel_toggle` (`Ctrl+``) —

  the same code, not a blind spot.

- Subagent survival and output: all 4 members actually wrote to disk and were verified (12+7 scenarios re-run by main agent PASS), no zero-output members; no judged-dead scenarios.
