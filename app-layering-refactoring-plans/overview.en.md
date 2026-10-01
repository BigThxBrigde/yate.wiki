# Layered Refactoring Plan: Shell / Orchestration / Components / Session



> Status: **Plans A–G all complete** (Plans A–F landed 2026-09-22 · audit and migration wrapped up 2026-09-23;

> Plan G pane-model push-down landed 2026-09-23), see §5 index and §10 audit record.

> Goal: clear project structure, clear layer separation, good extensibility and maintainability; changes are mainly **code moves + deletions**,

> no algorithm rewrites; **prefer functions over classes wherever a function suffices**.

> This directory is the **single source of the plan**; the hard boundaries on the code side are also codified in

> [`.trae/rules/architecture-boundaries.md`](../../rules/architecture-boundaries.md),

> and guarded by `tests/test_architecture.py`.

> The item-by-item audit results and dispositions from 2026-09-23 are in §10.



---



## 1. Fact Baseline (measured 2026-09-22 / rechecked 2026-09-23 / verified 2026-09-28)



> **Line-count convention: non-blank lines.** `wc -l` or the editor's displayed total also counts blank lines

> (2026-09-28 measured example: `app.py` total 329 / non-blank 285; `editor.py` total 1601 / non-blank 1442).



| Metric | Value |

|---|---|

| `yate/app.py` | **285 lines** (2005 lines before refactoring; 2026-09-28 verification correction: the shell later gained driver selection / devtools bridging / screensaver idle polling, so the count grew back) |

| `yate/editor.py` | 1442 lines (`Editor`: the only orchestration class allowed to be large) |

| `yate/session.py` | 297 lines (`EditorSession` + pane tree model, no UI) |

| `yate/registries.py` / `actions.py` / `commands.py` | 66 / 131 / 242 lines |

| `yate/completion.py` / `prompt_completion.py` | 322 / 133 lines |

| Deleted | `yate/app_features/` (6 files / 1070 lines), 1875 lines of business code inside `app.py` (both historical values), `yate/editor_view/pane_types.py` (155 lines, pushed down into `session.py` by Plan G) |

| `AppProtocol` / `yate.interfaces` | **0** definitions (the literal survives only in the forbidden-name guard of `tests/test_architecture.py`) |

| New modules | `session.py`, `registries.py`, `editor.py`, `actions.py`, `commands.py`, `completion.py`, `prompt_completion.py`, `editor_view/chrome.py`, `keymaps/registry.py` |

| Gate status | `python -m pyright yate/ tests/ tools/` → **0 errors, 0 warnings, 0 informations**; `pytest tests/` **all green**; `tools.smoke_test run --fail-only` → **89/89 scenarios, 932/932 checks** (**2026-09-28 measured**: exit 0, 94.59s; at Plan G wrap-up on 2026-09-23 it was 86/86 scenarios, 889/889 checks; §1.1 is the old value at Plan E time, scenario/check counts grew afterwards as new scenarios were added) |



### 1.1 Migration and Gate Wrap-up (measured 2026-09-23)



| Scope | Result |

|---|---|

| E1 `tests/test_app_textual.py` | ✅ **137 passed** (≈250 old attribute paths all migrated; 2026-09-28 verification: **156**) |

| E2 `test_explorer.py` / `test_changelog_view.py` / `test_diagnostics.py` | ✅ **26 passed** (collection-time interruption eliminated; 2026-09-28 verification: **45**) |

| E3 `test_cli` / `test_config` / `test_panes` / `test_editor_core` / `test_extensions` / `test_highlight` | ✅ **175 passed** (2026-09-28 verification: **286**) |

| E4 `tools/smoke_test/scenarios/` (8 unmigrated scenarios) | ✅ full `run --fail-only` → **62/62 scenarios, 651/651 checks** |

| Full gate | ✅ `pytest tests/ -q` exit 0 · `pyright yate/ tests/ tools/` 0 diagnostics · `yate --diag` / `--version` normal |

| Migration record | per-file approach in [Plan E](app-layering-refactoring-tests-tools-plan-e.md) §E.5 / §E.6.4; attribute mapping in §E.1 |



> **2026-09-30 verification recheck** (docs in this directory vs. the code): `pytest tests/` collects **1460** cases, exit 0, all green;

> `pytest tests/test_architecture.py` → **22 passed** (13 at Plan G wrap-up; the R12 / R13 / lazy log formatting /

> capability-injection guards were added afterwards); `pyright yate/ tests/ tools/` → 0 diagnostics; `tools.smoke_test run --fail-only` →

> 89/89 scenarios, 932/932 checks. The E1–E3 numbers in the table above are the 2026-09-23 wrap-up values, with the 2026-09-28 measured values in parentheses.



### 1.2 Recheck Commands



```powershell

# Line counts (non-blank convention)

python -c "import pathlib; [print(n, 'total=', len(t), 'nonblank=', sum(1 for l in t if l.strip())) for n,t in ((n,(pathlib.Path('yate')/n).read_text(encoding='utf-8').splitlines()) for n in ['app.py','editor.py','session.py','registries.py','actions.py','commands.py','completion.py','prompt_completion.py'])]"

# Gate

python -m pytest tests -q

python -m pyright yate/ tests/ tools/

python -m tools.smoke_test run --fail-only

```



---



## 2. Target Layering (sole authoritative definition)



```

L4 外壳   yate/app.py            YateApp     Textual 壳：CSS / 主题桥 / 生命周期 / 事件转发 / 装载内置表

L3 调度   yate/editor.py         Editor      会话 + 服务 + 组件的编排层："编辑器操作"的唯一落点

L3 表     yate/actions.py        populate(registry, editor)

          yate/commands.py       register_commands(registry, editor)      内置表（纯函数，无类）

L3 流程   yate/completion.py     CompletionController                     会话级流程（补全）

          yate/prompt_completion.py  prompt_completions(...)              无状态候选生成（允许 import editor_view.theme，R11）

          yate/diagnostics.py    format_report(editor) / print_report(editor)  函数式报告

L2 组件   yate/editor_view/*     TabBar / Breadcrumbs / SidebarHead / PromptBar / ExplorerTree /

                                 TerminalPanel / PaneHost / StatusBar / CompletionPopup /

                                 HelpScreen / OutputScreen / PaletteScreen / MarkdownDocScreen /

                                 ScreensaverScreen / EditorView

L1 会话   yate/session.py        EditorSession + 窗格树模型（Leaf / Split / ViewState / 树操作）

           └ 模块内容             文档 / 标签 / 搜索 + 无 UI 的窗口布局模型（无 UI、无 LSP）

L1 模型   yate/registries.py     ActionRegistry / CommandRegistry（叶子容器）

          yate/keymaps/registry.py  KeymapSet（键映射集合 + 活动项）

L0 叶子   editor_core / editor_lsp / editor_syntax / editor_term / services / config / logs / paths /

          keymaps/base|vim|vsc（`keymaps/registry.py` 属 L1，键映射集合本身无 UI 但被各层共享）

          keyproto / editor_sprites（2026-09-28 核对补入：前者是键弦模型 + Windows 和弦驱动，

          原 `editor_view/keys.py` 已并入 `keyproto/legacy.py`；后者是屏保精灵数据与纯渲染）

```



**One-line responsibility split**



| Layer | What it does | What it does not do |

|---|---|---|

| `YateApp` (shell) | Calls `Editor`; owns the Textual lifecycle, theme bridge, CSS (2026-09-28 verification: now externalized as the packaged resource `yate/resources/app.tcss`, `app.py:118` `CSS = _load_app_css()`), and builtin table loading; the later-added driver selection (`get_driver_class`), devtools log bridging (R12) and screensaver idle polling also belong to the shell | Implements no business operation (the screensaver only "polls + triggers an action"; the screen belongs to `editor_view/screensaver.py`, sprites to `editor_sprites/*`) |

| `Editor` (orchestration) | Composes model / services / components, implements "operations" (open, save, panes, key dispatch, prompt, theme, shell, LSP, overlay, extensions) | No rendering, no text-editing algorithms, no completion candidate algorithms |

| Table / flow modules | Register "builtin capabilities" into the registries; move flows that can stand alone out of `Editor` | Must not be imported back by `editor.py` (cycle prevention) |

| Widget (component) | Owns its own behavior and rendering; constructors take concrete collaborators or callbacks | Must not import `yate.editor` / `yate.app` |

| `EditorSession` | Document collection, tabs, search state, close notification | No UI, no LSP |

| Pane model (same `session.py`, L1) | Pane tree / per-document viewport state (`Leaf` / `Split` / `ViewState` + tree pure functions), imported directly by L2/L3 | No UI; window layout is still held by L2 `PaneManager` and assembled by L3 `Editor` |

| Leaves | Pure logic | No imports from upper layers |



`yate/editor_view/` module inventory: `chrome.py` (TabBar / Breadcrumbs / SidebarHead / `sidebar_head_text()`), `commandline.py` (PromptBar / CommandInput),

`explorer.py` (ExplorerTree), `completion.py` (CompletionPopup), `editor.py` (EditorView + the only retained

`PaneRegistry` Protocol), `panes.py` (PaneManager / PaneHost),

`statusbar.py` (StatusBar + `mode_chip()`), `terminal.py` (TerminalView / TerminalPanel),

`modals.py` (Help and output overlays), `palette.py` (file/command palette), `manual.py` (manual screen),

`screensaver.py` (ScreensaverScreen, the screensaver screen), `scrollbars.py` (`apply_slim_scrollbars()` injected per widget),

`theme.py` (theme and cell-width utilities), `icons.py`.

(2026-09-28 verification correction: the `keys.py` listed earlier no longer exists — its key-name conversion moved to L0 `yate/keyproto/legacy.py`,

and `textual_key_to_raw` is re-exported by `app.py`.)



---



## 3. Unified Naming (hard)



| Category | Naming | Example |

|---|---|---|

| Session model | `<Noun>Session` / UI-free model | `EditorSession`, `KeymapSet` |

| Orchestration layer | `Editor` (only one) | `Editor` |

| Shell | `YateApp` (only one) | `YateApp` |

| Component | form suffix: `*View` `*Panel` `*Bar` `*Tree` `*Screen` `*Popup` | `EditorView`, `TerminalPanel`, `PromptBar`, `ExplorerTree`, `HelpScreen`, `CompletionPopup` |

| Table modules | verb functions | `populate()`, `register_commands()`, `load_startup_extensions()` |

| Flow / pure-function modules | noun flow or verb-object function | `CompletionController`, `prompt_completions()`, `format_report()`, `mode_chip()` |

| Callback record | `*Ui` concrete record (not a protocol) | `KeyUi` |

| Operation prefix | `open_` `close_` `save_` `refresh_` `apply_` `toggle_` `focus_` `show_` `push_` | `open_path()`, `refresh_ui()` |

| **Forbidden suffixes** | `*Feature`, `*Host`, `*Ops`, `*Delegate`, `*Protocol`; `*Manager` legacy-only, `*Controller` flow-only | `app_features/` was deleted entirely |

| **Naming allowlist** (not treated as a violation by the architecture tests) | `PaneHost` (Textual container widget), `PaneManager` / `LspManager` (legacy), `CompletionController` (flow class) | see §4 "Frozen list" and `tests/test_architecture.py` |



---



## 4. Dependency Rules (hard, guarded by architecture tests)



- **R1** Nothing inside `yate/` except `cli.py` may import `yate.app`.

- **R2** No new `Protocol`; only 4 **legacy frozen** protocol classes are kept (see "Frozen list" below).

- **R3** `editor_view/*` must not import `yate.editor` / `yate.app` (components only receive callbacks / concrete objects from above).

- **R4** `keymaps/*`, `services/*`, `session.py`, `registries.py` must not import `editor_view`.

  (2026-09-28 verification correction: the guard scope has been widened — `keyproto/*`, `editor_sprites/*`, `config.py` likewise may not

  import `editor_view`; see `tests/test_architecture.py:88` `UI_FREE_PACKAGES` /

  `UI_FREE_FILES` and rules R4.)

- **R5** `actions.py` / `commands.py` may import `yate.editor`; the **reverse is forbidden** (`editor.py` must not import them, or a cycle forms).

- **R6** Do not use `TYPE_CHECKING`.

- **R7** Builtin tables are **loaded by the shell**: `YateApp.__init__` calls `populate(editor.actions, editor)` and

  `register_commands(editor.commands, editor)`.

- **R8** (new, effective from Plan E) Cross-layer shared state uses only **concrete objects**: `EditorSession`, `KeymapSet`,

  `ActionRegistry`, `CommandRegistry` — no more narrow protocol per consumer.

- **R9** Component ids belong to the orchestration layer: `Editor` sets ids when constructing widgets (`#sidebar` `#sidebar-head` `#explorer`

  `#editor-col` `#tabbar` `#breadcrumbs` `#terminal-dock` `#statusbar`), and sets container ids in `compose()`

  (`#body` `#bottom-dock` `#bottom`). Of these, `#statusbar` is only a widget id (CSS uses the class selector

  `StatusBar`); the rest are referenced directly by the shell stylesheet — **2026-09-28 verification correction**: that CSS is no longer

  inline in `app.py` but is the packaged resource `yate/resources/app.tcss` (`app.py:118` `CSS = _load_app_css()`; the file header

  comment declares "selector ids are frozen by R9"), so changing an id requires changing that `.tcss` file too.

- **R10** One key press dispatches once: after `EditorView.on_key` handles it, call `stop()` / `prevent_default()`; unconsumed keys no longer bubble.

- **R11** (new, landed with Plan E) `completion.py` / `prompt_completion.py` as L3 flow modules are **allowed** to import

  `editor_view` (legacy coupling, frozen); but they must not import upward `yate.editor` / `yate.app`, and any new `editor_view`

  import must be registered in the allowlist in `tests/test_architecture.py`.

- **R12 / R13** (added after this directory was written, annotated during the 2026-09-28 verification): R12 requires all repo logging to go through

  the `tracing` singleton and forbids connecting directly to the Textual devtools channel (`self.log` / `self.app.log`); UI-free leaf layers

  must not import `textual.app` for logging; devtools visibility is provided by the L4 `YateApp` `TextualHandler` bridge. R13 requires

  "components own their theme and scrollbar injection": L3 `Editor` must not directly modify widget styles, must not class-level patch

  `ScrollBar.renderer`; injection goes uniformly through `editor_view.scrollbars.apply_slim_scrollbars(widget)`. Both have guards landed

  in `tests/test_architecture.py`; authoritative definitions in [`.trae/rules/architecture-boundaries.md`](../../rules/architecture-boundaries.md).

- **Semantic capability injection** (issue IKJB0Q, landed 2026-09-30): L3 flow modules no longer hold an App handle —

  **verbs** are injected as bound methods (`spawn=app.run_worker`, `push_screen=app.push_screen`,

  `push_overlay=OverlayFlows.push`), **state queries** are injected as Editor semantic `Callable`s

  (`has_modal_screen` / `explorer_focused` / `current_screen`); `editor.py` is the sole L3

  holder of `App[None]` and the capability dispatch point, and `YateApp` subscripts must always be exactly `App[None]`. Guards:

  `test_app_annotations_are_precise` / `test_flow_modules_hold_no_app_handle` (two AST cases),

  interaction table in rules §四「L3 needs shell capabilities」 row.



### Frozen List (legacy, no additions)



| Category | Allowlist | Notes |

|---|---|---|

| Protocol classes | `editor_view/editor.py::PaneRegistry`, `editor_syntax/engine.py::SyntaxBackend`, `editor_syntax/ts_backend/backend.py::_TsPoint` / `_TsNode` | the former is the only addition this round (cycle breaker); the latter three predate this refactoring (inside leaf packages: syntax backend + private structural types for the optional py-tree-sitter dependency) |

| Forbidden naming | only `PaneHost` (Textual container widget in `editor_view/panes.py`), `PaneManager` / `LspManager` (legacy), `CompletionController` (flow class) | all other `*Feature` / `*Host` / `*Ops` / `*Delegate` are forbidden |

| UI coupling | `completion.py` / `prompt_completion.py` → `editor_view` | see R11; new imports must be registered |



### Guard Coverage (measured 2026-09-23 / rechecked 2026-09-30)



The **22 cases** in `tests/test_architecture.py` (measured 2026-09-30; 13 at Plan G wrap-up) actually cover:

**R1 / R2 / R3 / R4 / R5 / R6 / R7 / R11 / R12 / R13 + pane model ownership + naming guards**

(`*Feature` / `*Host` / `*Ops` / `*Delegate` / `AppProtocol`), lazy `%` log formatting, T1 / T2 governance items and

semantic capability injection (`App[Any]` / `App[object]` subscripts banned + `self.app` banned in flow modules),

as well as the `app_features/` **directory** and `yate/interfaces.py` being gone. Of these, "pane model ownership" is guarded by `test_pane_model_lives_in_l1_session`:

the pane tree model (`Leaf` / `Split` / `ViewState` + tree operations such as `find_leaf`) belongs to L1 `yate/session.py`,

and `editor_view/` only imports it and no longer re-exports it (`editor_view/pane_types.py` deleted). R7 is guarded by `test_shell_loads_the_builtin_tables`:

it asserts that `app.py` contains `populate(self.editor.actions, self.editor)` /

`register_commands(self.editor.commands, self.editor)`, and that `actions.py` / `commands.py` are imported only by `app.py`.



> **R8 / R9 / R10 still have no automated guard** (R8 is only covered indirectly by R2's protocol guard): they rely on code review and the

> [Plan F](app-layering-refactoring-gate-docs-plan-f.md) smoke checklist.



---



## 5. Plan Index (execute in order; run the gate after each Plan)



| # | Document | Content | Status |

|---|---|---|---|

| A | [app-layering-refactoring-leaf-models-plan-a.md](app-layering-refactoring-leaf-models-plan-a.md) | Leaf models: `session.py`, `registries.py`, `keymaps/registry.py`, `KeyUi` | ✅ |

| B | [app-layering-refactoring-widget-selfhold-plan-b.md](app-layering-refactoring-widget-selfhold-plan-b.md) | Component self-ownership: `chrome.py`, `commandline.py`, `explorer.py`, `terminal.py`, `panes.py`, `statusbar.py`, `modals.py`, `palette.py`, `editor.py` | ✅ |

| C | [app-layering-refactoring-functional-tables-plan-c.md](app-layering-refactoring-functional-tables-plan-c.md) | Functional tables and flows: `prompt_completion.py`, `completion.py`, `actions.py`, `commands.py`, `services/extensions.py`, `editor.py` | ✅ |

| D | [app-layering-refactoring-shell-wiring-plan-d.md](app-layering-refactoring-shell-wiring-plan-d.md) | **Shell slimming and wiring**: break cycles, slim `app.py` to 152 lines, delete `app_features/`, cli goes through `app.editor` | ✅ |

| E | [app-layering-refactoring-tests-tools-plan-e.md](app-layering-refactoring-tests-tools-plan-e.md) | **Test and smoke script migration**: `app.X` → `app.editor.*`; architecture guard rule updates (§E.5 landing record, §E.6 migration list and measurements) | ✅ |

| F | [app-layering-refactoring-gate-docs-plan-f.md](app-layering-refactoring-gate-docs-plan-f.md) | **Gate and docs**: pyright / pytest / `--diag` / smoke checklist, extension and user docs, CHANGELOG, `architecture-boundaries.md` | ✅ |

| G | [app-layering-refactoring-pane-model-to-session-plan-g.md](app-layering-refactoring-pane-model-to-session-plan-g.md) | **Pane model push-down**: delete `editor_view/pane_types.py`, merge the model into `session.py` (L1); remove deprecated re-exports in `panes.py` | ✅ |



---



## 6. Gate (run after each Plan)



```

python -m pyright yate/ tests/ tools/      # 0 诊断

python -m pytest tests/ -q                 # 全绿（当前被 Plan E 阻塞，见 §1.1）

python -m yate --diag                      # 报告正常

python -m yate --version                   # 正常

```



---



## 7. Risks and Mitigations



| Risk | Mitigation |

|---|---|

| `Editor` becomes the new god object | It is the **only** orchestration class allowed to be large; new capabilities should land first in `session` / `registries` / `services` / widget / table modules / flow modules; only "operations spanning multiple collaborators" go into `Editor`. When adding session-level flows after Plans E/F, first create a standalone module at the `yate/` top level (as `completion.py` did) before considering pushing it back into `Editor` |

| Key event dispatched twice (`EditorView.on_key` and `YateApp.on_key`) | `event.stop()` after `EditorView.on_key` handles it; unconsumed keys also no longer bubble to the shell for a second dispatch (Plan D.3-6, R10) |

| CSS layout breaks (ids lost) | `Editor` must set ids when constructing widgets / composing containers: `#sidebar` `#sidebar-head` `#explorer` `#editor-col` `#tabbar` `#breadcrumbs` `#terminal-dock` `#statusbar` + `#body` `#bottom-dock` `#bottom` (see §4 R9) |

| Large-scale test churn | Mechanical attribute path replacement + a few semantic rewrites (see Plan E §E.1 mapping table and §E.6 list) |

| Behavior regressions (prompt flow / terminal / panes) | Keep the original call order and message wording; verify item by item against the Plan F smoke checklist |

| Docs and code drifting apart again | Architecture boundary changes must update `architecture-boundaries.md` and the corresponding Plan in this directory together; the gate includes `test_architecture.py`; for drift-prone facts such as line counts, state the convention and the recheck date |



## 8. Smoke Checklist



See [app-layering-refactoring-gate-docs-plan-f.md](app-layering-refactoring-gate-docs-plan-f.md) §F.2 (startup / explorer / terminal / completion / vim / commands / extensions / `--diag`).



## 9. Related Documents



| Document | Relationship |

|---|---|

| [`.trae/rules/architecture-boundaries.md`](../../rules/architecture-boundaries.md) | The **hard boundary rules** of this refactoring (rewritten for the new layering), guarded together with the code |

| [`.trae/documents/split-app-protocol-plan.md`](../split-app-protocol-plan.md) | **Preceding refactoring**: split and remove `AppProtocol`; its product `app_features/` was deleted in this round's Plan D; R1–R6 in its §3.2 are **old numbering**, do not compare them with this directory's R1–R11 |

| [`.trae/reviews/review.md`](../../reviews/README.md) | Code review issue list (several items landed in `app_features/*` and were resolved when the directory was deleted). (**2026-09-28 verification correction**: the old path `.trae/issues/review.md` moved with the review docs to `.trae/reviews/`; the `.trae/issues/` directory no longer exists) |



## 10. Audit Record (2026-09-23)



4 sub-agents rechecked the 7 documents in this directory item by item under "document assertions vs. code facts", and also scanned `tests/` + `tools/`.

**Conclusion: layering, naming, and dependency rules are consistent with the code** — R1–R6 / R11 hold when measured, and the Plan A / B member

lists and construction-point line numbers (`editor.py:106` / `editor.py:119`) have zero omissions and hit exactly. Issues found and fixed:



| # | Location | Issue | Disposition |

|---|---|---|---|

| 1 | This README §1 / Plan C §C.4 / Plan D §D.5-D.6 | Line counts stated no convention, easily misjudged as "stale" (the difference is exactly the blank lines) | Annotated as **non-blank lines** and added the recheck command (§1.2) |

| 2 | This README §4 R9, §7; Plan B §B.5 | id list omitted the compose containers `#body` `#bottom-dock` `#bottom`; `#statusbar` is not a CSS selector | Corrected against the code, with explanation |

| 3 | This README §4 guard list | Wrongly stated "guarded by R1/R2/R4/R5/R6/R7/R11" | Corrected to R1/R2/R3/R4/R5/R6/R11 + naming guards, and noted that R7/R9/R10 have no automated guard |

| 4 | This README §2 | `keymaps` appears in both L0 and L1 | L0 limited to `keymaps/base|vim|vsc`; `keymaps/registry.py` belongs to L1 |

| 5 | [Plan E](app-layering-refactoring-tests-tools-plan-e.md) §E.1 | `app.editor.window_pending` was marked as a **method** | Corrected to a **property** (`@property`; adding parentheses raises `TypeError`) |

| 6 | [Plan E](app-layering-refactoring-tests-tools-plan-e.md) §E.2 / §E.3 | Migration rationale and case names stale (`test_terminal.py` never needed migration; the case was renamed) | Corrected, and added `test_highlight.py`, `*Ops` / `*Delegate` |

| 7 | [Plan E](app-layering-refactoring-tests-tools-plan-e.md) §E.5 | Real progress of E1–E4 not recorded | Changed to measured status + new §E.6 per-file pending-migration list |

| 8 | [Plan F](app-layering-refactoring-gate-docs-plan-f.md) §F.3 / §F.2 | Document status recorded wrongly (extension docs say `ExtensionHost`, not `YateApp`; rules are already R1–R11; `api.keymaps` is still `dict`) | Corrected and merged into §F.5 |

| 9 | `tests/test_architecture.py` docstring; `.trae/rules/architecture-boundaries.md` | References a nonexistent `app_layering_plan.md`; naming guard misuses the R7 number; `test_collaborators_*` labeled R4 (actually R11); R9 id list same as above | Fixed (§F.5) |

| 10 | `.trae/rules/python-coding-style.md`, `.trae/skills/textual-pilot-smoke/SKILL.md`, `split-app-protocol-plan.md` | Leftover "narrow Protocol (Host/Ops)" guidance, stale paths for `yate/tracing.py` / `yate/crash.py`, wrong baseline directory, old R numbering | Fixed (§F.5) |

| 11 | `yate/app_features/` leftover directory (added same day) | The directory contains only `__pycache__`, `import yate.app_features` still **succeeds** (empty namespace package), while the original case only asserted that `__init__.py` does not exist | Deleted the leftover directory; `test_app_features_package_is_gone` changed to assert that the **directory** does not exist; rules §六 synced |

| 12 | `tests/test_architecture.py` (added same day) | R7 (shell loads the builtin tables) previously had **no automated guard** | Added `test_shell_loads_the_builtin_tables` (cases 11 → 12); rules §六 and [Plan E](app-layering-refactoring-tests-tools-plan-e.md) §E.3 / §E.5 synced |

| 13 | [Plan G](app-layering-refactoring-pane-model-to-session-plan-g.md) landing (added same day) | Pane model hung at L2 `editor_view/pane_types.py`, conflicting with "state belongs in the right layer / no public type layer" | `pane_types.py` deleted entirely, model pushed down to `yate/session.py` (L1, same module as `EditorSession`, but the class itself unchanged); deprecated re-exports and `__all__` in `panes.py` cleaned up; new architecture guard case `test_pane_model_lives_in_l1_session` (cases 12 → 13); `.trae/rules/architecture-boundaries.md` §一 / §二 / §三.6 / §六, this README §2 / §4, [Plan B](app-layering-refactoring-widget-selfhold-plan-b.md) §B.2, and the implementation-status section of [split-panes-plan.md](../split-panes-plan.md) backfilled in sync; this README §1 line counts backfilled from measurements (`session.py` 161 → 281 lines). Landing measurements in [Plan G](app-layering-refactoring-pane-model-to-session-plan-g.md) §G.9 |



> Plan E / Plan F migration and gate execution results (including delivery and review data for the 5 parallel subtasks) are in

> [Plan E](app-layering-refactoring-tests-tools-plan-e.md) §E.5 / §E.6.4 and [Plan F](app-layering-refactoring-gate-docs-plan-f.md) §F.6.



## 11. Follow-up Decision Record: config Layer Decoupling (N30, 2026-09-26)



Code review item N30 (see [P2 ledger](../code-review-fix-plans/code-review-fix-nice-to-have-plan-c.md)) found that

`yate/config.py` (L0) lazily imports L2 `editor_view.theme` inside `load_config` —

the only L0→L2 edge in the whole repo, and the in-function lazy form makes it invisible to the architecture tests.



**Decision: inject callbacks, do not push down the theme registry** (comparison and rejection evidence in

[theme-layer-refactor-plans README §2](../theme-layer-refactor-plans/overview.md#2-方案比选与决策)):

`load_config` gains keyword-only `register_theme` / `load_theme_paths` callback parameters,

injected by L4 `cli.py` with the same-named functions from `editor_view.theme`; defaulting to `None` gives a headless

UI-free loader (`register_theme` missing name logs a NameError; `theme_dirs` is only extracted, never loaded).

The push-down option was rejected: `validate_theme`'s color validation is coupled to `textual.color`, and re-implementing it

at the leaf layer would repeat N14's Textual version drift; moving validation later would degrade rc-load-time diagnostics.



**Landing**: `UI_FREE_FILES` expanded to take in `config.py` (guard + negative verification);

architecture rules R4 / §四 interaction table / §六 updated in sync. Behavior is byte-for-byte unchanged, with 2 new headless contract cases.

Implementation record: [theme-layer-refactor-plans](../theme-layer-refactor-plans/overview.md).
