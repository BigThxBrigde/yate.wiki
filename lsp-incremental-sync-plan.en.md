# lsp-incremental-sync-plan (Gitee IKQQNM)

> Task: Change LSP didChange to incremental sync (range/rangeLength), with Full mode falling back based on server capability.

> worktree: `../yate-lsp-incremental-sync/`, branch `enh/lsp-incremental-sync` (baseline master cdb4e0b).

> Executors uniformly use the sandbox interpreter `.venv\Scripts\python.exe`; all commands first run `Set-Location d:\Programming\yate-lsp-incremental-sync`.

> Plan source: The main agent investigated in person (the plan-architect-designer subagent failed twice due to unregistered model; the task-specified model retry also failed; per task-orchestration.md §三 fallback, **subagent produced zero output**; this plan was produced by the main agent following the script).

## I. Goals and Non-Goals

### Goals

1. Client capability declaration changes to `textDocument.synchronization`: `{"didSave": True, "dynamicRegistration": False, "didChange": True}`, and declares incremental (change=2) in top-level form via `textDocumentSync: {"openClose": True, "change": 2, "save": True}`.

2. At startup, negotiate sync kind based on the server's `serverCapabilities.textDocumentSync`: if int, take the value directly; if object, take `.change`; default/invalid → Full (1). Full-only servers go through the existing full-content path, with zero fallback risk.

3. Incremental path: when the debounce window ends, perform a line-level aligned diff between the `last_synced` line snapshot and the new line list, producing **ordered contentChanges patches** (range in UTF-16 code unit coordinates, using the existing `_to_utf16`), without joining/serializing the full text.

4. Sync state switches from "full-text str" to "line snapshot": `OpenDocState.last_synced: tuple[str, ...]`, with the double-safeguard semantics (`last_synced_version` O(1) gate + content comparison) unchanged.

5. Failure-retry semantics unchanged: `state.version / last_synced / last_synced_version` are advanced only after the notify succeeds.

6. Diff guardrail: under the same edit sequence, the final text replayed by the incremental patch on the "server simulator" (applying contentChanges one by one per the LSP spec) is **byte-for-byte identical** to the text sent in Full mode.

### Non-Goals

- Do not implement LSP `workspace/didChangeWatchedFiles`, `willSave/willSaveWaitUntil`.

- Do not do dynamicRegistration (explicitly declared False in the declaration, maintaining the status quo).

- Do not change the debounce duration (`CHANGE_DEBOUNCE_S = 0.25`) or the completion/diagnostics paths.

- Do not do cross-server incremental semantic compatibility matrix tests (differential guardrail + real pyright integration test are the main acceptance criteria).

## II. Alternative Options and Rejection Rationales

- **[Rejected] Original issue direction: incremental material uses `buffer.take_dirty_range()` + undo `_Delta`**:

  1. `take_dirty_range` is a **consuming single-consumer contract** (`yate/editor_core/buffer.py:377`); the current consumer is the highlight diff (`yate/editor_view/highlighting.py:264`'s `_rebuild_tokens_on_edit` and `:434`'s worker drop-on-persist). If the LSP manager preempts the take, it breaks the correctness of the highlight diff (highlight misses after the range is consumed); the temporal coupling of multiple consumers is exactly the shape that perf-audit P2-API explicitly avoids;

  2. `_Delta` is internal to the undo stack (`buffer.py:62`); public reads require a new test-seam/public API, enlarging the buffer's public surface;

  3. Multiple edits within the debounce window need range-merge logic, whereas a line-snapshot diff naturally covers the composite effect of any number of edits.

  → **Adopt alternative**: the manager holds its own line snapshot (`last_synced` changed to `tuple[str, ...]`), and at `_flush_change` performs a line-level aligned diff against the new `buffer.lines`. The material is the existing double-safeguard state itself, with zero new contract coupling. This deviation is explicitly registered in §七.

- **[Rejected] Keep `last_synced` as full-text str + join before sending**: the core benefit of the incremental path is to avoid the O(document) `"\n".join` + encode + full-text pipe write on the client; if we still join, we only save on the server side, while the client serialization noise remains (issue problem statement item 3).

- **[Rejected] Only emit line-level whole-line patches without in-line refinement (all-at-once camp vs. refinement camp)**: line-level patches are correct but oversized (resending the whole line on every edit); in-line character-level prefix/suffix refinement shrinks the range, with low implementation cost (str prefix/suffix common-length + `_to_utf16`). **Adopt: deliver in two steps** — step 2 does line level first, step 3 does in-line refinement, with the diff guardrail guaranteeing equivalence throughout.

- **[Adopted] rangeLength sent along with the patch, counted in UTF-16 code units**: the LSP spec has marked rangeLength deprecated; servers do not rely on it; but including it aids debugging and partial compatibility with older servers, at low cost.

## III. Investigation Facts (file:line, same in worktree as master)

- `yate/editor_lsp/manager.py:46`: `_SYNC_FULL: int = 1` (the only sync kind constant).

- `manager.py:62-81`: `OpenDocState` (uri/config_name/client_key/language_id/version/last_synced/last_synced_version/doc).

- `manager.py:420-443`: `notify_edit` O(1) gate (`content_version == last_synced_version`) + `get_text()` double safeguard + 0.25s debounce.

- `manager.py:445-470`: `_flush_change` materializes full text → `_spawn_bg(_send_change(...))`.

- `manager.py:478-503`: `_send_change` full didChange (`contentChanges: [{"text": text}]`), advances state after success.

- `manager.py:41-42`: `_to_utf16` / `_from_utf16` re-exported from `yate.editor_lsp.parsing`.

- `yate/editor_lsp/parsing.py:43-63`: `_to_utf16(line, col)` (ASCII fast path + non-BMP double count) / `_from_utf16`.

- `yate/editor_lsp/client.py:236-255`: initialize result parsing point (`server_capabilities` stored as dict; `completionProvider` parsing precedent).

- `client.py:574-608`: `_initialize_params` client capability declaration (synchronization only `didSave`/`dynamicRegistration`).

- `yate/editor_core/buffer.py:377-396`: `take_dirty_range` (consuming) / `dirty_range` (read-only peek) contract.

- `buffer.py:62-72`: `_Delta(top, old, new)` line-range structure (this task does **not** depend on it; see rejection rationale).

- `tests/test_lsp.py:173+`: `ServerHarness` (loopback TCP fake server); `:792-794` existing full didChange assertion (`"text" in changed[0]["contentChanges"][0]`).

- Real server: `pyright-langserver.exe` on this machine's PATH (`D:\Python\Python313\Scripts\`), pyright declares change=2 (incremental), integration test is feasible.

- `py-tree-sitter`/`tree-sitter` 0.25.2 is unrelated to this task (belongs to the IKQQNO worktree).

## IV. Target Design

### 4.1 Sync State and sync kind (client.py + manager.py)

```mermaid

flowchart TD

    A["notify_edit(doc)"] -->|"O(1) gate: content_version == last_synced_version"| B{changed?}

    B -->|no| Z1["return"]

    B -->|yes| C["arm 0.25s debounce"]

    C --> D["_flush_change(doc, uri)"]

    D --> E{"sync_kind"}

    E -->|"Full (1)"| F["join lines -> text<br/>contentChanges: [text]"]

    E -->|"Incremental (2)"| G["diff(last_lines, new_lines)<br/>-> patch list (UTF-16 range)"]

    F --> H["didChange notify"]

    G --> H

    H -->|ok| I["advance version/last_synced/last_synced_version"]

    H -->|fail| J["keep stale -> next notify_edit retries"]

```

- `client.py`:

  - `_initialize_params`'s capabilities adds top-level `"textDocumentSync": {"openClose": True, "change": 2, "save": True}`; `textDocument.synchronization` keeps `didSave: True` (`save: True` moved into textDocumentSync; both coexisting is harmless — at execution time follow the server's actual behavior; after integration confirmation take one form, prefer keeping only the top-level `textDocumentSync`).

  - The initialize result parsing point (`client.py:243-254` precedent) adds a new `sync_kind: int` attribute: `caps["textDocumentSync"]` as int → take value (1/2); as dict → take `change`; default/invalid → 1 (Full). Constants `SYNC_FULL = 1` / `SYNC_INCREMENTAL = 2` defined in `client.py` (module level, imported by `manager.py`), `manager._SYNC_FULL` kept as Full-path internal discriminant or changed to reference the client constant (executor chooses one, keeping a single source of truth).

- `manager.py`:

  - `OpenDocState.last_synced: str` → `last_synced_lines: tuple[str, ...]` (at didOpen, `manager.py:388-394` stores `tuple(doc.buffer.lines)`); `last_synced_version` unchanged.

  - `notify_edit` double-safeguard second segment (`manager.py:432-436`'s `get_text()` + full-text comparison) changed to line-list comparison: `tuple(doc.buffer.lines) == state.last_synced_lines` (O(n) line comparison, no join, no encode).

  - `_flush_change`: `new_lines = list(doc.buffer.lines)` (read-only snapshot, no join); early-return on `new_lines == state.last_synced_lines`; branch by `client.sync_kind` to call `_send_change_full` (current `_send_change` renamed or name kept, internal Full branch) or `_send_change_incremental`.

  - `_send_change_incremental(client, uri, state, version, new_lines, buffer_version)`: call `yate.editor_lsp.diff.build_change_patches(state.last_synced_lines, new_lines)` to get the patch list → `contentChanges` entries `{"range": {...}, "rangeLength": n, "text": ...}` one by one → after success set `state.last_synced_lines = tuple(new_lines)`, advance version as before.

  - The full-content fallback send before `notify_saved` (`manager.py:544-551`) also goes through the branch.

  - The document-close path (didClose/drop) does not involve the `last_synced` shape, only follows the rename.

### 4.2 Incremental diff module (new file `yate/editor_lsp/diff.py`, new module within L0 package)

Pure functions, no I/O, no Textual dependency (editor_lsp is an L0 leaf, importing upper layers forbidden):

- `build_change_patches(old_lines: Sequence[str], new_lines: Sequence[str]) -> list[ChangePatch]`

  - Line-level alignment: common-prefix line count `pre`, common-suffix line count `suf` (non-overlapping); changed range `old[pre : len(old)-suf]` vs `new[pre : len(new)-suf]`;

  - If both sides within the range are completely equal (impossible, prefix/suffix already absorbed) → empty patch; range count is always exactly 1 contiguous range (guaranteed by prefix/suffix alignment);

  - In-line refinement: for the first line of the range compute char-prefix common length `pc`, for the last line compute char-suffix common length `sc` (satisfying `pc + sc <= min(len(old_first), len(new_first))` and the corresponding constraint for the last line, and not crossing intermediate lines) → shift start column right by `pc`, shift end column left by `sc`;

  - `ChangePatch` (`@dataclass(frozen=True)`, defined within the module, no new Protocol) fields: `start_row/start_col_utf16/end_row/end_col_utf16/range_length_utf16/text` (text is the replacement text);

  - range coordinates are based on **old_lines** (old document): `start = (pre + 0 in-line refined row, utf16(old_first[:pc]))`, `end = (last_old_row, utf16(old_last with suffix sc removed))`;

  - `range_length_utf16`: total UTF-16 code unit count of the replaced segment (old coordinates) (across lines counting +1 per line end per LSP newline convention: rangeLength counting is ambiguous about whether to count newlines — **at execution time follow the differential guardrail's empirical result — the simulator applies only by range+text, rangeLength is only attached and not involved in comparison**);

  - `text`: `"\n".join(new_lines contracted range content)`;

  - All go through `_to_utf16` (`from yate.editor_lsp.parsing import _to_utf16`, absolute import; within-package re-export precedent `manager.py:41-42`).

- Boundary: full deletion (new_lines empty and old non-empty) → single patch covering the whole text; first incremental after didOpen (old == new? impossible, early-return); in-line refinement and multi-byte/astral: char prefix/suffix compared by Python str (code point), `_to_utf16` converts to UTF-16 — the diff guardrail covers with astral-char cases.

### 4.3 Server Simulator (diff guardrail, tests side)

`tests/test_lsp_diff.py` implements `apply_changes(snapshot_lines, content_changes) -> list[str]`: applies one by one per the LSP spec (range UTF-16 → code point conversion via `_from_utf16`, split replacement text by lines and insert), UTF-16 conversion implemented independently on the simulator side (not reusing diff.py's forward logic, to avoid same-source error mutual confirmation — the simulator only uses `parsing._from_utf16` and protocol semantics).

## V. Step-by-Step Implementation Plan (Waves and Exclusive Files)

### Wave a (2 members in parallel)

**A1: client.py capability declaration and sync kind parsing**

- Input: this plan §三/§4.1; exclusive files: `yate/editor_lsp/client.py`, `tests/test_lsp.py` (only adding client-side test segment).

- Output: capabilities include `textDocumentSync`; `LspClient.sync_kind` parsed per §4.1 (int/object/default three forms unit-tested, including invalid value falling back to Full).

- Acceptance commands:

  ```powershell

  .venv\Scripts\python.exe -m pytest tests/test_lsp.py -q

  .venv\Scripts\python.exe -m pyright yate/editor_lsp/client.py

  ```

**A2: diff.py pure functions + diff guardrail**

- Input: this plan §4.2/§4.3; exclusive files: `yate/editor_lsp/diff.py` (new), `tests/test_lsp_diff.py` (new).

- Output: `build_change_patches` + `ChangePatch`; guardrail cases:

  1. Random diff: fixed seed, random documents (including astral chars/empty lines/CJK) + random edit sequences (insert/delete/cross-line/whole-line replacement), each step: simulator applies incremental patch == full text, **default 2000 groups** (CI standard), **100000 groups** when `YATE_LSP_DIFF_STRESS=1` (run once by main agent at closeout and backfill the number);

  2. Targeted cases: astral chars (U+1F600 etc.) before/after edit points, line start/line end/empty line, full-text delete-to-empty, first-line edit;

  3. Simulator itself: `_from_utf16` round-trip identity.

- Acceptance commands:

  ```powershell

  .venv\Scripts\python.exe -m pytest tests/test_lsp_diff.py -q

  .venv\Scripts\python.exe -m pyright yate/editor_lsp/diff.py tests/test_lsp_diff.py

  ```

### Wave b (1 member serial, depends on both Wave a APIs)

**B1: manager.py wiring**

- Input: this plan §4.1 + A1's `sync_kind` API + A2's `build_change_patches` signature; exclusive files: `yate/editor_lsp/manager.py`, `tests/test_lsp.py` (manager-side cases).

- Output:

  1. `OpenDocState.last_synced_lines` line-snapshot migration (didOpen/notify_edit/_flush_change/notify_saved full chain);

  2. `_flush_change` branches by `client.sync_kind`; incremental path does zero join (only Full path joins);

  3. Failure-retry semantics preserved (advance only after notify succeeds);

  4. Tests: fake client asserts incremental mode contentChanges contains range and **does not contain full-text text** (text equals the patch text); Full mode (server declares 1 / default) behavior fully compatible with existing cases; simulator replays diff (same edit sequence, incremental final state == full text, at manager level).

- Acceptance commands:

  ```powershell

  .venv\Scripts\python.exe -m pytest tests/test_lsp.py tests/test_lsp_diff.py -q

  .venv\Scripts\python.exe -m pyright yate/editor_lsp/manager.py

  ```

### Wave c (1 member serial, depends on B1)

**C1: Real server integration test (pyright-langserver)**

- Input: B1's completed incremental path; exclusive file: `tests/test_lsp_real_server.py` (new).

- Output: pytest cases using the same stdio shape as `ServerHarness` (or directly spawn `pyright-langserver --stdio`): initialize → negotiate sync_kind=2 → didOpen → multi-step edits → assert (a) the client's didChange is a range patch; (b) pyright returns diagnostics normally (indirect evidence that document state does not drift); (c) `server_capabilities` negotiation chain real data. `skipif shutil.which("pyright-langserver") is None` (skip when CI has no pyright, not blocking the gate).

- Acceptance commands:

  ```powershell

  .venv\Scripts\python.exe -m pytest tests/test_lsp_real_server.py -q -rs

  ```

### Closeout (main agent in person)

Full gate (task-orchestration.md §二.7 parallel standard) + `YATE_LSP_DIFF_STRESS=1` diff stress round + doc backfill + commit (one per step, `git-commit-message.md` format, commit only, no push).

## VI. Risk List and Rollback Path

| Risk | Level | Mitigation/Guardrail |
|---|---|---|
| UTF-16 coordinate conversion boundary (astral chars) | Medium | A2 targeted cases + random diff must include astral; `_to_utf16`/`_from_utf16` round-trip identity |
| Server-to-server incremental implementation differences | Medium | Negotiation defaults to falling back to Full (zero-risk path); real pyright integration test; Full path kept unchanged |
| In-line refinement boundary (prefix+suffix crossing range) | Medium | Refinement length constraint self-checked within diff.py (fall back to line-level patch if out of bounds); diff guardrail |
| State inconsistency after notify failure | Low | Current "advance only on success" semantics preserved as-is; failure path covered by existing tests |
| Full↔incremental negotiation before initialize (timing) | Low | A READY must precede didOpen (current gate already guarantees); sync_kind is on the client, which is READY when read |
| Memory: line-snapshot tuple and buffer.lines reference | Low | last_synced_lines is an independent tuple (snapshot at didOpen moment), same size as the old full-text str, no extra residence |
| Rollback: all changes committed wave-by-wave on the `enh/lsp-incremental-sync` branch; if any wave fails, revert its commits; negotiation falling back to Full guarantees worst-case behavior equivalent to master.

## VII. Deviation Register

1. **Incremental material does not use `take_dirty_range()` + `_Delta`** (issue fix direction 2), changed to line-snapshot diff. Rationale in §二 rejection item 1: consuming single-consumer contract conflicts with highlight diff + undo stack structure should not be made public + snapshot diff naturally covers multi-edit composition. Reuse of `_to_utf16` is consistent with the issue direction.

2. **rangeLength not involved in diff comparison** (simulator applies by range+text): LSP has deprecated this field; server semantics are based on range; the field is still sent for debugging.

3. Real server integration test chose pyright (pylsp not installed, probing failed); pyright declares incremental, satisfying the "at least one real incremental server" acceptance.

## VIII. Mermaid: Negotiation and Fallback

```mermaid

sequenceDiagram

    participant Y as yate client

    participant S as LSP server

    Y->>S: initialize (client caps: textDocumentSync.change=2)

    S-->>Y: result (server caps: textDocumentSync)

    Note over Y: sync_kind = parse(caps) or Full

    Y->>S: textDocument/didOpen

    loop each debounce window (content changed)

        alt sync_kind == 2 (incremental)

            Y->>S: didChange contentChanges=[{range, rangeLength, text}]

        else sync_kind == 1 / default (Full)

            Y->>S: didChange contentChanges=[{text: full}]

        end

    end

    S-->>Y: publishDiagnostics (no drift)

```

## IX. Execution Log (closeout backfill, 2026-10-27)

- **Wave deliverable commits**: `8ef9107` (A1 client capability declaration + sync kind parsing) →

  `47fbd5f` (A2 diff module + diff guardrail) → `a4b3359` (B1 manager wiring) →

  `1e8782b` (C1 pyright real integration test). Execution mode: plan-architect-designer

  failed twice due to unregistered model (task-specified model retry also failed), plan

  produced by main agent in person per script; plan-executor four spawns all succeeded,

  deliverables each independently reviewed by main agent (rerun pytest + pyright all green).

- **Review numbers** (main agent rerun): `tests/test_lsp.py + tests/test_lsp_diff.py`

  66 passed (including 2000 random guardrail groups); `tests/test_lsp_real_server.py` 1 passed;

  stress round `YATE_LSP_DIFF_STRESS=1` (100000 groups) exit code 0.

- **C1 integration observation (pyright-langserver real process)**: negotiation returned

  `textDocumentSync: 2` (int form) → `client.sync_kind == SYNC_INCREMENTAL`;

  3 steps of real debounced edits each produced exactly 1 didChange, contentChanges all

  range/rangeLength patches with text non-full; diff simulator replayed final state

  byte-for-byte identical to buffer text (no drift); publishDiagnostics returned normally

  (including error-level diagnostics).

- **Appended deviation (B1, accepted by main agent ruling)**: P5 guard case

  `test_notify_edit_skips_full_text_materialization_on_same_version`'s

  `get_text()` materialization count assertion 1/2 → 0/0 — after line-snapshot comparison

  the edit path no longer materializes full text, stronger guard intent ("no full-text

  materialization").

- **Pre-existing defect found in integration (separate item, out of scope of this task)**:

  pyright echoes URI as `file:///d%3A/...` (lowercase drive letter + escaped colon),

  inconsistent with `protocol.path_to_uri` (`Path.as_uri()` → `file:///D:/...`), causing

  `_diagnostics` storage key and `diagnostics_for(doc)` query key mismatch,

  `publishDiagnostics` placement failure (line-coordinate UTF-16 conversion skipped).

  Pre-existing master behavior, not introduced by this task.

## X. Iteration Wave F (Review R1, code-review-expert conclusion "needs iteration")

R1 empirical evidence: the only full pytest failure `test_source_files_within_size_threshold`

(manager.py 854 lines); incremental patch re-send drift reproduced end-to-end

(`server=['XXabc','']` vs `buffer=['Xabc','']`); diff.py algorithm 400k exhaustive

pairwise comparisons zero counter-examples.

**F1 fix scope** (exclusive: `yate/editor_lsp/manager.py`, `yate/editor_lsp/diff.py`,

`tests/test_lsp.py`, `tests/test_lsp_diff.py`):

1. **[blocker] manager.py exceeds 800 lines** (854 lines, architecture guard failure):

   wire-format assembly sunk into `diff.py` (add `build_content_changes(old_lines, new_lines)

   -> list[dict]`, returns LSP wire dict list), manager keeps only send orchestration;

   **forbidden** to add manager.py to `SIZE_EXEMPT_FILES` (that file is "already split

   out of the list", re-exempting equals rolling back the refactor result).

   Acceptance: `tests/test_architecture.py` all pass.

2. **[blocker] Incremental patch re-send drift** (`request_completion` fallback send

   interleaves with in-flight `_send_change_incremental`, same stale snapshot computes

   same patch sent twice → duplicate insertion): per-uri in-flight gate — register uri

   when the send task starts, release in finally; `_dispatch_change` entry skips directly

   if that uri is already in-flight (in-flight send content and fallback content are

   same-source, skipping is equivalent and idempotent). Add manager-level concurrency

   case (notify suspended + request_completion races in → assert didChange sent only

   once, simulator replays final state == buffer text).

3. **[major] bool-gate test anchoring**: `test_sync_kind_invalid_values_fall_back_to_full`

   adds `{"textDocumentSync": True}` → Full assertion (client.py belongs to A1 deliverable,

   this change lands in tests/test_lsp.py).

4. **[minor] diff.py cleanup**: unify the duplicated `range_length` calculation across

   the three pure-line-deletion branches; change the unreachable `if not new_mid` branch

   in `_replacement_text` to an explicit contract assertion.

5. **[major→docstring] test_lsp_diff.py module docstring declares `apply_changes` as a

   cross-test-file public utility** (imported in two places: test_lsp.py /

   test_lsp_real_server.py, rename must be synced).

## XI. R2/R3 Re-review Log (2026-10-27)

- **R2** (after commit 9017bc7): R1's six fixes confirmed effective, but blocker-2's

  "skip" fix direction introduced new blocker N1 — the in-flight gate's bare return

  discards edits within the in-flight window (master baseline comparison count_final

  2→1, measured DRIFT: True); additionally N2 major (didChange goes online after didClose,

  pre-existing timing + gate amplification) and N3/N4 minor. Conclusion "needs iteration".

- **F3** (commit ea96fc6, main agent adopts reviewer's "wait" direction): per-uri

  `asyncio.Lock` serialization replaces the skip-style gate (the woken waiter re-diffs

  against the advanced snapshot, empty patch early-returns); `_send_change` adds an

  open-state pre-check before await; adds two regression guardrail cases (edits during

  in-flight not lost, didClose race not going online).

- **R3**: N1/N2 both confirmed fixed (negative drill endorsement: revert skip semantics →

  guardrail case fails; remove pre-check → race case fails). Conclusion "**mergeable**".

  Newly found N5/N6 major are both **pre-existing defects** (master same-window measured

  versions=[2,2,2] with duplicate full sends, this branch already improved), with minimal

  fix attached; N7/N8/N9 minor.

- **F4 (main agent in person, R3 fix tidy-up)**: wire version assigned inside lock

  (`state.version + 1` computed now, caller no longer passes in) → N6; `on_document_closed`

  cleans lock entry + lock cleanup condition changed to state identity comparison → N5/N8;

  sync.py docstring old parameter name fix → N7; two guardrail cases add assertions

  (version strictly increasing, lock cleaned after close). Measured 70 cases + architecture

  37 + pyright 0 error, manager.py 740 lines.

- **Closeout gate (main agent in person, 2026-10-27, all parallel standard)**:

  1. `pyright yate/ tests/ tools/ pack/` → **0 errors, 0 warnings**, exit 0;

  2. `pytest tests/ -q -n auto` → **exit 0** (3102 collected; in this env pytest -q

     does not output a summary line, rely on exit code);

  3. `pytest tests/test_architecture.py -q` → **37 passed**, exit 0;

  4. `pytest tests/ --cov=yate --cov-branch -n auto` → **TOTAL 92%** (threshold

     75), exit 0;

  5. `tools.smoke_test run --jobs 4` → **117/117 scenarios passed**, exit 0.

## XII. Branch Merge and Minor Cleanup (user instruction, 2026-10-27)

**Merge**: in this worktree run `git merge enh/ts-incremental-parse` (both branches share

master baseline cdb4e0b, changed files completely non-overlapping, expected conflict-free;

on conflict, use the two branches' plan docs as the adjudication source); after merge

rename branch `enh/lsp-incremental-sync` → `enh/lsp-ts-incremental`.

`d:\Programming\yate-ts-incremental-parse` worktree kept on the old branch name, untouched.

**Minor fix list** (source: both plans §十一 and the pr-review report; each with the

reviewer-provided fix):

| # | Item | File | Fix |
|---|---|---|---|
| M1 | `_hl_ts_session` lifecycle comment lagging (TS R2 M-1) | `yate/editor_view/highlighting.py:169-174` | Add to the top comment one sentence: "UI-thread synchronous rebuild also sets None" |
| M2 | `_ts_backend_for` lacks direct unit test (TS R2 M-2) | `tests/test_syntax_engine.py` | New case: monkeypatch `engine._ts` to fail, assert pinned key returns None and does not touch `_ts()` |
| M3 | Double-failure case comment and assertion mismatch (TS R2 M-3) | `tests/test_ts_backend.py` | Make the self-heal assertion real (after `_update` throws once inside patch block, assert subsequent update goes through `_full`/recovers normal), sync comment |
| M4 | Duplicate `asyncio.run(scenario())` (TS R2 M-4, master pre-existing) | `tests/test_highlighting.py:282` | Remove one duplicate call |
| M5 | session filetype byte-by-byte comparison (TS R2 minor 9) | `yate/editor_syntax/ts_backend/backend.py` + `engine.py` | Normalized key comparison: backend stores normalized key `_filetype_key` (`.lower().lstrip(".")`), update/judgment use key comparison; engine incremental-entry session match judgment synced; add targeted case (".py" and "py" reuse session) |
| M6 | `_bytes_before` recomputed O(rows) per range (TS R2 minor 10) | `yate/editor_syntax/ts_backend/backend.py` | `_update` computes prefix-sum array once before the multi-range loop, `_region_edit` looks up O(1); diff guardrail as backstop |
| M7 | Integration skip hygiene (LSP R1 minor 7) | `tests/test_lsp_real_server.py` | After successful negotiation, print the negotiated `sync_kind` and the server-declared form, leaving troubleshooting clues |

**Not done (registered rationale)**: migrating cross-test-file import `apply_changes` to

`tests/lsp_sim.py` (R1 confirmed non-blocking, docstring declaration plan already landed,

migration benefit low); TS capture-chain localization (candidate for separate item, not minor).

**Execution log (2026-10-27)**:

- Merge: `964add9` (ort strategy, zero conflict), branch renamed `enh/lsp-ts-incremental`;

- M1-M7: plan-executor completed in one pass (commit `bcf607b`), main agent independently

  reviewed all green;

- Merged-branch full gate (main agent in person, all parallel standard): pyright

  `yate/ tests/ tools/ pack/` **0 errors** exit 0; `pytest tests/ -q -n auto` **exit 0**

  (3123 collected); architecture **37 passed** exit 0; coverage **TOTAL 92%** exit 0;

  smoke **117/117** exit 0;

- Workspace clean; two old branches (`enh/lsp-incremental-sync` reference migrated with

  the rename, `enh/ts-incremental-parse` kept on the ts worktree) not pushed.
