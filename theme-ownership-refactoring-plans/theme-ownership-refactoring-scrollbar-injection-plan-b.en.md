# Plan B — Per-widget Scrollbar Injection: Removing the Process-level Monkey-patch (T1 Governance)


> **Implementation status**: ✅ Implemented — 2026-10-05 full audit: the document's self-description is consistent with the code artifacts.

> Post: [Plan D](theme-ownership-refactoring-architecture-guards-plan-d.md)

> Exclusive files: `yate/editor_view/scrollbars.py`, `yate/editor_view/{editor,explorer,manual}.py` (only the `on_mount` mount lines),

> `yate/app.py` (only the deletion of the call), `tests/test_scrollbars.py`

> Gate: `tests/test_scrollbars.py` fully passes; `ScrollBar.renderer` class default is asserted **unchanged** in the tests



---


## B.1 Background


Before the refactoring, `install_slim_scrollbars()` used `ScrollBar.renderer = SlimScrollBarRender`

as a **class-attribute assignment** to achieve global slim scrollbars (Master Plan §2 T1): it took effect for all Textual Apps in the process,

introduced implicit global state, even though upstream already provides a per-widget hook (Master Plan F2).



## B.2 Deliverables


| Symbol | Change | Description |
|---|---|---|
| `install_slim_scrollbars()` | **Removed** | The class-level patch no longer exists |
| `apply_slim_scrollbars(widget: Widget) -> None` | **Added** | After reading `widget.vertical_scrollbar` / `horizontal_scrollbar` (F1: property lazily creates and registers on first access), uses `setattr` to set the **instance** renderer |
| `ScrollBar` import | Removed | The module no longer references the class, eliminating the class-level assignment from the root |
| Mount points ×3 | Added one `on_mount` line | `EditorView.on_mount`, `ExplorerTree.on_mount`, `MarkdownDocScreen.on_mount` (`#doc-scroll`) — covering all scrollable widgets (Master Plan F6) |
| `YateApp.__init__` call | Removed | L4 no longer initiates a global change |



## B.3 Design Points


1. **Lazy creation triggers immediately**: the property access inside `apply_slim_scrollbars` is itself a "get-or-create" (F1),

   accessing it at `on_mount` time is safe, no need to care about creation order.

2. **`setattr` explicitly bypasses typing restrictions**: upstream declares `renderer` as a `ClassVar`, and typing rules forbid

   direct instance assignment (pyright would block it); but per-widget override is Textual's **official documented usage**

   (the `scrollbar.py` docstring example). Use `setattr` + a comment explaining the reason — not a silent ignore

   (the project forbids `# type: ignore`; `cast`/explicit expression is preferred).

3. **Mount points are self-contained nearby**: the three scroll components each call one line in their own `on_mount`; a new scroll component just copies that one line;

   dynamically created widgets (split view, `:help` screen) are covered naturally (triggered at their own mount).

4. **Zero behavioral change**: only the drawn glyphs change (`▐` / `▂` half-cell/quarter-cell); mouse metadata is carried over as-is,

   drag/hover/click scrolling are all preserved (the behavior tests established in the ui-refine round remain untouched).



## B.4 Old → New Comparison


| Old | New |
|---|---|
| `ScrollBar.renderer = SlimScrollBarRender` (process-level) | each scroll widget's instance attribute |
| `YateApp.__init__` calls `install_slim_scrollbars()` | each component's `on_mount` calls `apply_slim_scrollbars(self)` |
| Effect: all Apps in a single process | Effect: only yate's own scroll widgets |



## B.6 Review Fixes (2026-09-27, found during implementation review)


During the plan review of the implementation, the `on_mount` override-shadowing issue was discovered and fixed:



- **Introduced this round**: `ExplorerTree.on_mount` (Tree inherits ScrollView) did not call `super().on_mount()` when overriding,

  shadowing ScrollView's `on_mount` `_refresh_scrollbars()` (scroll_view.py:58 / widget.py:2078, scrollbar **visibility** refresh) — `super()` has been added.

- **Pre-existing defect fixed along the way**: `EditorView.on_mount` had also been missing `super().on_mount()` since the initial commit

  (previously masked by the `watch_scroll_x/y` + resize path), so it was added as well.

- Evidence: Textual's `App`/`Screen` only have **private** `_on_mount`/`_watch_theme` (private handlers

  are called independently of public overrides), so `YateApp.watch_theme` and each Screen's `on_mount` have no shadowing issue;

  the MRO of the three classes in `chrome.py` / `PromptBar` / `StatusBar` has no public `on_mount`, so not adding `@override` is correct.

- Re-verification: pyright (latest version) 0 errors; pytest all green; `smoke_test compare` exit 0.



## B.7 Acceptance Evidence


- `tests/test_scrollbars.py::test_install_points_widget_scrollbars_at_slim` was rewritten as a **pilot-scoped assertion**

  (lazy creation requires an active App context): after injection, `widget.vertical_scrollbar.renderer is SlimScrollBarRender`

  and `widget.horizontal_scrollbar.renderer` is the same; **and it asserts `ScrollBar.renderer is not SlimScrollBarRender`**

  — the class default is unchanged, the process-level patch no longer exists.

- Architecture guard [Plan D](theme-ownership-refactoring-architecture-guards-plan-d.md)'s

  `test_no_class_level_scrollbar_renderer_patch` permanently pins this conclusion.

- `pyright yate/ tests/ tools/` → 0 diagnostics; `tools.smoke_test`'s scrollbar-related scenarios all pass.
