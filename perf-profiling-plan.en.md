# yate Performance Analysis and Fix Plan (issue IKKSHY)


Source: [gitee issue IKKSHY](https://gitee.com/jermaine/yate/issues/IKKSHY)

— Profile yate, analyze performance issues and fix them (algorithmic complexity + PEP high-performance idioms + tool-based measurements).


Branch: `enh/perf-profiling` (worktree `../yate-perf-profiling`, merged master @ 59eb7fc).


## I. Goals and Non-Goals


**Goals**


1. Fix the measured render hot-path bottleneck (per-frame, per-line, per-token `char_to_cell` O(len) rescan).

2. Cache the three consecutive unicodedata calls in `cell_width` (3 C calls per character → 1 dictionary lookup).

3. Remove the per-keystroke repeated full-table `str.lower()` allocation in palette fuzzy filtering (5000 entries 15ms → halved).

4. All of the above fixes have before/after benchmark numbers and guard tests.


**Non-Goals**


- Do not refactor the undo full-snapshot design (see §IV for the rejection rationale).

- Do not touch the algorithm structure of the syntax engine (regex/ts backend) (already optimized: lru_cache compilation, single-pass scan, worker-thread tokenize).

- Do not add cross-frame `expand_char` result caching (see §IV for the rejection rationale).


## II. Measured Evidence (cProfile / timeit, Python 3.13.2, worktree venv)


Benchmark script: a temporary script (deleted at wrap-up), a typical screen of 40 visible lines × 88-char code lines × 13 tokens.


| # | Path | Measured | Qualitative |
|---|---|---|---|
| 1 | `_syntax_kinds` rescanning `char_to_cell` per token (40 lines) | **24.07 ms/frame** | O(tokens × len); cProfile: `cell_width` called 2.35M times, accounting for 3.0s out of 4.53s, including 1.1s for the three unicodedata calls |
| 2 | `expand_char` 40 lines | 1.97 ms/frame | One `cell_width` per character (3 unicodedata calls) |
| 3 | palette `refilter` 5000 entries | 15.2 ms/keystroke | Per entry per keystroke `target.lower()` full-string allocation + sort key lower again |
| 4 | palette refilter (pre-lowercase baseline) | 7.6 ms/keystroke | Halved after removing lower from same logic |
| 5 | TextBuffer typing 200 keys (5000 lines) | 13.3 ms (65µs/key) | Snapshot 28µs/key, within design, acceptable |
| 6 | `tokenize_document` 1062 lines | 3.3 ms | Runs on worker thread, no UI blocking |


Call-frequency evidence:


- [editor.py:323-332](../../yate/editor_view/editor.py) `_syntax_kinds`: per visible line, per frame, calls `theme.char_to_cell` twice for each token ([cells.py:60-70](../../yate/editor_view/cells.py)), each internally scanning `cell_width` per character ([cells.py:29-37](../../yate/editor_view/cells.py), 3 unicodedata calls).

- [editor.py:542-568](../../yate/editor_view/editor.py) `_row_style_ranges`: selection/search/cursor similar calls.

- [editor.py:508-509](../../yate/editor_view/editor.py) `_diagnostic_underlines`: 2 similar calls per diagnostic.

- [cells.py:86-98](../../yate/editor_view/cells.py) `expand_char`: render_line ([editor.py:381-382](../../yate/editor_view/editor.py)) calls per character per line per frame.

- [palette.py:256-278](../../yate/editor_view/palette.py) `refilter`: per keystroke, full-table `fuzzy_match(query, display)` ([palette.py:75-76](../../yate/editor_view/palette.py) recomputes `query.lower()` + `target.lower()` each time), sort key ([palette.py:274](../../yate/editor_view/palette.py)) then `.lower()` on each candidate.


## III. Fix Design


```mermaid

flowchart LR

    A["render_line (每帧 x 每可见行)"] --> B["cell_offsets(line, tw)<br/>每行一趟前缀和 O(len)"]

    B --> C["_syntax_kinds<br/>offsets[tok.start/end] O(1)"]

    B --> D["_row_style_ranges<br/>offsets[...] O(1)"]

    B --> E["_diagnostic_underlines<br/>offsets[...] O(1)"]

    B --> F["expand_char<br/>cell_width 走字典缓存"]

    C & D & E & F --> G["Strip"]

    style A fill:#bbdefb,color:#0d47a1

    style B fill:#c8e6c9,color:#1a5e20

```


### P1 — cells.py: `cell_width` dictionary cache + new `cell_offsets`


1. Module-level `_WIDTH_CACHE: dict[str, int]` (pre-seed `\t` → 1); `cell_width` returns directly on hit, falls back to current logic and backfills on miss. The character set is bounded (distinct characters seen in a session), so no eviction is needed; unicodedata results are fixed per interpreter, making the cache safe.

2. Add `cell_offsets(line: str, tab_width: int = 4) -> list[int]`: returns a prefix table of `len(line)+1` entries, where `offsets[i]` == `char_to_cell(line, i, tw)` (**exactly replicating** char_to_cell's arithmetic: tabs go to tab stops, otherwise `max(1, cell_width(ch))`), with `offsets[n]` as the total line width.

3. The `theme` facade re-exports `cell_offsets` in sync (import block + `__all__` in [theme.py:32-37](../../yate/editor_view/theme.py)).


### P2 — editor.py: single-pass prefix on the render path, O(1) column lookup


`render_line` computes `offsets = theme.cell_offsets(line, buf.tab_width)` once after fetching the line, passing it as a parameter to three private render helpers (all exclusively called by render_line, so the signature change has no external consumers; tests have been grep-confirmed to have no direct references):


- `_syntax_kinds(row, line, cell_count, offsets)`: `offsets[tok.start]` / `offsets[tok.end]` (the indices produced by the tokenizer are all within the line; the table length n+1 naturally accommodates `end==n`).

- `_row_style_ranges(row, line, cursor, anchor, offsets)`: selection/search/cursor columns all use `offsets[min(x, len(line))]` (a column may equal end-of-line; the clamping semantics match the current implementation).

- `_diagnostic_underlines(row, line, cell_count, diags, offsets)`: the current code already does `max(0, min(cs, len(line)))` clamping; switch to offsets table lookup.


Complexity: per frame O(Σ visible-line len) single prefix pass + O(1) per token, replacing the original O(Σ tokens × len) rescan. Expected 40-line baseline 24ms → <1ms.


### P3 — palette.py: pre-lowercasing entries + one-time query lowercasing


1. Split `fuzzy_match`'s core into `_match_lowered(q_lower, target_lower, target)` (public behavior unchanged; returned match indices still point to the original target), leaving `fuzzy_match` as a thin wrapper (tests/test_app_explorer.py only uses the public signature and is unaffected).

2. `PaletteScreen` adds `self._entries_lower: list[str]` / `self._hints_lower: list[str]`, built synchronously right after `self._entries = entries` in both `_build_command_entries` and `_index_files` (the file mode is built inside `asyncio.to_thread`, so lowercasing also runs off-thread).

3. `refilter`: compute `q = query.lower()` once; matching goes through `_match_lowered(q, display_lower, display)`, same for the hint branch; the sort key uses `self._entries_lower[item[2]]` to avoid per-item lowercasing.


### Guard Tests


- `tests/test_app_render.py`: add point-wise equivalence assertions for `cell_offsets` and `char_to_cell` across all indices (mixed tab / CJK wide chars / combining marks / end-of-line), locking down the correctness of P1's arithmetic replication.

- `tests/test_app_explorer.py`: add behavior-equivalence assertions for `_match_lowered` and `fuzzy_match` (matching indices agree, scores agree, None agrees).

- Regress existing render/palette tests (strip text and highlight positions unchanged).


## IV. Alternatives and Rejection Rationale


| Alternative | Rejection rationale |
|---|---|
| undo incremental delta storage | Snapshots are a documented, established design ([buffer.py:38-41](../../yate/editor_core/buffer.py)); measured 28µs/key, single-key O(n) pointer copy at C-level speed; delta-ization is a high-risk refactor with disproportionate benefit |
| Cross-frame caching of `expand_char`'s cell list | Keying by line content (hashing is already O(len)) with complex invalidation management; after `cell_width` caching, expand_char has dropped to ~0.5ms/frame, not worth adding another layer of cache-invalidation logic |
| Repeated `cell_len` computation in completion popup (completion.py:184-244) | Entry count ≤250 and already fast enough after `cell_width` caching; changes are scattered with minimal benefit |
| `cell_offsets` cached across frames via lru_cache | Uncontrolled memory (one int list per line, 10k-line file ~ tens of MB); a single prefix-sum per frame is already <0.5ms, no caching needed |
| `_syntax_kinds` inline segment-by-segment advancement (no prefix table) | More convoluted logic (must handle token gaps and out-of-order); the prefix table is a single-row lookup, clearer, and `char_to_cell` semantics have zero drift |


## V. Step-by-Step Implementation


| Step | Changed files | Content | Acceptance |
|---|---|---|---|
| 1 | `.trae/documents/perf-profiling-plan.md` | Plan written to disk | `git commit docs(plan)` |
| 2 | `yate/editor_view/cells.py`, `yate/editor_view/theme.py`, `yate/editor_view/editor.py` | P1+P2 render geometry | Re-run benchmarks + `python -m pytest tests/test_app_render.py tests/test_architecture.py -q` |
| 3 | `yate/editor_view/palette.py` | P3 pre-lowercasing | Re-run benchmarks + `python -m pytest tests/test_app_explorer.py tests/test_app_palette.py -q` |
| 4 | Full gate | pyright strict / pytest / architecture / coverage ≥75% / smoke | `python -m pyright yate/ tests/ tools/`; `python -m pytest tests/ -q --cov=... --cov-fail-under=75` (per current repo policy) |
| 5 | Wrap-up | Backfill measured numbers and deviation records into the plan; commit step by step | `git log` check |


## VI. Risks and Rollback


- **Highest risk: offsets/char_to_cell arithmetic mismatch causing render column drift** (tab/wide chars/combining marks). Mitigation: point-wise equivalence tests + regression of existing render strip assertions + textual-pilot-smoke screenshot comparison.

- The `cell_width` cache is pure-function memoization, with no invalidation issues; very low risk.

- Palette pre-lowercasing changes the lowercasing timing (build time vs per keystroke), but is semantically equivalent (entries are read-only after build).

- Rollback path: a `git revert` of a single commit on the whole branch suffices; the three steps are independently committed and can be rolled back individually.


## VII. Process Deviation Record


- User instruction "unattended" + "merge master first, then continue executing the task per discipline" = pre-authorization for step 3 [Approval] of the closed loop; this plan no longer waits for confirmation and proceeds directly to execution. The remaining steps (investigate/collect evidence → write plan to disk → execute → review → wrap up) strictly follow the task-orchestration closed loop.

- When work started, master had already advanced (59eb7fc), so per requirement it was merged into `enh/perf-profiling` first before continuing.


## VIII. Execution Result Backfill (2026-10-12)


### Implementation Record


| Step | Commit | Content | Result |
|---|---|---|---|
| 1 | `36535a1` | Plan written to disk | docs(plan) |
| 2 | `e1181f8` | P1+P2 render geometry (cells/theme/editor_view/editor + equivalence guard tests) | See table below |
| 3 | `dbdf8cf` | P3 palette pre-lowercasing (palette + equivalence guard tests) | See table below |
| 4 | Uncommitted | Fix pre-existing test race (see "Deviation") | Full gate passed |


### Benchmarks Before/After (same machine, same venv; bench script temp files deleted)


| Metric | Before | After | Speedup |
|---|---|---|---|
| `_syntax_kinds` shape 40 lines × 88 chars × 13 tokens | 24.07 ms/frame | **0.70 ms/frame** (offsets path) | **34×** |
| Same shape with cell_width caching only (rescan path residual) | 24.07 | 8.93 | 2.7× |
| `expand_char` 40 lines | 1.97 ms | 0.81 ms | 2.4× |
| `cell_width` single line 88 chars | 0.037 ms | 0.009 ms | 4.1× |
| palette refilter 5000 entries/keystroke | 15.2 ms | **7.6 ms** | 2× |
| cProfile (render geometry ×40): `cell_width` call count | 2.35M | 1.19M | — |


### Gate Measurements (worktree venv, Python 3.13.2)


- `python -m pyright yate/ tests/ tools/` → `0 errors, 0 warnings, 0 informations` (exit code 0)

- `python -m pytest tests/ -q` → exit code 0 (including 28 architecture test cases; see below for multiple rounds)

- Coverage `--cov=yate` → TOTAL 92% (≥75% gate)

- Smoke: pilot-driven application-level tests (test_app_render / test_app_palette / test_app_explorer / test_app_mouse, etc.) all green, i.e. real App start-render-interact smoke test


### Deviation and Follow-up Fix: Pre-existing Test Race (tests/test_app_explorer.py:224)


During multiple full-gate runs, `test_new_file_and_folder_from_explorer` intermittently failed (`assert 'made.txt' in set()`, tests/test_app_explorer.py:245). Evidence:


- All failures were "file created but async open not landed": creation goes through `open_path_later` ([document_flows.py:234](../../yate/flows/document_flows.py), `_spawn` worker), and the test only does a single `pilot.pause()`, so under high load the worker hadn't finished.

- No causal link to this branch's changes: this change does not touch the create/open path; unit tests pass stably on both branches (master detached 6/6, branch 2/2); master detached full run 1 round clean.

- Fix: before the assertion, use `conftest.wait_until` to poll "file exists AND already in session.docs", eliminating the race; after the fix, 3 full rounds verified (results in the gate row above).


### Review (pr-review framework, review mode)


Overall: **APPROVE** (per .trae/skills/pr-review/SKILL.md six-dimensional self-review; the human final review still belongs to the user)


- Functional correctness: the three equivalences are all locked by guard tests (offsets≡char_to_cell point-wise, _match_lowered≡fuzzy_match case-wise, refilter behavior unchanged verified by existing palette test regression); the clamping semantics for stale token out-of-bounds on the lowercasing path match the old implementation.

- Security: no new input surface / IO / subprocess. Performance: this is the task goal itself, see table above.

- Maintainability: no magic numbers; `cell_offsets`' manual index counting is intentional for the hot path (avoiding enumerate tuple unpacking), and the docstring documents the arithmetic contract.

- Architecture boundaries: changes are internal to editor_view, touching no R1-R13 guard surface (28 architecture test cases all green).

- MINOR (non-blocking, noted but not addressed): the `refilter` hint branch nesting was changed from elif-flat to early-continue, slightly altering readability — behavior is equivalent, prefer to keep as-is. (2026-10-12 update: per user instruction it was moved into the closed-loop fix; in the same round `_WIDTH_CACHE` was also bounded; see [perf-review-fixes-plan.md](perf-review-fixes-plan.md) for handling.)


### Strengths


- 优化全部基于 cProfile/timeit 实测定位，前后数字可复现；

- 等价性守卫测试先行锁死算术契约，渲染零漂移；

- 三处优化相互独立、各自成提交，可单独回退。
