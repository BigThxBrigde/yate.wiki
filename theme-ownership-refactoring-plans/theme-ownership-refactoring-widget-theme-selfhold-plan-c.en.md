# Plan C — Seven Components Own Their Own Theming: Deleting `Editor.apply_theme` (T2 Remediation)

> Status: ✅ **Completed** (2026-09-27) · Predecessor: [Plan A](theme-ownership-refactoring-theme-broadcast-plan-a.md) (broadcast primitives) ·
> Successor: [Plan D](theme-ownership-refactoring-architecture-guards-plan-d.md)
> Exclusive files: `yate/editor_view/{editor,explorer,commandline,chrome,statusbar}.py`,
> `yate/editor.py`, `yate/app.py`
> Gate: theme broadcast probe (§C.5) — all six styles assertions equal; pyright 0 diagnostics; pytest fully green

---

## C.1 Background

Before the refactoring, `Editor.apply_theme` (`yate/editor.py:1143-1177`, master plan F3) was the concentrated embodiment of L3 direct mutation:
`app.screen.styles.background`, each view's bg + `apply_scrollbar_theme` + `content_changed`,
the explorer's 6 scrollbar style items, `prompt_bar.styles.background`, `status_bar.refresh_status()`,
`update_sidebar_head()`, `tabbar.refresh_tabs()`, `breadcrumbs.refresh_crumbs()`.
It had only 2 call sites: startup (`:260`) and `set_theme` (`:1140`, master plan F4).

A precedent for L2 self-ownership already existed (master plan F5): `EditorView.on_mount` reads `theme.active()` itself and colors itself;
`StatusBar.refresh_status` and the like were already component-owned refreshes where L3 merely triggered them. This round returns even the "triggering" to the components.

## C.2 Deliverables (Self-Ownership Component List)

| Component (L2) | Content of its self-owned `_apply_theme` | Subscription approach |
|---|---|---|
| `EditorView` | bg + `apply_scrollbar_theme()` + `content_changed()` | `on_mount` applies once first, then subscribes; the `_theme_unsubscribe` attribute holds the unsubscribe hook |
| `ExplorerTree` | 6 scrollbar style items (fully transparent track / thumb border color / hover brightening / active accent) + `refresh_tree()` | Same as above; `on_mount` gains `@override` (pyright strict) |
| `PromptBar` | Four `styles.background` spots: bar + message/prompt/input | Same as above (absorbs the original direct-write section in `on_mount`) |
| `SidebarHead` (new class) | Panel background + `sidebar_head_text()` bold title | Replaces the bare `Static` in the original `yate/editor.py` + L3 `update_sidebar_head()` |
| `TabBar` | `refresh_tabs()` | `on_mount` subscribes `refresh_tabs` (an existing self-owned method) |
| `Breadcrumbs` | bg + re-render | The bg direct-write moves from L3 into `refresh_crumbs()`; subscribes to it |
| `StatusBar` | `refresh_status()` | Subscribes to the existing self-owned method |

Unified pattern (the trio for every component):

```python
_theme_unsubscribe: Callable[[], None] | None = None   # None = not mounted

def on_mount(self) -> None:
    self._apply_theme()                                 # fetch the current theme first (fallback for dynamic creation)
    self._theme_unsubscribe = theme.subscribe(self._apply_theme)

def on_unmount(self) -> None:
    if self._theme_unsubscribe is not None:
        self._theme_unsubscribe()
        self._theme_unsubscribe = None
```

## C.3 Shrinkage on the L3 / L4 Side

| Location | Change |
|---|---|
| `yate/editor.py::apply_theme` | **Deleted** (user decision: delete outright, no thin shell left behind) |
| `yate/editor.py::update_sidebar_head` | **Deleted** (the responsibility fully moves to `SidebarHead`) |
| `yate/editor.py` startup-path `apply_theme()` call | Deleted (components fetch the theme themselves when mounted) |
| `yate/editor.py::set_theme` internal `apply_theme()` call | Deleted (`theme.set_theme()` already broadcasts internally; L3 is left with only validation + the theme bridge + assigning `app.theme` + the user notice) |
| `yate/editor.py` import cleanup | `textual.color.Color`, `textual.widgets.Static` removed; the `chrome` import becomes `Breadcrumbs, SidebarHead, TabBar` |
| `yate/app.py::watch_theme` | **New** (L4 self-ownership): the screen is the only surface owned by the shell, so when the theme reactive changes, refresh `screen.styles.background`; no-op before mounting (`screen_stack` emptiness check) |
| `yate/app.py::on_mount` | Adds one `screen.styles.background = theme.active().bg` (`watch_theme` does not fire for pre-mount assignments, so the startup screen needs this extra refresh) |

## C.4 Design Points

1. **`on_mount` fetches first, then subscribes**: the ordering guarantees "paint once first, then listen for later changes"; dynamically created views (pane splits,
   leaves newly opened after a `:theme` switch) do not depend on whether a broadcast was missed.
2. **`watch_theme` pre-mount no-op**: a Textual reactive watcher can fire during the initial assignment phase inside
   `super().__init__()`, when `screen_stack` is still empty — skip via the emptiness check, and `on_mount` does the extra refresh.
3. **`content_changed()` rehomed**: previously L3 called it on each view; now it is internal to `EditorView._apply_theme`
   (it is the component's internal reaction of "the theme changed → recompute render geometry").
4. **Subscribe to existing methods rather than wrapping**: `StatusBar`'s/`TabBar`'s `refresh_status`/`refresh_tabs`
   are already self-owned refreshes and are passed directly as listeners, adding no new indirection layer.

## C.5 Acceptance Evidence (one-shot pilot probe, temporary script deleted)

Asserted against `YateApp` (`run_test(size=(100, 30))`), a mocha → `set_theme("latte")` → mocha round trip:

| Assertion point | Content |
|---|---|
| `prompt_bar.styles.background` | == `Color.parse(t.panel)`, after switching == `Color.parse(t2.panel)` |
| `sidebar_head.styles.background` | Same as above (panel) |
| `app.screen.styles.background` | == `t.bg` → `t2.bg` |
| `status_bar.styles.background` | == `t.accent` → `t2.accent` |
| `view.styles.background` | == `t.bg` → `t2.bg` |
| `tree.styles.scrollbar_color` | == `Color.parse(t.border)` → `t2.border` |

All hit → **"THEME BROADCAST OK"**; the architecture guard `test_editor_does_not_paint_widget_styles`
(Plan D) long-term pins "editor.py's direct-mutation surface is zeroed out".

## C.6 Behavioral Equivalence

Zero visual change: each component's `_apply_theme` assignments match the corresponding lines of the original `apply_theme` one by one
(only relocated); the `tools.smoke_test` full-scenario checks pass 100% (master plan §1.2), corroborating no regression.
