# Sub-plan plan-g: Migration of the flows/ Subpackage and Naming Unification (A10 + Review §六)

> Belongs to wave: **wave-3** (non-overlapping with docs-split-plan-c files; can run in parallel; executed by the main agent; depends on all wave-2 acceptance checks passing).

> Executor: **main agent** (modifies `yate/` product source code).

> Source: Review A10 and §六 structural suggestions; Main Plan §四.2 (adopt migration, reject rename-only / reject splitting logs.py).



## I. Inputs



- Migration targets (9 root-level modules → `yate/flows/`): `document_flows.py`, `prompt_flows.py`, `window_flows.py`, `shell_flows.py`, `extension_flows.py`, `completion.py`, `overlays.py`, `lsp_sync.py`, `prompt_completion.py`;

- Naming unification (A10): `completion.py → flows/completion_flows.py`, `overlays.py → flows/overlay_flows.py` (class names `CompletionFlows` / `OverlayFlows` unchanged; file names aligned to `*_flows.py`); `lsp_sync.py` keeps its file name (class `LspSync` uses a verb-based name, which is compliant; the Review §五 self-check list notes "sync adapters use verb-based naming");

- Reference surface measured at 24 sites (Main Plan §四.2):

  - Production imports: `yate/editor.py:31,33,50,57-60,65,66` (10 lines, including the `prompt_completions` function import);

  - Same-layer cross-imports: `window_flows.py:21` (document_flows), `document_flows.py:26` (completion);

  - Documentation/docstring references: `yate/editor_view/diffview.py:68`, `yate/shell_flows.py:6`, `yate/prompt_flows.py:5`, `yate/overlays.py:7`, `yate/lsp_sync.py:7`, `yate/document_flows.py:7,14,220`, `yate/window_flows.py:8`, `yate/editor.py:490`;

  - tests: `test_prompt_completion.py:17`, `test_changelog_view.py:23`, `test_app_textual.py:28,2313` (patch target `yate.shell_flows.run_shell`), `test_explorer.py:31`;

  - tools comments: `tools/smoke_test/scenarios/workspace_nav.py:12`, `screensaver.py:14`;

- Rule synchronization surface: `architecture-boundaries.md` §一 L3 list (`:17-20`), R11 frozen list (`:50-56`), §六 guard description (`:216`); `tests/test_architecture.py` `UI_FROZEN_FILES` (`:114-160`, keys are relative paths under `yate/`).



## II. Exclusive File List



1. New `yate/flows/__init__.py` (**lazy**: docstring only, zero imports)

2. `git mv` 9 modules into `yate/flows/`, with 2 renamed (`completion_flows.py` / `overlay_flows.py`)

3. `yate/editor.py` (10 imports changed to `yate.flows.*`; 1 docstring reference inside)

4. `yate/flows/window_flows.py:21`, `yate/flows/document_flows.py:26` (same-layer cross-imports changed to new paths); docstring references in the other 6 migrated files synced

5. `yate/editor_view/diffview.py:68` (docstring)

6. 4 files under `tests/` (§一 list)

7. 2 comments under `tools/smoke_test/scenarios/`

8. `tests/test_architecture.py` (`UI_FROZEN_FILES` keys changed to `flows/completion_flows.py`, etc.)

9. `.trae/rules/architecture-boundaries.md` (§一 / R11 / §六)



## III. Execution Steps (pure move + import adjustment, zero behavioral change)



1. `git mv` 9 files → `yate/flows/` (2 renamed simultaneously);

2. New `yate/flows/__init__.py`: module docstring stating "L3 flow-module subpackage; `__init__` stays lazy (§三.5), each module imported via its full path";

3. Batch-update all references in the §一 list (12 production sites + 5 tests sites + 2 tools sites + rule and guard surfaces);

4. Migrate the key paths of `UI_FROZEN_FILES` in `test_architecture.py`; confirm that the scan root `yate/*.py` of `test_flow_modules_hold_no_app_handle` is expanded to `yate/*.py` + `yate/flows/*.py` (a top-level flat scan does not cover the subpackage);

5. Change `patch("yate.shell_flows.run_shell", ...)` at `test_app_textual.py:2313` to `yate.flows.shell_flows.run_shell`.



## IV. Testing and Verification Plan



No new behavioral tests (pure move). The existing guard surfaces must be fully green after migration:



- `test_collaborators_keep_widget_coupling_frozen` (R11 frozen surface)

- `test_flow_modules_hold_no_app_handle` (capability injection)

- `test_editor_does_not_import_action_tables` (R5, regression for editor.py changes)



Verification commands (exit code 0):



```powershell

.venv\Scripts\python.exe -m pytest tests/test_architecture.py tests/test_app_textual.py tests/test_explorer.py tests/test_changelog_view.py tests/test_prompt_completion.py -q

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

.venv\Scripts\python.exe -m pytest tests/ -q

Get-ChildItem yate\*.py | Measure-Object   # root .py count should drop to ~15

```



Manual verification: `python -m yate --help` starts normally (CLI path does not touch flows, serves as a smoke baseline); `Get-ChildItem yate\flows\__init__.py` content is docstring only.



## V. Risks and Rollback



- Risk R1 (Main Plan): breakage surface from external imports using paths like `yate.overlays` — the 0.2.9-stage ecosystem is minimal; CHANGELOG breaking-change entry (wave-6).

- Rollback: revert the entire wave as a single commit (`git mv` preserves history, so revert is clean).
