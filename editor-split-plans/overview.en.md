# editor Split Master Plan (editor-split)

> Follow-up task: reuse worktree `D:\Programming\yate-editor-refactoring` (branch

> `ref/editor-refactoring`, merge base `a267b7d` already merged into master: doc naming migrated to hyphens +

> rule re-read complete; the overview's early text recorded post-merge HEAD as `c04d202`, which was a typo — corrected here).

> Baseline editor.py is 1425 lines (five waves of artifacts on the HEAD `07004a0` side; master never

> contained these modules; the merge automatically took our version, working tree clean).

> User ruling: editor.py is too large to maintain — remove all thin delegate forwarders/thin shells, split by responsibility, single responsibility and

> good extensibility, without breaking boundaries or the existing architecture; **flow module naming unified as `*Flows` (Controller is bad,

> lsp_sync semantics preserved accurately)**; architecture rule text updated in sync with decisions.

## I. Goals

1. **Unify flow module naming**: `OverlayController`→`OverlayFlows`, `CompletionController`→

   `CompletionFlows`, `ShellFlow`→`ShellFlows` (file shell_flow.py→shell_flows.py);

   `prompt_flows.py::PromptFlows` and `lsp_sync.py::LspSync` already conform and stay unchanged; member names

   ed.overlays/ed.completion/ed.shell/ed.prompt_flows unchanged. Naming guard tightened: `*Controller`

   banned repo-wide.

2. **Delete all 23 thin delegates/thin shells on Editor**, with callers calling flow modules directly per architecture §IV line 1

   "1:1 direct calls to concrete collaborator methods" (R8 compliant).

3. **Split editor.py by responsibility into 3 single-responsibility L3 flow modules** (`*Flows` form, constructor injection,

   no upward dependency): document_flows (document lifecycle ~250 lines), window_flows (pane commands and

   ctrl+w chord ~139 lines), extension_flows (extension loading/trust/registration ~76 lines).

4. editor.py 1425 → ~800 lines, keeping only: assembly factories, compose/on_mount lifecycle,

   key dispatch core (handle_key/handle_raw_key/execute_action), messages and refresh,

   genuinely cross-collaborator small operations (quit/page/theme/set_filetype/focus etc.).

5. **Rule sync** (architecture-boundaries §VII): each architecture decision wave updates the rule text and

   `tests/test_architecture.py` guard in sync.

6. Zero behavior change; each wave committed independently, next wave only after gates are all green.

## II. Non-Goals

- Do not touch handle_key (moving it out requires injecting 15+ collaborators, worse cohesion); do not touch assembly factories `_build_*`

  (`ed: Editor` annotation creates a cross-module cycle); do not touch command_prompt/run_command (`:` dispatch hub),

  theme cluster (R13 mandates Editor triggering), keymap switching, set_filetype, cancel_prompt,

  focus cluster, open_document (public implementation entry, not a forwarder).

- No new Protocol / TYPE_CHECKING / EventBus; no public type layer.

## III. editor.py Responsibility Inventory (measured at HEAD `07004a0`; rename wave does not change line-number structure)

> Note: after wave-2 deletes thin delegates, editor.py goes 1425→1196 lines; the line numbers in this table have shifted overall and are kept only as historical

> evidence; the line-number anchors in plan-d/e/f were re-verified by live grep on 2026-09-29 and updated.

| Block | Lines | Count | Destination |

|---|---|---|---|

| Assembly factories ×4 | 82-247 | ~166 | Keep (plan-d/e/f update wiring) |

| Lifecycle compose/on_mount/… | 340-405 | ~66 | Keep |

| Messages and refresh | 407-453 | ~47 | Keep |

| **Document lifecycle ×19 methods** | 455-705 | ~250 | **→ plan-d document_flows** |

| Key routing handle_key etc. | 707-860 | ~154 | Keep (core) |

| **Pane commands and ctrl+w chord ×10** | 862-1000 | ~139 | **→ plan-e window_flows** |

| focus cluster | 1002-1026 | ~25 | Keep |

| prompt_open/_submit_open (`:e`) | 1035-1046 | ~12 | → plan-d |

| **23 thin delegates** | scattered | ~120 | **→ plan-c delete/migrate** |

| page/keymap/theme/set_readonly/set_filetype | 1088-1205 | ~130 | Keep |

| run_command/quit/install_font(delete) | 1219-1254 | ~36 | First two kept |

| explorer small operations | 1316-1345 | ~30 | Keep |

| **Extension loading/trust/registration** | 1347-1422 | ~76 | **→ plan-f extension_flows** |

Evidence for the 23 thin delegates: editor.py:1064-1086 (prompt_flows 6), 1056-1062 (shell_prompt→

ShellFlows.open_prompt), 1209-1217 (shell 2), 1242-1244 (install_font), 1258-1274

(completion 3, internal calls only :546/566/588/615/635/1025/746/760), 1278-1280 (lsp 1),

1284-1314 (overlays 7), 1318-1320 (refresh_explorer, sole caller :1325), 1100-1108

(prompt_completions assembly shell → partial direct binding). External callers: actions.py 12 sites, commands.py

8 sites, tests 19 sites (test_app_textual 14, test_changelog_view 4, test_action_table

recorder).

## IV. Key Ordering Constraints (plan-c decision)

`extension_api` is constructed during `_build_models` (:117), `extension_context()` grabs

`self.run_shell_command` at :324; `self.shell` only exists by `_build_pane_stack`, and StatusBar

(:153-156) depends on `extension_loader`, forming a construction cycle. **Adopted**:

`run_shell=lambda command, show_output=True: self.shell.run(...)` — consistent with the existing forward-reference convention in `_build_models`

(:93/:107); constructor injection is not a delegate method. **Rejected** zero-lambda direct binding:

it would require chained reordering of 4 construction steps, disrupting the W1 factory responsibility split.

## V. Wave Table (sub-plan index; c-f all modify editor.py, serial)

| Wave | Sub-plan | Exclusive files | Commit |

|---|---|---|---|

| wave-1 (parallel) | [plan-a](editor-split-docs-plan-a.md) old plan doc rename migration | `.trae/documents/editor-refactoring_plans/` 6 files | `docs(plans): rename editor refactoring plans to the naming convention` |

| wave-1 (parallel) | [plan-b](editor-split-flows-rename-plan-b.md) unify flow modules as *Flows | shell_flow.py, completion.py, overlays.py, editor.py, tests/×2, test_architecture.py, architecture-boundaries.md | `refactor: unify flow module naming to *Flows` |

| wave-2 (serial) | [plan-c](editor-split-delegates-plan-c.md) delete all thin delegates/shells | editor.py, shell_flows.py, completion.py, actions.py, commands.py, tests/×3, architecture-boundaries.md | `refactor(editor): drop thin delegates and shells, call owners directly` |

| wave-3 (serial) | [plan-d](editor-split-documents-plan-d.md) extract DocumentFlows | editor.py, document_flows.py(new), actions.py, commands.py, tests/×n, test_architecture.py, architecture-boundaries.md | `refactor(editor): extract document lifecycle flows` |

| wave-4 (serial) | [plan-e](editor-split-windows-plan-e.md) extract WindowFlows | editor.py, window_flows.py(new), editor_view/explorer.py, commands.py, tests/×n, tools/smoke_test/scenarios/panes.py, test_architecture.py, architecture-boundaries.md | `refactor(editor): extract window pane flows` |

| wave-5 (serial) | [plan-f](editor-split-extension-flows-plan-f.md) extract ExtensionFlows | editor.py, extension_flows.py(new), cli.py, commands.py, tests/×n, architecture-boundaries.md | `refactor(editor): extract extension startup flows` |

| wave-6 (serial) | Review: code-review-expert playbook, record written to `.trae/review/2026-09-29-editor-split.md` cross-linked with the overview; blocker/major → iterate back to this overview | Review record | `docs(review): record the editor split review` |

| wave-6 (serial) | Wrap-up: lead agent runs full gates → backfill real numbers and deviations → docs commit | overview/plan-* | `docs(plans): backfill editor split results` |

- The two wave-1 sub-plans have zero file overlap and can run in parallel (batch of 2); if dispatch fails or yields nothing, the lead agent executes

  them serially in person and annotates honestly. **Commit discipline**: commit each step separately, commit only, do not push.

## VI. Rule Sync Matrix (user ruling: update rule text even if architecture is not broken)

| Wave | architecture-boundaries.md | tests/test_architecture.py |

|---|---|---|

| plan-b | Self-check list and §VI naming guard: `*Controller limited to flow classes` → `flow modules named by responsibility (orchestration *Flows / sync LspSync), no new *Controller`; fix §IV examples if they reference shell_flow | Naming guard tightened to put *Controller on the banned list; UI_FROZEN_FILES `shell_flow`→`shell_flows` |

| plan-c | :149 remove run_shell_command_later example | None (20 cases continue to guard) |

| plan-d | §I L3 list adds document_flows; R11 allowlist text synced | UI_FROZEN_FILES adds document_flows entry (panes/explorer/commandline) |

| plan-e | §I L3 list adds window_flows; R11 synced | UI_FROZEN_FILES adds window_flows entry (panes/commandline/explorer) |

| plan-f | §I L3 list adds extension_flows | Not needed (no editor_view dependency) |

## VII. Structure Before and After the Split

```mermaid

flowchart TB

    subgraph before["Before refactor: editor.py ≈1425 lines (8 responsibility categories mixed)"]

        E1[Editor: assembly+documents+panes+key routing+extensions+delegates×23]

    end

    subgraph after["After refactor: 1 coordinator + 3 new modules, naming unified as *Flows"]

        E2["editor.py ≈800<br/>assembly·compose·key routing·message refresh·small ops"]

        D[document_flows<br/>open/save/close/page switch]

        W[window_flows<br/>split/only/close/resize/ctrl+w]

        X[extension_flows<br/>loading/trust/registration]

        P["existing 5 modules (OverlayFlows/CompletionFlows/<br/>ShellFlows/PromptFlows/LspSync)"]

        E2 --> D & W & X & P

    end

```

Caller direct-call form: `editor.document_flows.save_document()`,

`editor.window_flows.split_with_path(...)`, `editor.extension_flows.load_startup_services()`,

`editor.prompt_flows.find_prompt(True)`, `editor.overlays.show_help()`,

`editor.shell.open_prompt()`, `editor.completion.request(...)`.

## VIII. Risk List and Rollback

| Risk | Mitigation |

|---|---|

| Construction order (new modules depend on panes/prompt_bar/completion) | Each plan specifies the insertion point; pyright strict as backstop |

| Key dispatch regression (R10) | handle_key untouched, only target object swapped; textual-pilot-smoke full run |

| Many test call sites rewritten | Each plan includes a grep probe list; assertion semantics unchanged |

| Architecture allowlist omissions | §VI matrix registered per wave; architecture tests intercept |

| DocumentFlows↔WindowFlows dependency cycle | One-way: WindowFlows injects the concrete DocumentFlows object (R8) |

| Rename wave missing patch strings | grep `shell_flow|OverlayController|CompletionController` as backstop |

| Rollback | Each wave is one independent commit, `git revert`; waves serial |

## IX. Execution Record (backfilled 2026-09-29 at wrap-up)

**Status: all waves complete, review passed, gates all green.** Wording convention: line counts are always Python

`splitlines()` total lines (the plan-e execution record previously misused the `Measure-Object -Line`

non-empty-line measure, corrected in plan-e §VIII).

### Wave Artifacts

| Wave | Commit | Artifact |

|---|---|---|

| wave-1a | `9a0f7a8` | Old plan doc rename migration (doc-naming hyphen convention) |

| wave-1b | `e6d32ac` | Flow modules unified as `*Flows` (shell_flow.py→shell_flows.py etc.) |

| wave-2 | `d634079` | Deleted 23 thin delegates/shells, callers call directly |

| Anchor re-verification | `1ff34d3` | plan-d/e/f line-number anchors re-verified by live grep and written back |

| wave-3 | `0cff320` | **document_flows.py** (353 lines, 19 methods); editor.py 1196→1089 |

| wave-4 | `63717cf` | **window_flows.py** (211 lines, 9 methods + property + chord table); editor.py 1089→958 |

| wave-5 | `d1c1a2c` | **extension_flows.py** (125 lines, loading/trust/LSP registration); editor.py 958→882 |

| wave-6 fixes | `a4990c2` | Review minor #1/#3: DocumentFlows class-body annotation + `_build_pane_stack` docstring |

| wave-6 review | `c0787e5` | Review record [`.trae/reviews/2026-09-29-editor-split.md`](../../reviews/2026-09-29-editor-split.md) |

**editor.py: 1425 → 884 lines** (target ~800; the difference is the assembly factory kept plus three new module assembly lines,

which falls under the planned "keep assembly factory" clause, see §I.4).

### Key Implementation Decisions (cross-wave)

- **Assembly point ordering** (decided in plan-d, followed by e/f): DocumentFlows constructed at the end of `_build_widgets`,

  pane-stack-related collaborators injected in a second stage via `attach_pane_stack` (following the PaneManager.attach precedent);

  TabBar construction moved later, explorer `open_path` / `window_prefix` attached late (constructor parameter

  `| None = None` + call-site guard), `extension_context` forward lambda — all following the

  existing forward-reference convention of `_build_models`.

- **WindowFlows injects DocumentFlows** as a one-way dependency (§VIII risk table contingency implemented).

- **ExtensionFlows** returns a warning list instead of writing back into Editor's private buffer (buffer ownership stays with Editor);

  cli/`--diag` discarding the return value is behaviorally equivalent; zero editor_view dependency, no R11 registration.

- **Rule sync**: §I L3 enumeration now contains all 10 flow modules; R11 frozen surface adds

  document_flows / window_flows (panes/explorer/commandline group);

  `UI_FROZEN_FILES` synced with two entity entries; after the naming guard was tightened, `*Controller` is banned repo-wide.

### Final Verification Gates (run personally by the lead agent, all exit codes 0)

| Gate | Result |

|---|---|

| `pyright yate/ tests/ tools/` (strict) | 0 errors / 0 warnings |

| `pytest tests/ -q --cov=yate --cov-fail-under=75` | All green, coverage **90.70%** |

| `pytest tests/test_architecture.py -q` | **20 passed** |

| `python -m tools.smoke_test run` | **932/932 checks, 89/89 scenarios** |

| `python -m yate --diag` | Exit code 0, `[extensions]` section normal |

### Review Conclusion

0 blocker / 0 major / 3 minor (2 fixed on the spot in `a4990c2`, 1 informational retained) —

**passed, mergeable**. See the review record

[`.trae/reviews/2026-09-29-editor-split.md`](../../reviews/2026-09-29-editor-split.md).

### Deviation Summary (detailed in each sub-plan §VIII)

1. Line-number anchors drift across waves: re-verified by live grep before each wave, written back once in `1ff34d3`.

2. plan-d/e assembly points changed to two-stage injection + late attach (the originally planned single assembly point could not satisfy construction ordering).

3. `Editor._report` made public as `report` (DocumentFlows injection point needs to be public and injectable).

4. editor.py target ~800 lines vs actual 884: the assembly factory was kept per plan and gained new assembly lines — not scope creep.
