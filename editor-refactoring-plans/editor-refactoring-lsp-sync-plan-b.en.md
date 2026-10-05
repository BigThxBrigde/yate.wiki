# plan_B — lsp_sync Flow Externalization (Wave 2)


> **Implementation status**: ✅ Implemented — verified in full on 2026-10-05: the document's self-description matches the code artifacts.

Move the Editor's LSP glue (worker dispatch / event redraw / diagnostic echo / diagnostic overlay) out into

`yate/lsp_sync.py`. The module name aligns with the existing worker group name `"lsp-sync"` (editor.py:1338 and elsewhere).

This covers the LSP half of the "completion/LSP two blocks" named in review question 5.


## Changed Files (exclusive)

- New `yate/lsp_sync.py`

- `yate/editor.py` (delete original methods + wiring + thin delegation)

- `tests/test_architecture.py` (register new entry in R11 `UI_FROZEN_FILES`)


## Input (externalized methods, editor.py line numbers)

| Method | Line | Destination |
|---|---|---|
| `_lsp_documents_closed` | 1327-1339 | `LspSync.documents_closed` |
| `_lsp_doc_shown_later` | 1341-1349 | `LspSync.doc_shown_later` |
| `_on_lsp_event` | 1351-1359 | `LspSync.on_event` |
| `_update_lsp_echo` | 1361-1377 | `LspSync.update_echo` |
| `show_diagnostics` | 1379-1395 | `LspSync.show_diagnostics` |


## Implementation

1. `LspSync` constructor parameters (all explicit concrete objects/callbacks): `app: App[Any]`, `lsp: LspManager`, `session: EditorSession`, `panes: PaneManager`, `status_bar: StatusBar`, `prompt: PromptBar`, `message: Callable[[str, str], None]`, `mounted: Callable[[], bool]`. Move method bodies line by line, replacing `self.xxx` with the injected collaborators.

2. editor.py wiring (lambda deferred resolution so construction order has no cycle):

   - `_build_models`: `EditorSession(config, on_closed=lambda docs: self.lsp_sync.documents_closed(docs))`;

     `LspManager(..., on_event=lambda ev: self.lsp_sync.on_event(ev))`.

   - The `LspSync` instance is created in `_build_pane_stack` (after panes are ready): `self.lsp_sync = LspSync(...)`.

   - `_refresh_lsp`: `self._lsp_doc_shown_later()` → `self.lsp_sync.doc_shown_later()`;

     `self._update_lsp_echo()` → `self.lsp_sync.update_echo()`.

   - In the original `on_event` callback, `self.status_bar.refresh_status()` / `view.refresh()` are now self-held by LspSync (status_bar/panes already injected).

3. Editor keeps thin delegation (external call surface unchanged):

   - `show_diagnostics` (called at commands.py:284) → `self.lsp_sync.show_diagnostics()`.

   - Keep a 4-line delegation for `_update_lsp_echo` if tests/ references it directly (grep to confirm at implementation time; delete by default and re-wire via `_refresh_lsp`).

4. `tests/test_architecture.py`: `UI_FROZEN_FILES["lsp_sync.py"] = {"yate.editor_view", "yate.editor_view.commandline", "yate.editor_view.statusbar", "yate.editor_view.modals"}` (add one corresponding sentence to the R11 entry in the module docstring).

5. Self-check forbidden items: lsp_sync.py must not import yate.editor / yate.app / actions / commands; logging uses `log = tracing.get_logger(__name__)` (if any logging; the moved body currently has no log calls).


## Output / Acceptance

Unified gate (README §7) exits with code 0 across the board; `grep -n "show_diagnostics" yate/commands.py` shows the call site needs no change; the architecture test is fully green with the new entry.


## Rollback

Single-commit revert.
