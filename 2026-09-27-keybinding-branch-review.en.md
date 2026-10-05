# yate Branch Code Review Report — issues/keybinding-fix-wt (2026-09-27)



> Review target: branch `issues/keybinding-fix-wt` relative to `master` (merge-base `108f763`),

> worktree `<worktree>`, HEAD at review time = `b21ff37` (39 commits, 34 code files, +1308/-25)

> Review scope: keybinding fix mainline (L0 new package `yate/keyproto`: key-chord model + Windows chord driver + win32-input-mode frame decoder;

> `key_protocol` config; dual-keybinding guard tests) + layered trace logging (L0-L4 integration + AST architecture guard)

> Review method: main agent full-diff read-through + line-by-line verification against Textual 8.2.8 stock source + 2 independent verification subagents cross-checking + full gate re-run

> Prior review: project-wide review in [2026-09-26-full-project-review.md](2026-09-26-full-project-review.md) / [README.md](README.md) (review index), this document only records branch increments



---



## I. Gates and Baseline (measured figures, 2026-09-27)



| Gate | Result | Evidence |
|---|---|---|
| `pytest tests/ -q` (Windows) | **1257 passed / 7 skipped / 0 failed** (315.85s) | measured in worktree, incl. 14 architecture-guard cases |
| pyright strict (yate/ + tests/ + tools/) | **0 errors** | run once by main agent and once by verifier |
| Line coverage (branch mode) | **90%** (10333 stmts / 829 partial), above CI gate 75 | `pytest --cov=yate --cov-branch` |
| Smoke `tools.smoke_test run --coverage` | **920/920 checks (88/88 scenarios)**; command coverage 43/44 (missing `saveas`), action 65/65 | exit 0 |
| Real-machine unattended acceptance (PB6) | SendInput injected real WT + YATE_TRACE assertions **12/12 PASS** | see keybinding-fix-wt-steps-plan-g.md execution status table PB6 row |



## II. Overall Quality Score



| Dimension | Score | Basis |
|---|---|---|
| Robustness | 8.5 / 10 | Real-machine defects such as double key-up trigger and empty-field crash have been fixed with fixture guards; deduction: frame decoding of malformed input once relied on blanket except fallback (now fixed) |
| Extensibility | 9.5 / 10 | L0 keyproto has zero upper-layer dependencies (UI_FREE whitelist registration); name-first delivery keeps dispatch layer unchanged; driver config retains `legacy` escape hatch |
| Maintainability | 9 / 10 | Detailed docstrings, complete evidence-chain comments (paradox conclusion hardcoded to prevent recurrence); deduction: stock-replication drift risk (mitigated this round with version pin comments) |
| Test quality | 9 / 10 | Probe real frames as fixtures, reverse-replay guards, real-machine harness; deduction: conhost/VS Code matrix pending manual retest (PB5 leftover) |
| **Overall** | **9 / 10** | Branch is merge-ready quality; both findings closed within the review round (`b21ff37`) |



## III. Core Issue List



No "critical"-level defect found this round. Issues confirmed valid by dual-verifier cross-check and **already fixed**:



### 1. `_decode_frame` empty field raises ValueError → input thread dies (serious, fixed)

- **Location**: [frames.py:95-109](../../yate/keyproto/frames.py#L95-L109)

- **Dimension**: Robustness / illegal-input tolerance

- **Problem**: The character class in `_FRAME_RE = r"\x1b\[([0-9;]+)_"` allows empty fields like `;;`; `int(part)` raises `ValueError` on an empty string. A malformed frame (e.g. pasted text containing `\x1b[1;;2_`) passes through the blanket `except Exception` in `ChordEventMonitor.run` (copied from stock, only logs without recovery), after which **the input thread exits and the keyboard is permanently dead** until restart. Also, the docstring claims "missing **or empty** fields default to zero", but the code only fills in missing trailing fields and does not handle empty fields — docs and implementation disagree.

- **Consequence**: A single malformed frame paralyzes all keyboard input; narrow trigger surface (requires deliberate construction) but severe consequence.

- **Fix** (`b21ff37`): `int(part) if part else 0`, added `;;` frame fixture test (`test_frame_stream_decodes_real_probe_frames`).



### 2. stock-replication silent drift risk (advisory, fixed)

- **Location**: [driver_windows.py:103-112](../../yate/keyproto/driver_windows.py#L103-L112), [driver_windows.py:248-257](../../yate/keyproto/driver_windows.py#L248-L257)

- **Dimension**: Maintainability

- **Problem**: `ChordEventMonitor.run` and `start_application_mode` fully replicate the Textual stock implementation (this round verified line-by-line against Textual 8.2.8 in `.venv` for fidelity, no omissions/extras); when a Textual upgrade changes stock, the subclass silently drifts.

- **Consequence**: Input behavior deviations after upgrade are hard to locate.

- **Fix** (`b21ff37`): Both docstrings note replication based on Textual **8.2.8**, diff stock first when upgrading.



### Excluded Items (not valid after verification, archived to prevent re-reporting)

- **Narrow AST log guard** (`test_architecture.py` only recognizes calls whose receiver name is `log`): grep across the whole repo found no bypass pattern; a theoretical gap only, existing code has zero violations, not a problem.

- **`Win32FrameStream` double-buffer reordering**: `feed()` reasoning + cross-batch/interrupted-frame tests confirm character order is strictly preserved with no dropped characters.



## IV. Review Report Diagram Archive (generated during dialogue review, written back here)



### Key Input Pipeline (core change of this branch)



```mermaid

sequenceDiagram

    participant WT as Windows Terminal

    participant Drv as ChordEventMonitor<br/>(keyproto/driver_windows)

    participant FS as Win32FrameStream<br/>(keyproto/frames)

    participant P as XTermParser (stock)

    participant E as Editor.handle_key



    WT->>Drv: KEY_EVENT_RECORD (VK+modifiers)

    Drv->>Drv: record_key_override → ctrl+1 etc. key-chord<br/>directly synthesize Key event

    Drv->>FS: in-batch character stream (9001h frame text)

    FS->>Drv: complete frame→canonical key name / residual text

    Drv->>P: residual fed to legacy parser

    Drv->>E: Key event (driver-level chord log)

    E->>E: nul_keys divergence / TOGGLE_KEYS / unmapped log

```



- record path: `record_key_override` (VK+dwControlKeyState→KeyChord) compensates for the stock driver's defect of only reading UnicodeChar and dropping modifiers;

- frame path: `start_application_mode` sends `\x1b[?9001h` (supplement `\x1b[?9001l` on exit), WT transparently passes lossless frames into the record character stream as text, `Win32FrameStream` intercepts via cross-batch streaming decode;

- both paths produce the same canonical key name (name-first), all go through the existing dispatch table, dispatch layer unchanged.



### Layered trace logging and format guard



```mermaid

flowchart LR

    A[L0-L4 modules<br/>log = tracing.get_logger] --> B[lazy % placeholder<br/>zero evaluation when DEBUG off]

    B --> C{test_architecture<br/>AST guard}

    C -->|log.xxx f-string| D[test red = blocked]

    C -->|compliant| E[1256 passed]

    style B fill:#c8e6c9,color:#1a5e20

    style C fill:#bbdefb,color:#0d47a1

```



- Each module holds `log = tracing.get_logger(__name__)`, off by default, `YATE_TRACE=1` writes to `~/.yate/data/logs/`;

- Hot-path exemption: LSP `didChange` / `publishDiagnostics` not logged per-entry (manager already aggregates);

- `test_log_calls_use_lazy_percent_formatting` uses AST to intercept f-string logs (python-coding-style 4.6).



## V. Leftover and Follow-up



1. **PB5 three-terminal matrix**: WT already covered by real-machine harness; conhost / VS Code pending manual retest

   (VS Code integrated terminal consumes ctrl+1/ctrl+\ at the workbench layer, a host behavior);

2. ~~Smoke command coverage missing `saveas` (43/44)~~ **✅ Resolved (2026-09-27)**: added

   `saveas_command` scenario (covers `:saveas FILE` command + readonly unlock + original file untouched +

   document redirect), command coverage **44/44**, smoke **89/89 scenarios / 932 checks** all green;

3. ~~Suggested re-running full gates before merging to master~~ **✅ Re-run (2026-09-27, after saveas scenario merged)**:

   `pytest` 1257 passed / 7 skipped · pyright strict 0 errors · smoke 89/89 scenarios /

   932/932 checks (commands 44/44, actions 65/65, exit 0).
