# plan-b: Unify flow module naming to `*Flows` (flows-rename)



> Parent outline: [overview.md](overview.md) · wave-1 (parallel to plan-a, zero file overlap)

> User decision: flow module naming unified to `*Flows` (Controller is undesirable); the `lsp_sync` semantics are preserved precisely.

> Pure rename, zero behavior change, no new test cases added.



## I. Change list



| Current | Target | Method |

|---|---|---|

| `shell_flow.py::ShellFlow` | `shell_flows.py::ShellFlows` | `git mv` + class rename |

| `overlays.py::OverlayController` | `overlays.py::OverlayFlows` | Class rename (file name unchanged) |

| `completion.py::CompletionController` | `completion.py::CompletionFlows` | Class rename (file name unchanged) |

| `prompt_flows.py::PromptFlows` | Already compliant | Not changed |

| `lsp_sync.py::LspSync` | Semantically accurate | Not changed |



**Member names unchanged**: ed.shell / ed.overlays / ed.completion / ed.prompt_flows (inside Editor,

the type annotations and imports referring to `shell_flow.ShellFlow` are updated accordingly, :54/:68/:280 and `_build_pane_stack`

:226/:237, class annotation region :279-282).



## II. Steps



1. `git mv yate/shell_flow.py yate/shell_flows.py`; rename class `ShellFlow` → `ShellFlows`

   (including docstring self-references); rename classes in overlays.py / completion.py and their docstring self-references.

2. editor.py: update imports (:33 CompletionController, :54 ShellResult unrelated, :68 ShellFlow,

   :54 OverlayController line) and annotations; member assignment names unchanged.

3. tests: `git grep -n "shell_flow\|ShellFlow\|OverlayController\|CompletionController"`

   update each occurrence — the known test_app_textual.py:1937 patch target

   `yate.shell_flow.run_shell` → `yate.shell_flows.run_shell`; docstring mentions

   are corrected as well (the AST test-case docstring exemption does not apply to string patch targets).

4. **Rule synchronization** (architecture-boundaries §VII):

   - architecture-boundaries.md: self-check item "`*Controller` only for flow classes such as

     CompletionController" → "flow modules are named by responsibility: UI flow orchestration always uses

     `*Flows`; sync adapters are named by verb, e.g. `LspSync`; adding new

     `*Controller` is prohibited" (no longer phrased as an "LspSync exception", since sync is also a responsibility name);

     sync the naming-guard line in §VI; fix any remaining `shell_flow`/`Controller` occurrences across the repo.

   - tests/test_architecture.py: UI_FROZEN_FILES `shell_flow` entry → `shell_flows`;

     naming guard `test_no_banned_identifier_names` adds `*Controller` to the banned list

     (after tightening, the whole repo must have 0 hits; the `PaneHost`/`PaneManager`/`LspManager` allowlist is unchanged).

5. Commit: `refactor: unify flow module naming to *Flows`.



## III. Acceptance commands (all must exit with code 0; probe exit code 1 = pass)



```powershell

d:\Programming\yate-editor-refactoring\.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

d:\Programming\yate-editor-refactoring\.venv\Scripts\python.exe -m pytest tests/ -q --cov=yate --cov-fail-under=75

d:\Programming\yate-editor-refactoring\.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q

git grep -n -I "ShellFlow\b\|OverlayController\|CompletionController" -- yate tests tools

Get-ChildItem yate -Filter shell_flow.py   # should not exist

```



## IV. Risks and rollback



| Risk | Mitigation |

|---|---|

| Missed string patch targets | grep dual-pattern fallback; caught by pytest |

| Naming guard tightening causes collateral damage | Before tightening, grep to confirm the repo's only `*Controller` hits are these three classes; negative rehearsal via architecture tests |

| Rollback | Single commit, `git revert` |
