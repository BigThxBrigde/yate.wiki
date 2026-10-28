# perf-audit-fixes-lsp-sync-plan-a（Member A1: P6 + P5 + P10a）

Overview: [overview.md](overview.md) (the source of truth for goals/discipline/waves). Sources of evidence and fix direction:

[Review record](../../reviews/2026-10-26-perf-audit.md) §Major P5/P6, §Minor P10.

## I. Goals

Fix three performance defects on the editor_lsp sync path:

1. **P6 (major)**: `LspClient._pending` is not cleaned up after completion, leaking one future per completion request

   along with its raw response payload (hundreds of KB scale), until the connection teardown;

2. **P5 (major)**: `notify_edit` materializes the entire document text before the "changed or not" short-circuit

   (`get_text()` = `"\n".join(self.lines)`), O(document) per keystroke; didChange debounce only delays

   sending, not building;

3. **P10a (minor)**: `_uri` calls `Path.resolve().as_uri()` on every invocation (a real filesystem call on Windows),

   once per keystroke and once per rendered line, with no caching.

## II. Exclusive Files (only these may be changed; stop and report anything outside the list)

Product code:

- `yate/editor_lsp/manager.py`

- `yate/editor_lsp/client.py` (only touch if P6 implementation requires it; expected to be mainly in manager.py)

Related tests (may modify/add cases):

- `tests/test_lsp.py`, `tests/test_lsp_parsing.py`, `tests/test_app_lsp.py`,

  `tests/test_python_lsp_ext.py`, `tests/test_completion_popup.py`

## III. Implementation Notes (with evidence)

### P6

- Evidence: `client.py:388-396`'s `request()` has `finally: self._pending.pop(request_id, None)`;

  while `manager.py:520-530`'s `request_completion` directly does `start_request` + `await future`,

  and none of the three paths — success (524), error (529-530 `return []`), cancel (525-528 re-raise) — pops it.

- Fix: wrap the await in `request_completion` with `try/finally`, and in `finally` do

  `client._pending.pop(request_id, None)` (mirroring `request()`). The cancel path pops as well

  (naturally covered by `finally`).

- Note: if the `$/cancelRequest` logic relies on `_pending` to look up in-flight requests, confirm that popping

  after the future settles is fine (the request has ended when await returns/throws, so popping has no side effects).

### P5

- Evidence: `manager.py:397-414` — line 405 `text = doc.buffer.get_text()` materializes first, then line 406

  compares against `state.last_synced`; the call site is `editor.py:740` (per keystroke via `refresh_ui → _refresh_lsp`).

- Fix:

  1. Add field `last_synced_version: int` to `OpenDocState` (record the current `buffer.content_version` at open time);

  2. `notify_edit` first compares `doc.buffer.content_version != state.last_synced_version`:

     equal → return directly (zero allocation); if not equal, then `get_text()` and compare against `state.last_synced`

     (keep this precise comparison as a safety net against version advancing but text unchanged — e.g. fill_lines),

     to decide whether to reschedule the debounce timer; `last_synced_version` is updated after `_flush_change` successfully sends;

  3. Move the `get_text()` call out of the per-keystroke path and into `_flush_change` (materialize once inside the debounce callback):

     the timer carries doc/uri, the callback re-runs `get_text()` before sending — note the buffer may have

     changed again by the time the callback runs, which is expected (send the latest text); the comparison still compares

     the callback's text against `last_synced`.

- Constraint: the didChange protocol shape stays unchanged (still Full; incremental sync is out of scope); external behavior (debounce 0.25s,

  didSave, version incrementing) is preserved.

### P10a

- Evidence: `manager.py:687-689` `_uri` → `protocol.py:156-158` `path_to_uri` =

  `Path(path).resolve().as_uri()`; call sites: `notify_edit`:401 (per keystroke),

  `diagnostics_for`:609 and other diagnostic queries (per rendered line via `editor_view/editor.py:415`).

- Fix: add a URI cache `dict[Path, str]` inside manager (`_uri` checks the cache, only calls

  `protocol.path_to_uri` on a miss); when a document closes (at the `_open` removal point), also remove the corresponding cache key,

  to prevent accumulation over long sessions. `protocol.py` is unchanged (keep it a pure function).

## IV. Acceptance Commands (inside worktree)

```powershell

Set-Location d:\Programming\yate-perf-audit

.\.venv\Scripts\python.exe -m pyright yate/

.\.venv\Scripts\python.exe -m pytest tests/test_lsp.py tests/test_lsp_parsing.py tests/test_app_lsp.py tests/test_python_lsp_ext.py tests/test_completion_popup.py -q

```

Zero pyright diagnostics and all-green pytest are hard gates. If a test file does not exist, first list `tests/` to confirm names.

Add at least one regression case for each of P6/P5 (for the leak, assert `_pending` is empty; for P5, assert that the full text is not materialized when version is unchanged — you can use monkeypatch to count `get_text` calls).

## V. Report Format

List of changes (file + key points) → summary of commands actually executed and results (pass/fail counts) → deviations and unresolved items.

## VI. Risks and Rollback

P5 behavior risk: if the version safety-net comparison is mistakenly removed, you may get "version advances but text unchanged still reschedules timer"

(harmless) or "text changed but not sent" (harmful) — the precise text comparison must be kept as a safety net.

Rollback: this member's output is committed separately and can be reverted independently.
