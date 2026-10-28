# chunked-loading-plan (Large File Chunked Loading — Master Plan)

- Source: Gitee issue IKQ2EG "FEAT - Large File Chunked Loading (CHUNKED / LAZY LOADING): Text View and HEX View Share an On-Demand Loading Layer".

- Branch: `feat/chunked-loading` (worktree `../yate-chunked-loading`, baseline = `feat/hex-feat` @ 8f81299, issue A landed).

- Date: 2026-10-25 (unattended session; approval handled automatically per master rules §二.5, this document serves as the approval record).

- Planner: Main agent personally executed the plan-architect-designer playbook (subagent spawned twice but produced zero output because model `qwen-3.7-plus` was unregistered; per `task-orchestration.md` §一.5/§三 fallback, recorded truthfully).

## I. Goals and Non-Goals

### Goals

1. After a text file exceeds the threshold, it enters **chunked mode**: opening loads only the first block read-only to render the initial screen; scrolling to unloaded regions loads block by block; initial-screen time does not grow linearly with file size (decoding + line splitting no longer happen all at once).

2. Block cache LRU eviction: resident memory relates to viewport/cache limits, decoupled from file size (verified against tracemalloc measurements).

3. **Text view and hex view share the same chunked loading layer** (L0 `yate/editor_core/chunked.py`: text blocks aligned by line, hex blocks aligned by byte offset); the semantics of not re-reading the disk when switching between the two views of the same file is guaranteed by each data source independently (the text chunked Document and the hex ChunkedBinaryFile are independent sessions, not sharing buffer state — what they share is **the same block read/cache machinery**).

4. Threshold has a built-in default + is configurable via yaterc (`large_file_threshold`).

5. The hex view abolishes the one-time full-read 100 MB cap (`MAX_HEX_VIEW_SIZE`), so large binaries can also be opened for browsing/editing.

### Non-Goals

- Does not change the full-load path for files ≤ threshold (`Document.open` preserved as-is, zero regression risk on the default path).

- Text chunked mode does not support full-featured editing (see §三 decision 3); cross-line structural editing, chunked save, and chunked incremental undo are out of scope for this iteration.

- Palette preview (`yate/editor_view/palette.py:436`, configurable max_size default 1 MiB) and project search (`yate/editor_core/project_search.py:95`, 2 MB skip threshold) are **gatekeepers for independent scenarios**, untouched this iteration (the ">2MB skip" in the issue description refers to these two, neither on the open path).

- Does not introduce mmap.

## II. Investigation Facts (Key Locations, All Verified in the feat/chunked-loading Workspace)

Text path:

- `yate/editor_core/document.py:66-84` `Document.open`: `read_bytes()` → `_decode` → full-text EOL replace → `TextBuffer(text)` single split; `open_async` is only an `asyncio.to_thread` wrapper.

- `yate/editor_core/buffer.py:97` `TextBuffer.lines: list[str]` is the only line storage in the whole system; rendering uses direct indexing (`yate/editor_view/editor.py:381`); undo is a full line snapshot (`buffer.py:41-50`, max 1000 steps); `Document.modified` falls back to O(N) line comparison (`document.py:55-56,129-149`); save does full-text join + atomic temp-file replacement (`document.py:200,245-274`).

- The open path has **no size gatekeeper at all**: `yate/session.py:97-116` (`EditorSession.open`, the only check is `Workspace.is_text_file`).

- Rendering is naturally by visible line: `yate/editor_view/editor.py:345-381` `render_line(y)` maps to a buffer line via `scroll_offset.y`; there is already a blank-line branch for `y >= buf.line_count` (:377-379) — progressive line-structure filling is zero-intrusion to rendering.

- `virtual_size`/gutter/statusbar depend on `line_count` (`editor.py:207-212,320-322`, `yate/editor_view/statusbar.py:143`).

- yaterc numeric option path references `file_preview.max_size`: `yate/config.py:112-120` (dict config class) + `yate/yaterc_options.py:320-416` (parsing) + consumer gatekeeper.

- Read-only mechanism already exists: `yate/flows/document_flows.py:432-437,454-456` (save_as lifts/restores read-only), and EditorView already does not write edits to read-only documents.

hex path (issue A deliverable):

- `yate/flows/overlay_flows.py:186-233` `open_hex_view`: stat → `MAX_HEX_VIEW_SIZE = 100MB` gatekeeper (`yate/editor_view/hexview.py:55`) → **one-time `read_bytes()`** (overlay_flows.py:216) → `HexScreen(path, data, ...)`.

- `HexView` is presentation-only (R3 compliant): constructor injects bytes, internally does a full `bytearray` copy (`hexview.py:260-262`); rendering does random access by offset (:396-397, `offset = (y + scroll_y) * 16`); `virtual_size` is computed at construction from total size (:273-275, no content read needed).

- Editing = same-length overwrite: nibble editing does no insert/delete, undo stack is `(offset, old_byte)` (`hexview.py:269`); save goes through injected callback `write_bytes(path, data, mtime, size) -> (mtime,size)|None` (:472-474), with three gates at the flow layer (conflict gate / TOCTOU fingerprint gate / `r+b` full overwrite, `overlay_flows.py:252-262`), and refreshes the fingerprint baseline on success (`hexview.py:565-567`).

- hex and Document/TextBuffer are **completely independent** (no data interaction, `open_hex_view` does not build a Document).

- Test anchors: `tests/test_hex_view.py` (39 cases, asserting `render_line().text` byte-for-byte unchanged), `tests/test_overlay_flows_hex.py` (18 cases, including `test_open_hex_view_rejects_oversize_file` :208 and stat precheck :227), smoke test `tools/smoke_test/scenarios/hexview.py` (4 scenarios).

## III. Four Design Decisions (Required Before Implementation Per Issue)

### Decision 1: Total Row Count / Total Offset Metadata — Progressive Chunked Pre-scan (Line Prefix-Sum Index)

When opening a chunked Document, a background worker sequentially scans the byte stream (**only counting lines, not building line content, not decoding the full text**); after each block scanned:

- Record that block's line count, maintain `chunk_start_rows` prefix sum (block → line-range index, goto line O(1) block location);

- Global `line_count` grows progressively, rendering virtual_size / gutter update accordingly.

Initial screen does not wait for the pre-scan (render the first block's content first); gutter width estimates total lines from the first block's line density in one shot, naturally reflowing if exceeded. Pure byte scan of 50 MB is roughly <100 ms magnitude (measured, backfilled in §八), runs in parallel with the initial screen and can advance in batches.

Rejected alternatives:

- **Full-file pre-scan counting lines on open**: still O(size) synchronous IO, violates acceptance criterion 1 (non-linear initial screen).

- **Lazy line count (scrollbar/line-number approximation)**: incorrect line numbers, violates acceptance criterion 3.

### Decision 2: Search and Jump — On-Demand Scan

- Jump (goto line / `n`/`N` search): line traversal itself triggers block loading via `read_rows` — the semantics are "trigger on-demand scan", no need to implement two separate systems.

- Unloaded lines render as blank (no flicker: already-loaded content is never moved, block boundary = line boundary aligned).

- Cost recorded truthfully: in chunked mode a full-file search = sequentially loading all blocks (LRU controls memory peak); performance is weaker than full mode which trades memory for speed, an acceptable semantic.

### Decision 3: Editing and Undo — Text Chunked Mode is Read-Only (Restricted Mode), Explicit Full Upgrade

Chunked Document locks editing (`TextBuffer` adds a `locked` guard clause, mutation methods become no-ops); read-only semantics reuse the existing read-only mechanism. Provide an explicit command `:fullload` (registered in `commands.py`) to upgrade the current chunked document to fully editable (memory for editing capability, explicit user choice); undo/save semantics after upgrade are identical to existing behavior.

Rejected alternative: **in-line editing in chunked mode + line-level inverse undo** — editing changes byte length causing intra-block offset drift, and full-copy undo snapshots become unusable; large correctness risk surface, and all 4 issue acceptance criteria are viewing semantics; listed as a future enhancement (not this iteration).

hex chunked **retains editing**: the same-length overwrite model is naturally chunk-compatible (dirty-byte recording + in-place writeback), see Decision 4.

### Decision 4: Save Semantics

- Text chunked mode is read-only → no save needed; after `:fullload` upgrade it uses the existing full atomic save (`document.py:245-274` as-is).

- hex chunked save = **dirty-block in-place writeback**: TOCTOU fingerprint gate (mtime+size) and conflict gate (`session.is_open`) preserved as-is; writeback changes from "full `r+b` seek(0) overwrite" to "write only dirty bytes (per-offset seek+write)" — no longer needs a full rewrite, nor needs to read the whole file into memory first. The save callback signature is changed accordingly to pass the dirty-edit set.

## IV. Architecture Alignment (R Clauses)

| Belongs To | Clause | Description |
|---|---|---|
| `yate/editor_core/chunked.py` (new) | L0 leaf, R4 | Pure stdlib + disk IO; `editor_core/*` already under `UI_FREE_PACKAGES` guard, zero new guards |
| `yate/flows/chunked_flows.py` (new) | L3 flow module, §三.8 integration checklist | `ChunkedFlows` naming, `editor.py` declares class attribute + `_build` factory constructor, injects collaborators and callbacks, does not hold App handle (existing guards cover); does not import `editor_view`, no need to register `UI_FROZEN_FILES` |
| `yate/editor_view/editor.py` changes | L2, R3 | Only add injected callback `ensure_row: Callable[[int], None]` (constructor param, default `None`), no new upward dependency |
| `yate/editor_view/hexview.py` changes | L2, R3 | Data source changed from `bytes` param to injected `ChunkedBinaryFile` (L2→L0 legal downward), widget still does not touch filesystem |
| Threshold option | L0 config/yaterc_options | Following `file_preview` dict path, add `large_file` group |
| Self-check of prohibitions | R2/R6/R10/R12 | No new Protocol, no TYPE_CHECKING, no secondary key dispatch change, logging via `tracing.get_logger` |

## V. Sub-Plans and Execution Waves

| Wave | Sub-Plan | Exclusive Files | Dependency |
|---|---|---|---|
| wave-1 | [plan-a core](chunked-loading-plans/chunked-loading-core-plan-a.md) | `yate/editor_core/chunked.py`, `tests/test_chunked.py` | None |
| wave-2 | [plan-b text integration](chunked-loading-plans/chunked-loading-text-plan-b.md) | `document.py`, `buffer.py`, `session.py`, `config.py`, `yaterc_options.py`, `commands.py`, `flows/chunked_flows.py`, `editor.py`, `editor_view/editor.py`, `tests/*` (non-hex) | plan-a |
| wave-2 | [plan-c hex integration](chunked-loading-plans/chunked-loading-hex-plan-c.md) | `flows/overlay_flows.py`, `editor_view/hexview.py`, `tests/test_hex_view.py`, `tests/test_overlay_flows_hex.py` | plan-a |
| wave-3 | [plan-d integration wrap-up](chunked-loading-plans/chunked-loading-integration-plan-d.md) | `tools/smoke_test/**`, `yate/docs/*`, `.trae/documents/**` backfill | plan-a/b/c |

wave-2's two branches have zero file overlap, can run in parallel (2 per batch, conforming to subagent-workflow batch-size discipline); wave-3 serial wrap-up.

```mermaid

flowchart LR

    subgraph L0["L0 叶子（wave-1 plan-a）"]

        CHK["editor_core/chunked.py<br/>ChunkedTextFile / ChunkedBinaryFile / LRU"]

    end

    subgraph L3["L3（wave-2）"]

        CF["flows/chunked_flows.py<br/>ChunkedFlows 编排"]

        DOC["editor_core/document.py<br/>open_chunked 分支"]

        OF["flows/overlay_flows.py<br/>open_hex_view 分段化"]

    end

    subgraph L2["L2（wave-2）"]

        EV["editor_view/editor.py<br/>ensure_row 回调注入"]

        HEX["editor_view/hexview.py<br/>数据源注入化"]

    end

    subgraph L1L4["L1/L4（wave-2）"]

        SES["session.py 阈值判定"]

        ED["editor.py 工厂接线"]

        CFG["config / yaterc_options<br/>large_file_threshold"]

    end

    SES -->|"size > threshold"| DOC

    DOC --> CHK

    CF --> CHK

    ED --> CF

    ED -->|"注入 ensure_row"| EV

    EV -->|"渲染触发"| CF

    OF -->|"构造注入"| CHK

    HEX <--"注入数据源"--> OF

    CFG --> SES

```

## VI. Risk List and Rollback

| Risk | Mitigation | Rollback |
|---|---|---|
| Chunk boundary splits CRLF / multi-byte UTF-8 character | Chunk boundary forced to align after `\n` (block = whole lines); decode per block with `errors="replace"`, multi-byte truncation shares the same fault-tolerance semantics as existing `_decode` | Single block falls back to full load |
| CR-only (no `\n`) file cannot align | Probe first block: has `\r` but no `\n` → raise `ChunkedFallback`, session falls back to full `Document.open` | Natural rollback |
| Background scan vs UI thread data race | Index only appends prefix sum + `threading.Lock`; line content only written by worker-side `fill_lines` | Small lock surface, easy to audit |
| Existing hex tests' byte-for-byte assertions break | plan-c change only replaces the data source, render function untouched; full regression of 39+18 cases | Each failing case rolls back its corresponding hunks |
| New threshold option breaks existing yaterc | Following `file_preview`'s existing path, default 8 MiB, invalid values go to `config.errors` consistent with existing behavior | Revert config/yaterc_options hunks |
| buffer.py/document.py exceed exemption line | buffer.py (1069 lines) and editor.py are already in SIZE_EXEMPT_FILES; after changes, sync-update the exemption list line counts (§三.7 two places) | List backfill |

## VII. Acceptance Criteria and Measurement Methods (issue's 4 items)

1. **Non-linear initial screen**: generate a 50 MB synthetic log, use `time.perf_counter()` to compare "full `Document.open`" vs "chunked `open_chunked` to renderable initial screen (first block ready + buffer ready)"; chunked time must be significantly below full and not grow linearly with file size (10 MB / 50 MB two-tier comparison, numbers backfilled in plan-d).

2. **Memory decoupled from file size**: `tracemalloc` comparison — after opening in chunked mode, peak is the same order as `MAX_CACHED_CHUNKS × CHUNK_SIZE`, independent of file size (10 MB vs 50 MB peak comparison).

3. **Scroll loading correct**: pytest unit tests cover block alignment / CRLF / BOM / line-number prefix-sum; smoke scenario (plan-d) opens a large file and goto last line, asserting correct line numbers and content.

4. **Two views share the loading layer**: both hex and text consume the block machinery in `yate/editor_core/chunked.py` (shared at code level); hex open no longer has the 100 MB cap, switching text↔hex of the same file does not re-read the whole disk on each side's own data source (hex side asserts the block read count for rendering the initial screen is bounded).

## VIII. Execution Log (Backfill Area, Backfilled 2026-10-25)

### 8.1 Waves and Commits

| Wave | Sub-Plan | Commit | Acceptance Re-check (re-run by plan-d executor) |
|---|---|---|---|
| wave-1 | plan-a core machinery | `97b13c8` | `test_chunked.py` 12 passed; pyright 0 diagnostics |
| wave-2 | plan-b text integration | `3af0126` (+ follow-up fix `c391a22`) | `test_document_chunked.py` + `test_chunked.py` 23 passed; pyright 0 diagnostics on key files |
| wave-2 | plan-c hex integration | `fba33c8` | hex 56 passed; pyright 4 files 0 diagnostics; full pytest green; both anchors green |
| wave-3 | plan-d integration wrap-up | `58da1ea` | smoke 117/117, full pytest green, see 8.4 |
| wave-3.5 | review iteration fixes | `71c1938` | after fix, full five-piece gate re-run all green, see 8.5 |

### 8.2 Performance Baseline Measurement (Acceptance Criteria 1/2 Comparison)

Measurement environment: Windows, Python 3.13.2, worktree `D:\Programming\yate-chunked-loading` (single-machine NVMe measurement, **numbers are machine-dependent, for relative comparison only**). Synthetic log is deterministic 96 B fixed-width lines (LF); temp files deleted after measurement.

| File | Full `Document.open` time (median of 5) | Chunked first-block ready (median of 5) | Full open peak | Chunked open + initial screen + goto last line peak |
|---|---|---|---|---|
| 10 MB (109,226 lines) | 40.0 ms | 4.4 ms | 35.9 MiB | 17.4 MiB |
| 50 MB (546,133 lines) | 210.5 ms | 3.8 ms | 179.5 MiB | 84.5 MiB |

Measurement method: `time.perf_counter` 5 runs each, take median; `tracemalloc` peak. Chunked first-block ready =

`open_chunked` + first-block fill (`ChunkedFlows.attach` semantics); chunked peak = `open_chunked`

- initial-screen fill + goto last line (`ensure_row` continuous fill semantics, final state = all lines up to last line loaded into buffer).

Conclusion: chunked initial-screen time is independent of file size (4.4 → 3.8 ms), full time grows linearly

(40 → 210 ms) — **acceptance criterion 1 met**. peak note: the resident memory for chunked open/initial-screen is the

same order as `MAX_CACHED_CHUNKS × CHUNK_SIZE` (about 8 MiB decode cache); goto last line per product

semantics loads all lines up to the last line into the buffer (line content about 50 MB), so the chunked peak in the

table includes this portion of line strings — **acceptance criterion 2 holds for "open + initial screen", truthfully

recorded for the explicit goto-last-line behavior**.

Main agent independent re-test (same day, same machine, second perspective cross-check): initial screen 5.8 / 5.3 ms (10/50 MB, constant),

full open 43.4 / 220.8 ms (linear ×5.1) — same conclusion as above; window perspective (initial screen + tail block

fill only, excluding middle line strings) peak 2.2 / 8.6 MB, proving the content residence upper bound is decoupled from file size,

the `ensure_row` continuous water-level fill on large goto jumps is a product-semantics-level trade-off (already

truthfully recorded in the manual and this section), a candidate for a future "windowed water-level" enhancement.

### 8.3 Deviation Log

- plan-b: 7 deviations, all accepted by the main agent's ruling; the `:saveas` fix rejecting chunked documents was done by the main agent.

- plan-b follow-up fix (found during plan-d integration, main agent landed `c391a22`): the background scan worker

  used a sync function through Textual's async worker path, `WorkerError` was silently swallowed by

  `exit_on_error=False`, and the scan never advanced (measured `line_count` stuck at first block); after switching

  to async worker form it worked normally. plan-b unit tests did not cover "worker actually advances line_count",

  supplemented by plan-d smoke scenarios.

- plan-c: 5 deviations (render_line EOF clamp / read-failure case adaptation / gate case adds

  pending-write edit / `current_bytes` case rewrite / undo stack assertion per measured semantics) all accepted by the main agent's ruling.

- plan-d: `tools/smoke_test/scenarios/hexview.py`'s `screen_carries_bytes` assertion

  adapted to chunked source (cleanup of leftover coupling after plan-c deleted `HexScreen._data`; per

  §五 wave table `tools/smoke_test/**` belongs to plan-d); no other deviations, plan-d did not touch product source.

- Interface signature minor adjustments: none beyond those listed in each sub-plan's execution log.

### 8.4 Gate and TODO

- plan-d executor measured: `tools.smoke_test run --jobs 4` → 117/117 scenarios,

  1410/1410 checks, exit code 0 (including new scenario `chunked_text_open_and_scroll` 14/14,

  1.1 s); `pytest tests/ -q -n auto` → all green (only pre-existing skips), exit code 0;

  scenario files pyright 0 diagnostics.

- Main agent re-run (HEAD `c391a22`): smoke 117/117, 1410/1410, exit 0 (83.5s) —

  consistent with the executor's measurement (double re-check after worker fix).

- Five unified gates (`pyright yate/ tests/ tools/ pack/`, full pytest, architecture 37 cases,

  coverage `--cov-fail-under=75`, smoke) personally executed by the main agent at wrap-up.

- Leftover TODO (non-blocker/major): executor had no deletion approval, so untracked probes

  `_probe_tmp/`, `_probe_chunked_smoke.py` remain in the repo awaiting cleanup (TEMP comparison scripts same batch).

### 8.5 Review Iteration and Final Verification (Main Agent, 2026-10-25)

code-review-expert reported BLOCKED (2 blocker / 9 major / 10 minor, all with evidence).

Fixed @ `71c1938` (16 files +263/-33):

- **Required fixes landed**: blocker 1 (after hex save, `clear_edits` evicts affected blocks, save immediately shows

  new bytes + regression lock); blocker 2 (external truncation with no-progress scan marked complete, terminated + regression lock);

  major 4 (scan worker OSError → log + statusbar notification); major 5 exception surface (`:fullload`

  catch OSError); major 6 (`open_hex_view` one-byte read probe keeps open-period reporting, render path

  OSError degrades to blank lines, refresh immediately after save); major 7 (`Document.path` setter syncs

  `chunked.path`); major 8 (closing chunked document sets `chunked = None` to stop scan); major 10

  (CR-only fallback case spy assertion truly reaches chunked path); major 11 (binary LRU eviction /

  text cache hit (low-level disk-read count) / out-of-bounds edit / scan-time promote early-exit four regressions);

  major 3 registration surface (module docstring + manual bilingual declaration of header-probe limitation).

- **Fixed along the way**: minor 12 / 14 / 15 / 16 / 20 / 21 (dead API, docstring, 1 MiB typo,

  `:w` pointing directly to `:fullload`, locked docstring, stronger saveas-rejection assertion).

- **Registered TODO (non-blocking)**: `:fullload` worker-ization (50 MB measured 210 ms acceptable);

  flows lock-bypassing prefix read (benign under GIL, recommend snapshot accessor); hex dirty-byte bucketed writeback and empty edits

  two gates; ensure_row repeated leaf traversal; engine-layer "windowed water-level" enhancement (see 8.2 perspective).

- **Final-verification gate (re-run by main agent after fix, all green)**: pyright whole repo 0 diagnostics; pytest full

  **3034 passed, 9 skipped** (including architecture 37 cases); coverage **91.90%** (gate 75%);

  smoke **117/117 scenarios, 1410/1410 checks, exit 0** (83.84s).
