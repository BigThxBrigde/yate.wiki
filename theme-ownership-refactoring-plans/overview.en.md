# Theme Ownership Refactoring Plan: Scrollbar Injection + Widget Self-Held Themes (T1/T2 Remediation)

> Status: **Plans A–E all complete** (landed 2026-09-27, branch `ref/theme-ownership`).
> Goal: eliminate the two architectural tensions recorded in §四 of
> [review_ui_refine_20260927.md](../../reviews/2026-09-27-ui-refine.md),
> so that both scrollbar injection and theme coloring conform to
> 「widget self-ownership + strict layering」; the changes are mainly **code relocation + deletion**,
> with no rendering-algorithm rewrites and no visual changes of any kind.
> This directory is the **sole planning source** for this refactoring round; the hard boundaries are
> simultaneously codified in
> [`.trae/rules/architecture-boundaries.md`](../../rules/architecture-boundaries.md),
> guarded by `tests/test_architecture.py` (2 new guards added this round).
> The item-by-item omission audit results are in §10.

---

## 1. Factual Baseline (measured 2026-09-27)

### 1.1 Upstream Evidence (Textual 8.2.8)

| # | Fact | Source |
|---|---|---|
| F1 | Textual scrollbars are **lazily created**: `vertical_scrollbar` / `horizontal_scrollbar` are properties; first access creates them and registers via `_start_widget` | `.venv/Lib/site-packages/textual/widget.py:2036-2076` |
| F2 | `ScrollBar.renderer` is a ClassVar; **instance attribute assignment works** (the docs include a `my_widget.horizontal_scrollbar.renderer = MyScrollBarRender` example) | `textual/scrollbar.py:226,245` |
| F3 | Before the refactor, `Editor.apply_theme` directly touched surfaces: `app.screen.styles.background`, all views (bg + `apply_scrollbar_theme` + `content_changed`), 6 scrollbar style entries on explorer_tree, `status_bar.refresh_status`, `prompt_bar.styles.background`, `update_sidebar_head`, `tabbar.refresh_tabs`, `breadcrumbs.refresh_crumbs` | `yate/editor.py:1143-1177` |
| F4 | `apply_theme` had only 2 call sites: startup (`editor.py:260`) and `set_theme` (`editor.py:1140`, reached via `:theme` / `:set theme=` commands through `commands.py:156-220`) | — |
| F5 | The L2 widget self-ownership precedent already exists: `EditorView.on_mount` reads `theme.active()` itself for coloring; `StatusBar.refresh_status` / `TabBar.refresh_tabs` / `Breadcrumbs.refresh_crumbs` are all widget-self-held refreshes, with L3 only triggering | `editor_view/editor.py:219-222` etc. |
| F6 | Full set of scrollable widgets: `EditorView`(ScrollView), `ExplorerTree`(Tree), `#doc-scroll`(VerticalScroll) inside `MarkdownDocScreen`; `TerminalView` draws its own scrolling with no ScrollBar widget; the palette/completion popups have no scrollbars | `editor_view/{editor,explorer,manual,terminal,palette,completion}.py` |
| F7 | Before the refactor, `theme.set_theme` had no callback/notification mechanism whatsoever; it only changed the global `_active` | `yate/editor_view/theme.py:371-403` |

### 1.2 Gate Status (measured at wrap-up, 2026-09-27)

| Gate | Result |
|---|---|
| `pyright yate/ tests/ tools/` | **0 errors, 0 warnings, 0 informations** |
| `pytest tests/ -q` | **All green** (platform-only skips) |
| `pytest tests/test_architecture.py -q` | **20 passed** (original 18 + the 2 new guards this round) |
| `tools.smoke_test run --skip-slow` | **882/882 checks, 84/84 scenarios, exit 0** |
| `tools.smoke_test compare --skip-slow` | **exit 0** (2 inherited drifts were attributed and their baselines re-shot; see [Plan E](theme-ownership-refactoring-gate-docs-plan-e.md) §E.4) |

### 1.3 Verification Commands

```powershell
$env:PYTHONDONTWRITEBYTECODE='1'
.venv\Scripts\python.exe -m pyright yate/ tests/ tools/
.venv\Scripts\python.exe -m pytest tests -q
.venv\Scripts\python.exe -m tools.smoke_test run --skip-slow
.venv\Scripts\python.exe -m tools.smoke_test compare --skip-slow
```

---

## 2. Problem Statement (Pre-Refactor)

### T1 Scrollbars: Process-Level Global Monkey-Patch

`yate/editor_view/scrollbars.py::install_slim_scrollbars()` performs a
`ScrollBar.renderer = SlimScrollBarRender` **class attribute** assignment, called by L4
`YateApp.__init__`:

- It applies to **every** Textual App in the process (including nested tests and future embedding
  scenarios), with no per-App granularity;
- Implicit global state; new readers can hardly discover the activation path;
- Upstream clearly provides a per-widget override hook (F2), so a class-level patch amounts to
  「using a cruder tool」.

### T2 Themes: L3 Reaching Into L2 Widget Internal State

`Editor.apply_theme` (the L3 dispatch layer) directly writes `tree.styles.scrollbar_*`,
`view.styles.background`, `prompt_bar.styles.background`…… Strictly speaking this violates
「Editor does not directly hold widget internal state」 (the layering responsibility table):

- Widget theme presentation is scattered across L3; adding a new theme-aware widget risks missing a
  spot (apply_theme must remember to add a line);
- Widgets cannot be tested independently for theme behavior;
- It is a legacy pattern (the ui-refine round only changed color values without expanding the gains);
  this round remediates it thoroughly.

## 3. Goals and Non-Goals

- **Goal A (T1)**: remove the process-level monkey-patch, replacing it with per-widget injection (F1/F2).
- **Goal B (T2)**: all direct-touch surfaces of `Editor.apply_theme` sink to self-ownership by the
  individual L2 widgets; L3 keeps only 「triggering theme switches」 and no longer reaches into
  widget styles.
- **Non-goals**: no visual changes whatsoever (pixel-level equivalence after refactoring); no
  touching unrelated modules such as keyproto / completion / LSP; no global EventBus (rule 四
  forbids it); `theme.py`'s L2 placement stays (existing location, all consumption is downward;
  relocation belongs to another round).

## 4. Option Comparison and Rejection Rationale

| Option | Content | Verdict |
|---|---|---|
| A. Theme callback broadcast (**chosen**) | `theme.py` gains a subscription list; widgets subscribe in `on_mount`, unsubscribe in `on_unmount`, and color themselves | Conforms to rule 四 「1:N low-frequency broadcast → callback list」; widget self-ownership enables independent testing |
| B. Textual `watch_theme` (rejected) | Each widget overrides the App's theme watcher | Widgets cannot access the App instance's watch hook and would need to detour through messages — effectively inventing an event bus, violating rule 四 |
| C. Keep L3 direct writes, only add comments (rejected) | Accept the legacy | The user explicitly demanded 「strict layering」; does not resolve T2 |
| D. Keep the class-level patch (rejected) | Leave T1 untouched | Implicit global state is exactly the tension to be eliminated |

**Confirmed decision (user-selected 2026-09-27)**: `Editor.apply_theme` **deleted entirely**
(no thin shell kept);
the 「plan before execute」 rule is codified in the main repo at
`d:/Programming/yate/.trae/rules/plan-before-execute.md`.

## 5. Plan Index (executed in order; run gates at the end of each Plan)

| # | Document | Content | Status |
|---|---|---|---|
| A | [theme-ownership-refactoring-theme-broadcast-plan-a.md](theme-ownership-refactoring-theme-broadcast-plan-a.md) | **Theme broadcast infrastructure**: `theme.py` subscribe/dispatch (exception isolation) + 4 unit tests | ✅ |
| B | [theme-ownership-refactoring-scrollbar-injection-plan-b.md](theme-ownership-refactoring-scrollbar-injection-plan-b.md) | **Per-widget scrollbar injection**: `apply_slim_scrollbars(widget)`, class-level patch removed, 3 mounting points | ✅ |
| C | [theme-ownership-refactoring-widget-theme-selfhold-plan-c.md](theme-ownership-refactoring-widget-theme-selfhold-plan-c.md) | **Seven widgets self-hold their themes**: subscribe/unsubscribe + `_apply_theme`; `Editor.apply_theme` / `update_sidebar_head` deleted; L4 `watch_theme` | ✅ |
| D | [theme-ownership-refactoring-architecture-guards-plan-d.md](theme-ownership-refactoring-architecture-guards-plan-d.md) | **Architecture guards**: no class-level patches, no editor.py direct widget-style writes | ✅ |
| E | [theme-ownership-refactoring-gate-docs-plan-e.md](theme-ownership-refactoring-gate-docs-plan-e.md) | **Gates and docs**: full gates, smoke run/compare, baseline attribution, review backfill | ✅ |
| F | [theme-ownership-refactoring-theme-gap-terminal-message-plan-f.md](theme-ownership-refactoring-theme-gap-terminal-message-plan-f.md) | **Legacy gap remediation**: TerminalPanel subscription trio + PromptBar dynamic-color re-rendering (pre-existing old debt, not introduced by A–E) | ✅ |

### Dependency Graph

```mermaid
flowchart LR
    A[Plan A broadcast infra<br/>theme.py + unit tests] --> C[Plan C widget self-hold migration<br/>seven widgets + delete apply_theme]
    B[Plan B scrollbar injection<br/>scrollbars.py + mounting points]
    B --> D[Plan D architecture guards]
    C --> D
    A --> E[Plan E wrap-up<br/>gates + baseline + doc backfill]
    B --> E
    C --> E
    D --> E
```

- Plans A and B have **no dependencies and can run in parallel**;
- Plan C depends on A (widgets subscribe to the broadcast); Plan D depends on B+C (guards pin down
  the remediation results);
- Plan E wraps up (gates, baseline, doc backfill).

## 6. Post-Refactor Dependency Surface (T2 Remediated State)

| Mechanism | Layer | Consumed by | Direction |
|---|---|---|---|
| `theme.py` subscription broadcast (`subscribe`/`_notify`) | Inside the L2 `editor_view` package | L2 widgets (subscribers), L3 `Editor.set_theme`, L4 `watch_theme` | All consume L2 downward |
| `apply_slim_scrollbars()` | L2 `scrollbars.py`, depends only on textual | L2 widgets self-call in `on_mount` | Same-layer self-ownership |
| Seven widgets' `_apply_theme` self-ownership | Individual L2 widgets | Themselves | Widget behavior stays within the widget |
| `Editor` (L3) | Only `set_theme` calling `theme.set_theme()` + constructing `SidebarHead` | — | L3→L2 assembly; direct-touch surface at zero (pinned by Plan D guards) |
| `YateApp.watch_theme` (L4) | Reads `theme.active()` to refresh its own screens | — | L4→L2 downward |

Boundary notes:

1. **`theme.py` keeps its L2 placement**: global theme state, with L2/L3/L4 consumption all downward —
   legal; not moved to L0 (touching it is a separate relocation round; the existing location does not expand).
2. **The L0 terminal has zero participation**: the original `apply_theme` never colored the terminal,
   and this round adds no L0→L2 dependency; if the terminal needs theme colors in the future, it goes
   through constructor-injected `Callable` per the rules (the N30 pattern precedent), not subscriptions.
3. **The broadcast is a synchronous callback list**, not an EventBus (rule 四 forbids global buses):
   `_notify` dispatches one-by-one on the same thread with exception isolation, conforming to the
   「1:N low-frequency broadcast → callback list」 whitelisted mechanism.

## 7. Risks and Mitigations

| Risk | Mitigation | Rollback |
|---|---|---|
| Lazy-creation timing: accessing the scrollbar property too early/late in `on_mount` | F1 proves the property is safe to access at any time (auto-creates + registers) | Plan B committed independently, individually revertable |
| Dynamically created split-pane views missing the broadcast | `on_mount` first manually `_apply_theme()` (F5 precedent) | Widget-level fallback to one L3 call line |
| No app context at broadcast time (`theme.set_theme` during cli startup) | The subscription list is empty then; dispatch is a no-op | — |
| Visual drift | Plan E runs `smoke_test compare` to record drift, attributing each entry | Revert per widget |
| One subscriber's exception breaking the broadcast | `_notify` isolates each with try/except + `log.warning` | — |

## 8. Smoke Checklist

- Startup / explorer icons and track / `:theme <name>` round-trip switching / prompt_bar submission
  flow / `:help` (the MarkdownDocScreen scrollbar injection path) — covered by the
  `view` / `explorer` / `integration` scenario groups of `tools.smoke_test` (84/84 scenarios).
- Theme broadcast special check: a one-off pilot probe asserted that six style spots update with
  `:theme latte` switching and restore on switching back to mocha
  (Plan C §C.5; the temporary script was deleted, with the conclusion recorded in §C.5).

## 9. Related Documents

| Document | Relationship |
|---|---|
| [`.trae/rules/architecture-boundaries.md`](../../rules/architecture-boundaries.md) | Hard boundary rules (R1–R12); no rule changes this round, only 2 new guard cases |
| [`.trae/rules/plan-before-execute.md`](../../rules/plan-before-execute.md) | Codification of this round's process lesson: plan before execute for complex tasks |
| [`../theme-ownership-plan.md`](../theme-ownership-plan.md) | Prior single-file plan (superseded by this directory, kept as a pointer) |
| [`../../review/2026-09-27-ui-refine.md`](../../reviews/2026-09-27-ui-refine.md) | Discovery source for T1/T2; §四 backfilled with the remediation results |

## 10. Audit Record (2026-09-27)

Item-by-item inventory against the §3 goals + each Plan's §5 acceptance (originally the single-file
plan's §九, migrated into this section):

| # | Baseline Item | Plan Coverage | Execution Status | Verdict |
|---|---|---|---|---|
| 1 | Plan A's four subscription unit tests | A | 4 passed | No omissions |
| 2 | Plan B instance injection + class default untouched (F1/F2 evidence) | B | pilot assertions passed | No omissions |
| 3 | Plan C's two call-site deletions (F4: startup / set_theme) | C | `apply_theme` deleted entirely, pinned by guards | No omissions |
| 4 | Plan C's `update_sidebar_head` disposition | C | User decision upgraded to full deletion (original design 「shrink to pure text updates」), synced | No omissions (decision overrides) |
| 5 | Plan D's two architecture guards | D | All 20 cases pass | No omissions |
| 6 | **Risk table's 「compare records visual drift」** | E | **Missed at execution** (only `run` was executed) → re-run afterwards: found 2 baseline drifts (`set_options_matrix` gained a readonly check item, `stress_key_fuzz` sequence permutation), each reproduced on the pre-refactor branch `enh/ui-refine` → **attributed to master merge inheritance, not introduced by this refactoring**; after re-shooting those 2 baselines, compare exit 0 (882/882) | **Closed** (Plan E §E.4) |
| 7 | `watch_theme` no-op before mounting + `on_mount` re-refresh | C | Implemented and covered by the probe | No omissions |
| 8 | Two implementation refinements (`@override`, `setattr`) | B/C | Recorded in the corresponding Plans' acceptance sections | No omissions |
| 9 | Risk table's 「dynamically created split-pane views missing the broadcast」 | C | `on_mount` self-fetches the theme as a fallback first (F5 precedent); the probe covers the dynamic view path | No omissions |
| 10 | L0 terminal does not participate in theming (§6 boundary point 2) | — | Zero participation maintained; future needs go through constructor-injected Callable | Extrapolated as planned |
| 11 | Second review leftover ①: TerminalPanel does not follow theme switches (pre-existing; the old apply_theme did not cover it either) | F | Trio completed; the 5-case new test includes two TerminalPanel cases | Closed (Plan F) |
| 12 | Second review leftover ②: PromptBar's active-prefix color/message color lingers across theme switches (pre-existing transient state) | F | `prefix_spec` single-source default + `_render_message` re-rendering, owner semantics pinned | Closed (Plan F) |
| 13 | PR #29 AI review blocker: `_render_message` interpolates unescaped message text into markup (same pre-existing flaw) | F follow-up | Wrap interpolations with `rich.markup.escape()` + regression case | Closed (review follow-up) |
| 14 | PR #29 AI review improvement: `subscribe` does not deduplicate, leaving stale entries on repeated subscriptions | A follow-up | Equality folding before append + regression case | Closed (review follow-up) |
| 15 | PR #29 AI review performance item: `ExplorerTree._apply_theme` full `refresh_tree()` | — | The review self-assessed the current frequency as acceptable; registered as pending | ⏸ Pending (known optimization point) |

**Verdict: no omissions apart from item 6 (a missed compare gate, since remediated and attributed);
all acceptances passed with measured results.**
Disposition of the PR #29 AI review (1 blocker + 2 improvements) is detailed in
[review_ui_refine_20260927.md §七](../../reviews/2026-09-27-ui-refine.md).

## 11. Commit Record

| Commit | Content |
|---|---|
| `046fcff` | Plans A/B/C: refactor product code (broadcast infra + injection + self-hold migration + delete apply_theme) |
| `1b49208` | Plan D: 2 architecture guards |
| `47567db` | Plan E: review doc backfilled with 「remediated」 |
| `766b266` | Plan E: sub-plan split + re-shot 2 inherited-drift baselines |
| `fec98ed` | Plan E: plan directory reorganized per app-layering-plans spec (README + Plans A–E as separate volumes) |
| (review fix) | Plan B §B.6: add `super().on_mount()` to `ExplorerTree.on_mount` / `EditorView.on_mount` (the former introduced this round, the latter pre-existing), fixing `ScrollView._refresh_scrollbars` shadowing; incidentally cleaned duplicate `asyncio` imports in `test_scrollbars.py` |
| (Plan F) | Plan F: TerminalPanel subscription trio + PromptBar `prefix_spec`/`_render_message` dynamic-color re-rendering; `test_theme_subscribe.py` expanded to 5 cases (9 passed); pyright 0 diagnostics, pytest all green, smoke run 882/882 + compare 932/932 zero drift |
| (PR review follow-up) | PR #29 AI review: blocker markup escaping (`escape()`) + improvement subscribe deduplication; 2 new regression cases; registered in the review doc's §七 |
