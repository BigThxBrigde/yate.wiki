# yate Code Review — Full Code Audit — 2026-09-16



## Full Code Audit — 2026-09-16



> **2026-09-23 Re-review**: Verified each item line by line against the current code (during which the L4→L0 layering refactor was completed, and the original `app_features/*` paths were migrated). Fixed items are marked `[x]` with evidence; items found to no longer hold are collected in the "Obsolete Items" section at the end.

>

> **Fix plans** (located at `.trae/documents/code-review-fix-plans/`; updated with status re-reviews from 2026-09-24, with fixed / changed / newly added items annotated within each plan):

>

> - Critical → [code-review-fix-critical-plan-a.md](../documents/code-review-fix-plans/code-review-fix-critical-plan-a.md)
> - Suggestion → [code-review-fix-suggestions-plan-b.md](../documents/code-review-fix-plans/code-review-fix-suggestions-plan-b.md)
> - Nice-to-have → [code-review-fix-nice-to-have-plan-c.md](../documents/code-review-fix-plans/code-review-fix-nice-to-have-plan-c.md)



### 🔴 Critical (must fix) → Plan: [P0](../documents/code-review-fix-plans/code-review-fix-critical-plan-a.md)



- [x] **`:wq` exits even when the save fails, causing data loss** — `app_features/commands.py:54`

  `_wq` calls `save_document()` and then unconditionally `quit(force=True)`. If the save fails (no path, user cancelled, permission error), `force=True` skips the unsaved-changes check and exits directly, losing work.

  **Fix:** On save failure, check `doc.modified` or have `save_document` return a success flag, and only quit when the save succeeds.



- [x] **Completion popup staleness check only compares the row, which can corrupt text** — `app_features/completion.py:121`

  After the LSP await returns, only `buf.row != row` is checked. If the user keeps typing on the same line (column changes), a stale completion is still shown, and on acceptance `replace_range` uses outdated coordinates.

  **Fix:** Also compare `col` and/or the prefix text.



- [x] **Folder deletion closing tabs does not notify LSP** — `app_features/explorer.py:107`

  When deleting a folder causes open tabs to close, the document is removed from `app.docs` but `lsp.on_document_closed()` is not called, leaving the LSP server with a stale `didOpen` state.

  **Fix:** Iterate over the closed documents and call `lsp.on_document_closed()`.



- [x] **LSP `_read_loop` does not catch all exceptions, causing requests to hang forever** — `editor_lsp/client.py:345`

  Unexpected errors (OSError, ValueError, etc.) silently terminate the read loop, while the client stays in `READY` state, so all pending requests hang forever.

  **Fix:** Add `except Exception` capture in `_read_loop` to transition the client state to `FAILED`.

  *✅ Fixed (2026-09-24, commit `e5a3001`) — [client.py:429-465](../../yate/editor_lsp/client.py) failure teardown extracted into `_fail_pending()`; `_read_loop` gained an `except Exception` fallback (`log.exception` + fail pending), and its `finally` uniformly sets `FAILED` for non-`STOPPED` exits; `start_request` rejects new requests outright when in `FAILED`. Guard `test_malformed_frame_marks_failed_and_fails_requests` (malformed frame → FAILED, in-flight requests terminate with exception, subsequent requests fail immediately).*



- [x] **LSP `register_server` race condition** — `editor_lsp/manager.py:118`

  Cancelling an in-progress startup task is fire-and-forget. The cancelled task's `finally` block may later remove the new replacement task's entry in `_starting`, causing it to lose tracking.

  **Fix:** Before cancelling, check whether the task is the currently active one, or use a cancellation-safe cleanup.

  *✅ Fixed (2026-09-24, commit `dc1f3ac`) — [manager.py:227-235](../../yate/editor_lsp/manager.py) `ensure_client` teardown changed to identity-conditional pop ("whoever tracks it clears it"); the cancelled path's cleanup is still completed synchronously by `register_server`'s filter. Guard `test_register_replace_race_keeps_new_starting_task_tracked` (swapping config mid-slow-startup: old task cancelled, new task entry not popped by old teardown, concurrent startup yields a single client).*



- [x] **`replace_all` does not clamp the cursor after modifying lines** — `editor_core/search.py:148-170`

  After a bulk replace, the cursor column may exceed the new (shorter) line length. Code reading `buffer.col` before the next redraw would see an invalid position.

  **Fix:** After the replace loop, clamp the cursor: `c = min(c, len(buffer.lines[r]))`.

  *✅ Fixed (verified 2026-09-24) — [search.py:143-151](../../yate/editor_core/search.py) after the replace loop ends and before recording undo, applies a `min(col, len(line))` clamp; the guard is the smoke harness's global `invariant:cursor_col`.*



- [x] **Completion popup swallows all keystrokes, including Ctrl+S, Ctrl+Z** — `editor_view/editor.py:163`

  When the completion popup is open, all keys are consumed, so the user cannot save or undo.

  **Fix:** Pass high-priority commands (Ctrl+S, Ctrl+Z, Ctrl+Q, etc.) through to the keymap dispatch.

  *Fixed (2026-09-23) — [editor.py:551-570](../../yate/editor.py) now only consumes `tab` / `enter` / `up` / `down` / `escape`, with all other keys falling through to normal dispatch (`event_to_raw` → `handle_raw_key` → `CompletionController.after_editor_key`): typed characters continue to be written to the buffer and re-query candidates by the new prefix, and global shortcuts like `Ctrl+S` / `Ctrl+Z` / `Ctrl+P` are usable again. See `tests/test_app_textual.py::test_completion_popup_keeps_typing_and_filters`, smoke scenario `regress_completion_staleness` (characters land and popup re-queries by new prefix) and `regress_completion_popup_keys` (key division: printable chars and global keys fall through, `tab`/`down`/`escape` still owned by the popup).*

  *Attribution (corrected in 2026-09-23 re-review): the key-swallowing code was introduced by `e70dd15` (2026-09-12), but at that time `EditorView.on_key` did not `stop()` on unrecognized keys, so the event bubbled up to `YateApp.on_key`'s fallback routing — therefore **master (`673b077`) had no such problem in practice**: typing `p`/`h` while the popup was open correctly entered the buffer (`alp`/`alph`), and `Ctrl+Z` correctly undid. This round's layering refactor (Plan D) changed `EditorView.on_key` to unconditionally `stop()` and moved the popup branch into `Editor.handle_key`, so unconsumed keys no longer bubbled up, and only then did this defect first actually manifest.*



- [x] **Command palette CJK character alignment error** — `editor_view/palette.py:178`

  It uses `len(display)` instead of `theme.cell_len(display)` to compute padding. CJK characters (2 cells wide) cause the hint column to misalign.

  **Fix:** Use `cell_len()` to compute display width.

  *✅ Fixed (2026-09-24) — [palette.py:266-268](../../yate/editor_view/palette.py) now uses `theme.cell_len(display)` (also recorded under the 2026-09-24 review Minor section below).*



- [x] **Release tool hardcodes `"master"` branch** — `tools/release/cli.py:~186`

  `git_push(repo, "master")` fails on repos using `main` or another default branch — and by then all the expensive operations (bump, changelog, gate, tag) are already done.

  **Fix:** Dynamically detect the default branch, or accept a `--branch` argument.

  *✅ Fixed (2026-09-24) — [cli.py:188-201](../../tools/release/cli.py) added `_default_branch()` (symbolic-ref detection of `origin/HEAD`, `GitError` → None, no guessing); [cli.py:262-267](../../tools/release/cli.py) `branch or _default_branch(repo)` before push, `RuntimeError` (`cannot determine the default branch; pass --branch`) if undeterminable; `main()` exposes `--branch`. Guards: 4 tests in `tests/test_release_tool.py` (detect / no origin / abort without push / passthrough).*



- [x] **Changelog `check` and `zh-commit` ignore `overrides_path`** — `tools/changelog/cli.py`

  These two subcommands always use `DEFAULT_OVERRIDES_PATH`, silently ignoring the `--overrides` argument.

  **Fix:** Pass `overrides_path` consistently to all subcommand functions.

  *✅ Fixed (2026-09-24) — [cli.py:270-294](../../tools/changelog/cli.py) the generate / check / zh-commit subcommand parsers all expose `--overrides`, and main() parses and forwards `overrides_path` uniformly (the generate parser was also missing it, so it was filled in per this item's "all subcommands" scope). Guards: `test_check_overrides_flag_is_honored` / `test_zh_commit_overrides_flag_writes_custom_file` / `test_generate_overrides_flag_renders_translations`.*



---



### 🟡 Suggestion (recommended fix) → Plan: [P1](../documents/code-review-fix-plans/code-review-fix-suggestions-plan-b.md)



- [x] **Regex pattern recompiled on every tokenize** — `editor_syntax/regex_backend.py:570`

  Every `tokenize_document` call rebuilds and recompiles the main regex. The spec is immutable, so the result is always the same.

  **Suggestion:** Cache the compiled pattern per filetype.

  *Re-review: still present — [regex_backend.py:412-431](../../yate/editor_syntax/regex_backend.py) `_code_line_pattern(spec)` rebuilds and `re.compile`s on every call, with no caching.*

  *✅ Fixed (2026-09-24) — [regex_backend.py](../../yate/editor_syntax/regex_backend.py) `_code_line_pattern` got `@lru_cache(maxsize=None)` (`LangSpec` is a frozen dataclass with all-immutable fields, and spec registries are singletons with no leak risk); guard `test_code_line_pattern_is_cached_per_spec`.*



- [x] **Config-mode boolean regex compiled 7 times per line** — `editor_syntax/regex_backend.py:647`

  `_tokenize_config_line` compiles one regex per boolean word, for 7 words.

  **Suggestion:** Precompile into a single alternation pattern `_CONFIG_BOOL_RE`.

  *Re-review: still present — [regex_backend.py:674-676](../../yate/editor_syntax/regex_backend.py) still builds the pattern per-word inside the loop.*

  *✅ Fixed (2026-09-24) — [regex_backend.py](../../yate/editor_syntax/regex_backend.py) module-level `_CONFIG_BOOL_RE` precompiled alternation replaces the in-loop compilation; guard `test_config_bool_words_match_on_word_boundaries_only` (on/off/yes/no hit, `only` inside a word does not hit).*



- [x] **`Document.modified` does an O(n) string comparison on every access** — `editor_core/document.py:82`

  Every access calls `get_text()` and compares the full text. The UI may read this property every render cycle.

  **Suggestion:** Use a `_dirty` flag or cache the result by `content_version`.

  **Fixed (2026-09-23, commits `05106d5` + `5190225`):** changed to a `content_edits` edit-count O(1) fast path + line-tuple exact fallback, exact across undo/redo; `_Edit.weight` keeps the count aligned for merged typing scenarios.



- [x] **`create()` opens new files synchronously** — `app_features/explorer.py:82`

  Should use `open_path_later()` for consistency.

  *Re-review: still present — [explorer.py:385-387](../../yate/editor_view/explorer.py) still calls `self.open_path(target)` synchronously.*

  *✅ Fixed (verified 2026-09-24, no implementation needed) — explorer's `open_path` collaborator is already injected with the async form at the wiring layer ([editor.py:156](../../yate/editor.py), :214, :1348 all use `open_path=self.open_path_later`); the `self.open_path(target)` call site inside explorer.py staying as-is is already the correct form, no change needed.*



- [x] **`_original_excepthook` captured at import time** — `crash.py:32`

  Should be captured inside `install()` to avoid import-order issues.

  *Re-review: still present — [logs.py:278-280](../../yate/logs.py) `CrashService` captures `sys.excepthook` at construction, with a comment marking it as import time.*

  *✅ Fixed (2026-09-24) — [logs.py](../../yate/logs.py) `CrashService.__init__` no longer touches `sys.excepthook` (starts `None`); capture is deferred to the first `install()` call, and `uninstall()` restores the value captured at install time; guard `test_install_chains_to_and_restores_a_hook_installed_after_import`.*



- [x] **Wide characters (CJK) silently dropped at the last column** — `editor_term/emulator.py:315`

  Should wrap to the next line instead of being dropped.

  *Re-review: still present — [emulator.py:426-430](../../yate/editor_term/emulator.py) when a wide char reaches the last column it only sets the autowrap flag and returns, without actually wrapping.*

  *✅ Fixed (2026-09-24) — [emulator.py](../../yate/editor_term/emulator.py) when a wide char reaches the last column with DECAWM on: write an empty placeholder in the last column → `_index()` immediately wraps → place the full char at col 0 of the new line (a wide char physically cannot fit in the last column, so deferred wrapping is impossible; DECAWM-off and mid-line paths unchanged); guards `test_wide_character_at_the_last_column_is_drawn_on_the_next_line` and two others.*



- [x] **`fc-cache` uses `shell=True`** — `services/fonts.py:230`

  Unnecessary and poorly portable.

  **Suggestion:** Call directly with a list of arguments.

  *✅ Fixed (2026-09-24, PR #13 review fix) — [fonts.py:267-283](../../yate/services/fonts.py) changed to a list of args + `timeout=10`, failures logged via `log.debug` (guard in the PR #13 section below).*



- [x] **Unused variables in the completion parser** — `editor_lsp/manager.py:520`

  `kind_raw` / `sort_raw` are unused.

  **Fixed (verified 2026-09-23):** [manager.py:537-544](../../yate/editor_lsp/manager.py) both variables now participate in `kind=` / `sort_text=` type narrowing.



- [x] **Vim `e` motion does not skip inter-word whitespace** — `keymaps/vim.py:295`

  Inconsistent with real vim behavior.

  **Fixed (verified 2026-09-23):** [buffer.py:56-69](../../yate/editor_core/buffer.py) `word_end()` first skips whitespace then finds the word end, and the vim `e` motion is based on this implementation.



- [x] **`_exit_code` returns `None` for both "still active" and "API failure"** — `editor_term/pty_proc.py:495`

  The semantics are ambiguous; the two states should be distinguished.

  *Re-review: still present — [pty_proc.py:557-566](../../yate/editor_term/pty_proc.py) both `STILL_ACTIVE` and `GetExitCodeProcess` failure return `None`.*

  *✅ Fixed (2026-09-24) — [pty_proc.py](../../yate/editor_term/pty_proc.py) added `ExitState = Union[int, Literal["running", "failed"]]` and a three-state method `_exit_code_or_failed()`; the public `_exit_code()` is now a compatible wrapper (signature `Optional[int]` unchanged); calibration: the "L533 status-bar polling" mentioned in the plan is actually the exit-code query at `read_loop` teardown; guards are one per ConPTY three-state (Windows-only skip).*



- [x] **Recursive `walk_files` may exceed the recursion limit** — `services/workspace.py:185`

  Very deep directory trees trigger `RecursionError`.

  **Suggestion:** Use an iterative approach (`os.walk` or an explicit stack).

  *Re-review: partially fixed — symlink loops are now guarded (2026-09-23, commit `a89a720`, [workspace.py:244-248](../../yate/services/workspace.py)); but the implementation is still a nested recursive function, so the recursion-depth risk for very deep directories remains.*

  *✅ Fixed (2026-09-24) — [workspace.py](../../yate/services/workspace.py) both `walk_files` and `visible_tree` switched to explicit-stack iteration (strictly preserving the original DFS preorder: directories first, then `name.lower()`), and `visible_tree` gained symlink-loop protection; guards: a 1500-level deep chain does not blow up (synthetic virtual chain, cross-platform runnable) + a real symlink-loop case.*



- [x] **`diagnostics_on_line` called twice per rendered row** — `editor_view/editor.py:440`

  Once for the gutter marker, once for the underline.

  **Suggestion:** Compute once and pass as an argument.

  *Re-review: still present — [editor.py:424-427](../../yate/editor_view/editor.py) and [editor.py:571-590](../../yate/editor_view/editor.py) each call it once.*

  *✅ Fixed (2026-09-24) — [editor.py](../../yate/editor_view/editor.py) `render_line` queries `line_diags` once within the row and forwards it to the gutter and `_diagnostic_underlines` (single-row render 2→1 calls, landed per the degraded-strategy policy — the widget layer has no per-frame hook); guard `test_render_line_queries_diagnostics_once_per_row`.*



- [x] **`_welcome_lines()` rebuilt on every render** — `editor_view/editor.py:506`

  The content only changes when the keymap changes, so it should be cached.

  *Re-review: still present — [editor.py:495-510](../../yate/editor_view/editor.py) with no caching.*

  *✅ Fixed (2026-09-24) — [editor.py](../../yate/editor_view/editor.py) `_welcome_lines` changed to an instance method cached by `(theme.name, vim_keys)` (the cache key adds a theme dimension over the original policy, to prevent returning stale colors after a theme switch); guard `test_welcome_rows_cached_per_theme_and_keymap`.*



- [x] **Stale highlight keys not cleared after discard** — `editor_view/editor.py:365`

  Causes a forced 80ms debounce delay even with no pending edits.

  *Re-review: still present — [editor.py:346-357](../../yate/editor_view/editor.py) the discard path only clears the scheduled key, not `_hl_tokens/_hl_doc/_hl_version/_hl_filetype`.*

  *✅ Fixed (2026-09-24) — [editor.py](../../yate/editor_view/editor.py) after `refresh()` in the discard branch, appended `_schedule_highlight(0.0)` to reschedule immediately and skip the redundant debounce window (the flash-prevention design of keeping old `_hl_tokens` for coloring is retained, cache not cleared); guard `test_discarded_highlight_pass_reschedules_immediately` (no waiting on 0.08s).*



- [x] **`_cursor_anchor()` called 3+ times per rendered row** — `editor_view/editor.py:131`

  Each call re-traverses the pane tree to evaluate `is_active_view`.

  **Suggestion:** Compute once and pass it down.

  *Re-review: still present — [editor.py:151-158](../../yate/editor_view/editor.py) multiple call sites in the render path each call it.*

  *✅ Fixed (2026-09-24) — [editor.py](../../yate/editor_view/editor.py) `render_line` computes cursor/anchor once within the row and forwards `_selection` and `_row_style_ranges` (per-row 3→1 calls, same pattern as S12); guard `test_render_line_computes_cursor_anchor_once_per_row`.*



- [x] **Dead conditional branch** — `editor_view/terminal.py:251`

  `cell.char if cell.char != ' ' else ' '` — both branches are identical, a refactor remnant.

  *Re-review: still present — [terminal.py:280](../../yate/editor_view/terminal.py) the identity branch remains unchanged.*

  *✅ Fixed (2026-09-24) — [terminal.py](../../yate/editor_view/terminal.py) simplified to `cell.char`, removing the identity branch; terminal-render tests all green.*



- [x] **Redundant scroll restoration** — `editor_view/panes.py:415`

  `reconcile` restores scroll for the active leaf, but `apply_doc` (the caller) already does.

  *Re-review: still present — [panes.py:474-483](../../yate/editor_view/panes.py).*

  *✅ Fixed (2026-09-24; gap and secondary race completed 2026-09-25) — [panes.py](../../yate/editor_view/panes.py) the reconcile restore loop skips the focus leaf (split/close/only callers all subsequently restore the active leaf via `apply_doc`, so this is the only duplicate); guard `test_split_close_restores_scroll_for_focus_and_inactive_leaves`; the mount-time gap found by the guard (scroll restored to origin by Textual's clamping before first layout) is fixed: added `PaneHost.restore_scroll` that retries until the target lands, and both reconcile and `apply_doc` route through it; a secondary race caught by the full validation that day (view measured but deferred `_scroll_to` not yet landed while `capture_active` wrote back a placeholder 0) is fixed by `PaneManager.pending_restores` registering in-flight leaves; the guard was upgraded to directly assert `scroll_offset.y == saved` after close, run 3× with no jitter.*



- [x] **`id(document)` as a dict key is risky** — `editor_view/panes.py:32`

  If the document is GC'd and the address reused, a stale state would be retrieved.

  **Fixed (verified 2026-09-23):** [session.py:250-254](../../yate/session.py) now uses the stable `Document.uid` as the view-state dict key.

  *Link calibration (checked during doc consolidation): originally pointed to `yate/editor_view/pane_types.py`, which was later deleted and merged into `yate/session.py` (`ViewState` and the pane-tree operations moved together), so it is now changed to `session.py`.*



- [x] **`_FakePtyImpl.instances` is class-level mutable state** — `tests/test_terminal.py`

  May leak between tests.

  **Suggestion:** Use a fixture-scoped list or `monkeypatch.setattr`.

  **Fixed (verified 2026-09-23):** [test_terminal.py:268-311](../../tests/test_terminal.py) the fixture now resets `instances` before each test and monkeypatches the PTY implementation, eliminating the leak path.



- [x] **Test spawns a 30-second sleep subprocess** — `tests/test_lsp.py`

  Risk of orphan processes if cleanup fails.

  **Suggestion:** Use a shorter sleep or a self-terminating script.

  *Re-review: still present — [test_lsp.py:847](../../tests/test_lsp.py) still `time.sleep(30)`.*

  *✅ Fixed (2026-09-24) — [test_lsp.py](../../tests/test_lsp.py) changed to `time.sleep(2)` self-terminating script, narrowed the STARTING wait cap to 1.5s, `wait_for(proc.wait(), 4.0)`; the exposure window on cleanup failure shrank from 30s to ~2s (target case measured 0.23s).*



- [x] **Hardcoded version `"0.2.4"`** — `tests/test_theme_palettes.py`

  Must be manually updated on every release.

  **Suggestion:** Add a semver-parsable assertion, or cross-reference the release tool.

  *Re-review: still present — [test_theme_palettes.py:271](../../tests/test_theme_palettes.py) still `assert yate.__version__ == "0.2.4"`.*

  *✅ Fixed (2026-09-24) — [test_theme_palettes.py](../../tests/test_theme_palettes.py) changed to `re.fullmatch(r"\d+\.\d+\.\d+", yate.__version__)` + non-empty check, decoupling from releases; `test_pyproject_keeps_the_single_dynamic_version_source` retained.*



- [x] **`generate()` uses `date.today()` making output non-reproducible** — `tools/changelog/cli.py`

  **Suggestion:** Accept an optional `date` argument.

  *Re-review: still present — [cli.py:92](../../tools/changelog/cli.py) still `datetime.date.today()`, CLI has no `--date`.*

  *✅ Fixed (2026-09-24) — [cli.py](../../tools/changelog/cli.py) `generate(..., date: Optional[str] = None)` + CLI `--date YYYY-MM-DD`, falls back to `today()` when not given (behavior unchanged); guards `test_generate_date_option_stamps_generated_notes` / `test_generate_cli_date_flag_is_honored`.*



- [x] **`--limit` flag has no test** — `tests/test_changelog_tool.py`

  *Re-review: still present — CLI already has `--limit` ([cli.py:251](../../tools/changelog/cli.py)), but the test file has no corresponding case.*

  *✅ Fixed (2026-09-24) — guards `test_generate_limit_1_keeps_only_the_newest_commit` (asserts both `read_commits` calls forward limit=1), `test_generate_limit_zero_and_negative_forwarded_verbatim` (empirically pinned: `limit=0` → empty entry doc, `limit=-1` → all entries, git log -n semantics).*



- [x] **Case-insensitive matching mechanism undocumented** — `tests/test_workspace_filter.py`

  **Fixed (verified 2026-09-23):** [test_workspace_filter.py:160-164](../../tests/test_workspace_filter.py) already has a dedicated case `test_matching_is_case_insensitive` pinning this behavior.



- [x] **`position` variable name used for two different concepts** — `tools/changelog/segments.py`

  **Suggestion:** Rename the loop variable to `seg_index`.

  *Re-review: still present — [segments.py:102](../../tools/changelog/segments.py) (segment index) and [segments.py:122](../../tools/changelog/segments.py) (commit position) share the name.*

  *✅ Fixed (2026-09-24) — [segments.py](../../tools/changelog/segments.py) loop variable renamed to `seg_index` (L102-114), commit topology position `position` retained; pure rename, zero behavior change, all 53 changelog cases green.*



- [x] **subject field may contain an embedded field separator** — `tools/changelog/gitdata.py`

  A theoretical issue, extremely unlikely in practice.

  *Re-review: still present (theoretical) — body is preserved via `maxsplit` keeping stray separators, the subject field itself is unprotected.*

  *✅ Fixed (2026-09-25, P2 wave one SP4): pinned per implementation — added a one-line comment at `maxsplit=4` explaining the boundary (a `\x1f` embedded in subject is truncated into body), plus a pinning case `test_parse_log_output_subject_with_stray_separator_truncates_into_body`; zero parsing-logic change.*



- [x] **`files_dirty` path parsing may mishandle leading whitespace** — `tools/release/cli.py`

  *Re-review: still present — [cli.py:63-75](../../tools/release/cli.py) parsing logic unchanged.*

  *✅ Fixed (2026-09-24) — [cli.py](../../tools/release/cli.py) `files_dirty` changed to `git status --porcelain -z` NUL-delimited parsing (paths verbatim, R/C records consume the second NUL field, empirically the new path comes first), return signature unchanged; guards `test_files_dirty_returns_verbatim_paths_from_a_real_repo` / `test_files_dirty_consumes_z_rename_records_and_keeps_quotes`.*



- [x] **Tests deeply access private highlight attributes** — `tests/test_app_textual.py`

  Tightly coupled to the implementation, brittle under refactor.

  **Suggestion:** Expose a narrow interface (e.g., `HighlightProbe` protocol).

  *Re-review: still present — [test_app_textual.py:204-314](../../tests/test_app_textual.py) still directly asserts private attributes like `_hl_tokens`.*

  *✅ Fixed (2026-09-24) — [editor.py](../../yate/editor_view/editor.py) added public `highlight_probe()` (`HighlightProbe` frozen dataclass read-only snapshot, containing tokens/doc/version/filetype/scheduled_key/timer) and public `tokens_for(row)`; [test_app_textual.py](../../tests/test_app_textual.py) all 30 private-access sites migrated to the probe, the `cast(Any, editor)` removed (no Protocol, compliant with R2).*



- [x] **`_FakeApp` does not implement all app hooks** — `tests/test_editor_core.py`

  Calling an unimplemented keymap action method raises `AttributeError`.

  *Re-review: still present — [test_editor_core.py:394-406](../../tests/test_editor_core.py) still a minimal stand-in (with a docstring noting the boundary).*

  *✅ Fixed (2026-09-24) — [test_editor_core.py](../../tests/test_editor_core.py) `_FakeApp` gained `__getattr__` (returns a call-logging no-op for non-underscore names, raises AttributeError for `_`/dunder to prevent recursion), docstring notes "new actions default to no-op"; guards: unimplemented hook is callable and recorded, `_private` still raises AttributeError.*



---



### 🟢 Nice-to-have (polish) → Plan: [P2](../documents/code-review-fix-plans/code-review-fix-nice-to-have-plan-c.md)



- [x] **Save always uses LF, ignoring original/platform line endings** — `editor_core/document.py:97`

  *Re-review: still present — [document.py:50-53](../../yate/editor_core/document.py) normalizes to LF on open, writes LF on save.*

  *✅ Fixed (2026-09-25, P2 wave one SP1): Document records the dominant EOL on open (crlf/lf/cr, ties favor CRLF) and writes it back on save; new files always use LF. Guards: `test_save_round_trips_a_crlf_file_with_crlf_endings` and two others; behavior change pending manual confirmation by the user on a real CRLF file.*



- [x] **Config-mode tokenizer may produce overlapping tokens** — `editor_syntax/regex_backend.py:636`

  *Re-review: still present — `_tokenize_config_line` emits each `finditer` independently, so numbers/boolean words inside strings get double-colored.*

  *✅ Fixed (2026-09-25, P2 wave one SP2): `_CONFIG_TOKEN_RE` single alternation scan (string|number|bool, mutually exclusive first chars), consuming scan is naturally non-overlapping; numbers/boolean words inside key names no longer double-colored. Guards: `test_config_number_inside_string_is_not_double_colored` and two others.*



- [x] **Shared library missing symbol gives context-free error** — `editor_syntax/ts_backend/languages.py:172`

  *Re-review: still present (partially improved) — missing dependency already has a clear message ([languages.py:218-221](../../yate/editor_syntax/ts_backend/languages.py)), but for a missing symbol `getattr(dll, symbol)` still raises a bare `AttributeError`.*

  *✅ Fixed (2026-09-25, P2 wave one SP2): `getattr` wrapped in `try/except AttributeError`, `raise RuntimeError` (including library path and symbol name) `from exc`; `_FAILED` cache semantics unchanged. Guard: `test_missing_symbol_error_includes_library_path_and_symbol`.*



- [x] **`_to_char` mid-character byte-offset boundary case lacks a comment** — `editor_syntax/ts_backend/backend.py:115`

  *✅ Added (2026-09-25, P2 wave one SP2): `_to_char` gained a docstring — a multi-byte mid offset discards the incomplete trailing char via `errors="ignore"`, mapping to the first column of the cut char (comment only, verified word-by-word against the measured behavior of existing cases).*



- [x] **Outdent removes `tab_width` spaces instead of returning to the previous tab stop** — `editor_core/buffer.py:277`

  *Re-review: largely still present — [buffer.py:510-525](../../yate/editor_core/buffer.py) already supports full-Tab stripping, but space indentation is still removed by `tab_width` rather than aligned to the previous stop.*

  *✅ Fixed (2026-09-25, P2 wave one SP1): space indentation changed to `rrem = removed % tab_width` to align to the previous stop (3 spaces→0, 8 spaces→4); full-Tab stripping unchanged. Two guards. Side effect (consistent with the policy intent): 1~3 spaces changed from no-op to zeroing.*



- [x] **`replace_current` can be simplified using `replace_range`** — `editor_core/search.py:126`

  *Re-review: still present — [search.py:102](../../yate/editor_core/search.py) independent implementation retained.*

  *✅ Fixed (2026-09-25, P2 wave one SP1): `replace_current` now calls `buffer.replace_range`, duplicate implementation removed; single-step undo contract guarded. Semantic calibration: replacing with an empty string changed from a silent no-op to deleting the match (aligned with `replace_all`; `replace_current` has no product callers, so the difference is unreachable).*



- [x] **`_soft_reset` (ESC c) does not exit the alternate screen** — `editor_term/emulator.py:250`

  *Re-review: still present — [emulator.py:387-397](../../yate/editor_term/emulator.py) does not switch back to the main screen.*

  *✅ Fixed (2026-09-25, P2 wave one SP3): `_soft_reset` entry calls `_set_alt_screen(False, save_cursor=False)` to return to the main screen (the nominated `_exit_alt_screen` does not exist, so the pre-authorized equivalent reset path was used). Guard: `test_soft_reset_in_alternate_screen_returns_to_primary`.*



- [ ] **ctrl+digit bindings use the kitty protocol, unsupported by most terminals** — `keymaps/base.py:105`

  *Re-review: still present — [base.py:118-121](../../yate/keymaps/base.py) still encoded as CSI-u.*

  *⏸ Deferred (2026-09-25, P2 decision gate G1): keep the kitty status quo, note "to be fully fixed once KeyBinding is reworked under the WT refactor"; to be handled together with the `FOCUS_EDITOR_KEY` single-point constant landed by N19 at that time.*

  *✅ Closed (supplementary note 2026-10-05, closure basis see [`.trae/documents/keybinding-fix-wt-plans/overview.md`](../documents/keybinding-fix-wt-plans/overview.md)): after keybinding-fix-wt Phase B enabled win32-input-mode (CSI ?9001h), `ctrl+1` became physically reachable under Windows Terminal (empirically verified frame `[49;2;0;1;40;1_`, 12/12 PASS in the PB6 real-machine harness), the application-layer assertion is in place in `tests/test_dispatch_guards.py`; residual limits in conhost / VS Code are documented in PB4's bilingual manual and folded into [`.trae/reviews/README.md`](README.md) quick-view #10's three-terminal manual matrix (PB5). The legacy path still retains kitty encoding, so this item is closed as "main path fixed, legacy limits documented".*



- [x] **`cycle_tab` allows a no-op cycle** — `app.py:453`

  *Re-review: still present — [editor.py:476-484](../../yate/editor.py) only shows a hint when there is a single tab.*

  *✅ Fixed (2026-09-25, P2 wave two SP6): `cycle_tab` entry checks `len(session.docs) <= 1` and silently returns (the `session.cycle` None return is the only such case, rewrite equivalent); multi-tab cycling unchanged. Guard: `test_cycle_tab_with_single_tab_is_silent_noop` (the original "assert hint shown" case rewritten to the new behavior).*



- [x] **The smoke test tool itself has no tests** — `tools/smoke_test/`

  *Re-review: still present — no self-test for the smoke tool under `tests/`.*

  *✅ Fixed (2026-09-25, P2 wave one SP4): added [test_smoke_tool.py](../../tests/test_smoke_tool.py) with 14 cases — `select_scenarios` 5, `Reporter` 4, `extract_svg_rows` 4, scenario timeout 1 (harness end-to-end per contract not tested).*



- [x] **SVG extraction regex is fragile, dependent on the Textual version** — `tools/smoke_test/testsuite.py`

  *Re-review: still present — extraction still based on SVG text parsing ([harness.py:130](../../tools/smoke_test/harness.py) `extract_svg_rows`).*

  *✅ Fixed (2026-09-25, P2 wave one SP4): regex tightened to the Textual 8.2.8 measured format with a version comment; added `SvgDriftError` — raises with an SVG header snippet when the count of `<text` occurrences does not match the match count; equivalence of old vs new regex was verified before tightening (consistent extraction result on a real 17k-char SVG). Four guards.*



- [x] **Single scenario execution has no timeout** — `tools/smoke_test/testsuite.py`

  *Re-review: still present — assertion polling has a 5s timeout (`wait_until`), but the scenario as a whole has no timeout protection.*

  *✅ Fixed (2026-09-25, P2 wave one SP4): `RunOptions.timeout` (default 60s) + CLI `--timeout`; scenario wrapped in `asyncio.wait_for`, timeout recorded as error and continues with subsequent scenarios; under `--repeat`, `_worse()` ensures error results are not overwritten by good ones. Guard: `test_run_scenarios_timeout_fails_scenario_and_continues`; `--timeout 0.001` end-to-end measured exit 1.*



- [x] **`check_commit_pushed` only supports `gitee.com`** — `tools/changelog/gitee.py`

  *Re-review: still present — [gitee.py:61-85](../../tools/changelog/gitee.py) other hosts return `None`.*

  *✅ Fixed (2026-09-25, P2 wave one SP4): dispatch by host (gitee OpenAPI v5 / github REST / others None); added `check_supported`, caller `cli.py` prints `cannot verify pushes ... skipping gate` and skips for unsupported hosts (no longer silently passing through). Six guards (monkeypatch, zero network).*



- [x] **`strip_unreleased` edge case (only an Unreleased section) untested** — `tools/changelog/render.py`

  *Re-review: still present — no direct `strip_unreleased` case in the test file.*

  *✅ Fixed (2026-09-25, P2 wave one SP4): three edge cases (only an Unreleased section → only the header remains; empty Unreleased section → title and its blank line removed; Unreleased at the end → whole section discarded).*



- [x] **Docs mention e2e git tests but they do not actually exist** — `tests/test_changelog_tool.py`

  **Fixed (verified 2026-09-23):** [test_changelog_tool.py:689](../../tests/test_changelog_tool.py) already has a "real git end-to-end" test section (a real temp git repo, skipped when no git environment).*
