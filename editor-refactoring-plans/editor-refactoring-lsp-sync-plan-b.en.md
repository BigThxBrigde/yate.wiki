# plan_B — Moving lsp_sync Out of the Flow (Wave 2)



## Goal

Move the Editor's LSP glue (worker dispatch / event repaint / diagnostics echo / diagnostics overlay) out to

`yate/lsp_sync.py`. The module name aligns with the existing worker group name `"lsp-sync"` (editor.py:1338 and elsewhere).

The LSP half of the "completion/LSP two parts" flagged by review issue 5.



## Files to Change (exclusive)

- Create `yate/lsp_sync.py`

- `yate/editor.py` (delete original methods + wiring + thin delegates)

- `tests/test_architecture.py` (register new entry in R11 `UI_FROZEN_FILES`)



## Inputs (methods to move out, editor.py line numbers)

| Method | Lines | Destination |

|---|---|---|

| `_lsp_documents_closed` | 1327-1339 | `LspSync.documents_closed` |

| `_lsp_doc_shown_later` | 1341-1349 | `LspSync.doc_shown_later` |

| `_on_lsp_event` | 1351-1359 | `LspSync.on_event` |

| `_update_lsp_echo` | 1361-1377 | `LspSync.update_echo` |

| `show_diagnostics` | 1379-1395 | `LspSync.show_diagnostics` |



## Implementation

1. `LspSync` constructor parameters (all explicit concrete objects/callbacks): `app: App[Any]`, `lsp: LspManager`,

   `session: EditorSession`, `panes: PaneManager`, `status_bar: StatusBar`,

   `prompt: PromptBar`, `message: Callable[[str, str], None]`,

   `mounted: Callable[[], bool]`. Move method bodies line by line, replacing `self.xxx` with the injected collaborators.

2. editor.py wiring (lambda deferred resolution, no cycle in construction order):

   - `_build_models`: `EditorSession(config, on_closed=lambda docs: self.lsp_sync.documents_closed(docs))`;

     `LspManager(..., on_event=lambda ev: self.lsp_sync.on_event(ev))`.

   - The `LspSync` instance is created in `_build_pane_stack` (after panes are ready): `self.lsp_sync = LspSync(...)`.

   - `_refresh_lsp`: `self._lsp_doc_shown_later()` → `self.lsp_sync.doc_shown_later()`;

     `self._update_lsp_echo()` → `self.lsp_sync.update_echo()`.

   - In the original `on_event` callback, `self.status_bar.refresh_status()` / `view.refresh()` are owned by

     LspSync itself (status_bar/panes already injected).

3. Editor keeps thin delegates (external call surface unchanged):

   - `show_diagnostics` (called at commands.py:284) → `self.lsp_sync.show_diagnostics()`.

   - If `_update_lsp_echo` is referenced directly by tests/, keep the 4-line delegate (grep to confirm during implementation;

     delete by default and rewire via `_refresh_lsp`).

4. `tests/test_architecture.py`: `UI_FROZEN_FILES["lsp_sync.py"] = {"yate.editor_view",

   "yate.editor_view.commandline", "yate.editor_view.statusbar",

   "yate.editor_view.modals"}` (add a matching sentence to the R11 entry in the module docstring).

5. Self-check on prohibitions: lsp_sync.py must not import yate.editor / yate.app / actions / commands;

   logging uses `log = tracing.get_logger(__name__)` (if there is logging; the moved bodies currently have no logging calls).



## Output / Acceptance

Unified gate (README §7) all zero exit codes; `grep -n "show_diagnostics" yate/commands.py`

call site needs no changes; architecture tests including the new entry all green.



## Rollback

Single-commit revert.
