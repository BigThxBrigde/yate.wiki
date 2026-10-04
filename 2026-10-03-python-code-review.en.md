# Full Python Code Review (python-code-review skill) — 2026-10-03



- **Review target**: Full-repo Python code on master `2c124a7` (`yate/` 113 files, `tools/` 44 files, `tests/` 57 files, `pack/` 2 specs).

- **Review method**: Following the six-dimension framework in `.trae/skills/python-code-review/SKILL.md` (correctness / security / performance / Pythonic / maintainability / error handling), 7 read-only review sub-agents executed in parallel across non-overlapping module splits (A core L4/L1, B scheduling L3, C editor_view, D editor_core+lsp+syntax, E editor_term+keyproto+sprites, F tools, G services+keymaps+extensions+pack, H1/H2 tests first/second half); the main agent consolidated and verified each item before disposition.

- **Baseline gate** (measured in worktree `fix/python-code-review`): `python -m pyright yate/ tests/ tools/` → 0 errors, 0 warnings; `python -m pytest tests/ -q` → all pass.

- **Overall conclusion**: `MINOR ISSUES` — 0 CRITICAL / 15 WARNING / 68 SUGGESTION, 83 items total (numbered R-01…R-83). Architecture-constraint special verification all passed (no cross-layer imports, no Protocol/TYPE_CHECKING, no class-level scrollbar patch, all logging uses lazy `%` placeholders, no `self.log`/`self.app.log`).

- **Disposition**: Fix plan in [`../documents/python-code-review-fixes-plan.md`](../documents/python-code-review-fixes-plan.md) (2026-10-03 user instruction: attempt to fix all registered items; only keep a record for those verified as truly unfixable).



---



## A. Core Modules (app / cli / config / logs / session / dist_meta)



**R-01 [WARNING] `yate/dist_meta.py:36-38` — `requirement_groups()` does not handle `PackageNotFoundError`**

Problem: The docstring promises to return `{}` when the distribution is missing, but `importlib.metadata.requires()` raises `PackageNotFoundError` when the distribution is not installed (only "installed but no dependencies" returns `None`). Running `python -m yate` directly from the source tree (without pip install) makes `yate --diag`'s call at `diagnostics.py:432` crash unprotected; all other metadata queries in the same file are guarded by try/except, only this one was missed.

Fix: Wrap the `requires()` call with `except PackageNotFoundError: return {}`, and correct the docstring wording accordingly.



**R-02 [SUGGESTION] `yate/config.py:299-411` — `_extract_extensions` and `_extract_theme_dirs` are nearly verbatim duplicates**

Problem: The two ~45-line functions differ only in option name and error text; a third copy will appear when a similar option is added later.

Fix: Extract a shared `_extract_path_list(...)` helper; the two wrappers keep only the option name and error prefix.



**R-03 [SUGGESTION] `yate/config.py:268-291` — Assignments from a failed rc file "already executed before the error" still take effect, semantics undocumented**

Problem: All rc files share one namespace; scalar options are extracted after all have run; if a file does `tab_width = 2` then a later line throws, that value has already taken effect — this "half-applied" state contradicts the intuition of "problems are collected".

Fix: Document this semantics explicitly in the `load_config` docstring (choose the lightweight approach; do not change the execution model).



**R-04 [SUGGESTION] `yate/cli.py:175-187` — `--2way` / `--3way` are silently ignored when `--diff` is missing**

Problem: All other diff-combination rules go through `parser.error`, but this combination neither errors nor takes effect.

Fix: `if (args.two_way or args.three_way) and not args.diff_files: parser.error(...)`.



**R-05 [SUGGESTION] `yate/cli.py:331` — logger is constructed inside `main()`, deviating from the module-level `log` convention**

Problem: The whole repo uses module-level `log = tracing.get_logger(__name__)`, but cli.py takes `"cli"` inside a function; `yate.logs` is a stdlib-only leaf with no need to defer.

Fix: Import at the top of the module and create a module-level `log = tracing.get_logger(__name__)`.



**R-06 [SUGGESTION] `yate/logs.py:243-262` — `_SessionFileHandler.emit` only forgives `OSError`**

Problem: Writing to an already-closed stream during interpreter shutdown raises `ValueError`, which escapes up the logging stack, violating "logging must never break yate".

Fix: `except (OSError, ValueError)` (consistent with the defense in `install()`).



**R-07 [SUGGESTION] `yate/session.py:87-89,202` — `is_open()`/`retarget()` repeat `path.resolve()` over all documents every call**

Problem: Each file open triggers a full resolve (including syscalls); the repeated computation can be cached.

Fix: Cache `resolved_path` when a `Document` opens; use the cached value for comparisons.



**R-08 [SUGGESTION] `yate/session.py:327-337` — `remove_node` silently degrades on malformed input**

Problem: ① `zip(children, sizes)` silently truncates when lengths mismatch; ② when target is not in the tree, a unique child may still be promoted, changing the tree shape.

Fix: Use a found flag to distinguish "not removed" from "actually removed", and only do the single-child promotion after a real removal.



## B. Scheduling Layer (editor / actions / commands / flows)



**R-09 [WARNING] `yate/prompt_completion.py:109-128` + `yate/document_flows.py:363-366` — completion candidates and actually-opened path use inconsistent base directories**

Problem: `_path_matches` resolves relative paths to the workspace root, but `_submit_open` / `commands._edit` pass the raw relative path to `session.open` (which resolves against process cwd; the repo does no chdir). When cwd ≠ root, a submitted completion hits the "does not exist → create phantom buffer" branch.

Fix: At `_submit_open` (the `_open_document` entry), uniformly resolve relative paths against the workspace root before `open_path_later`, consistent with the completion logic.



**R-10 [WARNING] `yate/commands.py:142-147` — `:e` / `:diff` / open prompt do not expand `~`, inconsistent with `:sp`**

Problem: `window_flows.split_with_path` uses `Path(text).expanduser()`, but other paths do not expand it; on Windows a literal `~` is treated as a directory name and produces a phantom buffer; the completion candidate (`prompt_completion.py:115`) does expanduser, but after acceptance it cannot open — further amplifying the inconsistency.

Fix: `_edit`, `_submit_open`, `_diff` all uniformly `expanduser()` (converge to a single `expanduser()` at the `_open_document` entry).



**R-11 [SUGGESTION] `yate/commands.py:89-90` — `_saveas` strips quotes from un-stripped arguments**

Problem: `_strip_quotes(args)` is missing a `.strip()` (compared to `_edit`); a call with leading/trailing whitespace keeps literal quotes and produces a filename containing quotes.

Fix: Align with `_edit`: `_strip_quotes(args.strip())`.



**R-12 [SUGGESTION] `yate/completion.py:177-179/317-321/348-350` — identifier prefix back-scan logic is duplicated in three places**

Fix: Extract a module-level `_identifier_prefix(line, col)`, called from the three sites.



**R-13 [SUGGESTION] `yate/completion.py:141-147` — manual completion request does not cancel the already-armed debounce timer**

Problem: `request()` only sets `self._timer = None` without `cancel()`, causing a redundant re-query after 0.12s.

Fix: At the top of `request()`, mimic `schedule()` and first `timer.cancel()`.



**R-14 [SUGGESTION] `yate/document_flows.py:180-186/198-204` — the five trailing cleanup lines of open_path and open_path_async are duplicated**

Fix: Extract `_after_open(path)` for reuse.



**R-15 [SUGGESTION] `yate/document_flows.py:97` — always-true dead branch**

Problem: `str(path.parent)` is never empty, so the `Path.cwd()` branch is unreachable.

Fix: Simplify to `set_root(path.parent)`.



**R-16 [SUGGESTION] `yate/shell_flows.py:136-144` — `_font_async` has no exception fallback, message line stuck on "checking…"**

Fix: Wrap `asyncio.to_thread` in `try/except Exception`, and report failure via `_message(..., "error")` (noqa: BLE001 + reason).



**R-17 [SUGGESTION] `yate/diagnostics.py:136-137` — `except Exception: pass` with no logging**

Fix: Add `log.debug(..., exc_info=True)`, and add `log = tracing.get_logger(__name__)` at module level.



**R-18 [SUGGESTION] `yate/window_flows.py:105-113` — split succeeds but leaves a duplicate pane when the file cannot be opened**

Fix: Have `open_path_async` return success/failure, and roll back with `close_active()` on failure.



## C. editor_view Component Layer



**R-19 [WARNING] `yate/editor_view/editor.py:302-311` — `on_key` unconditionally swallows keys (initial judgment conflicts with R10, pending verification)**

Problem (sub-agent's original judgment): The `dispatch_key` contract returns bool, but `on_key` unconditionally `event.stop()` + `prevent_default()`.

**Main-agent verification**: Architecture rule R10 explicitly requires "after handling, `event.stop()`/`prevent_default()`; unconsumed keys must not bubble up to the shell for a second dispatch" — the current implementation is exactly the realization of R10, and the sub-agent's criterion ("unconditional swallowing IS a violation") is the opposite of this repo's architecture rule. **Disposition: keep as-is per R10, registered as "not fixed per rule".**



**R-20 [WARNING] `yate/editor_view/palette.py:307-316` — pressing Down/ctrl+n immediately executes the item when there is only one result**

Problem: The "unique match immediately selected" branch sits inside the elif covering `("down","ctrl+n","tab")`, so the user merely moving the cursor triggers an open/execute side effect.

Fix: Split the branch; only `tab` with `len(self._filtered) == 1` calls `_choose()`.



**R-21 [SUGGESTION] `yate/editor_view/editor.py:881-890` — render hot path scans all of `search.matches` per line**

Fix: When search state is set, bucket by line into `dict[int, list[Match]]`, and `_row_style_ranges` looks up the bucket directly.



**R-22 [SUGGESTION] `yate/editor_view/editor.py:438-441` — the "no line change" early-return branch does not update `_hl_version`, so every render repeats a full-document diff**

Fix: Before returning in that branch, also set `self._hl_version = buf.content_version`.



**R-23 [SUGGESTION] `yate/editor_view/terminal.py:537-538` — `contextlib.suppress(Exception)` silently swallows header-update exceptions**

Fix: Narrow the scope or add `log.debug`.



**R-24 [SUGGESTION] `yate/editor_view/diffview.py:1030-1035` — docstring contradicts the actual latch reset point**

Fix: Point to `_pane_changed` / `_apply_copy` / `action_undo_pane` instead.



**R-25 [SUGGESTION] `yate/editor_view/diffview.py:263/608` — `DiffPane.read_only` is write-only, never read**

Fix: Remove the attribute, or have the guard use it to keep a single source of truth.



**R-26 [SUGGESTION] `editor.py:282-289` / `explorer.py:266-273` / `diffview.py:295-303` — scrollbar theme color block duplicated verbatim in three places**

Fix: Add an `apply_scrollbar_theme(widget)` helper in scrollbars.py, called on a single line from the three sites.



**R-27 [SUGGESTION] `yate/editor_view/chrome.py:186-191` — a single over-wide crumb is not truncated, overflowing the whole line**

Fix: Also truncate the first crumb according to the remaining budget.



**R-28 [SUGGESTION] `yate/editor_view/completion.py:349-356` — every completion request does a full regex scan of all open buffers**

Fix: Build a word-set cache keyed by `(buffer, content_version)`, and prefix-filter on query.



**R-29 [SUGGESTION] `yate/editor_view/palette.py:340-343` — `_walk` hardcodes a fallback limit, drifting from `Workspace.walk_files` default**

Fix: Use `Workspace(root).walk_files()` default limit directly.



**R-30 [SUGGESTION] `yate/editor_view/manual.py:96-105/117-122` — relies on Textual private attributes `_content`/`_segments` with no version-boundary comment**

Fix: Add a comment pinning the Textual 8.2.8 contract (do not reference third-party docs).



**R-31 [SUGGESTION] 8 components — theme subscription boilerplate duplicated verbatim**

Problem: `_theme_unsubscribe` + on_mount subscription + on_unmount idempotent unsubscribe, 10 lines of boilerplate × 8.

Fix: Provide a module-level `theme` helper (keeping the unsubscribe semantics unchanged), and replace per component.



## D. L0 Leaf Packages: editor_core / editor_lsp / editor_syntax



**R-32 [WARNING] `yate/editor_lsp/manager.py:637-640` — malformed diagnostics notification kills the entire LSP connection**

Problem: `int(start.get("line", 0))` raises TypeError/ValueError when the value is `None`/non-numeric; `_read_loop`'s fallback `_fail_pending` → client permanently FAILED. All other fields have isinstance defenses; only the numeric conversion was missed.

Fix: Validate the type per item, or `except (TypeError, ValueError): continue` (with `log.debug` attached).



**R-33 [WARNING] `yate/editor_core/buffer.py:737-744` — line-level paste below inserts the register above the current line when on the last line**

Problem: `set_cursor((r+1, 0))` is clamped back to r, then the current line is split at (r,0) — the pasted line lands above the current line, and the cursor lands wrong, inconsistent with vim `p` semantics (existing tests do not cover this scenario).

Fix: When pasting below the last line, append `\n` + text from the end of the current line; add a regression case.



**R-34 [WARNING] `yate/editor_lsp/manager.py:451` (also 519-524, 637-640) — LSP character offset used as code points, no UTF-16 conversion**

Problem: The LSP spec's position.character is a UTF-16 code unit; for non-BMP characters (emoji, CJK extension ranges) the inline completion replacement range and diagnostic underline are both misaligned.

Fix: Add `_to_utf16`/`_from_utf16` helpers (BMP-only fast path skips conversion), converting on send/receive; add a non-BMP regression case.



**R-35 [SUGGESTION] `yate/editor_lsp/protocol.py:112-124` — header reading has no upper limit, a malformed server can occupy memory indefinitely**

Fix: If accumulation exceeds 64 KiB, raise `LspProtocolError("oversized headers")`.



**R-36 [SUGGESTION] `yate/editor_lsp/manager.py:459` — `except` swallows `asyncio.CancelledError`, breaking cancellation semantics**

Fix: Re-raise `CancelledError` separately.



**R-37 [SUGGESTION] `yate/editor_core/buffer.py:702-703` — `join_lines` has an unreachable ternary branch**

Fix: `joined = cur + " " + nxt.lstrip(" \t")`.



**R-38 [SUGGESTION] `yate/editor_syntax/ts_backend/languages.py:166-167` — the same degradation message is logged once as warning and once as debug**

Fix: Remove the duplicate `log.debug`, and unify on `_warn_degraded_once`.



## E. L0 Leaf Packages: editor_term / keyproto / editor_sprites



**R-39 [WARNING] `yate/editor_term/emulator.py:293` — multi-byte UTF-8 sequences split across read blocks are corrupted**

Problem: `feed` independently `decode("utf-8", errors="replace")` each time; a block boundary cutting a CJK/emoji character → U+FFFD mojibake and wrong width.

Fix: In `TerminalEmulator.__init__`, hold `codecs.getincrementaldecoder("utf-8")("replace")`, and decode incrementally in `feed`.



**R-40 [WARNING] `yate/editor_term/emulator.py:354-361` — ESC inside OSC swallows the next character; CSI state treats `\x1b` as an ordinary parameter**

Problem: The `_osc_via_st` branch returns early when not `\`, discarding the ch that should have been dispatched; the `_CSI` branch appends 0x1B into the parameters. On malformed streams this silently misdraws.

Fix: In `_osc_via_st`, when not `\`, fall through to the normal escape dispatch chain to re-dispatch ch; in `_CSI` state treat `\x1b` as a terminator transitioning to `_ESCAPE`.



**R-41 [SUGGESTION] `yate/editor_term/emulator.py:216-218` — `_csi`/`_osc` buffers have no upper limit**

Fix: Set a limit (e.g. OSC 1 MiB, CSI 64 bytes); on overflow drop the buffer and return to `_GROUND`.



**R-42 [SUGGESTION] `emulator.py:109-117` and `yate/keyproto/legacy.py:38-49` — two modifier-key escape tables have drifted**

Problem: Emulator's `_MOD_ARROWS` lacks ctrl+shift arrows etc. (legacy `_MOD_SPECIAL` has them), so the corresponding keys are silently dropped in the integrated terminal.

Fix: Reuse `keyproto.legacy.textual_key_to_raw` on the emulator's input path (same L0; docstring states it was moved in to be shared), or fill in the gaps + add a cross-consistency test.



**R-43 [SUGGESTION] `yate/editor_term/pty_proc.py:268` — on Unix spawn, a failed initial resize at the end orphans the already-started child process**

Fix: Inside spawn, `try: resize except OSError: pass` (best-effort; the ConPTY side is already symmetric).



**R-44 [SUGGESTION] `yate/editor_term/shells.py:35` — on Windows, `shlex.split(posix=False)` keeps quote characters**

Problem: `"C:\...\bash.exe" -l` is split into quote-bearing fragments, and Popen is bound to fail.

Fix: Clean quotes from the posix=False result, or uniformly rebuild with posix=True on Windows.



**R-45 [SUGGESTION] `yate/keyproto/frames.py:143-146` — `_pending` is unbounded under pathological pastes**

Fix: Set a limit (64 bytes); on overflow hand it to the legacy parser as residual.



**R-46 [SUGGESTION] `yate/editor_term/emulator.py:827` — `view_lines` concatenates and copies the entire scrollback every frame**

Fix: Use index addressing to avoid concatenating the whole table (whether the line copy can be removed needs confirmation that callers are read-only first).



## F. tools/



**R-47 [WARNING] `tools/smoke_test/harness.py:377-378` — invariant cursor-column check may IndexError and crash the whole harness**

Problem: The column check unconditionally indexes `buf.lines[row]`, called outside the `_run_one` try; when a crashing scenario has the cursor out of bounds, the whole suite terminates with a traceback — exactly the case where the invariant should "record failure rather than crash".

Fix: Guard before indexing: `in_lines = 0 <= row < len(buf.lines)`.



**R-48 [WARNING] `tools/smoke_test/cli.py:105-114` — `--json` report does not do JSON-serializable cleaning**

Problem: Stray `Path` values cause a TypeError at report-writing time, discarding the entire run (the baselines path has `_jsonable` cleaning, this path does not).

Fix: Reuse `baselines._jsonable` (promote it to a public API).



**R-49 [SUGGESTION] `tools/smoke_test/harness.py:427-431` — `except BaseException` swallows KeyboardInterrupt, Ctrl+C cannot abort the suite**

Fix: First `except (KeyboardInterrupt, SystemExit): raise`.



**R-50 [SUGGESTION] `tools/changelog/translations.py:36-44` — a non-dict override-table entry raises a bare AttributeError, detail not validated as str**

Fix: `isinstance(payload, dict)` validation + warning, and validate detail as str.



**R-51 [SUGGESTION] `tools/changelog/translations.py:47-60` — `save_overrides` does not create the parent directory nor handle OSError**

Fix: `mkdir(parents=True, exist_ok=True)` + clean OSError returning 1.



**R-52 [SUGGESTION] `tools/changelog/gitdata.py:101-112` — `read_tags` spawns a separate git subprocess per tag**

Fix: One `for-each-ref --format="%(refname:short) %(objectname)" refs/tags/v*` batch parse.



**R-53 [SUGGESTION] `tools/changelog/gitee.py:115-130` — pushed_flags serially requests the remote API per commit, may block for minutes**

Fix: Add a commit-count cap or `concurrent.futures` with bounded concurrency for batch queries.



**R-54 [SUGGESTION] `tools/pack/wiki.py:244-252` — `run_git` has no timeout, a hanging git push blocks forever**

Fix: Add a timeout (e.g. 120s); on timeout, report to stderr and return 1 (align with `gitdata.run_git`).



**R-55 [SUGGESTION] `tools/pack/wiki.py:289-294` — the library function `load_manifest` does `sys.exit(1)`**

Fix: Raise `WikiError`, and let the `run()`/cli layer uniformly translate to an exit code (align with the `TranslateError` pattern).



**R-56 [SUGGESTION] repository root location logic duplicated in 6 places**

Problem: `Path(__file__).resolve().parents[2]` is scattered across 6 places under different function names.

Fix: A single `repo_root()` helper within tools/, imported by each package.



## G. services / keymaps / extensions / pack



**R-57 [WARNING] `yate/keymaps/vim.py:619` — linewise operation drops the motion count and `count_str` leaks into the next command**

Problem: `d2dd` only deletes 1 line; and `_clear_operator()` does not clear `count_str`, so the next independent command accidentally executes with count=2. The `;`/`,` no-last_find branch leaks the same way.

Fix: `n = (op_count or 1) * (typed_count or 1)` and reset `count_str`; the no-last_find branch clears the count. Add a regression case.



**R-58 [WARNING] `yate/extensions/python_lsp.py:71` — `shlex.split(posix=True)` eats backslashes on Windows, and the docstring example itself is broken**

Problem: The documented example `C:\tools\pyright-langserver.cmd` is parsed as `C:toolspyright-langserver.cmd`, so following the docs the LSP never starts.

Fix: `shlex.split(override, posix=os.name != "nt")`.



**R-59 [WARNING] `yate/services/workspace.py:371-376` — `is_text_file`'s UTF-8 boundary truncation causes misjudgment**

Problem: When the 2048-byte truncation lands in the middle of a multi-byte sequence, `UnicodeDecodeError` → a legitimate Chinese text file is judged binary and excluded by quick open.

Fix: Be tolerant at the tail (discard trailing bytes and retry) before checking `\x00`.



**R-60 [WARNING] `yate/keymaps/vim.py:219-224` — extension bindings with a custom category silently fail in vim mode**

Fix: Relax to dispatch on "non-builtin category"; add `log.debug` when there is no binding path.



**R-61 [WARNING] `yate/keymaps/vim.py:288-307` — the register-wait branch in visual mode sits after the v/V branch, so `"v` behaves wrong**

Problem: In VISUAL, `"v` is treated as mode-switching (clear selection back to NORMAL); the normal-mode order is correct.

Fix: Move the `pending_register == ""` branch before esc/v/V, aligning with `_handle_normal`. Add a regression case.



**R-62 [SUGGESTION] `yate/services/workspace.py:143-153/183-209/229-262` — each directory listing re-reads and re-parses ignore files; the sort key does repeated stat**

Fix: Cache directory-level ignore parsing by (path, mtime); after sorting, `enumerate` and reuse is_dir.



**R-63 [SUGGESTION] `yate/keymaps/base.py:104-106` — `<shift-up>` etc. silently drop shift for shift+special keys, inversely masking `<up>`**

Fix: For multi-character special keys, reject shift (consistent with ctrl handling) and raise ValueError.



**R-64 [SUGGESTION] `yate/services/extensions.py:482-490` — extensions with the same name but different paths overwrite each other in sys.modules, and a failed pop wrongly harms the former**

Fix: Mix a resolved-path hash into the module name.



**R-65 [SUGGESTION] `yate/extensions/csharp_highlight.py:27` — a bundled extension directly imports `LangSpec`, bypassing the documented `api.highlight.LangSpec` facade**

Fix: Obtain it through the API facade instead.



**R-66 [SUGGESTION] `pack/yate.spec` and `pack/yate-onefile.spec` — ~90 lines of build logic duplicated verbatim**

Fix: Extract `pack/_common.py`; the two specs keep only the Analysis/EXE/COLLECT differences.



## H. tests/



**R-67 [WARNING] `tests/test_app_textual.py:1899-1927` — `:set theme` test leaks the global active theme, and the restores at 382-385/4959-4963 happen after the assertion with no finally**

Fix: Wrap theme switching in try/finally (or an auto-restore fixture).



**R-68 [WARNING] `tests/test_app_textual.py:4248-4256` — `_wait_quit` uses a `suppress(Exception)` pump, so a crash-exit and a normal-exit are indistinguishable**

Fix: After pumping, `assert app._exception is None` (change the 4 copies the same way).



**R-69 [SUGGESTION] `wait_until` polling helper duplicated in 3 places (`test_app_textual.py:39` / `test_command_path_args.py:34` / `test_completion_popup.py:398`); `plain_text` is likewise duplicated**

Fix: Move to `tests/conftest.py` for sharing.



**R-70 [SUGGESTION] `ActionContext`/`KeyUi` construction boilerplate copied in 3 places (`test_action_table.py:129` / `test_clipboard.py:118` / `test_key_notation.py:22`)**

Fix: Provide factory functions/fixtures via conftest.



**R-71 [SUGGESTION] `YATE_PYTHON_LSP=off` process-level environment variable scattered across 3 modules set at import time**

Fix: Converge to `tests/conftest.py` for centralized setting with a comment (preserving process-level semantics).



**R-72 [SUGGESTION] `tests/test_app_textual.py:429/231` — debounce wait hardcodes sleep literals**

Fix: Reference the `RECOMPUTE_DEBOUNCE_SECONDS` constant, or switch to wait_until.



**R-73 [SUGGESTION] `tests/test_app_textual.py:2229-2329` — background thread uses a fixed real sleep of 1.5-2.0s, slowing the suite**

Fix: Replace with a `threading.Event` latch that releases immediately after the assertion.



**R-74 [SUGGESTION] `tests/test_lsp.py:306-308` — assertion is written inside the fake server's coroutine, so failures manifest as a timeout that loses information**

Fix: Move the check to the test side.



**R-75 [SUGGESTION] `tests/test_cli.py:283-288` — subprocess assertion failure output is discarded**

Fix: `capture_output=True` + print stderr on failure.



**R-76 [SUGGESTION] `tests/test_editor_core.py:410-417` — hand-written try/except flag counting instead of `pytest.raises`**

Fix: Switch to `pytest.raises(UnicodeEncodeError)`.



**R-77 [SUGGESTION] `tests/test_panes.py:27` — modifies `os.environ` at import time and never restores it (merge disposition with R-71)**



**R-78 [SUGGESTION] `tests/test_screensaver.py:342` — real-clock wait of 1.1s × 3 places (total ~3.3s)**

Fix: Inject a fake `IdleTracker(clock=fake)` for deterministic triggering (the same file already has a demonstration).



**R-79 [SUGGESTION] `tests/test_trust.py:90` — an assertion that can never fail (tautology)**

Fix: Delete that line and explain with a comment.



**R-80 [SUGGESTION] `tests/test_pack_wiki.py:140/240` — hardcoded count 8 duplicated in two places**

Fix: Dynamically compute the number of pages pending translation.



**R-81 [SUGGESTION] `tests/test_pack_wiki.py:87-89` — test name promises reports but does not verify output**

Fix: Inject capsys and assert stderr.



**R-82 [SUGGESTION] `tests/test_terminal.py:330` — asserts read-thread output after a fixed-length sleep (CI gives no guarantee)**

Fix: Reuse the `_wait_for` polling pattern from `test_pty_proc.py`.



**R-83 [SUGGESTION] `tests/test_pty_proc.py:461-468` — the event-loop exception handler is not restored with try/finally**

Fix: Wrap in try/finally.



(One additional observation not counted as an item: the duplicate cases in `test_terminal.py` and `test_terminal_emulator.py` are re-export contract coverage, judged as intentional layering; only suggest noting it in the module docstring.)



---



## Special Verification Conclusion (Architecture & Security)



- Layering: `editor_view` has 0 upward imports; `keyproto/driver_windows.py` importing textual is a Windows driver implementation (docstring declaration + architecture comment explicitly includes it), not a violation; bundled extensions only touch `ExtensionAPI` and leaf modules.

- R2/R6: No new Protocol added, no TYPE_CHECKING.

- Logging: Whole-repo lazy `%` placeholders 100% compliant, no `self.log`/`self.app.log`.

- Security: No CRITICAL; the user-script `exec` in `config.py`/`theme.py` is a documented intentional design; `frames.py` has an explicit acceptance argument for the threat of forged key-press frames from pastes.

- R10-related: R-19 directly conflicts with architecture rule R10, **not fixed per rule** (see that item's verification record).



## Strengths (summarized by each sub-agent)



undo/redo accounting and atomic-write position math hold up; async worker discipline is good (coroutine function arg-passing prevents leaks, three-state anti-resurrection design); completion/highlight cache keying and debouncing are mature; ConPTY/terminal state-machine edge handling is correct with race windows commented one by one; extension load-failure isolation and trust store security design are in place; test isolation discipline (isolated_home double-safety, mock.patch.dict, regression number comments) and assertion quality are high; docstrings comprehensively explain "why".



---



**Follow-up**: Per-item verification and fix disposition are in [`../documents/python-code-review-fixes-plan.md`](../documents/python-code-review-fixes-plan.md); after fixes are complete, register the closure status in the quick-reference table of `README.md` in this directory.
