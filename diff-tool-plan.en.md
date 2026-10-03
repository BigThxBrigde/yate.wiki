# diff-tool-plan (Gitee issue IKJC88: FEAT — implementation and integration of a diff tool)


> Large task, split into sub-plans: [`diff-tool-plans/overview.md`](diff-tool-plans/overview.md).

> This file is the master plan: goals / non-goals, design decisions, alternatives and rejections, wave table, risks and rollback.

> The specific change locations, the three elements of testing, and acceptance commands for each wave are self-contained within the respective sub-plans.


## I. Research Findings (fact list, all verified)


| # | Fact | Location |

|---|---|---|

| F1 | argparse entry point: `build_parser()` defines all arguments, `main()` handles the side command first then lazily loads `YateApp` | [cli.py:38-174](../../yate/cli.py#L38-L174)、[cli.py:177-220](../../yate/cli.py#L177-L220) |

| F2 | Full-screen overlays uniformly go through `OverlayFlows.push` (clears prompt before push); five existing types: help/manual/changelog/palette/screensaver | [overlays.py:72-85](../../yate/overlays.py#L72-L85)、[overlays.py:87-167](../../yate/overlays.py#L87-L167) |

| F3 | overlay base class `_OverlayScreen(ModalScreen[None])`: esc/q/ctrl+c close, `DEFAULT_CSS = load_tcss(...)` | [modals.py:22-41](../../yate/editor_view/modals.py#L22-L41) |

| F4 | During a modal screen, `Editor.handle_key` directly returns False (modal owns input, no secondary dispatch) | [editor.py:549-550](../../yate/editor.py#L549-L550) |

| F5 | `EditorView` is the renderer bound to `PaneRegistry`+leaf: holds its own theme (`theme.subscribe`), `apply_slim_scrollbars` injected per instance, `event.stop()` after on_key handling | [editor_view/editor.py:252-259](../../yate/editor_view/editor.py#L252-L259)、[editor_view/editor.py:302-311](../../yate/editor_view/editor.py#L302-L311) |

| F6 | `TextBuffer.replace_range(start, end, text)` supports line-level replacement; snapshot/undo are free (`undo()`) | [buffer.py:384](../../yate/editor_core/buffer.py#L384)、[buffer.py:260](../../yate/editor_core/buffer.py#L260) |

| F7 | `Document.open`/`save`/`modified`: path+buffer+disk persistence trinity; `session.open` creates an empty buffer for non-existent files | [document.py:63-76](../../yate/editor_core/document.py#L63-L76)、[session.py:97-116](../../yate/session.py#L97-L116) |

| F8 | Key notation `<alt-up>/<alt-down>/<alt-left>/<alt-right>` already supported in `KEY_ALIASES`/`SPECIAL_KEYS` | [keymaps/base.py:79-82](../../yate/keymaps/base.py#L79-L82) |

| F9 | `:command` registered in `register_commands(registry, editor)`, allows importing editor (R5 direction) | [commands.py:37-38](../../yate/commands.py#L37-L38) |

| F10 | Architecture guards: `UI_FROZEN_FILES` (R11 whitelist) and `UI_FREE_PACKAGES/FILES` (R4) are both in-test data tables | [test_architecture.py:98-154](../../tests/test_architecture.py#L98-L154) |

| F11 | R13: components hold their own theme (subscribe `theme.subscribe`), scrollbars injected per-widget; L3 forbidden from modifying `.styles.*` | rules §一 R13 |

| F12 | Capability injection (IKJB0Q): verb=bound-method injection, state query=semantic Callable; flow modules must not hold `self.app` | [test_architecture.py:678-688](../../tests/test_architecture.py#L678-L688) |


## II. Goals and Non-Goals


### Goals


1. L0 pure diff engine: line-level 2way hunks, intra-line character-level pairing highlight ranges, 3way merge region classification, implemented with stdlib difflib, zero new dependencies.

2. L2 diff view: full-screen `DiffScreen` (2way two-pane / 3way three-pane), each pane `DiffPane` renders one side's file, with diff coloring + intra-line highlight + synchronized navigation.

3. Keyboard shortcuts: Alt+Up/Down for previous/next diff; Alt+Left/Right to copy to left/right (WinMerge semantics, toward the target side); Enter/e to enter edit mode (required for 3way); edit-mode basic keys follow the current keymap (vsc/vim two bounded sub-tables); Ctrl+S to save the focused side; Ctrl+Z to undo; Tab/Shift+Tab to switch focus; Esc/q to close (requires second confirmation if there are unsaved changes).

4. `:diff [--3way] f1 f2 [f3]` command; CLI `yate --diff f1 f2 [f3] [--3way]`.

5. Architecture guard sync: R11 whitelist registration, R4 guard surface expanded to `editor_core`.


### Non-Goals


- No editor-core-level diff (does not enter the pane/tab system, does not change the Leaf/Split model in `session.py`).

- No full keymap parity (vim operators/registers/marks, vsc multi-cursor are not within the diff edit mode).

- No continuous alignment following of free intra-line scrolling (navigation jumps align; mouse wheel scrolls only the current side).

- No diff result export/patch files, no recursive directory comparison (WinMerge directory-tree feature).

- No new bilingual manual sections within this plan (may be a separate follow-up task, following `doc-conventions.md` §三).

- Oversized files (> 20000 lines/side) are rejected with a prompt (to prevent UI thread blocking; async tokenize-ification deferred to later).


## III. Design Decisions


### D1 Diff algorithm: stdlib difflib (rejecting external libraries and git subprocess)


- **Choice**: `difflib.SequenceMatcher(a, b, autojunk=False)` line-level opcodes → hunk; for replace-type hunks, apply a character-level `SequenceMatcher` on both sides' lines to obtain intra-line highlight ranges. 3way = two 2way passes (base↔local, base↔remote) merged and classified by base line intervals.

- **Reject diff-match-patch**: adds a third-party dependency, and its patch model mismatches the "line-level hunk navigation + whole-block copy" requirement; difflib is pure stdlib and its behavior is testable.

- **Reject `git diff --no-index` subprocess**: introduces external-process dependency and fragile output parsing, and fails outright on Windows when git is absent.

- **autojunk pitfall**: default `autojunk=True` treats high-frequency lines as junk when the sequence exceeds 200 elements, causing incorrect hunks — the constructor explicitly passes `autojunk=False`, and locks it down with a guard case of 300+ line single-spot modifications (plan-a test T5).


### D2 Diff view form: standalone ModalScreen + dedicated DiffPane (reject embedding in pane, reject reusing EditorView)


- **Choice**: `DiffScreen(ModalScreen[None])` (placed in `yate/editor_view/diffview.py`), pushed via `OverlayFlows.open_diff` (F2 pattern). Each pane is a dedicated `DiffPane(ScrollView)`: read-only rendering + controlled writing in edit mode.

- **Reject embedding in tab/pane system**: the Leaf of the pane tree is a "single-document slot" (session.py L1 model); diff requires cross-pane locked scrolling and hunk binding, which would require changing the L1 model + PaneManager + WindowFlows — the blast radius far exceeds the benefit; the overlay screen is the established full-screen tool pattern (same kind as help/manual/palette).

- **Reject reusing EditorView**: EditorView is hard-bound to `PaneRegistry`/leaf_id/LSP/highlight worker (F5); constructing a fake leaf violates the "pane model belongs to L1" guard spirit; diff-pane rendering (± badges, intra-line highlight, no cursor state) differs too much from it. A dedicated DiffPane is actually smaller.

- **Edit mode**: DiffScreen holds a `KeymapSet` (already injected by OverlayFlows), and selects the vsc/vim two **bounded key tables** by `keymaps.name` (module-level function tables, not new classes): vsc = arrow keys/Home/End/Backspace/Delete/Enter/direct input/Ctrl+Z; vim = normal (h j k l 0 $ x dd i a o) + insert (input/Enter/Backspace/Esc). All writes go through existing `TextBuffer` methods (F6), undo is free.


### D3 Data model and navigation


- L0 data (`yate/editor_core/diff.py`, all frozen dataclasses):

  - `DiffHunk(kind: "replace"|"insert"|"delete", a_start, a_end, b_start, b_end)` — 0-based half-open intervals;

  - `DiffResult(hunks, a_lines, b_lines)` + `align(row) -> int` (left-line → right-line anchor mapping, for synchronized scrolling);

  - `MergeRegion(kind: "same"|"local"|"remote"|"both"|"conflict", base_start/end, local_start/end, remote_start/end)`;

  - pure functions `diff_lines` / `diff_words` / `diff3_regions` / `hunk_replacement(target, hunk, source, copy_into) -> tuple[Pos, Pos, str]` (returns the `replace_range` triple).

- Navigation: `DiffScreen._current: int` is the hunk/region index; Alt+Up/Down steps through and **clamps without wrap-around** (prompt at bottom/top), both sides (three sides for 3way) scroll to the diff's start row (`align` mapping), current diff row is highlighted.


### D4 Copy-to-left/right semantics (reject "selected-region copy")


- **WinMerge semantics (direction = target side)**: Alt+Right = apply the **left-side content** of the current diff as a whole block to the right; Alt+Left = reverse. Under 3way it acts on the local↔remote pair (base is not a copy target; edit mode overwrites it).

- Implementation: L0 `hunk_replacement` computes the target side `(start, end, text)` → `TextBuffer.replace_range` (F6, snapshot auto-pushed to undo stack) → recompute diff in full, re-anchor `_current` by nearest line number. If target side `buffer.read_only` → reject with a prompt (R-style feedback).

- **Reject "selected-region copy"**: the operation unit of the diff tool is the diff block; selected-region semantics introduces complexity of dual-side cursor-state synchronization, not done in v1.


### D5 3way roles: base / local / remote (git merge convention)


- Both CLI and `:diff` interpret the 3 files in `base local remote` order (noted in `--help` and the header).

- Conflict-free regions: `local`/`remote` single-side changes presented as ordinary diffs; identical changes on both sides → `both`; both changed but differently → `conflict` (dedicated background + `!` badge).

- Edit mode: press Enter/e to enter the focused pane, Tab to switch panes (Ctrl+1/2/3 jump directly to base/local/remote).


### D6 Save strategy


- Ctrl+S saves the focused side via `Document.save()` (F7, EOL/encoding reuse Document mechanism); each pane header shows a modified marker (`●`).

- Esc/q close: if any side is modified → first press only prompts "unsaved changes — press esc again", second press pops (to prevent documents not in the main session from being lost on close).


### D7 Architecture placement (each touched clause annotated item by item)


| New/Changed | Layer | File | Clause |

|---|---|---|---|

| New | L0 | `yate/editor_core/diff.py` (pure stdlib, does not touch Textual) | R4 (guard surface expands into `editor_core`, see plan-c); R6/R12/R2 |

| New | L2 | `yate/editor_view/diffview.py` (DiffScreen + DiffPane) | R3 (does not import upper layers); R13 (theme.subscribe self-draw + `apply_slim_scrollbars(self)`); R10 (edit mode consumes then stops; nav mode bubbles to screen BINDINGS) |

| New | Resource | `yate/resources/diff-view.tcss` (loaded by `load_tcss` as `DiffScreen.DEFAULT_CSS`) | R9: screen is not a shell compose-tree member; internal ids (`#diff-header`/`#diff-body`/`#diff-hint`) are screen-owned (precedent `#overlay`), **does not modify app.tcss** |

| Changed | L3 | `yate/overlays.py` add `open_diff()` | **R11**: new import `yate.editor_view.diffview` must be registered in `UI_FROZEN_FILES["overlays.py"]` (plan-c T1); does not hold App handle (R12 capability injection already satisfied: push_screen etc. are already injected callbacks) |

| Changed | L3 | `yate/commands.py` add `:diff` | R5 (commands→editor one-way); R7 unaffected (still only app.py registers tables) |

| Changed | L4 | `yate/cli.py` add `--diff`/`--3way`/`--2way` | R1 unchanged (only cli imports app) |

| Changed | L4 | `yate/app.py` stores CLI diff request and triggers via `call_after_refresh` in `on_mount` | L4 only does lifecycle orchestration |

| Changed | Guard | `tests/test_architecture.py`: `UI_FROZEN_FILES` registration + `UI_FREE_PACKAGES` add `"editor_core"` | R11/R4 |


```mermaid

flowchart TB

    subgraph L4["L4 外壳"]

        CLI["cli.py<br/>--diff/--3way 解析+校验"] --> APP["app.py<br/>存请求, on_mount 后 call_after_refresh"]

    end

    subgraph L3["L3 调度"]

        CMD["commands.py<br/>:diff 解析"] --> OV["overlays.py<br/>open_diff() push"]

    end

    subgraph L2["L2 组件"]

        SCR["DiffScreen (ModalScreen)<br/>导航/复制/编辑键表/保存守卫"]

        PANE["DiffPane (ScrollView) x2..3<br/>diff 着色渲染, 主题自持"]

    end

    subgraph L0["L0 叶子"]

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


### D8 Startup sequence (CLI and :diff share the same path)


```mermaid

sequenceDiagram

    participant U as 用户/终端

    participant CLI as cli.py

    participant APP as YateApp (L4)

    participant OV as OverlayFlows (L3)

    participant SCR as DiffScreen (L2)

    U->>CLI: yate --diff a b [--3way]

    CLI->>CLI: 校验（2/3 个文件、与位置参数互斥）

    CLI->>APP: YateApp(diff_files=[a,b], diff_three_way=...)

    APP->>APP: Editor 构建与 on_mount 正常完成

    APP->>OV: call_after_refresh → open_diff(paths, three_way)

    OV->>OV: 校验文件存在（缺文件=拒绝+提示）

    OV->>SCR: push(DiffScreen(...))

    SCR->>SCR: 读盘建 Document → L0 diff_lines/diff3_regions → 渲染

    Note over SCR: Esc 二次确认关闭 → pop_screen

```


In-editor path `:diff f1 f2`: after commands.py parses, it calls `editor.overlays.open_diff(...)`, converging with the CLI into the same entry point (to avoid dual-implementation drift).


## IV. Alternatives and Rejection Rationale (summary)


1. **Embed in tab/pane system** (Leaf two-pane + locked scrolling) — rejected: requires changing the L1 pane model and PaneManager/WindowFlows, violating the "pane model belongs to L1" minimal-change principle, and the tab semantics (single document) conflicts with diff (2-3 document linkage).

2. **Reuse EditorView as diff pane** — rejected: PaneRegistry/leaf/LSP/highlight worker are strongly coupled; a fake leaf violates pane-model ownership; rendering needs differ.

3. **External library diff-match-patch / git subprocess** — rejected: see D1.

4. **Standalone `diff_flows.py` flow module** — rejected (lightweight reason): OverlayFlows is already the home for full-screen overlays (per its module docstring); open_diff is only ~15 lines; a standalone module would only add one more UI_FROZEN_FILES registration surface and an Editor assembly point.


## V. Wave Table (sole basis for task-coordinator scheduling)


| wave | Sub-plan | Exclusive files | Dependencies |

|---|---|---|---|

| wave-1 | [plan-a (L0 diff engine)](diff-tool-plans/diff-tool-diff-engine-plan-a.md) | `yate/editor_core/diff.py`, `tests/test_editor_core_diff.py` | none |

| wave-2 | [plan-b (L2 diff view)](diff-tool-plans/diff-tool-diffview-plan-b.md) | `yate/editor_view/diffview.py`, `yate/resources/diff-view.tcss`, `tests/test_diffview.py` | all of wave-1 accepted |

| wave-3 | [plan-c (L3/L4 integration + guards)](diff-tool-plans/diff-tool-integration-plan-c.md) | `yate/overlays.py`, `yate/commands.py`, `yate/cli.py`, `yate/app.py`, `tests/test_architecture.py`, `tests/test_cli.py`, `tests/test_diff_integration.py` | wave-2 accepted |


- Files within a wave do not overlap and may run in parallel (each wave is in practice a single plan, advanced serially with no parallel-conflict surface).

- Each wave's acceptance command must exit 0 before proceeding to the next; final full gate: `python -m pyright yate/ tests/ tools/` zero diagnostics + `.venv\Scripts\python.exe -m pytest tests/ -q` all green.


## VI. Risk List and Rollback


| # | Risk | Mitigation | Rollback |

|---|---|---|---|

| R-1 | difflib autojunk produces incorrect hunks for files >200 lines | construct explicit `autojunk=False` + plan-a guard case | plan-a standalone revert |

| R-2 | Large-file O(n²) blocks UI thread | 20000 lines/side soft cap rejects with prompt (plan-b validation) | cap is a constant, tunable/removable |

| R-3 | Windows terminal swallows alt+arrow keys | keyproto already supports alt chords (F8); additionally add ctrl+up/ctrl+down redundant nav bindings | key table is data, zero structural change |

| R-4 | R10 secondary-dispatch regression (edit mode swallows/leaks keys) | edit-mode DiffPane stops on consume; nav-mode keys bubble once to screen; during modal `Editor.handle_key` returns False directly (F4); plan-c integration case verifies key fallback to editor after close | plan-c revert does not affect L0/L2 |

| R-5 | diff-screen documents not in main session, changes lost on close | second Esc confirmation + header modified badge (plan-b case) | behavior is a state machine within screen |

| R-6 | `--diff` ambiguity with positional args/nargs parsing | positional args co-existing with --diff → parser.error; plan-c CLI case locks it down | cli validation is pure pre-check, exits with code 2 on failure |

| R-7 | R11/R4 guard surface expansion accidentally breaks existing | plan-c runs full architecture tests first to confirm `editor_core` is currently clean before registering | data table rolls back one line |

| R-8 | silent failure when copying to read_only side | catch `BufferReadOnlyError` → prompt (follows editor.py:649 pattern) | — |


## VII. Acceptance Gate (closure)


```

python -m pyright yate/ tests/ tools/

.venv\Scripts\python.exe -m pytest tests/ -q

```


After both show zero diagnostics/all green, backfill each sub-plan's "execution record" and commit per `git-commit-message.md` (recommended one commit per wave: `feat(diff): ...`).


## VIII. Execution Record (closure backfill, 2026-10-02)


### Execution Overview


- worktree: `feat/diff-tool` branch (independent `.venv`, self-verified that `import yate` points to the worktree).

- All three waves completed serially, each wave's acceptance command exited 0:

  - wave-1: `test_editor_core_diff.py` 13 cases + same-package regression 71 passed, 1 skipped + pyright 0 diagnostics.

  - wave-2: `test_diffview.py` 11 cases + pyright 0 diagnostics + architecture 22 cases.

  - wave-3: `test_diff_integration.py`(7) + `test_cli.py`(38) + architecture 22 + full-repo pyright 0 diagnostics + full pytest exit code 0.

- The L0 semantic gap handed off by wave-2 was adjudicated by the main agent for a fix-back: `hunk_replacement` mid-segment branch appends trailing `\n`

  (`replace_range` swallows the newline after the replaced last line), L2 removed the `_replacement_triple` wrapper and calls directly;

  added a TextBuffer replay-lock case. See plan-a "Execution Record · Adjudicated Fix-back" for details.

- Review (code-review-expert): overall MINOR, no blocker/major; measured pyright 0 diagnostics /

  full pytest all green / architecture 22 / coverage 90.43% (`--cov-fail-under=75` passed), new module coverage

  diff.py 97%, diffview.py 78%, overlays.py 87%.

- Review fix round: W1 (`open_diff` changed to `path.is_file()` + `Document.open` wraps `OSError` →

  message, preventing crash on directories/unreadable files) + S1 (`check_sizes` docstring aligned with wiring) +

  S4 (changed to message prompt when screen already open) + W2 added 3 cases (alt+up step and clamp, 3way copy

  local→remote, ctrl+z undo restores regions) + W1 one guard case; re-tested

  `test_diffview + test_diff_integration` 22 passed, pyright 0 diagnostics, architecture 22 passed.

- Closure full gate (run by main agent personally): `python -m pyright yate/ tests/ tools/` → 0 errors,

  0 warnings, 0 informations; `.venv\Scripts\python.exe -m pytest tests/ -q --tb=no`

  → exit code 0 (wave-3 measured 1608 passed, 7 skipped; review fix round +4 ⇒ 1612 passed,

  7 skipped).


### Deviation Summary (explicit deviations from this plan, each with sub-plan execution-record measured basis)


1. `hunk_replacement` mid-segment triple appends trailing `\n` (D4/plan-a contract strengthening, see above).

2. wave-2 deviated 14 items, wave-3 deviated 4 items (`main(argv)`+SystemExit form, key-order extensions, etc.),

   each item detailed in the respective sub-plan's "Execution Record".

3. The post-review fix round is an incremental wave not pre-set by this plan (scope limited to W1/S1/S4/W2-3 items, no design change).


### Remaining TODO (non-blocking, registered for follow-up)


- Second-round review (python-code-review) 4 items (vim `a` line-end cross-line, recompute on edit without debounce,

  `DiffPane.role` dead parameter, `check_sizes` has no production caller) registered to

  [diff-review-fixes-plan.md](diff-review-fixes-plan.md) and fixed with that task;

- S2: fixed (commit f78f65b) — the three edit key tables promoted to module-level constants (`_VSC_EDIT_KEYS` /

  `_VIM_EDIT_KEYS` / `_VIM_INSERT_KEYS`), vim closures changed to module-level named functions;

- S3: fixed (commit f78f65b) — vim normal `e` maps to intra-line word-end (reusing

  editor_core/textobjects.py's `word_end_column`), `q` lazily consumed,

  neither fall-through to screen bindings anymore (guard case

  `test_vim_normal_e_moves_word_end_and_q_is_inert`);

- S5: fixed (issue IKJK0B, commits d7b84be / 7a91c80 / 528648b, plan at

  [path-space-handling-plan.md](path-space-handling-plan.md)) — `:diff` changed to quote-aware

  tokenizer `_split_paths` (rejected shlex: posix=True eats Windows backslashes / posix=False

  does not strip quotes); verified that `:e` has no "quote-parsing precedent" (original wording inaccurate), it is actually a whole single path,

  so added paired quote-stripping `_strip_quotes` for `:e` / `:saveas` / `:sp` / `:vs`;

  `run_command` changed to `split(maxsplit=1)` to preserve consecutive spaces within paths;

- This task (IKJK0B) review 4 minor items registered as TODO: `:sp` / `:vs` / `:saveas` quoted paths

  have no integration tests; `_strip_quotes('""')`, quoted `--3way` flag, quoted-closing-tightly-joined

  three cases lack locked assertions; third copy of `wait_until` should be sunk into conftest;

  `:diff --3way` flag branch has zero coverage.

- PR 51 bot review 1 item (review record

  [2026-10-03-pr51-path-space-ai-review.md](../reviews/2026-10-03-pr51-path-space-ai-review.md), source

  [PR 51 comments](https://gitee.com/jermaine/yate/pulls/51#note_51435445_conversation_191349311),

  2026-10-03, registered not to fix): `_saveas` / `_split` / `_vsplit`'s `_strip_quotes`

  calls lack a preceding `.strip()` (defensive consistency; verified `run_command` entry already strips,

  failure scenario currently unreachable).

- PR 49 bot review 3 items (review record

  [2026-10-03-pr49-diff-tool-ai-review.md](../reviews/2026-10-03-pr49-diff-tool-ai-review.md), source

  [PR 49 comments](https://gitee.com/jermaine/yate/pulls/49#note_51434360_conversation_191342700),

  2026-10-03, registered not to fix, re-verify before fixing):

  1. Rendering correctness — `render_line`'s character-index `span` counts the space cells that tab expansion produces,

     on tab-containing lines the char-based inline highlight from `diff_words` maps to the wrong display cell;

     suggested fix direction: before the loop use `theme.char_to_cell` to pre-convert char-ranges into a cell-index set

     (following the EditorView pattern);

  2. Performance — `render_line` fully `expand_char` first then only renders the first `text_w` cells,

     for over-long lines (200+ chars / 80-col terminal) half the expansion computation is wasted; suggest pre-truncating input by

     `min(len(line), text_w * 2 + buf.tab_width)`;

  3. Consistency — `DiffPane.on_unmount` / `DiffScreen.on_unmount` lack `@override`

     (verified true: diffview.py:287 / :620; same file's `DiffPane.on_mount` is marked).

- W2 remainder: fixed (commit 8d07460) — 27 pilot cases filled in the registration paths (copy_3way reverse direction,

  read-only side rejects edit/save, save's OSError path, insert/delete-type hunk line status, 3way highlight

  anchor, vim insert submode, dd chord, undo, fall-through, rendering boundary), diffview.py

  86% → 99% (miss 0; only remaining branch `on_mount` empty-pane guard is unreachable defensive code).

- Manual visual items: CJK wide-character column alignment, light/dark theme-switch redraw (plan-b verification scheme section) deferred to

  real-terminal verification.
