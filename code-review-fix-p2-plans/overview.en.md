# P2 Sub-plan Overview (code-review-fix-p2-plans)



> **Implementation status**: ✅ Implemented — full verification on 2026-10-05: documentation self-description is consistent with code artifacts.

> + 3 decision gates). This directory splits P2 by **file-exclusive domains** into 7 independently verifiable sub-plans (SP1–SP7),

> executed in two parallel waves; 3 items requiring manual input/review are listed separately as decision gates and do not occupy a wave.

>

> **Single source of truth**: item-level evidence, strategies, and testing points follow the original P2 lines; sub-plans do not duplicate details,

> they only define packaging, file boundaries, execution steps, and acceptance. **Each sub-plan's step 0 mandates a current-state review before implementation**

> (lesson from P0/P1: plan status lags behind code).

>

> Unified thresholds same as P0/P1: `python -m pyright yate/ tests/ tools/` with zero diagnostics;

> `pytest tests/ -q` all green; `python -m tools.smoke_test run --fail-only` all scenarios pass

> (exit 0) — **the main agent runs the full gate + smoke test at the end of each wave; smoke tests are not run concurrently**.



## Waves and Dependencies



```mermaid

flowchart TB

    subgraph W1["Wave One (pure L0 / toolchain, zero interaction surface, 4 parallel)"]

        SP1["SP1 editor_core<br/>N1 N5 N6"]

        SP2["SP2 editor_syntax<br/>N2 N3 N4"]

        SP3["SP3 editor_term<br/>N7"]

        SP4["SP4 toolchain<br/>N13 N14 N15 N16 N17 N29 N32"]

    end

    subgraph W2["Wave Two (L1/L2/L3 interaction surface, 3 parallel)"]

        SP5["SP5 keymaps and registry<br/>N20 N21 N23 N25（+N8 pending gate）"]

        SP6["SP6 editor dispatch and components<br/>N10 N19 N22 N24 N26（+N18 pending gate）"]

        SP7["SP7 services and logs<br/>N27 N28 N31"]

    end

    subgraph G["Decision gates (finalized after manual input)"]

        N8G["N8 ctrl+digit<br/>Windows Terminal live test"]

        N18G["N18 quit registration redundancy<br/>choose one of three"]

        N30G["N30 config→theme hierarchy debt<br/>architecture review"]

    end

    W1 --> GATE1{"Wave One full gate<br/>pyright + pytest + smoke + commit"}

    GATE1 --> W2

    W2 --> GATE2{"Wave Two full gate<br/>pyright + pytest + smoke + commit"}

    GATE2 --> G

    G --> DONE["P2 full wrap-up: doc backfill → review → push"]

```



- Wave One changes are all in L0 leaves and tools/, with no editor interaction regression risk; SP4 modifies the smoke tool itself,

  so a fully green smoke test at the end of the wave is its end-to-end verification.

- Wave Two involves key dispatch and UI components, so it is opened serially after Wave One; the three sub-plans have non-overlapping file domains and can run in parallel.

- The three decision gates are handled after wave wrap-up: N8 merges into SP5, N18 merges into SP5 or SP6 (per the chosen option), N30 is a standalone item.

- **Implementation progress (2026-09-25)**: P2 fully booked — Wave One ✅ (SP1–SP4, 14 items) + Wave Two ✅

  (SP5–SP7, 12 items) + three decision gates decided (N18 option ① landed, N8 / N30 deferred with notes) + wrap-up batch

  (clearing logged items: N19 smoke scenario, Reporter passed semantics, two spec alignments, 3 pilot case

  timing hardening). Gates: pyright repo-wide 0 diagnostics, pytest two consecutive full runs all green, smoke **88/88 scenarios ·

  917/917 checks · exit 0**.



## Sub-plan Index



| Sub-plan | Items | Exclusive file domain (product + test) | Size | Wave |
|---|---|---|---|---|
| [SP1](code-review-fix-p2-editor-core-plan-a.md) editor_core kernel | N1 N5 N6 | `yate/editor_core/{document,buffer,search}.py`；`tests/test_editor_core.py` | M | 1 ✅ |
| [SP2](code-review-fix-p2-editor-syntax-plan-b.md) editor_syntax | N2 N3 N4 | `yate/editor_syntax/regex_backend.py`、`yate/editor_syntax/ts_backend/{languages,backend}.py`；`tests/{test_highlight,test_syntax_engine,test_ts_backend}.py` | M | 1 ✅ |
| [SP3](code-review-fix-p2-terminal-plan-c.md) editor_term | N7 | `yate/editor_term/emulator.py`；`tests/test_terminal_emulator.py` | S | 1 ✅ |
| [SP4](code-review-fix-p2-toolchain-plan-d.md) toolchain | N13 N14 N15 N16 N17 N29 N32 | `tools/smoke_test/{harness,testsuite,cli}.py`、`tools/changelog/{gitee,cli,render,gitdata}.py`；`tests/test_smoke_tool.py`（new）、`tests/test_changelog_tool.py` | L | 1 ✅ |
| [SP5](code-review-fix-p2-keymaps-registry-plan-e.md) keymaps and registry | N20 N21 N23 N25 | `yate/keymaps/{vim,base}.py`；`tests/test_vim_keymap.py`、`tests/test_registries.py` | M | 2 ✅ |
| [SP6](code-review-fix-p2-editor-dispatch-components-plan-f.md) editor dispatch and components | N10 N19 N22 N24 N26 | `yate/editor.py`、`yate/editor_view/{terminal,palette,commandline}.py`；`tests/test_app_textual.py` | M | 2 ✅ |
| [SP7](code-review-fix-p2-services-logs-plan-g.md) services and logs | N27 N28 N31 | `yate/services/{extensions,trust}.py`、`yate/logs.py`；`tests/{test_extensions,test_trust,test_tracing}.py` | S | 2 ✅ |



File exclusivity verified one by one with zero intersection. Two cross-sub-plan caveats:



- **test_app_textual.py is exclusive to SP6**: SP5's N23 guard asserts at the Keymap layer (`test_vim_keymap.py`),

  and does not touch app-level test files; if SP5 finds it must add app-level assertions, stop and escalate to the main agent for coordination.

- **`Action` alias impact surface (N25, verified)**: `keymaps/__init__.py` does not re-export this alias,

  and there are zero references across `docs/` — the rename impact is contained to the single file `keymaps/base.py`; if any external reference is found during implementation,

  escalate immediately; do not expand files on your own.



## Decision Gates (do not occupy a wave, handled after wrap-up)



| Gate | Item | Required input | Decision result (2026-09-25) |
|---|---|---|---|
| G1 | **N8** ctrl+digit uses kitty CSI-u | Live-test whether `ctrl+1..9` is reachable in Windows Terminal / cmd (plan requires manual verification); choose one of two: keep kitty binding + document terminal requirements, or rebind to `alt+digit` | **Deferred (⏸)**: keep kitty as-is + note "pending full fix after KeyBinding is refactored in WT"; handle together with N19's `FOCUS_EDITOR_KEY` at that time **(backfilled 2026-10-01: superseded by keybinding-fix-wt — ctrl+/ fix landed, ctrl+1 covered by Phase B win32-input-mode, legacy terminal limits annotated in PB4 bilingual manual; see [keybinding-fix-wt-plans/overview.md](../keybinding-fix-wt-plans/overview.md))** |
| G2 | **N18** action `quit` registered but UI unreachable | Choose one of three (prefer ①: `YateApp.action_quit` calls `editor.execute_action("quit")`, landing in `yate/app.py`; ③ delete vsc redundant binding, landing in `keymaps/vsc.py`) | **Option ① landed (✅)**: implemented by main agent (committed separately after wave) — app.py routing changed + smoke quit scenario docstring synced + pilot spy guard |
| G3 | **N30** L0 config lazily imports L2 theme | Architecture review: choose between sinking down / injecting callback, sync registration in `architecture-boundaries.md` (similar to R11 freeze) | **Deferred (⏸)**: note "do a refactor plan next time"; stand up as a standalone item + register architecture rule at that time **(backfilled 2026-10-01: ✅ N30 landed via theme-layer-refactor — config.py callback injection register_theme / load_theme_paths, rule R4 registered; see [theme-layer-refactor-plans/overview.md](../theme-layer-refactor-plans/overview.md))** |



Also: **N1 (save writes back with original EOL) is a behavior change** — implemented with SP1 in Wave One + automated round-trip guard,

after reporting, please ask the user to do a manual confirmation on a real CRLF file; if unsatisfied, it can be rolled back at low cost.



## Execution Conventions (same as P1 waves)



1. **Step 0 current-state review**: before starting each sub-plan, verify anchor line numbers and "still exists" against the current code line by line,

   record deviations in the sub-plan and sync to the original P2; already-fixed/invalidated items skip implementation, only backfill.

2. **Explicit task authorization**: sub-agents may only modify files listed in the task brief (the exclusive domains in this index); `yate/` product source

   modifications must be explicitly authorized file by file in the task brief. Any out-of-scope findings (similar issues, adjacent defects) are escalated and logged, not patched on the fly.

3. **Layered verification**: sub-agents only run their own `pyright <files>` + `pytest <test files>` with real output attached;

   the main agent runs the full gate + smoke at wrap-up (**smoke not concurrent**, run wave by wave).

4. **Concurrency cap**: 4 / 3 sub-agents per wave, both below the rule cap of 6; spawn configured with explicit `acceptEdits`.

5. **Commit cadence**: one commit per wave (after main agent reviews all diffs); decision-gate items committed separately.

6. **Doc backfill**: sync three places at each wave wrap-up — line-by-line `✅` annotation in the original P2, [review.md](../../reviews/2026-09-16-full-review.md)

   corresponding item checked, and this README status table; deviations from plan (anchor drift, plan calibration) must be explicitly recorded.
