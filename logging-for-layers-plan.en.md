# Plan: Layered Logging Enhancement (issue IKIN1Z)

> **Implementation status**: ✅ Implemented — 2026-10-05 full reconciliation: documentation self-description matches code artifacts.

Gitee issue [IKIN1Z](https://gitee.com/jermaine/yate/issues/IKIN1Z) requests: following the architecture diagram, add appropriate logging for the different layers top-down, **especially the interactions between layers**, to facilitate future debugging.

Infrastructure is ready: the `tracing` service in `yate/logs.py` (L0 leaf, a stdlib `logging` wrapper), disabled by default; when enabled it writes to `~/.yate/data/logs/yate-YYYYMMDD-HHMMSS-<pid>.log`, format `%(asctime)s %(levelname)-7s %(name)s: %(message)s`. Toggle sources: `YATE_TRACE` / `YATE_TRACE_LEVEL` environment variables take priority, yaterc's `yate_trace` / `yate_trace_level` as fallback, default level DEBUG.

Branch: `enh/logging-for-layers` (worktree `<worktree>`). This branch also carries keybinding fix work (Phase A/B, see the keybinding status doc under `.trae`), **this plan only handles logging enhancement and does not modify keybinding-related code paths**.

## Current State Inventory (measured after merging master)

37 `log.*` calls across the whole repo, distributed across 9 files: **(2026-09-28 check: the above is a snapshot taken when the plan was drafted;

after this plan was implemented there are now about 93 calls / 25 files, the "zero-logging" gaps such as app.py have been filled, see §8 Calibration Record for details.)**

| Layer | File | Count | Covered Content |
|---|---|---|---|
| L4 | `yate/cli.py` | 4 | startup, rc file, config errors |
| L3 | `yate/editor.py` | 15 | open/close/save tab, quit, LSP/terminal shutdown, unmapped key |
| L3 | `yate/services/extensions.py` | 5 | extension load/unload/failure |
| L0 | `yate/editor_lsp/manager.py` | 6 | server start/stop, failure |
| L0 | `yate/editor_lsp/client.py` | 1 | read loop crash |
| L0 | `yate/keyproto/driver_windows.py` | 2 | Windows chord recording |
| L0 | `yate/editor_term/pty_proc.py` | 1 | PTY callback failure |
| L0 | `yate/services/fonts.py`、`trust.py` | 3 | broadcast failure, trust prompt |

**Gaps**: L4 `app.py` has zero logging; L3's `actions.py` / `commands.py` / `completion.py` / `prompt_completion.py` / `diagnostics.py` have zero logging; **L2 `editor_view/*` is entirely zero logging**; L1 `session.py` / `registries.py` / `keymaps/registry.py` have zero logging; L0 `editor_core` / `config.py` / `editor_syntax` / workspace have zero logging.

## 2. Goals and Non-Goals

**Goals**: A single trace file should be enough to reconstruct an operation chain top-down (keypress → dispatch → state change → disk/LSP), with uniformly styled records at inter-layer interaction points.

**Non-goals**: Do not change any control flow or behavior; do not build an in-TUI log viewer (read the log file directly); do not introduce a structured logging library (stdlib `logging` is sufficient); do not touch the `crash` service.

## 3. Design Principles

1. **Pure observation points**: Only add `log = tracing.get_logger(__name__)` and `log.*` statements; do not change function signatures, control flow, or return values.

2. **Style compliance** (python-coding-style.md §4.6): Messages use `%` lazy placeholders; **forbidden** `log.*(f"...")`; create the logger once at the top of each module; no print.

3. **Level semantics convention** (consistent across the plan):

| Level | Semantics | Example |
|---|---|---|
| `debug` | decision points, state transitions, summary of cross-layer call in/out params | "action dispatched: %s", "pane focused: %s" |
| `info` | lifecycle milestones (things that happen successfully once) | "split created", "document attached: %s" |
| `warning` | recoverable failures, degradation, skips | "hover ignored: server not ready" |
| `error`/`exception` | exception paths (follow current state, already covered, no new level abuse) | — |

1. **Hot-path discipline**: Full recording of `render()`, per-frame refreshes, and every keypress is prohibited; the keypress chain only records **decision points** (mode switches, keymap misses already covered by `editor.py:699`, completion popup open/close); LSP high-frequency notifications (diagnostics publish) only record a summary (count/version), not the full text.

2. **Dependency direction**: `yate/logs.py` is an L0 leaf; L2/L3/L4 importing downward is compliant, does not touch R2/R3/R4/R11; do not add Protocol, `TYPE_CHECKING`, `Any`.

3. **Message style**: Consistent with the existing style of `cli.py` / `editor.py` — start with a lowercase English short phrase + key parameters (the logger name already carries the module path, so the module name is not repeated in the message; in cross-layer scenarios, use `from=`/`to=` with the module name as the value).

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

### Expected Log Shape of an Operation Chain (using `:w` save as example)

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

| Layer | File | Observation Point | Level |
|---|---|---|---|
| L4 | `app.py` | App `on_mount` (mode, theme), theme switch, event categories forwarded to Editor (non-keypress events like resize/paste), `App.quit` | debug/info |
| L3 | `actions.py` | `execute` successful dispatch (action name), registry load (`populate` count) | debug/info |
| L3 | `commands.py` | `execute` entry (command name + arg summary), miss / argument error | debug/warning |
| L3 | `completion.py` | Completion flow state machine transitions: request sent / arrived / filtered count / accepted / canceled | debug |
| L3 | `prompt_completion.py` | Prompt bar completion candidate source switch | debug |
| L3 | `diagnostics.py` | publish arrival (server, count), cleanup | debug |
| L2 | `panes.py` | `PaneManager`/`PaneHost`: leaf create/destroy, focus transfer, attach/detach | debug/info |
| L2 | `chrome.py` | TabBar activate/close forwarding, Breadcrumbs rebuild | debug |
| L2 | `explorer.py` | Tree node expand/select then trigger `open_path` callback | debug |
| L2 | `commandline.py` | CommandInput mode enter/exit, PromptBar submit | debug/info |
| L2 | `terminal.py` | Panel show/hide, View attach/detach PTY | debug/info |
| L2 | `completion.py` (popup) | Popup show/hide and trigger reason | debug |
| L1 | `session.py` | Document open/close, pane tree operations (split/close/move: `replace_node`/`remove_node` caller entry), active leaf switch | debug/info |
| L1 | `registries.py` | action/command registration and override (same-name override logged as warning) | debug/warning |
| L1 | `keymaps/registry.py` | KeymapSet activation switch | debug |
| L0 | `editor_core/buffer.py` | Buffer creation / major change marking (`mark_content_changed` aggregates line count changes) | debug |
| L0 | `editor_core/search.py` | Query initiation and hit count | debug |
| L0 | `config.py` | yaterc file discovery and load completion (source, error count) | info/warning |
| L0 | `editor_lsp/client.py` | Request sent (method, id), response/error arrival (method, duration), notify sent | debug |
| L0 | `editor_syntax` | Syntax backend fallback decision (tree-sitter → fallback) | debug/info |

> Explicitly **NOT added**: the render paths of `editor_view/statusbar.py` and `editor_view/editor.py` (per-frame hot paths); per-keypress recording in `keymaps/vim.py`/`base.py` (decision points already covered at the L3 `handle_key` layer); `logs.py` itself.

## 5. Implementation Steps

### Phase 0 — worktree preparation (2/3 completed when this plan was drafted)

1. [x] `git worktree add --track -b enh/logging-for-layers <worktree> origin/enh/logging-for-layers`

2. [x] `git -C <worktree> merge master --no-edit` → merged `108f763` (readonly-option, etc.), zero conflicts.

3. [x] Prepare interpreter in worktree: `.venv` created and `pip install -e .`.

4. [x] Commit this plan document (`docs(plans): draft layered logging plan for issue IKIN1Z`).

Acceptance: baseline `pytest tests/ -q` = **1251 passed, 7 skipped** (first run of `test_new_file_and_folder_from_explorer` was a pilot timing flaky failure; single run passed, full re-run all green).

### Phase A — L4 shell (app.py)

File: `yate/app.py`.

1. Module top `log = tracing.get_logger(__name__)` (import `yate.logs.tracing`).

2. Observation points: `on_mount` (info: app mounted, mode/theme summary), theme registration/switch (debug), `action_quit`-type shell actions (debug), non-standard event forwarding entry (debug, only category names like resize/paste, not the full content).

Acceptance: pyright zero diagnostics; with `YATE_TRACE=1` smoke test, `yate.app` records appear in the log.

### Phase B — L3 tables and flow modules

File: `yate/actions.py`, `yate/commands.py`, `yate/completion.py`, `yate/prompt_completion.py`, `yate/diagnostics.py`; `yate/editor.py` only adds one debug at the `execute_action` entry ("action: %s"), everything else unchanged.

1. Logger at top of each file; `populate`/`register_commands` load completion each logs one info (count).

2. `execute` channel: entry logs debug (name + arg summary); `commands.py` argument parse failure logs warning.

3. `completion.py` state machine: each of the four transition types trigger/fetch/accept/cancel logs one debug (with candidate count).

4. `diagnostics.py`: publish arrival logs debug (server name + count).

Acceptance: pyright zero diagnostics; unit tests all green; completion flow smoke test (`textual-pilot-smoke` scenario) log chain complete.

### Phase C — L2 components

File: `yate/editor_view/panes.py`, `chrome.py`, `explorer.py`, `commandline.py`, `terminal.py`, `completion.py`.

1. Logger at top of each file (L2 importing `yate.logs` downward is compliant, does not touch R3).

2. Only log low-frequency events like **construct/mount/focus/show-hide/submit/forward** (matrix section 4), zero changes to render paths.

3. TabBar activate/close callback, Explorer `open_path` callback entry log debug (with target path).

Acceptance: pyright zero diagnostics; architecture tests 13 cases all green; Textual pilot smoke test normal.

### Phase D — L1 session and model

File: `yate/session.py`, `yate/registries.py`, `yate/keymaps/registry.py`.

1. `session.py`: open/close document (info/debug), pane tree operation entry (split/close/focus: record leaf count before/after `replace_node`/`remove_node`), active leaf switch (debug).

2. `registries.py`: `register` hitting a same-name override logs warning; load count info.

3. `keymaps/registry.py`: KeymapSet switch logs debug.

Acceptance: pyright zero diagnostics; `tests/test_session*.py` all green.

### Phase E — L0 fill-ins

File: `yate/editor_core/buffer.py`, `search.py`, `yate/config.py`, `yate/editor_lsp/client.py`, `yate/editor_syntax` (fallback decision point).

1. `config.py`: yaterc source and error count (info/warning) — note config.py is on the R4 guard surface, only import `yate.logs`, compliant.

2. `buffer.py`: only lifecycle and `mark_content_changed` aggregation (debug, with row/col count), **NOT added** to the per-character write path.

3. `client.py`: `request` sent (method, id) and response/error arrival (method, duration ms) debug; notify high-frequency path only records type, not payload.

Acceptance: pyright zero diagnostics; `test_editor_core.py`, `test_tracing.py` all green.

### Phase F — Regression prevention and gates

1. Add guard test (append to `tests/test_architecture.py`): `test_no_fstring_log_calls` — Grep the whole repo for `log\.(debug|info|warning|error|exception|critical)\(f["\']`, a hit means failure (guarding the §4.6 lazy formatting convention). Before running, first verify the whole repo currently has no hits; if any, fix to `%` style first.

2. Gate: `python -m pyright yate/ tests/ tools/` zero diagnostics; `python -m pytest tests/ -q` all green; architecture tests 14 cases all green.

3. Smoke test (textual-pilot-smoke): `YATE_TRACE=1` drives one "open file → input → `:w` → completion → split → quit", read back the log file to verify each layer's records are complete and in an order matching the operation chain.

4. Commit strategy: each Phase committed independently (`feat(logging): add trace logs to <layer>` / `test(architecture): guard lazy log formatting`), no mixed commits.

5. Doc backfill: this file §8 records the measured numbers and deviations per Phase.

## 6. Risks and Mitigations

| Risk | Mitigation |
|---|---|
| Hot-path logging slows rendering/keypress | Matrix explicitly excludes render paths; debug level + lazy `%`; smoke test shows no perceptible keypress latency difference before/after enabling |
| L2 components mistakenly import upper layers | Only import `yate.logs` (L0); architecture tests auto-block |
| Conflict with in-flight keybinding work | This plan does not touch the control flow of `keymaps/vim.py`/`base.py`/`keys.py`/`keyproto`; file-level conflicts are serialized by the main agent per Phase |
| Logs too dense drowning key info | Follow the level semantics table; same point only logged once at state transition, not repeated inside loops |
| Behavior change when test env has no `YATE_TRACE` | The default-off path already has zero output (NullHandler); observation points are pure new statements with no control-flow changes |

## 7. Architecture Compliance Self-Check

- [x] All dependency directions are downward (`yate.logs` as L0 leaf), no R1–R11 violations
- [x] No new Protocol / `TYPE_CHECKING` / `Any` / `# type: ignore`
- [x] All observation points are pure new log statements, no control-flow or function-signature changes
- [x] Zero changes to new keypress paths (R10 not involved)
- [x] pyright strict zero diagnostics, pytest all green, architecture tests all green

## 8. Calibration Record (backfilled after implementation)

Implementation date: 2026-09-26.

### Measured Numbers

| Item | Before Plan | After Plan |
|---|---|---|
| `log.*` calls / files involved (yate/) | 37 / 9 files | 97 / 24 files (measured via Grep) |
| pyright strict | 0 diagnostics | 0 diagnostics (re-verified each Phase) |
| pytest | 1251 passed, 7 skipped | **1252 passed, 7 skipped** (+1 guard test) (**2026-09-28 check: now 1354 collected, exit 0 all green**) |
| Architecture test cases | 13 | 14 (added `test_log_calls_use_lazy_percent_formatting`) (**2026-09-28 check: now 20 cases**, since then guards like R12/R13/T1/T2 were added) |
| `log.*` calls / files involved (yate/) | — | — (**2026-09-28 check: now about 93 / 25 files**, slightly different from the then 97/24 figure) |

### Per-Phase Commits

| Phase | commit | Content |
|---|---|---|
| 0 | `970de77` + `548a25c` | Plan document + merge master |
| A | `cc24677` | L4 app.py: mount/unmount, theme setting and fallback, key fallback, quit via registry |
| B | `f575211` | L3 actions/commands load counts, `run_command` dispatch and miss, `execute_action` miss, completion state machine |
| C | `2a6e712` | L2 panes/chrome/explorer/commandline/terminal |
| D | `4fd005f` | L1 session/registries (override warning)/keymaps select |
| E | `06d99a9` | L0 buffer/search/config/lsp client+manager/tree-sitter fallback |
| F | (this commit) | Guard tests + doc backfill |

### Deviations from the Plan (with reasons)

1. **No logs added to `diagnostics.py`**: Investigation found it is a one-off environment report module for `yate --diag`, with no runtime traffic; the plan's section 3 matrix placing "LSP publish arrival" in this module was an incorrect assumption. The runtime observation point was moved to `editor_lsp/manager.py::handle_notification` (summary logs uri filename + count).

2. **No logs added to `prompt_completion.py`**: Pure function module (computes candidates on each Tab press), no state machine; interaction points covered by L2 `PromptBar`'s activate/submit logs.

3. **`Editor.execute_action` did not "log debug on entry"**: It is a hot path for every keypress dispatch (hjkl etc. all pass through), violating design principle 4; changed to only log **misses** (`action not found: %s`, rare and useful for key-table troubleshooting).

4. **Breadcrumbs rebuild, CompletionPopup widget show/close not logged**: The former is a pure render path; the latter is the same state transition as the L3 controller's popup shown/closed log (avoiding double recording).

5. **LSP response did not implement "duration ms"**: To avoid introducing a `_req_times` state table for timing; the difference between the timestamps of the `request -> (id=N)` and `response <- (id=N)` log lines is the duration, with zero new state.

6. **`app.py`'s "resize/paste event forwarding" observation point does not exist**: `app.py` actually has no such handler, changed to log `on_key` fallback (unconsumed key routing) and `on_unmount`.

7. **Out-of-plan minor items**: `notify()` and server→client request each log one debug, but `textDocument/didChange` (per-key) and `publishDiagnostics` (manager-side summary) are explicitly silenced to prevent high-frequency flooding.

### Smoke Evidence (Phase F.3, temporary script deleted)

`YATE_TRACE=1` + pilot driving "open file → input XYZ → `:w` (real prompt-bar path) → `:split` → quit": 14/14 assertions PASS, 38 records, operation chain fully readable:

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
