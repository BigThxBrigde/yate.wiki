# P1 Suggestion Fix Plan



> **Implementation status**: ✅ Implemented — 2026-10-05 full verification: the original status header "plan only, not implemented" contradicts later records in this document and is voided; items have been split into `code-review-fix-p1-plans/` and fully implemented.

> items still present). Batched by topic, ordered within batch by impact; each item includes evidence, strategy, and test points.

> **This document is plan only, not implemented.** Unified threshold same as [P0](code-review-fix-critical-plan-a.md)

> (pyright zero diagnostics, pytest all green, **smoke test `python -m tools.smoke_test run --fail-only` all green** — must run at the end of each batch).

>

> **2026-09-24 status review** (verified item by item against current code): S7 fixed with PR #13 review;

> S14's implementation has been refactored (set.discard → Timer + scheduled key), and the residual defect form and fix have been rewritten per the new code; S11 / S12 / S17 supplemented with verification conclusions. Additionally, the still-unfixed items from each review section of review.md on 2026-09-23 / 2026-09-24 were added as **batch six** (correctness and semantics), **batch seven** (rendering / performance), and batch four additions (S42 / S43).

>

> **2026-09-24 implementation split**: all items have been split into ](../code-review-fix-p1-plans/overview.md) seven file-exclusive sub-plans (SP1–SP7, three waves).

> Wave one (SP3 + SP7, 14 items), wave two (SP1 + SP2 + SP4, 11 items), wave three (SP5 + SP6, 10 items) have all been fully implemented and passed the full gate, each item marked "✅ fixed".

> **All P1 plan items are now cleared** (S4/S7 reviewed as already fixed, exempted from implementation).



---



## Batch One: Syntax Highlighting Performance (regex_backend.py, two regex items in the same file and batch)



### S1 — Main regex recompiled on every tokenize



> ✅ **Fixed (2026-09-24, SP1)**: [regex_backend.py](../../../yate/editor_syntax/regex_backend.py) `_code_line_pattern` added `@lru_cache(maxsize=None)` (`LangSpec` verified as frozen dataclass with all immutable fields, specs are a registered singleton with no leak risk, did not use the `id(spec)` approach). Guard: `test_code_line_pattern_is_cached_per_spec`; 36 highlighting cases all green, zero behavior change.



**Evidence:** [regex_backend.py:412-431](../../../yate/editor_syntax/regex_backend.py)
`_code_line_pattern(spec)` rebuilds parts and calls `re.compile` on every invocation;
called repeatedly by `tokenize_document` (L704).



**Strategy:** `functools.lru_cache` caching (spec is an immutable dataclass, hashable;
if it contains list fields, switch to `field(default=tuple)` or cache by `id(spec)`):



```python

@lru_cache(maxsize=None)

def _code_line_pattern(spec: LangSpec) -> re.Pattern[str]:

    ...

```



**Test:** existing highlighting tests all green is sufficient (pure caching, no behavior change); can add an assertion `_code_line_pattern(spec) is _code_line_pattern(spec)` to verify cache hit.



### S2 — Config mode boolean words recompiled 7 times per line



> ✅ **Fixed (2026-09-24, SP1)**: [regex_backend.py](../../../yate/editor_syntax/regex_backend.py) module-level `_CONFIG_BOOL_RE` precompiled alternation pattern replaces in-loop compilation. Guard: `test_config_bool_words_match_on_word_boundaries_only` (on/off/yes/no hit, `only` inside word not hit); existing config highlighting cases all green.



**Evidence:** [regex_backend.py:674-676](../../../yate/editor_syntax/regex_backend.py)
in-loop `re.finditer(rf"(?<![\w]){word}(?![\w])", line)`.



**Strategy:** module-level precompiled single alternation pattern:



```python

_CONFIG_BOOL_RE = re.compile(r"(?<!\w)(?:true|false|null|yes|no|on|off)(?!\w)")

# 循环替换为：

for m in _CONFIG_BOOL_RE.finditer(line):

    _emit(tokens, m.start(), m.end(), "constant")

```



**Test:** existing config highlighting cases all green; add a boundary assertion that `on/off/yes/no` hits and `only` (inside word) does not hit.



---



## Batch Two: Correctness and Semantics



### S6 — Wide characters dropped in the last column of the terminal emulator



> ✅ **Fixed (2026-09-24, SP2)**: [emulator.py](../../../yate/editor_term/emulator.py) when a wide character reaches the last column with DECAWM on: write an empty placeholder in the last column → `_index()` immediately wraps → place fully at new line col 0 (a wide character physically cannot fit in the last column, cannot defer the wrap like ASCII; DECAWM-off path and mid-line path behavior unchanged). Guards: `test_wide_character_at_the_last_column_is_drawn_on_the_next_line`, `test_wide_character_at_the_bottom_margin_wraps_through_the_scrollback`, `test_wide_character_mid_line_placement_is_unchanged`; the existing `test_wide_character_at_the_last_column_arms_the_wrap` assertion still all green.



**Evidence:** [emulator.py:426-430](../../../yate/editor_term/emulator.py)
when a wide character reaches the last column it only sets the `autowrap` flag and returns, the character is not displayed.



**Strategy:** align with ASCII autowrap semantics — a wide character in the last column: drop a placeholder in the second-to-last column (or stay in pending state per xterm behavior), then render fully at the start of the next line after wrapping. Minimal approach: for a width-2 character at col==width-1, perform the wrap first, then place normally at new line col 0. Note to stay consistent with the existing `autowrap` deferred-wrap mechanism (write first, then wrap).



**Test:** add to `tests/test_terminal.py`: a `printf` sequence writes a wide character (e.g. "中") in the last column, assert it appears in the first column of the next line rather than being lost; mid-line wide character behavior unchanged.



### S4 — Explorer `create()` synchronously opens new file



> ✅ **Fixed (verified 2026-09-24, SP3)**: the explorer's `open_path` collaborator has had its async form injected at the wiring layer ([editor.py:156](../../../yate/editor.py), :214, :1348 all use `open_path=self.open_path_later`), the `self.open_path(target)` call site inside explorer.py is correct as-is and needs no change.



**Evidence:** [explorer.py:385-387](../../../yate/editor_view/explorer.py)
directly calls `self.open_path(target)` after creation.



**Strategy:** change to `self.open_path_later(target)`, consistent with the other open paths (avoid synchronous LSP open / syntax loading inside tree event callbacks).



**Test:** app-level case: create a file in explorer → assert a new tab opens with an empty buffer (add `await pilot.pause()` under `open_path_later` semantics).



### S5 — `_original_excepthook` captured at import time



> ✅ **Fixed (2026-09-24, SP5)**: [logs.py](../../../yate/logs.py) `CrashService.__init__` no longer touches `sys.excepthook` (initial `None`); capture deferred to first `install()` call; `uninstall()` restores the value at install time. Guard: `test_install_chains_to_and_restores_a_hook_installed_after_import` (fake a custom hook → install → uninstall → restored to the fake hook).



**Evidence:** [logs.py:278-280](../../../yate/logs.py) `CrashService.__init__`
(at import time) captures `sys.excepthook`; if the host installs its own hook before importing yate, the chain is still correct; but if someone replaces the hook after install(), restoration will overwrite theirs.



**Strategy:** defer capture to the first `install()` call; `uninstall()` restores the value at install time. Constructor no longer touches `sys.excepthook`.



**Test:** `tests/test_logs*`: fake a custom excepthook before install → install → uninstall → assert it is restored to the fake hook rather than the system default.



### S7 — `fc-cache` uses `shell=True`



> ✅ **Fixed (2026-09-24, PR #13 review fix)**: [fonts.py:267-283](../../../yate/services/fonts.py) changed to list arguments (no shell, no redirect string), added `timeout=10`, failures logged via `log.debug` without interrupting installation. Guards: `test_install_unix_refreshes_the_cache_when_available` (assert `"shell" not in kwargs`), `test_install_unix_survives_a_failing_cache_refresh` (timeout / OSError two variants). Original plan archived below.



**Evidence:** [fonts.py:265-272](../../../yate/services/fonts.py) has a Chinese comment
stating "equivalent to the original os.system".



**Strategy:** list arguments + explicit expansion, remove shell dependency and redirection:



```python

subprocess.run(

    ["fc-cache", "-f", str(Path.home() / ".local" / "share" / "fonts")],

    check=False,

    stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL,

)

```



**Test:** unit test monkeypatch `subprocess.run` to assert the argv list and kwargs (Linux-only conditional skip).



### S10 — `_exit_code` semantics are ambiguous



> ✅ **Fixed (2026-09-24, SP2)**: [pty_proc.py](../../../yate/editor_term/pty_proc.py) added `ExitState = Union[int, Literal["running", "failed"]]` and a three-state method `_exit_code_or_failed()`; the public `_exit_code()` changed to a compatibility wrapper (signature `Optional[int]` unchanged, call sites keep original calls). Calibration: the plan's "L533 status bar polling" was actually measured as the exit-code query at the end of `read_loop` (no polling loop), handled per "public signature unchanged, adopt as needed". Guards: one each for the three ConPTY states (running / code=7 / fake-handle failed, Windows-only skip; measured `-1` is the current process's pseudo-handle which truly succeeds, switched to an out-of-table handle with a comment).



**Evidence:** [pty_proc.py:557-566](../../../yate/editor_term/pty_proc.py)
both `STILL_ACTIVE` and API failure return `None`.



**Strategy:** split the two states — change the `Optional[int]` return into `Optional[int]` + a separate `is_running()` query, or return a narrow type `Literal["running", "failed"] | int`. Minimal change: add an internal `_exit_code_or_failed()` method to distinguish the three states, keep the public `exit_code` backward compatible; call sites (L533 status bar polling) adopt as needed.



**Test:** one each for Windows/POSIX: live process → running; exited process → code; invalid handle → failed.



### S25 — `segments.py`'s `position` is overloaded



> ✅ **Fixed (2026-09-24, SP7)**: [segments.py](../../../tools/changelog/segments.py) loop variable renamed to `seg_index` (L102-114), commit topological position `position` kept; pure rename with zero behavior change, 53 changelog cases all green.



**Evidence:** [segments.py:102](../../../tools/changelog/segments.py) (segment index)
and [segments.py:122](../../../tools/changelog/segments.py) (commit position).



**Strategy:** rename the loop variable to `seg_index` (L102-110), keep `position` at L122-127; pure rename with zero behavior change.



**Test:** existing changelog tests all green is sufficient.



---



## Batch Three: Redundant Render Path (editor.py, repeated computation within a single render frame)



### S12 — `diagnostics_on_line` called twice per line



> ✅ **Fixed (2026-09-24, SP3)**: [editor.py](../../../yate/editor_view/editor.py) `render_line` queries `line_diags` once per line and passes it down to gutter and `_diagnostic_underlines` (single-line render 2×→1×; implemented per this item's downgraded strategy — the widget layer has no per-frame hook). Guard: `test_render_line_queries_diagnostics_once_per_row` (including multi-line diagnostics, exactly 1 query per line).



**Evidence:** gutter ([editor.py:424-427](../../../yate/editor_view/editor.py))
and underlines ([editor.py:571-590](../../../yate/editor_view/editor.py)) each query once.
*2026-09-24 verification: still present (editor.py:424 and :576); the lingering Minor from review.md 2026-09-24 "render_line queries LSP diagnostics twice per line" is the same issue as this item, tracked together.*



**Strategy:** at the start of the render frame, compute a `dict[int, list[Diagnostic]]` for the visible row range and pass it to both places; or at least query once inside the line render function and pass it down to the gutter as a parameter.



**Test:** monkeypatch `diagnostics_on_line` to count, render 5 lines containing diagnostics, assert the call count ≤ number of lines.



### S13 — `_welcome_lines()` rebuilt every frame



> ✅ **Fixed (2026-09-24, SP3)**: [editor.py](../../../yate/editor_view/editor.py) `_welcome_lines` changed to an instance method and cached by `(theme.name, vim_keys)` (calibration: current implementation is a `(t, *, vim_keys)` signature with theme color embedded in the lines, so the cache key has one extra theme dimension vs the original strategy, otherwise theme switch returns stale colors). Guard: `test_welcome_rows_cached_per_theme_and_keymap` (same key → same object; switching key/theme → rebuild).



**Evidence:** [editor.py:495-510](../../../yate/editor_view/editor.py) no caching.



**Strategy:** cache `tuple[str, ...]` keyed by `keymaps.active_name` (or keymap object id); return directly when the key is unchanged.



**Test:** render welcome twice and assert the same object is returned; rebuild after switching keymap.



### S14 — Still forcing a debounce window after discarding stale highlight results (rewritten 2026-09-24 per current code)



> ✅ **Fixed (2026-09-24, SP3)**: [editor.py](../../../yate/editor_view/editor.py) the discard branch appends `_schedule_highlight(0.0)` after `refresh()` to reschedule immediately, skipping the redundant debounce window; the "old `_hl_tokens` keep coloring" anti-flash design is preserved (cache not cleared), with a comment noting the exclusive worker group produces no concurrent tokenize. Guards: `test_discarded_highlight_pass_reschedules_immediately` (after an in-flight result is stale-discarded, reschedule immediately with `delay == 0.0`, not waiting 0.08s) + existing highlighting cases like `test_edit_keeps_colors_instead_of_flashing` all green.



**Evidence:** the implementation has been refactored (the original "set discard" path no longer exists): it is now handled by `_hl_timer` (Textual Timer) + `_hl_scheduled_key` deduplication ([editor.py:289-311](../../../yate/editor_view/editor.py)).
Stale in-flight worker results are discarded at [editor.py:345-349](../../../yate/editor_view/editor.py): only `refresh()` returns, `_hl_scheduled_key` keeps the stale key, and caches like `_hl_tokens` are not cleared.
The next render goes through the "version behind but same document" branch of `_tokens_for` (L275-286) and reschedules with `_HIGHLIGHT_DEBOUNCE_S` (0.08s) — even when there is no pending edit, it must wait an extra debounce window to get new tokens.



**Note:** "keep old `_hl_tokens` coloring after discard" is an **intentional design** (L113-115 comment: avoid full-screen flash after editing). The original plan's "clear the four cache attributes at discard" conflicts with this design and is **voided**.



**Strategy (revised):** in the discard branch, reschedule once immediately for the current state, skipping the redundant debounce window:



```python

if self.doc is not doc or buf.content_version != version:

    self.refresh()

    self._schedule_highlight(0.0)  # 立即重排：过期丢弃不该再付一个防抖窗口

    return

```



The worker group is already exclusive (`group="highlight"`), the discarded worker has already finished, so immediate rescheduling produces no concurrent tokenize.



**Test:** existing highlight debounce cases all green; add one: force a doc switch so the in-flight result is discarded, assert the new pass starts immediately (`_hl_scheduled_key` updated to the new key, no 0.08s wait).



### S15 — `_cursor_anchor()` called 3+ times per render



> ✅ **Fixed (2026-09-24, SP3)**: [editor.py](../../../yate/editor_view/editor.py) `render_line` computes cursor/anchor once per line and passes down to `_selection` and `_row_style_ranges` (3×→1× per line, same pattern as S12). Guard: `test_render_line_computes_cursor_anchor_once_per_row`.



**Evidence:** [editor.py:151-158](../../../yate/editor_view/editor.py)
traverses the pane tree each time; the render path calls it independently in multiple places.



**Strategy:** compute once at the render entry and store in a frame-local variable to pass down (done in the same batch as S12, same pattern).



**Test:** monkeypatch to count and assert the single-frame call count is 1.



### S16 — terminal.py dead conditional branch



> ✅ **Fixed (2026-09-24, SP2)**: [terminal.py](../../../yate/editor_view/terminal.py) simplified to `cell.char`, removed the identity branch; terminal rendering cases all green.



**Evidence:** [terminal.py:280](../../../yate/editor_view/terminal.py)
`cell.char if cell.char != " " else " "` is an identity.



**Strategy:** simplify to `cell.char`, remove the branch.



**Test:** existing terminal rendering cases all green.



### S17 — `reconcile` redundant scroll restoration



> ✅ **Fixed (2026-09-24, SP3)**: [panes.py](../../../yate/editor_view/panes.py) the reconcile restore loop skips the focus leaf (the three callers split/close/only each subsequently restore the active leaf via `apply_doc(focus)`, so the duplicate is only this one; inactive leaves have no follow-up, their restore is kept). Semantic difference recorded at ](../code-review-fix-p1-plans/code-review-fix-p1-editor-view-rendering-plan-c.md). Guard: `test_split_close_restores_scroll_for_focus_and_inactive_leaves` (call semantics of both restore paths + state retention + steady-state end-to-end). **Guard revealed a lingering product gap — fixed (2026-09-25)**: during mount (before first layout), `scroll_to` is silently clamped back to origin by Textual (`virtual_size=(0,0)`). Fix landed in [panes.py](../../../yate/editor_view/panes.py): added `PaneHost.restore_scroll` (retries until "landed in place" — offset equals the clamped target value, not merely what the view measured; cap 8 retries; unmounted views stop the chain via is_mounted, so a rebuilt old view cannot write to the new view), and both the reconcile restore loop and `apply_doc` (when a host exists) route through it. **Second fill-in (residual race caught by the same-day full verification)**: within the one-cycle window where the view is already measured but the deferred `_scroll_to` has not yet landed, `capture_active` would still read placeholder 0 and write it back to ViewState — now tracked via `PaneManager.pending_restores` (leaf id → in-flight view), and in-flight leaves are skipped during capture (identity check prevents old/new view mis-clearing). Guard upgraded: removed the test-side compensation scroll, directly assert that after close the two surviving pane widgets have `scroll_offset.y == saved` (always 0 before the fix); spy count changed to ≥1 due to retries; test_panes.py run 3 times in a row with no flakiness.



**Evidence:** [panes.py:461-467](../../../yate/editor_view/panes.py) after reconcile rebuild, restores scroll for **all leaves**; whereas [apply_doc](../../../yate/editor_view/panes.py#L160-L178) (L175-178) on the call chain has already restored scroll for the active leaf.
*2026-09-24 verification: the two sides do overlap semantically — reconcile does a full restore after a structural change, apply_doc only restores the active leaf on tab switch; the duplicate is the "active leaf" portion.*



**Strategy:** the reconcile restore loop skips the soon-to-be-focused active leaf (`if leaf is focus: continue`), the inactive leaves' restore is kept; or conversely converge to one side, decided by the call graph at implementation time. **Write out the difference between the two clearly before implementing.**



**Test:** split-screen scenario: split → close half → assert the remaining leaves' scroll positions are retained.



---



## Batch Four: Test Quality Hygiene (test hygiene)



### S20 — 30-second sleep subprocess



> ✅ **Fixed (2026-09-24, SP6)**: [test_lsp.py](../../../tests/test_lsp.py) `time.sleep(30)` → `time.sleep(2)` self-terminating script, wait-for-STARTING upper bound narrowed to 1.5s, `wait_for(proc.wait(), 4.0)`; the exposed window on the cleanup-failure path narrowed from 30s to ~2s (target case measured at 0.23s).



**Evidence:** [test_lsp.py:847](../../../tests/test_lsp.py)
`args=["-c", "import time; time.sleep(30)"]`.



**Strategy:** change to a self-terminating script `import time; time.sleep(2)` + narrow the test assertion upper bound; or use a self-deleting event file. The cleanup-failure path is already tested, just shorten the exposed window.



### S21 — Hardcoded version `"0.2.4"`



> ✅ **Fixed (2026-09-24, SP6)**: [test_theme_palettes.py](../../../tests/test_theme_palettes.py) changed to `re.fullmatch(r"\d+\.\d+\.\d+", yate.__version__)` + non-empty check, decoupled from releases; `test_pyproject_keeps_the_single_dynamic_version_source` retained.



**Evidence:** [test_theme_palettes.py:271](../../../tests/test_theme_palettes.py).



**Strategy:** change to a semver-parse assertion (`re.fullmatch(r"\d+\.\d+\.\d+", ...)` + non-empty check), decouple from releases; keep `test_pyproject_keeps_the_single_dynamic_version_source`.



### S23 — `--limit` has no test



> ✅ **Fixed (2026-09-24, SP7)**: guards `test_generate_limit_1_keeps_only_the_newest_commit` (and asserts both `read_commits` calls forward limit=1), `test_generate_limit_zero_and_negative_forwarded_verbatim` (measured-and-pinned: `limit=0` → empty entry document, `limit=-1` → all entries, per `git log -n` semantics, noted in comment).



**Strategy:** add two cases to `tests/test_changelog_tool.py`: `--limit 1` yields only the newest 1 commit; `--limit 0` / negative behavior pinned per implementation (error or empty output).



### S28 — Tests deeply access private highlight attributes



> ✅ **Fixed (2026-09-24, SP3)**: [editor.py](../../../yate/editor_view/editor.py) added public `highlight_probe()` (`HighlightProbe` frozen dataclass read-only snapshot, containing tokens/doc/version/filetype/scheduled_key/timer) and public `tokens_for(row)`; all 30 private accesses in [test_app_textual.py](../../../tests/test_app_textual.py) migrated to the probe, `cast(Any, editor)` removed. No Protocol (compliant with R2).



**Evidence:** [test_app_textual.py:204-314](../../../tests/test_app_textual.py)
directly asserts `_hl_tokens` etc.



**Strategy:** **do not introduce a Protocol** (architecture rule R2 forbids it). Add a public read-only probe method in `editor_view/editor.py` (e.g. `highlight_probe() -> tuple[...]` returning a frozen dataclass), tests switch to the probe; or as a fallback, converge to a single `_hl_state()` debug entry point. Pick one at implementation time, prefer the former.



### S29 — `_FakeApp` does not implement all hooks



> ✅ **Fixed (2026-09-24, SP6)**: [test_editor_core.py](../../../tests/test_editor_core.py) `_FakeApp` added `__getattr__` (non-underscore names return a call-logging no-op, `_`/dunder raise AttributeError to prevent recursion), docstring notes "new actions default to no-op"; guard: unimplemented hooks are callable and logged, `_private` still raises AttributeError.



**Evidence:** [test_editor_core.py:394-406](../../../tests/test_editor_core.py)
minimal stand-in; a new unimplemented action raises AttributeError.



**Strategy:** `__getattr__` returns a call-logging no-op (tests can assert it was called), and the docstring notes "new actions default to no-op"; more evolution-resistant than adding methods one by one.



### S42 — Stale comment contradicts already-implemented behavior (2026-09-24 review addition)



> ✅ **Fixed (2026-09-24, SP3)**: comment corrected to "the save itself is atomic (temp file + `os.replace`, encoding precedes writing to disk)", and a new assertion `target.read_bytes() == "café".encode("cp1252")` was added to pin the on-disk bytes as intact.



**Evidence:** [test_app_textual.py:3781-3786](../../../tests/test_app_textual.py)
the comment still calls the atomic write a "separate hardening change", but it is actually already implemented.



**Strategy:** update the comment and add an assertion that the on-disk bytes are intact.



### S43 — `except BaseException:` missing a reason comment (2026-09-24 review addition)



> ✅ **Fixed (2026-09-24, SP2)**: [pty_proc.py:78](../../../yate/editor_term/pty_proc.py) added a reason comment (re-raise does not swallow the exception, settle only guarantees shutdown does not block forever). Observation item (:501 the same kind of broad catch inside `_ConPty.spawn`) **handled the same day**: reason comment added (re-raise cleans up ConPTY/pipe handles, no leak on any failure path).



**Evidence:** [pty_proc.py:78](../../../yate/editor_term/pty_proc.py) other broad catches in the same file all have reason comments, this one was missed (`document.py` side already filled in, re-raise does not swallow the exception, purely a style-compliance matter).



**Strategy:** add one line of reason comment.



---



## Batch Five: Toolchain



### S22 — `generate()` uses `date.today()`



> ✅ **Fixed (2026-09-24, SP7)**: [changelog/cli.py](../../../tools/changelog/cli.py) `generate(..., date: Optional[str] = None)` + CLI `--date YYYY-MM-DD`; when not given, falls back to `today()` (behavior unchanged). Guards: `test_generate_date_option_stamps_generated_notes`, `test_generate_cli_date_flag_is_honored`.



**Evidence:** [cli.py:92](../../../tools/changelog/cli.py).



**Strategy:** `generate(..., date: str | None = None)`; add `--date YYYY-MM-DD` to the CLI; keep `today()` when not given.



**Test:** pass `--date` and assert the output section header date; not passing falls back to today.



### S27 — `files_dirty` leading-space paths



> ✅ **Fixed (2026-09-24, SP7)**: [release/cli.py](../../../tools/release/cli.py) `files_dirty` changed to `git status --porcelain -z` NUL-delimited parsing (paths verbatim, no longer going through strip/quote rules; R/C records consume the second NUL field, measured with the new path first), return signature unchanged. Guards: `test_files_dirty_returns_verbatim_paths_from_a_real_repo` (leading-space/internal-space/Chinese filenames go through a real temp repo), `test_files_dirty_consumes_z_rename_records_and_keeps_quotes` (Windows cannot create filenames containing `"`, quoted paths are equivalently covered at the parse layer via canned `-z` output, noted in comment).



**Evidence:** [cli.py:63-75](../../../tools/release/cli.py)
`line[3:].strip().strip('"')` — porcelain's quote rule for space-containing paths is crude.



**Strategy:** change to `git status --porcelain -z` (NUL-delimited, no quote ambiguity) parsing; keep the return signature unchanged.



**Test:** in a temp repo, create dirty files with space/quote-containing filenames, assert files_dirty returns the accurate path.



### S11 (wrap-up) — `walk_files` recursion depth



> ✅ **Fixed (2026-09-24, SP5)**: [workspace.py](../../../yate/services/workspace.py) both `walk_files` and `visible_tree` switched to explicit stack iteration, strictly preserving the original DFS pre-order (directory-first, `name.lower()`, `test_workspace_filter` ordering assertions all green); `visible_tree` gained the same symlink-loop guard as `walk_files`. Guards: a 1500-level deep chain does not blow up (Windows long-path not enabled, synthesized virtual chain via the same seam as the existing unreadable-directory, the old recursion RecursionError now passes with the new implementation; cross-platform runnable) + a real symlink-loop case.



**Evidence (2026-09-24 update):** [workspace.py:252](../../../yate/services/workspace.py) is still nested recursive `walk()`; symlink loops are already guarded (L244-248). The newly added `limit: int = 5000` parameter only caps the **total file count**, not recursion depth, so the `RecursionError` risk for very deep directories (>1000 levels) remains. [visible_tree](../../../yate/services/workspace.py#L255-L272) (L255-272) is also recursive and has **no** symlink-loop guard (a lingering item from review.md 2026-09-24), both included in this item's rework.



**Strategy:** change to explicit stack iteration (preserve existing sort semantics: directory-first, name.lower()), `visible_tree` changed to iteration in the same batch and given the same symlink-loop guard as `walk_files`. **Note**: when changing to iteration, the per-level sort behavior must match the current test baseline (`test_workspace_filter` has ordering assertions).



**Test:** existing cases all green + new 1500-level deep chain directory (synthesized temporarily) does not blow up + a symlink pointing to an ancestor expands without stack overflow.



---



## Batch Six: 2026-09-23 / 2026-09-24 Review Additions (Correctness and Semantics)



> Source: added during the 2026-09-24 status review of [review.md](../../reviews/2026-09-16-full-review.md) — the incidental findings from "completion popup key-pass fix (2026-09-23)", "smoke-test scenario investigation (2026-09-23)", leftover items from "PR #13 review fix (2026-09-24)", lingering Minor and Suggestion items from "full code review (2026-09-24)", and the **still-unfixed** items from "re-review additions (logs.py) (2026-09-24)". Low-impact / pure-cleanup sibling items go to [P2](code-review-fix-nice-to-have-plan-c.md) (N18–N31).



### S30 — After Esc closes the completion popup, the in-flight worker shows it again



> ✅ **Fixed (2026-09-24, SP4)**: [completion.py](../../../yate/completion.py) three-state markers (`_dismissed` / `_scheduled_open` / `_inflight_open`): `close()` records that it was dismissed, `schedule()` re-arms on active input, non-manual `request()` abandons when already dismissed or "open at schedule time but closed before trigger", `_stale()` gains an in-flight-close suppression clause. Calibration: review found the Esc branch in editor.py **calls `popup.close()` directly at the widget level, bypassing the controller**, so `_dismissed` alone cannot cover this scenario, hence combined with `is_open` differential detection (`_scheduled_open` + `_inflight_open`). The `schedule()` guarded re-query in `after_editor_key` is kept without collateral damage. Guards: `test_esc_keeps_the_popup_closed_until_retriggered` (Esc → advance debounce and worker → stays closed → Ctrl+Space restores), plus debounce suppression and gated LSP stub in-flight suppression, 3 cases total.



**Evidence:** [completion.py:128](../../../yate/completion.py) `popup.close()` only changes the popup state, does not cancel the already-queued request; `_stale()` ([completion.py:202-219](../../../yate/completion.py)) only compares document / line / column / prefix and mount state, does not check "user has explicitly closed", so the worker still calls `popup.show()` after landing (measured: popup reappears ~0.1s after Esc, UX jitter).



**Strategy:** on close, record a "user dismissed" marker (or increment generation / cancel the in-flight worker), and have both `_worker` and `_stale()` check it; clear it when the user actively triggers again (`Ctrl+Space`, or continues typing so the prefix changes). Note to distinguish from the `schedule()` in `after_editor_key`: the latter is a guarded re-query on the active-input path and should be kept.



**Test:** pilot case: popup opens → Esc → advance debounce and let worker land → assert `is_open` stays False; then press `Ctrl+Space` → popup restored.



### S31 — vim operator delete (`dw` / `d$`) does not write to register



> ✅ **Fixed (2026-09-24, SP4)**: [vim.py](../../../yate/keymaps/vim.py) the delete branch captures the return value of `buf.delete_selection()` and writes it to `buf.register` (consistent with the visual path). Guards: `dw`→`p` pastes the deleted word, `yy`→`d$` register is replaced, 3 cases total.



**Evidence:** [vim.py:477-490](../../../yate/keymaps/vim.py) the return value of `buf.delete_selection()` is discarded and the method does not set register itself; contrast with the visual path (L217-219) which explicitly writes `buf.register`. Repro: `yy` → move → `dw` → `p` pastes the old line. Lingering defect.



**Strategy:** consistent with the visual path, capture the return value and write it to `buf.register`.



**Test:** `yy` → move → `dw` → `p` assert the deleted text is pasted; `dw` → `p` assert the deleted word is pasted.



### S32 — Terminal stays permanently blank and cannot revive after PTY startup failure



> ✅ **Fixed (2026-09-24, SP2)**: [terminal.py](../../../yate/editor_view/terminal.py) wrapped `await proc.start(...)` in `try/except Exception`, the failure branch resets `proc=None`, `dead=True` and then re-raises (the revive branch becomes reachable; deliberately does not catch BaseException — on cancellation, keep the reference to the child process already built by the spawn thread so `shutdown()` can reclaim it). Guard: `test_spawn_failure_marks_the_view_dead_and_revivable` (factory throws → dead and not started → second start succeeds, revive reachable end-to-end).



**Evidence:** [terminal.py:104-121](../../../yate/editor_view/terminal.py) `self.proc = proc` is assigned **before** `await proc.start()`; a spawn failure only settles the future and does not call `_on_exit`, so `dead` is always False → `started` is always True → the revive branch never triggers, requiring an app restart. Lingering defect.



**Strategy:** in the `spawn_shell` failure branch, reset `proc=None` / `dead=True` so the panel returns to a revivable state.



**Test:** monkeypatch spawn to throw → assert the panel enters the dead state and the revive path is reachable.



### S33 — Failed extension module lingers in `sys.modules`



> ✅ **Fixed (2026-09-24, SP5)**: [extensions.py](../../../yate/services/extensions.py) the except branch first does `sys.modules.pop(mod_name, None)` then logs the error. Guard: an extension that throws on import → the module name is not in `sys.modules`.



**Evidence:** [extensions.py:389-423](../../../yate/services/extensions.py) after `exec_module` throws, it does not clean up, so a half-initialized module can be hit by subsequent imports. Lingering defect.



**Strategy:** in the except branch, first `sys.modules.pop(module_name, None)` then log the error.



**Test:** construct an extension that throws on import → assert the module name is not in `sys.modules`.



### S34 — `bind_key` silently binds nothing on a misspelled keymap name



> ✅ **Fixed (2026-09-24, SP5)**: [extensions.py](../../../yate/services/extensions.py) on a miss, `log.warning` lists the available keymap names. Guard: a non-existent name → a warning is emitted and no exception is raised (captured by a built-in handler — `yate`'s root logger has `propagate=False`, so caplog is invisible).



**Evidence:** [extensions.py:290-301](../../../yate/services/extensions.py) `keymaps.get(target)` returns None and is skipped directly, with no hint. Lingering defect.



**Strategy:** on a miss, `log.warning` (or write a hint to `api.message`) listing the available keymap names.



**Test:** call with a non-existent keymap name → assert a warning appears and no exception is raised.



### S35 — `dg` / `yg` with empty motion still reports "deleted" / "yanked"



> ✅ **Fixed (2026-09-24, SP4)**: [vim.py](../../../yate/keymaps/vim.py) the operator-waiting state excludes `"g"` (`gg` is a positional jump), falling into the existing unknown-motion discard path. Guard: after `dg`/`yg` there is no message and the buffer and register are unchanged (verified `yg` originally went through the `yank_selection()` else branch and mistakenly wrote the whole line into the register).



**Evidence:** [vim.py:303-321](../../../yate/keymaps/vim.py) `"g"` is not excluded from operator motions — `gg` is a positional jump, not an operator range, so an empty motion still reports deleted / yanked.



**Strategy:** exclude `"g"` from the operator-waiting state.



**Test:** after `dg` / `yg`, assert there is no deleted/yanked message and the buffer is unchanged.



### S36 — Crash report / trace log filename second-level collision



> ✅ **Fixed (2026-09-24, SP5)**: [logs.py](../../../yate/logs.py) both `build_err_path` and the trace filename append a pid suffix (`crash-YYYYMMDD-HHMMSS-<pid>.err`; trace likewise). Guard: monkeypatch `os.getpid` (111/222), call `build_err_path` twice in the same second, assert the paths differ. Side-effect note: two existing assertions in test_crash.py (filename literal and regex) were pinning the very collision defect being fixed, and have been changed to equivalent pid-containing assertions (the only change beyond the "add cases only" authorization, handled per fix-first).



**Evidence:** [logs.py:396-401](../../../yate/logs.py) `build_err_path` uses a second-level timestamp and L319 opens in `"w"` mode; [logs.py:522-523](../../../yate/logs.py) the trace uses the same second-level naming (`mode="a"` only interleaves, does not overwrite). Two processes starting in the same second: the latter truncates the former's header, crash reports destroy each other, and the trace's session header gets mixed into the same file. A lingering issue, realistic when multiple instances share a data directory.



**Strategy:** append pid to the filename (`crash-YYYYMMDD-HHMMSS-<pid>.err`) or switch to microsecond-precision timestamps; trace likewise.



**Test:** fix the same moment and call `build_err_path` twice (monkeypatch the clock), assert the paths differ.



### S37 — `_last_selected` dangles after deleting the last selected item



> ✅ **Fixed (2026-09-24, SP3)**: [explorer.py](../../../yate/editor_view/explorer.py) when `_restore_cursor` misses, set `_last_selected = None`. Guard: `test_restore_cursor_forgets_vanished_selection`.



**Evidence:** [explorer.py:107,119-123](../../../yate/editor_view/explorer.py)
when `_restore_cursor` misses, it does not clear to `None`.



**Strategy:** on a miss, set `_last_selected = None`.



**Test:** select the last item → delete → assert `_last_selected is None`.



### S38 — `KeymapSet` empty dict raises a bare `StopIteration`



> ✅ **Fixed (2026-09-24, SP4)**: [registry.py](../../../yate/keymaps/registry.py) the empty registry explicitly `raise ValueError("no keymaps registered")`. Guards: two cases of `pytest.raises(ValueError)` on an empty registry.



**Evidence:** [keymaps/registry.py:19-21](../../../yate/keymaps/registry.py)
`next(...)` has no default, so on an empty registry it raises a bare `StopIteration`, hard to locate.



**Strategy:** explicitly `raise ValueError("no keymaps registered")`.



**Test:** call on an empty registry and assert `pytest.raises(ValueError)`.



### S39 — A symlink redirect alone can change the trusted target (a plan must be set first)



> ✅ **Fixed (2026-09-24, SP5, minimal hardening — user decision)**: [trust.py](../../../yate/services/trust.py) added `_has_symlink_component()`; `trust_workspace` rejects entries containing a symlink component before writing (`log.warning` + not persisted), the store only accepts yate's own link-free resolved roots; the read-side normalization (`test_startup_treats_a_literal_symlink_entry_as_its_resolved_root`) stays all-green unchanged. Guards: a symlink root `:trust` is refused, and after a redirect a restart does not trust it without re-`:trust`. **Lingering observation (handled the same day)**: `trust_workspace` now returns `bool` (refusal = False), and [editor.py](../../../yate/editor.py) reports an error message on `:trust` refusal and **aborts extension loading**, no longer showing the misleading "trusted ..."; guards: `test_trust_refuses_a_symlinked_root` gained an `is False` assertion, and the roundtrip gained an `is True` assertion.



**Evidence:** [trust.py](../../../yate/services/trust.py) trust matching is by "the path after resolve at read time": when an entry in the store is itself a symlink path, after the link is redirected it trusts the new target **without re-`:trust`**. Source: an incidental finding from the PR #13 review, the change surface exceeded that round and was left unfixed.



**Strategy:** a thorough fix requires changing the storage strategy (persist the real path / inode check / reject symlink-path writes at `:trust`), **set a plan before implementing**; the short-term minimal hardening is to resolve before writing at `:trust` and reject symlink entries. Note that the existing `test_startup_treats_a_literal_symlink_entry_as_its_resolved_root` pins the normalization behavior "a literal symlink entry is equivalent to its resolved root", so the plan change must adjust it in sync.



**Test:** add guards per the final plan (a symlink redirect must require re-`:trust`).



---



## Batch Seven: 2026-09-24 Review Additions (Rendering / Performance)



### S40 — Document search fully re-renders all block widgets on every keystroke, with no debounce



> ✅ **Fixed (2026-09-24, SP3)**: [manual.py](../../../yate/editor_view/manual.py) search switched to trailing-edge debounce (`_SEARCH_DEBOUNCE_S = 0.12`, `asyncio.get_running_loop().call_later`, merging queries within the window); Enter submission flushes first to preserve hit semantics, the callback carries an `is_mounted` guard to prevent crashes on an already-closed screen. Guards: `test_doc_search_debounce_merges_rapid_typing` (4 keystrokes merged into <4 `_run_search` calls, last query correct) + `test_doc_search_enter_flushes_pending_query_immediately`.



**Evidence:** [manual.py:341-379](../../../yate/editor_view/manual.py) rebuilds all block widgets on every keystroke, causing input lag on large documents. Lingering defect.



**Strategy:** mimic `EditorView._HIGHLIGHT_DEBOUNCE_S` using `asyncio.get_running_loop().call_later` for debounce, merging queries within the window before rebuilding.



**Test:** pilot inputs multiple characters continuously, monkeypatch the rebuild function to count, assert the call count is less than the number of keystrokes and the final content is correct.



### S41 — In dirty state, every `modified` query allocates an O(N) tuple



> ✅ **Fixed (2026-09-24, SP6)**: [document.py](../../../yate/editor_core/document.py) `modified` memoizes by `content_edits` count (unchanged count returns the cache directly; only a forward count or undo rollback recomputes and refreshes), `save()` invalidates the cache at the end (baseline moves to prevent stale True). Guard: `test_modified_memo_stays_correct_across_save_and_undo` (save invalidation + recompute across undo + redo round-trip); the known edge (`mark_content_changed` interleaved rollback to the same count) is isomorphic to the pre-change fast path, introducing no new risk class.



**Evidence:** [document.py:86-88](../../../yate/editor_core/document.py) the status bar queries on every keystroke, the rollback path constructs row tuples for comparison; the code comment already acknowledges this trade-off.



**Strategy:** cache the last determination by `content_edits` (unchanged edit count returns the cached boolean, only a count change recomputes and refreshes the cache).



**Test:** existing modified / undo / redo cases all green; add one assertion of determination correctness across undo.
