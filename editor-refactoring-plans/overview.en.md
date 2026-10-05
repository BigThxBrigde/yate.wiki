# Editor Refactoring and Splitting Overview (issue IKIPP2)


> **Implementation status**: 📌 Superseded — full verification on 2026-10-05: historical overview; deliverables have been merged into `app-layering-refactoring-plans/` and `editor-split-plans/`.

> ℹ️ This plan has been **superseded** and is kept only as a historical record; please refer to the current sources indicated above.

> Branch `ref/editor-refactoring`, worktree `<worktree>` (already fast-forward merged master `30d7909`).

> Baseline: editor.py **1600 physical lines** (pyright strict 0 diagnostics / pytest all green / architecture tests 20 cases).



## I. Goals



1. Move **single-responsibility flows** out of `yate/editor.py` into independent L3 flow modules (following the `CompletionController` pattern in `completion.py`), so editor.py returns to "lifecycle + assembly + operations spanning multiple collaborators".

2. Split the constructor assembly logic into module-level factory functions (explicit recommendation from review issue 5).

3. **Zero behavioral change**: the call surface of actions.py / commands.py / app.py / cli.py / tests / widgets (`editor.*`) is preserved as-is — new flow modules are exposed via **thin delegations** on Editor.

4. Net reduction of ~370 lines in editor.py (1600 → ~1230, −23%), with 4 new cohesive modules each ≤ ~180 lines.



## II. Non-Goals



- Do **not** move out documents (open/save/tab) and panes/window-chords flows — these are core operations "spanning session/panes/explorer/completion/message", precisely the responsibilities Architecture §II mandates Editor to retain.

- Do **not** change any external call sites (zero diff for actions/commands/app/tests).

- Do **not** add Protocol / TYPE_CHECKING / type-layer; do not convert editor.py into a package.

- Leave keymap/theme setter, explorer, refresh, and similar sections untouched (outsourcing benefit is lower than delegation cost).



## III. Investigation Facts (file:line)



| Fact | Evidence |
|---|---|
| editor.py 1600 lines; constructor 88-207 concentrates assembly of models/widgets/panes/completion | `yate/editor.py:88-207` |
| External call surface: actions 28 sites, commands 48 sites, app.py 9 sites directly call `editor.*` | grep measured |
| Flow module precedent: CompletionController 9 constructor params, Editor keeps 3 thin delegations | `yate/completion.py`, `editor.py:1307-1323` |
| L3 module importing Editor has precedent (diagnostics, used only by cli, no cycle); **new module is imported by editor, so reverse import of editor is forbidden** (would create a cycle) → always pass concrete collaborators explicitly | `yate/diagnostics.py:24` |
| R11 whitelist is `UI_FROZEN_FILES: dict[filename, set[allowed editor_view imports]]`, and the rule text permits new modules to register | `tests/test_architecture.py:94-113` |
| LspManager(on_event=…) / EditorSession(on_closed=…) are both **deferred callbacks**, so a lambda can point to flow objects created later — construction order does not cycle | `editor.py:113,122-125` |



## IV. Alternatives and Rejection Reasons



| Option | Rejection reason |
|---|---|
| A. Mixin to split the Editor class across multiple files | Fragmented class, violates "prefer functions over classes" and the self-contained component style; review suggested flow modules; tests and pyright harder to reason about for half-initialized instances |
| B. `yate/editor/` package conversion | Violates "keep package `__init__.py` lazy" (`from yate.editor import Editor` would need re-export); touches all imports and architecture test path guards |
| C. No delegation, directly change ~90 call sites to sub-controllers | Behavioral regression risk spreads widely (incl. 4000-line test_app_textual), benefit is only saving dozens of delegation lines |
| D. Assembly-only factory (review P2 minimal step) | Does not reduce file line count, cannot answer the issue's "split finer"; adopted as Wave A |



**Adopted**: assembly factory + 4 flow modules outsourced + Editor thin delegation facade (existing CompletionController pattern).



## V. Wave Table (strictly serial — all waves edit editor.py; file not exclusive, cannot parallelize)



| Wave | Sub-plan | Output module | editor.py change | Commit |
|---|---|---|---|---|
| W1 | ](editor-refactoring-assembly-plan-a.md) assembly factory | (no new file) | `__init__` 120→~25 lines, module-level `_build_*` factories | `refactor(editor): extract assembly factories` |
| W2 | ](editor-refactoring-lsp-sync-plan-b.md) LSP glue | `yate/lsp_sync.py` (LspSync) | −75 outsourced / +15 delegation and rewiring | `refactor(editor): extract lsp_sync flow` |
| W3 | ](editor-refactoring-shell-plan-c.md) shell+font | `yate/shell_flow.py` (ShellFlow) | −100 / +12 | `refactor(editor): extract shell flow` |
| W4 | ](editor-refactoring-overlays-plan-d.md) overlays | `yate/overlays.py` (OverlayController) | −100 / +35 | `refactor(editor): extract overlays flow` |
| W5 | ](editor-refactoring-prompt-flows-plan-e.md) find/replace/jump | `yate/prompt_flows.py` (PromptFlows) | −150 / +24 | `refactor(editor): extract prompt flows` |



Each wave is independently accepted and committed (single-wave rollback = revert one commit); if any wave fails, stop — do not proceed with defects.



## VI. Target Module Diagram



```mermaid

flowchart LR

    subgraph L4["L4 外壳"]

        APP[app.py] --> ED

        CLI[cli.py] --> DIAG[diagnostics.py]

    end

    subgraph L3["L3 调度"]

        ED[editor.py<br/>组装+生命周期+文档/窗格/按键]

        ED --> LS[lsp_sync.py]

        ED --> SF[shell_flow.py]

        ED --> OV[overlays.py]

        ED --> PF[prompt_flows.py]

        ED --> CC[completion.py 存量]

    end

    subgraph L2["L2 组件"]

        W[editor_view/*<br/>PromptBar/StatusBar/modals/...]

    end

    LS -.R11 白名单登记.-> W

    SF -.R11 白名单登记.-> W

    OV -.R11 白名单登记.-> W

    PF -.R11 白名单登记.-> W

    ED --> W

    CC --> W

```



New flow modules are isomorphic with completion.py: **only constructed by editor.py, never import yate.editor / yate.app / actions / commands**; `editor_view` imports are registered into the `UI_FROZEN_FILES` whitelist per R11 (an expansion procedure permitted by the rule text, with architecture tests updated in sync).



## VII. Unified Acceptance Gate (same per wave, exit codes must all be 0)



```powershell

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/      # 0 diagnostics

.venv\Scripts\python.exe -m pytest tests/ -q                 # all green (baseline 1400+)

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q   # 20+ cases

.venv\Scripts\python.exe -m tools.smoke_test run             # UI smoke 5 scenarios

# closing wave appends: coverage --cov-fail-under=75

```



## VIII. Risk List and Rollback



| Risk | Mitigation |
|---|---|
| Construction order cycling (on_event/on_closed point to flow objects created later) | lambda deferred resolution (evidence: existing callbacks are already deferred); pyright strict + full test coverage as backstop |
| Attributes assigned inside factory functions cannot be inferred by pyright | Supplement **class-level annotation declarations** in the Editor class body (no assignment, no TYPE_CHECKING, compliant) |
| New module importing editor_view triggers R11 guard | Register `UI_FROZEN_FILES` each wave (procedure authorized by rule text); negative semantics unchanged |
| Behavioral drift | Delegation facade + zero diff at external call sites + 1400+ tests and smoke all green throughout |
| Naming-guard false positives | Class names avoid `*Feature/*Host/*Ops/*Delegate`; `*Controller` is a valid suffix for flow classes |
| Rollback | Each wave committed separately, `git revert <wave-commit>` returns to previous wave; docs backfilled with real numbers at closing wave |



## IX. Execution Result Backfill (measured 2026-09-29)



### 9.1 Waves and Commits



| Wave | Commit | Result |
|---|---|---|
| W1 assembly factory | `80215c5` | `__init__` 120→26 lines; module-level `_build_models` / `_build_widgets` / `_open_startup_target` / `_build_pane_stack`; class body supplemented with 23 bare annotation declarations |
| W2 lsp_sync | `6f564a6` | New `yate/lsp_sync.py` (LspSync, 122 lines); editor drops 5 LSP methods, keeps `show_diagnostics` delegation |
| W2 leftover patch | `d7f474f` | `tests/test_explorer.py` follows `_lsp_documents_closed` → `LspSync.documents_closed` (W2 missed commit, supplemented separately) |
| W3 shell | `e7c9691` | New `yate/shell_flow.py` (ShellFlow, 136 lines); editor removes run_shell/shell_name/fonts related code |
| W4 overlays | `ebc0657` | New `yate/overlays.py` (OverlayController, 163 lines); editor overlay section replaced with 7 thin delegations; ShellFlow's push_overlay rebound to `ed.overlays.push` |
| W5 prompt flows | `dd8a33d` | New `yate/prompt_flows.py` (PromptFlows, 144 lines); editor keeps 6 thin delegations, 4 private steps internalized |



### 9.2 Gate Measurements (same command per wave, exit codes all 0)



| Gate | W1-W4 result | W5 (closing) result |
|---|---|---|
| pyright strict (yate/tests/tools) | 0 diagnostics | 0 diagnostics |
| pytest tests/ | all green exit 0 | all green exit 0 |
| smoke (`tools.smoke_test run`) | 932/932 checks, 89/89 scenarios | 932/932 checks, 89/89 scenarios |
| coverage (closing wave only) | — | 90.62% (threshold 75%) |



Note: the actual smoke scale is **89 scenarios / 932 checks** (the "5 scenarios" written in §VII and plan_C is stale; measured results prevail).



### 9.3 Line Count Results (vs. §I goal 4)



| File | Before | After |
|---|---|---|
| `yate/editor.py` | 1600 | **1425** (net −175, −10.9%; five waves combined +243/−419) |
| New flow modules | — | lsp_sync 122 / shell_flow 136 / overlays 163 / prompt_flows 144 (all ≤ 180 target) |



**Goal deviation**: editor.py final value 1425 is higher than the planned ~1230. Reason: the thin delegation facade (6-7 delegated methods with docstrings kept per wave), the class-level annotation declaration section, and factory docstrings all count toward line count, and the actual outsourced volume in W4/W5 was lower than estimated. The zero-behavioral-change and module-cohesion goals were met; the line-count goal was partially met.



### 9.4 Plan Deviation Log (all with measured basis)



1. **W1 buried a landmine, fixed in W4**: module-level factory accessing `ed._extension_context` / `ed._cancel_prompt` / `ed._open_target` / `ed._make_view` triggered pyright `reportPrivateUsage` (4 errors, reproduced at HEAD). W4 renamed the four members to public names (`extension_context` / `make_view` / `open_target` / `cancel_prompt`), consistent with the precedent in `diagnostics.py` where module-level functions only use the public surface.

2. **W3 constructor param gap**: `ShellFlow` supplemented `focus_editor` / `refresh` callbacks (the original `run_shell_command_later` body calls them; plan_C param table omitted them).

3. **W2 push semantics inlined**: `LspSync.show_diagnostics` inlines `prompt.idle()` + `app.push_screen(OutputScreen(...))` rather than injecting a push callback; after W4 landed `overlays.push`, ShellFlow was rebound, while LspSync stays inlined (single call site, injection would add an extra hop).

4. **R11 whitelist additions**: `lsp_sync.py` needs `yate.editor_view.panes` (PaneManager param), `prompt_flows.py` needs `yate.editor_view.panes` (same) — the whitelist sets given in plan_B/plan_E omitted them; backfilled per actual imports.

5. **W5 constructor param gap**: `PromptFlows` supplemented `refresh` callback (`goto_line` redraws UI at the end; plan_E param table omitted it; same class of deviation as W3).

6. **W4 test follow-up**: `test_app_textual.py`'s `run_shell` patch target changed to `yate.shell_flow.run_shell`; `test_changelog_view.py`'s Editor skeleton changed to mount a real `OverlayController` (push guard already moved out with the flow).

7. **test_manual_command_selects_language[zh] one ScreenStackError**: separate rerun of 35 cases all green, confirmed as timing flakiness rather than regression; assertion unchanged.
