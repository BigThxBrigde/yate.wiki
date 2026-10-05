# diff-tool-plan (Gitee issue IKJC88: FEAT — diff tool implementation and integration)


> **Implementation status**: ✅ Implemented — 2026-10-05 full audit: document self-report consistent with code artifacts.

> This file is the master plan: goals / non-goals, design decisions, alternatives and rejections, wave table, risks and rollback.

> The concrete change locations, three-element tests, and acceptance commands for each wave are self-contained in each sub-plan.


## I. Research Conclusions (fact list, all reviewed)


| # | Fact | Location |
|---|---|---|
| F1 | argparse entry: `build_parser()` defines all arguments, `main()` handles side commands first then lazily loads `YateApp` | [cli.py:38-174](../../yate/cli.py#L38-L174), [cli.py:177-220](../../yate/cli.py#L177-L220) |
| F2 | Full-screen overlays uniformly go through `OverlayFlows.push` (clears prompt then pushes); already has five kinds: help/manual/changelog/palette/screensaver | [overlays.py:72-85](../../yate/overlays.py#L72-L85), [overlays.py:87-167](../../yate/overlays.py#L87-L167) |
| F3 | overlay base class `_OverlayScreen(ModalScreen[None])`: esc/q/ctrl+c closes, `DEFAULT_CSS = load_tcss(...)` | [modals.py:22-41](../../yate/editor_view/modals.py#L22-L41) |
| F4 | During modal screen, `Editor.handle_key` directly returns False (modal owns input, no secondary dispatch) | [editor.py:549-550](../../yate/editor.py#L549-L550) |
| F5 | `EditorView` is the renderer bound to `PaneRegistry`+leaf: theme self-held (`theme.subscribe`), `apply_slim_scrollbars` instance injection, on_key processes then `event.stop()` | [editor_view/editor.py:252-259](../../yate/editor_view/editor.py#L252-L259), [editor_view/editor.py:302-311](../../yate/editor_view/editor.py#L302-L311) |
| F6 | `TextBuffer.replace_range(start, end, text)` supports line-level replacement, snapshot/undo free (`undo()`) | [buffer.py:384](../../yate/editor_core/buffer.py#L384), [buffer.py:260](../../yate/editor_core/buffer.py#L260) |
| F7 | `Document.open`/`save`/`modified`: path+buffer+persist trinity; session.open creates empty buffer for non-existent files | [document.py:63-76](../../yate/editor_core/document.py#L63-L76), [session.py:97-116](../../yate/session.py#L97-L116) |
| F8 | Key notation `<alt-up>/<alt-down>/<alt-left>/<alt-right>` already supported in `KEY_ALIASES`/`SPECIAL_KEYS` | [keymaps/base.py:79-82](../../yate/keymaps/base.py#L79-L82) |
| F9 | `:command` registered in `register_commands(registry, editor)`, allows importing editor (R5 direction) | [commands.py:37-38](../../yate/commands.py#L37-L38) |
| F10 | Architecture guards: `UI_FROZEN_FILES` (R11 whitelist) and `UI_FREE_PACKAGES/FILES` (R4) are both in-test data tables | [test_architecture.py:98-154](../../tests/test_architecture.py#L98-L154) |
| F11 | R13: components self-hold theme (subscribe `theme.subscribe`), scrollbar per-widget injection; L3 forbids modifying `.styles.*` | rules §I R13 |
| F12 | Capability injection (IKJB0Q): verb = bound-method injection, state query = semantic Callable; flow modules must not hold `self.app` | [test_architecture.py:678-688](../../tests/test_architecture.py#L678-L688) |


## II. Goals and Non-Goals


### Goals


1. L0 pure diff engine: line-level 2way hunk, intra-line character-level alignment highlight ranges, 3way merge region classification, implemented with stdlib difflib, zero new dependencies.

2. L2 diff view: full-screen `DiffScreen` (2way two-column / 3way three-column), each column `DiffPane` renders one side's file, diff coloring + intra-line highlighting + synchronized navigation.

3. Shortcuts: Alt+Up/Down previous/next difference; Alt+Left/Right copy to left/right (WinMerge semantics, target-side direction); Enter/e enter edit mode (required for 3way); edit-mode basic keys follow current keymap (vsc/vim two bounded sub-tables); Ctrl+S save focused side; Ctrl+Z undo; Tab/Shift+Tab switch focus; Esc/q close (unsaved changes require confirmation).

4. `:diff [--3way] f1 f2 [f3]` command; CLI `yate --diff f1 f2 [f3] [--3way]`.

5. Architecture guards sync: R11 whitelist registration, R4 guard surface expanded to `editor_core`.


### Non-Goals


- No editor-core-level diff (does not enter pane/tab system, does not change `session.py`'s Leaf/Split model).

- No full keymap parity (vim operators/registers/marks, vsc multi-cursor are not in diff edit mode).

- No persistent alignment-follow for free intra-line scrolling (navigation jumps align; mouse wheel scrolls only the current side).

- No diff result export/patch files, no recursive directory comparison (WinMerge directory-tree feature).

- No new bilingual-manual sections within this plan (can be a later independent task, following `doc-conventions.md` §III).

- Extra-large files (> 20000 lines/side) rejected with a prompt (to prevent UI thread blocking; async tokenize deferred to later).


## III. Design Decisions


### D1 diff algorithm: stdlib difflib (rejected external libraries and git subprocess)


- **Choice**: `difflib.SequenceMatcher(a, b, autojunk=False)` line-level opcodes → hunk; for replace-type hunks, run a character-level `SequenceMatcher` on both sides' lines to get intra-line highlight ranges. 3way = two 2way passes (base↔local, base↔remote) merged and classified by base line range.

- **Rejected diff-match-patch**: adds a third-party dependency, and its patch model mismatches the need for "line-level hunk navigation + whole-block copy"; difflib is pure stdlib and behavior is testable.

- **Rejected `git diff --no-index` subprocess**: introduces external process dependency and fragile output parsing; fails outright on Windows without git.

- **autojunk trap**: default `autojunk=True` treats high-frequency lines as junk when sequence >200 elements, causing wrong hunks — explicitly pass `autojunk=False` in constructor, and lock it down with a guard case of 300+ lines of single-spot modification (plan-a test T5).


### D2 diff view form: standalone ModalScreen + dedicated DiffPane (rejected embedding in pane, rejected reusing EditorView)


- **Choice**: `DiffScreen(ModalScreen[None])` (in `yate/editor_view/diffview.py`), pushed by `OverlayFlows.open_diff` (F2 pattern). Each column is a dedicated `DiffPane(ScrollView)`: read-only rendering + controlled write in edit mode.

- **Rejected embedding in tab/pane system**: the Leaf of the pane tree is a "single-document slot" (session.py L1 model); diff needs cross-column locked scrolling and hunk binding, which would require changing the L1 model + PaneManager + WindowFlows — blast radius far exceeds benefit; overlay screen is the established full-screen tool pattern (same kind as help/manual/palette).

- **Rejected reusing EditorView**: EditorView hard-binds `PaneRegistry`/leaf_id/LSP/highlight worker (F5); constructing a fake leaf violates the "pane model belongs to L1" guard spirit; diff-column rendering (± badges, intra-line highlighting, no cursor state) differs too much from it. A dedicated DiffPane is actually smaller.

- **Edit mode**: DiffScreen holds a `KeymapSet` (already injected by OverlayFlows), selecting vsc/vim two **bounded key tables** by `keymaps.name` (module-level function tables, not new classes): vsc = arrow keys/Home/End/Backspace/Delete/Enter/direct input/Ctrl+Z; vim = normal (h j k l 0 $ x dd i a o) + insert (input/Enter/Backspace/Esc). All writes go through `TextBuffer`'s existing methods (F6), undo free.


### D3 Data Model and Navigation


- L0 data (`yate/editor_core/diff.py`, all frozen dataclass):

  - `DiffHunk(kind: "replace"|"insert"|"delete", a_start, a_end, b_start, b_end)` — 0-based half-open intervals;

  - `DiffResult(hunks, a_lines, b_lines)` + `align(row) -> int` (left-line → right-line anchor mapping, for sync scrolling);

  - `MergeRegion(kind: "same"|"local"|"remote"|"both"|"conflict", base_start/end, local_start/end, remote_start/end)`;

  - pure functions `diff_lines` / `diff_words` / `diff3_regions` / `hunk_replacement(target, hunk, source, copy_into) -> tuple[Pos, Pos, str]` (returns the `replace_range` triple).

- Navigation: `DiffScreen._current: int` is the hunk/region index, Alt+Up/Down steps and **clamps without wrap-around** (prompt at bottom/top), both sides (three for 3way) scroll to that difference's start line (`align` mapping), current difference row highlighted.


### D4 Copy-to-left/right semantics (rejected "selection-region copy")


- **WinMerge semantics (direction = target side)**: Alt+Right = apply the entire block of **left-side content** in the current difference to the right; Alt+Left = reverse. Under 3way acts on the local↔remote pair (base is not a copy target, edit mode overrides it).

- Implementation: L0 `hunk_replacement` computes the target side's `(start, end, text)` → `TextBuffer.replace_range` (F6, snapshot auto-pushed to undo stack) → recompute diff fully, re-anchor `_current` near by line number. If target `buffer.read_only` → reject with prompt (R-style feedback).

- **Rejected "selection-region copy"**: the operating unit of the diff tool is the difference block; selection-region semantics introduces dual-side cursor-state sync complexity, not in v1.


### D5 3way roles: base / local / remote (git merge convention)


- Both CLI and `:diff` interpret the three files in `base local remote` order (noted in `--help` and page header).

- Conflict-free regions: single-side `local`/`remote` changes shown as ordinary differences; identical changes on both sides → `both`; both changed and differ → `conflict` (dedicated background + `!` badge).

- Edit mode: Enter/e enters focused column, Tab switches columns (Ctrl+1/2/3 jump directly to base/local/remote).


### D6 Save Strategy


- Ctrl+S saves focused side `Document.save()` (F7, EOL/encoding reuse Document mechanism); page header shows modified marker (`●`) per column.

- Esc/q close: any side modified → first press only prompts "unsaved changes — press esc again", second press pops (to prevent diff-screen documents, not in main session, from being lost on close).


### D7 Architecture Placement (each touched clause annotated)


| New/Changed | Layer | File | Clause |
|---|---|---|---|
| New | L0 | `yate/editor_core/diff.py` (pure stdlib, no Textual) | R4 (guard surface expanded into `editor_core`, see plan-c); R6/R12/R2 |
| New | L2 | `yate/editor_view/diffview.py` (DiffScreen + DiffPane) | R3 (no import of upper layers); R13 (theme.subscribe self-draw + `apply_slim_scrollbars(self)`); R10 (edit mode consumes then stops; nav mode bubbles to screen BINDINGS) |
| New | Resource | `yate/resources/diff-view.tcss` (`load_tcss` loaded as `DiffScreen.DEFAULT_CSS`) | R9: screen is not a shell compose-tree member, internal ids (`#diff-header`/`#diff-body`/`#diff-hint`) are screen-owned (precedent `#overlay`), **does not change app.tcss** |
| Changed | L3 | `yate/overlays.py` add `open_diff()` | **R11**: new import `yate.editor_view.diffview` must be registered in `UI_FROZEN_FILES["overlays.py"]` (plan-c T1); does not hold App handle (R12 capability injection already satisfied: push_screen etc. are already injected callbacks) |
| Changed | L3 | `yate/commands.py` add `:diff` | R5 (commands→editor one-way); R7 unaffected (still only app.py loads the table) |
| Changed | L4 | `yate/cli.py` add `--diff`/`--3way`/`--2way` | R1 unchanged (only cli imports app) |
| Changed | L4 | `yate/app.py` stores CLI diff request and triggers via `call_after_refresh` on `on_mount` | L4 only does lifecycle orchestration |
| Changed | Guard | `tests/test_architecture.py`: `UI_FROZEN_FILES` registration + `UI_FREE_PACKAGES` adds `"editor_core"` | R11/R4 |


```mermaid

flowchart TB

    subgraph L4["L4 shell"]

        CLI["cli.py<br/>--diff/--3way parse+validate"] --> APP["app.py<br/>store request, after on_mount call_after_refresh"]

    end

    subgraph L3["L3 scheduling"]

        CMD["commands.py<br/>:diff parse"] --> OV["overlays.py<br/>open_diff() push"]

    end

    subgraph L2["L2 components"]

        SCR["DiffScreen (ModalScreen)<br/>nav/copy/edit key-table/save guard"]

        PANE["DiffPane (ScrollView) x2..3<br/>diff coloring render, theme self-held"]

    end

    subgraph L0["L0 leaf"]

        DIFF["editor_core/diff.py<br/>diff_lines/diff_words/diff3_regions/hunk_replacement"]

        BUF["editor_core TextBuffer/Document<br/>replace_range/undo/save"]

    end

    APP --> OV

    CMD --> OV

    OV --> SCR

    SCR --> PANE

    SCR --> DIFF

    PANE --> DIFF

    SCR --> BUF

    style L4 fill:#e1bee7

    style L3 fill:#c8e6c9

    style L2 fill:#bbdefb

    style L0 fill:#fff3e0

```


### D8 Startup Sequence (CLI and :diff same path)


```mermaid

sequenceDiagram

    participant U as User/terminal

    participant CLI as cli.py

    participant APP as YateApp (L4)

    participant OV as OverlayFlows (L3)

    participant SCR as DiffScreen (L2)

    U->>CLI: yate --diff a b [--3way]

    CLI->>CLI: validate (2/3 files, mutually exclusive with positional args)

    CLI->>APP: YateApp(diff_files=[a,b], diff_three_way=...)

    APP->>APP: Editor construction and on_mount complete normally

    APP->>OV: call_after_refresh → open_diff(paths, three_way)

    OV->>OV: validate files exist (missing file = reject + prompt)

    OV->>SCR: push(DiffScreen(...))

    SCR->>SCR: read disk, build Document → L0 diff_lines/diff3_regions → render

    Note over SCR: Esc double-confirm close → pop_screen

```


In-editor path `:diff f1 f2`: after commands.py parses, it calls `editor.overlays.open_diff(...)`, converging with CLI at the same entry (avoid dual-implementation drift).


## IV. Alternative Proposals and Rejection Reasons (summary)


1. **Embed in tab/pane system** (Leaf two-column + locked scrolling) — rejected: requires changing L1 pane model and PaneManager/WindowFlows, violates the "pane model belongs to L1" minimal-change principle, and tab semantics (single document) conflict with diff (2-3 document linkage).

2. **Reuse EditorView as diff column** — rejected: PaneRegistry/leaf/LSP/highlight worker strongly coupled, fake leaf violates pane-model ownership; rendering needs differ.

3. **External library diff-match-patch / git subprocess** — rejected: see D1.

4. **Standalone `diff_flows.py` flow module** — rejected (lightweight reason): OverlayFlows is already the home of full-screen overlays (per module docstring), open_diff is only ~15 lines; a standalone module only adds one more UI_FROZEN_FILES registration surface and one more Editor assembly point.


## V. Wave Table (sole basis for task-coordinator scheduling)


| wave | Sub-plan | Exclusive files | Dependency |
|---|---|---|---|
| wave-1 | [plan-a (L0 diff engine)](diff-tool-plans/diff-tool-diff-engine-plan-a.md) | `yate/editor_core/diff.py`, `tests/test_editor_core_diff.py` | none |
| wave-2 | [plan-b (L2 diff view)](diff-tool-plans/diff-tool-diffview-plan-b.md) | `yate/editor_view/diffview.py`, `yate/resources/diff-view.tcss`, `tests/test_diffview.py` | all wave-1 acceptance passed |
| wave-3 | [plan-c (L3/L4 integration + guards)](diff-tool-plans/diff-tool-integration-plan-c.md) | `yate/overlays.py`, `yate/commands.py`, `yate/cli.py`, `yate/app.py`, `tests/test_architecture.py`, `tests/test_cli.py`, `tests/test_diff_integration.py` | wave-2 acceptance passed |


- Files within a wave do not overlap, can run in parallel (each wave is actually a single plan, serial progression, no parallel-conflict surface).

- Each wave's acceptance command must exit 0 before next wave; final full gate: `python -m pyright yate/ tests/ tools/` zero diagnostics + `.venv\Scripts\python.exe -m pytest tests/ -q` all green.


## VI. Risk List and Rollback


| # | Risk | Mitigation | Rollback |
|---|---|---|---|
| R-1 | difflib autojunk produces wrong hunks for files >200 lines | construct explicit `autojunk=False` + plan-a guard case | plan-a standalone revert |
| R-2 | Large file O(n²) blocks UI thread | 20000 lines/side soft cap reject + prompt (plan-b validation) | cap is a constant, adjustable/removable |
| R-3 | Windows terminal swallows alt+arrow keys | keyproto already supports alt chords (F8); also add ctrl+up/ctrl+down redundant nav bindings | key-table is data, zero structural change |
| R-4 | R10 secondary-dispatch regression (edit mode swallows/leaks keys) | edit mode DiffPane consumes then `stop()`; nav mode keys bubble once to screen; during modal `Editor.handle_key` directly returns False (F4); plan-c integration case verifies keys fall back to editor after close | plan-c revert does not affect L0/L2 |
| R-5 | diff-screen documents not in main session, changes lost on close | double Esc confirm + header modified badge (plan-b case) | behavior is screen-internal state machine |
| R-6 | `--diff` ambiguity with positional/nargs parsing | positional arg + --diff coexisting → parser.error; plan-c CLI case locks it | cli validation is pure pre-check, failure exits code 2 |
| R-7 | R11/R4 guard-surface expansion accidentally breaks existing | plan-c first runs full architecture tests to confirm `editor_core` is clean before registration | data table revert one line |
| R-8 | copy to read_only side silently fails | `BufferReadOnlyError` caught → prompt (reuse editor.py:649 pattern) | — |


## VII. Acceptance Total Gate (wrap-up)


```
python -m pyright yate/ tests/ tools/

.venv\Scripts\python.exe -m pytest tests/ -q

```


After both are zero-diagnostic/all-green, backfill each sub-plan's "execution record" and commit per `git-commit-message.md` (suggest one commit per wave: `feat(diff): ...`).


## VIII. Execution Record (closed-loop wrap-up backfill, 2026-10-02)


### Execution Overview


- worktree: `feat/diff-tool` branch (standalone `.venv`, self-verified `import yate` points to worktree).

- All three waves serially completed, each wave's acceptance command exited 0:

  - wave-1: `test_editor_core_diff.py` 13 cases + same-package regression 71 passed, 1 skipped + pyright 0 diagnostics.

  - wave-2: `test_diffview.py` 11 cases + pyright 0 diagnostics + architecture 22 cases.

  - wave-3: `test_diff_integration.py`(7) + `test_cli.py`(38) + architecture 22 + full-repo pyright 0 diagnostics + full pytest exit code 0.

- The L0 semantic gap handed off by wave-2 has been adjudicated back-fix by the lead agent: `hunk_replacement` mid-section branch appends trailing `\n`

  (`replace_range` swallows the newline after the replaced last line), L2 removed `_replacement_triple` wrapper and calls directly;

  added TextBuffer replay-lock case. See plan-a "Execution Record · Adjudicated Back-fix".

- Review (code-review-expert): overall MINOR, no blocker/major; actual pyright 0 diagnostics /

  full pytest all green / architecture 22 / coverage 90.43% (`--cov-fail-under=75` passed), new module coverage

  diff.py 97%, diffview.py 78%, overlays.py 87%.

- Review-fix round: W1 (`open_diff` changed to `path.is_file()` + `Document.open` wraps `OSError` →

  message, prevent crash on directory/unreadable file) + S1 (`check_sizes` docstring and wiring aligned) +

  S4 (already-open screen changed to message prompt) + W2 added 3 cases (alt+up stepping and clamp, 3way copy

  local→remote, ctrl+z undo restore regions) + W1 guard case 1; retest

  `test_diffview + test_diff_integration` 22 passed, pyright 0 diagnostics, architecture 22 passed.

- Wrap-up full gate (lead agent ran personally): `python -m pyright yate/ tests/ tools/` → 0 errors,

  0 warnings, 0 informations; `.venv\Scripts\python.exe -m pytest tests/ -q --tb=no`

  → exit code 0 (wave-3 actual 1608 passed, 7 skipped; review-fix round +4 ⇒ 1612 passed,

  7 skipped).


### Deviation Summary (explicit deviations from this plan, each with sub-plan execution-record measured basis)


1. `hunk_replacement` mid-section triple appends trailing `\n` (D4/plan-a contract strengthened, see above).

2. wave-2 had 14 deviations, wave-3 had 4 deviations (`main(argv)`+SystemExit form, key-order extensions, etc.),

   each item see respective sub-plan "Execution Record".

3. The post-review fix round is an incremental wave not preset by this plan (scope limited to W1/S1/S4/W2-3 items, no design change).


### Leftover TODO (non-blocking, registered for follow-up)


- Second-round review (python-code-review) 4 items (vim `a` cross-line at line-end, recompute without debounce,

  `DiffPane.role` dead parameter, `check_sizes` no production caller) registered to

  [diff-review-fixes-plan.md](diff-review-fixes-plan.md) and fixed with that task;

- S2: fixed (commit f78f65b) — three edit key tables promoted to module-level constants (`_VSC_EDIT_KEYS` /

  `_VIM_EDIT_KEYS` / `_VIM_INSERT_KEYS`), vim closure changed to module-level named functions;

- S3: fixed (commit f78f65b) — vim normal `e` maps to intra-line word-end (reuse

  editor_core/textobjects.py's `word_end_column`), `q` lazy-consumed,

  neither falls through to screen bindings anymore (guard case

  `test_vim_normal_e_moves_word_end_and_q_is_inert`);

- S5: fixed (issue IKJK0B, commits d7b84be / 7a91c80 / 528648b, plan at

  [path-space-handling-plan.md](path-space-handling-plan.md)) — `:diff` changed to quote-aware

  tokenizer `_split_paths` (rejected shlex: posix=True eats Windows backslashes / posix=False

  does not strip quotes); verified `:e` has no "quote-parsing precedent" (original wording inaccurate), it is actually a whole single path,

  so added paired quote-stripping `_strip_quotes` for `:e` / `:saveas` / `:sp` / `:vs`;

  `run_command` changed to `split(maxsplit=1)` preserving consecutive spaces inside paths;

- This task (IKJK0B) review 4 minor items registered as TODO: `:sp` / `:vs` / `:saveas` quoted-path

  have no integration tests; `_strip_quotes('""')`, quoted-wrapped `--3way` flag, quote-close-tight concatenation

  three spots lack locking assertions; `wait_until` third copy should sink to conftest;

  `:diff --3way` flag branch zero coverage.

- PR 51 bot review 1 item (review record

  [2026-10-03-pr51-path-space-ai-review.md](../reviews/2026-10-03-pr51-path-space-ai-review.md), source

  [PR 51 comments](https://gitee.com/jermaine/yate/pulls/51#note_51435445_conversation_191349311),

  2026-10-03, registered not-fixed): `_saveas` / `_split` / `_vsplit`'s `_strip_quotes`

  calls lack leading `.strip()` (defensive consistency; verified `run_command` entry already strips,

  failure scenario currently unreachable).

- PR 49 bot review 3 items (review record

  [2026-10-03-pr49-diff-tool-ai-review.md](../reviews/2026-10-03-pr49-diff-tool-ai-review.md), source

  [PR 49 comments](https://gitee.com/jermaine/yate/pulls/49#note_51434360_conversation_191342700),

  2026-10-03, registered not-fixed, re-check before fixing):

  1. Render correctness — `render_line`'s char-index `span` counts tab-expanded space cells too,

     on tab-containing lines `diff_words`' char-based inline highlight maps to wrong display cell;

     suggested fix: before the loop use `theme.char_to_cell` to pre-convert char-ranges to cell-index set

     (per EditorView pattern);

  2. Performance — `render_line` fully `expand_char` then renders only first `text_w` cells,

     on over-long lines (200+ chars / 80-col terminal) half the expand computation is wasted; suggest pre-truncate input by

     `min(len(line), text_w * 2 + buf.tab_width)`;

  3. Consistency — `DiffPane.on_unmount` / `DiffScreen.on_unmount` lack `@override`

     (verified true: diffview.py:287 / :620; same file `DiffPane.on_mount` is marked).

- W2 remainder: fixed (commit 8d07460) — 27 pilot cases backfill registered paths (copy_3way reverse direction,

  read-only side reject edit/save, save OSError path, insert/delete-type hunk line states, 3way highlight

  anchor, vim insert sub-mode, dd chord, undo, fall-through, render boundary), diffview.py

  86% → 99% (miss 0; only remaining branch `on_mount` empty-pane guard is unreachable defensive code).

- Manual visual items: CJK wide-char column alignment, light/dark theme-switch redraw (plan-b verification plan section) deferred to

  real terminal verification.
