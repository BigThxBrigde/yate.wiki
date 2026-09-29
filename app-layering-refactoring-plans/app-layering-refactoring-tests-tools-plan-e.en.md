# Plan E — Test and Smoke-Script Migration

> Status: ✅ **Completed** (wrapped up 2026-09-23) · Prerequisite: [Plan D](app-layering-refactoring-shell-wiring-plan-d.md) · Successor: [Plan F](app-layering-refactoring-gate-docs-plan-f.md)
> Gates (measured): `python -m pytest tests/ -q` all green · `python -m pyright yate/ tests/ tools/` 0 diagnostics ·
> smoke `run --fail-only` → 62/62 scenarios, 651/651 checks
> Subtask breakdown in §E.2, landing record in §E.5, per-file migration list and measurements in §E.6.

---

## E.0 Background

After Plan D, `YateApp` no longer holds business state; every `app.<business property>` in tests and smoke scripts
must go through `app.editor.*`. This is **mechanical replacement** (property paths moved); aside from a few construction
points needing semantic rewrites, assertion semantics are unchanged.

## E.1 Property Mapping Table (single authority)

### Session (L1)

| Old | New |
|---|---|
| `app.doc` | `app.editor.session.doc` |
| `app.buffer` | `app.editor.session.buffer` |
| `app.docs` | `app.editor.session.docs` |
| `app.doc_index` | `app.editor.session.index` |
| `app.search` | `app.editor.session.search` |
| `app.welcome_visible` | `app.editor.session.welcome_visible` |
| `app.close_documents_under(p)` | `app.editor.session.close_under(p)` |
| `app.activate_doc(doc)` | `app.editor.activate_doc(doc)` |
| `app.new_buffer()` | `app.editor.new_buffer()` |

### Services / Registries (L0)

| Old | New |
|---|---|
| `app.workspace` | `app.editor.workspace` |
| `app.lsp` | `app.editor.lsp` |
| `app.config` | `app.editor.config` |
| `app.extension_loader` / `app.extension_api` | `app.editor.extension_loader` / `app.editor.extension_api` |
| `app.actions` / `app.commands` | `app.editor.actions` / `app.editor.commands` |
| `app.keymaps` (dict) | `app.editor.keymaps` (`KeymapSet`; fetch one with `.get(name)`) |
| `app.keymap_name` | `app.editor.keymaps.name` |
| `app.active_keymap` | `app.editor.keymaps.active` |
| `app.select_keymap(n)` | `app.editor.select_keymap(n)` |

### Widgets (L2)

| Old | New |
|---|---|
| `app.prompt_bar` | `app.editor.prompt_bar` |
| `app.explorer_tree` | `app.editor.explorer_tree` |
| `app.panes` | `app.editor.panes` |
| `app.terminal_panel` | `app.editor.terminal_panel` |
| `app.status_bar` | `app.editor.status_bar` |
| `app.completion_popup` | `app.editor.completion_popup` |
| `app.tabbar` / `app.breadcrumbs` / `app.sidebar` | `app.editor.tabbar` / `app.editor.breadcrumbs` / `app.editor.sidebar` |
| `app.sidebar_head` | `app.editor.sidebar_head` (`Static`; text built via `editor_view.chrome.sidebar_head_text()`) |
| `app.editor_view` | `app.editor.panes.active_view` (`PaneManager.active_view`, `Optional[EditorView]`) |
| `app.pane_host` | `app.editor.pane_host` |
| `app.key_ui` | `app.editor.key_ui` (`KeyUi` record; old tests constructing `ActionContext(session, ui)` must fill in its fields: `execute_action` / `message` / `command_prompt` / `find_prompt` / `goto_prompt` / `toggle_keymap`) |
| `app._terminal_factory` | `app.editor.terminal_panel.view_factory` |
| `app.build_tabbar(w)` | `app.editor.tabbar.build(w)` |
| `app.render_breadcrumbs(w)` | `app.editor.breadcrumbs.build(w)` |

### Operations (L3)

| Old | New |
|---|---|
| `app.ui_refresh()` | `app.editor.refresh_ui()` |
| `app.message(...)` | `app.editor.message(...)` |
| `app.run_command(t)` | `app.editor.run_command(t)` |
| `app.insert_char(c)` | `app.editor.insert_char(c)` |
| `app.open_path(p)` | `app.editor.open_path(p)` |
| `app.execute_action(n)` | `app.editor.execute_action(n)` |
| `app.mode_label()` | `app.editor.mode_label()` |
| `app.set_theme(n)` / `app.goto_prompt()` / `app.open_command_palette()` / `app.open_file_palette()` / `app.show_manual()` / `app.show_changelog()` / `app.prompt_completions()` / `app.load_startup_services()` / `app.quit()` | `app.editor.<same name>` |
| `app.explorer_visible` / `app.window_pending` | `app.editor.explorer_visible` / `app.editor.window_pending` (**properties, no parentheses**: `@property` in `yate/editor.py`) |
| `app.has_modal_screen()` | `app.editor.has_modal_screen()` |

> Every path in the table above was verified item by item against `yate/editor.py` (2026-09-22): `session` / `workspace` /
> `lsp` / `config` / `keymaps` / `actions` / `commands` / `completion` / `completion_popup` / `panes` / `pane_host` /
> `prompt_bar` / `explorer_tree` / `terminal_panel` / `status_bar` / `tabbar` / `breadcrumbs` / `sidebar` /
> `sidebar_head` / `key_ui` / `explorer_visible` / `_ext_messages` are all real members of `Editor`.

### Things that disappeared

| Old | Handling |
|---|---|
| `app.explorer_feature` / `app.terminal_feature` / `app.docs_feature` | Deleted: capabilities went to `ExplorerTree` / `TerminalPanel` / `Editor` |
| `app.completion_ctl` | `app.editor.completion` |
| `app.focus_target` | Deleted (no consumers) |
| `app._ext_messages` | `app.editor._ext_messages` (prefer public behavior assertions where possible) |

### **Do not touch** (Textual-native)

`run_test` / `screen` / `screen_stack` / `focused` / `is_running` / `return_code` /
`run_worker` / `query_one` / `save_screenshot` / `pushed` / `exit` / `theme` (when referring to Textual themes).

---

## E.2 Subtask Breakdown (parallelizable)

| Subtask | Files | Focus |
|---|---|---|
| **E1** | `tests/test_app_textual.py` | Largest volume (`app.buffer` ×124, `app.doc` ×112, `app.run_command` ×65). Mechanical replacement per table E.1; `patch("yate.app.run_shell")` → `patch("yate.editor.run_shell")`; `app.docs_feature` / `app.terminal_feature` cases rewritten to directly drive `app.editor.terminal_panel` / `Editor._open_doc` |
| **E2** | `tests/test_explorer.py`, `tests/test_changelog_view.py`, `tests/test_diagnostics.py` | `test_explorer.py` stops importing `app_features`, instead uses `EditorSession.close_under` + `ExplorerTree`'s own create/rename/delete prompt flows (constructor-injected fake `PromptBar` / `EditorSession`); `test_changelog_view.py`'s `DocsFeature` cases become `Editor.push_overlay` / `_open_doc`; `test_diagnostics.py` constructs `Editor` or uses `app.editor` |
| **E3** | `tests/test_cli.py`, `tests/test_config.py`, `tests/test_panes.py`, `tests/test_editor_core.py`, `tests/test_extensions.py`, `tests/test_highlight.py` | Construction-point sync: `ExtensionAPI(ExtensionContext(...))`, `PaneManager(session, doc, is_mounted=..., after_pane_focus=..., focus_explorer=...)`, `populate(registry, editor)`, `ActionContext(session, KeyUi(...))`, `YateApp` stand-ins gain `.editor`. **Note**: `test_terminal.py` only tests `editor_term`'s PTY and needs no migration (was wrongly listed in the original table) |
| **E4** | `tools/smoke_test/**` | Replace per table E.1 (`app.doc` → `app.editor.session.doc` etc.); the `YateApp.execute_action` monkey-patch becomes `Editor.execute_action`; `app.mode_label()` → `app.editor.mode_label()` |
| **E5** | `tests/test_architecture.py` | See rule updates in E.3 |

> Parallelism premise: E1–E4 touch disjoint files and can start simultaneously; E5 is independent.
> After each subtask, run `python -m pytest <your own files> -q` alone.
> **First parallel round** (team `layering-plan-e`): E1 `e1-app-textual`, E2 `e2-explorer-docs`,
> E3 `e3-unit-tests`, E4 `e4-smoke-tools`, E5 `e5-architecture` (only E5 delivered).
> **Wrap-up parallel round** (team `plan-ef`, 2026-09-23): E1 `e1-app-textual`, E2 `e2-explorer-docs`,
> E3 `e3-unit-tests`, E4 `e4-smoke`, Plan F docs `e5-docs-changelog`; the R7 guard and all gate re-checks were done
> by the main agent.

## E.3 Architecture Guard Rule Updates (`tests/test_architecture.py`)

| Old rule | New rule |
|---|---|
| `test_features_import_only_allowed_view_modules` (targeting `app_features`) | **Deleted** (directory gone), replaced by: `editor_view/*` must not import `yate.editor` / `yate.app` (R3) |
| — | Added: `yate/editor.py` must not import `yate.actions` / `yate.commands` (R5, prevents import-cycle regression) |
| — | Added: the names `*Feature` / `*Ops` / `*Delegate` / `AppProtocol` must not appear in source; `*Host` only whitelisted as `PaneHost` (Textual container widget). This guard **carries no R number** (R7 is "the shell loads the builtin tables", currently without automated guard) |
| `test_only_cli_imports_app` (R1) | Kept |
| `test_keymaps_services_and_models_stay_ui_free` (R4) | Kept (**renamed**, formerly `test_keymaps_and_services_stay_ui_free`), with `session.py` / `registries.py` brought under the same check |
| `test_no_type_checking` (R6) | Kept |
| `test_collaborators_keep_widget_coupling_frozen` | Tagged as **R11** (was wrongly tagged R4; R4 is guarded by the UI-free case above) |
| — | Added: R7 guard `test_shell_loads_the_builtin_tables` (added at E5 wrap-up: asserts `app.py` registers the two builtin tables, and `actions.py` / `commands.py` are imported only by `app.py`; case count 11 → 12; appended by Plan G on 2026-09-23
with `test_pane_model_lives_in_l1_session` for 13; **2026-09-28 verification: measured 20 cases** — since then, guards for lazy log
formatting, the R12 devtools bridge (2 static + 2 runtime), T1 scrollbar injection, T2 widget self-held theme, etc., were added) |

## E.4 Completion Checks

- [x] `python -m pytest tests/ -q` all green (measured 2026-09-23; collection-phase interruption eliminated)
- [x] `python -m pyright tests/ tools/` 0 diagnostics
- [x] `grep -rn "app_features" tests/ tools/` empty
- [x] `grep -rn "\.explorer_feature\|\.terminal_feature\|\.docs_feature" tests/ tools/` empty

> Pre-migration state (archived): `pytest tests/ -q` was interrupted during **collection** by `test_explorer.py` /
> `test_changelog_view.py` (`ModuleNotFoundError: yate.app_features.*`), and `test_editor_core.py`'s `SessionOps`
> import also failed; post-migration measurements in §E.6.4.

---

## E.5 Implementation Record

| Subtask | Files | Result (audited 2026-09-23) |
|---|---|---|
| **E5** | `tests/test_architecture.py` | ✅ Rewritten into **11 cases**: `python -m pytest tests/test_architecture.py -q` → **11 passed**; R7 guard added at wrap-up → **12 passed** (after Plan G appended `test_pane_model_lives_in_l1_session` on 2026-09-23: 13 passed; **2026-09-28 verified: 20 passed**). Deleted the old `test_features_import_only_allowed_view_modules` and `ALLOWED_FEATURE_VIEW_IMPORTS`; added helpers `_yate_files()` / `_imports_upward()` / `_protocol_classes()` / `_identifiers()`; rule mapping in §E.3 and [rules §6](../../rules/architecture-boundaries.md) |
| E1 | `tests/test_app_textual.py` | ✅ **Done (137 passed / 132s; 2026-09-28 verification: **156** collected / all green)**: ≈250 old paths migrated (`app.doc` 56, `app.buffer` 40, `app.run_command` 65, `app.editor_view` 28, `app.prompt_bar` 26 …); non-mechanical points checked one by one: `terminal_feature.is_visible` → `terminal_panel.is_visible` (property), `_terminal_factory` → `terminal_panel.view_factory`, `build_tabbar` / `render_breadcrumbs` → `tabbar.build` / `breadcrumbs.build`, `patch("yate.app.run_shell")` → `patch("yate.editor.run_shell")`, `PaletteScreen` switched to keyword signature, `quit` stubbing moved to `app.editor` |
| E2 | `tests/test_explorer.py` / `test_changelog_view.py` / `test_diagnostics.py` | ✅ **Done (26 passed; 2026-09-28 verification: **45**)**: `test_explorer.py` now directly drives `ExplorerTree.prompt_delete` / `submit_delete` (fake `PromptBar` injected + real `EditorSession`) and real `Editor._lsp_documents_closed` + `session.close_under`; `test_changelog_view.py` now tests `Editor.show_changelog` / `show_manual` (`_open_doc` + `push_overlay`), removing the no-longer-existing `YateApp` facade cases; `test_diagnostics.py` goes through `app.editor.*`. Deleted `test_app_facade_forwards_to_docs` (`yate/app.py` no longer has that delegation; grep 0 hits) |
| E3 | `tests/test_cli.py` / `test_config.py` / `test_panes.py` / `test_editor_core.py` / `test_extensions.py` / `test_highlight.py` | ✅ **Done (175 passed; 2026-09-28 verification: **286**)**: `test_panes.py` dropped `FakeApp`, now uses real `EditorSession` + `PaneManager(session, doc, is_mounted=..., after_pane_focus=..., focus_explorer=...)`; `test_editor_core.py` dropped `SessionOps`, `ActionContext(app.session, app.ui)`; `test_cli.py` stand-ins gained `.editor` (assertions not weakened); `test_extensions.py` / `test_highlight.py` switched to `ExtensionContext` |
| E4 | `tools/smoke_test/**` | ✅ **Done**: all 8 scenarios migrated; full `run --fail-only` → **62/62 scenarios, 651/651 checks**. Also fixed the pre-existing flakiness of `stress_key_fuzz`: the on-disk assertion changed from bare `pilot.pause()` to `wait_until(... not doc.modified)` (still fails on timeout; strictness unchanged) |

### E.5.1 Two Rulings Made in the E5 Phase (synced to README and rules docs)

1. **The Protocol whitelist is frozen at 4 classes**: `PaneRegistry` (the only addition this round), `SyntaxBackend`,
   `editor_syntax/ts_backend/backend.py::_TsPoint` / `_TsNode` (the latter being private structured types for the
   optional dependency py-tree-sitter, predating this round). Leaf-package sources were not modified just to "keep
   only 2".
2. **`completion.py` / `prompt_completion.py` adopt "frozen UI coupling"**: both may import `editor_view`
   (L3 flow modules naturally drive L2 widgets), but must not import `yate.editor` / `yate.app` upward, and any new
   `editor_view` import must be registered; codified as R11.
   (Possible future cleanup: sink `theme`'s pure computation utilities into a leaf module so `prompt_completion.py`
   becomes fully UI-free — not a goal this round.)

> At wrap-up, E1–E4 were back-filled: each file's final migration approach, its `python -m pytest <file> -q` result,
> remaining failures and reasons (the full pre-migration to-do is in §E.6).
> After migration, this Plan's status became ✅, and the master plan's §1.1 / §5 and
> [Plan F](app-layering-refactoring-gate-docs-plan-f.md)'s prerequisite were synced.

---

## E.6 Per-File Pending-Migration Checklist (audited 2026-09-23)

> Produced by subagents grepping all of `tests/` + `tools/`; **line numbers drift**, so "current reference form →
> target form" is authoritative.

### E.6.1 `tests/`

| File | Current state | Target |
|---|---|---|
| `test_explorer.py` | `import yate.app_features.explorer`; `YateApp.close_documents_under` / `app.docs` / `app.doc_index` / `app.lsp` | Test `ExplorerTree.prompt_delete` / `submit_delete` (fake `PromptBar` / `EditorSession` injected); `session.close_under` / `session.docs` / `session.index` / `editor.lsp` |
| `test_changelog_view.py` | `app_features.commands.CommandRegistry`, `app_features.docs.DocsFeature`, `app.docs_feature`, `register_commands(StubApp())` | `yate.registries.CommandRegistry`; `Editor.show_changelog` / `show_manual` (`_open_doc` + `push_overlay`); `register_commands(registry, editor)` |
| `test_editor_core.py` | `from yate.actions import ActionRegistry, SessionOps, populate`; `ActionContext(cast(Any, app))` | `populate(registry, editor)`; `ActionContext(session, KeyUi(...))` (`SessionOps` deleted) |
| `test_app_textual.py` | ≈250 old paths: `app.doc/buffer/docs/doc_index/search/lsp/panes/workspace/prompt_bar/explorer_tree/status_bar/editor_view`, `terminal_feature`, `_terminal_factory`, `keymap_name`, `active_keymap`, `ui_refresh()`, `build_tabbar` / `render_breadcrumbs`, `welcome_visible`; `PaletteScreen(app, "commands")`; `patch("yate.app.run_shell")` | Uniformly add `.editor` per §E.1; `app.editor.panes.active_view`; `app.editor.terminal_panel.view_factory`; `app.editor.keymaps.name` / `.active`; `refresh_ui()`; `app.editor.tabbar.build(w)` / `breadcrumbs.build(w)`; `PaletteScreen("commands", workspace=..., commands=..., actions=..., open_path=..., focus_editor=..., execute_action=..., run_command=..., refresh=...)`; `patch("yate.editor.run_shell")` |
| `test_panes.py` | `PaneManager(app, doc1)`, `FakeApp(docs/doc_index)`, `ui_refresh()` | `PaneManager(session, doc, is_mounted=..., after_pane_focus=..., focus_explorer=...)`; `EditorSession`; `session.index`; `refresh_ui()` |
| `test_diagnostics.py` | `app.load_startup_services()` / `app.lsp` / `format_report(app)` | `app.editor.*`; `diagnostics.format_report(app.editor)` |
| `test_config.py` | `app.keymap_name` / `app.buffer` / `app.new_buffer(show=False)` | `app.editor.keymaps.name` / `app.editor.session.buffer` / `app.editor.new_buffer(show=False)` |
| `test_extensions.py`, `test_highlight.py` | `ExtensionAPI(cast(Any, _FakeApp()))` (no error yet thanks to duck typing) | `ExtensionAPI(ExtensionContext(...))` |
| `test_cli.py` | `FakeApp` lacks `.editor`, while `cli.py` already goes through `app.editor` | `FakeApp` gains `editor` (or swap for a lightweight real `Editor` stand-in) |

### E.6.2 `tools/smoke_test/scenarios/`

| Status | Files |
|---|---|
| ✅ Migrated | `harness.py`, `_base.py`, `aliases.py`, `core.py`, `edit.py` |
| ⏳ Pending (8) | `explorer.py`, `files.py`, `integration.py`, `panes.py`, `regression.py`, `search.py`, `stress.py`, `view.py` — uniformly `app.<business property>` → `app.editor.*`; `app.editor_view` → `app.editor.panes.active_view`; `build_tabbar` → `app.editor.tabbar.build`; `app.editor.window_pending` is a **property** (no parentheses) |

### E.6.3 Current pytest State (before migration completes)

- **Collection interruptions (2)**: `test_explorer.py`, `test_changelog_view.py` — `pytest` fails outright with
  `Interrupted: 2 errors during collection`; no other cases run.
- **Runtime failures**: `test_editor_core.py` (`ImportError: SessionOps`); `test_app_textual.py` / `test_panes.py` /
  `test_diagnostics.py` / `test_config.py` (`AttributeError`, old property paths).

### E.6.4 Post-Migration Measurements (2026-09-23)

| Scope | Result |
|---|---|
| Collection phase | ✅ Interruptions eliminated (`app_features` references at zero, `SessionOps` removed) |
| `pytest tests/ -q` (full) | ✅ exit 0 all green (E1 137 / E2 26 / E3 175, remaining files passing in sync) |
| `pytest tests/ -q --ignore=tests/test_app_textual.py` | ✅ all green (intermediate check while E1 was in progress) |
| `tools.smoke_test run --fail-only` | ✅ 62/62 scenarios, 651/651 checks (45.56s) |
| `pyright yate/ tests/ tools/` | ✅ 0 errors, 0 warnings, 0 informations |
| Remaining | None |

> **2026-09-28 verification re-check** (the table above holds the 2026-09-23 point-in-time values): `pytest tests/`
> collects **1354** cases, exit 0 all green; `test_architecture.py` **20 passed**; `test_panes.py` **15** collected;
> `tools.smoke_test run --fail-only` → **89/89 scenarios, 932/932 checks** (62/62, 651/651 on 2026-09-23);
> `pyright` still 0 diagnostics.
