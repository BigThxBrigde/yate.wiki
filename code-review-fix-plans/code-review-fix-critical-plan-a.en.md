# P0 Critical Fix Plan

> Source: Critical section of the 2026-09-16 review in [review.md](../../reviews/2026-09-16-full-review.md)
> (the 7 items still outstanding after the 2026-09-23 recheck).
> Ordered by risk: data/usability corruption (1–3) → interaction defects (4–5) → toolchain (6–7).
> Each item includes current-state evidence, root cause, fix strategy, and test plan.
>
> **2026-09-24 status recheck** (verified item by item against current code): C1 / C2 were fixed with
> commits `e5a3001` / `dc1f3ac`, and C6 / C7 were landed the same day (each item carries a
> "✅ Fixed" note with the actual landing point). Together with the earlier C3 / C4 / C5,
> **all 7 P0 items are now cleared**.
>
> Unified gates: `python -m pyright yate/ tests/ tools/` with zero diagnostics; `pytest tests/ -q` all green;
> **`python -m tools.smoke_test run --fail-only` with all scenarios passing (exit 0) — the smoke run must
> be all green as the final step of each batch's verification, otherwise the batch does not count as done**;
> architecture boundaries follow R1–R11 of `architecture-boundaries.md` (no new Protocol / TYPE_CHECKING).

---

## C1 — LSP `_read_loop` does not catch all exceptions; requests hang forever

> ✅ **Fixed (2026-09-24, commit `e5a3001`)**: [client.py:429-465](../../../yate/editor_lsp/client.py)
> extracted the failure finalization into `_fail_pending()` (sets the error message, calls `set_exception`
> on all pending futures and clears them); `_read_loop` gained an `except Exception` fallback
> (`log.exception` + fail pending) and, in a `finally` block, uniformly sets `FAILED` for any non-STOPPED
> exit; `start_request` rejects new requests outright in the FAILED state (subsequent `request()` calls
> fail immediately instead of hanging), consistent with this plan's strategy. Guard:
> `test_malformed_frame_marks_failed_and_fails_requests` (a malformed frame triggering a
> `LspProtocolError` outside the whitelist → state FAILED, the pending `request()` ends with an
> exception, and subsequent `request()` calls fail immediately). The original plan below is archived.

**File:** [yate/editor_lsp/client.py:419-435](../../../yate/editor_lsp/client.py)

**Current-state evidence:** `_read_loop` only catches `asyncio.CancelledError` and
`(LspError, ConnectionError, EOFError)`; after catching, it can already set `FAILED` and call
`set_exception` on pending futures. But other exceptions such as `ValueError`, `AttributeError`,
or malformed in-memory frames escape the loop directly; `read_task` dies silently, the client state
stays at `READY` (state is only updated in the three caught branches), and the `await future` in
`request()` hangs forever.

**Root cause:** the exception whitelist does not match the invariant that "any transport-layer failure
must be converted into connection invalidation" — the whitelist covers known exceptions, but missing an
unknown exception costs an entire hung session.

**Fix strategy:** extract the "failure finalization" into a dedicated method; any non-cancellation
exception goes through it uniformly:

```python
async def _read_loop(self) -> None:
    try:
        while True:
            ...  # original loop body
    except asyncio.CancelledError:
        raise
    except (LspError, ConnectionError, EOFError) as exc:
        self._fail_pending(exc)          # extracted existing logic
    except Exception as exc:             # noqa: BLE001 - transport-layer fallback
        log.exception("LSP read loop crashed (%s)", self.config.name)
        self._fail_pending(exc)
    finally:
        self._set_state(ServerState.FAILED)  # invalidated regardless of exit path
```

`_fail_pending(exc)`: calls `set_exception` on all futures in `_pending` and clears it; the `finally`
fallback keeps the state machine and the future table consistent.

**Test:** new case — feed the transport a malformed byte sequence that triggers a non-whitelisted
exception (e.g. construct a frame that makes the parser raise `ValueError`); assert:
`client.state is FAILED`; the pending `request()` ends with an exception rather than hanging;
subsequent `request()` calls fail immediately.

---

## C2 — LSP `register_server` cancels the old task and races with `_starting` cleanup

> ✅ **Fixed (2026-09-24, commit `dc1f3ac`)**: [manager.py:227-235](../../../yate/editor_lsp/manager.py)
> changed the finalization in `ensure_client` to a conditional pop (`if self._starting.get(key) is task`)
> — "whoever tracks it cleans it up"; cleanup on the cancelled path is still done by the synchronous
> filtering in `register_server`, consistent with this plan's strategy. Guard:
> `test_register_replace_race_keeps_new_starting_task_tracked` (mid-startup `register_server` replaces
> the config of a slow-starting server with the same name: the old task is cancelled, the new task's
> `_starting` entry is not popped by the old task's finalization, and concurrent `ensure_client` calls
> produce only one client). The original plan below is archived.

**File:** [yate/editor_lsp/manager.py:105-108](../../../yate/editor_lsp/manager.py),
[manager.py:225-230](../../../yate/editor_lsp/manager.py)

**Current-state evidence:** when `register_server` replaces a config, it cancels the old startup task
by key and synchronously filters `_starting`; meanwhile the
`finally: self._starting.pop(key, None)` in `ensure_client` (L224-229) has no identity check.

**Root cause:** after the old task is `cancel()`ed, the `finally` of the caller that is
`await`ing the task later executes `pop(key)` — by that time the key holds the
**new** task; popping it removes tracking of the new task, and a third concurrent
caller would start a duplicate process again.

**Fix strategy:** conditional pop (identity check) at both places:

```python
# finalization in ensure_client / _start_client
finally:
    if self._starting.get(key) is task:
        self._starting.pop(key, None)
```

Cleanup on the cancelled path is already handled by the synchronous filtering in `register_server`;
the conditional pop guarantees "whoever tracks it cleans it up".

**Test:** new race case — start a slow-starting server (its startup function contains an
`await asyncio.sleep(...)` that can be interrupted), call `register_server` mid-startup to replace
the config of the same name; assert: the old task is cancelled, the new task's `_starting` entry is
not popped by the old task's finalization, and concurrent `ensure_client` calls produce only one client.

---

## C3 — `replace_all` does not clamp the cursor after batch replacement

> ✅ **Fixed (verified 2026-09-24)**: [search.py:143-151](../../../yate/editor_core/search.py) clamps the
> cursor with `min(col, len(line))` after the replacement loop and before recording undo, consistent with
> this plan's strategy; the guard is the smoke harness's global `invariant:cursor_col` (validates the
> cursor stays within the line in every scenario). There is no dedicated unit test yet; when implementing
> C3-related changes, a case for "cursor stays within the line after replace_all shortens it" can be added
> along the way. The original plan below is archived.

**File:** [yate/editor_core/search.py:118-145](../../../yate/editor_core/search.py)

**Current-state evidence:** after the replacement loop, only `buffer.anchor = None` is set and undo
committed, with no `min(c, len(line))` clamp; after lines become shorter, the cursor column goes
out of bounds.

**Root cause:** line-by-line replacement changes line lengths but only maintains match positions
without writing the cursor back.

**Fix strategy:** after the loop, clamp the cursor (and the anchor, if a selection exists):

```python
r, c = buffer.cursor
buffer.cursor = (r, min(c, len(buffer.lines[r])))
```

**Test:** construct three lines of `"abcabc"`, place the cursor at end of line, run
`replace_all("abc", "")`; assert `buffer.cursor` stays within the line (`(0, 0)`). Also test the
scenario where the replacement makes the line longer, to ensure the cursor does not move backward.

---

## C4 — Completion popup swallows all keystrokes while open (including Ctrl+S / Ctrl+Z)

> ✅ **Fixed (2026-09-23, commit `bbeb5f6`)**: direction matches the plan (whitelist inversion), but the
> landing point differs — the popup branch now lives in [editor.py:576-590](../../../yate/editor.py)
> (`Editor.handle_key`) and only consumes `tab` / `enter` / `up` / `down` / `escape`; other keys are no
> longer consumed and fall through to the normal dispatch chain (no separate `_dispatch_behind_popup`
> was introduced). Guards: `test_completion_popup_keeps_typing_and_filters`,
> smoke `regress_completion_popup_keys` / `regress_completion_staleness`. The original plan below is archived.

**File:** [yate/editor.py:552-564](../../../yate/editor.py)

**Current-state evidence:** after the `popup.is_open` branch handles tab/enter/up/down/escape,
**all other keys** unconditionally `return True` — save, undo, and movement are all swallowed.

**Root cause:** the branch semantics were written as "consume everything while the popup is open",
whereas the real requirement is "the popup owns a few navigation keys, everything else dispatches
normally".

**Fix strategy (minimal change, invert the whitelist):** the popup consumes only the keys it owns;
the rest fall into the normal dispatch chain (keymap → raw dispatch; typing still refreshes
completions via `after_editor_key`, behavior unchanged):

```python
if popup.is_open:
    if event.key in ("tab", "enter"):
        self.accept_completion()
    elif event.key == "up":
        popup.select_prev()
    elif event.key == "down":
        popup.select_next()
    elif event.key == "escape":
        popup.close()
    else:
        # Keys not owned by the popup (ctrl+s save, ctrl+z undo, movement, etc.) dispatch normally
        return self._dispatch_behind_popup(event)
    return True
```

`_dispatch_behind_popup` reuses the existing dispatch logic (chord → prompt → raw);
do not adopt the "hardcoded ctrl+s/ctrl+z passthrough set" approach — the key table changes with
the keymap, and inverting the whitelist eliminates omissions at the root.

**Test:** with the popup open, press ctrl+s → the document is saved and the popup survives; press
ctrl+z → undo works; press a normal character → insertion happens and completions refresh;
tab/enter/up/down/escape behavior unchanged. Hook into the existing smoke `completion` scenario
with two extra assertions.

---

## C5 — Command palette CJK padding width misalignment

> ✅ **Fixed (2026-09-24)**: [palette.py:266-268](../../../yate/editor_view/palette.py) now uses
> `theme.cell_len(display)` for padding, with a comment explaining CJK double-cell width (also recorded
> in the review.md 2026-09-24 review Minor section). The original plan below is archived.

**File:** [yate/editor_view/palette.py:266](../../../yate/editor_view/palette.py)

**Current-state evidence:** the hint column padding uses `len(display)`; CJK characters occupy
2 cells, `len` undercounts and misaligns the right-side hint.

**Fix strategy:** the project already has a unified width helper (used in
[chrome.py](../../../yate/editor_view/chrome.py) and
[completion.py](../../../yate/editor_view/completion.py)):

```python
# Before:
pad = " " * max(1, width - len(display) - len(hint) - 2)
# After:
pad = " " * max(1, width - theme.cell_len(display) - theme.cell_len(hint) - 2)
```

Also audit the remaining `len()` calls involved in alignment within the same function and replace
them together.

**Test:** add a smoke palette scenario: register a command with a Chinese label (or directly assert
the hint column position in the SVG text lines), verifying that CJK items align their hint column
with ASCII items.

---

## C6 — Release tool hardcodes the `"master"` branch

> ✅ **Fixed (2026-09-24)**: [release/cli.py:188-201](../../../tools/release/cli.py) adds
> `_default_branch()` — detection via `git symbolic-ref refs/remotes/origin/HEAD`; on `GitError`
> (nonzero return code / no git / timeout) it returns None without guessing;
> [release/cli.py:262-267](../../../tools/release/cli.py) `release()` gains a `branch: Optional[str]`
> parameter; before push it uses `branch or _default_branch(repo)`, and if still None raises
> RuntimeError `cannot determine the default branch; pass --branch` (the plan's original `sys.exit`
> sketch landed as a semantically equivalent RuntimeError, going through main()'s existing error
> handling path); `main()` exposes `--branch`. Guards: four tests in `tests/test_release_tool.py`
> (origin/HEAD detection, returns None with no origin, aborts without pushing when undecidable,
> `--branch` passthrough). Ops note: this repo currently has no `origin/HEAD`; actual releases need
> `--branch master` or a prior `git remote set-head origin --auto`. The original plan below is archived.

**File:** [tools/release/cli.py:187-234](../../../tools/release/cli.py)

**Current-state evidence:** the end of the workflow hardcodes `git_push(repo, "master")` — on a repo
whose default branch is `main` or something else, bump/changelog/gate/tag all complete before the
failure occurs, the most expensive outcome.

**Fix strategy:** dynamic detection + explicit override (do not guess when detection fails):

```python
def _default_branch(repo: Path) -> Optional[str]:
    r = run_git(repo, "symbolic-ref", "refs/remotes/origin/HEAD")
    if r.returncode == 0:
        return r.stdout.strip().rsplit("/", 1)[-1] or None
    return None

# release():
branch = args.branch or _default_branch(repo)
if branch is None:
    sys.exit("cannot determine the default branch; pass --branch")
git_push(repo, branch)
```

`--branch` is also used for the push and any branch-dependent steps; if `symbolic-ref` fails
(bare repo / unusual config), exit with an error rather than falling back to guessing.

**Test:** unit test `_default_branch` (real temporary git repo: default branch, `--branch` override,
error path with no origin — three paths); if an e2e release-flow test exists, add a main-branch repo
variant.

---

## C7 — Changelog `check` / `zh-commit` ignore `--overrides`

> ✅ **Fixed (2026-09-24)**: [changelog/cli.py:270-294](../../../tools/changelog/cli.py)
> all three subcommand parsers (generate / check / zh-commit) expose `--overrides`
> (`type=Path, default=None`); main() uniformly computes
> `overrides = args.overrides or translations.DEFAULT_OVERRIDES_PATH` before dispatching and passes
> it to `generate` / `check` / `zh_commit`. Calibration: the original plan only named check / zh-commit
> (claiming generate worked); testing showed generate's parser likewise did not expose the parameter,
> so, per the review.md original item's wording "pass it consistently to all subcommand functions",
> it was filled in for all. Guards: `test_check_overrides_flag_is_honored`,
> `test_zh_commit_overrides_flag_writes_custom_file`,
> `test_generate_overrides_flag_renders_translations`. The original plan below is archived.

**File:** [tools/changelog/cli.py:267-299](../../../tools/changelog/cli.py)

**Current-state evidence:** at the function level, `check()` / `zh_commit()` already accept an
`overrides_path` parameter; but the CLI binding for the two subcommand parsers does not expose
`--overrides` and does not pass it at call time — `generate` works, while `check`/`zh-commit`
silently use the default.

**Fix strategy:** complete the parameter + pass it consistently:

```python
for sub in (check_parser, zh_commit_parser):
    sub.add_argument("--overrides", type=Path, default=None, ...)
# call site
overrides = args.overrides or DEFAULT_OVERRIDES_PATH
... check(..., overrides_path=overrides)
... zh_commit(..., overrides_path=overrides)
```

**Test:** add to `tests/test_changelog_tool.py`: `check --overrides` pointing to a custom file takes
effect (e.g. the error behavior on missing entries changes with overrides); likewise for
`zh-commit --overrides`.

---

## Suggested Execution Order (updated 2026-09-24: C1–C7 all complete)

1. ~~**C1 + C2 in the same batch**~~ (done: commits `e5a3001` / `dc1f3ac`, with guard tests, gates all green);
2. ~~**C6 + C7**~~ (done: release branch detection + changelog `--overrides` passthrough for all
   subcommands, guards in place, gates all green).
