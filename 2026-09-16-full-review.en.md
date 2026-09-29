# yate Code Review — Full Code Review — 2026-09-16

## Full Code Review — 2026-09-16

> **2026-09-23 re-review**: verified item by item against the current code (in the
> meantime the L4→L0 layered refactor was completed and the original
> `app_features/*` paths were migrated). Fixed items are marked `[x]` with
> evidence; items verified to no longer apply are collected in the
> "Voided Items" section at the end.
>
> **Fix plans** (located in
> `.trae/documents/code-review-fix-plans/`; updated with status re-checks since
> 2026-09-24; fixed / changed / newly added items are annotated inside each plan):
>
> - Critical → [code-review-fix-critical-plan-a.md](../documents/code-review-fix-plans/code-review-fix-critical-plan-a.md)
> - Suggestion → [code-review-fix-suggestions-plan-b.md](../documents/code-review-fix-plans/code-review-fix-suggestions-plan-b.md)
> - Nice-to-have → [code-review-fix-nice-to-have-plan-c.md](../documents/code-review-fix-plans/code-review-fix-nice-to-have-plan-c.md)

### 🔴 Critical (must fix) → Plan: [P0](../documents/code-review-fix-plans/code-review-fix-critical-plan-a.md)

- [x] **`:wq` still exits when saving fails, causing data loss** — `app_features/commands.py:54`
  `_wq` calls `save_document()` and then unconditionally `quit(force=True)`. If saving fails (no path, user cancellation, permission error), `force=True` skips the unsaved check and exits directly, losing the user's work.
  **Fix:** On save failure, check `doc.modified` or have `save_document` return a success flag, and exit only when the save succeeded.

- [x] **Completion popup staleness check compares only the row, which can corrupt text** — `app_features/completion.py:121`
  After the LSP await returns, only `buf.row != row` is checked. If the user keeps typing on the same line (column changes), the stale completion is still shown, and accepting it makes `replace_range` use outdated coordinates.
  **Fix:** Also compare `col` and/or the prefix text.

- [x] **Folder deletion does not notify the LSP when closing tabs** — `app_features/explorer.py:107`
  When deleting a folder causes open tabs to close, documents are removed from `app.docs` but `lsp.on_document_closed()` is never called, leaving the LSP server with stale `didOpen` state.
  **Fix:** Iterate over the closed documents and call `lsp.on_document_closed()`.

- [x] **LSP `_read_loop` does not catch all exceptions, causing requests to hang forever** — `editor_lsp/client.py:345`
  Unexpected errors (OSError, ValueError, etc.) silently terminate the read loop while the client stays `READY`, so all pending requests hang forever.
  **Fix:** Add an `except Exception` catch in `_read_loop` and transition the client state to `FAILED`.
  *✅ Fixed (2026-09-24, commit `e5a3001`) — [client.py:429-465](../../yate/editor_lsp/client.py) failure
  teardown extracted into `_fail_pending()`; `_read_loop` gained an `except Exception` fallback
  (`log.exception` + fail pending), and the `finally` uniformly sets `FAILED` for non-STOPPED exits;
  `start_request` rejects new requests outright in the FAILED state.
  Guard `test_malformed_frame_marks_failed_and_fails_requests` (malformed frame → FAILED, in-flight
  requests end with exceptions, subsequent requests fail immediately).*

- [x] **LSP `register_server` race condition** — `editor_lsp/manager.py:118`
  Cancelling an in-flight start task is done fire-and-forget. The cancelled task's `finally` block may later remove the new replacement task's entry from `_starting`, causing it to lose tracking.
  **Fix:** Before cancelling, check whether the task is still the current active task, or use a cancellation-safe cleanup.
  *✅ Fixed (2026-09-24, commit `dc1f3ac`) — [manager.py:227-235](../../yate/editor_lsp/manager.py)
  `ensure_client` teardown switched to an identity-conditional pop ("whoever tracks it cleans it up");
  cleanup on the cancelled path is still done by `register_server`'s synchronous filtering. Guard
  `test_register_replace_race_keeps_new_starting_task_tracked`
  (replacing the config mid-way through a slow start: the old task is cancelled, the new task's entry is
  not popped by the old teardown, and concurrency produces only one client).*

- [x] **`replace_all` does not clamp the cursor position after modifying lines** — `editor_core/search.py:148-170`
  After a bulk replace, the cursor column may exceed the new (shorter) line length. Code reading `buffer.col` before the next redraw will see an invalid position.
  **Fix:** Clamp the cursor after the replace loop: `c = min(c, len(buffer.lines[r]))`.
  *✅ Fixed (verified 2026-09-24) — [search.py:143-151](../../yate/editor_core/search.py) clamps with
  `min(col, len(line))` after the replace loop and before recording undo; the guard is the smoke harness's
  global `invariant:cursor_col`.*

- [x] **Completion popup swallows all keys, including Ctrl+S and Ctrl+Z** — `editor_view/editor.py:163`
  While the completion popup is open, all keystrokes are consumed and the user cannot save or undo.
  **Fix:** Let high-priority commands (Ctrl+S, Ctrl+Z, Ctrl+Q, etc.) fall through to keymap dispatch.
  *Fixed (2026-09-23) — [editor.py:551-570](../../yate/editor.py) now consumes only
  `tab` / `enter` / `up` / `down` / `escape`; all other keys fall through to normal dispatch
  (`event_to_raw` → `handle_raw_key` → `CompletionController.after_editor_key`):
  characters keep being written to the buffer and candidates are re-queried with the new prefix, and
  global shortcuts like `Ctrl+S` / `Ctrl+Z` / `Ctrl+P` work again.
  Guards: `tests/test_app_textual.py::test_completion_popup_keeps_typing_and_filters`, smoke scenarios
  `regress_completion_staleness` (characters land in the buffer and the popup re-queries with the new prefix)
  and `regress_completion_popup_keys` (key split: printable characters and global keys fall through, while
  `tab`/`down`/`escape` still belong to the popup).
  *Attribution (corrected in the 2026-09-23 re-review): the key-swallowing code was introduced by `e70dd15` (2026-09-12), but at that time `EditorView.on_key` did not call `stop()` for unrecognized keys, so events bubbled up to the fallback routing in `YateApp.on_key`; therefore **master (`673b077`) does not exhibit this issue when tested**: with the popup open, typing `p`/`h` enters the buffer normally (`alp`/`alph`) and `Ctrl+Z` undoes normally.
  This round's layered refactor (Plan D) made `EditorView.on_key` unconditionally `stop()` and moved the popup branch into `Editor.handle_key`, so unconsumed keys no longer bubble — that is when the defect first truly surfaced.*

- [x] **Command palette misaligns CJK characters** — `editor_view/palette.py:178`
  Uses `len(display)` instead of `theme.cell_len(display)` to compute padding. CJK characters (2 cells wide) misalign the hint column.
  **Fix:** Use `cell_len()` to compute display width.
  *✅ Fixed (2026-09-24) — [palette.py:266-268](../../yate/editor_view/palette.py) now uses
  `theme.cell_len(display)` (also recorded in the 2026-09-24 review Minor section below).*

- [x] **Release tool hardcodes the `"master"` branch** — `tools/release/cli.py:~186`
  `git_push(repo, "master")` fails on repositories that use `main` or another default branch — and by then all the expensive operations (bump, changelog, gate, tag) have already completed.
  **Fix:** Detect the default branch dynamically, or accept a `--branch` argument.
  *✅ Fixed (2026-09-24) — [cli.py:188-201](../../tools/release/cli.py) adds `_default_branch()`
  (symbolic-ref detection of `origin/HEAD`, `GitError` → None, no guessing); [cli.py:262-267](../../tools/release/cli.py)
  before push does `branch or _default_branch(repo)`, and if undeterminable raises RuntimeError `cannot determine the default
  branch; pass --branch`; `main()` exposes `--branch`. Four guards in `tests/test_release_tool.py`
  (detection / no origin / abort without push / pass-through).*

- [x] **Changelog `check` and `zh-commit` ignore `overrides_path`** — `tools/changelog/cli.py`
  These two subcommands always use `DEFAULT_OVERRIDES_PATH`; the `--overrides` argument is silently ignored.
  **Fix:** Pass `overrides_path` consistently to all subcommand functions.
  *✅ Fixed (2026-09-24) — [cli.py:270-294](../../tools/changelog/cli.py) the generate / check /
  zh-commit subcommand parsers all expose `--overrides`, and main() parses and forwards `overrides_path`
  uniformly (it turned out generate's parser was missing it too, so it was added under this item's
  "all subcommands" scope). Guards:
  `test_check_overrides_flag_is_honored` / `test_zh_commit_overrides_flag_writes_custom_file` /
  `test_generate_overrides_flag_renders_translations`.*

---

### 🟡 Suggestion (recommended fixes) → Plan: [P1](../documents/code-review-fix-plans/code-review-fix-suggestions-plan-b.md)

- [x] **Regex patterns recompiled on every tokenize** — `editor_syntax/regex_backend.py:570`
  Every `tokenize_document` call rebuilds and compiles the main regex. The spec is immutable and the result is always identical.
  **Suggestion:** Cache the compiled patterns per filetype.
  *Re-check: still present — [regex_backend.py:412-431](../../yate/editor_syntax/regex_backend.py) `_code_line_pattern(spec)` rebuilds and `re.compile`s on every call, no cache.*
  *✅ Fixed (2026-09-24) — [regex_backend.py](../../yate/editor_syntax/regex_backend.py) `_code_line_pattern` now has `@lru_cache(maxsize=None)` (`LangSpec` is a frozen dataclass with all-immutable fields, and the specs registry singleton poses no leak risk); guard `test_code_line_pattern_is_cached_per_spec`.*

- [x] **Config-mode boolean regex compiled 7 times per line** — `editor_syntax/regex_backend.py:647`
  In `_tokenize_config_line`, a regex is compiled once for each of the 7 boolean words.
  **Suggestion:** Precompile into a single alternation pattern `_CONFIG_BOOL_RE`.
  *Re-check: still present — [regex_backend.py:674-676](../../yate/editor_syntax/regex_backend.py) still builds the pattern word by word inside the loop.*
  *✅ Fixed (2026-09-24) — [regex_backend.py](../../yate/editor_syntax/regex_backend.py) a module-level precompiled alternation `_CONFIG_BOOL_RE` replaces the in-loop compilation; guard `test_config_bool_words_match_on_word_boundaries_only` (on/off/yes/no match, `only` does not match within a word).*

- [x] **`Document.modified` performs O(n) string comparison on every access** — `editor_core/document.py:82`
  Each access calls `get_text()` and compares the full text. The UI may read this property on every render cycle.
  **Suggestion:** Use a `_dirty` flag or cache the result by `content_version`.
  **Fixed (2026-09-23, commits `05106d5` + `5190225`):** Now an O(1) fast path via the `content_edits` edit count plus an exact fallback over the line tuple; exact across undo/redo; `_Edit.weight` keeps counts aligned in merged-typing scenarios.

- [x] **`create()` opens new files synchronously** — `app_features/explorer.py:82`
  Should use `open_path_later()` for consistency.
  *Re-check: still present — [explorer.py:385-387](../../yate/editor_view/explorer.py) still calls `self.open_path(target)` synchronously.*
  *✅ Fixed (verified 2026-09-24, no implementation needed) — explorer's `open_path` collaborator is injected as the async form at the wiring layer ([editor.py:156](../../yate/editor.py), :214, :1348 all use `open_path=self.open_path_later`), so the `self.open_path(target)` call sites in explorer.py are already in the correct form as-is; no change needed.*

- [x] **`_original_excepthook` captured at import time** — `crash.py:32`
  Should be captured inside `install()` to avoid import-order issues.
  *Re-check: still present — [logs.py:278-280](../../yate/logs.py) `CrashService` captures `sys.excepthook` at construction, with a comment marking it as import time.*
  *✅ Fixed (2026-09-24) — [logs.py](../../yate/logs.py) `CrashService.__init__` no longer touches `sys.excepthook` (initially `None`); the capture is deferred to the first `install()` call, and `uninstall()` restores the value captured at install time; guard `test_install_chains_to_and_restores_a_hook_installed_after_import`.*

- [x] **Wide characters (CJK) silently dropped at the last column** — `editor_term/emulator.py:315`
  Should wrap to the next line instead of being dropped.
  *Re-check: still present — [emulator.py:426-430](../../yate/editor_term/emulator.py) a wide character arriving at the last column just sets the autowrap flag and returns without actually wrapping.*
  *✅ Fixed (2026-09-24) — [emulator.py](../../yate/editor_term/emulator.py) when a wide character reaches the last column and DECAWM is on: write a blank placeholder in the last column → `_index()` wraps immediately → place it fully at column 0 of the new line (a wide character physically cannot fit in the last column, so deferred wrapping is impossible; DECAWM off and mid-line paths unchanged); guards `test_wide_character_at_the_last_column_is_drawn_on_the_next_line` and two others.*

- [x] **`fc-cache` uses `shell=True`** — `services/fonts.py:230`
  Unnecessary and poor for portability.
  **Suggestion:** Invoke directly with a list of arguments.
  *✅ Fixed (2026-09-24, PR #13 review fix) — [fonts.py:267-283](../../yate/services/fonts.py)
  switched to list arguments + `timeout=10`, with failures logged via `log.debug` (guard in the PR #13 section below).*

- [x] **Unused variables in the completion resolver** — `editor_lsp/manager.py:520`
  `kind_raw` / `sort_raw` are unused.
  **Fixed (verified 2026-09-23):** [manager.py:537-544](../../yate/editor_lsp/manager.py) both variables now participate in the type narrowing of `kind=` / `sort_text=`.

- [x] **Vim `e` motion does not skip whitespace between words** — `keymaps/vim.py:295`
  Inconsistent with real vim behavior.
  **Fixed (verified 2026-09-23):** [buffer.py:56-69](../../yate/editor_core/buffer.py) `word_end()` skips whitespace first and then finds the word end; the vim `e` motion is based on this implementation.

- [x] **`_exit_code` returns `None` for both "still active" and "API failure"** — `editor_term/pty_proc.py:495`
  Ambiguous semantics; the two states should be distinguished.
  *Re-check: still present — [pty_proc.py:557-566](../../yate/editor_term/pty_proc.py) both `STILL_ACTIVE` and a `GetExitCodeProcess` failure return `None`.*
  *✅ Fixed (2026-09-24) — [pty_proc.py](../../yate/editor_term/pty_proc.py) adds `ExitState = Union[int, Literal["running", "failed"]]` and a three-state method `_exit_code_or_failed()`; the public `_exit_code()` becomes a compatibility wrapper (signature `Optional[int]` unchanged); calibration: the plan's claimed "L533 status bar polling" is actually the exit-code query in `read_loop` teardown; guards are one per ConPTY three-state case (Windows-only skip).*

- [x] **Recursive `walk_files` may exceed the recursion limit** — `services/workspace.py:185`
  Extremely deep directory trees trigger `RecursionError`.
  **Suggestion:** Switch to an iterative approach (`os.walk` or an explicit stack).
  *Re-check: partially fixed — symlink loops are guarded (2026-09-23, commit `a89a720`, [workspace.py:244-248](../../yate/services/workspace.py)); but the implementation is still nested recursive functions, and the recursion-depth risk for very deep directories is unchanged.*
  *✅ Fixed (2026-09-24) — [workspace.py](../../yate/services/workspace.py) both `walk_files` and `visible_tree` switched to explicit-stack iteration (strictly preserving the original DFS pre-order: directories first, `name.lower()`); `visible_tree` also gained symlink-loop protection; guards: a 1500-level-deep chain does not blow up (synthetic virtual chain construction, runnable cross-platform) + a real symlink-loop case.*

- [x] **`diagnostics_on_line` called twice per rendered line** — `editor_view/editor.py:440`
  Once for gutter marks, once for underlines.
  **Suggestion:** Compute once and pass as an argument.
  *Re-check: still present — [editor.py:424-427](../../yate/editor_view/editor.py) and [editor.py:571-590](../../yate/editor_view/editor.py) each call it once.*
  *✅ Fixed (2026-09-24) — [editor.py](../../yate/editor_view/editor.py) `render_line` queries `line_diags` once per line and passes it down to the gutter and `_diagnostic_underlines` (2→1 queries per rendered line, landed per the downgrade strategy — no per-frame hook at the widget layer); guard `test_render_line_queries_diagnostics_once_per_row`.*

- [x] **`_welcome_lines()` rebuilt on every render** — `editor_view/editor.py:506`
  Content changes only when the keymap changes; should be cached.
  *Re-check: still present — [editor.py:495-510](../../yate/editor_view/editor.py) no cache.*
  *✅ Fixed (2026-09-24) — [editor.py](../../yate/editor_view/editor.py) `_welcome_lines` converted to an instance method and cached by `(theme.name, vim_keys)` (the cache key adds a theme dimension over the original strategy, preventing stale colors after theme switches); guard `test_welcome_rows_cached_per_theme_and_keymap`.*

- [x] **Stale highlight keys not cleared after a discard** — `editor_view/editor.py:365`
  Causes a forced 80ms debounce delay even when no edits are pending.
  *Re-check: still present — [editor.py:346-357](../../yate/editor_view/editor.py) the discard path clears only the scheduled key, not `_hl_tokens/_hl_doc/_hl_version/_hl_filetype`.*
  *✅ Fixed (2026-09-24) — [editor.py](../../yate/editor_view/editor.py) after `refresh()` the discard branch appends `_schedule_highlight(0.0)` to reschedule immediately, skipping the extra debounce window (the anti-flash design of the old `_hl_tokens` continuing to color is kept, cache not cleared); guard `test_discarded_highlight_pass_reschedules_immediately` (does not wait 0.08s).*

- [x] **`_cursor_anchor()` called 3+ times per rendered line** — `editor_view/editor.py:131`
  Each call re-traverses the pane tree to evaluate `is_active_view`.
  **Suggestion:** Compute once and pass along.
  *Re-check: still present — [editor.py:151-158](../../yate/editor_view/editor.py) the render path calls it independently in multiple places.*
  *✅ Fixed (2026-09-24) — [editor.py](../../yate/editor_view/editor.py) `render_line` computes cursor/anchor once per line and passes it down to `_selection` and `_row_style_ranges` (3→1 times per line, same pattern as S12); guard `test_render_line_computes_cursor_anchor_once_per_row`.*

- [x] **Dead conditional branch** — `editor_view/terminal.py:251`
  `cell.char if cell.char != ' ' else ' '` — both branches are identical; a refactor leftover.
  *Re-check: still present — [terminal.py:280](../../yate/editor_view/terminal.py) the identity branch is kept as-is.*
  *✅ Fixed (2026-09-24) — [terminal.py](../../yate/editor_view/terminal.py) simplified to `cell.char`, removing the identity branch; all terminal rendering tests green.*

- [x] **Redundant scroll restore** — `editor_view/panes.py:415`
  `reconcile` restores scrolling for the active leaf, but `apply_doc` (the caller) has already done so.
  *Re-check: still present — [panes.py:474-483](../../yate/editor_view/panes.py).*
  *✅ Fixed (2026-09-24; gap and secondary race completed 2026-09-25) — [panes.py](../../yate/editor_view/panes.py) the reconcile restore loop skips the focus leaf (split/close/only callers all restore the active leaf via `apply_doc` afterwards, so duplication existed in this one place only), guard `test_split_close_restores_scroll_for_focus_and_inactive_leaves`; the pre-existing mount-time gap uncovered by the guard (`scroll_to` being clamped back to the origin by Textual before the first layout) was fixed: a new `PaneHost.restore_scroll` retries until the offset lands, and both reconcile and `apply_doc` now go through it; the secondary race caught by same-day full verification (the view was measured but a delayed `_scroll_to` had not landed, so `capture_active` wrote back a placeholder 0) was fixed with `PaneManager.pending_restores` registering in-flight leaves; the guard was upgraded to directly assert `scroll_offset.y == saved` after close, run 3 times in a row with no jitter.*

- [x] **`id(document)` as a dictionary key is risky** — `editor_view/panes.py:32`
  If the document is GC'd and the address reused, stale state will be retrieved.
  **Fixed (verified 2026-09-23):** [session.py:250-254](../../yate/session.py) now uses the stable `Document.uid` as the view-state dictionary key.
  *Link calibration (checked while tidying docs): originally pointed to `yate/editor_view/pane_types.py`, which was later deleted and merged into
  `yate/session.py` (`ViewState` and the pane-tree operations moved together), so it was changed to `session.py`.*

- [x] **`_FakePtyImpl.instances` is class-level mutable state** — `tests/test_terminal.py`
  May leak between tests.
  **Suggestion:** Use a fixture-scoped list or `monkeypatch.setattr`.
  **Fixed (verified 2026-09-23):** [test_terminal.py:268-311](../../tests/test_terminal.py) the fixture now resets `instances` before each test and monkeypatches the PTY implementation, eliminating the leak path.

- [x] **Test spawns a 30-second sleep subprocess** — `tests/test_lsp.py`
  Orphan-process risk if cleanup fails.
  **Suggestion:** Use a shorter sleep or a self-terminating script.
  *Re-check: still present — [test_lsp.py:847](../../tests/test_lsp.py) still `time.sleep(30)`.*
  *✅ Fixed (2026-09-24) — [test_lsp.py](../../tests/test_lsp.py) switched to a `time.sleep(2)` self-terminating script, with the STARTING wait cap narrowed to 1.5s and `wait_for(proc.wait(), 4.0)`; the exposure window on cleanup failure narrowed from 30s to ~2s (the target case measured 0.23s).*

- [x] **Hardcoded version number `"0.2.4"`** — `tests/test_theme_palettes.py`
  Requires manual updating on every release.
  **Suggestion:** Add a semver-parseable assertion, or cross-reference the release tool.
  *Re-check: still present — [test_theme_palettes.py:271](../../tests/test_theme_palettes.py) still `assert yate.__version__ == "0.2.4"`.*
  *✅ Fixed (2026-09-24) — [test_theme_palettes.py](../../tests/test_theme_palettes.py) now uses `re.fullmatch(r"\d+\.\d+\.\d+", yate.__version__)` + a non-empty check, decoupling it from releases; `test_pyproject_keeps_the_single_dynamic_version_source` retained.*

- [x] **`generate()` uses `date.today()`, making output non-reproducible** — `tools/changelog/cli.py`
  **Suggestion:** Accept an optional `date` argument.
  *Re-check: still present — [cli.py:92](../../tools/changelog/cli.py) still `datetime.date.today()`, CLI has no `--date`.*
  *✅ Fixed (2026-09-24) — [cli.py](../../tools/changelog/cli.py) `generate(..., date: Optional[str] = None)` + CLI `--date YYYY-MM-DD`; when not given, keeps `today()` (behavior unchanged); guards `test_generate_date_option_stamps_generated_notes` / `test_generate_cli_date_flag_is_honored`.*

- [x] **`--limit` flag has no test** — `tests/test_changelog_tool.py`
  *Re-check: still present — the CLI already has `--limit` ([cli.py:251](../../tools/changelog/cli.py)), but the test file has no corresponding case.*
  *✅ Fixed (2026-09-24) — guards `test_generate_limit_1_keeps_only_the_newest_commit` (also asserting both `read_commits` calls forward limit=1) and `test_generate_limit_zero_and_negative_forwarded_verbatim` (behavior pinned by testing: `limit=0` → empty-entries document, `limit=-1` → all entries, per `git log -n` semantics).*

- [x] **Case-insensitive matching mechanism undocumented** — `tests/test_workspace_filter.py`
  **Fixed (verified 2026-09-23):** [test_workspace_filter.py:160-164](../../tests/test_workspace_filter.py) now has a dedicated case `test_matching_is_case_insensitive` pinning that behavior.

- [x] **`position` variable name used for two different concepts** — `tools/changelog/segments.py`
  **Suggestion:** Rename the loop variable to `seg_index`.
  *Re-check: still present — [segments.py:102](../../tools/changelog/segments.py) (segment index) and [segments.py:122](../../tools/changelog/segments.py) (commit position) share the same name.*
  *✅ Fixed (2026-09-24) — [segments.py](../../tools/changelog/segments.py) the loop variable renamed to `seg_index` (L102-114), the commit topological `position` kept; pure rename with zero behavior change, all 53 changelog tests green.*

- [x] **The subject field may contain embedded field separators** — `tools/changelog/gitdata.py`
  Theoretical issue, extremely unlikely in practice.
  *Re-check: still present (theoretical) — body retains stray separators via `maxsplit`, and the subject field itself has no protection.*
  *✅ Fixed (2026-09-25, P2 wave 1 SP4): pinned per implementation — a comment was added at the `maxsplit=4` boundary explaining it (a `\x1f` embedded in the subject is truncated into the body), plus one pinning case `test_parse_log_output_subject_with_stray_separator_truncates_into_body`; zero parsing-logic changes.*

- [x] **`files_dirty` path parsing may mishandle leading spaces** — `tools/release/cli.py`
  *Re-check: still present — [cli.py:63-75](../../tools/release/cli.py) parsing logic unchanged.*
  *✅ Fixed (2026-09-24) — [cli.py](../../tools/release/cli.py) `files_dirty` switched to NUL-separated parsing via `git status --porcelain -z` (paths verbatim; R/C records consume a second NUL field, new paths measured first), return signature unchanged; guards `test_files_dirty_returns_verbatim_paths_from_a_real_repo` / `test_files_dirty_consumes_z_rename_records_and_keeps_quotes`.*

- [x] **Test deeply accesses private highlight attributes** — `tests/test_app_textual.py`
  Tightly coupled to the implementation and fragile under refactoring.
  **Suggestion:** Expose a narrow interface (e.g., a `HighlightProbe` protocol).
  *Re-check: still present — [test_app_textual.py:204-314](../../tests/test_app_textual.py) still asserts `_hl_tokens` and other private attributes directly.*
  *✅ Fixed (2026-09-24) — [editor.py](../../yate/editor_view/editor.py) adds a public `highlight_probe()` (a `HighlightProbe` frozen dataclass read-only snapshot with tokens/doc/version/filetype/scheduled_key/timer) and a public `tokens_for(row)`; [test_app_textual.py](../../tests/test_app_textual.py) migrated all 30 private accesses to the probe, and `cast(Any, editor)` was deleted (no Protocol, compliant with R2).*

- [x] **`_FakeApp` does not implement all app hooks** — `tests/test_editor_core.py`
  New keymap actions calling unimplemented methods raise `AttributeError`.
  *Re-check: still present — [test_editor_core.py:394-406](../../tests/test_editor_core.py) still a minimal stand-in (with a docstring explaining the boundary).*
  *✅ Fixed (2026-09-24) — [test_editor_core.py](../../tests/test_editor_core.py) `_FakeApp` gained `__getattr__` (non-underscore names return a call-recording no-op; `_`/dunder names raise AttributeError to prevent recursion), with a docstring noting "new actions default to no-op"; guards: an unimplemented hook is callable and recorded, and `_private` still raises AttributeError.*

---

### 🟢 Nice-to-have → Plan: [P2](../documents/code-review-fix-plans/code-review-fix-nice-to-have-plan-c.md)

- [x] **Saving always uses LF, ignoring original/platform line endings** — `editor_core/document.py:97`
  *Re-check: still present — [document.py:50-53](../../yate/editor_core/document.py) normalizes everything to LF on open and writes out with LF on save.*
  *✅ Fixed (2026-09-25, P2 wave 1 SP1): Document records the dominant EOL on open (crlf/lf/cr, CRLF wins ties) and writes it back on save; new files always use LF. Guards: `test_save_round_trips_a_crlf_file_with_crlf_endings` and 2 others; the behavior change awaits manual confirmation by the user on real CRLF files.*

- [x] **Config-mode tokenizer may produce overlapping tokens** — `editor_syntax/regex_backend.py:636`
  *Re-check: still present — `_tokenize_config_line`'s `finditer` calls emit independently, so numbers/boolean words inside strings get colored twice.*
  *✅ Fixed (2026-09-25, P2 wave 1 SP2): a single alternation scan `_CONFIG_TOKEN_RE` (string|number|bool, mutually exclusive on the first character); a consuming scan inherently does not overlap; numbers/boolean words inside key names are no longer double-colored. Guards: `test_config_number_inside_string_is_not_double_colored` and 2 others.*

- [x] **Missing-symbol errors from shared libraries lack context** — `editor_syntax/ts_backend/languages.py:172`
  *Re-check: still present (partially improved) — missing dependencies already have a clear message ([languages.py:218-221](../../yate/editor_syntax/ts_backend/languages.py)), but a missing symbol still raises a bare `AttributeError` from `getattr(dll, symbol)`.*
  *✅ Fixed (2026-09-25, P2 wave 1 SP2): `getattr` is wrapped in `try/except AttributeError` and re-raised as `RuntimeError` (with the library path and symbol name) `from exc`; `_FAILED` cache semantics unchanged. Guard: `test_missing_symbol_error_includes_library_path_and_symbol`.*

- [x] **`_to_char` lacks comments on the intermediate-character byte-offset edge case** — `editor_syntax/ts_backend/backend.py:115`
  *✅ Documented (2026-09-25, P2 wave 1 SP2): `_to_char` gained a docstring — multi-byte intermediate offsets are dropped via `errors="ignore"` as incomplete trailing characters and mapped to the first column of the sliced character (comment only, verified word by word against the actual behavior in existing cases).*

- [x] **Outdent removes `tab_width` spaces instead of returning to the previous tab stop** — `editor_core/buffer.py:277`
  *Re-check: mostly still present — [buffer.py:510-525](../../yate/editor_core/buffer.py) already supports stripping whole tabs, but space-based indentation is still removed by `tab_width` rather than aligned to the previous stop.*
  *✅ Fixed (2026-09-25, P2 wave 1 SP1): space indentation now uses `rrem = removed % tab_width` to align to the previous stop (3 spaces→0, 8 spaces→4); whole-tab stripping unchanged. 2 guards. Side effect (consistent with the strategy's intent): 1–3 spaces went from no-op to zeroing.*

- [x] **`replace_current` could be simplified with `replace_range`** — `editor_core/search.py:126`
  *Re-check: still present — [search.py:102](../../yate/editor_core/search.py) the independent implementation remains.*
  *✅ Fixed (2026-09-25, P2 wave 1 SP1): `replace_current` now calls `buffer.replace_range` and the duplicate implementation was removed; the single-step undo contract has a guard. Semantic calibration: replacing with an empty string changed from a silent no-op to deleting the match (aligned with `replace_all`; `replace_current` has no production callers, so the difference is unreachable).*

- [x] **`_soft_reset` (ESC c) does not exit the alternate screen** — `editor_term/emulator.py:250`
  *Re-check: still present — [emulator.py:387-397](../../yate/editor_term/emulator.py) does not switch back to the primary screen.*
  *✅ Fixed (2026-09-25, P2 wave 1 SP3): `_soft_reset` calls `_set_alt_screen(False, save_cursor=False)` at entry to return to the primary screen (the plan's nominated `_exit_alt_screen` does not exist; the pre-approved equivalent reset path was used). Guard: `test_soft_reset_in_alternate_screen_returns_to_primary`.*

- [ ] **ctrl+digit bindings use the kitty protocol, unsupported by most terminals** — `keymaps/base.py:105`
  *Re-check: still present — [base.py:118-121](../../yate/keymaps/base.py) still encodes as CSI-u.*
  *⏸ Deferred (2026-09-25, P2 decision gate G1): keep the kitty status quo, with the note "to be fully fixed once KeyBinding is refactored for WT"; to be handled together with the `FOCUS_EDITOR_KEY` single-point constant introduced by N19 at that time.*

- [x] **`cycle_tab` allows a no-op loop** — `app.py:453`
  *Re-check: still present — [editor.py:476-484](../../yate/editor.py) with a single tab it only shows a hint.*
  *✅ Fixed (2026-09-25, P2 wave 2 SP6): `cycle_tab` now checks `len(session.docs) <= 1` at entry and silently returns (`session.cycle` returns None in exactly this one case, so the rewrite is equivalent); the multi-tab loop is unchanged. Guard: `test_cycle_tab_with_single_tab_is_silent_noop` (the old "asserts a hint" case was rewritten for the new behavior).*

- [x] **The smoke test tool itself has no tests** — `tools/smoke_test/`
  *Re-check: still present — no smoke-tool self-tests under `tests/`.*
  *✅ Fixed (2026-09-25, P2 wave 1 SP4): created [test_smoke_tool.py](../../tests/test_smoke_tool.py) with 14 cases — `select_scenarios` 5, `Reporter` 4, `extract_svg_rows` 4, scenario timeout 1 (the harness end-to-end is not tested by convention).*

- [x] **SVG extraction regex is fragile and depends on the Textual version** — `tools/smoke_test/testsuite.py`
  *Re-check: still present — extraction is still based on SVG text parsing ([harness.py:130](../../tools/smoke_test/harness.py) `extract_svg_rows`).*
  *✅ Fixed (2026-09-25, P2 wave 1 SP4): the regex was tightened to the measured Textual 8.2.8 format with a version comment; a new `SvgDriftError` raises when the count of `<text` occurrences does not match the number of matches, including an SVG header fragment; equivalence of the old and new regexes was verified before tightening (identical extraction results from a real 17k-character SVG). 4 guards.*

- [x] **No timeout for individual scenario execution** — `tools/smoke_test/testsuite.py`
  *Re-check: still present — assertion polling has a 5s timeout (`wait_until`), but overall scenario execution has no timeout protection.*
  *✅ Fixed (2026-09-25, P2 wave 1 SP4): `RunOptions.timeout` (default 60s) + CLI `--timeout`; scenarios are wrapped in `asyncio.wait_for`, with a timeout recorded as an error while later scenarios keep running; under `--repeat`, `_worse()` guarantees an error result is not overwritten by a good one. Guard: `test_run_scenarios_timeout_fails_scenario_and_continues`; `--timeout 0.001` end-to-end measured exit 1.*

- [x] **`check_commit_pushed` supports only `gitee.com`** — `tools/changelog/gitee.py`
  *Re-check: still present — [gitee.py:61-85](../../tools/changelog/gitee.py) returns `None` for other hosts.*
  *✅ Fixed (2026-09-25, P2 wave 1 SP4): dispatch by host (gitee OpenAPI v5 / github REST / None otherwise); a new `check_supported` makes the caller `cli.py` print `cannot verify pushes ... skipping gate` for unsupported hosts and skip (no longer a silent pass). 6 guards (monkeypatched, zero network).*

- [x] **`strip_unreleased` edge cases (an Unreleased-only section) untested** — `tools/changelog/render.py`
  *Re-check: still present — the test file has no direct `strip_unreleased` cases.*
  *✅ Fixed (2026-09-25, P2 wave 1 SP4): three boundary cases (an Unreleased-only section → only the header remains; an empty Unreleased section → the heading and blank lines are removed; Unreleased at the end → the whole section is dropped).*

- [x] **Docs mention e2e git tests that do not exist** — `tests/test_changelog_tool.py`
  **Fixed (verified 2026-09-23):** [test_changelog_tool.py:689](../../tests/test_changelog_tool.py) now has a "real git end-to-end" test section (a real temporary git repo, skipped when git is unavailable).
