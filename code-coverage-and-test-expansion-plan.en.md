# Code Coverage + Test Expansion Plan

## Context (Why)

The repository already has fairly complete tests, but two gaps exist:

1. **No code line coverage**: `tests/` (25 files / 620 cases) has no line/branch coverage tooling at all; the dev dependencies in `pyproject.toml` are only `pyright`+`pytest`, with no `coverage.py`/`pytest-cov` configured.
2. **The smoke test's `--coverage` is "command/action registration usage"** (`track_coverage` in `tools/smoke_test/harness.py`), counting which `:command`s and actions were triggered by scenarios — **not code line coverage**. These are two separate semantics and must not be conflated.

Goal: introduce real **line coverage** (`coverage.py`) for unit tests, set a **reporting threshold** (overall ≥60%, exempting the hard-to-test rendering/L4 shell layer); prioritize adding unit tests for **core pure logic** based on coverage; meanwhile keep and fine-tune the smoke test's command coverage, and add key smoke scenarios.

Decisions already aligned with the user:

- **Coverage forms**: both unit-test line coverage and smoke command/action coverage (two coexisting systems, presented separately).
- **Threshold strategy**: set a reporting threshold (conservative overall ≥60%); rendering layer/`__init__`/shell may be exempted; report-only, not blocking the existing development workflow — too strict otherwise.
- **Test expansion scope**: prioritize core pure logic (`buffer` / `search` / `config` / `session` / `registries` / `diagnostics` / `trust` / `workspace`).

---

## 1. Unit-Test Line Coverage Infrastructure

### 1.1 Dependencies

Add to `pyproject.toml` `[project.optional-dependencies].dev`:

```toml
dev = ["pyright>=1.1.400", "pytest>=8.0", "pytest-cov>=5.0"]
```

### 1.2 Coverage configuration (`[tool.pytest.ini_options]` + `[tool.coverage]`)

Add coverage configuration to `pyproject.toml` (avoid adding a `.coveragerc` file — consistent with the repo's "clean root directory"):

```toml
[tool.pytest.ini_options]
testpaths = ["tests"]
addopts = "-q --cov=yate --cov-report=term-missing --cov-report=html --cov-branch --cov-fail-under=60"

[tool.coverage.run]
source = ["yate"]
branch = true
# Exemptions: L4 shell entry points / rendering layer (Textual widgets need pilot-driven testing, smoke-test domain) / optional backends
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
# Report threshold goes here alone, kept consistent with addopts' fail-under and easy to manage centrally
fail_under = 60
```

**Notes**:
- `--cov-fail-under=60` is a hard gate (running `pytest` below 60% exits with 1). With the exempted items removed, the actual ratio should be above the threshold.
- HTML reports go to `htmlcov/` (confirmed already in `.gitignore`, no change needed).
- Branch coverage uses `--cov-branch` (branch=true), which better exposes untested branches and matches the review goal.

### 1.3 Threshold Calibration

Initial target: overall ≥60% after exemptions. As the first implementation step, run once with `--cov=yate` and **adjust the omit list and fail_under based on the real numbers**; do not backfill bookkeeping numbers or mislead.

### 1.4 CI/Docs

If the repo has CI configuration (`.github/workflows/` or equivalent), append a `pytest --cov` step; if not, skip and confirm during plan implementation.

---

## 2. Prioritize Core Pure Logic Unit Tests

Compared against current coverage status (`test_editor_core.py`(42) / `test_config.py`(70) / `test_diagnostics.py`(11) / `test_trust.py`(4) / `test_workspace_filter.py`(23) / `test_fonts.py`(5) / `test_crash.py`(12) / `test_syntax_engine.py`(9) …), the gaps concentrate in the following high-value pure logic; fill in this order:

### 2.1 `yate/editor_core/buffer.py` (TextBuffer core) — Priority
Existing `test_editor_core.py` covers the basics; add:
- Vertical movement `_goal_col` desired-column traversal across short lines / horizontal movement / edits / undo clearing (partially present in this batch; complete the branches).
- `word_end`/`word_start` on empty lines, whitespace-only lines, and trailing punctuation boundaries.
- outdent/indent logout: whole-tab stripping, space alignment to tab stops, empty selections.
- Undo stack `MAX_UNDO_STEPS` eviction, merged-typing weight, `_restore` boundaries.

### 2.2 `yate/editor_core/search.py` (SearchEngine)
- `replace_all` cursor clamping (`min(c, len(line))`), anchor cleanup after replacement.
- Empty pattern, multi-line search, case-sensitive/insensitive switching, `replace_current`.
- Restore exit/no-match cursor and query retention.

### 2.3 `yate/config.py` (YateConfig validation)
Existing 70 cases are fairly complete; add boundaries: `tab_width` boundaries (1/16/bool), error collection without crashing, env override priority, missing `yaterc` fallback, EXEC exception isolation.

### 2.4 `yate/editor_core/session.py` and `yate/registries.py`
- `EditorSession`: tab add/remove, doc lifecycle, `on_closed` callback dispatch.
- `ActionRegistry` / `CommandRegistry`: registration, duplicate-name override, missing lookup, `register(..., allow_override)` semantics.

### 2.5 `yate/diagnostics.py` + `yate/services/trust.py` + `yate/services/workspace.py`
- diagnostics: empty/isolated boundaries, line mapping.
- trust: manifest read/write, comments/# comments, symlink path resolution (already in `test_trust.py`; add missing line coverage such as `is_trusted` for un-added paths, and removal-line revocation).
- workspace: `walk_files` sort semantics (directories first / name.lower), symlink skipping, case-sensitive filtering, deep-directory iteration (if iteration changes).

> New cases go uniformly into `tests/test_*.py`, following "naming `test_<behavior>_<condition>_<expected>` + docstring + `from __future__ import annotations`", pyright strict with zero diagnostics.

---

## 3. Smoke Test Additions + Command Coverage Retention

### 3.1 Keep `track_coverage` (command/action usage)
Do not change its semantics — it belongs to "scenario coverage" and complements line coverage. Only make the distinction explicit in the plan to avoid confusion.

### 3.2 Add smoke scenarios (per review-item coverage gaps)
`tools/smoke_test/scenarios/` already has `edit.py`(undo_redo/replace), `search.py`(replace_single_all), `files.py`, `explorer.py`, `regression.py`, etc. Add:
- **`workspace_trust`** (new scenario, tag `files`/`extensions`): start in an untrusted workspace → skip `./extensions` with a message-bar hint → `:trust` → extensions load. Reuses existing trust semantics.
- **`undo_redo_goal_col`**: vertical movement desired column combined with undo (smoke round-trip for this buffer change).
- **`replace_all_clamp`**: cursor clamping after `replace_all` (if `replace_single_all` exists, add a `replace_all` variant).
- Scenario definitions follow the existing `_base.py`/registration pattern, added to the `SCENARIOS` tables in the corresponding `scenarios/*.py`.

### 3.3 Smoke Threshold
Smoke exit codes unchanged; `--coverage` remains an optional report. **Do not** add a coverage gate to smoke tests (low command coverage does not mean code is untested — avoid false blocks).

---

## 4. Implementation Steps

1. **Measure the baseline**: run `python -m pytest tests/ -q --cov=yate --cov-branch --cov-report=term-missing`, record per-module line/branch coverage, produce a real gap list, and set omit and fail_under accordingly.
2. **Build the infrastructure**: change `pyproject.toml` (dev dependencies + `[tool.pytest.ini_options]` + `[tool.coverage.*]`); install `pytest-cov`.
3. **Add 2.1–2.4 core pure logic tests** (buffer/search/config/session/registries), getting each module green in turn.
4. **Add 3.2 smoke scenarios**, verify with `python -m tools.smoke_test run`.
5. **Calibrate against real data**: adjust omit/thresholds to an honest ≥60%; confirm `.gitignore` already ignores `htmlcov/` and `.coverage`.
6. **CI**: if a workflow exists, append a `pytest --cov` step.

---

## 5. Verification

- `python -m pyright yate/ tests/ tools/` → 0 diagnostics.
- `python -m pytest tests/ -q` → all green, and coverage ≥ threshold (exit 0).
- `python -m tools.smoke_test run` → all scenarios pass, `--coverage` command/action coverage output works normally.
- `python -m tools.smoke_test run --tag files` etc. to verify new scenarios individually.
- Confirm `htmlcov/` output exists and `git status` contains no dirty coverage artifacts.

---

## 6. Scope and Non-Goals

- **Not doing**: changing the existing `track_coverage` semantics; adding a coverage gate to smoke tests; fixing issues this round (new problems found during the survey are only recorded in `review.md`).
- **Rendering-layer exemption declared**: `app.py`/`cli.py`/`editor_view/editor.py` etc., Textual rendering/shell, belong to the smoke domain (pilot-driven) and are not forced into line coverage, to avoid manufacturing fake numbers.
- Thresholds and exemptions are based on the **real first measurement**; prefer temporarily loosening and recording over whitewashing numbers.

---

## 7. Implementation Record (2026-09-23)

### 7.1 Real baseline (full suite, `--cov=yate --cov-branch`)

**82.5% lines (7958/9650) / 69.4% branches (2300/3312)**, 79.1% combined. Gap ranking (<80%):
`__main__.py` 0%, `editor_term/pty_proc.py` 33.8%, `services/fonts.py` 50.2%, `keymaps/vim.py` 50.6%,
`editor_term/shells.py` 61.4%, `services/shell.py` 63.0%, `editor_term/emulator.py` 70.9%,
`editor_core/search.py` 75.0%, `extensions/python_lsp.py` 75.6%, `editor_view/completion.py` 77.8%,
`prompt_completion.py` 78.2%, `editor_core/buffer.py` 79.6%.

### 7.2 Three deviations from the original plan text (all based on measurements)

| Original plan text | What was actually done | Rationale |
|---|---|---|
| omit `app.py` / `cli.py` / `editor_view/{editor,palette,completion,terminal}.py` | **omit only keeps `yate/__main__.py`** | These "rendering/shell" files measured **98.1% / 87.0% / 94.1% / 92.7% / 77.8% / 85.0%**: already covered by pilot tests; exempting them would erase real numbers |
| omit `yate/editor_core/buffer_syntax_leaf.py` | Entry removed | File does not exist (original text noted "if it exists; verify against reality") |
| `--cov-fail-under=60` in `addopts`, `fail_under` in `[tool.coverage.report]` | Threshold **only in the CI command line**, value **75** | Measured: coverage applies `fail_under` to **any** `--cov` run: `pytest tests/test_paths.py --cov=yate` → `FAIL ... Total coverage: 0.12%`, exit 1, which would break all local debugging |

### 7.3 Two Premises That Had Expired

- `ActionRegistry.register(..., allow_override)` **does not exist** (the source only has `register(name, func, description)`); the correct semantics are "registering the same name replaces it".
- `services/trust.py` measured **100% lines + 100% branches**; "trust lacks coverage" does not hold.

### 7.4 Unit-Test Expansion Results

| Module | Baseline | Now | Notes |
|---|---|---|---|
| `editor_core/buffer.py` | 79.6% | **96%** | Remainder is defensive branches |
| `editor_core/search.py` | 75.0% | **95%** | Remainder includes `_nearest_index`'s no-match guard (unreachable via public API) |
| `editor_core/document.py` | 93.4% | **96%** | Remainder is the cleanup path of failed atomic writes |
| `session.py` / `registries.py` | 91.9 / 92.3% | **100 / 100%** | |
| `config.py` | 98.9% | **100%** | `show_hidden` boolean validation |
| `diagnostics.py` | 87.6% | **98%** | Remainder is real-Windows-console ANI enabling and non-Windows early exit (platform-exclusive) |
| `services/workspace.py` | 86.1% | **99%** | Remaining 1 defensive arc of ignore parsing |
| `prompt_completion.py` | 78.2% | **97%** | Remainder is the `Path()` raising ValueError / `iterdir` raising OSError branches |
| `extensions/python_lsp.py` | 75.6% | **98%** | Remainder is the defensive arc of `shlex.split` returning empty |
| `services/shell.py` | 63.0% | **100%** | |
| `editor_term/shells.py` | 61.4% | **78% (Windows side)** | POSIX branches only covered on Linux CI (platform guards added) |
| `editor_term/emulator.py` | 70.9% | **93%** | 68 cases; remainder is state-machine defensive arcs |
| `keymaps/vim.py` | 50.6% | **99%** | 46 cases (added per §2's "prioritize core pure logic" principle); remainder is the `if key == "o": pass` dead code |

New/expanded test files: `test_session.py`, `test_registries.py`, `test_prompt_completion.py`,
`test_python_lsp_ext.py`, `test_shell.py`, `test_terminal_emulator.py`, `test_vim_keymap.py` (new),
`test_editor_core.py`, `test_config.py`, `test_diagnostics.py`, `test_workspace_filter.py` (expanded).

### 7.5 Smoke Tests

Three scenarios added per §3.2: `workspace_trust` (untrusted workspace skips `./extensions` and loads after `:trust`; the trust store is redirected to a temp file, never touching the user's `~/.yate`),
`undo_redo_goal_col`, `replace_all_clamp`. Smoke grew from **62/62 scenarios, 651 checks → 65/65 scenarios, 688 checks**
(**2026-09-28 check: now 89/89 scenarios, 932/932 checks**, `python -m tools.smoke_test run --fail-only` exit 0).

**One product fix deviating from §6**: `replace_all_clamp` triggered the harness's `invariant:cursor_col`
("the cursor must stay within the line"); the root cause was `SearchEngine.replace_all` not clamping the cursor after shortening the line (§2.2 required this behavior all along).
Handled per "the gate must be green" as a 2-line fix: clamp with `min(col, len(line))` before recording the undo snapshot (undo can still restore the original cursor via `before`),
commit `fix(search): clamp the cursor after replace_all and cover it in smoke`.

### 7.6 Not Done / Leftover

- `track_coverage` (command/action usage) keeps its original semantics, no gate added (§3.1/§3.3); its "empty universe" snapshot defect was fixed in §7.8.
- Data-driven smoke scenario expansion (running `run --coverage` to find never-triggered commands) **was completed in §7.10** (commands 43/43, actions 65/65).
- **Second-round expansion targets (executed in this section)**: `editor_term/pty_proc.py` 33.8% (263 lines missing, the repo's largest gap),
  `services/fonts.py` 50.2% (121 lines missing, mock-heavy), `editor_view/completion.py` 77.8% (44 lines missing, Textual widget).
  None of the three is the "pure logic, easily digested" kind: `pty_proc` is cross-platform PTY (ConPTY / POSIX pty, two implementations; locally only half is coverable),
  `fonts` needs stubbing the registry and font-detection commands, and `completion.py` is a widget (needs direct construction or pilot driving).
  Results are in §7.7.

### 7.7 Second-Round Expansion Results (2026-09-23)

Full-suite figures (`pytest tests --cov=yate --cov-branch`, Windows local):

| Module | Baseline | Now | Commit | Notes |
|---|---|---|---|---|
| `editor_term/pty_proc.py` | 33.8% | **80%** | `64e2dd4` | 78 lines remain: the POSIX `_UnixPty` block (207-305) is unreachable locally on Windows, covered by Linux CI; only 3 defensive arcs remain on the Windows side (spawn-failure cleanup, `_close_pty` race, `GetExitCodeProcess` failure) |
| `services/fonts.py` | 50.2% | **99%** | `a6dcbef` | 1 loop back-edge arc remains (315->312); tests use an in-memory winreg double injected via `sys.modules`, both platform legs run the Windows branch and never touch the real registry |
| `editor_view/completion.py` | 77.8% | **99%** | `f01b713` | Remaining `245->247` (no padding when the width is exactly filled) and `297-298` (the defensive branch of `Path()` raising `ValueError`) |

Suite totals: **90% combined** (9650 lines / 791 missing; 3310 branches / 381 missing). New/expanded tests:
`tests/test_pty_proc.py` (35 cases, new), `tests/test_fonts.py` (5 → 46 cases), `tests/test_completion_popup.py` (30 cases, new).

### 7.8 Smoke `--coverage` 0/0 Defect and Fix (closing this round)

**Symptom**: `python -m tools.smoke_test run --coverage` reported `commands 0/0`, `actions 0/0` (empty command/action universe),
making the coverage panel useless.

**Root cause**: `track_coverage` snapshot the universe at the end of `Editor.__init__`, but the built-in command/action tables are loaded afterwards by the shell
(the `populate(...)` / `register_commands(...)` of `YateApp.__init__`; the R7 layering requires the editor not to import the table modules back) —
at snapshot time the registries were still empty.

**Fix** (`tools/smoke_test/harness.py`; semantics unchanged, only the snapshot timing): wrap `YateApp.__init__` and snapshot
the two registries of `self.editor` at its end.

**Verification**:
- Constructing `YateApp` directly measured a universe of 43 commands / 65 actions, matching the snapshot;
- full smoke run `65/65` scenarios, `688/688` checks passed (exit 0), with `--coverage` reporting commands **27/43 (63%)** and actions **51/65 (78%)**.

**Also resolved**: the §7.6 leftover problem of "no usable data for command usage"; from this section on, `--coverage` serves as the evidence base for adding scenarios (still no gate, see §3.3).

### 7.9 Threshold Review (Not Raised, With Rationale)

After round two, full local Windows measurement was 90% combined (79.1% at introduction). The CI threshold **remains 75**, not raised:
the two platform legs each cover mutually exclusive blocks (`pty_proc._UnixPty` vs `_WindowsPty`, the platform branches of `shells.py`),
and the Linux-side totals can only be measured in CI; there is no local number for it. Until both platforms have data, follow §1.3's "prefer temporarily loosening and recording over whitewashing numbers".
The comment in `pyproject.toml` has been updated to the current measured values and states why the threshold stays put.

### 7.10 Data-Driven Smoke Scenario Expansion (2026-09-23, Round Three)

The §7.6 leftover "run `run --coverage` to find never-triggered commands" was completed this round: the §7.8-fixed panel listed the gaps (16 commands, 14 actions),
which were split by file across 4 parallel subagents (team `cov-round3`, each exclusively owning one scenarios file, with explicit `bypassPermissions`);
member output was counted only after the main agent re-ran and verified each item:

| Member | Exclusive files | New scenarios | Coverage gaps |
|---|---|---|---|
| files-scenarios | `scenarios/files.py` | `bnext_bprev_commands` `edit_command_path` `write_command_saves` `quit_command_clean` `filetype_command_aliases` `quit_action_ctrl_q` | Commands `bnext` `bprev` `edit` `write` `quit` `filetype` `ft` `language` |
| panes-scenarios | `scenarios/panes.py` | `split_sp_vsplit` `terminal_termclose` | Commands `sp` `vsplit` `terminal` `termclose` |
| edit-search-scenarios | `scenarios/edit.py`, `scenarios/search.py` | `delete_word_back` `vim_delete_to_line_start` `select_motion_variants` `vim_find_prev` | Actions `delete_word_back` `delete_to_line_start` `select_left` `select_line_start` `select_line_end` `select_word_left` `find_prev` |
| view-scenarios | `scenarios/view.py` | `view_manual_command` `view_normal_command` `view_font_command` `view_page_up` `view_page_half_scroll` `view_palette_actions` `view_focus_editor_action` | Commands `manual` `normal` `font`; actions `page_up` `page_half_down` `page_half_up` `quick_open` `command_palette` `focus_editor` |

The main agent added the last two (the other 17 were member output): `explorer_toggle_command` (command `explorer`), `quit_action_dispatch` (action `quit`).
Both have non-obvious causes, recorded below:

- **The command `explorer` was never invoked**: ctrl+b goes through the action `toggle_explorer` (already covered); the command name itself was never used by any scenario;
- **The action `quit` is unreachable from the UI** (two independent reasons; provided by a member, verified by the main agent):
  ① ctrl+q is a Textual App-level priority binding (`YateApp.action_quit` → `Editor.quit`); the event never enters the editor keymap,
  and the `<ctrl+q>` binding in `keymaps/vsc.py` is shadowed; ② the command palette deliberately de-duplicates actions whose names collide with same-named commands (`palette.py::_rebuild_entries`);
  the `quit` command exists → the same-named action entry is dropped.
  Therefore that registry entry can only be reached via `execute_action("quit")` (extension/test path); both user-visible exit paths (ctrl+q, `:quit`) have scenario coverage.
  The entry is "registration redundancy", recorded as Low in `.trae/issues/review.md` (no product source changes this round).

Results (full smoke run, `run --coverage`):

| Metric | Before | After |
|---|---|---|
| Scenarios / checks | 65 / 688 | **86 / 889** (**2026-09-28 check: now 89 / 932**; scenarios kept growing since) |
| Command coverage | 27/43 (63%) | **43/43 (100%)** |
| Action coverage | 51/65 (78%) | **65/65 (100%)** |

- 86/86 scenarios PASS, exit 0; `pyright yate/ tests/ tools/` 0 diagnostics; **no product source changes** this round (`yate/` zero diff).
- New scenarios never modify existing ones (avoiding `compare` baseline drift); no `smoke_baselines/` entries were written for new scenarios either
  (`compare` SKIPs scenarios without baselines, consistent with the last three rounds of additions).
- Four stubs/detours worth recording: the `:font` scenario swaps `yate.services.fonts.ensure_font` for a
  `SimpleNamespace(detail=..., has_nerd_font=True)` double and restores it in `finally` (never touching real fonts/registry);
  the key paths of `quick_open` / `command_palette` / `focus_editor` are intercepted directly by `Editor.handle_key` (not going through the registry),
  so scenarios reach them via `execute_action`, noted in the docstrings;
  `:termclose` can only be reached via the ex command line while the panel is hidden (once shown, `TerminalView.on_key` swallows all keys except the toggle key and forwards them to the shell),
  so `terminal_termclose` exercises the product-documented `terminal already hidden` warning branch, while the hide main branch is covered by the existing `terminal_panel_toggle` (`Ctrl+``) —
  the same code, not a blind spot.
- Subagent survival and output: all 4 members actually wrote files and were re-verified (12+7 scenarios re-run PASS by the main agent); no zero-output members; no dead-member scenarios.
