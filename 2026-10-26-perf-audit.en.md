# 2026-10-26 Performance Audit (Whole Repository)

## Audit Method

- Branch `enh/perf-audit` (worktree `../yate-perf-audit`, based on master `f8c1b73`).

- Three parallel read-only audits (editor_core+editor_syntax / editor_view+flows+editor+app+session /

  editor_lsp+services+keyproto+editor_term+keymaps+startup path), all findings verified by actually reading the code;

- The main agent personally re-read and verified every major finding line by line (including entries independently cross-confirmed by two audits); the

  evidence line numbers below have all been checked.

## Conclusion Overview

The chunked-loading primitives (`rows_loaded`/`fill_lines`/bisect watermark), the regex highlight backend (module-level precompiled

- lru_cache), the highlight background worker (debounce + to_thread + exclusive worker), the cells width cache, and

  lazy imports on the startup path are all implemented correctly. The problems concentrate in two categories: **O(document) work on every keystroke path** and **unthrottled full-app refresh chain**, totaling 9 major and 12 minor findings.

| # | Severity | Topic | Location |
|---|---|---|---|
| P1 | major | Snapshot-style undo: 4 full-document traversals per keystroke + undo-stack memory residency | editor_core/buffer.py:319-364 |
| P2 | major | Render path synchronous re-tokenization: per-key O(whole document) diff and full-table rebuild | editor_view/highlighting.py:254-312 |
| P3 | major | refresh_ui unconditionally full-app redraw; even unconsumed keys trigger full refresh | editor.py:713-741, 856-869 |
| P4 | major | Mouse drag-select triggers full-app refresh on every MouseMove | flows/mouse_flows.py:92-100 |
| P5 | major | LSP synchronous per-key materialization of whole text; didChange full resend | editor_lsp/manager.py:397-414, 440-461 |
| P6 | major | LspClient._pending not cleaned up after completion, unbounded leak | editor_lsp/client.py:392-422 + manager.py:520-530 |
| P7 | major | No LSP completion word cache invalidates per key, full rescan, runs on event loop | editor_view/completion.py:295-307 |
| P8 | major | Live search rescans whole document per key, missing debounce | editor_core/search.py:50-64 + flows/prompt_flows.py:57-61 |
| P9 | major | Terminal VT per-character parsing runs on the UI event loop | editor_term/emulator.py:201-211 + pty_proc.py:140-147 |
| P10 | minor | Path.resolve called repeatedly per key / per render row, no cache | editor_lsp/manager.py:687-689, editor_view/chrome.py:191 |
| P11 | minor | Diagnostics query by line: full-table copy + linear scan, once per render row | editor_view/editor.py:415 + editor_lsp/manager.py:605-637 |
| P12 | minor | Full-document rescan after single replacement | editor_core/search.py:129-131 |
| P13 | minor | Multi-cursor O(k²) remap and per-point O(N) line concatenation | editor_core/buffer.py:86-90, 793, 827-928 |
| P14 | minor | Document.modified fallback path O(N) copy compare per key | editor_core/document.py:190-194 |
| P15 | minor | tree-sitter whole-document double encoding, Parser rebuild, endpoint prefix decode | editor_syntax/ts_backend/backend.py:62-67, 139-143 |
| P16 | minor | hex dirty bytes full linear scan per chunk, O(edits²) | editor_core/chunked.py:318-340 |
| P17 | minor | Save/open fully rebuilds explorer tree, not skipped when sidebar hidden | flows/document_flows.py:258, 396, 471 |
| P18 | minor | Word movement calls regex per character | editor_core/words.py:15-49 |
| P19 | minor | Lua bundled library re-read and recompiled per extension | services/extensions/loader.py:188-195 + lua/library.py:36-75 |
| P20 | minor | walk_files stats full tree every time, no session cache | services/workspace.py:240-301 |
| P21 | minor | which-key marks dirty every key even when hidden | editor_view/whichkey.py:148-154 |

## Major Findings

### P1 Snapshot-style undo: 2 full-document line-list copies per keystroke + up to 3 full comparisons

- Evidence: `_snapshot` returns `tuple(self.lines)` (buffer.py:319-322); `_commit` then does another

  `after = self._snapshot()` (341), followed by `after == before` (342),

  `after.lines != before.lines` (347), and on char-merge `top.after == before` (351), all of which are

  N-line tuple element-wise comparisons. Each `_Edit` holds before/after dual snapshots, capped at 1000 steps.

- Several early-return paths return only after the snapshot: `delete_backward` 731-734, `delete_forward`

  764-768, `move_line` 1152-1156, `join_lines` 1168-1171.

- Impact: large files incur about 4 full-document traversals per keystroke; a 200k-line file's undo stack peaks at roughly

  2×1000×200k line pointers (on the order of GB).

- Fix suggestion: switch to incremental undo records (changed line range + replacement text delta); at minimum let `_commit` reuse the

  before tuple and only compare the changed range; move early-return guards before the snapshot.

### P2 Render path synchronous re-tokenization: per-key O(whole document) line diff + full-table rebuild

- Evidence: `_rebuild_tokens_on_edit` (highlighting.py:254-312) triggers on the render path:

  `changed = {i for i in range(common) if snapshot[i] != lines[i]}` (257) full-line scan;

  `rebuilt`/`states` full-table rebuild (from 273); `self._hl_line_snapshot = tuple(lines)`

  (310) full-table snapshot copy. In-line O(1) reuse (281-294) only saves re-tokenization, not the diff and copy.

- Impact: the debounced background worker (0.08s) would replace the cache wholesale; this synchronous scan only compensates for

  the few frames within the window, yet pays O(lines) per key on the main event loop — tens of milliseconds per key on a 100k-line file.

- Fix suggestion: have the buffer record the changed line range (dirty range) on edit and limit the diff to that range;

  switch the snapshot to a version number + range invalidation, avoiding the `tuple(lines)` full-table copy.

### P3 refresh_ui unconditionally full-app redraw; even unconsumed keys trigger full refresh

- Evidence: `refresh_ui` (editor.py:713-741) unconditionally executes `_refresh_views` (for all views

  `content_changed()`, internally `reveal_cursor()` + `refresh()` double-mark-dirty),

  `_refresh_chrome` (entire status-bar Rich Text, tab-bar relayout, breadcrumb, which-key),

  `_refresh_lsp`; `handle_raw_key` (856-869) calls unconditionally at line 867 without checking `handled`.

- Impact: a full-app refresh chain on every keystroke and every mouse event, linearly amplified across multiple panes; unbound keys pay the full cost too.

- Fix suggestion: only call `content_changed()` for views whose document actually changed; add "skip if text unchanged"

  short-circuits to chrome components (precedent exists at terminal.py:562-576); change `handle_raw_key` to

  `if handled: self.refresh_ui()`.

### P4 Mouse drag-select triggers full-app refresh on every MouseMove

- Evidence: `_on_move` (mouse_flows.py:92-100) on every move executes

  `set_cursor` + `content_changed` + `self._refresh()` (= `Editor.refresh_ui`);

  `_on_down`/`_on_click` follow the same pattern (88/127).

- Impact: MouseMove can reach tens to over a hundred times per second, compounding P3's full-chain cost and P5's per-key LSP materialization.

- Fix suggestion: the drag path should only refresh the dragged view; `refresh_ui` should use `call_after_refresh` or a dirty flag

  merged to once per frame.

### P5 LSP synchronous per-key materialization of whole text; didChange full resend

- Evidence: `notify_edit` (manager.py:397-414) before the "did it change" short-circuit executes

  `text = doc.buffer.get_text()` (405, i.e. `"\n".join(self.lines)` whole-text join) and

  a whole-text string comparison (406); debounce (0.25s) only delays sending, not building; didChange declares

  `_SYNC_FULL` (44-46) full-text sync (440-461), re-serializing the whole text each debounce window.

  This method runs per key via `refresh_ui → _refresh_lsp` (editor.py:740).

- Impact: in an LSP session, large files (several MB) incur tens of milliseconds of join + compare per key; continuous input adds

  another full serialization write every 0.25s.

- Fix suggestion: use `buffer.content_version`/`content_edits` (O(1) dirty counter, already exists) and compare against

  the last synced version; defer `get_text()` into the `_flush_change` debounce callback; medium-term, switch to

  incremental sync (range/rangeLength).

### P6 LspClient._pending not cleaned up after completion, unbounded leak

- Evidence: `request()` has `finally: self._pending.pop(request_id, None)`

  (client.py:392-396); whereas `request_completion` (manager.py:520-530) directly does

  `start_request` + `await future`, and all three paths — success, error (`return []`), cancellation (re-raise) —

  never pop; also verified `flows/completion_flows.py` does not clean up either.

- Impact: each completion request leaks a future and its raw response payload (pyright/rust-analyzer

  often hundreds of KB), so memory grows continuously over a long session until connection teardown.

- Fix suggestion: wrap the await in `request_completion` with `try/finally: client._pending.pop(request_id,

  None)` (mirroring `request()`), a one-line fix.

### P7 No LSP completion: word cache invalidates per key, full rescan, runs on event loop

- Evidence: `_buffer_row_words` (completion.py:295-307) uses `content_version` as the cache key,

  typing advances the version each key → every query must recompute

  `rows = [set(_WORD_RE.findall(line)) for line in buf.lines]` (305) full scan;

  the worker in call chain `completion_flows.py:186-221` runs on the event loop via `run_worker`

  (no `to_thread`).

- Impact: documents without LSP do a full-buffer regex scan on the main loop for every character typed (after 0.12s debounce).

- Fix suggestion: maintain the word set incrementally per line (only recompute changed lines); or move the scan to `asyncio.to_thread`.

### P8 Live search rescans whole document per key, missing debounce

- Evidence: `Search.update` (search.py:50-64) recomputes fully (per-line `finditer`);

  `_live_search` (prompt_flows.py:57-61) is called synchronously per key in the search prompt's on_input_changed.

  Other long-task paths in this repo all have debounce precedent (completion 0.12s, highlight 0.08s, find&replace

  0.3s, LSP 0.25s) — this one alone lacks it.

- Impact: the search panel on a large buffer does a pure-Python whole-document scan per character typed.

- Fix suggestion: wrap `_live_search` in the same `call_later` debounce (keep the empty-query immediate-clear branch);

  medium-term, do prefix incremental refinement.

### P9 Terminal VT per-character parsing runs on the UI event loop

- Evidence: `feed` (emulator.py:201-211) per character executes `_consume → _ground → _print

  → _char_width` (including 2 `unicodedata` calls per printed character) + one 8-field Cell

  allocation per character; the read thread posts each output block (max 64KB) via `call_soon_threadsafe` (pty_proc.py:140-147,

  186-192), and the callback `_on_output` (editor_view/terminal.py:195-205) parses on the main loop

  with no budget cap. `refresh()` gets frame-coalesced by Textual, but parsing does not.

- Impact: on bulk output (build logs, cat of large files), hundreds of chunks per second get parsed entirely on the main loop,

  causing UI stutter and keystroke latency.

- Fix suggestion: queue chunks into a bounded queue and coalesce parsing per frame; or parse in a thread and have the loop only consume snapshots;

  add a batched fast path for pure-ASCII segments.

## Minor Findings (brief, all verified)

- P10 `path_to_uri` = `Path(path).resolve().as_uri()` (protocol.py:156-158) has no cache, called

  once per key in notify_edit and once per render row in `diagnostics_on_line`; `chrome.py:191` breadcrumb

  also does a resolve on `doc.path` every refresh. Suggest caching by doc.path / Document.

- P11 `diagnostics_on_line` (manager.py:605-637) does a full-table copy + full-table filter on every call,

  once per line in the render loop (editor_view/editor.py:415); the same file's search matches already have a

  `_matches_for_row` per-line bucket-cache precedent. Suggest building a per-line index when diagnostics are published.

- P12 `replace_current` (search.py:129-131) after a single-line replace calls `self.update(...)` for a full-document

  rescan. Suggest rescanning only the edited line and shifting the rest of the matches by column delta.

- P13 Multi-cursor `_remap_after_insert` (buffer.py:86-90) does a full dict traversal per point O(k²);

  `_multi_points`:793 does membership testing on a list; per-point line concatenation O(N). Suggest set dedup +

  incremental run by line offset.

- P14 `Document.modified` (document.py:190-194) fallback path per key does a

  `tuple(self.buffer.lines)` copy + compare. Suggest an O(1) boolean (content_edits already suffices).

- P15 ts_backend (backend.py:62-67) encodes the whole document twice per highlight pass (one join+encode,

  one per-line encode), and rebuilds `ts.Parser` every time; `_to_char` (139-143) does a prefix decode per endpoint

  O(byte_col). Whole-document re-parse is a documented v1 tradeoff (mitigated by debounce + background thread),

  land `Tree.edit()` incremental per the existing plan.

- P16 `ChunkedBinaryFile.read` (chunked.py:318-340) iterates the entire `_dirty`

  dict per chunk, and `apply_edit` only grows without clearing. Suggest bucketing by chunk index.

- P17 Save/open (document_flows.py:258, 396, 471) → `explorer_tree.refresh_tree()`

  rebuilds the whole tree (including a synchronous `list_dir` per expanded directory), without checking `self.display`. Suggest skipping when hidden

  and only refreshing the affected subtree when shown.

- P18 words.py (15-49) scan loop does `_WORD_CHARS.match(ch)` per character. Suggest whole-segment greedy match

  or charset test.

- P19 `lua_api_library_source`/`lua_module_sources` (library.py:36-75) have no cache,

  each extension re-reads (~45KB) and recompiles. Suggest lru_cache (resources are read-only and immutable).

- P20 `walk_files` (workspace.py:240-301) re-traverses the whole tree every time, with one `is_dir()`

  stat per entry; ctrl+p and project-wide find each repeat it. Suggest a session-level cache + invalidation signature.

- P21 whichkey `clear()` (whichkey.py:148-154) marks dirty via `update("")` every key while hidden.

  Suggest an early return at the start.

## Already Investigated and Confirmed Fine (to spare future audits duplication)

Chunked-loading primitives (bisect, no hidden linear scan); regex_backend (precompiled + lru_cache +

single-pass scan); full highlight-background-worker chain (debounce/exclusive/version key); `_matches_for_row` per-line bucket;

cells width cache; welcome cache; pane tree traversal (O(pane count)); app.py idle polling (triple

early return); find_replace/manual/palette/diffview (to_thread + debounce); hexview and

chunked_flows' ensure_row; screensaver; terminal scrollback (bounded + frame-snapshot cache);

manager._diagnostics lifecycle; events.py emit (low-frequency point, docstring contract);

keyproto driver (aligned with upstream Textual 8.2.8, bounded wait); startup-path lazy imports and single rc

exec; api/bridges no hot-path bridge round-trips.
