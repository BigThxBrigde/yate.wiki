# Plan: Layered Logging Enhancement (issue IKIN1Z)

## 1. Background

Gitee issue [IKIN1Z](https://gitee.com/jermaine/yate/issues/IKIN1Z) requests: following the architecture diagram, add appropriate logging for each layer from top to bottom — **especially the interactions between layers** — to ease future debugging.

The infrastructure is already in place: the `tracing` service in `yate/logs.py` (an L0 leaf, a stdlib `logging` wrapper), off by default; when enabled it writes to `~/.yate/data/logs/yate-YYYYMMDD-HHMMSS-<pid>.log` with the format `%(asctime)s %(levelname)-7s %(name)s: %(message)s`. Switch sources: the `YATE_TRACE` / `YATE_TRACE_LEVEL` environment variables take precedence, with yaterc's `yate_trace` / `yate_trace_level` as fallback; default level is DEBUG.

Branch: `enh/logging-for-layers` (worktree `D:\Programming\yate-logging-layers`). This branch also carries the keybinding fix work (Phase A/B, see the keybinding status docs under `.trae`); **this plan only covers the logging enhancement and does not touch keybinding-related code paths**.

### Current State Inventory (measured after merging master)

37 `log.*` calls across the repo, spread over 9 files: **(verified 2026-09-28: the above is a snapshot taken when the plan was drafted;
after this plan was implemented there are now ~93 calls / 25 files; the "zero-log" gaps such as app.py have been filled — see §8 Calibration Record.)**

| Layer | File | Count | Already Covered |
|---|---|---|---|
| L4 | `yate/cli.py` | 4 | startup, rc file, config errors |
| L3 | `yate/editor.py` | 15 | tab open/close/save, quit, LSP/terminal shutdown, unmapped key |
| L3 | `yate/services/extensions.py` | 5 | extension load/unload/failure |
| L0 | `yate/editor_lsp/manager.py` | 6 | server start/stop, failure |
| L0 | `yate/editor_lsp/client.py` | 1 | read loop crash |
| L0 | `yate/keyproto/driver_windows.py` | 2 | Windows chord recording |
| L0 | `yate/editor_term/pty_proc.py` | 1 | PTY callback failure |
| L0 | `yate/services/fonts.py`, `trust.py` | 3 | broadcast failure, trust prompt |

**Gaps**: L4 `app.py` has zero logs; L3's `actions.py` / `commands.py` / `completion.py` / `prompt_completion.py` / `diagnostics.py` have zero logs; **L2 `editor_view/*` is entirely zero-log**; L1 `session.py` / `registries.py` / `keymaps/registry.py` have zero logs; L0 `editor_core` / `config.py` / `editor_syntax` / workspace have zero logs.

## 2. Goals and Non-Goals

**Goal**: a single trace file can reconstruct an operation chain top-down (keypress → dispatch → state change → disk write/LSP), with uniformly styled records at inter-layer interaction points.

**Non-goals**: no changes to any control flow or behavior; no in-TUI log viewer (read the log file directly); no structured logging library (stdlib `logging` is sufficient); no touching the `crash` service.

## 3. Design Principles

1. **Pure observation points**: only add `log = tracing.get_logger(__name__)` and `log.*` statements; no changes to function signatures, control flow, or return values.
2. **Style compliance** (python-coding-style.md §4.6): messages use `%` lazy placeholders; **`log.*(f"...")` is forbidden**; one logger creation per module top; no print.
3. **Level semantics convention** (uniform across the whole plan):

| Level | Semantics | Examples |
|---|---|---|
| `debug` | decision points, state transitions, summaries of inter-layer call inputs/outputs | "action dispatched: %s", "pane focused: %s" |
| `info` | lifecycle milestones (things that happen once, successfully) | "split created", "document attached: %s" |
| `warning` | recoverable failures, degradation, skipping | "hover ignored: server not ready" |
| `error`/`exception` | exception paths (keep as-is; already covered; no new level abuse) | — |

4. **Hot-path discipline**: blanket logging in `render()`, per-frame refreshes, and every keypress is forbidden; the keypress path only logs **decision points** (mode switches, keymap misses — already covered by `editor.py:699`, completion popup open/close); for high-frequency LSP notifications (diagnostics publish), only log summaries (counts/versions), not full payloads.
5. **Dependency direction**: `yate/logs.py` is an L0 leaf; L2/L3/L4 importing downward is compliant and does not touch R2/R3/R4/R11; no new Protocol, `TYPE_CHECKING`, or `Any`.
6. **Message style**: consistent with the existing style of `cli.py` / `editor.py` — short lowercase English sentences leading + key parameters (the logger name already carries the module path, so the message does not repeat the module name; in cross-layer scenarios using `from=`/`to=`, the module name is the value).

## 4. Architecture Design

### Observation Point Distribution (after addition)

```mermaid
flowchart TD
    subgraph L4["L4 Shell"]
        APP["app.py YateApp<br/>mount/compose/theme switching/event forwarding"]
    end
    subgraph L3["L3 Dispatch"]
        ED["editor.py Editor<br/>(15 existing, add execute_action entry)"]
        ACT["actions.py ActionRegistry"]
        CMD["commands.py CommandRegistry"]
        CMP["completion.py / prompt_completion.py"]
        DIA["diagnostics.py"]
    end
    subgraph L2["L2 Components"]
        PANES["panes.py PaneHost/PaneManager"]
        CHROME["chrome.py TabBar/Breadcrumbs"]
        EXP["explorer.py ExplorerTree"]
        PBAR["commandline.py CommandInput/PromptBar"]
        TERM["terminal.py TerminalView/Panel"]
        POP["completion.py CompletionPopup"]
    end
    subgraph L1["L1 Session & Model"]
        SES["session.py pure pane-tree ops"]
        REG["registries.py registries"]
        KMR["keymaps/registry.py KeymapSet"]
    end
    subgraph L0["L0 Leaves"]
        CORE["editor_core buffer/document/search"]
        LSP["editor_lsp client request/response"]
        CFG["config.py load results"]
        SYN["editor_syntax fallback decisions"]
    end
    LOGS["logs.py tracing<br/>single-file aggregation ~/.yate/data/logs/"]

    APP -->|"lifecycle/forwarding"| ED
    ED -->|"execute_action"| ACT
    ED -->|":" commands"| CMD
    ED --> CMP
    LSP -->|"publish notification"| DIA
    ACT --> SES
    PANES --> SES
    APP & ED & ACT & CMD & CMP & DIA & PANES & CHROME & EXP & PBAR & TERM & POP & SES & REG & KMR & CORE & LSP & CFG & SYN --> LOGS
```

### Expected Log Shape for One Operation Chain (taking a `:w` save as an example)

```mermaid
sequenceDiagram
    participant U as User
    participant PB as L2 PromptBar
    participant ED as L3 Editor
    participant CMD as L3 CommandRegistry
    participant SES as L1 EditorSession
    participant BUF as L0 TextBuffer

    U->>PB: submit ":w"
    PB-->>ED: CommandInput.Submitted<br/>(debug: command submitted: ":w")
    ED->>CMD: execute(":w")<br/>(debug: command executed: "w")
    CMD->>ED: Editor.save_document
    ED->>SES: session.doc.buffer<br/>(debug: save begin: <path>)
    BUF-->>ED: disk write result
    ED-->>U: status bar feedback
    ED-->>ED: (info: saved: <path> — already exists)
```

### Layered Observation Point Matrix (new additions)

| Layer | File | Observation Points | Level |
|---|---|---|---|
| L4 | `app.py` | App `on_mount` (mode, theme), theme switching, event categories forwarded to Editor (resize/paste and other non-key events), `App.quit` | debug/info |
| L3 | `actions.py` | successful `execute` dispatch (action name), registry population (`populate` count) | debug/info |
| L3 | `commands.py` | `execute` entry (command name + argument summary), miss/argument errors | debug/warning |
| L3 | `completion.py` | completion flow state machine transitions: request sent / arrived / post-filter count / accepted / canceled | debug |
| L3 | `prompt_completion.py` | prompt-bar completion candidate source switching | debug |
| L3 | `diagnostics.py` | publish arrival (server, count), cleanup | debug |
| L2 | `panes.py` | `PaneManager`/`PaneHost`: leaf create/destroy, focus transfer, attach/detach | debug/info |
| L2 | `chrome.py` | TabBar activate/close forwarding, Breadcrumbs rebuild | debug |
| L2 | `explorer.py` | tree node expand / selection triggering the `open_path` callback | debug |
| L2 | `commandline.py` | CommandInput mode enter/exit, PromptBar submit | debug/info |
| L2 | `terminal.py` | Panel show/hide, View attach/detach PTY | debug/info |
| L2 | `completion.py` (popup) | popup show/hide and trigger reason | debug |
| L1 | `session.py` | document open/close, pane-tree operations (split/close/move: `replace_node`/`remove_node` caller entries), active leaf switching | debug/info |
| L1 | `registries.py` | action/command registration and override (same-name override logged as warning) | debug/warning |
| L1 | `keymaps/registry.py` | KeymapSet activation switching | debug |
| L0 | `editor_core/buffer.py` | buffer creation / major change markers (`mark_content_changed` with line/column summary) | debug |
| L0 | `editor_core/search.py` | query initiation and hit count | debug |
| L0 | `config.py` | yaterc file discovery and load completion (sources, error count) | info/warning |
| L0 | `editor_lsp/client.py` | request sent (method, id), response/error arrival (method, elapsed), notify sent | debug |
| L0 | `editor_syntax` | syntax backend fallback decisions (tree-sitter → fallback) | debug/info |

> Explicitly **not adding**: the render paths of `editor_view/statusbar.py` and `editor_view/editor.py` (per-frame hot paths); per-keypress logging in `keymaps/vim.py`/`base.py` (decision points are already covered at the L3 `handle_key` layer); `logs.py` itself.

## 5. Implementation Steps

### Phase 0 — Worktree Preparation (2/3 done when this plan was drafted)

1. [x] `git worktree add --track -b enh/logging-for-layers D:\Programming\yate-logging-layers origin/enh/logging-for-layers`
2. [x] `git -C D:\Programming\yate-logging-layers merge master --no-edit` → merged `108f763` (readonly-option etc.), zero conflicts.
3. [x] Prepare the interpreter inside the worktree: `.venv` created and `pip install -e .` done.
4. [x] Commit this plan document (`docs(plans): draft layered logging plan for issue IKIN1Z`).

Acceptance: baseline `pytest tests/ -q` = **1251 passed, 7 skipped** (on the first run `test_new_file_and_folder_from_explorer` was a pilot timing flake; it passed in isolation and the full rerun was all green).

### Phase A — L4 Shell (app.py)

File: `yate/app.py`.
1. Module top `log = tracing.get_logger(__name__)` (import `yate.logs.tracing`).
2. Observation points: `on_mount` (info: app mounted, mode/theme summary), theme registration/switching (debug), shell actions like `action_quit` (debug), non-regular event forwarding entry (debug, category names only such as resize/paste, no full content).

Acceptance: pyright zero diagnostics; with `YATE_TRACE=1` smoke test, `yate.app` records appear in the log.

### Phase B — L3 Tables and Flow Modules

Files: `yate/actions.py`, `yate/commands.py`, `yate/completion.py`, `yate/prompt_completion.py`, `yate/diagnostics.py`; `yate/editor.py` only gets one debug entry for the `execute_action` entry point ("action: %s"), everything else untouched.
1. Logger at each file top; one info record (with count) after `populate`/`register_commands` finish loading.
2. `execute` channel: log debug on entry (name + argument summary); argument parse failures in `commands.py` log warning.
3. `completion.py` state machine: one debug per transition of the four kinds trigger/fetch/accept/cancel (including candidate count).
4. `diagnostics.py`: log debug on publish arrival (server name + count).

Acceptance: pyright zero diagnostics; unit tests all green; completion flow smoke (the `textual-pilot-smoke` scenario) has a complete log chain.

### Phase C — L2 Components

Files: `yate/editor_view/panes.py`, `chrome.py`, `explorer.py`, `commandline.py`, `terminal.py`, `completion.py`.
1. Logger at each file top (L2 importing downward `yate.logs` is compliant, does not touch R3).
2. Only log low-frequency events such as **construction/mount/focus/show-hide/submit/forwarding** (matrix in §4); zero changes to render paths.
3. TabBar activate/close callbacks and the Explorer `open_path` callback entry log debug (including target path).

Acceptance: pyright zero diagnostics; all 13 architecture test cases green; Textual pilot smoke normal.

### Phase D — L1 Session and Model

Files: `yate/session.py`, `yate/registries.py`, `yate/keymaps/registry.py`.
1. `session.py`: document open/close (info/debug), pane-tree operation entries (split/close/focus: log leaf counts before and after `replace_node`/`remove_node`), active leaf switching (debug).
2. `registries.py`: `register` hitting a same-name override logs warning; population count logs info.
3. `keymaps/registry.py`: KeymapSet switching logs debug.

Acceptance: pyright zero diagnostics; `tests/test_session*.py` all green.

### Phase E — L0 Gap Filling

Files: `yate/editor_core/buffer.py`, `search.py`, `yate/config.py`, `yate/editor_lsp/client.py`, `yate/editor_syntax` (at fallback decision points).
1. `config.py`: yaterc sources and error count (info/warning) — note config.py is within the R4 guarded surface; only importing `yate.logs` is compliant.
2. `buffer.py`: only lifecycle and `mark_content_changed` summaries (debug, with line/column counts); **not** in the per-character write path.
3. `client.py`: `request` sent (method, id) and response/error arrival (method, elapsed ms) as debug; the high-frequency notify path logs only the type, not payloads.

Acceptance: pyright zero diagnostics; `test_editor_core.py`, `test_tracing.py` all green.

### Phase F — Regression Guard and Gates

1. Add a guard test (appended to `tests/test_architecture.py`): `test_no_fstring_log_calls` — Grep the whole repo for `log\.(debug|info|warning|error|exception|critical)\(f["\']`; any hit fails (guards the §4.6 lazy formatting convention). Before adding it, verify repo-wide there are currently no hits; if any exist, first fix them to `%` style.
2. Gates: `python -m pyright yate/ tests/ tools/` zero diagnostics; `python -m pytest tests/ -q` all green; all 14 architecture test cases green.
3. Smoke (textual-pilot-smoke): with `YATE_TRACE=1`, drive one pass of "open file → type → `:w` → completion → split → quit", read back the log file and verify records exist at every layer and their order matches the operation chain.
4. Commit strategy: one independent commit per Phase (`feat(logging): add trace logs to <layer>` / `test(architecture): guard lazy log formatting`); no hodgepodge commits.
5. Documentation backfill: §8 of this file records each Phase's measured numbers and deviations.

## 6. Risks and Mitigations

| Risk | Mitigation |
|---|---|
| Hot-path logging slows rendering/keypresses | The matrix explicitly excludes render paths; debug level + lazy `%`; smoke test compares keypress latency before/after enabling with no perceptible difference |
| L2 components accidentally importing upward | Only `yate.logs` (L0) may be imported; architecture tests intercept automatically |
| Conflict with in-flight keybinding work | This plan does not touch the control flow of `keymaps/vim.py`/`base.py`/`keys.py`/`keyproto`; file-level conflicts are handled serially per Phase by the main agent |
| Overly dense logs drowning key information | Follow the level semantics table; each observation point logs once per state transition only, never repeated inside loops |
| Behavior change when `YATE_TRACE` is absent in test environments | The default-off path already outputs nothing (NullHandler); observation points are purely additive statements with no control-flow changes |

## 7. Architecture Compliance Self-Check

- [x] All dependency directions point downward (`yate.logs` is an L0 leaf), no R1–R11 violations
- [x] No new Protocol / `TYPE_CHECKING` / `Any` / `# type: ignore`
- [x] All observation points are purely additive log statements; no changes to control flow or function signatures
- [x] Zero changes to the new keypress path (R10 not involved)
- [x] pyright strict zero diagnostics, pytest all green, architecture tests all green

## 8. Calibration Record (backfilled after implementation)

Implementation date: 2026-09-26.

### Measured Numbers

| Item | Before Plan | After Plan |
|---|---|---|
| `log.*` calls / files involved (yate/) | 37 calls / 9 files | 97 calls / 24 files (measured Grep) |
| pyright strict | 0 diagnostics | 0 diagnostics (re-verified every Phase) |
| pytest | 1251 passed, 7 skipped | **1252 passed, 7 skipped** (+1 guard test) (**verified 2026-09-28: now 1354 collected, exit 0 all green**) |
| Architecture test cases | 13 | 14 (new `test_log_calls_use_lazy_percent_formatting`) (**verified 2026-09-28: now 20 cases**; R12/R13/T1/T2 and other guards were added since) |
| `log.*` calls / files involved (yate/) | — | — (**verified 2026-09-28: now ~93 calls / 25 files**, slightly different from the then 97/24 accounting) |

### Per-Phase Commits

| Phase | Commit | Content |
|---|---|---|
| 0 | `970de77` + `548a25c` | plan document + merge master |
| A | `cc24677` | L4 app.py: mount/unmount, theme set and degradation, key fallback, quit via registry |
| B | `f575211` | L3 actions/commands population counts, `run_command` dispatch and miss, `execute_action` miss, completion state machine |
| C | `2a6e712` | L2 panes/chrome/explorer/commandline/terminal |
| D | `4fd005f` | L1 session/registries (override warning)/keymaps select |
| E | `06d99a9` | L0 buffer/search/config/lsp client+manager/tree-sitter fallback |
| F | (this commit) | guard test + documentation backfill |

### Deviations from the Plan (with reasons)

1. **No logs added to `diagnostics.py`**: reconnaissance revealed it is a one-shot environment report module for `yate --diag` with no runtime traffic; §3's matrix placing "LSP publish arrival" in that module was an incorrect assumption. The runtime observation point moved to `editor_lsp/manager.py::handle_notification` (summarizing the uri file name + count).
2. **No logs added to `prompt_completion.py`**: a pure-function module (computes candidates on every Tab press) with no state machine; its interaction points are covered by the L2 `PromptBar`'s activate/submit logs.
3. **`Editor.execute_action` does not do "log debug on entry"**: it is the hot path dispatched on every keypress (hjkl etc. all pass through it), violating design principle 4; changed to logging only **misses** (`action not found: %s`, rare and valuable for key-table troubleshooting).
4. **Breadcrumbs rebuild and CompletionPopup widget show/close not logged**: the former is a pure render path; the latter is the same state transition as the L3 controller's popup shown/closed logs (avoiding double logging).
5. **LSP responses do not implement "elapsed ms"**: avoids introducing a `_req_times` state table for timing; the difference between the log timestamps of the `request -> (id=N)` and `response <- (id=N)` lines is the elapsed time, with zero added state.
6. **The "resize/paste event forwarding" observation point in app.py does not exist**: `app.py` actually has no such handlers; changed to logging the `on_key` fallback (unconsumed key routing) and `on_unmount`.
7. **Out-of-plan small items**: one debug record each for `notify()` and server→client requests, but `textDocument/didChange` (per-keypress) and `publishDiagnostics` (summarized on the manager side) are explicitly silenced to prevent high-frequency spam.

### Smoke Evidence (Phase F.3, temporary script deleted afterwards)

`YATE_TRACE=1` + pilot driving "open file → type XYZ → `:w` (real prompt-bar path) → `:split` → quit": 14/14 assertions PASS, 38 records, the operation chain is complete and readable:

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
