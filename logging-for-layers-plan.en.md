# Plan: Layered Logging Enhancement (issue IKIN1Z)


> **Implementation status**: ✅ Implemented — 2026-10-05 full audit: documentation self-description is consistent with code artifacts.


Gitee issue [IKIN1Z](https://gitee.com/jermaine/yate/issues/IKIN1Z) requests: following the architecture diagram, add appropriate logging for different layers from top to bottom, **especially the interactions between layers**, to facilitate future debugging.


Infrastructure is ready: the `tracing` service in `yate/logs.py` (L0 leaf, a stdlib `logging` wrapper), disabled by default; when enabled, it writes to `~/.yate/data/logs/yate-YYYYMMDD-HHMMSS-<pid>.log` with format `%(asctime)s %(levelname)-7s %(name)s: %(message)s`. Switch sources: `YATE_TRACE` / `YATE_TRACE_LEVEL` environment variables take priority, with yaterc's `yate_trace` / `yate_trace_level` as fallback, default level DEBUG.


Branch: `enh/logging-for-layers` (worktree `<worktree>`). This branch also carries keybinding fix work (Phase A/B, see the keybinding status document under `.trae`); **this plan only handles logging enhancement and does not modify keybinding-related code paths**.


### Current Inventory (measured after merging master)



Across the repo there are 37 `log.*` calls, distributed across 9 files: **(verified 2026-09-28: the above is a snapshot from when the plan was drafted;

after this plan was implemented there are now approximately 93 calls / 25 files, the "zero logging" gaps such as in app.py have been filled, see §8 Calibration Record for details.)**


| Layer | File | Count | Covered content |
|---|---|---|---|
| L4 | `yate/cli.py` | 4 | startup, rc file, config errors |
| L3 | `yate/editor.py` | 15 | open/close/save tab, quit, LSP/terminal shutdown, unmapped key |
| L3 | `yate/services/extensions.py` | 5 | extension load/unload/failure |
| L0 | `yate/editor_lsp/manager.py` | 6 | server start/stop, failure |
| L0 | `yate/editor_lsp/client.py` | 1 | read loop crash |
| L0 | `yate/keyproto/driver_windows.py` | 2 | Windows chord record |
| L0 | `yate/editor_term/pty_proc.py` | 1 | PTY callback failure |
| L0 | `yate/services/fonts.py`, `trust.py` | 3 | broadcast failure, trust prompt |


**Gaps**: L4 `app.py` zero logging; L3's `actions.py` / `commands.py` / `completion.py` / `prompt_completion.py` / `diagnostics.py` zero logging; **L2 `editor_view/*` entirely zero logging**; L1 `session.py` / `registries.py` / `keymaps/registry.py` zero logging; L0 `editor_core` / `config.py` / `editor_syntax` / workspace zero logging.


## 2. Goals and Non-Goals



**Goals**: A single trace file should be enough to reconstruct an operation chain from top to bottom (keypress → dispatch → state change → persistence/LSP), with uniformly styled records at inter-layer interaction points.


**Non-goals**: Do not change any control flow or behavior; do not build a log viewer inside the TUI (read the log file directly); do not introduce a structured logging library (stdlib `logging` is sufficient); do not touch the `crash` service.


## 3. Design Principles



1. **Pure observation points**: Only add `log = tracing.get_logger(__name__)` and `log.*` statements; do not change function signatures, control flow, or return values.

2. **Style compliance** (python-coding-style.md §4.6): messages use `%` lazy placeholders; **forbidden** `log.*(f"...")`; create the logger once at the top of each module; no print.

3. **Level semantics convention** (consistent throughout the plan):


| Level | Semantics | Example |
|---|---|---|
| `debug` | decision points, state transitions, summary of in/out params at inter-layer calls | "action dispatched: %s", "pane focused: %s" |
| `info` | lifecycle milestones (something that happens once successfully) | "split created", "document attached: %s" |
| `warning` | recoverable failure, degradation, skip | "hover ignored: server not ready" |
| `error`/`exception` | exception paths (follow existing state; already covered, no new level abuse) | — |


4. **Hot-path discipline**: `render()`, per-frame refresh, and full recording of every keypress are strictly forbidden; the keypress chain only records **decision points** (mode switch, keymap miss already covered by `editor.py:699`, completion popup open/close); high-frequency LSP notifications (diagnostics publish) only record a summary (count/version), not the full text.

5. **Dependency direction**: `yate/logs.py` is an L0 leaf; L2/L3/L4 importing downward is compliant, does not touch R2/R3/R4/R11; do not add Protocol, `TYPE_CHECKING`, `Any`.

6. **Message style**: Consistent with the existing style in `cli.py` / `editor.py` — lowercase English short phrase at the start + key parameters (the logger name already carries the module path, so the message does not repeat the module name; in cross-layer scenarios use `from=`/`to=` with the module name as value).


## 4. Architecture Design



### Observation Point Distribution (after addition)


```mermaid

flowchart TD

    subgraph L4["L4 外壳"]
        APP["app.py YateApp<br/>mount/compose/主题切换/事件转发"]
    end

    subgraph L3["L3 调度"]
        ED["editor.py Editor<br/>(已有15条，补 execute_action 入口)"]
        ACT["actions.py ActionRegistry"]
        CMD["commands.py CommandRegistry"]
        CMP["completion.py / prompt_completion.py"]
        DIA["diagnostics.py"]
    end

    subgraph L2["L2 组件"]
        PANES["panes.py PaneHost/PaneManager"]
        CHROME["chrome.py TabBar/Breadcrumbs"]
        EXP["explorer.py ExplorerTree"]
        PBAR["commandline.py CommandInput/PromptBar"]
        TERM["terminal.py TerminalView/Panel"]
        POP["completion.py CompletionPopup"]
    end

    subgraph L1["L1 会话与模型"]
        SES["session.py 窗格树纯操作"]
        REG["registries.py 注册表"]
        KMR["keymaps/registry.py KeymapSet"]
    end

    subgraph L0["L0 叶子"]
        CORE["editor_core buffer/document/search"]
        LSP["editor_lsp client 请求/响应"]
        CFG["config.py 加载结果"]
        SYN["editor_syntax 回退决策"]
    end

    LOGS["logs.py tracing<br/>单文件汇聚 ~/.yate/data/logs/"]


    APP -->|"生命周期/转发"| ED
    ED -->|"execute_action"| ACT
    ED -->|":"命令"| CMD
    ED --> CMP
    LSP -->|"publish 通知"| DIA
    ACT --> SES
    PANES --> SES
    APP & ED & ACT & CMD & CMP & DIA & PANES & CHROME & EXP & PBAR & TERM & POP & SES & REG & KMR & CORE & LSP & CFG & SYN --> LOGS

```


### Expected Log Form of an Operation Chain (using `:w` save as example)


```mermaid

sequenceDiagram
    participant U as 用户
    participant PB as L2 PromptBar
    participant ED as L3 Editor
    participant CMD as L3 CommandRegistry
    participant SES as L1 EditorSession
    participant BUF as L0 TextBuffer


    U->>PB: 提交 ":w"
    PB-->>ED: CommandInput.Submitted<br/>(debug: command submitted: ":w")
    ED->>CMD: execute(":w")<br/>(debug: command executed: "w")
    CMD->>ED: Editor.save_document
    ED->>SES: session.doc.buffer<br/>(debug: save begin: <path>)
    BUF-->>ED: 写盘结果
    ED-->>U: 状态栏反馈
    ED-->>ED: (info: saved: <path> — 已有)

```


### Layered Observation Point Matrix (new)


| Layer | File | Observation point | Level |
|---|---|---|---|
| L4 | `app.py` | App `on_mount` (mode, theme), theme switch, event categories forwarded to Editor (resize/paste and other non-keypress events), `App.quit` | debug/info |
| L3 | `actions.py` | `execute` successful dispatch (action name), registry load (`populate` count) | debug/info |
| L3 | `commands.py` | `execute` entry (command name + arg summary), miss/arg error | debug/warning |
| L3 | `completion.py` | completion flow state machine transitions: request sent/arrived/post-filter count/accept/cancel | debug |
| L3 | `prompt_completion.py` | prompt bar completion candidate source switch | debug |
| L3 | `diagnostics.py` | publish arrival (server, count), cleanup | debug |
| L2 | `panes.py` | `PaneManager`/`PaneHost`: leaf create/destroy, focus transfer, attach/detach | debug/info |
| L2 | `chrome.py` | TabBar activate/close forwarding, Breadcrumbs rebuild | debug |
| L2 | `explorer.py` | tree node expand/select then initiate `open_path` callback | debug |
| L2 | `commandline.py` | CommandInput mode enter/exit, PromptBar submit | debug/info |
| L2 | `terminal.py` | Panel show/hide, View attach/detach PTY | debug/info |
| L2 | `completion.py` (popup) | popup show/hide and trigger reason | debug |
| L1 | `session.py` | document open/close, pane tree operations (split/close/move: caller entry of `replace_node`/`remove_node`), active leaf switch | debug/info |
| L1 | `registries.py` | action/command registration and override (same-name override logs warning) | debug/warning |
| L1 | `keymaps/registry.py` | KeymapSet activation switch | debug |
| L0 | `editor_core/buffer.py` | buffer creation / major change marker (`mark_content_changed` summary of row count change) | debug |
| L0 | `editor_core/search.py` | query initiation and hit count | debug |
| L0 | `config.py` | yaterc file discovery and load completion (source, error count) | info/warning |
| L0 | `editor_lsp/client.py` | request sent (method, id), response/error arrival (method, duration), notify sent | debug |
| L0 | `editor_syntax` | syntax backend fallback decision (tree-sitter → fallback) | debug/info |


> Explicitly **not added**: the render paths of `editor_view/statusbar.py` and `editor_view/editor.py` (per-frame hot path); per-keypress records of `keymaps/vim.py`/`base.py` (decision points already covered at the L3 `handle_key` layer); `logs.py` itself.


## 5. Implementation Steps



### Phase 0 — worktree preparation (2/3 done when this plan was drafted)


1. [x] `git worktree add --track -b enh/logging-for-layers <worktree> origin/enh/logging-for-layers`

2. [x] `git -C <worktree> merge master --no-edit` → merged `108f763` (readonly-option, etc.), zero conflicts.

3. [x] Prepare interpreter in worktree: `.venv` created and `pip install -e .`.

4. [x] Commit this plan document (`docs(plans): draft layered logging plan for issue IKIN1Z`).


Acceptance: baseline `pytest tests/ -q` = **1251 passed, 7 skipped** (first run of `test_new_file_and_folder_from_explorer` was a pilot timing flaky failure; single run passed, full rerun all green).


### Phase A — L4 shell (app.py)



File: `yate/app.py`.

1. Top of module `log = tracing.get_logger(__name__)` (import `yate.logs.tracing`).

2. Observation points: `on_mount` (info: app mounted, mode/theme summary), theme register/switch (debug), `action_quit`-class shell actions (debug), non-routine event forwarding entry (debug, only category names like resize/paste, not full content).


Acceptance: pyright zero diagnostics; with `YATE_TRACE=1` smoke test, `yate.app` records appear in the log.


### Phase B — L3 tables and flow modules



Files: `yate/actions.py`, `yate/commands.py`, `yate/completion.py`, `yate/prompt_completion.py`, `yate/diagnostics.py`; `yate/editor.py` only gets one debug added at the `execute_action` entry ("action: %s"), everything else unchanged.

1. Logger at top of each file; `populate`/`register_commands` load completion each logs one info (count).

2. `execute` channel: entry logs debug (name + arg summary); `commands.py` arg parse failure logs warning.

3. `completion.py` state machine: trigger/fetch/accept/cancel four kinds of transitions each log one debug (with candidate count).

4. `diagnostics.py`: publish arrival logs debug (server name + count).


Acceptance: pyright zero diagnostics; unit tests all green; completion flow smoke (`textual-pilot-smoke` scenario) log chain complete.


### Phase C — L2 components



Files: `yate/editor_view/panes.py`, `chrome.py`, `explorer.py`, `commandline.py`, `terminal.py`, `completion.py`.

1. Logger at top of each file (L2 importing `yate.logs` downward is compliant, does not touch R3).

2. Only record low-frequency events like **construct/mount/focus/show-hide/submit/forward** (matrix section 4), zero changes to render paths.

3. TabBar activate/close callback, Explorer `open_path` callback entry log debug (with target path).


Acceptance: pyright zero diagnostics; 13 architecture test cases all green; Textual pilot smoke normal.


### Phase D — L1 session and model



Files: `yate/session.py`, `yate/registries.py`, `yate/keymaps/registry.py`.

1. `session.py`: open/close document (info/debug), pane tree operation entry (split/close/focus: record leaf count before and after `replace_node`/`remove_node`), active leaf switch (debug).

2. `registries.py`: `register` hitting same-name override logs warning; load count info.

3. `keymaps/registry.py`: KeymapSet switch logs debug.


Acceptance: pyright zero diagnostics; `tests/test_session*.py` all green.


### Phase E — L0 fill-ins



Files: `yate/editor_core/buffer.py`, `search.py`, `yate/config.py`, `yate/editor_lsp/client.py`, `yate/editor_syntax` (at fallback decision).

1. `config.py`: yaterc source and error count (info/warning) — note config.py belongs to the R4 guard surface, only import `yate.logs`, compliant.

2. `buffer.py`: only lifecycle and `mark_content_changed` summary (debug, with row/col counts), **not added** to the per-character write path.

3. `client.py`: `request` sent (method, id) and response/error arrival (method, duration ms) debug; notify high-frequency path only records type, not payload.


Acceptance: pyright zero diagnostics; `test_editor_core.py`, `test_tracing.py` all green.


### Phase F — regression prevention and gate



1. Add guard test (append to `tests/test_architecture.py`): `test_no_fstring_log_calls` — Grep the whole repo for `log\.(debug|info|warning|error|exception|critical)\(f["\']`, fail on hit (guards the §4.6 lazy formatting convention). Before executing, first verify the whole repo has no hits; if any, fix to `%` style first.

2. Gate: `python -m pyright yate/ tests/ tools/` zero diagnostics; `python -m pytest tests/ -q` all green; 14 architecture test cases all green.

3. Smoke (textual-pilot-smoke): drive one "open file → input → `:w` → completion → split → quit" with `YATE_TRACE=1`, read back the log file and verify each layer's records are complete and ordered per the operation chain.

4. Commit strategy: each Phase is an independent commit (`feat(logging): add trace logs to <layer>` / `test(architecture): guard lazy log formatting`), no mixed bag commits.

5. Documentation backfill: record each Phase's measured numbers and deviations in §8 of this document.


## 6. Risks and Mitigations


| Risk | Mitigation |
|---|---|
| Hot-path logging slows rendering/keypress | Matrix explicitly excludes render paths; debug level + lazy `%`; smoke comparison shows no perceptible keypress delay before/after enabling |
| L2 component mistakenly imports upper layer | Only import `yate.logs` (L0); architecture test auto-intercepts |
| Conflict with in-flight keybinding work | This plan does not touch the control flow of `keymaps/vim.py`/`base.py`/`keys.py`/`keyproto`; file-level conflicts handled serially by the main agent per Phase |
| Logs too dense drowning key info | Follow the level semantics table; same point only logs once on state transition, not repeated inside loops |
| Behavior change when test env has no `YATE_TRACE` | Default-off path already has zero output (NullHandler); observation points are pure new statements, no control-flow change |


## 7. Architecture Compliance Self-Check


- [x] Dependency direction all downward (`yate.logs` is L0 leaf), no R1–R11 violations
- [x] No new Protocol / `TYPE_CHECKING` / `Any` / `# type: ignore`
- [x] Observation points are all pure new log statements, no control-flow or function-signature changes
- [x] Zero changes to new keypress paths (R10 not involved)
- [x] pyright strict zero diagnostics, pytest all green, architecture tests all green


## 8. Calibration Record (backfilled after implementation)



Implementation date: 2026-09-26.


### Measured Numbers


| Item | Before plan | After plan |
|---|---|---|
| `log.*` calls / files involved (yate/) | 37 calls / 9 files | 97 calls / 24 files (measured by Grep) |
| pyright strict | 0 diagnostics | 0 diagnostics (re-verified each Phase) |
| pytest | 1251 passed, 7 skipped | **1252 passed, 7 skipped** (+1 guard test) (**verified 2026-09-28: now 1354 collected, exit 0 all green**) |
| architecture test cases | 13 | 14 (added `test_log_calls_use_lazy_percent_formatting`) (**verified 2026-09-28: now 20 cases**, after which guards like R12/R13/T1/T2 were added) |
| `log.*` calls / files involved (yate/) | — | — (**verified 2026-09-28: now ~93 calls / 25 files**, slightly different from the 97/24 figure at that time) |


### Per-Phase Commits


| Phase | commit | Content |
|---|---|---|
| 0 | `970de77` + `548a25c` | plan document + merge master |
| A | `cc24677` | L4 app.py: mount/unmount, theme set and fallback, key fallback, quit via registry |
| B | `f575211` | L3 actions/commands load counts, `run_command` dispatch and miss, `execute_action` miss, completion state machine |
| C | `2a6e712` | L2 panes/chrome/explorer/commandline/terminal |
| D | `4fd005f` | L1 session/registries (override warning)/keymaps select |
| E | `06d99a9` | L0 buffer/search/config/lsp client+manager/tree-sitter fallback |
| F | (this commit) | guard test + documentation backfill |


### Deviations from Plan (with reasons)


1. **`diagnostics.py` got no logging**: investigation found it is a one-shot environment report module for `yate --diag`, with no runtime traffic; placing "LSP publish arrival" in this module in the section 3 matrix was an incorrect assumption. The runtime observation point was moved to `editor_lsp/manager.py::handle_notification` (summary record of uri filename + count).

2. **`prompt_completion.py` got no logging**: a pure-function module (computes candidates per Tab key), no state machine; interaction points are covered by L2 `PromptBar`'s activate/submit logs.

3. **`Editor.execute_action` did not do "log debug on entry"**: it is a hot path for every keypress dispatch (all hjkl etc. pass through it), violating design principle 4; changed to only log **misses** (`action not found: %s`, rare and useful for key-table troubleshooting).

4. **Breadcrumbs rebuild, CompletionPopup widget show/close not logged**: the former is a pure render path; the latter is the same state transition as the L3 controller's popup shown/closed logs (avoid double logging).

5. **LSP response did not implement "duration ms"**: avoided introducing a `_req_times` state table for timing; the time difference between the timestamps of the two log lines `request -> (id=N)` and `response <- (id=N)` is the duration, with zero new state.

6. **The "resize/paste event forwarding" observation point in app.py does not exist**: `app.py` actually has no such handlers; changed to log `on_key` fallback (unconsumed key routing) and `on_unmount`.

7. **Out-of-plan minor items**: `notify()` and server→client request each log one debug, but `textDocument/didChange` (per key) and `publishDiagnostics` (manager-side summary) are explicitly silenced, to avoid high-frequency flooding.


### Smoke Evidence (Phase F.3, temporary script deleted)



`YATE_TRACE=1` + pilot driving "open file → input XYZ → `:w` (real prompt-bar path) → `:split` → quit": 14/14 assertions PASS, 38 records, operation chain complete and readable:


```
23:55:38,631 DEBUG yate.config: yaterc loaded: sources=[] errors=0
23:55:38,651 DEBUG yate.app: theme set: mocha
23:55:38,660 DEBUG yate.session: session open: ...\notes.txt (1 docs)
23:55:38,660 INFO  yate.editor: opened: ...\notes.txt
23:55:38,661 DEBUG yate.editor_view.panes: pane host attached
23:55:38,662 INFO  yate.actions: builtin actions populated: 65
23:55:38,662 INFO  yate.commands: builtin commands registered: 44
23:55:38,700 INFO  yate.app: app mounted: theme=mocha version=0.2.5
23:55:39,044 DEBUG yate.editor_view.commandline: prompt activate: mode=command
23:55:39,217 DEBUG yate.editor_view.commandline: prompt submit: mode=command value='w'
23:55:39,217 DEBUG yate.editor: command: w (args='')
23:55:39,220 INFO  yate.editor: saved: ...\notes.txt
23:55:39,325 DEBUG yate.editor: command: split (args='')
23:55:39,326 INFO  yate.editor_view.panes: pane split (horizontal): new leaf=2 doc=...\notes.txt
23:55:39,401 DEBUG yate.app: quit via registry
23:55:39,402 INFO  yate.editor: quit (force=False)
```
