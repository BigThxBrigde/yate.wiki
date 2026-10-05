# Theme Ownership Refactoring Plan: Scrollbar Injection + Component-Self-Held Theme (T1/T2 Governance)



> **Implementation status**: ✅ Implemented — 2026-10-05 full verification: document self-description is consistent with code artifacts.

> Goal: eliminate the two architectural tensions recorded in [review_ui_refine_20260927.md](../../reviews/2026-09-27-ui-refine.md) §4,

> so that both scrollbar injection and theme coloring conform to "component self-holding + strict layering"; the nature of the changes is primarily **code relocation + deletion**,

> without rewriting rendering algorithms or altering any visual appearance.

> This directory is the **sole source of planning** for this round of refactoring; the hard boundaries are simultaneously codified in

> [`.trae/rules/architecture-boundaries.md`](../../rules/architecture-boundaries.md),

> guarded by `tests/test_architecture.py` (2 new guards added this round).

> The item-by-item omission audit results are in §10.



---



## 1. Fact Baseline (measured 2026-09-27)



### 1.1 Upstream Evidence (Textual 8.2.8)



| # | Fact | Source |
|---|---|---|
| F1 | Textual scrollbars are **lazily created**: `vertical_scrollbar` / `horizontal_scrollbar` are properties, created on first access and registered via `_start_widget` | `.venv/Lib/site-packages/textual/widget.py:2036-2076` |
| F2 | `ScrollBar.renderer` is a ClassVar, **instance attribute assignment is effective** (the docs themselves include a `my_widget.horizontal_scrollbar.renderer = MyScrollBarRender` example) | `textual/scrollbar.py:226,245` |
| F3 | Before refactoring, `Editor.apply_theme` directly mutated the surface: `app.screen.styles.background`, all views (bg + `apply_scrollbar_theme` + `content_changed`), explorer_tree's 6 scrollbar styles, `status_bar.refresh_status`, `prompt_bar.styles.background`, `update_sidebar_head`, `tabbar.refresh_tabs`, `breadcrumbs.refresh_crumbs` | `yate/editor.py:1143-1177` |
| F4 | `apply_theme` has only 2 call sites: startup (`editor.py:260`) and `set_theme` (`editor.py:1140`, the `:theme` / `:set theme=` commands enter via `commands.py:156-220`) | — |
| F5 | Self-holding precedent for L2 components already exists: `EditorView.on_mount` reads `theme.active()` itself to color; `StatusBar.refresh_status` / `TabBar.refresh_tabs` / `Breadcrumbs.refresh_crumbs` are all component self-held refreshes, L3 merely triggers | `editor_view/editor.py:219-222` etc. |
| F6 | Full set of scrollable widgets: `EditorView`(ScrollView), `ExplorerTree`(Tree), `MarkdownDocScreen`'s `#doc-scroll`(VerticalScroll); `TerminalView` self-draws scrolling with no ScrollBar widget; palette/completion popups have no scrollbars | `editor_view/{editor,explorer,manual,terminal,palette,completion}.py` |
| F7 | Before refactoring, `theme.set_theme` had no callback/notification mechanism, only mutating the global `_active` | `yate/editor_view/theme.py:371-403` |



### 1.2 Gate Status (closing measured, 2026-09-27)



| Gate | Result |
|---|---|
| `pyright yate/ tests/ tools/` | **0 errors, 0 warnings, 0 informations** |
| `pytest tests/ -q` | **all green** (platform skips only) |
| `pytest tests/test_architecture.py -q` | **20 passed** (18 original + 2 new guards this round) |
| `tools.smoke_test run --skip-slow` | **882/882 checks, 84/84 scenarios, exit 0** |
| `tools.smoke_test compare --skip-slow` | **exit 0** (2 inheritance drifts attributed and baseline re-captured, see [Plan E](theme-ownership-refactoring-gate-docs-plan-e.md) §E.4) |



### 1.3 Verification Commands



```powershell

$env:PYTHONDONTWRITEBYTECODE='1'

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

.venv\Scripts\python.exe -m pytest tests -q

.venv\Scripts\python.exe -m tools.smoke_test run --skip-slow

.venv\Scripts\python.exe -m tools.smoke_test compare --skip-slow

```



---



## 2. Problem Statement (pre-refactoring)



### T1 Scrollbar: process-wide global monkey-patch



`yate/editor_view/scrollbars.py::install_slim_scrollbars()` does

`ScrollBar.renderer = SlimScrollBarRender` **class attribute** assignment, called by L4 `YateApp.__init__`:



- Takes effect for **all** Textual Apps in the process (including nested tests, future embedding scenarios), impossible to differentiate per App;
- Implicit global state, not easily discoverable by new readers as to where it takes effect;
- Upstream clearly provides a per-widget override hook (F2), so class-level patching amounts to "using a cruder tool".



### T2 Theme: L3 reaches in to mutate L2 widget internal state



`Editor.apply_theme` (L3 scheduling layer) directly writes `tree.styles.scrollbar_*`, `view.styles.background`,

`prompt_bar.styles.background`... strictly speaking it collides with "Editor does not directly hold widget internal state" (layering responsibility table):



- Component theme behavior is scattered in L3, easy to miss when adding new theme-aware components (apply_theme must remember to add a line);
- Components cannot independently test theme behavior;
- This is a legacy pattern (the ui-refine round only changed color values without expanding the gains); this round governs it thoroughly.



## 3. Goals and Non-Goals



- **Goal A (T1)**: delete the process-wide monkey-patch, switch to per-widget injection (F1/F2).
- **Goal B (T2)**: all the direct-mutation surface of `Editor.apply_theme` is pushed down to each L2 component to self-hold; L3 retains only
  the "trigger theme switch", no longer reaching in to mutate widget styles.
- **Non-goals**: do not alter any visual appearance (pixel-level equivalence after refactoring); do not touch keyproto / completion / LSP or other
  unrelated modules; do not introduce a global EventBus (forbidden by Rule 4); do not move `theme.py`'s L2 ownership (legacy location,
  all consumption directions are downward, relocation belongs to another round).



## 4. Option Comparison and Rejection Rationale



| Option | Content | Conclusion |
|---|---|---|
| A. Theme callback broadcast (**chosen**) | `theme.py` adds a subscription list; components subscribe in `on_mount`, unsubscribe in `on_unmount`, color themselves | Conforms to Rule 4 "1:N low-frequency broadcast → callback list"; component self-holding enables independent testing |
| B. Textual `watch_theme` (rejected) | Each component overrides the App's theme watcher | Components cannot get the App instance's watch hook, would have to detour through messages — equivalent to inventing an event bus, violating Rule 4 |
| C. Keep L3 direct mutation with added comments only (rejected) | Acknowledge legacy | User explicitly required "strict layering", does not resolve T2 |
| D. Keep class-level patch (rejected) | Leave T1 unchanged | Implicit global state is exactly the tension this round aims to eliminate |



**Confirmed decision (2026-09-27, user-selected)**: `Editor.apply_theme` is **thoroughly deleted** (no thin shell retained);

the "plan before execute" rule is codified in the main repo `<worktree>/.trae/rules/plan-before-execute.md`.



## 5. Plan Index (execute in order, run gates at the end of each Plan)



| # | Document | Content | Status |
|---|---|---|---|
| A | [theme-ownership-refactoring-theme-broadcast-plan-a.md](theme-ownership-refactoring-theme-broadcast-plan-a.md) | **Theme broadcast infrastructure**: `theme.py` subscribe/dispatch (exception isolation) + 4 unit tests | ✅ |
| B | [theme-ownership-refactoring-scrollbar-injection-plan-b.md](theme-ownership-refactoring-scrollbar-injection-plan-b.md) | **Scrollbar per-widget injection**: `apply_slim_scrollbars(widget)`, delete class-level patch, three mounting points | ✅ |
| C | [theme-ownership-refactoring-widget-theme-selfhold-plan-c.md](theme-ownership-refactoring-widget-theme-selfhold-plan-c.md) | **Seven-component self-held theme**: subscribe/unsubscribe + `_apply_theme`; delete `Editor.apply_theme` / `update_sidebar_head`; L4 `watch_theme` | ✅ |
| D | [theme-ownership-refactoring-architecture-guards-plan-d.md](theme-ownership-refactoring-architecture-guards-plan-d.md) | **Architecture guards**: forbid class-level patch, forbid editor.py direct widget style mutation | ✅ |
| E | [theme-ownership-refactoring-gate-docs-plan-e.md](theme-ownership-refactoring-gate-docs-plan-e.md) | **Gates and docs**: full gates, smoke run/compare, baseline attribution, review backfill | ✅ |
| F | [theme-ownership-refactoring-theme-gap-terminal-message-plan-f.md](theme-ownership-refactoring-theme-gap-terminal-message-plan-f.md) | **Legacy gap absorption**: TerminalPanel subscribe trio + PromptBar dynamic-color re-render (legacy debt, not introduced by A–E) | ✅ |



### Dependency Relationships



```mermaid

flowchart LR

    A[Plan A broadcast infra<br/>theme.py + unit tests] --> C[Plan C component self-hold migration<br/>seven components + delete apply_theme]

    B[Plan B scrollbar injection<br/>scrollbars.py + mounting points]

    B --> D[Plan D architecture guards]

    C --> D

    A --> E[Plan E closing<br/>gates + baseline + doc backfill]

    B --> E

    C --> E

    D --> E

```



- Plan A and Plan B are **dependency-free and can run in parallel**;
- Plan C depends on A (components subscribe to broadcast); Plan D depends on B+C (guards nail down the governance result);
- Plan E closes out (gates, baseline, doc backfill).



## 6. Post-Refactoring Dependency Surface (T2 governance completed state)



| Mechanism | Layer | Consumed by | Direction |
|---|---|---|---|
| `theme.py` subscribe broadcast (`subscribe`/`_notify`) | L2 `editor_view` package | L2 components (subscribers), L3 `Editor.set_theme`, L4 `watch_theme` | all consume L2 downward |
| `apply_slim_scrollbars()` | L2 `scrollbars.py`, depends only on textual | L2 component `on_mount` self-call | same-layer self-held |
| Seven components' `_apply_theme` self-held | L2 each widget | itself | component behavior within component |
| `Editor` (L3) | only `set_theme` calls `theme.set_theme()` + constructs `SidebarHead` | — | L3→L2 assembly; direct-mutation surface cleared to zero (nailed by Plan D guards) |
| `YateApp.watch_theme` (L4) | reads `theme.active()` to refresh its own screen | — | L4→L2 downward |



Boundary notes:



1. **`theme.py` keeps L2 ownership**: global theme state, consumption directions of L2/L3/L4 all downward, legal; not moved to L0
   (moving it is another relocation round, legacy location not expanded).
2. **L0 terminal zero participation**: the original `apply_theme` did not color the terminal, this round adds no L0→L2 dependency;
   if the terminal needs theme color in the future, follow rules via constructor injection of `Callable` (N30 pattern precedent), not subscription.
3. **Broadcast is a synchronous callback list**, not an EventBus (Rule 4 forbids a global bus): `_notify` dispatches one by one on the same thread +
   exception isolation, conforming to the whitelisted mechanism "1:N low-frequency broadcast → callback list".



## 7. Risks and Mitigations



| Risk | Mitigation | Rollback |
|---|---|---|
| Lazy-creation timing: `on_mount` accesses scrollbar property too early/late | F1 proves property access is safe at any time (auto-create + register) | Plan B committed independently, can revert alone |
| Split-pane dynamically created view misses broadcast | `on_mount` first manually calls `_apply_theme()` (F5 precedent) | Component-level fallback to one L3 call line |
| No app context during broadcast (cli startup `theme.set_theme`) | subscription list is empty then, dispatch is no-op | — |
| Visual drift | Plan E runs `smoke_test compare` to record drift, attribute item by item | Rollback per widget |
| Single subscriber exception interrupts broadcast | `_notify` isolates each with try/except + `log.warning` | — |



## 8. Smoke Test Checklist



- Startup / explorer icons and track / `:theme <name>` round-trip switching / prompt_bar submit flow /
  `:help` (MarkdownDocScreen scrollbar injection path) — covered by the
  `view` / `explorer` / `integration` group scenarios of `tools.smoke_test` (84/84 scenarios).
- Theme broadcast special: a one-time pilot probe asserted six styles update with `:theme latte` switch and restore on switching back to mocha
  (Plan C §C.5, temporary script deleted, conclusions recorded in §C.5).



## 9. Related Documents



| Document | Relationship |
|---|---|
| [`.trae/rules/architecture-boundaries.md`](../../rules/architecture-boundaries.md) | Hard boundary rules (R1–R12); no rule changes this round, only 2 new guard cases added |
| [`.trae/rules/plan-before-execute.md`](../../rules/plan-before-execute.md) | Codification of this round's process lesson: plan before execute for complex tasks |
| [`../theme-ownership-plan.md`](../theme-ownership-plan.md) | Preceding single-file plan (superseded by this directory, kept as a pointer) |
| [`../../review/2026-09-27-ui-refine.md`](../../reviews/2026-09-27-ui-refine.md) | Source of T1/T2 discovery; §4 has backfilled the governance result |



## 10. Audit Record (2026-09-27)



Item-by-item inventory against the §3 goals + §5 per-Plan acceptance (original single-file plan §9, migrated to this section):



| # | Baseline item | Plan coverage | Execution status | Conclusion |
|---|---|---|---|---|
| 1 | Plan A four subscription unit tests | A | 4 passed | No omission |
| 2 | Plan B instance injection + class default unchanged (F1/F2 evidence) | B | pilot assertion passed | No omission |
| 3 | Plan C two call-site deletions (F4: startup / set_theme) | C | `apply_theme` deleted entirely, guards nailed | No omission |
| 4 | Plan C `update_sidebar_head` handling | C | User decision upgraded to thorough deletion (original design "shrink to plain-text update"), synced | No omission (decision overridden) |
| 5 | Plan D two architecture guards | D | 20 cases all passed | No omission |
| 6 | **Risk table "compare records visual drift"** | E | **omitted during execution** (only ran `run`) → re-run completed: found 2 baseline drifts (`set_options_matrix` added readonly check item, `stress_key_fuzz` sequence permutation), reproduced one by one on the pre-refactoring branch `enh/ui-refine` → **attributed to master merge inheritance, not introduced by this refactoring**; after re-capturing those 2 baselines compare exit 0 (882/882) | **Closed** (Plan E §E.4) |
| 7 | `watch_theme` no-op before mount + `on_mount`補刷 | C | Implemented and probe-covered | No omission |
| 8 | Two implementation refinements (`@override`, `setattr`) | B/C | Recorded in corresponding Plan acceptance section | No omission |
| 9 | Risk table "split-pane dynamically created view misses broadcast" | C | `on_mount` first self-fetches theme as fallback (F5 precedent), probe includes dynamic view path | No omission |
| 10 | L0 terminal does not participate in theme (§6 boundary point 2) | — | Maintains zero participation; future need goes via constructor injection Callable | Pushed out as planned |
| 11 | Second-round review leftover ①: TerminalPanel does not switch with theme (legacy, old apply_theme also uncovered) | F | Trio completed, 5 new test cases including 2 TerminalPanel cases | Closed (Plan F) |
| 12 | Second-round review leftover ②: PromptBar active prefix color/message color lingers on theme switch (legacy transient state) | F | `prefix_spec` single-source default + `_render_message` re-render, owner semantics nailed | Closed (Plan F) |
| 13 | PR #29 AI review blocker: `_render_message` message text interpolated without markup escaping (legacy same issue) | F follow-up | `rich.markup.escape()` wrapping interpolation + regression case | Closed (review follow-up) |
| 14 | PR #29 AI review improvement: `subscribe` does not dedupe, repeated subscription leaves stale entries | A follow-up | equality folding before append + regression case | Closed (review follow-up) |
| 15 | PR #29 AI review performance: `ExplorerTree._apply_theme` full `refresh_tree()` | — | Review self-assessed current frequency acceptable, registered as suspended | ⏸ Suspended (known optimization point) |



**Conclusion: aside from item 6 (compare gate missed, since supplemented and attributed) there are no omissions; all acceptance criteria passed by actual measurement.**

PR #29 AI review (1 blocker + 2 improvements) handling details in [review_ui_refine_20260927.md §7](../../reviews/2026-09-27-ui-refine.md).



## 11. Commit Record



| Commit | Content |
|---|---|
| `046fcff` | Plan A/B/C: refactored product code (broadcast infra + injection + self-hold migration + delete apply_theme) |
| `1b49208` | Plan D: 2 architecture guards |
| `47567db` | Plan E: review doc backfill "governed" |
| `766b266` | Plan E: sub-plan split + 2 inheritance drift baseline re-captures |
| `fec98ed` | Plan E: plan directory reorganized per app-layering-plans spec (README + Plan A–E separate volumes) |
| (review fix) | Plan B §B.6: add `ExplorerTree.on_mount` / `EditorView.on_mount`'s `super().on_mount()` (the former introduced this round, the latter legacy), fix `ScrollView._refresh_scrollbars` shadowing; incidentally clean `test_scrollbars.py` duplicate `asyncio` import |
| (Plan F) | Plan F: TerminalPanel subscribe trio + PromptBar `prefix_spec`/`_render_message` dynamic-color re-render; `test_theme_subscribe.py` expanded by 5 cases (9 passed); pyright 0 diagnostics, pytest all green, smoke run 882/882 + compare 932/932 zero drift |
| (PR review follow-up) | PR #29 AI review: blocker markup escaping (`escape()`) + improvement subscribe dedupe; 2 new regression cases added; review doc §7 registered |
