# Editor Pane Splitting (vim :split / :vsplit) Implementation Plan

> **Implementation status (verified 2026-09-22): ✅ Implemented.**
>
> - The pure data model lives in `yate/session.py` (`Leaf` / `Split` / `Node` /
>   `ViewState` and tree utilities; on 2026-09-23 Plan G moved it down from `yate/editor_view/pane_types.py`
>   to L1 and deleted the original file, see
>   [app-layering-refactoring-plans/app-layering-refactoring-pane-model-to-session-plan-g.md](app-layering-refactoring-plans/app-layering-refactoring-pane-model-to-session-plan-g.md));
>   the Textual side is `yate/editor_view/panes.py`
>   (`PaneManager` + `PaneHost`); `EditorView` is now parameterized with `leaf_id` and a host,
>   and focus switching syncs view state via `PaneManager.capture_active()` / `apply_doc()`
>   (per-pane cursor/selection/scrolling for the same document).
> - The commands are registered in **`yate/commands.py`** (**2026-09-28 verification correction**: the
>   previously written `app_features/commands.py` was removed along with that directory and is now `yate/commands.py::register_commands()`):
>   `:split` / `:sp`, `:vsplit` / `:vs`, `:only`, `:close`; under vim NORMAL the `Ctrl+W` chord
>   (`s`/`v`/`q`/`o`/`h-j-k-l`/`+ - < >`/`=`) is wired in **`yate/editor.py`**
>   (`_WINDOW_KEYS`, `editor.py:77`; no longer `app.py`).
> - Tests: `tests/test_panes.py` (model) + `tests/test_app_textual.py` (pilot) already cover this.
> - Differences from this document: the keys of `Leaf.states` are **not** `id(doc)` but the stable
>   `Document.uid` (`session.py::Leaf.state_for` (formerly `pane_types.py::Leaf.state_for`); comments explain it avoids key invalidation caused by document
>   re-creation, see `remove-type-checking-refactor.md` — **2026-09-28 verification correction**: the originally referenced
>   `remove_type_checking_review_v3.md` has been merged into that file along with 3 other documents and no longer exists separately); `PaneManager`
>   is constructed as `PaneManager(session: EditorSession, doc: Document, ...)` (2026-09-23
>   update: `AppProtocol` is no longer used, replaced by concrete object injection), and the Textual host class is
>   `yate/editor_view/panes.py::PaneHost` (`reconcile` currently rebuilds the whole tree; `panes.py:528`
>   has a `TODO(perf)`).

## Requirements (confirmed with the user)

- Scope: basic panes + resizing. `:split`/`:vsplit` (aliases `:sp`/`:vs`), `:only`; `Ctrl+W` chords under vim NORMAL; `:q`/`Ctrl+W q` to close a pane; directional navigation between panes and size adjustment.
- New panes: no argument = clone the current buffer (vim default); `:sp path` opens the given file in a new pane; opening a file from the file tree/file list goes into the active pane.
- When the same file appears in multiple panes, **each pane has its own independent cursor/selection/scrolling** (vim semantics).

## Repository Investigation Findings

- Layout: [app.py](yate/app.py#L1874-L1889) `compose()` is `Horizontal#body > [Vertical#sidebar(explorer) + Vertical#editor-col(tabbar/breadcrumbs/EditorView#editor)]`; the terminal panel and status bar dock below, unaffected.
- There is exactly **one** `EditorView` in the whole app; `app.editor_view` is directly referenced in about 30 places; `EditorView.buffer` takes `yate.buffer` (the global active document), and all rendering (gutter/selection/cursor/search highlight/LSP marks) is based on it.
- Document model: `app.docs: list[Document]` + `app.doc_index`; `Document` holds a `TextBuffer`; **the cursor `buf.cursor` and selection `buf.anchor` live in the buffer**; scroll state `scroll_col`/`scroll_offset` lives in EditorView (naturally per-view). Opening the same path reuses the existing Document ([app.py L267-305](yate/app.py#L267-L305)).
- An existing vim pane chord system is in place: `try_window_prefix()`/`_window_navigate()` ([app.py L631-671](yate/app.py#L631-L671)); currently only `h/l` (explorer↔editor) and `Ctrl+W Ctrl+W` cycling are supported; `j/k` are no-ops; only active under vim NORMAL. In vsc keybindings, `Ctrl+W` closes the tab and is **not** taken over.
- Command registration: `_register_commands()` with single-argument lambdas ([app.py L1475-1508](yate/app.py#L1475-L1508)); `:q` currently calls `quit()` directly, and `quit()` performs a unified dirty interception over **all** docs (L1747-1752).
- The completion popup `CompletionPopup` is attached to `#editor-col`, with the offset computed by the caller from the active view's geometry (it will automatically follow once `app.editor_view` becomes a property returning the active view).
- Textual cannot reparent an already-mounted widget → structural changes are made incrementally via "unmount the old leaf view, mount a SplitBox in place with two new views"; EditorView is a lightweight rebuildable widget, and all cross-rebuild state (document binding, cursor/selection snapshots) lives outside in the model.

## Design

### 1. New module `yate/editor_view/panes.py`

- `ViewState` dataclass: `cursor: Pos`, `anchor: Optional[Pos]`. Scrolling stays in the widget and does not go into ViewState.
- Model tree (pure Python, unit-testable):
  - `Leaf(id: int, doc: Document)`, carrying `states: dict[int, ViewState]` (keyed by `id(doc)`, storing this pane's view state on each document);
  - `Split(axis: Literal["horizontal","vertical"], sizes: list[float])` + children: `horizontal` = top/bottom (`:split`, Textual `Vertical`), `vertical` = left/right (`:vsplit`, `Horizontal`); `sizes` are fractions, conserved on resize and clamped to a minimum (e.g. 0.1).
- `PaneHost(Widget)`:
  - Initially mounts a single-leaf EditorView;
  - `split(leaf, axis, doc, *, clone)`: replaces the node in the model; in the DOM unmounts the old EditorView and mounts a SplitBox in place (two **newly created** EditorViews; the new leaf inherits the old leaf's states and scroll positions);
  - `close(leaf)`: the parent Split is replaced by the sibling node (if the sibling is a Split, it is promoted), DOM synced; closing the root leaf goes through the app's exit/tab-close flow;
  - `only(leaf)`: rebuilds as a single-leaf tree (preserving each document binding and states);
  - `focus(direction)`: geometry-based nearest-neighbor navigation using each leaf widget's `region` (h/j/k/l); returns `None` when there is no editor pane on the left, letting the app hand off to the explorer (preserving the current `Ctrl+W h` semantics);
  - `resize(leaf, axis, delta)` / `equalize(leaf)`: adjusts the fractions of the same-axis Split it belongs to and applies `styles.width/height` percentages;
  - `active_leaf`/`active_view`: maintained via reports from EditorView `on_focus`; `views_for(doc)` serves coordinated refreshes.

### 2. `yate/editor_view/editor.py` changes

- Constructor gains `leaf_id`; the `doc`/`buffer` properties resolve to the leaf-bound document (no longer the global active document).
- Rendering cursor/selection: the active leaf (`host.active_view is self`) reads `buf.cursor`/`buf.anchor`; inactive leaves read the ViewState snapshot for that `(leaf, doc)`. Search highlights/diagnostic marks render per the leaf's own document.
- `on_focus` → notify the host: the app then completes ① the old active leaf stores its `buf.cursor/anchor` into its states; ② switches `doc_index` to the new leaf's document; ③ writes that leaf's ViewState back to `buf.cursor/anchor`; ④ restores scrolling, vim mode display, and refreshes the tabbar/breadcrumbs/status bar.
- `on_blur` needs no handling (synchronization is unified at the focus-switch point).

### 3. `yate/app.py` wiring

- `compose()`: replace the bare `EditorView` inside `#editor-col` with `PaneHost` (tabbar/breadcrumbs/popup mount points unchanged); `app.editor_view` changes from an instance attribute to a **property → host.active_view**; `mounted` checks adapt accordingly.
- Open/new/cycle document (`_open_document_path(_async)`, `open_path(_later/async)`, `new_buffer`, `cycle_tab`) semantics change from "globally switch the active document" to "**rebind the active leaf**", syncing `doc_index`; other leaves are untouched. Internal open functions gain a `target_leaf` parameter (default: active leaf), so `:sp path` lands in a new leaf.
- `close_tab()` (`:bd`): after closing a document, the active leaf rebinds to the remaining documents; **all** leaves bound to that document rebind together; when docs is emptied, a scratch is still created (existing fallback).
- Window-close semantics (vim):
  - With multiple panes, `:q`/`:quit`/`Ctrl+W q` = close the active pane, the document is kept as a hidden buffer (no dirty interception — the final `quit()` still performs a unified dirty check over all docs, so behavior does not regress);
  - With only one pane, `:q` keeps the existing exit flow; `:q!` keeps force-quit; `:wq` unchanged.
- New commands: `split`/`sp`, `vsplit`/`vs` (optional path argument; relative paths prefer relative to the current document's directory, then cwd; a directory argument is handed to the folder-open logic), `only`.
- Chord extensions (vim NORMAL only, reusing `try_window_prefix`): `s`=:split, `v`=:vsplit, `q`=close pane, `o`=:only, `h/j/k/l`=geometric directional navigation, `Ctrl+W`=explorer↔editor panes cycle, `+`/`-`=active pane height increase/decrease, `<`/`>`=width increase/decrease, `=`=equalize; update the pending-chord hint text.
- `ui_refresh()`: `content_changed()` on the active view, plus refresh for all views displaying the same document (edit/search/LSP diagnostic coordination). Audit the existing ~30 `editor_view` references one by one, distinguishing "act on the active pane" (save/open/completion geometry) from "act on all relevant panes" (content-change refreshes).
- File tree/`Ctrl+P`/command palette opening a file: goes into the active leaf (after rebinding, same experience as now).

### 4. CSS

SplitBox (Horizontal/Vertical containers) and child EditorViews: `width/height: 1fr/100%`, padding 0, no outer border. No separator bars are drawn between panes by default (saves terminal space, aligns with vim); if real-world legibility proves insufficient, add a 1-row/column panel background-color separator (decided at implementation time, a visual fine-tune).

## Files and Modules

- New `yate/editor_view/panes.py`: `PaneManager` and the Textual container `PaneHost` (~300 lines).
  The `ViewState` / leaf (`Leaf`) / split (`Split` + tree utilities) model originally listed alongside this item
  was moved down to `yate/session.py` (L1) on **2026-09-23 via Plan G**; `panes.py` only keeps `PaneManager` / `PaneHost`.
- Change `yate/editor_view/editor.py`: leaf binding, ViewState rendering, focus reporting.
- Change `yate/app.py`: compose/property, document binding and open/close flows, new commands, chords and resize, refresh coordination (the bulk of the work).
- New `tests/test_panes.py`: pure-logic tests for the model and size fractions.
- Change `tests/test_app_textual.py`: add `PanesTests` (pilot end-to-end).
- Bilingual docs: `yate/resources/manual.zh.md`, `manual.en.md` (pane management section, ex command table, shortcut master table); check and sync the feature/keybinding descriptions in both `yate/docs/yaterc.zh.md`/`.en.md` and the two READMEs.

## Implementation Order

1. `panes.py`: ViewState + tree model (split/close/only/resize fractions/navigation order), pure model first.
2. PaneHost's Textual container incremental maintenance + EditorView parameterization (leaf_id, doc binding, focus reporting).
3. App: compose/property/focus-switch synchronization (cursor/anchor/doc_index/scrolling/mode/status bar).
4. Change document open/new/cycle/`:bd` to leaf binding; audit editor_view references point by point.
5. `:split`/`:vsplit`/`:only` commands and path resolution; `:q` window-close semantics.
6. Full `Ctrl+W` chord set (s/v/q/o/hjkl/cycle/resize/equalize).
7. Multi-pane coordination audit for ui_refresh/LSP callbacks/search/completion geometry; CSS.
8. Tests: test_panes.py + PanesTests pilot cases.
9. Bilingual documentation sync.

## Verification

- New `tests/test_panes.py`: split tree structure, close folding and Split promotion, only preserving documents and state, resize fraction conservation/minimum clamp/equalize, leaf navigation order.
- Pilot cases:
  - After `:vsplit`, the two views show identical content; moving with `j` in the right pane leaves the left pane's cursor unchanged (independent ViewState), and each scrolls independently;
  - `:sp path` opens a different file in the new pane, content/breadcrumbs follow focus switches;
  - `Ctrl+W` chords (vim keybindings) s/v/h/j/k/l/q/o and cycle; `h` from the leftmost editor pane falls to the explorer;
  - `:q` with multiple panes closes the pane without exiting, with a single pane keeps the exit flow; `:only`;
  - After `+/-/< >/=`, the container width/height percentages take effect;
  - After `:bd` closes a document shared by multiple panes, each leaf rebinds correctly; `:q` quit is still blocked by the dirty check when a hidden buffer has changes.
- pyright strict 0/0; full `pytest tests` (currently 296 + new ones) passes.
  (**2026-09-28 verification**: `python -m pytest tests/ --collect-only` → **1354 tests collected**,
  `python -m pytest tests/ -q` exit 0; `python -m pyright yate/ tests/ tools/` → 0 errors / 0 warnings /
  0 informations. `tests/test_panes.py` now has **15** cases.)
- No packaging/frozen paths involved; no need to rebuild artifacts.

## Risks and Mitigations

- EditorView rebuilt during structural changes: focus loss/async mount — after all operations complete via host async methods, explicitly focus the target leaf; pilot tests assert after `pause()`.
- ViewState out of sync with the buffer: the only write points are focus switches and edit commands (editing only happens on the active leaf); after undo/redo changes `buf.cursor`, the active leaf treats the buffer as authoritative, so the snapshot taken when switching away is the latest position.
- ~30 `editor_view` references with missed semantic changes: audit point by point by grep under the "active vs all relevant" rule, with pilot coverage of edit coordination (same document typed in two panes, independent cursors).
- Terminal panel and Manual/Help/Output/Palette overlay screens go through the screen stack, not the pane system, with zero impact.
- vsc keybinding users only have ex command entry points (`Ctrl+W` stays as close-tab); if needed later, vsc chords can be configured, out of scope for now.
