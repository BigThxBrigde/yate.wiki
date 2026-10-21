# repo-audit-r2 · plan_c: Silenced-exception cleanup and debounce-timer lifecycle

- Wave: **wave-2** (runs in parallel with `plan_d`; files do not overlap)

- Source dimensions: 1 (functional correctness / races and timing), 5 (robustness)

- Status: **Pending approval** (no code or test changes at this stage)

---

## I. Inputs

- Master doc: [`overview.md`](overview.md) §V dimensions 1/5, §VI M-1, M-2

- Normative basis:

  - `python-coding-style.md` §4.5 clause 3: "An `except` block must **at least log or give user feedback**;

    **silent exception swallowing is forbidden**"

  - `architecture-boundaries.md` §III.5③ / R12 (new logs go through

    `log = tracing.get_logger(__name__)`; the L0 layer must not introduce a textual dependency for logging)

- Relationship to prior conclusions:

  - M-2 is a **residue of F-7** —— `2026-10-16-full-repo-audit.md` §II dimension 5 explicitly lists

    4 sites of "substantial silent exception swallowing (no log, no feedback)" and "registered as TODO"; this round's re-review found the 4 sites **verbatim unchanged**

    (`manager.py:367`, `manager.py:446`, `user_setup.py:279`, `fonts.py:226`)

  - M-1 is **brand new** —— the prior audit's S40/R-72 series only covered "debounce testability", not

    "whether a timer still fires after the screen is unmounted"

- Prerequisite: wave-1 (`plan_a` ∥ `plan_b`) passes acceptance

## II. Exclusive file list (only these 4 files are changed)

1. `yate/editor_view/manual.py`

2. `yate/editor_lsp/manager.py`

3. `yate/services/user_setup.py`

4. `yate/services/fonts.py`

**Test files** (also exclusive, to avoid contention with `plan_d` over `tests/test_architecture.py`):

1. `tests/test_manual.py` (**new**)

2. `tests/test_lsp.py` (existing, append cases)

3. `tests/test_user_setup.py` (existing, append cases)

**Do not touch** `yate/editor_view/find_replace.py` and `yate/editor_view/diffview.py`

(their `on_unmount` is already correct, **referenced only as a baseline for comparison, must not be modified**).

---

## III. Specific changes

### M-1 · `yate/editor_view/manual.py` —— `MarkdownDocScreen` lacks `on_unmount`

**Current state** (verified):

- `manual.py:219-220`: `MarkdownDocScreen.__init__` holds

  `self._search_timer: asyncio.TimerHandle | None = None` and `self._pending_query`

- `manual.py:333-345`: `_schedule_search` arms the timer with

  `asyncio.get_running_loop().call_later(...)`

- `manual.py:166`: `on_unmount` exists only on **`DocScroll`** (the `VerticalScroll` subclass at L154),

  `MarkdownDocScreen` (L175) has **no `on_unmount` anywhere** (verified: `findstr /n "def on_unmount"`

  in `manual.py` finds only line 166)

- `manual.py:347-350`: `_flush_search`'s callback first does

  `self._search_timer = None` then `_flush_pending_search()`

**Why it is a problem**: `_flush_pending_search` (`manual.py:352-362`) has a mount guard

`if query is None or not self.is_mounted: return`, **but the guard only takes effect after**

`_pending_query is None`, and `self._pending_query` was already assigned non-`None` in

`_schedule_search` (`manual.py:342`). Therefore:

1. The user types a search term inside `:manual` / `:changelog` screens and presses `esc` to close the screen **within the debounce window**

   → the screen unmounts, `_search_timer` is **not cancelled**, and the timer remains on the event loop;

2. When the window expires, `_flush_search` → `_flush_pending_search` returns at `self.is_mounted`, **this one is harmless**;

3. But after unmount, `self._search_timer` still holds a strong reference **to the already-unmounted Screen**,

   and until `_flush_search` (`:349`) sets `self._search_timer = None`, the handle's callback closure

   keeps the Screen on the reference chain —— repeatedly opening/closing `:manual` accumulates

   dangling closures of "unmounted Screens" within the debounce window, until each one fires and is released. This is a **deterministic lifecycle leak**,

   inconsistent with the existing correct pattern in `find_replace.py:210-213` (`FindReplaceScreen.on_unmount` calls `_cancel_debounce()`)

   and `diffview.py:157-161` (`DiffScreen.on_unmount` cancels `_recompute_handle`)

   —— three analogous debounce sites in the same repo: two cleaned up, one did not.

**Fix** (isomorphic to the other two, using `diffview.py:157-161` as the template):

Add `on_unmount` to `MarkdownDocScreen` (location: after `on_mount` at `manual.py:243`,

snug against the sibling lifecycle method, keeping §1.1 "one blank line between method definitions"):

```python

    def on_unmount(self) -> None:

        """Drop the pending debounce so no callback outlives the screen.



        A search typed within the debounce window and then dismissed with

        ``escape`` would otherwise leave an armed :class:`asyncio.TimerHandle`

        holding a reference to this unmounted screen until it fires.  Mirrors

        :meth:`FindReplaceScreen.on_unmount` and :meth:`DiffScreen.on_unmount`.

        """

        if self._search_timer is not None:

            self._search_timer.cancel()

            self._search_timer = None

        self._pending_query = None

```

Also, `_flush_search` (`manual.py:347-350`) **needs no change** —— keep the

existing semantics of `self._search_timer = None` (the callback itself must also clear the handle).

> **Out of scope**: do not add an `if not self.is_mounted: return` guard to `_schedule_search`.

> Textual's `call_later` can only be invoked when the Screen is already mounted (`_schedule_search`

> is driven by `on_input_changed` (`:320`), and an unmounted Screen receives no messages),

> so adding a guard is defensive redundancy, violating `python-coding-style.md` §6.1 "Special cases aren't

> special enough to break the rules".

### M-2a · `yate/editor_lsp/manager.py:363-368` —— didClose notification fails silently

**Current state** (verbatim):

```python

        client = self._clients.get(state.client_key)

        if client is not None and client.state is ServerState.READY:

            try:

                await client.notify("textDocument/didClose",

                                    {"textDocument": {"uri": uri}})

            except (LspError, OSError):

                pass

```

**Why it is a problem**: it catches specific exception types (the form itself is compliant), but `pass` makes the failure completely invisible

—— the LSP server keeps holding the syntax tree of the closed document, and on the user side this shows up as "after closing the tab, completion/diagnostics still point at the old file", with no clue in either the log or the status bar. Violates `python-coding-style.md` §4.5 clause 3.

Per R12, this file (`editor_lsp/`, outside `services/`, an L0 leaf) **already has** a module-level

`log = tracing.get_logger(__name__)` (verified: `manager.py` has that line at the top), so no addition is needed.

**Fix**:

```python

            except (LspError, OSError) as exc:

                # The document is already out of the session; a lost

                # didClose only leaves the server's view stale, so it is

                # logged (never raised) to keep the close path total.

                log.debug("didClose failed for %s: %s", uri, exc)

```

### M-2b · `yate/editor_lsp/manager.py:442-447` —— didSave notification fails silently

**Current state** (verbatim):

```python

        client = self._clients.get(state.client_key)

        if client is not None and client.state is ServerState.READY:

            try:

                await client.notify("textDocument/didSave",

                                    {"textDocument": {"uri": state.uri}})

            except (LspError, OSError):

                pass

```

**Fix** (same shape as M-2a):

```python

            except (LspError, OSError) as exc:

                log.debug("didSave failed for %s: %s", state.uri, exc)

```

> **Why `log.debug` rather than `log.warning`**: both notifications are **best-effort** synchronous actions;

> when the server is unreachable, the entire LSP session is already covered by `_flush_change` / the FAILED state in the status bar

> (`manager.py:187-202`'s `states()` explicitly ranks FAILED above CONFIGURED),

> per-document failure details are troubleshooting clues, not user-level events; `log.debug` puts them into the trace file

> (`YATE_TRACE=1`) without polluting normal session output. This is consistent with the existing conservative handling at `manager.py:397-401`

> ("do not advance version/last_synced here").

### M-2c · `yate/services/user_setup.py:274-280` —— empty base dir rmdir silently swallowed

**Current state** (verbatim):

```python

    base_removed = False

    if not any(base.iterdir()):

        try:

            base.rmdir()

            base_removed = True

        except OSError:

            pass

```

**Why it is a problem**: `base_removed` is a public field of `CleanupReport`

(returned at `user_setup.py:287`); the caller `cli.py:372` does `print(user_setup.format_cleanup_report(report))` based on it

to report to the user. When `rmdir` fails, `base_removed` stays `False`, and the report says "directory not deleted",

but **why** it was not deleted (in use / insufficient permissions / hidden entries) is completely unknown. This is a silent branch on the CLI exit-code path

(`cli.py:373` `return 1 if report.errors else 0`).

**Fix**: fold it into the existing `errors` list (that list is already consumed by the report rendering at `cli.py:372`):

```python

    base_removed = False

    if not any(base.iterdir()):

        try:

            base.rmdir()

            base_removed = True

        except OSError as exc:

            errors.append(f"{base.name}/: {exc}")

```

(`errors` is already in the same scope at `:272`, consumed by `CleanupReport(errors=errors)` at `:281`,

so no new variable is needed.)

### M-2d · `yate/services/fonts.py:222-227` —— duplicate font file deletion silently swallowed

**Current state** (verbatim):

```python

        for dup in fonts_dir.glob(f"{ttf.stem}_*.ttf"):

            try:

                dup.unlink()

            except OSError:

                pass

```

**Why it is a problem**: `ensure_font` is a promise function that "guarantees the font is usable" (called via `asyncio.to_thread` at `shell_flows.py:136`).

When it cannot delete a duplicate, the function **silently succeeds**; the user sees

a duplicate font name and two entries in the Explorer font settings, with no hint at all —— inconsistent with the failure visibility of this function's

other branches (`shutil.copy2` does not swallow exceptions; registry write failures go through an explicit `winreg` path).

**Fix** (this file already has a module-level `log`; verified `fonts.py` has `log = tracing.get_logger(__name__)` at the top):

```python

        for dup in fonts_dir.glob(f"{ttf.stem}_*.ttf"):

            try:

                dup.unlink()

            except OSError as exc:

                # A locked duplicate is a cosmetic Explorer/font-list

                # artifact, not a reason to fail the whole install; it is

                # logged so the leftover name is traceable.

                log.debug("could not remove duplicate font %s: %s", dup, exc)

```

---

## IV. Alternatives and rejection rationale

| Alternative | Rejection rationale |
|---|---|
| M-1 move the `is_mounted` guard in `_flush_pending_search` to the very front | It only avoids "running one useless callback", and **cannot** release the TimerHandle's strong reference to the unmounted Screen —— the root cause of the leak is the timer not being cancelled, not the callback lacking a guard. Moving the guard up is a surface-level fix. |
| M-1 add a new `ManualScreen` base class to `manual.py` to uniformly attach `on_unmount` | The three classes in that file (`DocScroll` / `MarkdownDocScreen` / `_SearchInput`) share no common base-class semantics (one is `VerticalScroll`, one is `ModalScreen`, one is `Input`); introducing a base class for three lines of cleanup code violates `plan-architect-designer.md` "do not pre-build abstractions for hypothetical needs" and §6.1. |
| M-2a/b use `log.warning` or `log.error` | It would turn "normal didClose skip when the LSP server is not ready" into a warning on every save —— yet that branch's precondition is already `client.state is ServerState.READY`, meaning failure is an **abnormal state**; `debug` makes it visible in trace mode while staying silent in normal sessions, consistent with the conservative handling of `_flush_change` in the same file. |
| M-2a/b re-raise `LspError` | The callers of `notify_saved` / `on_document_closed` (`lsp_sync.py`, the worker in `editor.py`) swallow it under `exit_on_error=False`, but the document-close path would then **interrupt the subsequent close flow** —— upgrading "one notification not delivered" into "closing the tab failed" is a behavioral regression. |
| M-2c log only without folding into `errors` | The cleanup path at `cli.py:365-373` **does not start tracing** (`tracing` is only `uninstall`ed under `--include-data`, see `cli.py:360-364`), so a log on that path **would never be emitted at all**. It must go through `errors` → `format_cleanup_report` → stdout to be user-visible. This is the key difference between this item and M-2a/b. |
| M-2d record the failure into the `errors` list | `fonts.py`'s `ensure_font` has **no** `errors` out-parameter (verified: the signature has no such parameter); adding it would change the public API and affect the call site at `shell_flows.py:136` and existing tests —— beyond the scope of this round. `log.debug` is the minimal compliant form with zero API change. |

---

## V. New test cases (detailed three-element form)

### Test group 1 —— M-1 timer lifecycle (new file `tests/test_manual.py`)

**Case 1a**

- **Case name**: `test_dismiss_within_debounce_window_leaves_no_pending_timer`

- **Preconditions / fixture**: `tmp_path`; Textual pilot provides a real event loop;

  monkeypatch `yate.editor_view.manual.MarkdownDocScreen._run_search` to a fake implementation that records calls (`calls: list[str]`). The debounce window constant is

  `MarkdownDocScreen._SEARCH_DEBOUNCE_S = 0.12` (verified `manual.py:203`),

  referenced in the case as `MarkdownDocScreen._SEARCH_DEBOUNCE_S`, no literal

- **arrange**: pilot starts `YateApp`, `:manual` opens `MarkdownDocScreen`,

  send one `Input.Changed` (value = `"exit"`) to `#doc-search-input`,

  so `_schedule_search` (`on_input_changed` `manual.py:320-323`) arms the timer

- **act**: press `escape` to close the screen **within the `_SEARCH_DEBOUNCE_S` window**

- **Assertions**:

  1. the screen is unmounted (`screen.is_mounted is False`);

  2. **immediately** assert `screen._search_timer is None` (`on_unmount` cleared the handle);

  3. `screen._pending_query is None`;

  4. after `await pilot.pause(_SEARCH_DEBOUNCE_S * 5)`, `calls == []`

     (`_run_search` **was never called**)

**Case 1b (reverse path: the happy path is not broken)**

- **Case name**: `test_search_within_debounce_window_runs_when_screen_stays_mounted`

- **Preconditions / fixture**: same monkeypatch and `calls` as 1a

- **arrange**: open screen and type `"exit"` as above (timer armed)

- **act**: **do not** close the screen, `await pilot.pause(_SEARCH_DEBOUNCE_S * 5)`

- **Assertion**: `calls == ["exit"]` (debounce still fires on schedule, `on_unmount` did not wrongly kill a live timer)

- **Reverse path 1c**: **case name** `test_fire_search_flushed_immediately_still_works` ——

  `on_input_submitted` (`manual.py:325-331`) calls `_flush_pending_search()` first, then

  `search_step(1)`; act = type then immediately press `enter`; assert `calls == ["exit"]`

  and `_search_timer is None` (the new `on_unmount` cleanup does not affect the existing flush path)

### Test group 2 —— M-2a/M-2b silent exception swallowing (append to existing `tests/test_lsp.py`)

**Case 2a**

- **Case name**: `test_document_closed_logs_instead_of_raising_when_notify_fails`

- **Preconditions / fixture**: existing `lsp_manager` / `make_client` fixture shape

  (`tests/test_lsp.py` already has a `client_factory` seam, see its stub pattern starting at `:225`);

  `caplog` fixture, logger name `yate.editor_lsp.manager`

- **arrange**: build a client whose `state` is READY and whose `notify` is

  `async def notify(...): raise LspError("boom")`; register the document into `manager._open`

- **act**: `await manager.on_document_closed(doc)`

- **Assertions**:

  1. **no exception is raised** (the call returns normally, the document-close flow is not interrupted);

  2. `caplog` contains a record with `logger="yate.editor_lsp.manager"`, level `DEBUG`,

      text containing `didClose failed`, that `uri`, and `"boom"`;

  3. `doc` has been removed from `manager._open`, `manager._change_timers` has no residue for that `uri`

**Case 2b (reverse path: happy notification emits no debug)**

- **Case name**: `test_document_closed_emits_no_debug_when_notify_succeeds`

- **arrange**: same as 2a, but `notify` is a successful async stub

- **act**: `await manager.on_document_closed(doc)`

- **Assertion**: `caplog` has **no** record containing `didClose failed` (proves the new log does not spam)

**Cases 2c / 2d (didSave, isomorphic)**

- **Case names**: `test_document_saved_logs_instead_of_raising_when_notify_fails` /

  `test_document_saved_emits_no_debug_when_notify_succeeds`

- **arrange / act / assertions**: isomorphic to 2a / 2b, replace `on_document_closed` with

  `notify_saved`, and replace the log-text assertion with one containing `didSave failed`

### Test group 3 —— M-2c (append to existing `tests/test_user_setup.py`)

**Case 3a**

- **Case name**: `test_cleanup_reports_the_reason_when_the_base_dir_cannot_be_removed`

- **Preconditions / fixture**: `tmp_path` as `HOME` (this file's existing `monkeypatch` isolation fixture);

  construct a `base` directory that is **non-empty** and **cannot be rmdir'd** —— on Windows use

  `monkeypatch.setattr(Path, "rmdir", _raise_oserror)` to stub precisely

  (the `OSError` is thrown by the stub function), avoiding cross-platform differences that depend on a real file lock

- **arrange**: make the base directory register as empty via `any(base.iterdir())` (stub `iterdir` to return an empty iterator)

- **act**: call `user_setup.cleanup_defaults(force=True)`

- **Assertions**:

  1. `report.base_removed is False`;

  2. `report.errors` is **non-empty** and at least one entry's text contains the base directory name and the stub-thrown exception text

     (under the original implementation `errors` would be an empty list —— this is the core regression point of the case);

  3. `removed_files` / `removed_dirs` in `report` are still correct (this isolated error does not swallow other report facets)

**Case 3b (reverse path)**

- **Case name**: `test_cleanup_reports_base_removed_when_rmdir_succeeds`

- **arrange**: empty base directory, no `rmdir` stubbing

- **act**: `cleanup_defaults(force=True)`

- **Assertion**: `report.base_removed is True` and `report.errors == []`

  (proves M-2c's change did not turn the success path into a failure either)

### Test group 4 —— M-2d (append to existing `tests/test_fonts.py`)

**Case 4a**

- **Case name**: `test_ensure_font_logs_a_locked_duplicate_instead_of_failing`

- **Preconditions / fixture**: Windows-only (this file's existing `pytest.mark.skipif`

  platform guard); `tmp_path` as `fonts_dir`; `caplog`, logger name `yate.services.fonts`;

  construct an **already-existing** `JetBrainsMonoNerdFontMono-Regular_0.ttf` duplicate,

  and stub `Path.unlink` to raise `OSError` (only for that `_0` duplicate; other paths unaffected)

- **arrange**: call `fonts.ensure_font(...)`

- **act**: same as above (a single call is the act)

- **Assertions**:

  1. `ensure_font` **returns normally** (no exception);

  2. `caplog` contains logger `yate.services.fonts`, level `DEBUG`, text containing

      the duplicate file name and the exception text;

  3. the font **main file** still exists (a deletable duplicate does not affect main-file usability)

**Case 4b (reverse path)**

- **Case name**: `test_ensure_font_succeeds_without_logging_when_no_duplicate_is_locked`

- **arrange**: no `_0` duplicate, no stubbing

- **act / assertions**: `ensure_font` returns normally, and `caplog` has **no** `could not remove duplicate font` record

### Test group 5 —— architecture guard (landed by `plan_d`; this sub-plan depends on it and benefits)

- `tests/test_architecture.py` new case names see `plan_d` §V A-4;

  once this sub-plan's 4 `except ... pass` changes land, the guard's **live negative samples drop to zero**,

  i.e. M-2 is permanently frozen at the guard layer.

---

## VI. Verification plan

| Verification target | Command (PowerShell, repo root) | Pass criterion |
|---|---|---|
| M-1 timer lifecycle | `.venv\Scripts\python.exe -m pytest tests/test_manual.py -q` | Exit code 0, cases 1a/1b/1c all green |
| M-2 LSP notification | `.venv\Scripts\python.exe -m pytest tests/test_lsp.py -q` | Exit code 0, 2a~2d all green |
| M-2c cleanup report | `.venv\Scripts\python.exe -m pytest tests/test_user_setup.py -q` | Exit code 0, 3a/3b all green |
| M-2d font | `.venv\Scripts\python.exe -m pytest tests/test_fonts.py -q` | Exit code 0, 4a/4b all green (4a/4b auto-skip off Windows, must run on Windows) |
| Zero diagnostics on changed files | `.venv\Scripts\python.exe -m pyright yate/editor_view/manual.py yate/editor_lsp/manager.py yate/services/user_setup.py yate/services/fonts.py tests/test_manual.py` | 0/0/0, exit code 0 |
| Lazy log formatting (R12 follow-on) | `.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q -k lazy` | Exit code 0 |
| Zero regression repo-wide | `.venv\Scripts\python.exe -m pytest tests/ -q` | Exit code 0 |
| Silent exception swallowing to zero (self-proof) | See command below | Output `[]` |

Self-proof command (the four `except: pass` sites of M-2 are eliminated; **note** the filter must exclude

the `value is not None` form and the best-effort existing blocks backed by comments; precise scope below):

```powershell

.venv\Scripts\python.exe -c "import ast,pathlib;print([f'{p.as_posix()}:{n.lineno}' for b in ('yate','tools') for p in pathlib.Path(b).rglob('*.py') for n in ast.walk(ast.parse(p.read_text(encoding='utf-8'))) if isinstance(n,ast.ExceptHandler) and n.body and [type(s).__name__ for s in n.body]==['Pass'] and 'editor_lsp/client.py' not in p.as_posix()])"

```

**Expected output**: `[]` or only the items **explicitly exempted this round** (the executor must list each exempted item and the original line number of its backing comment in the report; silent omission is forbidden).

## VII. Manual verification (parts that cannot be automated)

The user-visible surface of M-2c must be confirmed manually once (CLI exit-code path, not covered by pytest's stdout):

1. Run `--setup-defaults` once under a temporary HOME to build `~/.yate`;

2. Prevent its deletion via an in-use handle (Windows: keep an Explorer window / cmd session pointing at that directory open);

3. Run `.venv\Scripts\python.exe -m yate --cleanup-defaults --include-data`;

4. **Expected behavior**: the stdout report shows a line containing the directory name and the system's rejection reason

   (the original implementation only said "directory not deleted" with no reason); the exit code is `0` (`cli.py:373`

   returns `1` when `errors` is non-empty, so the expected exit code is **1** —— this is the **expected** behavioral change: the user can now see the reason).

## VIII. Risks and rollback

| Risk | Likelihood | Mitigation |
|---|---|---|
| `on_unmount` conflicts with Textual's Screen-stack pop order, causing `on_unmount` not to be called | Low | Case 1a assertions 2/3 directly verify `on_unmount` is called (`_search_timer is None`); if some Textual version does not call `on_unmount`, 1a fails and exposes the real cause, rather than passing silently |
| `log.debug` introduces a textual dependency at the L0 layer (violates R12) | Zero | All four changes use the **existing** module-level `log` (`manager.py` and `fonts.py` already have `tracing.get_logger(__name__)` at the top), adding no new import; acceptance includes `tests/test_architecture.py -k lazy` and the UI-free guard |
| `errors.append` changes the `--cleanup-defaults` exit code, breaking existing CLI tests | Medium | Cases 3a/3b cover both paths; the executor must additionally run `.venv\Scripts\python.exe -m pytest tests/test_cli.py -q` to confirm exit-code-related assertions still hold |
| `caplog` cannot capture DEBUG (default WARNING level) | Medium | Cases 2a/2d/4a must explicitly `caplog.set_level(logging.DEBUG, logger="...")`, otherwise the assertion would falsely pass —— the executor must write this fully into the cases |

**Rollback**: `git revert <commit>`. M-2a/b/d only add logging, M-2c only adds one error report,

M-1 only adds unmount cleanup —— none of the four change the observable behavior of the success path; after rollback all gates remain as before.
