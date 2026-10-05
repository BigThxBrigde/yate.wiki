# Plan C — Seven-Component Self-Owned Theme: Remove `Editor.apply_theme` (T2 Governance)

> **Implementation status**: ✅ Implemented — 2026-10-05 full audit: document self-description matches code artifacts.

> Follow-up: [Plan D](theme-ownership-refactoring-architecture-guards-plan-d.md)

> Exclusive files: `yate/editor_view/{editor,explorer,commandline,chrome,statusbar}.py`,

> `yate/editor.py`, `yate/app.py`

> Gate: theme broadcast probe (§C.5) six `styles` assertions all equal; pyright 0 diagnostics; pytest fully green



---



## C.1 Background



Before the refactor, `Editor.apply_theme` (`yate/editor.py:1143-1177`, charter F3) was the concentrated embodiment of L3 directly mutating faces:

`app.screen.styles.background`, each view's bg + `apply_scrollbar_theme` + `content_changed`,

explorer's 6 scrollbar styles, `prompt_bar.styles.background`, `status_bar.refresh_status()`,

`update_sidebar_head()`, `tabbar.refresh_tabs()`, `breadcrumbs.refresh_crumbs()`.

Call sites only 2: startup (`:260`) and `set_theme` (`:1140`, charter F4).



The L2 component self-ownership precedent already existed (charter F5): `EditorView.on_mount` reads `theme.active()` itself to apply color;

`StatusBar.refresh_status` and similar were already component self-owned refreshes, with L3 only triggering them. This round returns the "trigger" to the components as well.



## C.2 Deliverables (Self-Owned Component List)



| Component (L2) | Self-owned `_apply_theme` content | Subscription method |

|---|---|---|

| `EditorView` | bg + `apply_scrollbar_theme()` + `content_changed()` | execute once in `on_mount` then subscribe; `_theme_unsubscribe` attribute holds the unsubscribe hook |

| `ExplorerTree` | 6 scrollbar styles (track fully transparent / thumb border color / hover brighten / active accent) + `refresh_tree()` | same as above; add `@override` in `on_mount` (pyright strict) |

| `PromptBar` | bar + message/prompt/input four `styles.background` | same as above (absorbing the original `on_mount` direct-write block) |

| `SidebarHead` (new class) | panel background + `sidebar_head_text()` bold title | replaces the bare `Static` in `yate/editor.py` + L3 `update_sidebar_head()` |

| `TabBar` | `refresh_tabs()` | subscribe `refresh_tabs` in `on_mount` (existing self-owned method) |

| `Breadcrumbs` | bg + re-render | bg direct-write moved from L3 into `refresh_crumbs()`; subscribe to it |

| `StatusBar` | `refresh_status()` | subscribe to existing self-owned method |



Unified pattern (three-piece set per component):



```python

_theme_unsubscribe: Callable[[], None] | None = None   # None = not mounted





def on_mount(self) -> None:

    self._apply_theme()                                 # first take current theme (dynamic creation fallback)

    self._theme_unsubscribe = theme.subscribe(self._apply_theme)





def on_unmount(self) -> None:

    if self._theme_unsubscribe is not None:

        self._theme_unsubscribe()

        self._theme_unsubscribe = None

```



## C.3 Contraction on the L3 / L4 Side



| Location | Change |

|---|---|

| `yate/editor.py::apply_theme` | **Deleted** (user decision: delete outright, no thin shell left) |

| `yate/editor.py::update_sidebar_head` | **Deleted** (responsibility entirely transferred to `SidebarHead`) |

| `yate/editor.py` startup path `apply_theme()` call | Deleted (component takes theme on mount) |

| `yate/editor.py::set_theme` inner `apply_theme()` call | Deleted (`theme.set_theme()` already broadcasts internally; L3 only retains validation + theme bridge + `app.theme` assignment + user prompt) |

| `yate/editor.py` import cleanup | remove `textual.color.Color`, `textual.widgets.Static`; change `chrome` import to `Breadcrumbs, SidebarHead, TabBar` |

| `yate/app.py::watch_theme` | **Added** (L4 self-owned): screen is the sole surface owned by the shell; when the theme reactive changes, refresh `screen.styles.background`; no-op before mount (empty `screen_stack` check) |

| `yate/app.py::on_mount` | add one `screen.styles.background = theme.active().bg` (`watch_theme` doesn't trigger on pre-mount assignment, startup screen needs a refresh) |



## C.4 Design Highlights



1. **`on_mount` takes first then subscribes**: order guarantees "paint once first, then listen for subsequent", dynamically created views (split screen, leaves newly opened after `:theme` switch) don't depend on whether they missed a broadcast.

2. **`watch_theme` pre-mount no-op**: Textual reactive watcher may trigger during the initial assignment phase inside `super().__init__()`, at which point `screen_stack` is empty — check empty and skip, `on_mount` refreshes.

3. **`content_changed()` restored to place**: originally called by L3 on each view; now belongs inside `EditorView._apply_theme` (it is the component-internal reaction of "theme changed → recompute render geometry").

4. **Subscribe to existing methods rather than wrapping a layer**: `StatusBar`/`TabBar`'s `refresh_status`/`refresh_tabs` are already self-owned refreshes, passed directly as listeners, no new indirection layer added.



## C.5 Acceptance Evidence (one-off pilot probe, temporary script deleted)



Assert on `YateApp` (`run_test(size=(100, 30))`), mocha → `set_theme("latte")` → mocha round trip:



| Assertion point | Content |

|---|---|

| `prompt_bar.styles.background` | == `Color.parse(t.panel)`, after switch == `Color.parse(t2.panel)` |

| `sidebar_head.styles.background` | same as above (panel) |

| `app.screen.styles.background` | == `t.bg` → `t2.bg` |

| `status_bar.styles.background` | == `t.accent` → `t2.accent` |

| `view.styles.background` | == `t.bg` → `t2.bg` |

| `tree.styles.scrollbar_color` | == `Color.parse(t.border)` → `t2.border` |



All hit → **"THEME BROADCAST OK"**; architecture guard `test_editor_does_not_paint_widget_styles`

(Plan D) pins "editor.py direct-mutation surface cleared to zero" long-term.



## C.6 Behavioral Equivalence



Zero change in visual presentation: each component's `_apply_theme` assignment content is identical line-by-line to the corresponding lines of the original `apply_theme`

(only relocated); `tools.smoke_test` all-scenario checks pass 100% (charter §1.2), corroborating no regression.
