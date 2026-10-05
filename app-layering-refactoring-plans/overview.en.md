# Layered Refactoring Plan: Shell / Orchestration / Components / Session


> **Implementation status**: ✅ Implemented — 2026-10-05 full cross-check: document descriptions are consistent with code artifacts.

> Plan G pane-model sinking landed on 2026-09-23; see §5 index and §10 audit record.

> Goal: clear project structure, clear layering, good extensibility and maintainability; the nature of changes is mainly **code moving + deletion**,

> not rewriting algorithms; **use a function where a function suffices, don't build a class**.

> This directory is the **sole plan source** for this refactoring; the hard boundaries on the code side are also solidified in

> [`.trae/rules/architecture-boundaries.md`](../../rules/architecture-boundaries.md),

> guarded by `tests/test_architecture.py`.

> See §10 for the item-by-item audit results and dispositions of 2026-09-23.


---


## 1. Fact Baseline (measured 2026-09-22 / re-checked 2026-09-23 / reconciled 2026-09-28)


> **Line-count convention: non-blank lines.** `wc -l` or an editor's total-line display over-counts blank lines

> (measured example 2026-09-28: `app.py` total 329 / non-blank 285; `editor.py` total 1601 / non-blank 1442).


| Metric | Value |
|---|---|
| `yate/app.py` | **285 lines** (2005 lines before refactoring; 2026-09-28 reconciliation correction: the shell later added driver selection / devtools bridge / screensaver idle polling, line count rose again) |
| `yate/editor.py` | 1442 lines (`Editor`: the only permitted orchestration class) |
| `yate/session.py` | 297 lines (`EditorSession` + pane tree model, no UI) |
| `yate/registries.py` / `actions.py` / `commands.py` | 66 / 131 / 242 lines |
| `yate/completion.py` / `prompt_completion.py` | 322 / 133 lines |
| Deleted | `yate/app_features/` (6 files / 1070 lines), 1875 lines of business code inside `app.py` (historical values), `yate/editor_view/pane_types.py` (155 lines, sunk to `session.py` under Plan G) |
| `AppProtocol` / `yate.interfaces` | Defined in **0 places** (the literal survives only in the banned-name guard of `tests/test_architecture.py`) |
| New modules | `session.py`, `registries.py`, `editor.py`, `actions.py`, `commands.py`, `completion.py`, `prompt_completion.py`, `editor_view/chrome.py`, `keymaps/registry.py` |
| Gate status | `python -m pyright yate/ tests/ tools/` → **0 errors, 0 warnings, 0 informations**; `pytest tests/` **all green**; `tools.smoke_test run --fail-only` → **89/89 scenarios, 932/932 checks** (**measured on 2026-09-28 reconciliation**: exit 0, 94.59s; at Plan G closure on 2026-09-23 it was 86/86 scenarios, 889/889 checks; §1.1 holds the old values from the Plan E point, scenario/check counts grew later as new scenarios were added) |


### 1.1 Migration and Gate Closure (measured 2026-09-23)


| Scope | Result |
|---|---|
| E1 `tests/test_app_textual.py` | ✅ **137 passed** (≈250 old attribute paths all migrated; 2026-09-28 reconciliation: **156**) |
| E2 `test_explorer.py` / `test_changelog_view.py` / `test_diagnostics.py` | ✅ **26 passed** (collection-phase interruption eliminated; 2026-09-28 reconciliation: **45**) |
| E3 `test_cli` / `test_config` / `test_panes` / `test_editor_core` / `test_extensions` / `test_highlight` | ✅ **175 passed** (2026-09-28 reconciliation: **286**) |
| E4 `tools/smoke_test/scenarios/` (8 unmigrated scenarios) | ✅ full `run --fail-only` → **62/62 scenarios, 651/651 checks** |
| Full gate | ✅ `pytest tests/ -q` exit 0 · `pyright yate/ tests/ tools/` 0 diagnostics · `yate --diag` / `--version` normal |
| Migration record | File-by-file approach in [Plan E](app-layering-refactoring-tests-tools-plan-e.md) §E.5 / §E.6.4; attribute mapping in §E.1 |


> **2026-09-30 reconciliation re-check** (this directory's docs vs. code): `pytest tests/` collected **1460** cases, exit 0 all green;

> `pytest tests/test_architecture.py` → **22 passed** (13 at Plan G closure, then R12 / R13 / lazy log formatting /

> capability injection guards were added successively); `pyright yate/ tests/ tools/` → 0 diagnostics; `tools.smoke_test run --fail-only` →

> 89/89 scenarios, 932/932 checks. The E1–E3 figures in the table above are the 2026-09-23 closure-point values, with 2026-09-28 measured values in parentheses.


### 1.2 Re-check Commands


```powershell

# line count (non-blank-line convention)

python -c "import pathlib; [print(n, 'total=', len(t), 'nonblank=', sum(1 for l in t if l.strip())) for n,t in ((n,(pathlib.Path('yate')/n).read_text(encoding='utf-8').splitlines()) for n in ['app.py','editor.py','session.py','registries.py','actions.py','commands.py','completion.py','prompt_completion.py'])]"

# gate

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


**One-sentence responsibility split**


| Layer | Does | Does not do |
|---|---|---|
| `YateApp` (shell) | Calls `Editor`; owns the Textual lifecycle, theme bridge, CSS (2026-09-28 reconciliation: externalized as packaged resource `yate/resources/app.tcss`, `app.py:118` `CSS = _load_app_css()`), builtin-table loading; the later-added driver selection (`get_driver_class`), devtools log bridge (R12) and screensaver idle polling also belong to the shell | Implements no business operations (screensaver only "polls + triggers an action"; the visuals belong to `editor_view/screensaver.py`, sprites to `editor_sprites/*`) |
| `Editor` (orchestration) | Composes model/services/components, implements "operations" (open, save, panes, key dispatch, prompt, theme, shell, LSP, overlays, extensions) | Does no rendering, no text-editing algorithm, no completion-candidate algorithm |
| Table / flow modules | Registers "builtin capabilities" into the registry; moves independently-segmentable flows out of `Editor` | Are not imported back by `editor.py` (prevents cycles) |
| Widget (component) | Self-contains its own behavior and rendering; constructor injects concrete collaborators or callbacks | Does not import `yate.editor` / `yate.app` |
| `EditorSession` | Document collection, tabs, search state, close notifications | Touches no UI, touches no LSP |
| Pane model (same `session.py`, L1) | Pane tree / per-document viewport state (`Leaf` / `Split` / `ViewState` + tree pure functions), imported directly by L2/L3 | Touches no UI; window layout is still owned by L2 `PaneManager`, assembled by L3 `Editor` |
| Leaf | Pure logic | Imports no upper layer |


`yate/editor_view/` module list: `chrome.py` (TabBar / Breadcrumbs / SidebarHead / `sidebar_head_text()`), `commandline.py` (PromptBar / CommandInput),

`explorer.py` (ExplorerTree), `completion.py` (CompletionPopup), `editor.py` (EditorView + the only retained

`PaneRegistry` Protocol), `panes.py` (PaneManager / PaneHost),

`statusbar.py` (StatusBar + `mode_chip()`), `terminal.py` (TerminalView / TerminalPanel),

`modals.py` (Help and output overlays), `palette.py` (file/command palette), `manual.py` (manual screen),

`screensaver.py` (ScreensaverScreen, screensaver visuals), `scrollbars.py` (`apply_slim_scrollbars()` injected per widget),

`theme.py` (theme and cell-width utilities), `icons.py`.

(2026-09-28 reconciliation correction: the previously listed `keys.py` no longer exists — its key-name conversion capability moved to L0 `yate/keyproto/legacy.py`,

`textual_key_to_raw` is re-exported by `app.py`.)


---


## 3. Unified Naming (hard)


| Category | Naming | Example |
|---|---|---|
| Session model | `<Noun>Session` / UI-free model | `EditorSession`, `KeymapSet` |
| Orchestration layer | `Editor` (unique) | `Editor` |
| Shell | `YateApp` (unique) | `YateApp` |
| Component | shape suffix: `*View` `*Panel` `*Bar` `*Tree` `*Screen` `*Popup` | `EditorView`, `TerminalPanel`, `PromptBar`, `ExplorerTree`, `HelpScreen`, `CompletionPopup` |
| Table module | verb function | `populate()`, `register_commands()`, `load_startup_extensions()` |
| Flow / pure-function module | noun flow or verb-object function | `CompletionController`, `prompt_completions()`, `format_report()`, `mode_chip()` |
| Callback record | concrete `*Ui` record (not a protocol) | `KeyUi` |
| Operation prefix | `open_` `close_` `save_` `refresh_` `apply_` `toggle_` `focus_` `show_` `push_` | `open_path()`, `refresh_ui()` |
| **Banned suffix** | `*Feature`, `*Host`, `*Ops`, `*Delegate`, `*Protocol`; `*Manager` only legacy, `*Controller` only flow | `app_features/` deleted in whole |
| **Naming whitelist** (not flagged by architecture test) | `PaneHost` (Textual container widget), `PaneManager` / `LspManager` (legacy), `CompletionController` (flow class) | See §4 "frozen list" and `tests/test_architecture.py` |


---


## 4. Dependency Rules (hard, guarded by architecture test)


- **R1** Nothing under `yate/` except `cli.py` may import `yate.app`.

- **R2** No new `Protocol` may be added; only 4 **legacy frozen** protocol classes are retained (see "frozen list" below).

- **R3** `editor_view/*` may not import `yate.editor` / `yate.app` (components only return callbacks/concrete objects upward).

- **R4** `keymaps/*`, `services/*`, `session.py`, `registries.py` may not import `editor_view`.

  (2026-09-28 reconciliation correction: the guard surface has expanded — `keyproto/*`, `editor_sprites/*`, `config.py` also must not

  import `editor_view`; see `tests/test_architecture.py:88` `UI_FREE_PACKAGES` /

  `UI_FREE_FILES` and rule R4.)

- **R5** `actions.py` / `commands.py` may import `yate.editor`; the **reverse is forbidden** (`editor.py` must not import them, or it cycles).

- **R6** Do not use `TYPE_CHECKING`.

- **R7** Builtin tables are loaded by the **shell**: `YateApp.__init__` calls `populate(editor.actions, editor)` and

  `register_commands(editor.commands, editor)`.

- **R8** (new, effective from Plan E) cross-layer shared state uses only **concrete objects**: `EditorSession`, `KeymapSet`,

  `ActionRegistry`, `CommandRegistry` — no narrow protocol is built per consumer.

- **R9** Component ids belong to the orchestration layer: `Editor` passes ids when constructing widgets (`#sidebar` `#sidebar-head` `#explorer`

  `#editor-col` `#tabbar` `#breadcrumbs` `#terminal-dock` `#statusbar`), and adds container ids in `compose()`

  (`#body` `#bottom-dock` `#bottom`). Of these `#statusbar` is only a widget id (CSS uses the class selector

  `StatusBar`); the other ids are referenced directly by the shell stylesheet — **2026-09-28 reconciliation correction**: this CSS is no longer

  inline in `app.py`, but packaged as `yate/resources/app.tcss` (`app.py:118` `CSS = _load_app_css()`, with the file-header

  comment stating "selector ids are frozen by R9"); changing an id must also update that `.tcss` file.

- **R10** One keypress dispatches only once: `EditorView.on_key` calls `stop()` / `prevent_default()` after handling; unconsumed keys do not bubble.

- **R11** (new, landed in Plan E) `completion.py` / `prompt_completion.py` as L3 flow modules **may** import

  `editor_view` (legacy coupling, frozen); but they are forbidden to import upward `yate.editor` / `yate.app`, and any new `editor_view`

  import must be registered in the whitelist of `tests/test_architecture.py`.

- **R12 / R13** (added after this directory was written, 2026-09-28 reconciliation note): R12 requires all logging to go through the `tracing` singleton,

  forbidding direct connection to the Textual devtools channel (`self.log` / `self.app.log`); UI-free leaf layers must not introduce

  `textual.app` for logging, with devtools visibility provided by the L4 `YateApp` `TextualHandler` bridge; R13 requires "components self-contain theme and

  scrollbar injection": L3 `Editor` must not directly mutate widget styles nor patch `ScrollBar.renderer` at class level; injection goes uniformly through

  `editor_view.scrollbars.apply_slim_scrollbars(widget)`. Both are guarded in `tests/test_architecture.py`;

  the authoritative definition is in [`.trae/rules/architecture-boundaries.md`](../../rules/architecture-boundaries.md).

- **Semantic capability injection** (issue IKJB0Q, landed 2026-09-30): L3 flow modules no longer hold an App handle —

  **verbs** are injected as bound methods (`spawn=app.run_worker`, `push_screen=app.push_screen`,

  `push_overlay=OverlayFlows.push`), **state queries** are injected as Editor-semantic `Callable`s

  (`has_modal_screen` / `explorer_focused` / `current_screen`); `editor.py` is the L3's only

  `App[None]` holder and capability dispatch point, and `YateApp` subscripts are uniformly precise `App[None]`. Guards:

  `test_app_annotations_are_precise` / `test_flow_modules_hold_no_app_handle` (two AST cases),

  interaction table in rules §四 "L3 needs shell capabilities" row.


### Frozen List (legacy, no additions)


| Category | Whitelist | Note |
|---|---|---|
| Protocol classes | `editor_view/editor.py::PaneRegistry`, `editor_syntax/engine.py::SyntaxBackend`, `editor_syntax/ts_backend/backend.py::_TsPoint` / `_TsNode` | The first is the only new one this round (cycle-breaker); the latter three predate this refactoring (inside leaf packages: syntax backend + private structured types of the optional dependency py-tree-sitter) |
| Banned naming | Only `PaneHost` (Textual container widget in `editor_view/panes.py`), `PaneManager` / `LspManager` (legacy), `CompletionController` (flow class) | All other `*Feature` / `*Host` / `*Ops` / `*Delegate` are forbidden |
| UI coupling | `completion.py` / `prompt_completion.py` → `editor_view` | See R11; new imports must be registered |


### Guard Coverage (measured 2026-09-23 / re-checked 2026-09-30)


`tests/test_architecture.py`'s **22 cases** (measured 2026-09-30; 13 at Plan G closure) actually cover:

**R1 / R2 / R3 / R4 / R5 / R6 / R7 / R11 / R12 / R13 + pane-model ownership + naming guard**

(`*Feature` / `*Host` / `*Ops` / `*Delegate` / `AppProtocol`), lazy `%` log formatting, T1 / T2 governance items and

semantic capability injection (`App[Any]` / `App[object]` subscript banned + flow-module `self.app` banned),

plus the `app_features/` **directory** and `yate/interfaces.py` having disappeared. Of these, "pane-model ownership" is guarded by `test_pane_model_lives_in_l1_session`:

the pane tree model (`Leaf` / `Split` / `ViewState` + tree operations like `find_leaf`) belongs to L1 `yate/session.py`,

`editor_view/` only imports and no longer re-exports it (`editor_view/pane_types.py` deleted). R7 is guarded by `test_shell_loads_the_builtin_tables`:

asserts `app.py` contains `populate(self.editor.actions, self.editor)` /

`register_commands(self.editor.commands, self.editor)`, and that `actions.py` / `commands.py` are imported only by `app.py`.


> **R8 / R9 / R10 still have no automated guard** (R8 is only indirectly covered by R2's protocol guard): relies on code review and

> the smoke-test checklist of [Plan F](app-layering-refactoring-gate-docs-plan-f.md).


---


## 5. Plan Index (execute in order, run the gate at the end of each Plan)


| # | Document | Content | Status |
|---|---|---|---|
| A | [app-layering-refactoring-leaf-models-plan-a.md](app-layering-refactoring-leaf-models-plan-a.md) | Leaf models: `session.py`, `registries.py`, `keymaps/registry.py`, `KeyUi` | ✅ |
| B | [app-layering-refactoring-widget-selfhold-plan-b.md](app-layering-refactoring-widget-selfhold-plan-b.md) | Component self-containment: `chrome.py`, `commandline.py`, `explorer.py`, `terminal.py`, `panes.py`, `statusbar.py`, `modals.py`, `palette.py`, `editor.py` | ✅ |
| C | [app-layering-refactoring-functional-tables-plan-c.md](app-layering-refactoring-functional-tables-plan-c.md) | Functional tables and flows: `prompt_completion.py`, `completion.py`, `actions.py`, `commands.py`, `services/extensions.py`, `editor.py` | ✅ |
| D | [app-layering-refactoring-shell-wiring-plan-d.md](app-layering-refactoring-shell-wiring-plan-d.md) | **Shell slimming and wiring**: break cycles, slim `app.py` to 152 lines, delete `app_features/`, cli goes through `app.editor` | ✅ |
| E | [app-layering-refactoring-tests-tools-plan-e.md](app-layering-refactoring-tests-tools-plan-e.md) | **Test and smoke-script migration**: `app.X` → `app.editor.*`; architecture guard rule updates (§E.5 landing record, §E.6 migration list and measurements) | ✅ |
| F | [app-layering-refactoring-gate-docs-plan-f.md](app-layering-refactoring-gate-docs-plan-f.md) | **Gate and docs**: pyright / pytest / `--diag` / smoke checklist, extension and user docs, CHANGELOG, `architecture-boundaries.md` | ✅ |
| G | [app-layering-refactoring-pane-model-to-session-plan-g.md](app-layering-refactoring-pane-model-to-session-plan-g.md) | **Pane-model sinking**: delete `editor_view/pane_types.py`, merge the model into `session.py` (L1); clear `panes.py`'s deprecated re-exports | ✅ |


---


## 6. Gate (run after each Plan)


```

python -m pyright yate/ tests/ tools/      # 0 diagnostics

python -m pytest tests/ -q                 # all green (currently blocked by Plan E, see §1.1)

python -m yate --diag                      # report normal

python -m yate --version                   # normal

```


---


## 7. Risks and Mitigations


| Risk | Mitigation |
|---|---|
| `Editor` becomes the new god object | It is the **only** permitted orchestration class; new capabilities should first land in `session` / `registries` / `services` / widget / table module / flow module; only "operations spanning multiple collaborators" go into `Editor`. After Plans E/F, when adding a new session-level flow, first create a standalone module under `yate/` top level (as `completion.py` did), then consider folding back into `Editor` |
| Key event dispatched twice (`EditorView.on_key` and `YateApp.on_key`) | `EditorView.on_key` calls `event.stop()` after handling; unconsumed keys also no longer bubble up to the shell for a second dispatch (Plan D.3-6, R10) |
| CSS layout breaks (missing ids) | `Editor` must pass ids when constructing widgets / composing containers: `#sidebar` `#sidebar-head` `#explorer` `#editor-col` `#tabbar` `#breadcrumbs` `#terminal-dock` `#statusbar` + `#body` `#bottom-dock` `#bottom` (see §4 R9 for details) |
| Large-scale test changes | Mechanical attribute-path replacement + a small amount of semantic rewriting (see Plan E §E.1 mapping table and §E.6 list) |
| Behavioral regression (prompt flow / terminal / panes) | Preserve original call order and message text; verify item by item against the Plan F smoke checklist |
| Docs and code drift apart again | Architecture-boundary changes must update `architecture-boundaries.md` and the corresponding Plan in this directory simultaneously; the gate includes `test_architecture.py`; easily-drifting facts such as line counts should be labelled with their convention and re-check date |


## 8. Smoke Checklist


See [app-layering-refactoring-gate-docs-plan-f.md](app-layering-refactoring-gate-docs-plan-f.md) §F.2 (startup / explorer / terminal / completion / vim / commands / extensions / `--diag`).


## 9. Related Documents


| Document | Relationship |
|---|---|
| [`.trae/rules/architecture-boundaries.md`](../../rules/architecture-boundaries.md) | The **hard boundary rules** of this refactoring (rewritten for the new layering), guarded together with the code |
| [`.trae/documents/split-app-protocol-plan.md`](../split-app-protocol-plan.md) | **Preceding refactoring**: split and remove `AppProtocol`; its artifact `app_features/` was deleted in Plan D of this round; its §3.2 R1–R6 are **old numbering**, do not compare with this directory's R1–R11 |
| [`.trae/reviews/review.md`](../../reviews/README.md) | Code-review issue list (several landed in `app_features/*`, resolved by the directory deletion). (**2026-09-28 reconciliation correction**: the original path `.trae/issues/review.md` moved together with the review docs to `.trae/reviews/`, `.trae/issues/` no longer exists) |


## 10. Audit Record (2026-09-23)


4 sub-agents reviewed this directory's 7 documents item by item against "document assertion vs. code fact", and incidentally scanned `tests/` + `tools/`.

**Conclusion: layering, naming, and dependency rules are consistent with the code** — R1–R6 / R11 hold as measured; Plan A / B's member lists and construction-point

line numbers (`editor.py:106` / `editor.py:119`) have zero omissions, precisely hit. Problems found and fixed:


| # | Location | Problem | Disposition |
|---|---|---|---|
| 1 | This README §1 / Plan C §C.4 / Plan D §D.5-D.6 | Line counts unlabelled for convention, easily misjudged as "stale" (the difference was exactly blank lines) | Labelled as **non-blank lines** and gave the re-check command (§1.2) |
| 2 | This README §4 R9, §7; Plan B §B.5 | id list omitted compose containers `#body` `#bottom-dock` `#bottom`; `#statusbar` is not a CSS selector | Corrected per code and explained |
| 3 | This README §4 guard list | Wrongly stated "guarded by R1/R2/R4/R5/R6/R7/R11" | Corrected to R1/R2/R3/R4/R5/R6/R11 + naming guard, and noted R7/R9/R10 have no automated guard |
| 4 | This README §2 | `keymaps` appeared in both L0 and L1 | L0 limited to `keymaps/base|vim|vsc`; `keymaps/registry.py` belongs to L1 |
| 5 | [Plan E](app-layering-refactoring-tests-tools-plan-e.md) §E.1 | `app.editor.window_pending` was labelled a **method** | Corrected to a **property** (`@property`; adding parentheses raises `TypeError`) |
| 6 | [Plan E](app-layering-refactoring-tests-tools-plan-e.md) §E.2 / §E.3 | Migration rationale and case names stale (`test_terminal.py` needed no migration; cases renamed) | Corrected and added `test_highlight.py`, `*Ops` / `*Delegate` |
| 7 | [Plan E](app-layering-refactoring-tests-tools-plan-e.md) §E.5 | Did not record the real progress of E1–E4 | Changed to measured status + added §E.6 file-by-file pending-migration list |
| 8 | [Plan F](app-layering-refactoring-gate-docs-plan-f.md) §F.3 / §F.2 | Wrong docs current state (extension docs said `ExtensionHost`, not `YateApp`; rules were already R1–R11; `api.keymaps` was still `dict`) | Corrected, merged into §F.5 |
| 9 | `tests/test_architecture.py` docstring; `.trae/rules/architecture-boundaries.md` | Referenced non-existent `app_layering_plan.md`; naming guard misused R7 numbering; `test_collaborators_*` labelled R4 (actually R11); R9 id list same as above | Fixed (§F.5) |
| 10 | `.trae/rules/python-coding-style.md`, `.trae/skills/textual-pilot-smoke/SKILL.md`, `split-app-protocol-plan.md` | Residual "narrow Protocol (Host/Ops)" guidance, dead paths `yate/tracing.py` / `yate/crash.py`, wrong baseline directory, old R numbering | Fixed (§F.5) |
| 11 | `yate/app_features/` residual directory (added same day) | Directory only had `__pycache__`, `import yate.app_features` still **succeeded** (empty namespace package), while the original case only asserted `__init__.py` did not exist | Deleted the residual directory; `test_app_features_package_is_gone` changed to assert the **directory** does not exist; rules §六 synced |
| 12 | `tests/test_architecture.py` (added same day) | R7 (shell loads builtin tables) previously had **no automated guard** | Added `test_shell_loads_the_builtin_tables` (cases 11 → 12); rules §六 and [Plan E](app-layering-refactoring-tests-tools-plan-e.md) §E.3 / §E.5 synced |
| 13 | [Plan G](app-layering-refactoring-pane-model-to-session-plan-g.md) landed (added same day) | Pane model hung in L2 `editor_view/pane_types.py`, conflicting with "state in the right layer / no public type layer" | Deleted `pane_types.py` in whole, sunk model into `yate/session.py` (L1, same module as `EditorSession` but the class itself unchanged); cleared `panes.py`'s deprecated re-exports and `__all__`; added architecture guard case `test_pane_model_lives_in_l1_session` (cases 12 → 13); synced back `.trae/rules/architecture-boundaries.md` §一 / §二 / §三.6 / §六, this README §2 / §4, [Plan B](app-layering-refactoring-widget-selfhold-plan-b.md) §B.2, [split-panes-plan.md](../split-panes-plan.md) implementation-status section; this README §1 line counts backfilled per measurement (`session.py` 161 → 281 lines). Measured landing in [Plan G](app-layering-refactoring-pane-model-to-session-plan-g.md) §G.9 |


> For the migration and gate execution results of Plan E / Plan F (including delivery and re-check data of 5 parallel subtasks), see

> [Plan E](app-layering-refactoring-tests-tools-plan-e.md) §E.5 / §E.6.4 and [Plan F](app-layering-refactoring-gate-docs-plan-f.md) §F.6.


## 11. Subsequent Decision Record: config-layer Decoupling (N30, 2026-09-26)


Code-review item N30 (see [P2 ledger](../code-review-fix-plans/code-review-fix-nice-to-have-plan-c.md)) found that

`yate/config.py` (L0) lazily imports L2 `editor_view.theme` inside `load_config` —

the only L0→L2 edge in the whole repo, and the in-function lazy form makes it invisible to the architecture test.


**Decision: inject callbacks, do not sink the theme registry** (alternatives considered and rejected evidence in

[theme-layer-refactor-plans README §2](../theme-layer-refactor-plans/overview.md#2-方案比选与决策)):

`load_config` gains keyword-only `register_theme` / `load_theme_paths` callback parameters,

injected by L4 `cli.py` with the same-named functions from `editor_view.theme`; default `None` means a headless

UI-free loader (`register_theme` with no name raises NameError, `theme_dirs` only extracts, does not load).

The sinking option was rejected: `validate_theme`'s color validation couples `textual.color`, and re-implementing it in the leaf layer would

replay N14's Textual version drift; moving the validation timing later would degrade rc-load-time diagnostics.


**Landing**: `UI_FREE_FILES` expanded to absorb `config.py` (guard + negative verification);

architecture rules R4 / §四 interaction table / §六 synced. Behavior byte-for-byte unchanged, 2 new headless contract cases added.

Implementation record: [theme-layer-refactor-plans](../theme-layer-refactor-plans/overview.md).
