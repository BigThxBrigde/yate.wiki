# Editor Pane Splitting (vim :split / :vsplit) Implementation Plan



> **Implementation Status**: ✅ Implemented — full audit on 2026-10-05: the document's self-description is consistent with the code artifacts.

>

> - The pure data model lives in `yate/session.py` (`Leaf` / `Split` / `Node` /
>
>   `ViewState` and tree utilities; on 2026-09-23 Plan G moved it down from `yate/editor_view/pane_types.py`
>
>   to L1 and deleted the original file, see
>
>   [app-layering-refactoring-plans/app-layering-refactoring-pane-model-to-session-plan-g.md](app-layering-refactoring-plans/app-layering-refactoring-pane-model-to-session-plan-g.md)),
>
>   while the Textual side is `yate/editor_view/panes.py`
>
>   (`PaneManager` + `PaneHost`); `EditorView` has been parameterized with `leaf_id` and host,
>
>   and focus switching synchronizes view state via `PaneManager.capture_active()` / `apply_doc()`
>
>   (independent cursor/selection/scroll per pane for the same document).
>
> - Commands are registered in **`yate/commands.py`** (**correction from 2026-09-28 audit**: the originally written
>
>   `app_features/commands.py` was deleted along with the whole directory restructure, and is now `yate/commands.py::register_commands()`):
>
>   `:split` / `:sp`, `:vsplit` / `:vs`, `:only`, `:close`; the vim NORMAL `Ctrl+W` chord
>
>   (`s`/`v`/`q`/`o`/`h-j-k-l`/`+ - < >`/`=`) has been wired in **`yate/editor.py`**
>
>   (`_WINDOW_KEYS`, `editor.py:77`; no longer `app.py`).
>
> - Tests: `tests/test_panes.py` (model) + `tests/test_app_textual.py` (pilot) provide coverage.
>
> - Differences from this document: the key of `Leaf.states` is **not** `id(doc)`, but the stable
>
>   `Document.uid` (`session.py::Leaf.state_for` (originally `pane_types.py::Leaf.state_for`), with a comment explaining it avoids key invalidation caused by document rebuilds,
>
>   see `remove-type-checking-refactor.md` — **correction from 2026-09-28 audit**: the originally referenced
>
>   `remove_type_checking_review_v3.md` has been merged with three other documents into this file and no longer exists separately); `PaneManager`
>
>   is constructed as `PaneManager(session: EditorSession, doc: Document, ...)` (updated 2026-09-23:
>
>   no longer uses `AppProtocol`, switched to concrete object injection), and the Textual host class is
>
>   `yate/editor_view/panes.py::PaneHost` (`reconcile` currently does a full-tree rebuild, with a
>
>   `TODO(perf)` left at `panes.py:528`).



## Requirements (confirmed with the user)



- Scope: basic panes + resize. `:split`/`:vsplit` (aliases `:sp`/`:vs`), `:only`; vim NORMAL `Ctrl+W` chord; `:q`/`Ctrl+W q` to close a pane; directional navigation and size adjustment between panes.

- New pane: no argument = clone the current buffer (vim default); `:sp path` opens the specified file in a new pane; file tree / file list opens a file into the active pane.

- When the same file is shown in multiple panes, each pane has **independent cursor/selection/scroll** (vim semantics).



## Repository Investigation Findings



- Layout: `compose()` is `Horizontal#body > [Vertical#sidebar(explorer) + Vertical#editor-col(tabbar/breadcrumbs/EditorView#editor)]`; the terminal panel and status bar are docked at the bottom and are unaffected.

- There is only **one** `EditorView` in the entire app, and `app.editor_view` is referenced directly in about 30 places; `EditorView.buffer` takes `yate.buffer` (the global active document), and rendering (gutter/selection/cursor/search highlight/LSP markers) is all based on it.

- Document model: `app.docs: list[Document]` + `app.doc_index`; `Document` holds a `TextBuffer`; **the cursor `buf.cursor` and selection `buf.anchor` live inside the buffer**; scroll state `scroll_col`/`scroll_offset` is in EditorView (naturally independent per view). Opening a file with the same path reuses the existing Document.

- Existing vim pane chord system: `try_window_prefix()`/`_window_navigate()` (only supports `h/l` (explorer↔editor) and `Ctrl+W Ctrl+W` cycling for now, `j/k` are no-ops; only works in vim NORMAL. In vsc keymap `Ctrl+W` closes the tab and is **not** occupied.

- Command registration: `_register_commands()` single-argument lambda; `:q` currently calls `quit()` directly, and `quit()` does a unified dirty check across **all** docs (L1747-1752).

- The completion popup `CompletionPopup` is mounted on `#editor-col`, and its offset is computed by the caller based on the active view geometry (it auto-follows once `app.editor_view` becomes an active-view property).

- Textual cannot reparent an already-mounted widget → structural changes use an incremental approach: "unmount the old leaf view, mount a SplitBox in place holding two new views"; EditorView is a lightweight rebuildable widget, and all cross-rebuild state (document binding, cursor/selection snapshots) is externalized to the model.



## Design



### 1. New module `yate/editor_view/panes.py`



- `ViewState` dataclass: `cursor: Pos`, `anchor: Optional[Pos]`. Scroll stays in the widget and is not part of ViewState.

- Model tree (pure Python, unit-testable):

  - `Leaf(id: int, doc: Document)`, with its own `states: dict[int, ViewState]` (stores the pane's view state on each document keyed by `id(doc)`);

  - `Split(axis: Literal["horizontal","vertical"], sizes: list[float])` + children: `horizontal` = top/bottom (`:split`, Textual `Vertical`), `vertical` = left/right (`:vsplit`, `Horizontal`); `sizes` are fractions, conserved on resize and clamped to a minimum (e.g. 0.1).

- `PaneHost(Widget)`:

  - Initially mounts a single-leaf EditorView;

  - `split(leaf, axis, doc, *, clone)`: replace node in the model; on the DOM, unmount the old EditorView and mount a SplitBox in place (two **newly created** EditorViews, the new leaf inherits the old leaf's states and scroll position);

  - `close(leaf)`: the parent Split is replaced by the sibling (promoted if the sibling is a Split), DOM synchronized; closing the root leaf is handled by the app via the exit/tab-close flow;

  - `only(leaf)`: rebuild as a single-leaf tree (preserving all document bindings and states);

  - `focus(direction)`: geometric nearest-neighbor navigation (h/j/k/l) based on each leaf widget's `region`; returns `None` when there is no editing pane to the left, and the app hands off to the explorer (preserving the existing `Ctrl+W h` semantics);

  - `resize(leaf, axis, delta)` / `equalize(leaf)`: adjust the fractions of the owning same-axis Split and apply `styles.width/height` percentages;

  - `active_leaf`/`active_view`: maintained via EditorView `on_focus` reporting; `views_for(doc)` provides linked refresh.



### 2. `yate/editor_view/editor.py` modifications



- Constructor adds `leaf_id`; `doc`/`buffer` properties resolve to the leaf's bound document (no longer taking the global active document).

- Rendering cursor/selection: the active leaf (`host.active_view is self`) reads `buf.cursor`/`buf.anchor`; a non-active leaf reads the ViewState snapshot for that `(leaf, doc)`. Search highlight/diagnostic markers render per the leaf's own document.

- `on_focus` → notifies host: the app sequentially completes ① the old active leaf stores `buf.cursor/anchor` into its states; ② switch `doc_index` to the new leaf's document; ③ write that leaf's ViewState back to `buf.cursor/anchor`; ④ restore scroll, vim mode display, refresh tabbar/breadcrumbs/status bar.

- `on_blur` needs no handling (synchronized uniformly at the focus-switch point).



### 3. `yate/app.py` wiring



- `compose()`: replace the bare `EditorView` inside `#editor-col` with `PaneHost` (tabbar/breadcrumbs/popup mount points unchanged); `app.editor_view` changes from an instance attribute to a **property → host.active_view**; the `mounted` check is adapted accordingly.

- Open/new/cycle documents (`_open_document_path(_async)`, `open_path(_later/async)`, `new_buffer`, `cycle_tab`): semantics change from "globally switch active document" to "**rebind the active leaf**", synchronizing `doc_index`; other leaves are untouched. Internal open functions gain a `target_leaf` parameter (defaults to active leaf), so `:sp path` lands in a new leaf.

- `close_tab()` (`:bd`): after closing a document, the active leaf rebinds to a remaining document; **all** leaves bound to that document are rebound together; if docs is emptied, a scratch is still created (existing fallback).

- Pane-close semantics (vim):

  - With multiple panes, `:q`/`:quit`/`Ctrl+W q` = close the active pane, the document is kept as a hidden buffer (dirty is not blocked — the final `quit()` still does a unified dirty check across all docs, behavior does not regress);

  - With a single pane, `:q` keeps the existing exit flow; `:q!` keeps forced quit; `:wq` unchanged.

- New commands: `split`/`sp`, `vsplit`/`vs` (optional path argument; relative paths resolve relative to the current document's directory first, then cwd; a directory argument is handed off to the folder-open logic), `only`.

- Chord expansion (vim NORMAL only, reusing `try_window_prefix`): `s`=:split, `v`=:vsplit, `q`=close pane, `o`=:only, `h/j/k/l`=geometric directional navigation, `Ctrl+W`=explorer↔each editing pane cycling, `+`/`-`=increase/decrease active pane height, `<`/`>`=increase/decrease width, `=`=equalize; update the pending-mode prompt text.

- `ui_refresh()`: the active view's `content_changed()`, and refresh all views displaying the same document (edit/search/LSP diagnostic linkage). Audit the existing ~30 `editor_view` references point by point, distinguishing "acts on active pane" (save/open/completion geometry) from "acts on all related panes" (content-change refresh).

- File tree / `Ctrl+P` / command palette opening a file: goes into the active leaf (consistent with current experience after rebinding).



### 4. CSS



SplitBox (Horizontal/Vertical containers) and child EditorView: `width/height: 1fr/100%`, padding 0, no outer border. By default, panes do **not** draw a divider (to save terminal space, aligned with vim); if distinguishability is found insufficient in practice, add a 1-line/column panel background divider (decided at implementation time, a visual fine-tune).



## Files and Modules



- New `yate/editor_view/panes.py`: `PaneManager` and the Textual container `PaneHost` (~300 lines).

  The `ViewState` / leaf (`Leaf`) / split (`Split` + tree utilities) model originally listed alongside this item
  was **moved down to `yate/session.py` (L1) on 2026-09-23 Plan G**, and `panes.py` keeps only `PaneManager` / `PaneHost`.

- Modify `yate/editor_view/editor.py`: leaf binding, ViewState rendering, focus reporting.

- Modify `yate/app.py`: compose/property, document binding and open/close flow, new commands, chords and resize, refresh linkage (main workload).

- New `tests/test_panes.py`: model and size-fraction pure-logic tests.

- Modify `tests/test_app_textual.py`: add `PanesTests` (pilot end-to-end).

- Bilingual docs: `yate/resources/manual.zh.md`, `manual.en.md` (pane management subsection, ex command table, shortcut master table); check and sync the feature/keybinding descriptions in `yate/docs/yaterc.zh.md`/`.en.md` and the two README files.



## Implementation Order



1. `panes.py`: ViewState + tree model (split/close/only/resize fractions/navigation order), pure model first.

2. PaneHost's Textual container incremental maintenance + EditorView parameterization (leaf_id, doc binding, focus reporting).

3. app: compose/property/focus-switch synchronization (cursor/anchor/doc_index/scroll/mode/status bar).

4. Change document open/new/cycle/`:bd` to leaf binding; audit `editor_view` references point by point.

5. `:split`/`:vsplit`/`:only` commands and path resolution; `:q` pane-close semantics.

6. Full `Ctrl+W` chord set (s/v/q/o/hjkl/cycle/resize/equalize).

7. ui_refresh/LSP callbacks/search/completion geometry multi-pane linkage audit; CSS.

8. Tests: test_panes.py + PanesTests pilot cases.

9. Bilingual doc sync.



## Verification



- New `tests/test_panes.py`: split tree structure, close folding and Split promotion, only preserving documents and state, resize fraction conservation/minimum clamp/equalize, leaf navigation order.

- Pilot cases:

  - After `:vsplit` the two views have identical content; after `j` moves the right pane, the left pane's cursor is unchanged (independent ViewState), and each scrolls independently;

  - `:sp path` puts a different file in the new pane, content/breadcrumbs follow focus switching;

  - `Ctrl+W` chord (vim keymap) s/v/h/j/k/l/q/o and cycle; `h` lands on the explorer at the leftmost editing pane;

  - `:q` closes a pane without exiting when multiple panes exist, single pane keeps the exit flow; `:only`;

  - After `+/-/< >/=` the container width/height percentages take effect;

  - After `:bd` closes a document shared by multiple panes, each leaf rebinds correctly; when a hidden buffer has changes, `:q` exit is still blocked by dirty check.

- pyright strict 0/0; full `pytest tests` (currently 296 + new) pass.

  (**2026-09-28 audit**: `python -m pytest tests/ --collect-only` → **1354 tests collected**,

  `python -m pytest tests/ -q` exit 0; `python -m pyright yate/ tests/ tools/` → 0 errors / 0 warnings /

  0 informations. `tests/test_panes.py` currently has **15** cases.)

- No packaging/frozen path involved, no rebuilt artifacts needed.



## Risks and Mitigations



- EditorView structure-change rebuild: focus loss / async mount — all operations go through host async methods and explicitly focus the target leaf after completion; pilot tests assert after `pause()`.

- ViewState and buffer desync: the only write points are focus switching and edit commands (edits only happen in the active leaf); after undo/redo changes `buf.cursor`, the active leaf takes the buffer as source of truth, and the snapshot on switch-away is already the latest position.

- ~30 `editor_view` reference semantics missed in modification: grep-audit point by point per "active vs all related", pilot covers edit linkage (same-document two-pane input sync, independent cursor).

- Terminal panel, Manual/Help/Output/Palette overlay screens go through the screen stack, not the pane system, zero impact.

- vsc keymap users only have the ex-command entry point (Ctrl+W stays as close-tab); if needed later, vsc chords can be configured, out of scope for this round.
