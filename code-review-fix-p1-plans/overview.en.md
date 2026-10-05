# P1 Suggestion Sub-plan Breakdown Master Plan


> **Implementation status**: ✅ Implemented — 2026-10-05 full reconciliation: documentation self-description is consistent with code artifacts.

> Existing 36 items, of which S7 has been fixed via PR #13 review (original archived), **35 items pending implementation → split into 7 sub-plans**.

>

> **Splitting principle**: ① File exclusivity — the exclusive file lists of any two sub-plans have zero intersection, safe to parallelize;

> ② Domain cohesion — items of the same file / subsystem are grouped into the same sub-plan; ③ Independently verifiable — each sub-plan can run pyright + its own pytest to close out.

>

> **Spec source hierarchy**: item-level evidence, strategy, and test points take P1 original text as the **single source of truth** (don't guess from common sense);

> files in this directory only define packaging, boundaries, order, and acceptance. Item semantics must not be rewritten in this directory.



## I. Sub-plan Overview


| Sub-plan | Items | Exclusive files (only these may be modified) | Size | Wave |
|---|---|---|---|---|
| [SP1](code-review-fix-p1-syntax-highlight-perf-plan-a.md) Syntax Highlighting Kernel Performance | S1 S2 | `yate/editor_syntax/regex_backend.py`、`tests/test_highlight.py` | M | 2 |
| [SP2](code-review-fix-p1-terminal-subsystem-plan-b.md) Terminal Subsystem Robustness | S6 S10 S16 S32 S43 | `yate/editor_term/emulator.py`、`yate/editor_term/pty_proc.py`、`yate/editor_view/terminal.py`、`tests/test_terminal_emulator.py`、`tests/test_pty_proc.py`、`tests/test_terminal.py` | M | 2 |
| [SP3](code-review-fix-p1-editor-view-rendering-plan-c.md) editor_view Rendering & Interaction | S4 S12 S13 S14 S15 S17 S28 S37 S40 S42 | `yate/editor_view/editor.py`、`yate/editor_view/explorer.py`、`yate/editor_view/panes.py`、`yate/editor_view/manual.py`、`tests/test_app_textual.py` | L | 1 |
| [SP4](code-review-fix-p1-keymaps-and-completion-plan-d.md) Keymaps & Completion Semantics | S30 S31 S35 S38 | `yate/completion.py`、`yate/keymaps/vim.py`、`yate/keymaps/registry.py`、`tests/test_completion_popup.py`、`tests/test_vim_keymap.py`、`tests/test_registries.py` | S | 2 |
| [SP5](code-review-fix-p1-services-and-logs-plan-e.md) Services & Logs Robustness | S5 S11 S33 S34 S36 S39 (decision gate) | `yate/logs.py`、`yate/services/workspace.py`、`yate/services/extensions.py`、`yate/services/trust.py`、`tests/test_crash.py`、`tests/test_tracing.py`、`tests/test_workspace_filter.py`、`tests/test_extensions.py`、`tests/test_trust.py` | M | 3 |
| [SP6](code-review-fix-p1-test-hygiene-and-document-plan-f.md) Test Hygiene & Documentation Kernel | S20 S21 S29 S41 | `tests/test_lsp.py`、`tests/test_theme_palettes.py`、`tests/test_editor_core.py`、`yate/editor_core/document.py` | S | 3 |
| [SP7](code-review-fix-p1-toolchain-plan-g.md) Toolchain | S22 S23 S25 S27 | `tools/changelog/cli.py`、`tools/changelog/segments.py`、`tools/release/cli.py`、`tests/test_changelog_tool.py`、`tests/test_release_tool.py` | S | 1 |


Size calibration: S = single-file local change; M = cross-method / requires new guards; L = multi-file coordination or includes a prerequisite decision.



## II. Waves and Dependencies


Between sub-plans there are **no hard dependencies** (zero file intersection); waves only control concurrency risk (Textual pilot / smoke tests are prone to sporadic failures under concurrency, see subagent-workflow §三.3); batch size controlled at 2~3.


```mermaid

flowchart TD

    P1["P1 计划：35 条待实施"] --> W1

    subgraph W1["波次一（并行 2）"]

        SP3["SP3 editor_view 渲染与交互（L，10 条）"]

        SP7["SP7 工具链（S，4 条）"]

    end

    subgraph W2["波次二（并行 3）"]

        SP1["SP1 语法高亮性能（M，2 条）"]

        SP2["SP2 终端子系统（M，5 条）"]

        SP4["SP4 键映射与补全（S，4 条）"]

    end

    subgraph W3["波次三（并行 2）"]

        SP5["SP5 服务与日志（M，6 条，含 S39 决策门）"]

        SP6["SP6 测试卫生与文档内核（S，4 条）"]

    end

    W1 --> G1["门禁一：pyright 全仓 + pytest 全量 + 冒烟"]

    W2 --> G2["门禁二：同上"]

    W3 --> G3["门禁三：同上"]

    G1 --> G2 --> G3 --> FIN["文档回填（P1 原文 + 本表 + review.md）→ 提交"]

```


SP3 is placed alone in wave one with priority: most items, all on the rendering hot path, to surface regressions early;

SP7 carries no editor risk, serving as a lightweight concurrency partner alongside.



## III. Execution Conventions


1. **Step 0 mandatory current-state review**: before each sub-plan starts, confirm against P1 original text's evidence line numbers item by item that the defect still exists (P0 lesson: plan state lags behind code); conclusions (still present / already fixed / changed form) written into the implementation report; when form changes, revise the approach per the spirit of P1's original strategy and backfill the P1 original text.

2. **Product source authorization**: SP1–SP6 involve `yate/` modifications; per subagent-workflow §一.3, the main agent must **explicitly authorize the `yate/` files within the exclusive list** in the task brief; nothing outside the list may be touched. SP7 only involves `tools/` and `tests/`, and can be dispatched directly.

3. **Verification division**: sub-agents only run pyright (their files) + their pytest files; **full pytest and smoke tests are executed by the main agent at each wave's close**, smoke tests not in parallel.

4. **Report discipline**: change list (file:line) + actual commands and exit codes + unresolved items; main agent reviews the landed diff before it counts, and reruns that member's tests and pyright.

5. **Status backfill**: upon each sub-plan's completion, backfill the P1 original text (using P0's same "✅ fixed" annotation format) and this table; if a wave gate fails, that wave is not considered complete.



## IV. Status Tracking


| Sub-plan | Status | Completion Date | Guard / Commit |
|---|---|---|---|
| SP1 | ✅ Completed (S1 S2, 2 new guards added) | 2026-09-24 | pyright 0 diagnostics; test_highlight/syntax_engine 36 passed |
| SP2 | ✅ Completed (S6 S10 S16 S32 S43, 8 new guards added; S10 call-site calibration recorded in P1 original text; pty_proc.py:501 broad-catch annotation observation item filled in with subsequent batch processing) | 2026-09-24 | pyright 0 diagnostics; test_terminal_emulator/pty_proc/terminal 141 passed 3 skipped |
| SP3 | ✅ Completed (S4 re-reviewed as already fixed, exempt from implementation; S12/S13/S14/S15/S17/S37/S40 dedicated guard assertions all filled in — 8 new; S17 guard revealed a mount-phase scroll_to drop gap, fixed on 2026-09-25 — `PaneHost.restore_scroll` retry + `capture_active` anti-placeholder writeback, end-to-end guard upgraded) | 2026-09-24 | pyright 0 diagnostics; test_app_textual/explorer/panes 166 passed; smoke 87/87 · 907 checks |
| SP4 | ✅ Completed (S30 S31 S35 S38, 8 new guards added; S30 requires differential detection covering widget-level Esc direct close, calibration recorded in P1 original text) | 2026-09-24 | pyright 0 diagnostics; test_completion_popup/vim_keymap/registries 97 passed |
| SP5 | ✅ Completed (S5 S11 S33 S34 S36 S39 minimal hardening — user decision, 10 new guards added; S36 two existing assertions rewritten along with the defect fix, S11 deep link uses synthetic chain; `:trust` feedback misleading observation item fixed with subsequent batch processing — trust_workspace returns bool, errors out and aborts loading when rejected) | 2026-09-24 | pyright 0 diagnostics; test_crash/tracing/workspace_filter/extensions/trust 129 passed 1 skipped |
| SP6 | ✅ Completed (S20 S21 S29 S41, 3 new guards added; S41 cache invalidation boundary recorded) | 2026-09-24 | pyright 0 diagnostics; test_lsp/theme_palettes/editor_core 153 passed 1 skipped |
| SP7 | ✅ Completed (S22/S23/S25/S27, 6 new guards added) | 2026-09-24 | pyright 0 diagnostics; test_changelog/release 59 passed |



## V. Unified Gate (Same as P0)


```

python -m pyright yate/ tests/ tools/    # 零诊断

python -m pytest tests/ -q               # 全绿

python -m tools.smoke_test run --fail-only   # 全部场景通过（exit 0）

```


Architecture boundaries follow `architecture-boundaries.md` R1–R11 (adding new Protocol / TYPE_CHECKING is prohibited; S28's probe uses public methods + frozen dataclass, no protocol classes introduced).
