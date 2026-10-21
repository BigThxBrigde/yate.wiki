# P2 Sub-Plan Overview (code-review-fix-p2-plans)

> **Implementation status**: ✅ Implemented — 2026-10-05 full verification: documentation self-description is consistent with code artifacts.

> - 3 decision gates). This directory splits P2 by **file-exclusive domain** into 7 independently verifiable sub-plans (SP1–SP7),

> implemented in parallel across two waves; the 3 items requiring manual input/review are listed separately as decision gates and do not occupy a wave.

>

> **Single source of truth**: item-level evidence, strategy, and test points are based on each row of the original P2 document; sub-plans do not duplicate details,

> but only define packaging, file boundaries, execution steps, and acceptance. **Before implementation, each sub-plan's step 0 mandates a current-state review**

> (lesson from P0/P1: plan state lags behind code).

>

> Unified thresholds same as P0/P1: `python -m pyright yate/ tests/ tools/` zero diagnostics;

> `pytest tests/ -q` all green; `python -m tools.smoke_test run --fail-only` all scenarios pass

> (exit 0) — **each wave's closeout runs the full gate + smoke test by the main agent, smoke test not concurrent**.

## Waves and Dependencies

```mermaid

flowchart TB

    subgraph W1["波次一（纯 L0 / 工具链，零交互面，4 并行）"]

        SP1["SP1 editor_core<br/>N1 N5 N6"]

        SP2["SP2 editor_syntax<br/>N2 N3 N4"]

        SP3["SP3 editor_term<br/>N7"]

        SP4["SP4 工具链<br/>N13 N14 N15 N16 N17 N29 N32"]

    end

    subgraph W2["波次二（L1/L2/L3 交互面，3 并行）"]

        SP5["SP5 keymaps 与注册表<br/>N20 N21 N23 N25（+N8 待门）"]

        SP6["SP6 editor 调度与组件<br/>N10 N19 N22 N24 N26（+N18 待门）"]

        SP7["SP7 services 与日志<br/>N27 N28 N31"]

    end

    subgraph G["决策门（人工输入后收尾）"]

        N8G["N8 ctrl+digit<br/>Windows Terminal 实测"]

        N18G["N18 quit 注册冗余<br/>三选一拍板"]

        N30G["N30 config→theme 层级债<br/>架构评审"]

    end

    W1 --> GATE1{"波次一全量门禁<br/>pyright + pytest + 冒烟 + 提交"}

    GATE1 --> W2

    W2 --> GATE2{"波次二全量门禁<br/>pyright + pytest + 冒烟 + 提交"}

    GATE2 --> G

    G --> DONE["P2 全量收尾：文档回填 → 复核 → 推送"]

```

- Wave one changes are all in L0 leaves and tools/, with no editor interaction regression risk; SP4 changes exactly the smoke test tool itself,

  a fully green smoke test at wave closeout serves as its end-to-end verification.

- Wave two involves key dispatch and UI components, opened serially after wave one; the three sub-plans' file domains do not overlap and can run in parallel.

- The three decision gates are handled after wave closeout: N8 merged into SP5, N18 merged into SP5 or SP6 (per the decided option), N30 filed separately.

- **Implementation progress (2026-09-25)**: P2 fully accounted — wave one ✅ (SP1–SP4, 14 items) + wave two ✅

  (SP5–SP7, 12 items) + three decision gates decided (N18 option ① landed, N8 / N30 deferred with notes) + closeout batch

  (clearing registered items: N19 smoke scenario, Reporter passed definition, two spec alignments, 3 pilot cases

  timing hardening). Gates: pyright whole-repo 0 diagnostics, pytest two consecutive full runs all green, smoke **88/88 scenarios ·

  917/917 checks · exit 0**.

## Sub-Plan Index

| Sub-Plan | Items | Exclusive File Domain (product + test) | Size | Wave |
|---|---|---|---|---|
| [SP1](code-review-fix-p2-editor-core-plan-a.md) editor_core core | N1 N5 N6 | `yate/editor_core/{document,buffer,search}.py`；`tests/test_editor_core.py` | M | 1 ✅ |
| [SP2](code-review-fix-p2-editor-syntax-plan-b.md) editor_syntax | N2 N3 N4 | `yate/editor_syntax/regex_backend.py`、`yate/editor_syntax/ts_backend/{languages,backend}.py`；`tests/{test_highlight,test_syntax_engine,test_ts_backend}.py` | M | 1 ✅ |
| [SP3](code-review-fix-p2-terminal-plan-c.md) editor_term | N7 | `yate/editor_term/emulator.py`；`tests/test_terminal_emulator.py` | S | 1 ✅ |
| [SP4](code-review-fix-p2-toolchain-plan-d.md) toolchain | N13 N14 N15 N16 N17 N29 N32 | `tools/smoke_test/{harness,testsuite,cli}.py`、`tools/changelog/{gitee,cli,render,gitdata}.py`；`tests/test_smoke_tool.py`（new）、`tests/test_changelog_tool.py` | L | 1 ✅ |
| [SP5](code-review-fix-p2-keymaps-registry-plan-e.md) keymaps and registry | N20 N21 N23 N25 | `yate/keymaps/{vim,base}.py`；`tests/test_vim_keymap.py`、`tests/test_registries.py` | M | 2 ✅ |
| [SP6](code-review-fix-p2-editor-dispatch-components-plan-f.md) editor dispatch and components | N10 N19 N22 N24 N26 | `yate/editor.py`、`yate/editor_view/{terminal,palette,commandline}.py`；`tests/test_app_textual.py` | M | 2 ✅ |
| [SP7](code-review-fix-p2-services-logs-plan-g.md) services and logs | N27 N28 N31 | `yate/services/{extensions,trust}.py`、`yate/logs.py`；`tests/{test_extensions,test_trust,test_tracing}.py` | S | 2 ✅ |

File exclusivity has been verified one by one with zero intersection. Two cross-sub-plan notes:

- **test_app_textual.py belongs exclusively to SP6**: SP5's N23 guard asserts at the Keymap layer (`test_vim_keymap.py`),

  does not touch app-level test files; if SP5 finds it must add app-level assertions, stop and escalate to the main agent for coordination.

- **`Action` alias blast radius (N25, verified)**: `keymaps/__init__.py` does not re-export this alias,

  `docs/` has zero references in full text — the rename blast radius is confined to the single file `keymaps/base.py`; if any external reference is found during implementation

  escalate immediately; do not expand files on your own.

## Decision Gates (do not occupy a wave, handled after closeout)

| Gate | Item | Required Input | Decision Result (2026-09-25) |
|---|---|---|---|
| G1 | **N8** ctrl+digit uses kitty CSI-u | Manually verify in Windows Terminal / cmd whether `ctrl+1..9` is reachable (plan requires manual verification); two options: keep kitty binding + document terminal requirement, or rebind to `alt+digit` | **Deferred (⏸)**: keep kitty as-is + note "await full fix after KeyBinding is refactored in WT"; handle together with N19's `FOCUS_EDITOR_KEY` at that time **(2026-10-01 backfill: has been superseded by keybinding-fix-wt — ctrl+/ fix landed, ctrl+1 covered by Phase B win32-input-mode, legacy terminal limitation annotated in bilingual manual PB4; see [keybinding-fix-wt-plans/overview.md](../keybinding-fix-wt-plans/overview.md))** |
| G2 | **N18** action `quit` registered but UI unreachable | Choose one of three (prefer ①: `YateApp.action_quit` calls `editor.execute_action("quit")`, landing point `yate/app.py`; ③ delete vsc redundant binding, landing point `keymaps/vsc.py`) | **Option ① landed (✅)**: implemented by main agent (separate commit after wave) — app.py routing change + smoke quit scenario docstring synced + pilot spy guard |
| G3 | **N30** L0 config lazy import L2 theme | Architecture review: choose between sinking / injecting callback, sync registration in `architecture-boundaries.md` (similar to R11 freeze) | **Deferred (⏸)**: note "refactor plan next time"; file separately at that time + register architecture rule **(2026-10-01 backfill: ✅ N30 landed via theme-layer-refactor — config.py injects callbacks register_theme / load_theme_paths, rule R4 registered; see [theme-layer-refactor-plans/overview.md](../theme-layer-refactor-plans/overview.md))** |

Also: **N1 (save writes back with original EOL) is a behavior change** — implemented with SP1 wave one + automated round-trip guard,

after reporting, ask the user to do one manual confirmation on a real CRLF file; if unsatisfied, can roll back at low cost.

## Execution Conventions (same as P1 waves)

1. **Step 0 current-state review**: before starting each sub-plan, verify against current code one by one the anchor line numbers and "still exists",

   record deviations in the sub-plan and sync to the original P2; fixed/obsolete items are exempt from implementation, only backfilled.

2. **Explicit authorization in task brief**: sub-agents may only modify files listed in the task brief (the exclusive domains in this index); `yate/` product source

   modifications must be explicitly authorized file by file in the task brief. Out-of-scope findings (similar issues, adjacent defects) are all escalated and registered, not fixed on the fly.

3. **Layered verification**: sub-agents only run their own `pyright <files>` + `pytest <test files>` and attach real output;

   the main agent runs the full gate + smoke test at closeout (**smoke test not concurrent**, one wave at a time).

4. **Concurrency limit**: 4 / 3 sub-agents per wave, both below the rule limit of 6; spawn configured with explicit `acceptEdits`.

5. **Commit cadence**: one commit per wave (after main agent reviews all diffs); decision gate items committed separately.

6. **Documentation backfill**: at each wave closeout sync three places — line-by-line `✅` notes in the original P2, [review.md](../../reviews/2026-09-16-full-review.md)

   check the corresponding items, this README status table; deviations from plan (anchor drift, approach calibration) must be explicitly recorded.
