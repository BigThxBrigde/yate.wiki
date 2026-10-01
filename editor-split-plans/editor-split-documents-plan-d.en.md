# plan-d: Extract DocumentFlows (document_flows.py)

> Parent outline: [overview.md](overview.md) · wave-3 (serial, modifies editor.py)

> Pattern: existing L3 flow module shape — concrete collaborators injected via constructor, no upward dependency.

> Line-number anchors: after wave-2 (thin-delegate removal) editor.py 1425→1196 lines, measured by grep on 2026-09-29

> Reviewed and updated; member set, call sites, and assembly point match the original plan, only line numbers shifted.

## I. Responsibilities and Migration List

**Document lifecycle** (editor.py:473-721 + two prompt methods), 19 members migrated as a whole:

| Member | Line numbers (measured after wave-2) |
|---|---|
| open_target / _apply_session_readonly | 473-483 / 485-498 |
| activate_doc / _open_document / _open_document_async / open_document | 500-541 |
| open_path / open_path_async / open_path_later | 543-591 |
| new_buffer / show_welcome / close_tab / cycle_tab | 593-652 |
| save_document / prompt_save_as / save_as / _submit_save_as | 654-721 |
| prompt_open / _submit_open (`:e` path prompt, part of the open flow) | 1050-1061 |

## II. Constructor Signature and Assembly

```python

DocumentFlows(

    app, session, workspace, panes, lsp,

    explorer_tree,        # editor_view.explorer.ExplorerTree (refresh tree)

    prompt_bar,           # editor_view.commandline.PromptBar (save/open prompt)

    completion,           # CompletionFlows (dismiss popup after open/close)

    message, report,      # Callable (report = Editor._report buffered version)

    refresh_ui,           # Callable

    startup_readonly,     # bool (--readonly flag, snapshot at construction time)

)

```

Assembly point: tail of `_build_pane_stack` (after completion)

`ed.document_flows = DocumentFlows(...)`; add `document_flows: DocumentFlows` to the class annotation section.

**Rule sync** (outline §VI matrix): document_flows.py imports `yate.editor_view.panes` /
`explorer` / `commandline` → add entries to UI_FROZEN_FILES in `tests/test_architecture.py`
(same precedent as lsp_sync/prompt_flows); add `document_flows.py` to the L3 list in architecture-boundaries.md §I, and sync the R11 whitelist text.

## III. Callers Switched to Direct Calls (grep-driven, assert semantics unchanged)

- **editor.py**: assembly `_open_startup_target` (:155-166, :158 reads `ed.open_target`) →
  `ed.document_flows.open_target`;
  :141 (explorer_tree open_path injection), :213 (OverlayFlows open_path injection),
  :341 (extension_context open_path) → `ed.document_flows.open_path_later`;
  :898/:916 (open_path/open_path_async inside the split flow) → `self.document_flows.*`
  (plan-e consolidates into an injected object; record backfill).

- **actions.py / commands.py**: grep
  `editor\.(open_path|open_document|new_buffer|show_welcome|close_tab|cycle_tab|save_document|save_as|prompt_open|activate_doc|open_target)`
  and change each occurrence → `editor.document_flows.<same name>`.

- **tests/**: change each occurrence from the same grep list (test_app_textual mainly).

- Old methods on Editor are **deleted** along with the migration (no forwarding kept).

## IV. Acceptance Commands (exit code 0; probe exit code 1 = pass)

```powershell

d:\Programming\yate-editor-refactoring\.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

d:\Programming\yate-editor-refactoring\.venv\Scripts\python.exe -m pytest tests/ -q --cov=yate --cov-fail-under=75

d:\Programming\yate-editor-refactoring\.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q

git grep -n -I "editor\.\(open_path\|open_document\|new_buffer\|show_welcome\|close_tab\|cycle_tab\|save_document\|save_as\|prompt_open\|activate_doc\|open_target\)" -- yate tests

```

Also run the full textual-pilot-smoke suite (covers open/save/close/tab-switch scenarios).

## V. Commit

Single commit: `refactor(editor): extract document lifecycle flows`.

## VI. Risks and Rollback

| Risk | Mitigation |
|---|---|
| Dependency cycle DocumentFlows↔WindowFlows | One-directional: WindowFlows gets the concrete DocumentFlows object injected; the split path is routed through editor this wave, plan-e consolidates it and backfills the record |
| `_report` buffering semantics lost | Inject `report=ed._report`, semantics preserved verbatim |
| startup_readonly snapshot timing | Passed by value at construction time (`--readonly` only takes effect during startup) |
| Rollback | Single commit, `git revert` |

## VII. Execution Record (wave-3, 2026-09-29)

**Measured numbers**: editor.py 1196 → **989** lines (new document_flows.py 309 lines); pyright 0 diagnostics;
pytest all green, cov **90.69%**; architecture tests **20/20**; probe `git grep editor\.(open_path|…)`
exit code 1 (zero residue); smoke **932/932 (89 scenarios)**. Commit: `refactor(editor): extract
document lifecycle flows`.

**Deviations from plan (all backed by measured evidence)**:

1. **Construction ordering corrected (§II assembly point does not hold)**: `_open_startup_target` runs
   before `_build_pane_stack` (PaneManager seeds the first leaf with `ed.session.doc`, editor.py:201-207), so
   DocumentFlows is instead constructed at the **tail of `_build_widgets`**; `panes`/`completion` are injected
   via a two-stage `attach_pane_stack(panes, completion)` (tail of `_build_pane_stack`, after CompletionFlows).
   Precedent: `PaneManager.attach(host)`.

2. **§II signature gains two Callables: `mounted`/`reveal_explorer`**: the original signature missed
   `self.mounted` (5 branch sites) and `explorer_visible=True + sync_explorer_visibility()`
   (open_path directory branch); Editor gains a 2-line method `reveal_explorer` (own sidebar state, not a delegate).

3. **ExplorerTree.open_path late binding**: explorer is constructed before flows, so the original
   ":141 change injection directly" does not hold — the parameter becomes `Callable[[Path], None] | None = None`,
   None guards are added at call sites :348/:514, and inside `_build_widgets`
   `ed.explorer_tree.open_path = ed.document_flows.open_path_later`
   (same pattern as plan-e's window_prefix late binding).

4. **TabBar construction moved later**: `on_activate` binds `document_flows.activate_doc`, so TabBar is
   constructed after flows (compose order unaffected, R9 ids unchanged).

5. **extension_context forward lambda**: `open_path`/`save` are consumed during `_build_models`, when
   flows does not exist yet — `lambda path: self.document_flows.open_path_later(path)` /
   `lambda: self.document_flows.save_document()`, same pattern as the existing `run_shell` forward reference.

6. **`Editor._report` made public as `report`**: after migration no callers remain inside editor.py; the only
   consumer is the factory injection (`report=ed._report` triggers pyright reportPrivateUsage); semantics preserved verbatim.

7. **message callback aligned to module convention**: `Callable[[str, str], None]` (same shape as prompt_flows/overlays/
   lsp_sync/shell_flows); the original 1-arg call gains the `"info"` positional argument, semantics unchanged.

8. **Caller list supplement** (§III grep list omitted `open_path_later`): commands.py:102 (`:e FILE`),
   test_app_textual.py:4449 (OverlayFlows stub injection), 7 places in tools/smoke_test/scenarios
   (files×2 / explorer / stress×2 / regression×2); the recorder stub in test_action_table.py:
   `FORWARDED_HOOKS` 5 hooks changed to `document_flows.*` dotted paths, `_FLOW_NAMESPACES`
   gains `document_flows` (asserting semantics unchanged).
