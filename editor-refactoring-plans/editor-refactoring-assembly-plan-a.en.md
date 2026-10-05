# plan_A — Assembly Factory-ization (Wave 1)

> **Implementation status**: ✅ Implemented — 2026-10-05 full verification: documentation self-statement is consistent with code artifacts.

`Editor.__init__` (editor.py:88-207, 120 lines of centralized assembly) is split into module-level factory functions; the constructor retains only

"parameter reception + sequential calls". Direct implementation of review issue 5.

## Changed Files (exclusive)

- `yate/editor.py` —— only this single file

## Implementation

1. Add **class-level annotation declarations** at the top of the `Editor` class body (no assigned values, no TYPE_CHECKING): `session` /

   `workspace` / `lsp` / `keymaps` / `actions` / `commands` / `extension_api` /

   `extension_loader` / `key_ui` / `prompt_bar` / `tabbar` / `breadcrumbs` /

   `completion_popup` / `terminal_panel` / `explorer_tree` / `status_bar` /

   `sidebar` / `sidebar_head` / `editor_col` / `panes` / `pane_host` / `completion`.

   (Reason: after attributes are assigned by module-level functions, pyright strict no longer infers instance attributes from assignments inside functions.)

2. Add module-level private factories (signatures uniformly take `ed: Editor` passed explicitly, not using hidden self):

   - `_build_models(ed, keymap: str | None) -> None` — session / workspace / lsp /

     keymaps / registries / extension_api / extension_loader / key_ui (originally lines 112-143).

     `on_closed=self._lsp_documents_closed`, `on_event=self._on_lsp_event` remain as-is

     (re-wiring deferred to Wave B).

   - `_build_widgets(ed) -> None` — prompt_bar / tabbar / breadcrumbs /

     completion_popup / terminal_panel / explorer_tree / status_bar / three containers

     (originally lines 145-174). Callbacks are all bound methods of ed; only stored, not invoked, at construction time — safe.

   - `_build_pane_stack(ed) -> None` — panes / pane_host / completion (originally lines 188-207).

3. `__init__` is reduced to: parameters and state fields (app/config/ext_files/ext_dirs/_mounted/

   _window_pending/startup_readonly/_ext_messages) → `_open_startup_target(ed, target)`

   (originally lines 176-185 target opening + empty buffer seeding, extracted as the third factory) → `_build_models` →

   `_build_widgets` → `_build_pane_stack`, about 25 lines total.

4. Keep the original construction order unchanged (models → widgets → target → panes; the target depends on the post-widgets

   current semantics: `_open_target` only uses workspace/session, explorer_visible determination unchanged).

   When implementing, move line by line in the existing order — do not reorder.

## Output / Acceptance

```powershell

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

.venv\Scripts\python.exe -m pytest tests/ -q

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q

.venv\Scripts\python.exe -m tools.smoke_test run

```

- `__init__` ≤ 30 lines; tests/ directory zero diff; architecture tests 20 cases all green.

## Rollback

This wave is committed separately; `git revert` returns to baseline.
