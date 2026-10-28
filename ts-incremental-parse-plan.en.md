# ts-incremental-parse-plan（Gitee IKQQNO）

> Task: tree-sitter incremental parsing (`Tree.edit()` + `parse(..., old_tree)`).

> worktree: `../yate-ts-incremental-parse/`, branch `enh/ts-incremental-parse` (baseline master cdb4e0b).

> Executors uniformly use the sandbox interpreter `.venv\Scripts\python.exe`; all commands first `Set-Location d:\Programming\yate-ts-incremental-parse`.

> Plan source: the main agent performed the investigation personally (the plan-architect-designer subagent failed twice due to unregistered model; retries with the model specified in the task brief also failed; per task-orchestration.md §三 fallback, **the subagent produced zero output**; this plan was produced by the main agent following the script).

## I. Goals and Non-Goals

### Goals

1. `ts_backend` provides `IncrementalSession`: holds the last `Tree` + line snapshot; when an edit arrives, diff the line snapshot to compute `TSInputEdit` (UTF-8 byte coordinates + row/column points), then after `tree.edit(...)` perform incremental parsing via `parser.parse(new_bytes, old_tree)`.

2. The capture→token pipeline reuses the existing implementation (`_query_captures` / `_clip_to_rows` / `_RowMapper` / `_tokens_for_row`); re-query the entire incremental tree (tree-sitter queries are not incremental; this task only eliminates the parse-phase O(document)).

3. The view layer (`editor_view/highlighting.py`) uses the incremental entry point in the worker pass: caches the session, and falls back to a full rebuild on doc/filetype mismatch or exception.

4. Strong differential guardrail: under random edit sequences (insert/delete/cross-line/undo simulation), the incremental token output is **token-for-token identical** to a full-document re-parse; default 20000 groups (CI basis), `YATE_TS_DIFF_STRESS=1` runs 100000 groups (run once by the main agent at wrap-up, fill in the numbers).

5. Performance benchmark: for a large file (~20k lines of Python), the parse round-trip time of single-line-edit highlighting, with full vs. incremental comparison numbers filled into §九 of this plan.

### Non-Goals

- No incremental/localization of the capture query (query.captures).

- No change to token merging semantics (`_KIND_PRECEDENCE`, shortest-span-wins all unchanged).

- No change to the 0.08s debounce and the asyncio.to_thread worker model.

- No change to the regex backend and the `tokenize_line_sync` synchronous path.

- Do not introduce the buffer's `take_dirty_range` into the TS backend (deviates from issue fix direction 1/3; see §二/§七).

## II. Alternative Approaches and Rejection Rationale

- **[Rejected] Original issue direction: use `buffer.take_dirty_range()` + undo delta as the TSInputEdit material**:

  1. `take_dirty_range` is a consuming single-consumer contract (`yate/editor_core/buffer.py:377`); its current exclusive consumer is the highlight diff (`yate/editor_view/highlighting.py:264` consumes, `:434` worker discards on write-back). The TS backend (inside the worker thread) and the highlight diff (synchronous rebuild on the UI thread) would starve each other contending for take: whichever consumes first takes the range, the other misses;

  2. The incremental edit model does not need the buffer's dirty range: the text corresponding to `Tree` is the line snapshot self-held by the session; the aligned diff between the new line list and the old line snapshot directly gives the old/new line ranges—the material is self-consistent, and naturally covers the composited effect of any number of edits within the debounce window (the multi-range merge problem is in §4.2);

  3. The undo `_Delta` lives inside the undo stack (`buffer.py:62`); the worker thread reading the undo stack would introduce cross-thread state coupling.

  → **Adopt alternative**: session self-held line-snapshot diff. This deviation is explicitly registered in §七; the registration content of the contract paragraph in overview.md is changed accordingly to "the take consumer remains highlight-exclusive; the TS incremental state carries its own line snapshot and does not depend on the buffer dirty range" (§4.5).

- **[Rejected] Put session state in a module-level dict (keyed by filetype/document hash)**: `tokenize_document(lines, filetype)` has no document-identity parameter; hashing the line snapshot as a key would cause false hits when contents are equal (different documents with identical content would share the tree, and after a doc switch the tree and text would silently mismatch); also, module-level state runs counter to the existing direction of "component self-held cache" (the `_hl_*` cache precedent).

- **[Rejected] Hide incremental state inside the engine globals**: the engine is a stateless dispatch layer (`yate/editor_syntax/engine.py:98-130` pure functions); introducing lifecycle state breaks its sole responsibility; also the engine does not know doc identity (again it only has lines).

- **[Adopted] Put state in the L2 view (`highlighting.py`'s `_hl_ts_session`)**: same lifecycle and same single-writer discipline as `_hl_line_snapshot` / `_hl_ml_states` (mutate inside the worker pass, hand off at cache write), a legal L2→L0 dependency direction (R3/R4 only forbid upward).

## III. Investigation Facts (file:line, same as master inside worktree)

- `yate/editor_syntax/ts_backend/backend.py:1-9`: module docstring states the v1 trade-offs (full-document re-parse; "Incremental `Tree.edit()` reparsing can be layered on later without changing this call shape").

- `backend.py:59-64`: `tokenize_document(lines, filetype)` stateless entry; `:67-91` `_highlight` (encode each line once to `line_bytes`, `parser.parse(b"\n".join(line_bytes))` full, capture→interval→token).

- `backend.py:94-104`: `_query_captures` (0.25 QueryCursor / legacy Query.captures dual form).

- `backend.py:107-118`: `_TsPoint` / `_TsNode` (R2 frozen-whitelist private Protocol).

- `backend.py:119-170`: `_clip_to_rows` (multi-line capture expands entire row + byte→char column conversion); `:202-241` `_RowMapper` (P15 in-row offset table); `:173-199` `_char_byte_bounds`.

- `backend.py:278-302`: `_KIND_PRECEDENCE` total order; `:305-352` `_tokens_for_row` (overlap resolution).

- `yate/editor_syntax/engine.py:98-109`: `tokenize_document` dispatch (ts available → ts_backend, else regex); `:112-130` `tokenize_document_with_states` (ts tokens + regex companion states); `:41-49` `SyntaxBackend` Protocol (one of the 4 R2 whitelist types).

- `yate/editor_view/highlighting.py:23-45`: worker calls `tokenize_document_with_states`; `:153-163` `_hl_*` caches and line snapshot (single-writer discipline); `:210-274` `_rebuild_tokens_on_edit` (UI-thread synchronous re-tokenize, `:264` consumes `take_dirty_range`); `:421-437` worker result write-back (`:434` `buf.take_dirty_range()` discarded).

- `yate/editor_core/buffer.py:377-396`: `take_dirty_range` (consuming) / `dirty_range` (read-only peek).

- `buffer.py:62-72`: `_Delta(top, old, new)` (not depended on by this task; see rejection item 1).

- `yate/editor_view/palette.py:466`: another consumer of `tokenize_document` (palette preview, **keep the full path unchanged**—no edit stream, no incremental benefit).

- **py-tree-sitter 0.25.2 API probe (measured)**:

  - `Tree.edit(start_byte, old_end_byte, new_end_byte, start_point, old_end_point, new_end_point)` (positional args; point is `(row, column)`, column is the **byte** column);

  - `Parser.parse(source, /, old_tree=None, encoding='utf8')` (the second arg old_tree is usable);

  - `Tree` attributes: `changed_ranges / copy / edit / root_node / walk / ...`.

  - Package name `tree-sitter` (import `tree_sitter`), version 0.25.2.

## IV. Target Design

### 4.1 Incremental Session (new `IncrementalSession` added inside `yate/editor_syntax/ts_backend/backend.py`)

Place in the same file (backend.py is currently 353 lines; expected +200 lines < 800 threshold; zero relocation by sharing `_query_captures`/`_clip_to_rows`/`_RowMapper`/`_tokens_for_row`):

```python

class IncrementalSession:

    """Reusable incremental-parse state for one document stream."""

    filetype: str

    _lines: tuple[str, ...]        # 行快照（对应 _tree 的文本）

    _tree: Any | None              # 上次 parse 的 Tree（None = 尚未建树）





    def update(self, lines: list[str], filetype: str) -> list[list[Token]]: ...

```

- `update` flow:

  1. `filetype` mismatch or `_tree is None` or `lines` vs. snapshot equality mismatch (identity-unclear scenarios such as empty snapshot but non-empty new lines) → **full path** (same as `_highlight`: join → parse → rebuild snapshot), guaranteeing self-healing on any anomalous input;

  2. Line-aligned diff: common-prefix line count `pre`, common-suffix line count `suf` (non-overlapping) → if `pre + suf == len(old) == len(new)` (no change) → directly return the current tokens (cannot happen—the caller has a version gate; defensive return is enough);

  3. **Range determination**: changes are concentrated in a single contiguous range `[pre, len(old)-suf)` vs `[pre, len(new)-suf)`. If the prefix/suffix cannot absorb it (normally they can—line alignment guarantees a contiguous range) → single range; if multiple ranges appear (defensive: the caller passes a list of jumped lines directly, e.g. cross-segment undo), unified strategy: **when range count > 1, apply `tree.edit` range-by-range in order (≤ 4 ranges); > 4 directly do a full re-parse** (multiple edits followed by a single parse is the sequential-edit mode supported by tree-sitter; the differential guardrail covers random multi-range sequences);

  4. `TSInputEdit` computation per range (old coordinate system):

     - In-row refinement: first-line char-prefix common length `pc` (Python str comparison) → `start_point = (row, byte_col(old_first[:pc]))`; last-line char-suffix common length `sc` → `old_end_point = (row, byte_col(old_last minus suffix))`, `new_end_point = (row, byte_col(new_last minus suffix))`; byte column = `len(text.encode("utf-8"))` (P15 offset-table idea; here encode the prefix directly, cost O(line));

     - `start_byte = sum(len(b) + 1 for b in old_line_bytes[:start_row]) + start_point.column` (line-byte cache `old_line_bytes = [l.encode("utf-8") for l in old_lines]`—the session holds it to avoid re-encoding the whole document: **the old byte table is held together with the snapshot**, only re-encoding the changed lines);

     - `old_end_byte` / `new_end_byte` similarly;

     - Call `tree.edit(start_byte, old_end_byte, new_end_byte, start_point, old_end_point, new_end_point)` (0.25.2 positional-arg measured signature);

  5. `new_bytes = b"\n".join(new_line_bytes)` (re-encode changed lines + reuse cached bytes for unchanged lines—`new_line_bytes` takes the same-indexed element from `old_line_bytes` for unchanged lines); `tree = parser.parse(new_bytes, tree)`;

  6. Capture pipeline: `_query_captures(ts, loaded.query, tree.root_node)` → `_clip_to_rows` (build `_RowMapper` with `new_line_bytes` for `mappers`, same as `_highlight`) → `_tokens_for_row`, return per-row tokens;

  7. Update `self._lines = tuple(lines)`, `self._old_line_bytes = new_line_bytes`, `self._tree = tree`.

- Reuse the `_PARSERS` cache (`backend.py:41-47` precedent).

- Failure fallback: try/except `Exception` inside update → log.warning (lazy `%` placeholders, R12) → clear `_tree` and take the full path to re-parse (degrade semantics same as the palette precedent `palette.py:466-472`), **never raise upward**.

### 4.2 Multi-Range Merge (risk correspondence)

Within the debounce window, the line-snapshot diff of multiple edits is always a single contiguous range (prefix/suffix alignment); the random differential test will explicitly generate multi-range sequences (jumped edits) to verify the token equivalence between ≤4 sequential edits and a full re-parse, and the >4-range fallback to full.

### 4.3 engine Incremental Entry (`yate/editor_syntax/engine.py`)

```python

def tokenize_document_incremental(

    lines: list[str], filetype: str, session: object | None

) -> tuple[list[list[Token]], object | None]:

```

- ts available and not `_REGEX_PINNED`: session is an `IncrementalSession` and `session.filetype == filetype` → `session.update(...)` returns `(tokens, session)`; otherwise create a new session and take the full path.

- regex path (pinned / ts unavailable): ignore the session, return `(regex_backend.tokenize_document(lines, filetype), None)`.

- Do not change the `SyntaxBackend` Protocol (R2 whitelist class keeps its shape; the new entry is a module-level function).

- `tokenize_document_with_states` gains a parallel session-bearing entry `tokenize_document_with_states_incremental(lines, filetype, session)`: the ts path goes incremental; the regex companion-states logic reuses `_regex_states` (`engine.py:133-146`) unchanged.

### 4.4 View Wiring (`yate/editor_view/highlighting.py`, L2)

- New cache field `_hl_ts_session: object | None = None` (declared in the same paragraph as `_hl_line_snapshot`, same single-writer discipline).

- Worker startup (near `_tokenize_with_states`): read the `_hl_ts_session` snapshot and pass it to `tokenize_document_with_states_incremental(lines, filetype, session)`, returning `(tokens, states, session')`.

- Worker write-back (`:421-437` section): `self._hl_ts_session = session'` written synchronously with `_hl_tokens`.

- Invalidation surface: doc/filetype switch (the existing invalidation branch `_hl_doc is not doc or _hl_filetype != doc.filetype`) → `_hl_ts_session = None` (next worker does a full rebuild); the engine-side filetype-mismatch self-check is a backstop.

- **Thread discipline**: session is mutated only inside the worker pass; the UI thread only replaces the reference wholesale in the worker-completion callback (same handoff pattern as `_hl_tokens`); a single doc's pass is de-duplicated by `_hl_scheduled_key` (`:164-169` existing mechanism), no concurrent pass.

- palette (`palette.py:466`) unchanged: no edit stream, continue the stateless full entry.

### 4.5 Contract Registration (`.trae/documents/perf-audit-fixes-plans/overview.md`)

In the P2/take-contract related paragraph (execution record §六 and the P2 risk line), append a paragraph: **the take_dirty_range consumer remains highlight-diff-exclusive** (`_rebuild_tokens_on_edit` + worker write-back discard, two sites); the TS incremental parse (IKQQNO) carries its own line-snapshot diff and does not consume the buffer dirty range; the `dirty_range` read-only peek consumer (to be completed) is unchanged. The exact wording revisions are to be placed by the executor according to that document's actual structure (relative-path reference).

## V. Step-by-Step Implementation Plan (waves and exclusive files)

### Wave a (serial, 1 member: syntax-layer closed loop)

**A1: IncrementalSession + engine incremental entry + differential guardrail**

- Input: this plan §三/§4.1/§4.2/§4.3; exclusive files: `yate/editor_syntax/ts_backend/backend.py`, `yate/editor_syntax/engine.py`, `tests/test_ts_backend.py`, `tests/test_syntax_engine.py`.

- Output:

  1. `IncrementalSession` (full §4.1 semantics: full self-heal, single/multi-range, in-row refinement, failure fallback);

  2. `tokenize_document_incremental` / `tokenize_document_with_states_incremental` (§4.3);

  3. Differential guardrail test (`tests/test_ts_backend.py` new section):

     - Random edit sequence (fixed seed): random document (Python syntax, covering astral chars/blank lines/long lines) + random operations (insert char / delete char / insert line / delete line / whole-line replace / undo simulation = revert to a historical line snapshot);

     - Each step: `session.update(lines)` token output == `tokenize_document(lines, filetype)` (full re-parse) token-for-token identical;

     - Default 20000 groups; `YATE_TS_DIFF_STRESS=1` → 100000 groups (run once by main agent at wrap-up and fill in);

     - Targeted cases: first-line/last-line edit, multi-range jump (≤4 sequential edits, >4 fallback to full), pure insert without newline, cross-line block-comment boundary, session cross-filetype reuse rejection;

  4. engine-layer test (`tests/test_syntax_engine.py` new section): session passing and None-ization under the three states ts-available/pinned/unavailable.

- Acceptance commands:

  ```powershell

  .venv\Scripts\python.exe -m pytest tests/test_ts_backend.py tests/test_syntax_engine.py -q

  .venv\Scripts\python.exe -m pyright yate/editor_syntax/ts_backend/backend.py yate/editor_syntax/engine.py

  ```

### Wave b (serial, 1 member: view wiring, depends on A1)

**B1: highlighting.py session handoff + contract registration**

- Input: the engine incremental entry signature produced by A1; exclusive files: `yate/editor_view/highlighting.py`, `tests/test_highlighting.py`, `.trae/documents/perf-audit-fixes-plans/overview.md` (§4.5 contract section).

- Output:

  1. `_hl_ts_session` cache + worker param passing/write-back (full §4.4 semantics);

  2. Invalidation-surface test: session set to None after doc switch, rebuild on filetype switch, tokens still correct after worker-exception fallback (`tests/test_highlighting.py` new section);

  3. overview.md contract-section registration (§4.5 wording).

- Acceptance commands:

  ```powershell

  .venv\Scripts\python.exe -m pytest tests/test_highlighting.py tests/test_highlight.py -q

  .venv\Scripts\python.exe -m pyright yate/editor_view/highlighting.py

  ```

### Wave c (main agent personally)

**C1: Performance benchmark + wrap-up gate**

- Benchmark: a temporary script (deleted after running, numbers filled into §九 of this section): generate ~20k lines of Python text → warm up full parse → single-line edit → measure separately the parse-round time of full `_highlight` vs. incremental `session.update` (timeit multi-round mean). Produce the two full/incremental numbers and the ratio.

- Full gate (parallel basis) + `YATE_TS_DIFF_STRESS=1` differential stress round + document fill-in + commit (one commit per step, commit only, no push).

## VI. Risk List and Rollback Path

| Risk | Level | Mitigation/Guardrail |

|---|---|---|

| TSInputEdit parameter error → old tree patched with silent mismatch (no exception) | High | Differential guardrail as the main guard (random ≥20k groups + stress 100k groups token-for-token identical); in-row refinement length-out-of-bounds self-check falls back to row-level |

| Multi-range edit order error | Medium | Ranges edited sequentially in document order; >4 ranges → full; covered by diff |

| py-tree-sitter old_tree semantics (whether old tree is reusable after parse) | Medium | Probe confirmed the two-arg parse exists; after each update, replace the held reference with the returned new tree; differential guardrail as backstop |

| Worker/UI thread handoff race | Medium | Session reference handoff follows the same pattern as `_hl_tokens` (mutate inside worker, wholesale replace in callback); `_hl_scheduled_key` prevents concurrent pass |

| Incremental is actually slower (small file / query re-check overhead) | Low | Benchmark measured; view side may later add a "small-document threshold → full" switch (not in this task, registered as TODO) |

| Regression breaks existing highlighting | Medium | `tests/test_ts_backend.py` / `test_syntax_engine.py` / `test_highlighting.py` / `test_highlight.py` all green is a hard gate |

Rollback: all changes are committed wave-by-wave on the `enh/ts-incremental-parse` branch; if any wave fails, revert its commits; the view wiring (Wave b) can be rolled back alone—after rollback the engine incremental entry has no caller (no behavior change).

## VII. Deviation Register

1. **TSInputEdit material does not use `buffer.take_dirty_range()` + undo delta** (issue fix direction 1/3), instead uses session self-held line-snapshot diff. Rationale in §二 rejection item 1: take is a consuming single-consumer contract (highlight-exclusive), and the TS backend contending for take would break the highlight diff; the line-snapshot diff is self-consistent and naturally covers multi-edit frame merging. Accordingly, the overview.md contract registration is changed to "the take consumer remains highlight-exclusive; the TS incremental state carries its own line snapshot" (§4.5), rather than the issue's original "consumer changes from highlight-exclusive to highlight + TS backend".

2. Differential guardrail group count CI basis 20000 groups (issue requires ≥100000 groups): enable 100k groups via the `YATE_TS_DIFF_STRESS=1` env var; at wrap-up the main agent runs the full 100k groups locally and fills in the numbers—maintaining the normal guardrail within the CI time budget without lowering acceptance strength.

3. `Tree.edit` multi-range cap of 4 (issue does not mention a multi-range cap): purely an implementation-side defensive parameter, covered by the differential guardrail.

## VIII. Mermaid: Edit → Incremental-Parse Sequence

```mermaid

sequenceDiagram

    participant V as EditorView (L2)

    participant E as engine (L0)

    participant S as IncrementalSession (L0)

    participant P as tree-sitter Parser (C)

    V->>E: worker pass: tokenize_document_with_states_incremental(lines, ft, session)

    E->>S: update(lines, filetype)

    alt tree missing / filetype mismatch / exception

        S->>P: parse(full_bytes) full rebuild

    else normal incremental

        S->>S: line-snapshot diff -> TSInputEdit(range ≤4 sequential)

        S->>P: tree.edit(...)

        S->>P: parse(new_bytes, old_tree)

    end

    S-->>E: tokens (per row)

    S-->>S: snapshot/byte-table/tree update

    E-->>V: (tokens, states, session')

    Note over V: worker writes _hl_tokens + _hl_ts_session (wholesale reference replace)

```

## IX. Execution Record (filled at wrap-up, 2026-10-27)

- **Performance benchmark** (temporary script deleted after measurement; 21k-line synthetic python module = 7000 three-line functions, 20-round mean, worktree sandbox interpreter):

  - Single-line replacement edit: full re-parse **648.02 ms** vs incremental **555.42 ms** (-14.3%);

  - Middle insert of 50 lines (structural edit): full **646.67 ms** vs incremental **531.83 ms** (-17.8%);

  - Token-output parity check between the two paths for the same edit is consistent.

- **Finding (bottleneck shift, registered as a candidate for a follow-up initiative)**: the O(document) bulk of the highlight round is in the Python-layer capture pipeline

  (`QueryCursor.captures` whole-tree traversal + interval construction + `_tokens_for_row` resolution); the C-layer parse

  whole-document cost is already eliminated (incremental benefit ~93 ms/round @ 21k lines). Capture localization is an explicit

  non-goal of §一 of this plan, so this is reported faithfully: the parse-phase goal of this issue is achieved; the overall highlight-round time is dominated by capture,

  and "capture localization (re-query near changed lines + reuse unchanged-line tokens)" is listed as a candidate for the next standalone task.

- **Differential stress round**: `YATE_TS_DIFF_STRESS=1` (100000 groups of random edit sequences, seed 20260101)

  `tests/test_ts_backend.py` all 91 cases passed, exit code 0.

- Wave artifacts committed: `1821664` (A1 syntax layer + differential guardrail) → `5c0f761` (B1 view wiring + contract registration).

  Execution mode: plan-architect-designer failed twice due to unregistered model (retries with the model specified in the task brief

  also failed); the plan was produced by the main agent personally following the script; plan-executor spawned three times all successfully

  (one each for A1/B1 + one unrelated LSP side), artifacts independently reviewed by the main agent (re-ran pytest + pyright all green).

## X. Iteration Wave F (review R1, code-review-expert conclusion "needs iteration")

R1 measured evidence: `tests/test_app_render.py` 1 failed (introduced by this branch, master 13 passed);

`pyright yate/ tests/` 5 errors (master 0); TSInputEdit byte/point coordinate independent probe

(9 targeted + 6000 random steps including astral/CJK + 6-range fallback) zero mismatch.

**F1 fix scope** (exclusive: `yate/editor_view/highlighting.py`,

`yate/editor_syntax/ts_backend/backend.py`, `yate/editor_syntax/engine.py`,

`tests/test_app_render.py`, `tests/test_highlighting.py`, `tests/test_ts_backend.py`):

1. **[blocker] test_app_render signature regression**: `slow_tokenize` mock synchronously

   `_tokenize_with_states` three-arg signature (lines, filetype, session) and passes session through

   (TypeError swallowed by worker into a timeout failure).

2. **[blocker] pyright 5 errors**: `tests/test_highlighting.py` import block add

   `from yate.editor_syntax.tokens import Token`, fix the

   Unknown* type diagnostics at lines 421/433; after fixing test_app_render its 2 diagnostics are eliminated as well.

   Acceptance: `pyright yate/ tests/` 0 error.

3. **[major] `_rebuild_tokens_on_edit` write-back site also set `_hl_ts_session = None`**:

   the UI-thread synchronous rebuild only updates the view snapshot, not the session, breaking the "same site, same write" invariant

   (not externally visible yet but a latent hazard); set to None so the next worker pass does a full rebuild, an acceptable cost.

4. **[major] `_region_edit`'s `SimpleNamespace` + `Any` → private frozen

   dataclass `_TsEdit`** (nine fields with type annotations; the cited "R2 protocol freeze"

   avoidance rationale does not hold—a dataclass is not a Protocol, and the same file's `LoadedLanguage` is a precedent).

5. **[major] engine dispatch condition duplicated in four places → extract a private predicate function**

   `_ts_backend_for(filetype) -> SyntaxBackend | None` shared by the four sites

   (104-107 / 123-126 / 145-148 / 174-177).

6. **[major] differential guardrail wrap-up assertion `assert steps >= 1` → `assert steps == groups`**

   (the CI-basis 20k-group count becomes a verifiable assertion).

7. **[major] real coverage of the fallback branch**: construct ≥5 non-adjacent ranges (e.g. change 6 non-adjacent lines out of 12)

   explicitly take the `regions > _MAX_EDIT_REGIONS` full-fallback path (can instrument a counting assertion);

   add a dual-failure backstop (`backend.py:451-457`) test case.

8. **[minor] `test_highlighting.py` fallback case add `assert calls`**;

   **[minor] `backend.py` module docstring update v1 wording** (incremental parse is now landed).

9. **Register TODO (not fixed this round)**: engine local import comment (minor 8), filetype

   normalization comparison (minor 9, conservative direction is correct but only loses incremental benefit), `_bytes_before`

   prefix-sum lookup table (minor 10, performance margin).

## XI. R2 Re-Review Conclusion (2026-10-27, code-review-expert: **mergeable**)

- All 2 blocker / 5 major from R1 confirmed genuinely eliminated (including negative-exercise and char-by-char comparison evidence:

  the `_ts_backend_for` decision chain is char-by-char equivalent to master's four sites, the instrumented assertion is discriminating,

  the `_TsEdit` nine-field AST empirically fully consumed); measured 197 cases green + architecture 37 passed +

  pyright 0 error.

- R2 newly found 4 minor items, all non-blocking, registered as TODO:

  1. `_hl_ts_session` lifecycle comment lags (`highlighting.py:169-174` does not mention

     the new write point of UI-thread synchronous rebuild setting it to None);

  2. `_ts_backend_for` lacks a direct unit test (the guard that the pinned key must not trigger `_ts()` import);

  3. `test_double_failure_returns_plain_text` trailing comment disagrees with the assertion

     (the self-heal semantics is not truly asserted);

  4. `test_highlighting.py:282` duplicates `asyncio.run(scenario())`

     (master pre-existing, not introduced by this branch).

- Execution record supplement: R2 measured `pytest tests/ -q -n auto` all green (~7 skipped).

- **Wrap-up gate (main agent personally, 2026-10-27, all parallel basis)**:

  1. `pyright yate/ tests/ tools/ pack/` → **0 errors, 0 warnings**, exit 0;

  2. `pytest tests/ -q -n auto` → **exit 0** (in this environment pytest -q does not print a summary line,

     rely on the exit code);

  3. `pytest tests/test_architecture.py -q` → **37 passed**, exit 0;

  4. `pytest tests/ --cov=yate --cov-branch -n auto` → **TOTAL 92%** (threshold

     75), exit 0;

  5. `tools.smoke_test run --jobs 4` → **117/117 scenarios passed**, exit 0.
