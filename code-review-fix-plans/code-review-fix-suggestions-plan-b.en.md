# P1 Suggestion Fix Plan

> Source: the Suggestion section of the [review.md](../../reviews/2026-09-16-full-review.md) 2026-09-16 review (items that still
> remained after re-verification on 2026-09-23). Grouped into batches by topic, ordered by impact within each
> batch; each item includes evidence, strategy, and test points.
> **This document is a plan only; nothing has been implemented.** The unified gates are the same as
> [P0](code-review-fix-critical-plan-a.md)
> (zero pyright diagnostics, all pytest green, **smoke test `python -m tools.smoke_test run --fail-only`
> all green** — must be run at the end of every batch).
>
> **2026-09-24 status re-verification** (checked item by item against the current code): S7 was fixed along
> with the PR #13 review fixes; S14's implementation has been refactored (set.discard → Timer + scheduled
> key), and the residual defect form and fix have been rewritten per the
> new code; S11 / S12 / S17 verification conclusions have been added. Additionally, items from the
> 2026-09-23 / 2026-09-24 review sections of review.md that remain unfixed have been added as
> **Batch 6** (correctness & semantics), **Batch 7** (rendering / performance),
> and Batch 4 additions (S42 / S43).
>
> **2026-09-24 implementation split**: all items have been split into
> [P1-subplans/](P1-subplans/overview.md) seven file-exclusive sub-plans (SP1–SP7, three waves).
> Wave 1 (SP3 + SP7, 14 items), Wave 2 (SP1 + SP2 + SP4, 11 items), and
> Wave 3 (SP5 + SP6, 10 items) have all been implemented and passed the full gate, each item marked with "✅ Fixed".
> **All P1 plan items are now cleared** (S4/S7 verified as already fixed, no implementation needed).

---

## Batch 1: Syntax highlighting performance (regex_backend.py; both regex items are in the same file and batch)

### S1 — Main regex recompiled on every tokenize

> ✅ **Fixed (2026-09-24, SP1)**: [regex_backend.py](../../../yate/editor_syntax/regex_backend.py)
> `_code_line_pattern` now has `@lru_cache(maxsize=None)` (`LangSpec` verified as a frozen dataclass
> with fully immutable fields; specs is a registry singleton with no leak risk; the `id(spec)` approach
> was not adopted). Guard: `test_code_line_pattern_is_cached_per_spec`;
> all 36 highlighting cases green, zero behavior change.

**Evidence:** [regex_backend.py:412-431](../../../yate/editor_syntax/regex_backend.py)
`_code_line_pattern(spec)` rebuilds parts and calls `re.compile` on every invocation;
`tokenize_document` (L704) calls it repeatedly.

**Strategy:** cache with `functools.lru_cache` (spec is an immutable dataclass, hashable;
if it contains list fields, switch to `field(default=tuple)` or cache by `id(spec)`):

```python
@lru_cache(maxsize=None)
def _code_line_pattern(spec: LangSpec) -> re.Pattern[str]:
    ...
```

**Tests:** existing highlighting tests all green is sufficient (pure caching, no behavior change); optionally add one
`_code_line_pattern(spec) is _code_line_pattern(spec)` assertion for cache hit.

### S2 — Config-mode boolean words compiled 7 times per line

> ✅ **Fixed (2026-09-24, SP1)**: [regex_backend.py](../../../yate/editor_syntax/regex_backend.py)
> a module-level `_CONFIG_BOOL_RE` precompiled alternation pattern replaced in-loop compilation. Guard:
> `test_config_bool_words_match_on_word_boundaries_only` (on/off/yes/no match,
> `only` does not match inside a word); existing config highlighting cases all green.

**Evidence:** [regex_backend.py:674-676](../../../yate/editor_syntax/regex_backend.py)
in-loop `re.finditer(rf"(?<![\w]){word}(?![\w])", line)`.

**Strategy:** precompile a single alternation pattern at module level:

```python
_CONFIG_BOOL_RE = re.compile(r"(?<!\w)(?:true|false|null|yes|no|on|off)(?!\w)")
# Replace the loop with:
for m in _CONFIG_BOOL_RE.finditer(line):
    _emit(tokens, m.start(), m.end(), "constant")
```

**Tests:** existing config highlighting cases all green; add one boundary assertion that
`on/off/yes/no` match and `only` (inside a word) does not.

---

## Batch 2: Correctness & semantics

### S6 — Terminal emulator drops wide characters at the last column

> ✅ **Fixed (2026-09-24, SP2)**: [emulator.py](../../../yate/editor_term/emulator.py)
> when a wide character reaches the last column with DECAWM on: write an empty placeholder at the last
> column → `_index()` wraps immediately → place fully at col 0 of the new line (a wide character physically
> cannot fit into the last column, so it cannot defer wrapping like ASCII; the DECAWM-off path and the
> mid-line path behavior are unchanged). Guards: `test_wide_character_at_the_last_column_is_drawn_on_the_next_line`,
> `test_wide_character_at_the_bottom_margin_wraps_through_the_scrollback`,
> `test_wide_character_mid_line_placement_is_unchanged`; the existing
> `test_wide_character_at_the_last_column_arms_the_wrap` assertion still all green.

**Evidence:** [emulator.py:426-430](../../../yate/editor_term/emulator.py)
a wide character reaching the last column only sets the `autowrap` flag and returns; the character is not displayed.

**Strategy:** align with ASCII autowrap semantics — for a wide character at the last column:
drop a placeholder at the second-to-last column (or leave it pending per xterm behavior), then after
wrapping, render it fully at the start of the next line. Minimal approach: when a width-2 character is
at col==width-1, wrap first, then place normally at col 0 of the new line. Keep consistent with the
existing `autowrap` deferred-wrap mechanism (write first, wrap later).

**Tests:** add to `tests/test_terminal.py`: a `printf` sequence writes a wide
character (e.g. "中") at the end-of-line column, assert it appears at the first column of the next
line instead of being lost; mid-line wide character behavior unchanged.

### S4 — Explorer `create()` opens new file synchronously

> ✅ **Fixed (verified 2026-09-24, SP3)**: the explorer's `open_path` collaborator has been injected in
> async form at the wiring layer ([editor.py:156](../../../yate/editor.py), :214, and :1348 all use
> `open_path=self.open_path_later`), so the `self.open_path(target)` call site inside explorer.py is
> already in the correct form as-is; no change needed.

**Evidence:** [explorer.py:385-387](../../../yate/editor_view/explorer.py)
calls `self.open_path(target)` directly after creation.

**Strategy:** change to `self.open_path_later(target)`, consistent with the other open paths
(avoids synchronous LSP open / syntax loading inside tree event callbacks).

**Tests:** app-level case: create a new file in the explorer → assert a new tab opens with an empty
buffer (with `open_path_later` semantics, add `await pilot.pause()`).

### S5 — `_original_excepthook` captured at import time

> ✅ **Fixed (2026-09-24, SP5)**: [logs.py](../../../yate/logs.py) `CrashService.__init__`
> no longer touches `sys.excepthook` (initially `None`); capture is deferred to the first `install()`
> call; `uninstall()` restores the value at install time. Guard:
> `test_install_chains_to_and_restores_a_hook_installed_after_import`
> (fake custom hook → install → uninstall → restored to the fake hook).

**Evidence:** [logs.py:278-280](../../../yate/logs.py) `CrashService.__init__`
(at import time) captures `sys.excepthook`; if the host installed its own
hook before importing yate, chaining still works; but if someone replaces the hook after install(),
the restore overwrites theirs.

**Strategy:** defer capture to the first `install()` call; `uninstall()` restores
the value at install time. The constructor no longer touches `sys.excepthook`.

**Tests:** `tests/test_logs*`: fake a custom excepthook before install → install →
uninstall → assert it is restored to the fake hook rather than the system default.

### S7 — `fc-cache` uses `shell=True`

> ✅ **Fixed (2026-09-24, PR #13 review fix)**: [fonts.py:267-283](../../../yate/services/fonts.py)
> switched to list arguments (no shell, no redirection string), added `timeout=10`; failures log `log.debug`
> without interrupting installation. Guards: `test_install_unix_refreshes_the_cache_when_available`
> (asserts `"shell" not in kwargs`),
> `test_install_unix_survives_a_failing_cache_refresh` (timeout / OSError variants).
> The original plan below is archived.

**Evidence:** [fonts.py:265-272](../../../yate/services/fonts.py) with a Chinese comment
saying it is "equivalent to the original os.system".

**Strategy:** list arguments + explicit expansion, removing the shell dependency and redirection:

```python
subprocess.run(
    ["fc-cache", "-f", str(Path.home() / ".local" / "share" / "fonts")],
    check=False,
    stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL,
)
```

**Tests:** unit test monkeypatches `subprocess.run` asserting the argv list and kwargs
(Linux-only conditional skip).

### S10 — `_exit_code` semantics are ambiguous

> ✅ **Fixed (2026-09-24, SP2)**: [pty_proc.py](../../../yate/editor_term/pty_proc.py)
> added `ExitState = Union[int, Literal["running", "failed"]]` and a tri-state method
> `_exit_code_or_failed()`; the public `_exit_code()` became a compatibility wrapper (the `Optional[int]`
> signature is unchanged, call sites keep the original calls). Calibration: the "L533 status bar
> polling" mentioned in the plan is actually an exit code query at the end of `read_loop`
> (no polling loop); handled as "public signature unchanged, adopt as needed". Guards: one tri-state
> case each for ConPTY (running / code=7 / pseudo-handle failed, Windows-only skip; in testing `-1`
> actually succeeds as the current process's pseudo-handle, so an off-table handle is used instead with
> a comment explaining it).

**Evidence:** [pty_proc.py:557-566](../../../yate/editor_term/pty_proc.py)
both `STILL_ACTIVE` and API failure return `None`.

**Strategy:** separate the two states — change the `Optional[int]` return to
`Optional[int]` plus a separate `is_running()` query, or a narrow type of
`Literal["running", "failed"] | int`. Minimal change: add
an internal `_exit_code_or_failed()` method distinguishing the tri-state, keep the public `exit_code`
compatible; call sites (the L533 status bar polling) adopt as needed.

**Tests:** one each on Windows/POSIX: live process → running; exited process → code;
invalid handle → failed.

### S25 — `position` in `segments.py` has two meanings

> ✅ **Fixed (2026-09-24, SP7)**: [segments.py](../../../tools/changelog/segments.py)
> the loop variable was renamed to `seg_index` (L102-114), the commit topological position `position` kept;
> a pure rename with zero behavior change, all 53 changelog cases green.

**Evidence:** [segments.py:102](../../../tools/changelog/segments.py) (segment index)
vs [segments.py:122](../../../tools/changelog/segments.py) (commit position).

**Strategy:** rename the loop variable to `seg_index` (L102-110), keep `position` at L122-127;
a pure rename with zero behavior change.

**Tests:** existing changelog tests all green is sufficient.

---

## Batch 3: Render-path redundancy (editor.py; repeated computation within a single render frame)

### S12 — `diagnostics_on_line` called twice per line

> ✅ **Fixed (2026-09-24, SP3)**: [editor.py](../../../yate/editor_view/editor.py)
> `render_line` queries `line_diags` once per row and passes it down to the gutter and
> `_diagnostic_underlines` (single-row rendering 2 calls → 1; landed per this item's fallback strategy
> — no per-frame hook exists at the widget layer). Guard:
> `test_render_line_queries_diagnostics_once_per_row` (including exactly 1 query per row of a
> multi-line diagnostic).

**Evidence:** the gutter ([editor.py:424-427](../../../yate/editor_view/editor.py))
and the underlines ([editor.py:571-590](../../../yate/editor_view/editor.py)) each query once.
*2026-09-24 verification: still present (editor.py:424 and :576); the existing Minor
"render_line queries LSP diagnostics twice per row" from the review.md 2026-09-24 review is the same
issue, tracked merged with this item.*

**Strategy:** compute once at the start of the render frame for the visible row range as a
`dict[int, list[Diagnostic]]` passed to both sites; or at minimum query once inside the row
rendering function and pass it down to the gutter as a parameter.

**Tests:** monkeypatch `diagnostics_on_line` with a counter, render 5 rows containing diagnostics,
assert call count ≤ row count.

### S13 — `_welcome_lines()` rebuilt every frame

> ✅ **Fixed (2026-09-24, SP3)**: [editor.py](../../../yate/editor_view/editor.py)
> `_welcome_lines` became an instance method cached by `(theme.name, vim_keys)` (calibration: the
> current implementation has a `(t, *, vim_keys)` signature with theme colors inlined in rows, so the
> cache key gains a theme dimension over the original strategy; otherwise theme switching would return
> stale colors). Guard: `test_welcome_rows_cached_per_theme_and_keymap` (same key returns the same
> object; changing key or theme rebuilds).

**Evidence:** [editor.py:495-510](../../../yate/editor_view/editor.py) no caching.

**Strategy:** cache the `tuple[str, ...]` keyed by `keymaps.active_name` (or the keymap object
id); return directly if the key is unchanged.

**Tests:** render welcome twice, assert the same object is returned; rebuild after switching keymap.

### S14 — Discarding a stale highlight result still forces a debounce window (rewritten 2026-09-24 per current code)

> ✅ **Fixed (2026-09-24, SP3)**: [editor.py](../../../yate/editor_view/editor.py)
> the discard branch appends `_schedule_highlight(0.0)` after `refresh()` to reschedule immediately,
> skipping the extra debounce window; the "old `_hl_tokens` keep coloring" anti-flash design is kept
> (cache not cleared), with a comment noting the exclusive worker group produces no concurrent tokenize.
> Guards:
> `test_discarded_highlight_pass_reschedules_immediately` (after an in-flight result expires and is
> discarded, reschedules immediately with `delay == 0.0`, not waiting 0.08s)
> + existing highlight cases such as `test_edit_keeps_colors_instead_of_flashing` all green.

**Evidence:** the implementation has been refactored (the original "set discard" path no longer
exists): dedup is now via `_hl_timer` (a Textual Timer) + `_hl_scheduled_key`
([editor.py:289-311](../../../yate/editor_view/editor.py)).
Stale results from in-flight workers are discarded at
[editor.py:345-349](../../../yate/editor_view/editor.py):
it only calls `refresh()` and returns; `_hl_scheduled_key` keeps the stale key and caches like
`_hl_tokens` are not cleared. The next render goes through the "version behind but same document"
branch of `_tokens_for` (L275-286) and reschedules with
`_HIGHLIGHT_DEBOUNCE_S` (0.08s) — even when there are no pending edits, an extra debounce
window must elapse before new tokens are available.

**Note:** "keeping old `_hl_tokens` coloring after discard" is **intentional design** (comment at
L113-115: avoids a full-screen white flash after edits). The original plan "clear the four cache
properties on discard" conflicts with that design and is **voided**.

**Strategy (revised):** the discard branch reschedules once immediately for the current state,
skipping the extra debounce window:

```python
if self.doc is not doc or buf.content_version != version:
    self.refresh()
    self._schedule_highlight(0.0)  # reschedule immediately: an expired discard should not pay another debounce window
    return
```

The worker group is already exclusive (`group="highlight"`); the discarded worker has finished,
so immediate rescheduling produces no concurrent tokenize.

**Tests:** existing highlight debounce cases all green; add one: force a doc switch so the in-flight
result is discarded, assert the new pass starts immediately (`_hl_scheduled_key` updated to the new
key, no 0.08s wait).

### S15 — `_cursor_anchor()` called 3+ times per render

> ✅ **Fixed (2026-09-24, SP3)**: [editor.py](../../../yate/editor_view/editor.py)
> `render_line` computes cursor/anchor once per row and passes them down to `_selection` and
> `_row_style_ranges` (3 calls → 1 per row, same pattern as S12). Guard:
> `test_render_line_computes_cursor_anchor_once_per_row`.

**Evidence:** [editor.py:151-158](../../../yate/editor_view/editor.py)
traverses the pane tree on every call; the render path calls it independently in multiple places.

**Strategy:** compute once at the render entry, store in a frame-local variable and pass down
(do it in the same batch as S12; identical pattern).

**Tests:** monkeypatch with a counter, assert a single frame calls it exactly once.

### S16 — Dead conditional branch in terminal.py

> ✅ **Fixed (2026-09-24, SP2)**: [terminal.py](../../../yate/editor_view/terminal.py)
> simplified to `cell.char`, deleting the identity branch; terminal rendering cases all green.

**Evidence:** [terminal.py:280](../../../yate/editor_view/terminal.py)
`cell.char if cell.char != " " else " "` is an identity.

**Strategy:** simplify to `cell.char`, delete the branch.

**Tests:** existing terminal rendering cases all green.

### S17 — `reconcile`'s redundant scroll restoration

> ✅ **Fixed (2026-09-24, SP3)**: [panes.py](../../../yate/editor_view/panes.py)
> the reconcile restore loop skips the focus leaf (all three callers split/close/only subsequently call
> `apply_doc(focus)` to restore the active leaf, so the duplication is only that one; inactive leaves
> have no follow-up, and their restoration is kept). The semantic difference is documented in
> [SP3](P1-subplans/code-review-fix-p1-editor-view-rendering-plan-c.md). Guard:
> `test_split_close_restores_scroll_for_focus_and_inactive_leaves` (call semantics of both restore
> paths + state retention + stable end-to-end).
> **Pre-existing product gap uncovered by the guard — fixed (2026-09-25)**: during mount (before the
> first layout), `scroll_to` is silently clamped back to the origin by Textual (`virtual_size=(0,0)`).
> The fix lands in [panes.py](../../../yate/editor_view/panes.py): added `PaneHost.restore_scroll`
> (retries until "landing in place" — offset equals the clamped target, not merely what the view
> measures; capped at 8 attempts; unmounting views stop the chain via is_mounted so an old view cannot
> write into a rebuilt one); the reconcile restore loop and `apply_doc` (when a host exists) both go
> through it. **Second completion (residual race caught during full verification the same day)**: in
> the one-cycle window where the view has measured but the deferred `_scroll_to` has not landed yet,
> `capture_active` still reads placeholder 0 and writes it back to ViewState — now registered via
> `PaneManager.pending_restores` (leaf id → view in flight), capture skips in-flight leaves
> (identity check prevents a new view mistakenly clearing an old one). Guard upgrade: removed the
> test-side compensating scroll, directly asserting `scroll_offset.y == saved` on both surviving pane
> widgets after close (was always 0 before the fix); spy counts changed to ≥1 due to retries;
> test_panes.py run 3 consecutive times without flakiness.

**Evidence:** [panes.py:461-467](../../../yate/editor_view/panes.py) after reconcile rebuilds,
it restores scroll for **all leaves**; whereas [apply_doc](../../../yate/editor_view/panes.py#L160-L178)
in the call chain (L175-178) already restored scroll for the active leaf.
*2026-09-24 verification: the two sides' semantics do overlap — reconcile does a full restore for
structural changes, apply_doc restores only the active leaf for tab switches; the duplicated part is
the "active leaf" one.*

**Strategy:** reconcile's restore loop skips the active leaf about to be focused
(`if leaf is focus: continue`), keeping restoration for inactive leaves; or converge to one side —
decide per the call graph at implementation time. **Before implementing, write down the
difference between the two clearly first.**

**Tests:** split scenario: split → close one half → assert the remaining leaf's scroll position is kept.

---

## Batch 4: Test hygiene

### S20 — 30-second sleep subprocess

> ✅ **Fixed (2026-09-24, SP6)**: [test_lsp.py](../../../tests/test_lsp.py)
> `time.sleep(30)` → `time.sleep(2)` self-terminating script; the STARTING wait cap narrowed to 1.5s,
> `wait_for(proc.wait(), 4.0)`; the cleanup-failure path's exposure window narrowed from 30s to ~2s
> (the target case measured 0.23s in practice).

**Evidence:** [test_lsp.py:847](../../../tests/test_lsp.py)
`args=["-c", "import time; time.sleep(30)"]`.

**Strategy:** switch to a self-terminating script `import time; time.sleep(2)` + narrow the test
assertion cap; or use an event file for self-deletion. The cleanup-failure path is already tested;
shortening the exposure window is enough.

### S21 — Hardcoded version `"0.2.4"`

> ✅ **Fixed (2026-09-24, SP6)**: [test_theme_palettes.py](../../../tests/test_theme_palettes.py)
> changed to `re.fullmatch(r"\d+\.\d+\.\d+", yate.__version__)` + non-empty validation, decoupled from
> releases; `test_pyproject_keeps_the_single_dynamic_version_source` retained.

**Evidence:** [test_theme_palettes.py:271](../../../tests/test_theme_palettes.py).

**Strategy:** switch to a semver parsing assertion (`re.fullmatch(r"\d+\.\d+\.\d+", ...)` +
non-empty validation), decoupled from releases; keep `test_pyproject_keeps_the_single_dynamic_version_source`.

### S23 — `--limit` untested

> ✅ **Fixed (2026-09-24, SP7)**: guards `test_generate_limit_1_keeps_only_the_newest_commit`
> (also asserting both `read_commits` calls forward limit=1),
> `test_generate_limit_zero_and_negative_forwarded_verbatim` (behavior pinned by testing: `limit=0` →
> empty-entry document, `limit=-1` → all entries, git log -n semantics, commented).

**Strategy:** add two cases in `tests/test_changelog_tool.py`: `--limit 1` yields only the newest
1 commit; `--limit 0` / negative behavior pinned per the implementation (error or empty output).

### S28 — Tests deep-access private highlight attributes

> ✅ **Fixed (2026-09-24, SP3)**: [editor.py](../../../yate/editor_view/editor.py)
> added a public `highlight_probe()` (a `HighlightProbe` frozen dataclass read-only snapshot containing
> tokens/doc/version/filetype/scheduled_key/timer) and a public `tokens_for(row)`;
> all 30 private accesses in [test_app_textual.py](../../../tests/test_app_textual.py) migrated to the
> probe, and `cast(Any, editor)` deleted. No Protocol (compliant with R2).

**Evidence:** [test_app_textual.py:204-314](../../../tests/test_app_textual.py)
directly asserts `_hl_tokens` etc.

**Strategy:** **do not introduce a Protocol** (architecture rule R2 forbids it). Add a public
read-only probe method in `editor_view/editor.py` (e.g. `highlight_probe() -> tuple[...]` returning
a frozen dataclass), and have tests go through the probe; or, as a fallback, converge into a single
`_hl_state()` debug entry. Choose one at implementation time; prefer the former.

### S29 — `_FakeApp` does not implement all hooks

> ✅ **Fixed (2026-09-24, SP6)**: [test_editor_core.py](../../../tests/test_editor_core.py)
> `_FakeApp` gained `__getattr__` (non-underscore names return call-recording no-ops; `_`/dunder raise
> AttributeError to prevent recursion), with the docstring noting "new actions default to no-op";
> guards: an unimplemented hook is callable and recorded, `_private` still raises AttributeError.

**Evidence:** [test_editor_core.py:394-406](../../../tests/test_editor_core.py)
a minimal stand-in; new actions raise AttributeError when unimplemented.

**Strategy:** `__getattr__` returns call-recording no-ops (tests can assert they were called), with
the docstring noting "new actions default to no-op"; more evolution-resistant than adding methods one
by one.

### S42 — Stale comment contradicts implemented behavior (added by 2026-09-24 review)

> ✅ **Fixed (2026-09-24, SP3)**: the comment was corrected to "the save itself is atomic (temp file +
> `os.replace`, encoding happens before writing to disk)", and a new assertion
> `target.read_bytes() == "café".encode("cp1252")` was added to pin the on-disk bytes being intact.

**Evidence:** [test_app_textual.py:3781-3786](../../../tests/test_app_textual.py)
the comment still calls the atomic write a "separate hardening change", though it is already implemented.

**Strategy:** update the comment and add an assertion that the on-disk bytes are intact.

### S43 — `except BaseException:` missing a rationale comment (added by 2026-09-24 review)

> ✅ **Fixed (2026-09-24, SP2)**: [pty_proc.py:78](../../../yate/editor_term/pty_proc.py)
> a rationale comment was added (re-raise does not swallow the exception; settle only ensures shutdown
> does not block forever). The observation item (a similar broad catch inside `_ConPty.spawn` at :501)
> **was handled the same day**: rationale comment added (re-raise cleans up ConPTY/pipe handles; no
> failure path leaks).

**Evidence:** [pty_proc.py:78](../../../yate/editor_term/pty_proc.py) other broad catches in the same
file all have rationale comments; this one was missed (the `document.py` side was already fixed;
re-raise does not swallow exceptions — purely style compliance).

**Strategy:** add a one-line rationale comment.

---

## Batch 5: Tooling

### S22 — `generate()` uses `date.today()`

> ✅ **Fixed (2026-09-24, SP7)**: [changelog/cli.py](../../../tools/changelog/cli.py)
> `generate(..., date: Optional[str] = None)` + CLI `--date YYYY-MM-DD`; falls back to
> `today()` when not given (behavior unchanged). Guards: `test_generate_date_option_stamps_generated_notes`,
> `test_generate_cli_date_flag_is_honored`.

**Evidence:** [cli.py:92](../../../tools/changelog/cli.py).

**Strategy:** `generate(..., date: str | None = None)`; CLI adds `--date YYYY-MM-DD`;
keep `today()` when not given.

**Tests:** pass `--date` and assert the output section header date; without it, fall back to today.

### S27 — `files_dirty` leading-space paths

> ✅ **Fixed (2026-09-24, SP7)**: [release/cli.py](../../../tools/release/cli.py)
> `files_dirty` switched to NUL-delimited parsing via `git status --porcelain -z` (paths verbatim, no
> longer through strip/quote rules; R/C records consume the second NUL field, with new paths measured
> to come first), return signature unchanged. Guards:
> `test_files_dirty_returns_verbatim_paths_from_a_real_repo` (leading-space/inner-space/Chinese file
> names through a real temp repo),
> `test_files_dirty_consumes_z_rename_records_and_keeps_quotes` (Windows cannot create filenames
> containing `"`, so quoted paths are equivalently covered at the parsing layer via canned `-z` output,
> with a comment explaining it).

**Evidence:** [cli.py:63-75](../../../tools/release/cli.py)
`line[3:].strip().strip('"')` — porcelain's quoting rules for paths with spaces are handled crudely.

**Strategy:** switch to `git status --porcelain -z` (NUL-delimited, no quote ambiguity) parsing;
keep the return signature unchanged.

**Tests:** create dirty files with space/quote names in a temp repo, assert files_dirty
returns exact paths.

### S11 (wrap-up) — `walk_files` recursion depth

> ✅ **Fixed (2026-09-24, SP5)**: [workspace.py](../../../yate/services/workspace.py)
> both `walk_files` and `visible_tree` switched to explicit-stack iteration, strictly preserving the
> original DFS pre-order (directories first, `name.lower()`; all order assertions in
> `test_workspace_filter` green); `visible_tree` gained the same symlink-cycle protection as
> `walk_files`. Guards: a 1500-level deep chain does not blow up (long paths not enabled on Windows;
> constructed via the same seam as the existing unreadable-directory test using a synthetic virtual
> chain — the old recursion hit RecursionError while the new implementation passes; runnable
> cross-platform) + real symlink cycle cases.

**Evidence (updated 2026-09-24):** [workspace.py:252](../../../yate/services/workspace.py) is still
nested-recursive `walk()`; symlink cycles are already guarded (L244-248). The new `limit: int = 5000`
parameter only caps the **total file count**, not recursion depth, so the `RecursionError` risk for
extremely deep directories (>1000 levels) is unchanged.
[visible_tree](../../../yate/services/workspace.py#L255-L272) (L255-272) is also recursive and has
**no** symlink-cycle protection (an existing item from the review.md 2026-09-24 review); included in
this item's rework.

**Strategy:** switch to explicit-stack iteration (preserving current sort semantics: directories
first, name.lower()); change `visible_tree` to iteration in the same batch and add the same
symlink-cycle protection as `walk_files`.
**Note**: when switching to iteration, the per-level ordering must exactly match the
current test baseline (`test_workspace_filter` has order assertions).

**Tests:** existing cases all green + a newly added 1500-level deep-chain directory (temp-built) does
not blow up + expanding a symlink pointing to an ancestor does not overflow the stack.

---

## Batch 6: Additions from the 2026-09-23 / 2026-09-24 reviews (correctness & semantics)

> Source: added during the 2026-09-24 status re-verification of
> [review.md](../../reviews/2026-09-16-full-review.md) — items **still unfixed** in "incidental
> findings from the completion-popup key-letthrough fix (2026-09-23)", "smoke test scenario
> investigation (2026-09-23)", the leftovers of "PR #13 review fixes (2026-09-24)", the existing Minor
> and Suggestion items of "full code review (2026-09-24)", and "re-review addendum (logs.py)
> (2026-09-24)".
> Low-impact / pure-cleanup items from the same sources go to
> [P2](code-review-fix-nice-to-have-plan-c.md) (N18–N31).

### S30 — After Esc closes the completion popup, an in-flight worker re-displays it

> ✅ **Fixed (2026-09-24, SP4)**: [completion.py](../../../yate/completion.py)
> tri-state flags (`_dismissed` / `_scheduled_open` / `_inflight_open`): `close()` records dismissed;
> `schedule()` (active input) re-arms; a non-manual `request()` gives up when dismissed or when "open at
> scheduling time but closed before firing"; `_stale()` gained an in-flight-close suppression clause.
> Calibration: re-verification found the Esc branch calls `popup.close()` directly at the widget level
> in editor.py **without going through the controller**, so `_dismissed` alone cannot cover that
> scenario; hence combined with `is_open` differential detection (`_scheduled_open` + `_inflight_open`).
> The `schedule()` guarded re-query in `after_editor_key` is preserved and untouched. Guards:
> `test_esc_keeps_the_popup_closed_until_retriggered` (Esc → advance debounce and worker → stays closed
> → Ctrl+Space restores), plus 3 more covering debounce suppression and gated LSP stub in-flight
> suppression.

**Evidence:** [completion.py:128](../../../yate/completion.py) `popup.close()` only changes popup
state and does not cancel queued requests; `_stale()`
([completion.py:202-219](../../../yate/completion.py))
only compares document / line / column / prefix and mount state, without checking "the user has
explicitly dismissed"; after the worker lands it still calls
`popup.show()` (measured: the popup reappears ~0.1s after Esc — UX jitter).

**Strategy:** on dismissal record a "user dismissed" flag (or increment a generation / cancel the
in-flight worker), checked by both `_worker` and `_stale()`; clear it when the user actively triggers
again (`Ctrl+Space`, or keeps typing so the prefix changes). Distinguish from `schedule()` in
`after_editor_key`: the latter is a guarded re-query on the active-input path and should be kept.

**Tests:** pilot case: popup open → Esc → advance debounce and worker landing → assert
`is_open` stays False; then press `Ctrl+Space` → the popup returns.

### S31 — vim operator deletes (`dw` / `d$`) do not write the register

> ✅ **Fixed (2026-09-24, SP4)**: [vim.py](../../../yate/keymaps/vim.py)
> the delete branch captures the `buf.delete_selection()` return value and writes `buf.register`
> (consistent with the visual path). Guards: `dw`→`p` pastes the deleted word, `yy`→`d$` register gets
> replaced — 3 cases total.

**Evidence:** [vim.py:477-490](../../../yate/keymaps/vim.py) the `buf.delete_selection()`
return value is discarded and that method does not set the register itself; compare the visual path
(L217-219) which explicitly writes
`buf.register`. Repro: `yy` → move → `dw` → `p` pastes the old line. Existing defect.

**Strategy:** consistent with the visual path, capture the return value and write `buf.register`.

**Tests:** `yy` → move → `dw` → `p` assert the deleted text pastes; `dw` → `p` assert the deleted word pastes.

### S32 — After PTY startup failure the terminal stays blank forever and cannot revive

> ✅ **Fixed (2026-09-24, SP2)**: [terminal.py](../../../yate/editor_view/terminal.py)
> `await proc.start(...)` is wrapped in `try/except Exception`; the failure branch resets `proc=None`,
> sets `dead=True` and re-raises (the revive branch becomes reachable; BaseException is deliberately
> not caught — on cancellation, the reference to the child process already created by the spawn thread
> is kept for `shutdown()` to reap). Guard:
> `test_spawn_failure_marks_the_view_dead_and_revivable` (factory raises → dead and not
> started → a second start succeeds; the revive path is reachable end to end).

**Evidence:** [terminal.py:104-121](../../../yate/editor_view/terminal.py) `self.proc = proc`
is assigned **before** `await proc.start()`; a spawn failure only settles the future without calling
`_on_exit`, so `dead` stays False → `started` stays True → the revive branch never fires; only an app
restart helps. Existing defect.

**Strategy:** the `spawn_shell` failure branch resets `proc=None` / `dead=True`, letting the panel
return to a revivable state.

**Tests:** monkeypatch spawn to raise → assert the panel enters the dead state and the revive path is reachable.

### S33 — Failed extension modules linger in `sys.modules`

> ✅ **Fixed (2026-09-24, SP5)**: [extensions.py](../../../yate/services/extensions.py)
> the except branch does `sys.modules.pop(mod_name, None)` before logging the error. Guard:
> an extension that raises on import → the module name is absent from `sys.modules`.

**Evidence:** [extensions.py:389-423](../../../yate/services/extensions.py) after `exec_module`
raises, no cleanup happens; a half-initialized module can be hit by later imports. Existing defect.

**Strategy:** the except branch does `sys.modules.pop(module_name, None)` before logging the error.

**Tests:** build an extension that raises on import → assert the module name is absent from `sys.modules`.

### S34 — `bind_key` with a misspelled keymap name silently no-ops

> ✅ **Fixed (2026-09-24, SP5)**: [extensions.py](../../../yate/services/extensions.py)
> on a miss, `log.warning` lists the available keymap names. Guard: nonexistent name → warning emitted
> and no exception (captured by its own handler — the `yate` root logger has `propagate=False`, so
> caplog cannot see it).

**Evidence:** [extensions.py:290-301](../../../yate/services/extensions.py)
when `keymaps.get(target)` returns None it is skipped silently, with no hint at all. Existing defect.

**Strategy:** on a miss, `log.warning` (or write a hint to `api.message`), listing available keymap names.

**Tests:** call with a nonexistent keymap name → assert a warning appears and no exception is raised.

### S35 — `dg` / `yg` with an empty motion still report "deleted" / "yanked"

> ✅ **Fixed (2026-09-24, SP4)**: [vim.py](../../../yate/keymaps/vim.py)
> the operator-pending state excludes `"g"` (`gg` is a positional jump), falling into the existing
> unknown-motion discard path. Guards: after `dg`/`yg` there are no messages and buffer and register are
> unchanged (verified `yg` would previously mistakenly write the whole line into the register via the
> `yank_selection()` else branch).

**Evidence:** [vim.py:303-321](../../../yate/keymaps/vim.py) `"g"` is not excluded from operator
motions — `gg` is a positional jump, not an operator range, yet an empty motion still reports
deleted / yanked.

**Strategy:** exclude `"g"` from the operator-pending state.

**Tests:** after `dg` / `yg` assert no deleted/yanked message and the buffer is unchanged.

### S36 — Crash report / trace log filenames collide within the same second

> ✅ **Fixed (2026-09-24, SP5)**: [logs.py](../../../yate/logs.py) both `build_err_path` and trace
> filenames append a pid suffix (`crash-YYYYMMDD-HHMMSS-<pid>.err`; likewise for trace).
> Guard: monkeypatch `os.getpid` (111/222), call `build_err_path` twice in the same second, assert the
> paths differ. Side effect note: two existing assertions in test_crash.py (filename literal and regex)
> had pinned the very collision defect being fixed; they were updated in sync to pid-containing
> equivalents (the only change beyond the "add cases only" mandate, prioritized as part of the fix).

**Evidence:** [logs.py:396-401](../../../yate/logs.py) `build_err_path` uses second-granularity
timestamps, and L319 opens with mode `"w"`;
[logs.py:522-523](../../../yate/logs.py) trace naming is likewise second-granularity
(`mode="a"` only interleaves, not overwrite). Two processes starting in the same second: the latter
truncates the former's header, crash reports destroy each other, and trace session headers interleave
into one file. Existing issue; the scenario is real when multiple instances share a data directory.

**Strategy:** append pid to the filename (`crash-YYYYMMDD-HHMMSS-<pid>.err`) or switch to
microsecond-precision timestamps; same for trace.

**Tests:** fix the clock (monkeypatch) and call `build_err_path` twice at the same instant, assert the paths differ.

### S37 — `_last_selected` dangles after deleting the last selected item

> ✅ **Fixed (2026-09-24, SP3)**: [explorer.py](../../../yate/editor_view/explorer.py)
> `_last_selected = None` when `_restore_cursor` misses. Guard:
> `test_restore_cursor_forgets_vanished_selection`.

**Evidence:** [explorer.py:107,119-123](../../../yate/editor_view/explorer.py)
`_restore_cursor` does not clear to `None` on a miss.

**Strategy:** `_last_selected = None` on a miss.

**Tests:** select the last item → delete → assert `_last_selected is None`.

### S38 — `KeymapSet` with an empty dict raises a bare `StopIteration`

> ✅ **Fixed (2026-09-24, SP4)**: [registry.py](../../../yate/keymaps/registry.py)
> an empty registry explicitly raises `ValueError("no keymaps registered")`. Guards:
> two cases with `pytest.raises(ValueError)` on an empty registry.

**Evidence:** [keymaps/registry.py:19-21](../../../yate/keymaps/registry.py)
`next(...)` without a default raises a bare `StopIteration` on an empty registry, which is hard to locate.

**Strategy:** explicitly `raise ValueError("no keymaps registered")`.

**Tests:** calling with an empty registry asserts `pytest.raises(ValueError)`.

### S39 — A symlink redirect can change the trust target (plan must be decided first)

> ✅ **Fixed (2026-09-24, SP5, minimal hardening — user decision)**: [trust.py](../../../yate/services/trust.py)
> added `_has_symlink_component()`; `trust_workspace` rejects entries containing symlink components
> before writing (`log.warning` + not persisted); the store only accepts link-free resolved roots written
> by yate itself; the read-side normalization
> (`test_startup_treats_a_literal_symlink_entry_as_its_resolved_root`) remains untouched and all green.
> Guards: a symlinked root is rejected by `:trust`; after redirection a restart is not trusted and
> requires a new `:trust`.
> **Leftover observation item (handled the same day)**: `trust_workspace` now returns `bool`
> (rejected=False); [editor.py](../../../yate/editor.py) shows an error message on a rejected `:trust`
> and **aborts loading extensions**, no longer showing the misleading "trusted ...";
> guards: `test_trust_refuses_a_symlinked_root` gained an `is False` assertion, and the roundtrip gained
> an `is True` assertion.

**Evidence:** [trust.py](../../../yate/services/trust.py) trust is matched by "the path resolved at
read time": when an entry in the store is itself a symlink path, once the link is redirected, the new
target is trusted **without re-running `:trust`**. Source: an incidental finding from the PR #13
review; the change surface exceeded that round, left unfixed.

**Strategy:** a thorough fix requires changing the storage policy (persist real paths / inode
verification / reject symlink paths at `:trust` write time), **decide the plan before
implementing**; the short-term minimal hardening is to resolve and reject symlink entries before
`:trust` writes. Note that the existing
`test_startup_treats_a_literal_symlink_entry_as_its_resolved_root`
pins the normalization behavior "a literal symlink entry is equivalent to its resolved root"; any plan
change must adjust this in sync.

**Tests:** add guards per the final plan (a symlink redirect must require a fresh `:trust`).

---

## Batch 7: Additions from the 2026-09-24 review (rendering / performance)

### S40 — Document search re-renders all block widgets on every keystroke, no debounce

> ✅ **Fixed (2026-09-24, SP3)**: [manual.py](../../../yate/editor_view/manual.py)
> search switched to trailing-edge debounce (`_SEARCH_DEBOUNCE_S = 0.12`,
> `asyncio.get_running_loop().call_later`, queries merged during the window); Enter commit flushes
> first to preserve hit semantics, and the callback carries an `is_mounted` guard to prevent crashing
> on an already-closed screen. Guards: `test_doc_search_debounce_merges_rapid_typing` (4 keystrokes
> merged into <4 `_run_search` calls, final query correct)
> + `test_doc_search_enter_flushes_pending_query_immediately`.

**Evidence:** [manual.py:341-379](../../../yate/editor_view/manual.py) rebuilds all
block widgets on every keystroke; large documents stutter while typing. Existing defect.

**Strategy:** follow `EditorView._HIGHLIGHT_DEBOUNCE_S` using
`asyncio.get_running_loop().call_later` to debounce, merging queries during the window before rebuilding.

**Tests:** pilot types multiple characters in a row, monkeypatch the rebuild function with a counter,
assert the call count is less than the keystroke count and the final content is correct.

### S41 — Dirty state: every `modified` query does O(N) tuple allocation

> ✅ **Fixed (2026-09-24, SP6)**: [document.py](../../../yate/editor_core/document.py)
> `modified` memoizes on the `content_edits` count (returns the cache directly when the count is
> unchanged; recomputes and refreshes only when the count advances or undo rolls back), and `save()`
> invalidates the cache at the end (baseline moves to prevent a stale True). Guard:
> `test_modified_memo_stays_correct_across_save_and_undo` (save invalidation + recompute across undo
> + redo round trip); the known edge (`mark_content_changed` with out-of-band interleaving rolling back
> to the same count) is isomorphic to the pre-change fast path and introduces no new risk class.

**Evidence:** [document.py:86-88](../../../yate/editor_core/document.py) the status bar queries on
every keystroke; the fallback path builds line tuples for comparison; the code comment already
acknowledges this trade-off.

**Strategy:** cache the last verdict keyed by `content_edits` (return the cached boolean directly when
the edit count is unchanged; recompute and refresh the cache only when the count changes).

**Tests:** existing modified / undo / redo cases all green; add one assertion of verdict correctness
across undo.
