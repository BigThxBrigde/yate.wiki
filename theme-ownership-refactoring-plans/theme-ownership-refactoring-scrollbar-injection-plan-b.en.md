# Plan B — Per-widget Scrollbar Injection: Removing the Process-level Monkey-patch (T1 Governance)

> Status: ✅ **Completed** (2026-09-27) · Predecessor: none (can run in parallel with [Plan A](theme-ownership-refactoring-theme-broadcast-plan-a.md)) ·
> Successor: [Plan D](theme-ownership-refactoring-architecture-guards-plan-d.md)
> Exclusive files: `yate/editor_view/scrollbars.py`, `yate/editor_view/{editor,explorer,manual}.py` (only the `on_mount` mount lines),
> `yate/app.py` (only removing the call), `tests/test_scrollbars.py`
> Gate: `tests/test_scrollbars.py` fully passing; the `ScrollBar.renderer` class default must be asserted as **unmodified** in tests

---

## B.1 Background

Before the refactoring, `install_slim_scrollbars()` achieved global slim scrollbars via the
**class-attribute assignment** `ScrollBar.renderer = SlimScrollBarRender`
(master plan §2 T1): it took effect for every Textual App in the process,
constituted implicit global state, and the upstream already provides per-widget hooks (master plan F2).

## B.2 Deliverables

| Symbol | Change | Description |
|---|---|---|
| `install_slim_scrollbars()` | **Deleted** | The class-level patch no longer exists |
| `apply_slim_scrollbars(widget: Widget) -> None` | **Added** | Reads `widget.vertical_scrollbar` / `horizontal_scrollbar` (F1: the property lazily creates and registers on first access), then uses `setattr` to set the **instance** renderer |
| `ScrollBar` import | Removed | The module no longer references the class, eliminating any regression to class-level assignment at the root |
| Mount points ×3 | One new `on_mount` line | `EditorView.on_mount`, `ExplorerTree.on_mount`, `MarkdownDocScreen.on_mount` (`#doc-scroll`) — covering all scrollable widgets (master plan F6) |
| `YateApp.__init__` call | Deleted | L4 no longer initiates global changes |

## B.3 Design Highlights

1. **Lazy creation doubles as triggering**: the property access inside `apply_slim_scrollbars` is itself "get or create" (F1),
   safe to access at `on_mount` time, with no need to worry about creation order.
2. **`setattr` explicitly bypasses a typing limitation**: upstream declares `renderer` as a `ClassVar`; typing conventions do not allow
   direct instance assignment (pyright would block it); but per-widget overriding is **officially documented usage** in Textual
   (the `scrollbar.py` docstring example). Use `setattr` + a comment explaining the rationale — not a silent ignore
   (the project forbids `# type: ignore`; `cast`/explicit expression is preferred).
3. **Mount points are self-held at the nearest location**: each of the three scrolling components calls one line in its own `on_mount`;
   new scrolling components just copy one line; dynamically created widgets (split view, the `:help` screen) are covered
   naturally (triggered when each mounts).
4. **Zero behavior change**: only the drawn glyphs change (`▐` / `▂` half-cell/quarter-cell); mouse metadata is carried over as-is;
   drag/hover/click scrolling are all preserved (the behavior tests established in the ui-refine round remain untouched).

## B.4 Old → New Mapping

| Old | New |
|---|---|
| `ScrollBar.renderer = SlimScrollBarRender` (process-level) | Instance attribute on each scrolling widget |
| `YateApp.__init__` calls `install_slim_scrollbars()` | Each component's `on_mount` calls `apply_slim_scrollbars(self)` |
| Effect: all Apps in a single process | Effect: only yate's own scrolling widgets |

## B.6 Review Fixes (2026-09-27, found during implementation review)

While re-reviewing the implementation against the plan, an `on_mount` override shadowing problem was found and fixed:

- **Introduced in this round**: when overriding `ExplorerTree.on_mount` (Tree inherits ScrollView), it did not call
  `super().on_mount()`, shadowing `ScrollView.on_mount`'s `_refresh_scrollbars()`
  (scroll_view.py:58 / widget.py:2078, which refreshes scrollbar **visibility**) — `super()` has been added.
- **Legacy defect fixed along the way**: `EditorView.on_mount` had likewise lacked `super().on_mount()`
  since its initial commit (previously masked by the `watch_scroll_x/y` + resize path); it has been added too.
- Evidence: Textual's `App`/`Screen` only have **private** `_on_mount`/`_watch_theme` (private handlers are
  invoked independently of public overrides), so `YateApp.watch_theme` and each Screen's `on_mount` have no
  shadowing problem; the MROs of the three classes in `chrome.py` / `PromptBar` / `StatusBar` contain no public
  `on_mount`, so omitting `@override` is correct.
- Re-verification: pyright (latest version) 0 errors; pytest fully green; `smoke_test compare` exit 0.

## B.7 Acceptance Evidence

- `tests/test_scrollbars.py::test_install_points_widget_scrollbars_at_slim` rewritten as an **in-pilot assertion**
  (lazy creation requires an active App context): after injection, `widget.vertical_scrollbar.renderer is SlimScrollBarRender`
  and likewise `widget.horizontal_scrollbar.renderer`; **and it asserts `ScrollBar.renderer is not SlimScrollBarRender`**
  — the class default is unmodified, and the process-level patch no longer exists.
- The architecture guard in [Plan D](theme-ownership-refactoring-architecture-guards-plan-d.md),
  `test_no_class_level_scrollbar_renderer_patch`, pins this conclusion permanently.
- `pyright yate/ tests/ tools/` → 0 diagnostics; all scrollbar-related scenarios in `tools.smoke_test` pass.
