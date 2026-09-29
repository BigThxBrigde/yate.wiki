# yate Branch Code Review Report — issues/keybinding-fix-wt (2026-09-27)

> Reviewed: branch `issues/keybinding-fix-wt` relative to `master` (merge-base `108f763`),
> worktree `d:/Programming/yate-keybinding-fix-wt`, HEAD at review time = `b21ff37` (39 commits, 34 code files, +1308/-25)
> Review scope: keybinding fix mainline (L0 new package `yate/keyproto`: key-chord model + Windows chord driver + win32-input-mode frame decoding;
> `key_protocol` configuration; dual-binding guard tests) + layered trace logging (L0-L4 wiring + AST architecture guard)
> Review method: lead agent read the full diff + line-by-line verification against Textual 8.2.8 stock sources + cross-check by 2 independent verification subagents + full gate re-run
> Historical audits: for project-wide audits see [2026-09-26-full-project-review.md](2026-09-26-full-project-review.md) / [README.md](README.md) (review master index); this document records only branch deltas

---

## 1. Gates and baseline (measured numbers, 2026-09-27)

| Gate | Result | Evidence |
|---|---|---|
| `pytest tests/ -q` (Windows) | **1257 passed / 7 skipped / 0 failed** (315.85s) | Measured in the worktree, including 14 architecture-guard cases |
| pyright strict (yate/ + tests/ + tools/) | **0 errors** | Run once each by the lead agent and the verifier |
| Line coverage (branch mode) | **90%** (10333 stmts / 829 partial), above the CI gate of 75 | `pytest --cov=yate --cov-branch` |
| Smoke `tools.smoke_test run --coverage` | **920/920 checks (88/88 scenarios)**; command coverage 43/44 (missing `saveas`), actions 65/65 | exit 0 |
| Real-machine unattended acceptance (PB6) | SendInput injection into real WT + YATE_TRACE assertions **12/12 PASS** | See PB6 row of the execution status table in keybinding-fix-wt-steps-plan-g.md |

## 2. Overall quality score

| Dimension | Score | Basis |
|---|---|---|
| Robustness | 8.5 / 10 | Real-machine-exposed defects such as key-up double triggers and empty-field crashes are all fixed with fixture guards; deductions: frame decoding of malformed input once relied on a blanket-except fallback (fixed) |
| Extensibility | 9.5 / 10 | L0 keyproto has zero upper-layer dependencies (registered in the UI_FREE whitelist); name-first delivery required zero dispatch-layer changes; driver config keeps a `legacy` escape hatch |
| Maintainability | 9 / 10 | Detailed docstrings, complete evidence-chain comments (paradox conclusions hardcoded to prevent recurrence); deductions: stock-replication drift risk (mitigated this round by version pin comments) |
| Test quality | 9 / 10 | Real probe frames as fixtures, reverse-exercise guards, real-machine harness; deductions: conhost/VS Code matrix pending manual retest (PB5 leftover) |
| **Overall** | **9 / 10** | Branch is mergeable quality; both findings were closed within the review round (`b21ff37`) |

## 3. Core issue list

No "fatal"-level defects found this round. Issues confirmed valid by cross-verification of both verifiers and **already fixed**:

### 1. `_decode_frame` empty field raises ValueError → input thread dies (severe, fixed)
- **Location**: [frames.py:95-109](../../yate/keyproto/frames.py#L95-L109)
- **Dimension**: robustness / invalid-input tolerance
- **Problem**: the character class of `_FRAME_RE = r"\x1b\[([0-9;]+)_"` allows `;;` empty fields; `int(part)` throws
  `ValueError` on the empty string. A malformed frame (e.g. pasted text containing `\x1b[1;;2_`) passes through the
  blanket `except Exception` in `ChordEventMonitor.run` (copied from stock, logs only, no recovery), and then **the input thread exits and the keyboard is permanently dead** until restart.
  Moreover the docstring claims "missing **or empty** fields default to zero", but the code only fills in missing trailing fields and does not handle empty ones — doc and implementation disagree.
- **Consequence**: a single malformed frame paralyzes all keyboard input; narrow trigger surface (requires deliberate construction) but heavy consequence.
- **Fix** (`b21ff37`): `int(part) if part else 0`, plus a `;;` frame fixture test (`test_frame_stream_decodes_real_probe_frames`).

### 2. Silent drift risk in stock replication (suggestion, fixed)
- **Location**: [driver_windows.py:103-112](../../yate/keyproto/driver_windows.py#L103-L112), [driver_windows.py:248-257](../../yate/keyproto/driver_windows.py#L248-L257)
- **Dimension**: maintainability
- **Problem**: `ChordEventMonitor.run` and `start_application_mode` fully replicate the Textual stock implementation
  (verified line-by-line faithful against Textual 8.2.8 in `.venv` this round, nothing missing or extra); when a Textual upgrade changes the stock, the subclass silently drifts.
- **Consequence**: post-upgrade input-behavior deviations become hard to localize.
- **Fix** (`b21ff37`): both docstrings now state the replication is based on Textual **8.2.8**; on upgrade, diff against stock first.

### Excluded items (did not hold after verification, archived to prevent re-reporting)
- **AST logging guard surface too narrow** (`test_architecture.py` only recognizes calls whose receiver is named `log`): repo-wide grep found no bypass patterns; a theoretical gap only, zero violations in existing code, not an issue.
- **`Win32FrameStream` double-buffer reordering**: `feed()` reasoning + cross-batch/interrupted-frame tests confirm character order is strictly preserved with no swallowed characters.

## 4. Review-report flowchart archive (generated during conversational review, written back here)

### Key input pipeline (core changes of this branch)

```mermaid
sequenceDiagram
    participant WT as Windows Terminal
    participant Drv as ChordEventMonitor<br/>(keyproto/driver_windows)
    participant FS as Win32FrameStream<br/>(keyproto/frames)
    participant P as XTermParser (stock)
    participant E as Editor.handle_key

    WT->>Drv: KEY_EVENT_RECORD (VK+modifiers)
    Drv->>Drv: record_key_override → chords like ctrl+1<br/>synthesize Key events directly
    Drv->>FS: in-batch character stream (9001h frame text)
    FS->>Drv: complete frame → canonical key name / residual text
    Drv->>P: residual fed to legacy parser
    Drv->>E: Key events (driver-level chord logging)
    E->>E: nul_keys divergence / TOGGLE_KEYS / unmapped logging
```

- record path: `record_key_override` (VK+dwControlKeyState → KeyChord) remedies the stock driver's flaw of reading
  only UnicodeChar and dropping modifiers;
- frame path: `start_application_mode` sends `\x1b[?9001h` (exit sends `\x1b[?9001l`), WT passes lossless frames as text
  into the record character stream, and `Win32FrameStream` intercepts them via cross-batch streaming decoding;
- both paths produce the same canonical key names (name-first), all going through the existing dispatch table with zero dispatch-layer changes.

### Layered trace logging and format guard

```mermaid
flowchart LR
    A[L0-L4 modules<br/>log = tracing.get_logger] --> B[lazy % placeholders<br/>zero evaluation when DEBUG off]
    B --> C{test_architecture<br/>AST guard}
    C -->|log.xxx f-string| D[test red = blocked]
    C -->|compliant| E[1256 passed]
    style B fill:#c8e6c9,color:#1a5e20
    style C fill:#bbdefb,color:#0d47a1
```

- each layer's module holds `log = tracing.get_logger(__name__)`, off by default; `YATE_TRACE=1` writes to
  `~/.yate/data/logs/`;
- hot-path exemptions: LSP `didChange` / `publishDiagnostics` are not logged per item (already aggregated in manager);
- `test_log_calls_use_lazy_percent_formatting` intercepts f-string logs via AST (python-coding-style 4.6).

## 5. Leftovers and follow-ups

1. **PB5 three-terminal matrix**: WT is covered by the real-machine harness; conhost / VS Code pending manual retest
   (the VS Code integrated terminal consumes ctrl+1/ctrl+\` at the workbench layer, host behavior);
2. ~~Smoke command coverage missing `saveas` (43/44)~~ **✅ Resolved (2026-09-27)**: added a
   `saveas_command` scenario (covering the `:saveas FILE` command + readonly unlock + original file untouched +
   document redirection), command coverage **44/44**, smoke **89/89 scenarios / 932 checks** all green;
3. ~~Recommend re-running the full gate suite before merging back to master~~ **✅ Re-run (2026-09-27, after the saveas scenario landed)**:
   `pytest` 1257 passed / 7 skipped · pyright strict 0 errors · smoke 89/89 scenarios /
   932/932 checks (commands 44/44, actions 65/65, exit 0).
