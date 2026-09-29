# P2 Subplan Overview (P2-subplans)

> Source: [code-review-fix-nice-to-have-plan-c.md](../code-review-fix-nice-to-have-plan-c.md) (after the 2026-09-25 re-check, 29 items pending implementation
> + 3 decision gates). This directory splits P2 by **file-exclusive domains** into 7 independently verifiable subplans (SP1–SP7),
> to be landed in parallel across two implementation waves; the 3 items requiring human input/review are listed separately as decision gates and do not occupy a wave.
>
> **Single normative source**: item-level evidence, strategies, and test essentials follow the original P2 text line by line; the subplans do not copy details and
> only define packaging, file boundaries, execution steps, and acceptance. **Before implementation, step 0 of every subplan mandates a status re-check**
> (lesson from P0/P1: plan status lags behind the code).
>
> Same unified gates as P0/P1: `python -m pyright yate/ tests/ tools/` zero diagnostics;
> `pytest tests/ -q` fully green; `python -m tools.smoke_test run --fail-only` with all scenarios passing
> (exit 0) — **at the end of each wave the main agent runs the full gates + smoke test uniformly; smoke tests are never run concurrently**.

## Waves and Dependencies

```mermaid
flowchart TB
    subgraph W1["Wave 1 (pure L0 / toolchain, zero interaction surface, 4 parallel)"]
        SP1["SP1 editor_core<br/>N1 N5 N6"]
        SP2["SP2 editor_syntax<br/>N2 N3 N4"]
        SP3["SP3 editor_term<br/>N7"]
        SP4["SP4 toolchain<br/>N13 N14 N15 N16 N17 N29 N32"]
    end
    subgraph W2["Wave 2 (L1/L2/L3 interaction surface, 3 parallel)"]
        SP5["SP5 keymaps and registries<br/>N20 N21 N23 N25 (+N8 pending gate)"]
        SP6["SP6 editor dispatch and components<br/>N10 N19 N22 N24 N26 (+N18 pending gate)"]
        SP7["SP7 services and logs<br/>N27 N28 N31"]
    end
    subgraph G["Decision gates (finalized after human input)"]
        N8G["N8 ctrl+digit<br/>measured on Windows Terminal"]
        N18G["N18 quit registration redundancy<br/>choose one of three"]
        N30G["N30 config→theme layering debt<br/>architecture review"]
    end
    W1 --> GATE1{"Wave 1 full gates<br/>pyright + pytest + smoke + commit"}
    GATE1 --> W2
    W2 --> GATE2{"Wave 2 full gates<br/>pyright + pytest + smoke + commit"}
    GATE2 --> G
    G --> DONE["P2 full closeout: doc backfill → re-check → push"]
```

- All Wave 1 changes live in L0 leaves and tools/, with no editor-interaction regression risk; SP4 modifies the smoke test tool itself,
  so an all-green smoke test at wave close is its end-to-end verification.
- Wave 2 involves key dispatch and UI components and starts after Wave 1, sequentially; the three subplans have non-overlapping file domains and can run in parallel.
- The three decision-gate items are handled after wave close: N8 merges into SP5, N18 merges into SP5 or SP6 (depending on the chosen option), N30 is spun off as a separate effort.
- **Implementation progress (2026-09-25)**: P2 fully settled — Wave 1 ✅ (SP1–SP4, 14 items) + Wave 2 ✅
  (SP5–SP7, 12 items) + all three decision gates decided (N18 option ① landed; N8 / N30 deferred with notes) + closeout batch
  (registry clean-up: N19 smoke scenario, the Reporter passed accounting, two spec alignments, and timing hardening for 3 pilot cases).
  Gates: pyright 0 diagnostics across the repo, pytest fully green twice in a row on full runs, smoke **88/88 scenarios ·
  917/917 checks · exit 0**.

## Subplan Index

| Subplan | Items | Exclusive file domain (product + tests) | Size | Wave |
|---|---|---|---|---|
| [SP1](code-review-fix-p2-editor-core-plan-a.md) editor_core kernel | N1 N5 N6 | `yate/editor_core/{document,buffer,search}.py`; `tests/test_editor_core.py` | M | 1 ✅ |
| [SP2](code-review-fix-p2-editor-syntax-plan-b.md) editor_syntax | N2 N3 N4 | `yate/editor_syntax/regex_backend.py`, `yate/editor_syntax/ts_backend/{languages,backend}.py`; `tests/{test_highlight,test_syntax_engine,test_ts_backend}.py` | M | 1 ✅ |
| [SP3](code-review-fix-p2-terminal-plan-c.md) editor_term | N7 | `yate/editor_term/emulator.py`; `tests/test_terminal_emulator.py` | S | 1 ✅ |
| [SP4](code-review-fix-p2-toolchain-plan-d.md) toolchain | N13 N14 N15 N16 N17 N29 N32 | `tools/smoke_test/{harness,testsuite,cli}.py`, `tools/changelog/{gitee,cli,render,gitdata}.py`; `tests/test_smoke_tool.py` (new), `tests/test_changelog_tool.py` | L | 1 ✅ |
| [SP5](code-review-fix-p2-keymaps-registry-plan-e.md) keymaps and registries | N20 N21 N23 N25 | `yate/keymaps/{vim,base}.py`; `tests/test_vim_keymap.py`, `tests/test_registries.py` | M | 2 ✅ |
| [SP6](code-review-fix-p2-editor-dispatch-components-plan-f.md) editor dispatch and components | N10 N19 N22 N24 N26 | `yate/editor.py`, `yate/editor_view/{terminal,palette,commandline}.py`; `tests/test_app_textual.py` | M | 2 ✅ |
| [SP7](code-review-fix-p2-services-logs-plan-g.md) services and logs | N27 N28 N31 | `yate/services/{extensions,trust}.py`, `yate/logs.py`; `tests/{test_extensions,test_trust,test_tracing}.py` | S | 2 ✅ |

File exclusivity has been verified one by one with zero overlap. Two cross-subplan caveats:

- **test_app_textual.py is exclusive to SP6**: SP5's N23 guard asserts at the Keymap layer (`test_vim_keymap.py`)
  and does not touch the app-level test file; if SP5 finds it must add an app-level assertion, stop and report to the main agent for coordination.
- **`Action` alias blast radius (N25, verified)**: `keymaps/__init__.py` does not re-export the alias,
  and `docs/` contains zero references anywhere — the rename's blast radius is confined to the single file `keymaps/base.py`; if any external reference is found during implementation,
  report it; do not extend the file list on your own.

## Decision Gates (do not occupy a wave; handled after closeout)

| Gate | Item | Input needed | Decision (2026-09-25) |
|---|---|---|---|
| G1 | **N8** ctrl+digit via kitty CSI-u | Measure on Windows Terminal / cmd whether `ctrl+1..9` is reachable (the plan requires manual verification); choose one: keep the kitty binding + document the terminal requirement, or rebind to `alt+digit` | **Deferred (⏸)**: keep the kitty status quo + note "to be fully fixed once KeyBinding is reworked in WT"; handle it together with N19's `FOCUS_EDITOR_KEY` at that time |
| G2 | **N18** action `quit` unreachable from the UI after registration | Choose one of three (leaning toward ①: `YateApp.action_quit` changed to call `editor.execute_action("quit")`, landing in `yate/app.py`; ③ delete the redundant vsc binding, landing in `keymaps/vsc.py`) | **Option ① landed (✅)**: implemented by the main agent (a separate commit after the waves) — app.py routing change + synced the smoke quit scenario docstring + pilot spy guard |
| G3 | **N30** L0 config lazily imports L2 theme | Architecture review: choose between pushing down / injecting a callback, and register it in `architecture-boundaries.md` (similar to the R11 freeze) | **Deferred (⏸)**: noted "make a refactoring plan next time"; at that time spin it off as a separate effort + register an architecture rule |

Also: **N1 (saving writes back with the original EOL) is a behavior change** — implemented with SP1 in Wave 1 + an automated round-trip guard;
after the report, please have the user do one manual confirmation on a real CRLF file; it can be rolled back at low cost if unsatisfactory.

## Execution Conventions (same as the P1 waves)

1. **Step 0 status re-check**: before each subplan starts, verify every anchor line number and its "still present" status against the current code;
   deviations are recorded in the subplan and synced into the original P2 text; fixed/invalidated items are exempt from implementation and only backfilled.
2. **Explicit task authorization**: subagents are only allowed to modify the files listed in their task orders (the exclusive domains in this index); `yate/` product source
   modifications must be explicitly authorized file by file in the task order. Out-of-scope findings (similar issues, adjacent defects) are always reported for registration, never fixed on the side.
3. **Layered verification**: subagents only run `pyright <files>` + `pytest <test files>` for their own files, with real output attached;
   the main agent runs the full gates + smoke test uniformly at closeout (**smoke tests are never concurrent; run one wave at a time**).
4. **Concurrency cap**: 4 / 3 subagents per wave, both below the rule cap of 6; spawn config explicitly `acceptEdits`.
5. **Commit cadence**: one commit per wave (after the main agent re-checks the entire diff); decision-gate items are committed separately.
6. **Doc backfill**: each wave's closeout syncs three places — per-item `✅` notes in the original P2 text, the corresponding items checked in
   [review.md](../../../reviews/2026-09-16-full-review.md), and the status table in this README; deviations from the plan (anchor drift, strategy calibration) must be explicitly recorded.
