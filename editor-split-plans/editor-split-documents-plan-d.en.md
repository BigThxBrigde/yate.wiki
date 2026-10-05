# plan-d: Extract DocumentFlows (document_flows.py)



> **Implementation status**: ✅ Implemented — 2026-10-05 full verification: the document's self-description is consistent with the code artifacts.

> Pattern: existing L3 flow-module shape — construct with injected concrete collaborators, no upward dependencies.

> Line-number anchors: editor.py 1425→1196 lines after wave-2 (thin delegation removed), measured via grep on 2026-09-29

> Re-verified and updated; member set, call sites, and assembly points are consistent with the original plan, only line numbers shifted.



## I. Responsibilities and Migration List



**Document lifecycle** (editor.py:473-721 + two prompt-item methods), 19 members migrated as a whole:



| Member | Line (measured after wave-2) |

|---|---|

| open_target / _apply_session_readonly | 473-483 / 485-498 |

| activate_doc / _open_document / _open_document_async / open_document | 500-541 |

| open_path / open_path_async / open_path_later | 543-591 |

| new_buffer / show_welcome / close_tab / cycle_tab | 593-652 |

| save_document / prompt_save_as / save_as / _submit_save_as | 654-721 |

| prompt_open / _submit_open (`:e` path prompt, part of open flow) | 1050-1061 |



## II. Constructor Signature and Assembly



```python

DocumentFlows(

    app, session, workspace, panes, lsp,

    explorer_tree,        # editor_view.explorer.ExplorerTree (refresh tree)

    prompt_bar,           # editor_view.commandline.PromptBar (save/open prompt)

    completion,           # CompletionFlows (collapse popup after open/close)

    message, report,      # Callable (report = Editor._report buffered version)

    refresh_ui,           # Callable

    startup_readonly,     # bool (--readonly flag, snapshot at construction)

)

```



Assembly point: end of `_build_pane_stack` (after completion)

`ed.document_flows = DocumentFlows(...)`; add `document_flows: DocumentFlows` to the class annotation area.



**Rule sync** (master plan §六 matrix): document_flows.py imports `yate.editor_view.panes` /

`explorer` / `commandline` → add an entry to UI_FROZEN_FILES in `tests/test_architecture.py`

(following the lsp_sync/prompt_flows precedent); add `document_flows.py` to the L3 list in architecture-boundaries.md §一, and sync R11 whitelist text.



## III. Callers Changed to Direct Calls (grep-driven, assertions semantically unchanged)



- **editor.py**: assembly `_open_startup_target` (:155-166, :158 takes `ed.open_target`) →

  `ed.document_flows.open_target`;

  :141 (explorer_tree open_path injection), :213 (OverlayFlows open_path injection),

  :341 (extension_context open_path) → `ed.document_flows.open_path_later`;

  :898/:916 (open_path/open_path_async within split flow) → `self.document_flows.*`

  (plan-e closes this as injected objects, back-filling the record).

- **actions.py / commands.py**: grep

  `editor\.(open_path|open_document|new_buffer|show_welcome|close_tab|cycle_tab|save_document|save_as|prompt_open|activate_doc|open_target)`

  each occurrence → `editor.document_flows.<same name>`.

- **tests/**: change each occurrence per the same grep list (mainly test_app_textual).

- Old methods on Editor are deleted along with the migration (no forwarding retained).



## IV. Acceptance Commands (exit code 0; probe exit code 1 = pass)



```powershell

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

.venv\Scripts\python.exe -m pytest tests/ -q --cov=yate --cov-fail-under=75

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q

git grep -n -I "editor\.\(open_path\|open_document\|new_buffer\|show_welcome\|close_tab\|cycle_tab\|save_document\|save_as\|prompt_open\|activate_doc\|open_target\)" -- yate tests

```



Also run the full textual-pilot-smoke (covering open/save/close/tab-switch scenarios).



## V. Commit



Single commit: `refactor(editor): extract document lifecycle flows`.



## VI. Risks and Rollback



| Risk | Mitigation |

|---|---|

| Dependency cycle DocumentFlows↔WindowFlows | One-directional: WindowFlows injects concrete DocumentFlows objects; the split path is relayed through editor this wave, closed and back-filled by plan-e |

| `_report` buffered semantics lost | Inject `report=ed._report`, semantics preserved verbatim |

| startup_readonly snapshot timing | Pass value at construction (`--readonly` takes effect only at startup) |

| Rollback | Single commit `git revert` |



## VII. Execution Log (wave-3, 2026-09-29)



**Measured figures**: editor.py 1196 → **989** lines (new document_flows.py 309 lines); pyright 0 diagnostics;

pytest all green cov **90.69%**; architecture tests **20/20**; probe `git grep editor\.(open_path|…)`

exit code 1 (zero residue); smoke **932/932 (89 scenarios)**. Commit: `refactor(editor): extract

document lifecycle flows`.



**Deviations from plan (all with measured basis)**:



1. **Construction timing fix (§II assembly point invalid)**: `_open_startup_target` runs before `_build_pane_stack`

   (PaneManager seeds the first leaf with `ed.session.doc`, editor.py:201-207), so

   DocumentFlows is instead constructed at the **end of `_build_widgets`**; `panes`/`completion` are injected via a second-stage

   `attach_pane_stack(panes, completion)` (end of `_build_pane_stack`, after CompletionFlows).

   Precedent: `PaneManager.attach(host)`.

2. **§II signature adds two Callables `mounted`/`reveal_explorer`**: the original signature missed

   `self.mounted` (5 branch points) and `explorer_visible=True + sync_explorer_visibility()`

   (open_path directory branch); Editor adds a 2-line method `reveal_explorer` (own sidebar state, not a delegation).

3. **ExplorerTree.open_path late-bound**: explorer is constructed before flows, so the original "change :141 to direct injection"

   is invalid — the parameter becomes `Callable[[Path], None] | None = None`, with None

   guards added at call sites :348/:514, and `ed.explorer_tree.open_path = ed.document_flows.open_path_later` inside `_build_widgets`

   (same shape as the window_prefix late-binding in plan-e).

4. **TabBar construction moved later**: `on_activate` binds `document_flows.activate_doc`, so TabBar is constructed

   after flows (compose order unaffected, R9 id unchanged).

5. **extension_context forward lambda**: `open_path`/`save` are consumed during `_build_models`,

   when flows do not yet exist — `lambda path: self.document_flows.open_path_later(path)` /

   `lambda: self.document_flows.save_document()`, same shape as the existing `run_shell` forward reference.

6. **`Editor._report` changed to public `report`**: after migration there are no remaining callers inside editor.py; the only consumer

   is the factory injection (`report=ed._report` triggers pyright reportPrivateUsage); semantics preserved verbatim.

7. **message callback aligned to module convention**: `Callable[[str, str], None]` (same shape as prompt_flows/overlays/

   lsp_sync/shell_flows), the original 1-arg call adds a `"info"` positional argument, semantics unchanged.

8. **Caller list addendum** (§III grep list missed `open_path_later`): commands.py:102 (`:e FILE`),

   test_app_textual.py:4449 (OverlayFlows stub injection), tools/smoke_test/scenarios 7 places

   (files×2 / explorer / stress×2 / regression×2); test_action_table.py recorder stub:

   `FORWARDED_HOOKS` 5 hooks redirect to `document_flows.*` dot paths, `_FLOW_NAMESPACES`

   adds `document_flows` (assertion semantics unchanged).
