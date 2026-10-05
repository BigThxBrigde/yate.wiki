# plan-b: Unify Flow Module Naming to `*Flows` (flows-rename)

> **Implementation status**: ✅ Implemented —— 2026-10-05 full audit: documentation self-statements are consistent with code artifacts.

> User ruling: unify flow module naming as `*Flows` (Controller is unsuitable); the `lsp_sync` semantics are preserved accurately.

> Pure rename, zero behavioral change, no new test cases added.

## I. Change List

| Current | Target | Method |
|---|---|---|
| `shell_flow.py::ShellFlow` | `shell_flows.py::ShellFlows` | `git mv` + class rename |
| `overlays.py::OverlayController` | `overlays.py::OverlayFlows` | class rename (filename unchanged) |
| `completion.py::CompletionController` | `completion.py::CompletionFlows` | class rename (filename unchanged) |
| `prompt_flows.py::PromptFlows` | already compliant | unchanged |
| `lsp_sync.py::LspSync` | semantically accurate | unchanged |

**Member names unchanged**: ed.shell / ed.overlays / ed.completion / ed.prompt_flows (the `shell_flow.ShellFlow` type annotation and import in Editor updated accordingly, :54/:68/:280 and `_build_pane_stack` :226/:237, class annotation region :279-282).

## II. Steps

1. `git mv yate/shell_flow.py yate/shell_flows.py`; class `ShellFlow`→`ShellFlows` (including docstring self-reference); rename classes in overlays.py / completion.py and update docstring self-references.

2. editor.py: imports (:33 CompletionController, :54 ShellResult unrelated, :68 ShellFlow, :54 OverlayController line) and annotation updates; member assignment names unchanged.

3. tests: `git grep -n "shell_flow\|ShellFlow\|OverlayController\|CompletionController"` updated line by line — known test_app_textual.py:1937 patch target `yate.shell_flow.run_shell` → `yate.shell_flows.run_shell`; docstring mentions corrected as well (the AST case docstring exemption does not apply to string patch targets).

4. **Rule sync** (architecture-boundaries §七):

   - architecture-boundaries.md: self-check list "`*Controller` limited to flow classes such as CompletionController" → "flow modules named by responsibility: UI flow orchestration uniformly uses `*Flows`, sync adapters named by verb such as `LspSync`; adding new `*Controller` is prohibited" (no longer phrased as "LspSync exception", since sync is also a responsibility name); §六 naming guard line synced; grep full text for `shell_flow`/`Controller` remnants and correct them.

   - tests/test_architecture.py: UI_FROZEN_FILES `shell_flow` entry → `shell_flows`; naming guard `test_no_banned_identifier_names` adds `*Controller` to the banned list (after tightening, the whole repo must have 0 hits; whitelist `PaneHost`/`PaneManager`/`LspManager` unchanged).

5. Commit: `refactor: unify flow module naming to *Flows`.

## III. Acceptance Commands (all exit code 0; probe exit code 1 = pass)

```powershell

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

.venv\Scripts\python.exe -m pytest tests/ -q --cov=yate --cov-fail-under=75

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q

git grep -n -I "ShellFlow\b\|OverlayController\|CompletionController" -- yate tests tools

Get-ChildItem yate -Filter shell_flow.py   # should not exist

```

## IV. Risks and Rollback

| Risk | Mitigation |
|---|---|
| String patch target missed in rename | dual-pattern grep fallback; pytest catches it |
| Naming guard tightened and causes false hits | before tightening, grep to confirm `*Controller` only appears in these three classes repo-wide; negative rehearsal of architecture test |
| Rollback | single commit `git revert` |
