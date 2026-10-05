# P0 Critical Fix Plan

> **Implementation status**: ✅ Implemented — 2026-10-05 full review: document self-description is consistent with code artifacts.

> Sorted by risk: data/availability corruption (1–3) → interaction defects (4–5) → toolchain (6–7).

> Each entry includes current-state evidence, root cause, fix strategy, and test plan.

>

> **2026-09-24 status review** (verified line by line against current code): C1 / C2 were fixed with commits `e5a3001` / `dc1f3ac`,

> C6 / C7 were also landed the same day (each entry annotated with "✅ Fixed" and its actual landing point). Together with the earlier C3 / C4 / C5,

> **all 7 P0 items are cleared**.

>

> Unified gate: `python -m pyright yate/ tests/ tools/` zero diagnostics; `pytest tests/ -q` all green;

> **`python -m tools.smoke_test run --fail-only` passes all scenarios (exit 0) — the last step of each batch's fix verification

> must be a fully green smoke run, otherwise that batch is not considered complete**;

> architecture boundaries per `architecture-boundaries.md` R1–R11 (no new Protocol / TYPE_CHECKING allowed).

---

## C1 — LSP `_read_loop` does not catch all exceptions, requests hang indefinitely

> ✅ **Fixed (2026-09-24, commit `e5a3001`)**: [client.py:429-465](../../../yate/editor_lsp/client.py)

> The failure teardown was extracted into `_fail_pending()` (sets error info, calls `set_exception` on all pending futures and clears them),

> `_read_loop` gained an `except Exception` catch-all (`log.exception` + fail pending) and a `finally`

> that uniformly sets `FAILED` on non-STOPPED exits; `start_request` now rejects new requests directly in the FAILED state (subsequent

> `request()` fails immediately instead of hanging), consistent with this plan's strategy. Guard:

> `test_malformed_frame_marks_failed_and_fails_requests` (a malformed frame triggers an `LspProtocolError` outside the whitelist

> → state FAILED, pending `request()` ends with an exception, subsequent `request()` fails immediately).

> The original plan is archived below.

**File:** [yate/editor_lsp/client.py:419-435](../../../yate/editor_lsp/client.py)

**Current-state evidence:** `_read_loop` only catches `asyncio.CancelledError` and

`(LspError, ConnectionError, EOFError)`; after catching it can set `FAILED` and `set_exception` on the pending

future; but other exceptions like `ValueError`, `AttributeError`, or memory-corrupted frames

escape the loop directly, `read_task` dies silently, and the client state stays at `READY`

(the state is only updated in the three exception branches above), so `request()`'s `await future` hangs forever.

**Root cause:** The exception whitelist does not match the invariant that "any transport-layer failure must be converted into a connection failure" —

the whitelist covers known exceptions, but the cost of missing unknown exceptions is that the entire session hangs.

**Fix strategy:** Extract "failure teardown" into a standalone method; any non-cancellation exception uniformly goes through it:

```python

async def _read_loop(self) -> None:

    try:

        while True:

            ...  # original loop body

    except asyncio.CancelledError:

        raise

    except (LspError, ConnectionError, EOFError) as exc:

        self._fail_pending(exc)          # existing logic extracted

    except Exception as exc:             # noqa: BLE001 - transport-layer catch-all

        log.exception("LSP read loop crashed (%s)", self.config.name)

        self._fail_pending(exc)

    finally:

        self._set_state(ServerState.FAILED)  # fail on exit from any path

```

`_fail_pending(exc)`: calls `set_exception` on and clears all futures in `_pending`;

the `finally` catch-all guarantees the state machine stays consistent with the future table.

**Test:** Add a case — feed the transport a malformed byte sequence that triggers a non-whitelist exception

(e.g. construct a frame that makes the parser raise `ValueError`), assert: `client.state is FAILED`;

the pending `request()` ends with an exception rather than hanging; subsequent `request()` fails immediately.

---

## C2 — LSP `register_server` race between cancelling the old task and `_starting` cleanup

> ✅ **Fixed (2026-09-24, commit `dc1f3ac`)**: [manager.py:227-235](../../../yate/editor_lsp/manager.py)

> `ensure_client`'s teardown was changed to a conditional pop (`if self._starting.get(key) is task`) — "whoever tracks it cleans it up",

> and the cleanup on the cancelled path is still done synchronously by `register_server` filtering; consistent with this plan's strategy. Guard:

> `test_register_replace_race_keeps_new_starting_task_tracked` (a slow-starting server is replaced mid-start by

> `register_server` with a same-named config: the old task is cancelled, the new task's `_starting` entry is not popped by the old task's

> teardown, and concurrent `ensure_client` produces only one client). The original plan is archived below.

**File:** [yate/editor_lsp/manager.py:105-108](../../../yate/editor_lsp/manager.py),

[manager.py:225-230](../../../yate/editor_lsp/manager.py)

**Current-state evidence:** When `register_server` replaces a config it cancels the old start task by key and synchronously

filters `_starting`; whereas `ensure_client` (L224-229)'s

`finally: self._starting.pop(key, None)` has no identity check.

**Root cause:** After the old task is `cancel()`ed, the caller that is `await task` will run its `finally`

later and execute `pop(key)` — by then the key already holds the **new** task, and popping it loses track of the new task,

so a third concurrent caller will start another duplicate process.

**Fix strategy:** Conditional pop (identity check), applied to both places:

```python

# teardown in ensure_client / _start_client

finally:

    if self._starting.get(key) is task:

        self._starting.pop(key, None)

```

The cleanup on the cancelled path is already done synchronously by `register_server` filtering; the conditional pop guarantees

"whoever tracks it cleans it up".

**Test:** Add a race case — start a slow-starting server (an `await asyncio.sleep(...)` inside the start function that can be interrupted), then mid-start call `register_server`

to replace the same-named config, assert: the old task is cancelled, the new task's `_starting` entry is not popped by the old task's

teardown, and concurrent `ensure_client` produces only one client.

---

## C3 — `replace_all` does not clamp the cursor after batch replacement

> ✅ **Fixed (verified 2026-09-24)**: [search.py:143-151](../../../yate/editor_core/search.py) after the replace loop ends and before recording undo,

> the cursor is clamped with `min(col, len(line))`, consistent with this plan's strategy; the guard is the smoke harness's global

> `invariant:cursor_col` (validates the cursor stays within the line in every scenario). No dedicated unit test yet; when implementing C3-related changes, add a

> "replace_all shortens the line but cursor still lands within the line" case. The original plan is archived below.

**File:** [yate/editor_core/search.py:118-145](../../../yate/editor_core/search.py)

**Current-state evidence:** After the replace loop ends it only does `buffer.anchor = None` and commits undo, with no

`min(c, len(line))` clamp; after the line gets shorter the cursor column goes out of bounds.

**Root cause:** Replacing line by line changes the line length, but only the match position is maintained, the cursor is not written back.

**Fix strategy:** After the loop ends, clamp the cursor (and the anchor if there is a selection):

```python

r, c = buffer.cursor

buffer.cursor = (r, min(c, len(buffer.lines[r])))

```

**Test:** Construct three lines `"abcabc"`, place the cursor at end of line then `replace_all("abc", "")`,

assert `buffer.cursor` lands within the line (`(0, 0)`); also test the case where the line becomes longer after replacement

to ensure the cursor does not regress.

---

## C4 — Completion popup swallows all keystrokes when open (including Ctrl+S / Ctrl+Z)

> ✅ **Fixed (2026-09-23, commit `bbeb5f6`)**: direction consistent with the plan (whitelist inverted), different landing point —

> the popup branch now lives at [editor.py:576-590](../../../yate/editor.py) (`Editor.handle_key`), consuming only

> `tab` / `enter` / `up` / `down` / `escape`, and no longer consumes other keys — they fall through to the normal dispatch that follows

> (no separate `_dispatch_behind_popup` introduced). Guards: `test_completion_popup_keeps_typing_and_filters`,

> smoke `regress_completion_popup_keys` / `regress_completion_staleness`. The original plan is archived below.

**File:** [yate/editor.py:552-564](../../../yate/editor.py)

**Current-state evidence:** After the `popup.is_open` branch handles tab/enter/up/down/escape,

**all other keys** unconditionally `return True` — saving, undo, and movement are all swallowed.

**Root cause:** The branch semantics were written as "consume everything when the popup is open", whereas the real need is "the popup

owns a few navigation keys, everything else dispatches normally".

**Fix strategy (minimal change, invert the whitelist):** The popup only consumes the keys it owns; everything else

falls through to the normal dispatch chain that follows (keymap → raw dispatch; typing still refreshes completion via

`after_editor_key`, behavior unchanged):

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

        # keys not owned by the popup (ctrl+s save, ctrl+z undo, movement, etc.) dispatch normally

        return self._dispatch_behind_popup(event)

    return True

```

`_dispatch_behind_popup` reuses the existing dispatch logic (chord → prompt → raw);

do not use the "hardcode a ctrl+s/ctrl+z allow-set" approach — the key table changes with the keymap,

inverting the whitelist eliminates omissions at the root.

**Test:** With the popup open, press ctrl+s → the document is saved and the popup survives; press ctrl+z →

undo takes effect; press a normal character → it is inserted and completion refreshes; tab/enter/up/down/escape behavior

unchanged. Add two assertions to the existing smoke `completion` scenario.

---

## C5 — Command palette CJK fill width misalignment

> ✅ **Fixed (2026-09-24)**: [palette.py:266-268](../../../yate/editor_view/palette.py) now uses

> `theme.cell_len(display)` to compute the fill, with a comment explaining the CJK double-cell width (also recorded in review.md

> 2026-09-24 review Minor section). The original plan is archived below.

**File:** [yate/editor_view/palette.py:266](../../../yate/editor_view/palette.py)

**Current-state evidence:** The hint column fill uses `len(display)`; CJK characters occupy 2 cells,

and `len` under-counts, causing the right-side hint to be misaligned.

**Fix strategy:** The project already has a unified width helper (used by [chrome.py](../../../yate/editor_view/chrome.py),

[completion.py](../../../yate/editor_view/completion.py)):

```python

# Before:

pad = " " * max(1, width - len(display) - len(hint) - 2)

# After:

pad = " " * max(1, width - theme.cell_len(display) - theme.cell_len(hint) - 2)

```

Also review other `len()` uses for alignment within the same function and replace them together.

**Test:** Add a smoke palette scenario: register a command with a Chinese label

(or directly assert the hint column position in the SVG text line), verifying the hint column aligns for CJK and ASCII items.

---

## C6 — Release tool hardcodes the `"master"` branch

> ✅ **Fixed (2026-09-24)**: [release/cli.py:188-201](../../../tools/release/cli.py) adds

> `_default_branch()` — detects via `git symbolic-ref refs/remotes/origin/HEAD`, returns None on `GitError` (non-zero

> return code / no git / timeout) without guessing; [release/cli.py:262-267](../../../tools/release/cli.py)

> `release()` adds a `branch: Optional[str]` parameter, and before push does `branch or _default_branch(repo)`,

> still None → RuntimeError `cannot determine the default branch; pass --branch` (the plan's original `sys.exit` was implemented as a RuntimeError with the same semantics, going through main()'s existing error-handling path); `main()` exposes

> `--branch`. Guards: `tests/test_release_tool.py` four cases (origin/HEAD detection, returns None with no origin,

> aborts without pushing when undeterminable, `--branch` passthrough). Ops note: this repo currently has no `origin/HEAD`, so actual releases

> need `--branch master` or first `git remote set-head origin --auto`. The original plan is archived below.

**File:** [tools/release/cli.py:187-234](../../../tools/release/cli.py)

**Current-state evidence:** The end of the flow hardcodes `git_push(repo, "master")` — on a repo with `main`

or another default branch, it fails only after bump/changelog/gate/tag all complete, at the highest cost.

**Fix strategy:** Dynamic detection + explicit override (no guessing on detection failure):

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

`--branch` is used for both push and any branch-related step; a `symbolic-ref` failure

(bare repo / abnormal config) errors out directly rather than falling back to guessing.

**Test:** Unit test `_default_branch` (real temporary git repo: default branch,

`--branch` override, error when no origin — three paths); if an e2e release flow test exists, add a main-branch repo variant.

---

## C7 — Changelog `check` / `zh-commit` ignore `--overrides`

> ✅ **Fixed (2026-09-24)**: [changelog/cli.py:270-294](../../../tools/changelog/cli.py)

> all three subcommand parsers (generate / check / zh-commit) expose `--overrides`

> (`type=Path, default=None`); before main() dispatches it uniformly does

> `overrides = args.overrides or translations.DEFAULT_OVERRIDES_PATH` and passes it through to

> `generate` / `check` / `zh_commit`. Calibration: the original plan only named check / zh-commit (claiming generate

> worked), but in practice generate's parser also did not expose the parameter; per review.md's original entry "pass consistently to all

> subcommand functions", it was fixed together. Guards: `test_check_overrides_flag_is_honored`,

> `test_zh_commit_overrides_flag_writes_custom_file`,

> `test_generate_overrides_flag_renders_translations`. The original plan is archived below.

**File:** [tools/changelog/cli.py:267-299](../../../tools/changelog/cli.py)

**Current-state evidence:** At the function level `check()` / `zh_commit()` already accept the `overrides_path`

parameter; but at the CLI binding the two subcommand parsers do not expose `--overrides`, so it is not passed when called —

`generate` works, `check`/`zh-commit` silently use the default.

**Fix strategy:** Complete the parameter + pass through consistently:

```python

for sub in (check_parser, zh_commit_parser):

    sub.add_argument("--overrides", type=Path, default=None, ...)

# call site

overrides = args.overrides or DEFAULT_OVERRIDES_PATH

... check(..., overrides_path=overrides)

... zh_commit(..., overrides_path=overrides)

```

**Test:** Add to `tests/test_changelog_tool.py`: `check --overrides`

takes effect when pointing at a custom file (e.g. error behavior on missing entries changes with overrides);

`zh-commit --overrides` likewise.

---

## Suggested execution order (2026-09-24 update: C1–C7 all complete)

1. ~~**C1 + C2 same batch**~~ (done: commits `e5a3001` / `dc1f3ac`, including guard tests, all gates green);

2. ~~**C6 + C7**~~ (done: release branch detection + changelog `--overrides` passthrough to all subcommands,

   guards landed, all gates green).
