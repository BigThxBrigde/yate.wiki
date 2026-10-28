# perf-audit-fixes Overview

Source: [review log](../../reviews/2026-10-26-perf-audit.md) (single source of truth; all 21 findings were personally re-verified by the main agent, including `file:line` evidence). This directory (overview + sub-plans a–j) is the single normative source for all sub-agent task assignments—members must not guess from common sense, and must execute only per their assigned sub-plan.

## I. Goals and Non-Goals

**Goal**: Fix all 21 performance findings P1–P21 from the review log, achieving zero pyright strict diagnostics, all-green pytest (`-n auto`), 37 passing architecture tests, and coverage `--cov-fail-under=75`.

**Non-goals** (explicitly excluded; to be scoped separately):

1. LSP incremental sync protocol (range/rangeLength)—P5 only does version comparison + lazy materialization;

2. tree-sitter `Tree.edit()` incremental parsing—P15 only does the three local fixes of dual encoding / Parser cache / endpoint incremental decode; full-document re-parsing keeps the existing v1 trade-off;

3. `_refresh_views` on-demand view dirty-flag architecture refactor—P3 conservatively retains the full `content_changed()` (multi-pane cost not yet eliminated), only doing "unconsumed keys don't refresh + chrome text short-circuit + which-key early return";

4. rope / segmented-buffer and other data-structure-level rewrites.

## II. Alternatives Considered and Rejection Rationale

- **Single member serially fixing everything**: Rejected—items are independent, files can be exclusively partitioned (user explicitly required parallelism).

- **One sub-agent per finding**: Rejected—findings touching the same file must go to the same member (file-exclusivity discipline); group by file into waves.

- **P1 lands incremental undo delta directly**: Adopted as the target approach; if implementation reveals uncontrolled undo-semantics regression risk (undo granularity / redo / multi-cursor restore / content_version advancement), fall back to "snapshot deduplication" (reuse before tuple + changed-range comparison + early-return hoist), log the in-memory residency issue as a TODO, and explicitly register the deviation in §VI execution log.

- **P2 executes in the same wave as P1**: Rejected—the changed-line-range API consumed by P2 must first be landed by P1 (same-file dependency), so P2 is a standalone Wave d.

- **P7 switches to to_thread**: Rejected—Textual worker exit semantics and thread-model changes carry high risk; instead maintain the word set incrementally per line (line-level cache reuse), keeping the existing worker.

- **P20 full mtime directory signature**: Rejected—signature computation for a large repo is itself O(entries); instead use a short-TTL cache (default 5s) + explicit invalidation, shared by palette and project-wide search.

## III. Execution Environment and Waves

worktree `d:\Programming\yate-perf-audit`, branch `enh/perf-audit`; interpreter is always `.venv\Scripts\python.exe` (sandbox has self-verified `import yate` points to this worktree).

All member commands first `Set-Location d:\Programming\yate-perf-audit`.

```mermaid

flowchart TD

    A0["Wave a：3 并行<br/>A1 plan-a lsp-sync (P6+P5+P10a)<br/>A2 plan-b terminal (P9)<br/>A3 plan-c leaf-packs (P15+P19+P20)"]

    B0["Wave b：3 并行<br/>B1 plan-d core-model (P1+P13+P14+P2API)<br/>B2 plan-e core-misc (P12+P18+P16)<br/>B3 plan-f ui-refresh (P3+P21+P10b)"]

    C0["Wave c：3 并行<br/>C1 plan-g mouse-completion (P4+P7)<br/>C2 plan-h prompt-search (P8)<br/>C3 plan-i lsp-diag (P11)"]

    D0["Wave d：1 串行<br/>D1 plan-j highlighting (P2)"]

    E0["Wave e：主代理收尾<br/>评审 → 门禁 → 回填 → 提交"]

    A0 --> B0 --> C0 --> D0 --> E0

```

| Member | Sub-plan | Items | Exclusive product files | Related tests (editable) |
|---|---|---|---|---|
| A1 | [plan-a](perf-audit-fixes-lsp-sync-plan-a.md) | P6, P5, P10a | `yate/editor_lsp/manager.py`, `yate/editor_lsp/client.py` | test_lsp.py, test_lsp_parsing.py, test_app_lsp.py, test_python_lsp_ext.py, test_completion_popup.py |
| A2 | [plan-b](perf-audit-fixes-terminal-plan-b.md) | P9 | `yate/editor_term/emulator.py`, `yate/editor_view/terminal.py` | test_terminal_emulator.py, test_terminal.py, test_pty_proc.py, test_app_terminal.py |
| A3 | [plan-c](perf-audit-fixes-leaf-packs-plan-c.md) | P15, P19, P20 | `yate/editor_syntax/ts_backend/backend.py`, `yate/services/extensions/lua/library.py`, `yate/services/extensions/loader.py`, `yate/services/workspace.py` | test_ts_backend.py, test_syntax_engine.py, test_extensions.py, test_lua_extensions.py, test_workspace_filter.py, test_app_palette.py |
| B1 | [plan-d](perf-audit-fixes-core-model-plan-d.md) | P1, P13, P14, P2-API | `yate/editor_core/buffer.py`, `yate/editor_core/document.py` | test_editor_core.py, test_document_chunked.py, test_session.py, test_clipboard.py, test_textobjects.py, test_vim_keymap.py |
| B2 | [plan-e](perf-audit-fixes-core-misc-plan-e.md) | P12, P18, P16 | `yate/editor_core/search.py`, `yate/editor_core/words.py`, `yate/editor_core/chunked.py` | test_project_search.py, test_chunked.py, test_hex_view.py, test_app_find.py, test_app_find_replace.py |
| B3 | [plan-f](perf-audit-fixes-ui-refresh-plan-f.md) | P3, P21, P10b | `yate/editor.py`, `yate/editor_view/chrome.py`, `yate/editor_view/statusbar.py`, `yate/editor_view/tabbar.py`, `yate/editor_view/whichkey.py` | test_chrome.py, test_whichkey_panel.py, test_whichkey_flows.py, test_mode_chip.py, test_app_render.py, test_app_panes.py |
| C1 | [plan-g](perf-audit-fixes-mouse-completion-plan-g.md) | P4, P7 | `yate/flows/mouse_flows.py`, `yate/editor.py`, `yate/editor_view/completion.py`, `yate/flows/completion_flows.py` | test_app_mouse.py, test_completion_popup.py, test_prompt_completion.py, test_app_render.py, test_app_panes.py |
| C2 | [plan-h](perf-audit-fixes-prompt-search-plan-h.md) | P8 | `yate/flows/prompt_flows.py` | test_app_find.py, test_modals.py, test_app_render.py |
| C3 | [plan-i](perf-audit-fixes-lsp-diag-plan-i.md) | P11 | `yate/editor_lsp/manager.py`, `yate/editor_view/editor.py` | test_lsp.py, test_app_lsp.py, test_highlight.py, test_app_render.py |
| D1 | [plan-j](perf-audit-fixes-highlighting-plan-j.md) | P2 | `yate/editor_view/highlighting.py` | test_highlighting.py, test_highlight.py, test_syntax_engine.py, test_app_render.py |

## IV. Discipline Clauses (binding on all members)

1. Spawn with explicit `bypassPermissions` (unattended); spawn and liveness-probe close in the same round;

2. File exclusivity: only modify the "exclusive product files + related tests" under your name; for any file outside the list, stop and escalate to the main agent;

3. Members do not run the full `-n auto` suite (to avoid concurrency interference), only their own test subset; the main agent runs the full suite after reclaiming;

4. Only trust persisted results: a member claiming completion is not completion—the main agent re-runs its pyright and its own tests before it counts;

5. Death判定 (liveness probe): probe `Recipient not found` / empty member table / `read:true` with no reply for minutes and zero file changes; on death, do not retry as-is—retry with reconfigured settings at most once, otherwise the main agent executes personally;

6. Any deviation from plan (interface signatures, window constants, implementation route) must be registered in §VI execution log of this overview;

7. After finishing, members run the acceptance command themselves and report with a real output summary (pass/fail counts)—not merely "done";

8. Code comments and docstrings are always in English (misc-rules §IV); zero pyright strict diagnostics is a hard gate; logs always use `tracing.get_logger` + lazy `%` placeholders.

## V. Risk List and Rollback

| Risk | Level | Mitigation |
|---|---|---|
| P1 undo-semantics regression (undo granularity/redo/multi-cursor/read-only) | High | Behavior-test guardrails (the 6 test files under plan-d); fallback "snapshot deduplication" route; explicit deviation registration |
| P3 conditional refresh causing view desync | Medium | Conservative approach (only touch `handle_raw_key` + chrome short-circuit); `test_app_render`/`test_app_panes` guardrails |
| P2 range diff interacting with debounce-worker cache | Medium | `take_dirty_range` consumed only on the sync path; `test_highlighting`/`test_highlight` guardrails |
| P9 frame-merging parse introducing terminal output latency feel | Low | Bounded-buffer upper-bound fallback; `test_terminal_emulator` guardrails |
| P20 TTL cache 5s window missing newly created files | Low | Short TTL + `invalidate()`; `test_workspace_filter` guardrails |

Rollback path: all work is committed per member on the `enh/perf-audit` branch; if any member fails, roll back their own commits (`git revert` or reset to before that member's commit) without affecting other members' artifacts; if the final gate fails, the whole branch is not merged.

## VI. Execution Log (2026-10-26 closing backfill)

| Item | Plan | Actual |
|---|---|---|
| Wave a three members | parallel 3 | A1 (P6+P5+P10a)/A2 (P9)/A3 (P15+P19+P20) done; own tests 129 / 179+3s / 230 passed; commits 50ac47d / 0609b83 / 8d07ad3 |
| Main-agent patch | plan-g contract extension | `buffer.py` added non-consuming read-only peek `dirty_range` (38adcd0); plan-d only landed the consuming `take_dirty_range` |
| Wave b three members | parallel 3 | B1 took the **target incremental-delta approach** (no fallback triggered)/B2/B3 done; own tests 440+1s / 171 / 81 passed; commits f80d8d0 / eb6b1cc / 79a970b |
| Wave c three members | parallel 3 | C1 (P4+P7)/C2 (P8)/C3 (P11) done; own tests 119 / 64 / 128 passed; commits edf79b3 / 57371b7 / 69e7c22 |
| Wave d one member | serial 1 | D1 (P2 range diff) done; 95 passed; commit 022280c |
| Review (code-review-expert) | full diff | **0 blocker / 2 major / 5 minor**, conclusion "needs iteration"; P1/P13/P15/P18 independent diffing and exhaustive verification show zero inconsistency |
| Wave f iteration | parallel 3 | F1 (M1 deleted-line line-number misalignment fix + M1 regression case red-then-green + F1 own pyright cleared)/F2 (M2 four test files cleared)/F3 (m1 case precision + m2 cancel_prompt hook + m3 cache sentinel) done; commits 310be7b / 78b4498 / 39f95be |
| Gate (main agent personally) | five items | pyright `yate/ tests/ tools/ pack/` **0 diagnostics**; `pytest tests/ -q -n auto` **3093 passed, 9 skipped**; architecture tests **37 passed**; coverage **92.03%** (threshold 75); smoke **1407/1407 checks, 117/117 scenarios, exit 0** |
| Deviation registration | — | see "Deviation Summary" below |
| m5 line-count sync | — | architecture-boundaries.md §III.7: `editor.py` re-tested 1229, `buffer.py` re-tested 1565 (perf-audit-fixes wave) |

### Deviation Summary (review m4 registered gaps; this section backfills)

1. A1: `settle_request` made a public method (pyright reportPrivateUsage, semantically equivalent);

2. B1: char-merge judgment slightly narrowed (cursor continuity + range overlap); `commit(before)` changed to prefix/suffix scan; `modified` judged True in the "out-of-band restore of identical text" edge case (was False); P13 uses suffix-sum + binary search (plan text said single linear pass)—same complexity order, semantically equivalent branch by branch;

3. B2: P18 comparison test placed in `tests/test_project_search.py` (words.py has no dedicated test file);

4. C1: frame-merge assertion anchor sunk from real MouseMove down to `refresh_ui_soon` (pilot naturally yields one frame per event);

5. C2: debounce-cancel hook equivalent implementation (early return on `active_mode` inside flow + explicit cancel on submit/reopen)—review m2 noted a remaining gap where the timer naturally expires, already fixed by F3 with a real hook in `Editor.cancel_prompt`;

6. D1: comparison assertion changed to hybrid comparison (`tokenize_line_sync` and the full backend have **pre-existing** output differences, unrelated to this change);

7. F1: `take_dirty_range` contract tightened to "structural add/delete rows covering to the last row"; existing cases `(0,1)` two assertions updated to `(0,4)`/`(0,3)`; `_scan_row_words` renamed public `scan_row_words` (docstring already described it as a test seam);

8. F2: test_chrome/whichkey each retain one trailing `# pyright: ignore[reportAttributeAccessIssue]` (inherent type difference of test spy, approved direction per review script); `test_whichkey_panel`'s `VisualType` imported from `textual.visual` (`textual.types` has no such export).

### take_dirty_range Contract Registration (tree-sitter incremental parse IKQQNO addendum)

- The consumer of `take_dirty_range` **keeps highlight-diff exclusivity**: the two sites `_rebuild_tokens_on_edit` (UI-thread sync rebuild consumer) and worker persist-and-discard (`highlighting.py` result-persist site `buf.take_dirty_range()`); no other consumer added;

- tree-sitter incremental parsing (IKQQNO) **ships its own line-snapshot diff**, does not consume buffer dirty range (deviates from 1/3 of the issue-fix direction; rationale in ts-incremental-parse-plan §II/§VII);

- The read-only peek consumer of `dirty_range` (completion) is unchanged.

### Leftovers

- An untracked temp file `pytest_out.txt` exists at the worktree root (a review-run artifact; `git clean` is blocked by the approval flow and was not cleaned; untracked, not part of the gate, can be manually deleted at any time);

- Branch `enh/perf-audit` is not pushed (awaiting explicit user request).
