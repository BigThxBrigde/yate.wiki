# Layering Refactoring Plan: Shell / Dispatcher / Widgets / Session

> Status: **Plans A–G all complete** (Plans A–F landed 2026-09-22, with audit and migration wrap-up on 2026-09-23;
> Plan G pane-model sink landed on 2026-09-23), see the §5 index and §10 audit record.
> Goal: clear project structure, clear layering, good extensibility and maintainability; the changes are mainly
> **code moves + deletions**, with no algorithm rewrites; **if it can be a function, don't build a class**.
> This directory is the **single source of plans** for this refactoring; the hard boundaries on the code side are
> also codified in [`.trae/rules/architecture-boundaries.md`](../../rules/architecture-boundaries.md),
> guarded by `tests/test_architecture.py`.
> The item-by-item audit results and dispositions of 2026-09-23 are in §10.

---

## 1. Factual Baseline (measured 2026-09-22 / re-checked 2026-09-23 / verified 2026-09-28)

> **Line count convention: non-blank lines**. `wc -l` or editor-displayed totals overcount blank lines
> (2026-09-28 measured example: `app.py` total 329 / non-blank 285; `editor.py` total 1601 / non-blank 1442).

| Metric | Value |
|---|---|
| `yate/app.py` | **285 lines** (2005 lines before refactoring; 2026-09-28 verification correction: the shell has since gained driver selection / devtools bridging / screensaver idle polling, so line count grew back) |
| `yate/editor.py` | 1442 lines (`Editor`: the only permitted orchestration class) |
| `yate/session.py` | 297 lines (`EditorSession` + pane tree model, no UI) |
| `yate/registries.py` / `actions.py` / `commands.py` | 66 / 131 / 242 lines |
| `yate/completion.py` / `prompt_completion.py` | 322 / 133 lines |
| Deleted | `yate/app_features/` (6 files / 1070 lines), 1875 lines of business code inside `app.py` (both historical values), `yate/editor_view/pane_types.py` (155 lines, sunk into `session.py` by Plan G) |
| `AppProtocol` / `yate.interfaces` | **0 definitions** (the literal only survives in the forbidden-name guard of `tests/test_architecture.py`) |
| New modules | `session.py`, `registries.py`, `editor.py`, `actions.py`, `commands.py`, `completion.py`, `prompt_completion.py`, `editor_view/chrome.py`, `keymaps/registry.py` |
| Gate status | `python -m pyright yate/ tests/ tools/` → **0 errors, 0 warnings, 0 informations**; `pytest tests/` **all green**; `tools.smoke_test run --fail-only` → **89/89 scenarios, 932/932 checks** (**2026-09-28 verified measurement**: exit 0, 94.59s; at Plan G wrap-up on 2026-09-23 it was 86/86 scenarios, 889/889 checks; §1.1 holds the old values from Plan E's time, scenario/check counts have grown since with new scenarios) |

### 1.1 Migration and Gate Wrap-up (measured 2026-09-23)

| Scope | Result |
|---|---|
| E1 `tests/test_app_textual.py` | ✅ **137 passed** (≈250 old property paths all migrated; 2026-09-28 verification: **156**) |
| E2 `test_explorer.py` / `test_changelog_view.py` / `test_diagnostics.py` | ✅ **26 passed** (collection-phase interruption eliminated; 2026-09-28 verification: **45**) |
| E3 `test_cli` / `test_config` / `test_panes` / `test_editor_core` / `test_extensions` / `test_highlight` | ✅ **175 passed** (2026-09-28 verification: **286**) |
| E4 `tools/smoke_test/scenarios/` (8 unmigrated scenarios) | ✅ full `run --fail-only` → **62/62 scenarios, 651/651 checks** |
| Full gates | ✅ `pytest tests/ -q` exit 0 · `pyright yate/ tests/ tools/` 0 diagnostics · `yate --diag` / `--version` normal |
| Migration record | Per-file approach in [Plan E](app-layering-refactoring-tests-tools-plan-e.md) §E.5 / §E.6.4; property mapping in §E.1 |

> **2026-09-28 verification re-check** (documents in this directory checked against the code): `pytest tests/`
> collects **1354** cases, exit 0 all green; `pytest tests/test_architecture.py` → **20 passed** (13 at Plan G
> wrap-up; R12 / R13 / log lazy-format and other guards were added since); `pyright yate/ tests/ tools/` → 0
> diagnostics; `tools.smoke_test run --fail-only` → 89/89 scenarios, 932/932 checks. The E1–E3 values in the
> table above are the 2026-09-23 wrap-up point-in-time values; the parenthesized figures are the 2026-09-28
> measured values.

### 1.2 Re-check Commands

```powershell
# Line counts (non-blank-line convention)
python -c "import pathlib; [print(n, 'total=', len(t), 'nonblank=', sum(1 for l in t if l.strip())) for n,t in ((n,(pathlib.Path('yate')/n).read_text(encoding='utf-8').splitlines()) for n in ['app.py','editor.py','session.py','registries.py','actions.py','commands.py','completion.py','prompt_completion.py'])]"
# Gates
python -m pytest tests -q
python -m pyright yate/ tests/ tools/
python -m tools.smoke_test run --fail-only
```

---

## 2. Target Layering (single authoritative definition)

```
L4 Shell    yate/app.py            YateApp     Textual shell: CSS / theme bridge / lifecycle / event forwarding / load builtin tables
L3 Dispatch yate/editor.py         Editor      Orchestration of session + services + widgets: the single landing point for "editor operations"
L3 Tables   yate/actions.py        populate(registry, editor)
            yate/commands.py       register_commands(registry, editor)      Builtin tables (pure functions, no classes)
L3 Flows    yate/completion.py     CompletionController                     Session-level flow (completion)
            yate/prompt_completion.py  prompt_completions(...)              Stateless candidate generation (may import editor_view.theme, R11)
            yate/diagnostics.py    format_report(editor) / print_report(editor)  Functional reports
L2 Widgets  yate/editor_view/*     TabBar / Breadcrumbs / SidebarHead / PromptBar / ExplorerTree /
                                   TerminalPanel / PaneHost / StatusBar / CompletionPopup /
                                   HelpScreen / OutputScreen / PaletteScreen / MarkdownDocScreen /
                                   ScreensaverScreen / EditorView
L1 Session  yate/session.py        EditorSession + pane tree model (Leaf / Split / ViewState / tree ops)
             └ module content      Documents / tabs / search + UI-free window layout model (no UI, no LSP)
L1 Models   yate/registries.py     ActionRegistry / CommandRegistry (leaf containers)
            yate/keymaps/registry.py  KeymapSet (keymap set + active item)
L0 Leaves   editor_core / editor_lsp / editor_syntax / editor_term / services / config / logs / paths /
            keymaps/base|vim|vsc (`keymaps/registry.py` is L1; the keymap sets themselves have no UI but are shared by all layers)
            keyproto / editor_sprites (added in the 2026-09-28 verification: the former is the key-chord model + Windows chord driver,
            the old `editor_view/keys.py` has been merged into `keyproto/legacy.py`; the latter is the screensaver sprite data and pure rendering)
```

**One-sentence responsibility split**

| Layer | Does what | Does not do |
|---|---|---|
| `YateApp` (shell) | Calls `Editor`; holds Textual lifecycle, theme bridge, CSS (2026-09-28 verification: externalized as the packaged resource `yate/resources/app.tcss`, `app.py:118` `CSS = _load_app_css()`), builtin table loading; the later-added driver selection (`get_driver_class`), devtools log bridging (R12) and screensaver idle polling also belong to the shell | Does not implement any business operations (the screensaver only "polls + triggers an action"; the visuals belong to `editor_view/screensaver.py`, the sprites to `editor_sprites/*`) |
| `Editor` (dispatch) | Composes models/services/widgets, implements "operations" (open, save, panes, key dispatch, prompts, theme, shell, LSP, overlays, extensions) | No rendering, no text-editing algorithms, no completion candidate algorithms |
| Tables / flow modules | Register "builtin capabilities" into registries; move independently-segmentable flows out of `Editor` | Are not imported back by `editor.py` (cycle prevention) |
| Widget | Holds its own behavior and rendering; concrete collaborators or callbacks injected at construction | Does not import `yate.editor` / `yate.app` |
| `EditorSession` | Document collection, tabs, search state, close notifications | Does not touch UI or LSP |
| Pane model (same `session.py`, L1) | Pane tree / per-document viewport state (`Leaf` / `Split` / `ViewState` + pure tree functions), imported directly by L2/L3 | Does not touch UI; window layout is still held by L2 `PaneManager` and composed by L3 `Editor` |
| Leaves | Pure logic | Do not import upper layers |

Inventory of `yate/editor_view/` modules: `chrome.py` (TabBar / Breadcrumbs / SidebarHead / `sidebar_head_text()`), `commandline.py` (PromptBar / CommandInput),
`explorer.py` (ExplorerTree), `completion.py` (CompletionPopup), `editor.py` (EditorView + the sole remaining
`PaneRegistry` Protocol), `panes.py` (PaneManager / PaneHost),
`statusbar.py` (StatusBar + `mode_chip()`), `terminal.py` (TerminalView / TerminalPanel),
`modals.py` (Help and output overlays), `palette.py` (file/command palette), `manual.py` (manual screen),
`screensaver.py` (ScreensaverScreen, the screensaver visuals), `scrollbars.py` (`apply_slim_scrollbars()` injected per widget),
`theme.py` (theme and cell-width utilities), `icons.py`.
(2026-09-28 verification correction: the previously listed `keys.py` no longer exists — its key-name conversion
capability moved to L0 `yate/keyproto/legacy.py`, and `textual_key_to_raw` is re-exported by `app.py`.)

---

## 3. Unified Naming (hard requirement)

| Category | Naming | Examples |
|---|---|---|
| Session models | `<Noun>Session` / UI-free models | `EditorSession`, `KeymapSet` |
| Dispatch layer | `Editor` (the only one) | `Editor` |
| Shell | `YateApp` (the only one) | `YateApp` |
| Widgets | Shape suffixes: `*View` `*Panel` `*Bar` `*Tree` `*Screen` `*Popup` | `EditorView`, `TerminalPanel`, `PromptBar`, `ExplorerTree`, `HelpScreen`, `CompletionPopup` |
| Table modules | Verb functions | `populate()`, `register_commands()`, `load_startup_extensions()` |
| Flows / pure-function modules | Noun flow or verb-object functions | `CompletionController`, `prompt_completions()`, `format_report()`, `mode_chip()` |
| Callback record | `*Ui` concrete record (not a protocol) | `KeyUi` |
| Operation prefixes | `open_` `close_` `save_` `refresh_` `apply_` `toggle_` `focus_` `show_` `push_` | `open_path()`, `refresh_ui()` |
| **Forbidden suffixes** | `*Feature`, `*Host`, `*Ops`, `*Delegate`, `*Protocol`; `*Manager` legacy-only, `*Controller` flow-only | `app_features/` has been deleted outright |
| **Naming whitelist** (not treated as violations by the architecture test) | `PaneHost` (Textual container widget), `PaneManager` / `LspManager` (legacy), `CompletionController` (flow class) | See §4 "Frozen List" and `tests/test_architecture.py` |

---

## 4. Dependency Rules (hard, guarded by architecture tests)

- **R1** Nothing inside `yate/` except `cli.py` may import `yate.app`.
- **R2** No new `Protocol`; only 4 **legacy frozen** protocol classes remain (see the "Frozen List" below).
- **R3** `editor_view/*` must not import `yate.editor` / `yate.app` (widgets only receive callbacks/concrete objects upward).
- **R4** `keymaps/*`, `services/*`, `session.py`, `registries.py` must not import `editor_view`.
  (2026-09-28 verification correction: the guard surface has been expanded — `keyproto/*`, `editor_sprites/*`,
  `config.py` must likewise not import `editor_view`; see `tests/test_architecture.py:88` `UI_FREE_PACKAGES` /
  `UI_FREE_FILES` and rules R4.)
- **R5** `actions.py` / `commands.py` may import `yate.editor`; **the reverse is forbidden** (`editor.py` must not import them, otherwise a cycle forms).
- **R6** No use of `TYPE_CHECKING`.
- **R7** Builtin tables are loaded by the **shell**: `YateApp.__init__` calls `populate(editor.actions, editor)` and
  `register_commands(editor.commands, editor)`.
- **R8** (new, effective from Plan E) Cross-layer shared state uses only **concrete objects**: `EditorSession`, `KeymapSet`,
  `ActionRegistry`, `CommandRegistry` — no longer building a narrow protocol per consumer.
- **R9** Widget ids belong to the dispatch layer: `Editor` supplies ids when constructing widgets (`#sidebar` `#sidebar-head` `#explorer`
  `#editor-col` `#tabbar` `#breadcrumbs` `#terminal-dock` `#statusbar`), and `compose()` supplies the
  container ids (`#body` `#bottom-dock` `#bottom`). Of these, `#statusbar` is only a widget id (CSS targets the
  `StatusBar` class selector); all other ids are referenced directly by the shell stylesheet — **2026-09-28 verification
  correction**: this CSS is no longer inlined in `app.py`, but is the packaged resource `yate/resources/app.tcss`
  (`app.py:118` `CSS = _load_app_css()`; the file-header comment states "selector ids are frozen by R9"), so changing
  an id requires updating that `.tcss` file in sync.
- **R10** Each key press is dispatched exactly once: after `EditorView.on_key` handles it, `stop()` / `prevent_default()`; unconsumed keys no longer bubble.
- **R11** (new, landed with Plan E) `completion.py` / `prompt_completion.py`, as L3 flow modules, **are allowed** to import
  `editor_view` (legacy coupling, frozen); but importing `yate.editor` / `yate.app` upward is forbidden, and any new
  `editor_view` import must be registered in the whitelist of `tests/test_architecture.py`.
- **R12 / R13** (added after this directory was written, noted in the 2026-09-28 verification): R12 requires all-repo logging to go through the `tracing` singleton and forbids direct Textual devtools channels (`self.log` / `self.app.log`); UI-free leaf layers must not import `textual.app` for logging; devtools visibility is provided by the L4 `YateApp`'s `TextualHandler` bridge. R13 requires "widgets self-hold their theme and scrollbar injection": L3 `Editor` must not directly modify widget styles, must not patch `ScrollBar.renderer` at class level, and injection uniformly goes through `editor_view.scrollbars.apply_slim_scrollbars(widget)`. Both are guarded in `tests/test_architecture.py`; authoritative definitions are in [`.trae/rules/architecture-boundaries.md`](../../rules/architecture-boundaries.md).

### Frozen List (legacy, no additions)

| Category | Whitelist | Notes |
|---|---|---|
| Protocol classes | `editor_view/editor.py::PaneRegistry`, `editor_syntax/engine.py::SyntaxBackend`, `editor_syntax/ts_backend/backend.py::_TsPoint` / `_TsNode` | The former is the only addition in this round (the cycle breaker); the latter three predate this refactoring (inside leaf packages: the syntax backend + private structured types for the optional dependency py-tree-sitter) |
| Forbidden naming | Only `PaneHost` (the Textual container widget in `editor_view/panes.py`), `PaneManager` / `LspManager` (legacy), `CompletionController` (flow class) | All other `*Feature` / `*Host` / `*Ops` / `*Delegate` are forbidden |
| UI coupling | `completion.py` / `prompt_completion.py` → `editor_view` | See R11; new imports must be registered |

### Guard Coverage (measured 2026-09-23 / re-checked 2026-09-28)

The **20 cases** of `tests/test_architecture.py` (2026-09-28 measured; 13 at Plan G wrap-up) actually cover:
**R1 / R2 / R3 / R4 / R5 / R6 / R7 / R11 / R12 / R13 + pane-model placement + naming guards**
(`*Feature` / `*Host` / `*Ops` / `*Delegate` / `AppProtocol`), lazy `%` log formatting, the T1 / T2 governance items,
and the fact that the `app_features/` **directory** and `yate/interfaces.py` are gone. "Pane-model placement" is guarded by `test_pane_model_lives_in_l1_session`:
the pane tree model (`Leaf` / `Split` / `ViewState` + tree operations like `find_leaf`) belongs to L1 `yate/session.py`,
and `editor_view/` only imports it, never re-exports (`editor_view/pane_types.py` has been deleted). R7 is guarded by `test_shell_loads_the_builtin_tables`:
it asserts `app.py` contains `populate(self.editor.actions, self.editor)` /
`register_commands(self.editor.commands, self.editor)`, and that `actions.py` / `commands.py` are imported only by `app.py`.

> **R8 / R9 / R10 still have no automated guard** (R8 is only indirectly covered by R2's protocol guard): they rely on
> code review and the [Plan F](app-layering-refactoring-gate-docs-plan-f.md) smoke checklist.

---

## 5. Plan Index (executed in order; run gates at the end of each Plan)

| # | Document | Content | Status |
|---|---|---|---|
| A | [app-layering-refactoring-leaf-models-plan-a.md](app-layering-refactoring-leaf-models-plan-a.md) | Leaf models: `session.py`, `registries.py`, `keymaps/registry.py`, `KeyUi` | ✅ |
| B | [app-layering-refactoring-widget-selfhold-plan-b.md](app-layering-refactoring-widget-selfhold-plan-b.md) | Widget self-holding: `chrome.py`, `commandline.py`, `explorer.py`, `terminal.py`, `panes.py`, `statusbar.py`, `modals.py`, `palette.py`, `editor.py` | ✅ |
| C | [app-layering-refactoring-functional-tables-plan-c.md](app-layering-refactoring-functional-tables-plan-c.md) | Functional tables and flows: `prompt_completion.py`, `completion.py`, `actions.py`, `commands.py`, `services/extensions.py`, `editor.py` | ✅ |
| D | [app-layering-refactoring-shell-wiring-plan-d.md](app-layering-refactoring-shell-wiring-plan-d.md) | **Shell slimming and wiring**: break cycles, slim `app.py` to 152 lines, delete `app_features/`, cli goes through `app.editor` | ✅ |
| E | [app-layering-refactoring-tests-tools-plan-e.md](app-layering-refactoring-tests-tools-plan-e.md) | **Test and smoke-script migration**: `app.X` → `app.editor.*`; architecture guard rule updates (§E.5 landing record, §E.6 migration list and measurements) | ✅ |
| F | [app-layering-refactoring-gate-docs-plan-f.md](app-layering-refactoring-gate-docs-plan-f.md) | **Gates and docs**: pyright / pytest / `--diag` / smoke checklist, extension and user docs, CHANGELOG, `architecture-boundaries.md` | ✅ |
| G | [app-layering-refactoring-pane-model-to-session-plan-g.md](app-layering-refactoring-pane-model-to-session-plan-g.md) | **Pane-model sink**: delete `editor_view/pane_types.py`, merge the model into `session.py` (L1); remove `panes.py`'s deprecated re-exports | ✅ |

---

## 6. Gates (run after each Plan ends)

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
| `Editor` becoming a new god object | It is the **only** permitted orchestration class; new capabilities go first into `session` / `registries` / `services` / widgets / table modules / flow modules; only "operations spanning multiple collaborators" enter `Editor`. When adding session-level flows after Plans E/F, first create a standalone module at the `yate/` top level (as `completion.py` did), then consider folding it back into `Editor` |
| Key events dispatched twice (`EditorView.on_key` and `YateApp.on_key`) | `EditorView.on_key` calls `event.stop()` after handling; unconsumed keys also no longer bubble up to the shell for a second dispatch (Plan D.3-6, R10) |
| CSS layout breaking (ids lost) | `Editor` must supply ids when constructing widgets / composing containers: `#sidebar` `#sidebar-head` `#explorer` `#editor-col` `#tabbar` `#breadcrumbs` `#terminal-dock` `#statusbar` + `#body` `#bottom-dock` `#bottom` (see §4 R9 for details) |
| Large-scale test churn | Mechanical property-path replacement + a few semantic rewrites (see Plan E §E.1 mapping table and §E.6 checklist) |
| Behavioral regression (prompt flow / terminal / panes) | Preserve original call order and message wording; verify item by item against the Plan F smoke checklist |
| Docs drifting from code again | Every architecture-boundary change must update both `architecture-boundaries.md` and the corresponding Plan in this directory; gates include `test_architecture.py`; line counts and other drift-prone facts must carry their convention and re-check date |

## 8. Smoke Checklist

See [app-layering-refactoring-gate-docs-plan-f.md](app-layering-refactoring-gate-docs-plan-f.md) §F.2 (startup / explorer / terminal / completion / vim / commands / extensions / `--diag`).

## 9. Related Documents

| Document | Relationship |
|---|---|
| [`.trae/rules/architecture-boundaries.md`](../../rules/architecture-boundaries.md) | The **hard boundary rules** of this refactoring (rewritten for the new layering), guarded alongside the code |
| [`.trae/documents/split-app-protocol-plan.md`](../split-app-protocol-plan.md) | **Predecessor refactoring**: split and removed `AppProtocol`; its artifact `app_features/` was deleted in this round's Plan D; the R1–R6 in its §3.2 use the **old numbering** — do not align them with this directory's R1–R11 |
| [`.trae/reviews/review.md`](../../reviews/README.md) | Code-review issue list (multiple items were in `app_features/*`, dissolved by the directory's deletion). (**2026-09-28 verification correction**: the original path `.trae/issues/review.md` moved with the review docs to `.trae/reviews/`; the `.trae/issues/` directory no longer exists) |

## 10. Audit Record (2026-09-23)

4 subagents re-checked the 7 documents in this directory item by item against "document claims vs code facts", and
additionally scanned `tests/` + `tools/`.
**Conclusion: layering, naming, and dependency rules are consistent with the code** — R1–R6 / R11 verified to hold;
Plan A / B member lists and construction-point line numbers (`editor.py:106` / `editor.py:119`) had zero misses, exact
hits. Issues found and fixed:

| # | Location | Issue | Disposition |
|---|---|---|---|
| 1 | This README §1 / Plan C §C.4 / Plan D §D.5-D.6 | Line counts lacked a convention, easily misjudged as "outdated" (the difference was exactly blank lines) | Annotated as **non-blank lines** and re-check commands provided (§1.2) |
| 2 | This README §4 R9, §7; Plan B §B.5 | The id list missed the compose containers `#body` `#bottom-dock` `#bottom`; `#statusbar` is not a CSS selector | Corrected against the code with explanation |
| 3 | This README §4 guard list | Erroneously written "guarded by R1/R2/R4/R5/R6/R7/R11" | Corrected to R1/R2/R3/R4/R5/R6/R11 + naming guard, noting R7/R9/R10 have no automated guard |
| 4 | This README §2 | `keymaps` appeared in both L0 and L1 | L0 limited to `keymaps/base|vim|vsc`; `keymaps/registry.py` belongs to L1 |
| 5 | [Plan E](app-layering-refactoring-tests-tools-plan-e.md) §E.1 | `app.editor.window_pending` was labeled a **method** | Corrected to a **property** (`@property`; adding parentheses raises `TypeError`) |
| 6 | [Plan E](app-layering-refactoring-tests-tools-plan-e.md) §E.2 / §E.3 | Migration rationale and case names outdated (`test_terminal.py` never needed migration; cases were renamed) | Corrected, adding `test_highlight.py`, `*Ops` / `*Delegate` |
| 7 | [Plan E](app-layering-refactoring-tests-tools-plan-e.md) §E.5 | The real progress of E1–E4 was not recorded | Changed to measured status + added §E.6 per-file pending-migration checklist |
| 8 | [Plan F](app-layering-refactoring-gate-docs-plan-f.md) §F.3 / §F.2 | Doc status recorded wrongly (the extension doc referenced `ExtensionHost`, not `YateApp`; rules were already R1–R11; `api.keymaps` is still a `dict`) | Corrected and merged into §F.5 |
| 9 | `tests/test_architecture.py` docstring; `.trae/rules/architecture-boundaries.md` | Referenced the nonexistent `app_layering_plan.md`; the naming guard misused the R7 number; `test_collaborators_*` was tagged R4 (actually R11); R9 id list same as above | Fixed (§F.5) |
| 10 | `.trae/rules/python-coding-style.md`, `.trae/skills/textual-pilot-smoke/SKILL.md`, `split-app-protocol-plan.md` | Leftover "narrow Protocol (Host/Ops)" guidance, stale `yate/tracing.py` / `yate/crash.py` paths, wrong baseline directory, old R numbers | Fixed (§F.5) |
| 11 | `yate/app_features/` leftover directory (added same day) | The directory contained only `__pycache__`, and `import yate.app_features` still **succeeded** (empty namespace package), while the original case only asserted `__init__.py` was absent | Deleted the leftover directory; `test_app_features_package_is_gone` changed to assert the **directory** is absent; rules §6 synced |
| 12 | `tests/test_architecture.py` (added same day) | R7 (shell loads builtin tables) previously had **no automated guard** | Added `test_shell_loads_the_builtin_tables` (case count 11 → 12); rules §6 and [Plan E](app-layering-refactoring-tests-tools-plan-e.md) §E.3 / §E.5 synced |
| 13 | [Plan G](app-layering-refactoring-pane-model-to-session-plan-g.md) landed (added same day) | The pane model lived in L2 `editor_view/pane_types.py`, conflicting with "state lives in the right layer / no shared type layer" | `pane_types.py` deleted outright, model sunk into `yate/session.py` (L1, same module as `EditorSession` but the class itself unchanged); `panes.py`'s deprecated re-exports and `__all__` cleaned; new architecture guard case `test_pane_model_lives_in_l1_session` (case count 12 → 13); `.trae/rules/architecture-boundaries.md` §1 / §2 / §3.6 / §6, this README §2 / §4, [Plan B](app-layering-refactoring-widget-selfhold-plan-b.md) §B.2, and the [split-panes-plan.md](../split-panes-plan.md) implementation-status section synced back; this README §1 line counts back-filled from measurements (`session.py` 161 → 281 lines). Landing measurements in [Plan G](app-layering-refactoring-pane-model-to-session-plan-g.md) §G.9 |

> Plan E / Plan F migration and gate execution results (including the deliverables and re-check data of the 5 parallel
> subtasks) are in [Plan E](app-layering-refactoring-tests-tools-plan-e.md) §E.5 / §E.6.4 and
> [Plan F](app-layering-refactoring-gate-docs-plan-f.md) §F.6.

## 11. Follow-up Decision Record: config-layer decoupling (N30, 2026-09-26)

Code-review item N30 (see [P2 ledger](../code-review-fix-plans/code-review-fix-nice-to-have-plan-c.md)) found that
`yate/config.py` (L0) lazily imports L2 `editor_view.theme` inside `load_config` —
the only L0→L2 edge in the entire repo, and the in-function lazy form makes it invisible to the architecture test.

**Decision: inject callbacks; do not sink a theme registry** (comparison and rejection evidence in
[theme-layer-refactor-plans README §2](../theme-layer-refactor-plans/overview.md#2-方案比选与决策)):
`load_config` gains keyword-only `register_theme` / `load_theme_paths` callback parameters,
injected by L4 `cli.py` with the same-named functions from `editor_view.theme`; the default `None` is the headless,
UI-free loader (`register_theme` records a NameError on missing names; `theme_dirs` extracts but does not load).
The sink option was rejected: `validate_theme`'s color validation couples to `textual.color`; reimplementing it in the
leaf layer would repeat N14's Textual version drift; deferring validation timing would degrade rc-load diagnostics.

**Landing**: `UI_FREE_FILES` expanded to absorb `config.py` (guard + negative verification);
architecture rules R4 / §4 interaction table / §6 updated in sync. Behavior byte-for-byte unchanged, plus 2 new
headless contract cases. Implementation record: [theme-layer-refactor-plans](../theme-layer-refactor-plans/overview.md).
