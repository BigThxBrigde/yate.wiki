# editor Split Master Plan (editor-split)


> **Implementation status**: ✅ Implemented — 2026-10-05 full verification: document self-description is consistent with code artifacts.

> `ref/editor-refactoring`, merge point `a267b7d` already merged into master: document naming migrated to hyphen +

> rule re-read complete; early master-plan text once recorded post-merge HEAD as `c04d202`, which was actually a clerical error, corrected here).

> Baseline editor.py 1425 lines (HEAD `07004a0` side's five-wave artifacts; master never

> contained these modules; merge auto-took our version, working tree clean).

> User ruling: editor.py is too large and hard to maintain — remove all thin delegate forwarding / thin shells, split by responsibility, single responsibility,

> good extensibility, without breaking boundaries and existing architecture; **flow module naming unified to `*Flows` (Controller is bad,

> lsp_sync semantics preserved accurately)**; architecture rule text updated synchronously with decisions.



## I. Goals



1. **Unify flow module naming**: `OverlayController`→`OverlayFlows`, `CompletionController`→

   `CompletionFlows`, `ShellFlow`→`ShellFlows` (file shell_flow.py→shell_flows.py);

   `prompt_flows.py::PromptFlows`, `lsp_sync.py::LspSync` already conform and stay unchanged; member names

   ed.overlays/ed.completion/ed.shell/ed.prompt_flows unchanged. Naming guard tightened: `*Controller` forbidden repo-wide.

2. **Delete all thin delegates / thin shells on Editor (23)**, callers directly invoke flow modules per architecture §IV line 1

   "1:1 direct call to the specific collaborator's method" (R8 compliant).

3. **Split editor.py by responsibility into 3 single-responsibility L3 flow modules** (`*Flows` form, constructor injection,

   no upward dependency): document_flows (~250 lines for document lifecycle), window_flows (pane commands and

   ctrl+w chord ~139 lines), extension_flows (extension loading/trust/registration ~76 lines).

4. editor.py 1425 → ~800 lines, keeping only: assembly factory, compose/on_mount lifecycle,

   key dispatch core (handle_key/handle_raw_key/execute_action), messages and refresh,

   genuinely cross-collaborator small operations (quit/page/theme/set_filetype/focus, etc.).

5. **Rule synchronization** (architecture-boundaries §VII): each architecture decision wave synchronously updates rule text and

   `tests/test_architecture.py` guards.

6. Zero behavioral change; each wave committed independently, gate fully green before proceeding to next wave.



## II. Non-Goals



- Do not touch handle_key (moving it out requires injecting 15+ collaborators, worse cohesion); do not touch assembly factory `_build_*`

  (`ed: Editor` annotation would form a cross-module cycle); do not touch command_prompt/run_command (`:` dispatch hub),

  theme cluster (R13 mandates Editor triggers), keymap switching, set_filetype, cancel_prompt,

  focus cluster, open_document (public implementation entry, not forwarding).

- Do not add Protocol / TYPE_CHECKING / EventBus; do not build a common type layer.



## III. editor.py Responsibility Inventory (HEAD `07004a0` measured; rename wave does not change line-number structure)



> Note: after wave-2 deleted thin delegates, editor.py went 1425→1196 lines; the line numbers in this table have shifted overall, kept only as historical

> evidence; plan-d/e/f line-number anchors were re-measured via grep on 2026-09-29 and updated.



| Block | Lines | Count | Destination |
|---|---|---|---|
| Assembly factory ×4 | 82-247 | ~166 | Keep (plan-d/e/f update wiring) |
| Lifecycle compose/on_mount/… | 340-405 | ~66 | Keep |
| Messages and refresh | 407-453 | ~47 | Keep |
| **Document lifecycle ×19 methods** | 455-705 | ~250 | **→ plan-d document_flows** |
| Key routing handle_key etc. | 707-860 | ~154 | Keep (core) |
| **Pane commands and ctrl+w chord ×10** | 862-1000 | ~139 | **→ plan-e window_flows** |
| focus cluster | 1002-1026 | ~25 | Keep |
| prompt_open/_submit_open (`:e`) | 1035-1046 | ~12 | → plan-d |
| **Thin delegates 23** | scattered | ~120 | **→ plan-c delete/migrate** |
| page/keymap/theme/set_readonly/set_filetype | 1088-1205 | ~130 | Keep |
| run_command/quit/install_font(deleted) | 1219-1254 | ~36 | first two kept |
| explorer small operations | 1316-1345 | ~30 | Keep |
| **Extension loading/trust/registration** | 1347-1422 | ~76 | **→ plan-f extension_flows** |



Thin delegate 23 evidence: editor.py:1064-1086 (prompt_flows 6), 1056-1062 (shell_prompt→

ShellFlows.open_prompt), 1209-1217 (shell 2), 1242-1244 (install_font), 1258-1274

(completion 3, internal-only calls :546/566/588/615/635/1025/746/760), 1278-1280 (lsp 1),

1284-1314 (overlays 7), 1318-1320 (refresh_explorer, sole caller :1325), 1100-1108

(prompt_completions assembly shell→partial direct bind). External callers: actions.py 12 sites, commands.py

8 sites, tests 19 sites (test_app_textual 14, test_changelog_view 4, test_action_table

recorder).



## IV. Key Timing Constraints (plan-c selection)



`extension_api` is constructed during `_build_models` (:117), `extension_context()` at :324 takes

`self.run_shell_command`; `self.shell` only exists at `_build_pane_stack`, StatusBar

(:153-156) depends on `extension_loader`, forming a construction cycle. **Adopted**:

`run_shell=lambda command, show_output=True: self.shell.run(...)` — consistent with `_build_models`

existing forward-reference convention (:93/:107), constructor injection not a delegate method. **Rejected** zero-lambda direct bind:

would require chain-reordering 4 construction steps, disrupting W1 factory responsibility division.



## V. Wave Table (sub-plan index; c-f all modify editor.py, serial)



| Wave | Sub-plan | Exclusive files | Commit |
|---|---|---|---|
| wave-1 (parallel) | [plan-a](editor-split-docs-plan-a.md) old plan-doc rename migration | `.trae/documents/editor-refactoring_plans/` 6 files | `docs(plans): rename editor refactoring plans to the naming convention` |
| wave-1 (parallel) | [plan-b](editor-split-flows-rename-plan-b.md) unify flow module naming to *Flows | shell_flow.py, completion.py, overlays.py, editor.py, tests/×2, test_architecture.py, architecture-boundaries.md | `refactor: unify flow module naming to *Flows` |
| wave-2 (serial) | [plan-c](editor-split-delegates-plan-c.md) delete all thin delegates / thin shells | editor.py, shell_flows.py, completion.py, actions.py, commands.py, tests/×3, architecture-boundaries.md | `refactor(editor): drop thin delegates and shells, call owners directly` |
| wave-3 (serial) | [plan-d](editor-split-documents-plan-d.md) extract DocumentFlows | editor.py, document_flows.py(new), actions.py, commands.py, tests/×n, test_architecture.py, architecture-boundaries.md | `refactor(editor): extract document lifecycle flows` |
| wave-4 (serial) | [plan-e](editor-split-windows-plan-e.md) extract WindowFlows | editor.py, window_flows.py(new), editor_view/explorer.py, commands.py, tests/×n, tools/smoke_test/scenarios/panes.py, test_architecture.py, architecture-boundaries.md | `refactor(editor): extract window pane flows` |
| wave-5 (serial) | [plan-f](editor-split-extension-flows-plan-f.md) extract ExtensionFlows | editor.py, extension_flows.py(new), cli.py, commands.py, tests/×n, architecture-boundaries.md | `refactor(editor): extract extension startup flows` |
| wave-6 (serial) | Review: code-review-expert playbook, record into `.trae/review/2026-09-29-editor-split.md` cross-linked with master plan; blocker/major → return to this master plan to iterate | review record | `docs(review): record the editor split review` |
| wave-6 (serial) | Wrap-up: main agent full gate → backfill real numbers and deviations → docs commit | overview/plan-* | `docs(plans): backfill editor split results` |



- wave-1 two sub-plan files have zero overlap and can run in parallel (one batch of 2); on dispatch failure / zero output the main agent personally runs serially

  and labels truthfully. **Commit discipline**: each step committed separately, commit only, no push.



## VI. Rule Synchronization Matrix (user ruling: even without breaking architecture, update rule text)



| Wave | architecture-boundaries.md | tests/test_architecture.py |
|---|---|---|
| plan-b | self-check list and §VI naming guard: `*Controller limited to flow classes` → `flow modules named by responsibility (orchestration *Flows / sync LspSync), no new *Controller`; §IV example corrected if it references shell_flow | naming guard tightens *Controller into banned list; UI_FROZEN_FILES `shell_flow`→`shell_flows` |
| plan-c | :149 delete run_shell_command_later example | none (20 cases keep guarding) |
| plan-d | §I L3 list add document_flows; R11 whitelist text synced | UI_FROZEN_FILES add document_flows entry (panes/explorer/commandline) |
| plan-e | §I L3 list add window_flows; R11 synced | UI_FROZEN_FILES add window_flows entry (panes/commandline/explorer) |
| plan-f | §I L3 list add extension_flows | none needed (no editor_view dependency) |



## VII. Structure Before and After Split



```mermaid

flowchart TB

    subgraph before["改造前 editor.py ≈1425 行（8 类职责混杂）"]

        E1[Editor: 组装+文档+窗格+键路由+扩展+委托×23]

    end

    subgraph after["改造后：1 协调者 + 3 新模块，命名统一 *Flows"]

        E2["editor.py ≈800<br/>组装·compose·键路由·消息刷新·小操作"]

        D[document_flows<br/>打开/保存/关闭/换页]

        W[window_flows<br/>split/only/close/resize/ctrl+w]

        X[extension_flows<br/>装载/信任/注册]

        P["既有 5 模块（OverlayFlows/CompletionFlows/<br/>ShellFlows/PromptFlows/LspSync）"]

        E2 --> D & W & X & P

    end

```



Caller direct-call forms: `editor.document_flows.save_document()`,

`editor.window_flows.split_with_path(...)`, `editor.extension_flows.load_startup_services()`,

`editor.prompt_flows.find_prompt(True)`, `editor.overlays.show_help()`,

`editor.shell.open_prompt()`, `editor.completion.request(...)`.



## VIII. Risk List and Rollback



| Risk | Mitigation |
|---|---|
| Construction order (new modules depend on panes/prompt_bar/completion) | Each plan specifies insertion point; pyright strict as backstop |
| Key dispatch regression (R10) | handle_key unchanged, only swap target object; textual-pilot-smoke full run |
| Many test call-site rewrites | Each plan includes grep probe list; assertion semantics unchanged |
| Architecture whitelist omissions | §VI matrix registered wave by wave; architecture test intercepts |
| DocumentFlows↔WindowFlows dependency cycle | One-way: WindowFlows injects DocumentFlows concrete object (R8) |
| Rename wave misses patch strings | grep `shell_flow|OverlayController|CompletionController` as backstop |
| Rollback | Each wave one independent commit `git revert`; waves serial |



## IX. Execution Record (2026-09-29 wrap-up backfill)



**Status: all waves complete, review passed, gate fully green.** Wording convention: line counts uniformly use Python

`splitlines()` total line count (earlier plan-e execution record mistakenly used `Measure-Object -Line`

non-empty-line convention, corrected in plan-e §VIII).



### Wave Artifacts



| Wave | Commit | Artifact |
|---|---|---|
| wave-1a | `9a0f7a8` | old plan-doc rename migration (doc-naming hyphen convention) |
| wave-1b | `e6d32ac` | unify flow module naming to `*Flows` (shell_flow.py→shell_flows.py etc.) |
| wave-2 | `d634079` | delete 23 thin delegates / thin shells, callers direct-call |
| anchor recheck | `1ff34d3` | plan-d/e/f line-number anchors grep measured and written back |
| wave-3 | `0cff320` | **document_flows.py** (353 lines, 19 methods); editor.py 1196→1089 |
| wave-4 | `63717cf` | **window_flows.py** (211 lines, 9 methods + property + chord table); editor.py 1089→958 |
| wave-5 | `d1c1a2c` | **extension_flows.py** (125 lines, load/trust/LSP registration); editor.py 958→882 |
| wave-6 fix | `a4990c2` | review minor #1/#3: DocumentFlows class-body annotations + `_build_pane_stack` docstring |
| wave-6 review | `c0787e5` | review record [`.trae/reviews/2026-09-29-editor-split.md`](../../reviews/2026-09-29-editor-split.md) |



**editor.py: 1425 → 884 lines** (target ~800; the gap is the assembly factory kept plus newly added three-module wiring lines,

belonging to the planned "keep assembly factory" clause, see §I.4).



### Key Implementation Decisions (cross-wave)



- **Assembly-point timing** (plan-d finalized, e/f follow): DocumentFlows constructed at end of `_build_widgets`,

  pane-stack-related collaborators injected in two stages via `attach_pane_stack` (following PaneManager.attach precedent);

  TabBar construction deferred, explorer `open_path` / `window_prefix` late-bound (constructor param

  `| None = None` + call-site guard), `extension_context` forward lambda — all following

  `_build_models` existing forward-reference convention.

- **WindowFlows injects DocumentFlows** one-way dependency (§VIII risk-table contingency landed).

- **ExtensionFlows** returns a warning list rather than writing back to Editor's private buffer (buffer ownership stays with Editor);

  cli/`--diag` discarding return value is behavior-equivalent; zero editor_view dependency, no R11 registration.

- **Rule synchronization**: §I L3 enumeration now contains all 10 flow modules; R11 frozen surface adds

  document_flows / window_flows (panes/explorer/commandline group);

  `UI_FROZEN_FILES` synced with two entity entries; after naming guard tightened, `*Controller` forbidden repo-wide.



### Final Gate (main agent personally ran, all exit codes 0)



| Gate | Result |
|---|---|
| `pyright yate/ tests/ tools/` (strict) | 0 errors / 0 warnings |
| `pytest tests/ -q --cov=yate --cov-fail-under=75` | all green, coverage **90.70%** |
| `pytest tests/test_architecture.py -q` | **20 passed** |
| `python -m tools.smoke_test run` | **932/932 checks, 89/89 scenarios** |
| `python -m yate --diag` | exit code 0, `[extensions]` section normal |



### Review Conclusion



0 blocker / 0 major / 3 minor (2 fixed on the spot in `a4990c2`, 1 kept at info level) —

**passed, can merge**. See review record

[`.trae/reviews/2026-09-29-editor-split.md`](../../reviews/2026-09-29-editor-split.md).



### Deviation Summary (each sub-plan §VIII recorded in detail)



1. Line-number anchors drifted across waves: grep measured and rechecked before each wave's work, `1ff34d3` unified write-back once.

2. plan-d/e assembly points changed to two-stage injection + late-binding (original plan's single assembly point couldn't satisfy construction timing).

3. `Editor._report` changed to public `report` (DocumentFlows injection point needs it public/injectable).

4. editor.py target ~800 lines actually 884: assembly factory kept per plan and new wiring lines added, not out of scope.
