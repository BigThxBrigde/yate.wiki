# P1 Suggestion Subplan Split Overview

> Source: [code-review-fix-suggestions-plan-b.md](../code-review-fix-suggestions-plan-b.md) (2026-09-24 re-checked version).
> 36 items remain, of which S7 was already fixed with the PR #13 review (archived in the original text); **35 items pending implementation → split into 7 subplans**.
>
> **Split principles**: ① file exclusivity — the exclusive file lists of any two subplans have zero overlap, allowing safe parallelism;
> ② domain cohesion — items in the same file / subsystem go into the same subplan; ③ independently verifiable — every subplan
> can be closed out with its own pyright run + its own pytest files.
>
> **Normative source hierarchy**: item-level evidence, strategies, and test essentials treat the original P1 text as the **single normative source** (do not guess from common sense);
> the files in this directory only define packaging, boundaries, ordering, and acceptance. Item semantics must not be rewritten in this directory.

## 1. Subplan Overview

| Subplan | Items | Exclusive files (only these may be modified) | Size | Wave |
|---|---|---|---|---|
| [SP1](code-review-fix-p1-syntax-highlight-perf-plan-a.md) syntax highlighting kernel performance | S1 S2 | `yate/editor_syntax/regex_backend.py`, `tests/test_highlight.py` | M | 2 |
| [SP2](code-review-fix-p1-terminal-subsystem-plan-b.md) terminal subsystem robustness | S6 S10 S16 S32 S43 | `yate/editor_term/emulator.py`, `yate/editor_term/pty_proc.py`, `yate/editor_view/terminal.py`, `tests/test_terminal_emulator.py`, `tests/test_pty_proc.py`, `tests/test_terminal.py` | M | 2 |
| [SP3](code-review-fix-p1-editor-view-rendering-plan-c.md) editor_view rendering and interaction | S4 S12 S13 S14 S15 S17 S28 S37 S40 S42 | `yate/editor_view/editor.py`, `yate/editor_view/explorer.py`, `yate/editor_view/panes.py`, `yate/editor_view/manual.py`, `tests/test_app_textual.py` | L | 1 |
| [SP4](code-review-fix-p1-keymaps-and-completion-plan-d.md) keymaps and completion semantics | S30 S31 S35 S38 | `yate/completion.py`, `yate/keymaps/vim.py`, `yate/keymaps/registry.py`, `tests/test_completion_popup.py`, `tests/test_vim_keymap.py`, `tests/test_registries.py` | S | 2 |
| [SP5](code-review-fix-p1-services-and-logs-plan-e.md) services and logs robustness | S5 S11 S33 S34 S36 S39 (decision gate) | `yate/logs.py`, `yate/services/workspace.py`, `yate/services/extensions.py`, `yate/services/trust.py`, `tests/test_crash.py`, `tests/test_tracing.py`, `tests/test_workspace_filter.py`, `tests/test_extensions.py`, `tests/test_trust.py` | M | 3 |
| [SP6](code-review-fix-p1-test-hygiene-and-document-plan-f.md) test hygiene and document kernel | S20 S21 S29 S41 | `tests/test_lsp.py`, `tests/test_theme_palettes.py`, `tests/test_editor_core.py`, `yate/editor_core/document.py` | S | 3 |
| [SP7](code-review-fix-p1-toolchain-plan-g.md) toolchain | S22 S23 S25 S27 | `tools/changelog/cli.py`, `tools/changelog/segments.py`, `tools/release/cli.py`, `tests/test_changelog_tool.py`, `tests/test_release_tool.py` | S | 1 |

Size scale: S = local changes within a single file; M = crosses methods / needs new guards; L = multi-file coordination or contains a preceding decision.

## 2. Waves and Dependencies

The subplans have **no hard dependencies** between them (zero file overlap); the waves exist only to control concurrency risk (Textual pilot / smoke-type
tests fail sporadically when run concurrently, see subagent-workflow §3.3); batch sizes are kept at 2–3.

```mermaid
flowchart TD
    P1["P1 plan: 35 items pending"] --> W1
    subgraph W1["Wave 1 (2 parallel)"]
        SP3["SP3 editor_view rendering and interaction (L, 10 items)"]
        SP7["SP7 toolchain (S, 4 items)"]
    end
    subgraph W2["Wave 2 (3 parallel)"]
        SP1["SP1 syntax highlighting performance (M, 2 items)"]
        SP2["SP2 terminal subsystem (M, 5 items)"]
        SP4["SP4 keymaps and completion (S, 4 items)"]
    end
    subgraph W3["Wave 3 (2 parallel)"]
        SP5["SP5 services and logs (M, 6 items, including the S39 decision gate)"]
        SP6["SP6 test hygiene and document kernel (S, 4 items)"]
    end
    W1 --> G1["Gate 1: pyright across the repo + full pytest + smoke"]
    W2 --> G2["Gate 2: same as above"]
    W3 --> G3["Gate 3: same as above"]
    G1 --> G2 --> G3 --> FIN["Doc backfill (original P1 text + this table + review.md) → commit"]
```

SP3 is placed alone in Wave 1 and goes first: it has the most items, all on the rendering hot path, so regressions surface early;
SP7 carries no editor risk and accompanies it as a lightweight concurrency partner.

## 3. Execution Conventions

1. **Mandatory step 0 status re-check**: before starting each subplan, confirm item by item against the evidence line numbers in the original P1 text that the defects are still present
   (lesson from P0: plan status lags behind the code); the conclusion (still present / already fixed / shape changed) goes into the implementation report;
   if the shape changed, revise the approach per the spirit of the original P1 strategy and backfill the original P1 text.
2. **Product source authorization**: SP1–SP6 involve `yate/` modifications; per subagent-workflow §1.3,
   the main agent must **explicitly authorize the `yate/` files within the exclusive list** in the task order; anything outside the list is untouchable.
   SP7 only involves `tools/` and `tests/` and can be dispatched directly.
3. **Verification division of labor**: subagents only run pyright (their own files) + their own pytest files; **the full pytest run and the
   smoke test are executed uniformly by the main agent at each wave's closeout; smoke tests are never concurrent**.
4. **Reporting discipline**: change list (file:line) + measured commands and exit codes + unresolved items; it only counts after the main agent re-checks the
   committed diff, and re-runs that member's tests and pyright.
5. **Status backfill**: as soon as a subplan completes, backfill the original P1 text (using the same "✅ fixed" annotation format as P0) and this table;
   if a wave's gate does not pass, that wave does not count as complete.

## 4. Status Tracking

| Subplan | Status | Completion date | Guards / commits |
|---|---|---|---|
| SP1 | ✅ Completed (S1 S2, 2 new guards added) | 2026-09-24 | pyright 0 diagnostics; test_highlight/syntax_engine 36 passed |
| SP2 | ✅ Completed (S6 S10 S16 S32 S43, 8 new guards added; S10 call-site calibration recorded in the original P1 text; the broad-catch comment observation at pty_proc.py:501 was subsequently addressed in a later batch) | 2026-09-24 | pyright 0 diagnostics; test_terminal_emulator/pty_proc/terminal 141 passed 3 skipped |
| SP3 | ✅ Completed (S4 re-checked as already fixed, no implementation needed; dedicated guard assertions for S12/S13/S14/S15/S17/S37/S40 all added — 8 new; the mount-time scroll_to drop gap uncovered by the S17 guard was fixed on 2026-09-25 — `PaneHost.restore_scroll` retry + `capture_active` preventing placeholder write-back, guard upgraded end-to-end) | 2026-09-24 | pyright 0 diagnostics; test_app_textual/explorer/panes 166 passed; smoke 87/87 · 907 checks |
| SP4 | ✅ Completed (S30 S31 S35 S38, 8 new guards added; S30 required differential detection covering widget-level Esc direct-close, calibration recorded in the original P1 text) | 2026-09-24 | pyright 0 diagnostics; test_completion_popup/vim_keymap/registries 97 passed |
| SP5 | ✅ Completed (S5 S11 S33 S34 S36 S39 minimal hardening — user decision, 10 new guards added; the two existing assertions in S36 were rewritten in sync with the defect fix, S11 deep-link uses a synthetic chain; the misleading `:trust` feedback observation was fixed in a later batch — trust_workspace returns bool, reports an error and aborts loading when refused) | 2026-09-24 | pyright 0 diagnostics; test_crash/tracing/workspace_filter/extensions/trust 129 passed 1 skipped |
| SP6 | ✅ Completed (S20 S21 S29 S41, 3 new guards added; the S41 cache invalidation boundary was recorded) | 2026-09-24 | pyright 0 diagnostics; test_lsp/theme_palettes/editor_core 153 passed 1 skipped |
| SP7 | ✅ Completed (S22/S23/S25/S27, 6 new guards added) | 2026-09-24 | pyright 0 diagnostics; test_changelog/release 59 passed |

## 5. Unified Gates (same as P0)

```
python -m pyright yate/ tests/ tools/    # zero diagnostics
python -m pytest tests/ -q               # fully green
python -m tools.smoke_test run --fail-only   # all scenarios pass (exit 0)
```

Architecture boundaries follow `architecture-boundaries.md` R1–R11 (no new Protocol / TYPE_CHECKING;
the S28 probe uses public methods + a frozen dataclass, without introducing protocol classes).
