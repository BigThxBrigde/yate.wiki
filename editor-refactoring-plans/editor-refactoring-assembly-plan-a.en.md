# plan_A — Assembly Factory-ization (Wave 1)



## Goal

`Editor.__init__` (editor.py:88-207, 120 lines of concentrated assembly) is split into module-level factory functions, leaving the constructor with only

"parameter reception + sequential calls". Direct implementation of review issue 5.



## Files Changed (Exclusive)

- `yate/editor.py` — this file only



## Implementation

1. Add **class-level annotation declarations** (no assigned values, no TYPE_CHECKING) at the top of the `Editor` class body: `session` /

   `workspace` / `lsp` / `keymaps` / `actions` / `commands` / `extension_api` /

   `extension_loader` / `key_ui` / `prompt_bar` / `tabbar` / `breadcrumbs` /

   `completion_popup` / `terminal_panel` / `explorer_tree` / `status_bar` /

   `sidebar` / `sidebar_head` / `editor_col` / `panes` / `pane_host` / `completion`.

   (Rationale: once attributes are assigned by module-level functions, pyright strict no longer infers instance attributes from assignments inside methods.)

2. Add module-level private factories (signatures all take `ed: Editor` explicitly, no hidden self):

   - `_build_models(ed, keymap: str | None) -> None` — session / workspace / lsp /

     keymaps / registries / extension_api / extension_loader / key_ui (original lines 112-143).

     `on_closed=self._lsp_documents_closed` and `on_event=self._on_lsp_event` stay as-is

     (to be reconnected only in Wave B).

   - `_build_widgets(ed) -> None` — prompt_bar / tabbar / breadcrumbs /

     completion_popup / terminal_panel / explorer_tree / status_bar / three containers

     (original lines 145-174). All callbacks are bound methods of ed, stored but not called during construction — safe.

   - `_build_pane_stack(ed) -> None` — panes / pane_host / completion (original lines 188-207).

3. `__init__` converges to: parameter and state fields (app/config/ext_files/ext_dirs/_mounted/

   _window_pending/startup_readonly/_ext_messages) → `_open_startup_target(ed, target)`

   (original lines 176-185: target opening + empty buffer seeding, extracted into a third factory) → `_build_models` →

   `_build_widgets` → `_build_pane_stack`, about 25 lines in total.

4. Keep the original construction order unchanged (models → widgets → target → panes; the current semantics where target depends on widgets:

   `_open_target` only uses workspace/session, the explorer_visible determination is unchanged).

   During implementation, move lines one by one in the existing order; do not reorder.



## Output / Acceptance

```powershell

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

.venv\Scripts\python.exe -m pytest tests/ -q

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q

.venv\Scripts\python.exe -m tools.smoke_test run

```

- `__init__` ≤ 30 lines; zero diff in the tests/ directory; all 20 architecture test cases green.



## Rollback

This wave is committed separately; `git revert` returns to the baseline.
