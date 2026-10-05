# python-code-review Remediation Plan (83 Review Items Disposition)

> **Implementation Status**: ✅ Implemented — full verification on 2026-10-05: the document's self-description matches the code artifacts.

- **User Instruction (2026-10-03)**: Attempt to fix every registered item, even those marked "won't fix" at source; only keep records of those verified to be truly unfixable without action; after fixes are complete, backfill all fixed issues.

- **Branch / worktree**: `fix/python-code-review` @ `<worktree>` (sandbox has self-verified it points to this worktree).

- **Baseline Gate Measurement** (`2c124a7`): pyright `yate/ tests/ tools/` → 0 errors; `pytest tests/ -q` → all green.

## I. Goals and Non-Goals

**Goals**

1. For R-01…R-83, **verify first, then fix** each item: a sub-agent's finding must be re-checked by the main agent reading the code and confirmed true before touching code; if the verification doesn't hold (false positive) or it conflicts with a hard architectural rule, register the reason in the disposition table and skip it (expected only R-19, which directly conflicts with R10).

2. Behavior-changing fixes (R-09/R-10/R-20/R-33/R-34/R-57/R-58/R-60/R-61/R-20, etc.) must be accompanied by regression test cases.

3. Final full gate: pyright strict zero diagnostics + pytest all green + `tests/test_architecture.py` passes + coverage `--cov-fail-under=75`; backfill the review record README quick-reference table with closed-loop status.

**Non-Goals**

- No refactors not registered in the review (8-component theme subscription consolidation R-31, scrollbar theme helper R-26, pack spec deduplication R-66, etc. are implemented only within the registered scope, not expanded).

- No upgrade of Textual / tree-sitter; no changes to the two-table shared structure beyond R-42 (R-42 adopts the minimal "emulator reuses legacy codec" approach).

## II. Alternative Approaches and Rejection Rationale

| Approach | Rejection Rationale |
|---|---|
| All 83 items done serially by the main agent | `tools/` and `tests/` files do not overlap and can be dispatched in parallel per subagent-workflow; doing all serially needlessly prolongs the cycle (parallel part rejected; `yate/` still edited by the main agent personally — sub-agents forbidden from modifying product source) |
| Dispatch sub-agents to modify `yate/` in parallel | Violates subagent-workflow §I.3 (sub-agents must not modify product source), infeasible |
| Register but not fix SUGGESTION-level items | User instruction explicitly states "fix regardless of whether marked don't-fix", rejected |
| "Fix" R-19 in a way other than R10 (let unconsumed keys bubble) | Violates architectural rule R10 (one keypress dispatched only once), an **unfixable** item; keep current state and register |

## III. Execution Waves (files mutually exclusive; each wave committed separately and verified within the wave upon completion)

```mermaid
flowchart LR
    V[Verify R-01..R-83] --> W1[W1 yate core L4/L1]
    W1 --> W2[W2 Scheduling layer L3]
    W2 --> W3[W3 editor_view]
    W3 --> W4[W4 L0 leaf pkg core/lsp/syntax]
    W4 --> W5[W5 L0 leaf pkg term/keyproto]
    W5 --> W6[W6 keymaps/services/extensions]
    W1 & W2 & W3 & W4 & W5 & W6 --> G1[In-wave gate + commit]
    G1 --> P1[P1 sub-agent batch1: tools/ + pack]
    G1 --> P2[P2 sub-agent batch2: tests/ first half]
    G1 --> P3[P3 sub-agent batch2: tests/ second half+conftest]
    P1 & P2 & P3 --> F[Main agent reviews landed results + reruns gate]
    F --> W7[W7 regression case strengthening + architecture tests]
    W7 --> FINAL[Full gate + README backfill + changelog]
```

### W1 yate core L4/L1 (main agent)

- Files: `yate/dist_meta.py` (R-01), `yate/config.py` (R-02/R-03), `yate/cli.py` (R-04/R-05), `yate/logs.py` (R-06), `yate/session.py` (R-07/R-08).

- Acceptance: `.venv\Scripts\python.exe -m pyright yate/` → 0; `.venv\Scripts\python.exe -m pytest tests/test_config.py tests/test_crash.py tests/test_session*.py tests/test_diag*.py -q` → all green.

### W2 Scheduling layer L3 (main agent)

- Files: `yate/document_flows.py` (R-09/R-10 convergence point/R-14/R-15), `yate/commands.py` (R-10/R-11), `yate/prompt_completion.py` (R-09 alignment), `yate/completion.py` (R-12/R-13), `yate/shell_flows.py` (R-16), `yate/diagnostics.py` (R-17), `yate/window_flows.py` (R-18).

- Key decision: R-09/R-10 relative paths and `~` expansion **uniformly converge at the `document_flows._open_document` entry point** done once (`expanduser` + workspace root relativization); `_edit` / `_diff` / `_submit_open` all go through this entry to avoid three places each drifting in口径.

- Acceptance: pyright `yate/` 0; `pytest tests/test_command_path_args.py tests/test_completion_popup.py tests/test_diff_integration.py tests/test_shell.py -q` all green.

### W3 editor_view (main agent)

- Files: `yate/editor_view/palette.py` (R-20/R-29), `editor.py` (R-21/R-22), `terminal.py` (R-23), `diffview.py` (R-24/R-25), `scrollbars.py` + three components (R-26), `chrome.py` (R-27), `completion.py` (R-28), `manual.py` (R-30), 8 components + `theme.py` (R-31). R-19 registered as "not fixed per R10".

- Acceptance: pyright `yate/` 0; `pytest tests/test_palette.py tests/test_diffview.py tests/test_terminal*.py tests/test_manual.py -q` all green; `pytest tests/test_architecture.py -q` all green (T1/T2 guards no regression).

### W4 L0: editor_core / editor_lsp / editor_syntax (main agent)

- Files: `yate/editor_lsp/manager.py` (R-32/R-34/R-36), `protocol.py` (R-35), `yate/editor_core/buffer.py` (R-33/R-37), `ts_backend/languages.py` (R-38).

- Key decision: R-34 UTF-16 conversion adds BMP-only fast path (`line.isascii()` or prescan) to avoid ASCII hot-path perf regression; new regression case placed in `tests/test_lsp.py`.

- Acceptance: pyright 0; `pytest tests/test_lsp.py tests/test_editor_core.py -q` all green (including new R-33/R-34 cases).

### W5 L0: editor_term / keyproto (main agent)

- Files: `yate/editor_term/emulator.py` (R-39/R-40/R-41/R-42/R-46), `pty_proc.py` (R-43), `shells.py` (R-44), `yate/keyproto/frames.py` (R-45).

- Key decision: R-42 lets the emulator key→terminal-sequence path reuse `keyproto.legacy.textual_key_to_raw` (L0→L0 edge, explicitly permitted in docstring), deleting the local `_MOD_ARROWS` drift copy; R-39 incremental decoder held on the emulator instance.

- Acceptance: pyright 0; `pytest tests/test_terminal*.py tests/test_keyproto.py -q` all green.

### W6 keymaps / services / extensions (main agent)

- Files: `yate/keymaps/vim.py` (R-57/R-60/R-61), `yate/keymaps/base.py` (R-63), `yate/services/workspace.py` (R-59/R-62), `yate/services/extensions.py` (R-64), `yate/extensions/python_lsp.py` (R-58), `yate/extensions/csharp_highlight.py` (R-65).

- Key decision: R-57/R-61 vim semantics fixes must first be verified against real vim behavior (`d2dd` deletes 2 lines, visual-mode `"v` enters register-wait), with new regression cases locking them; R-58 selects posix per `os.name != "nt"`.

- Acceptance: pyright 0; `pytest tests/test_vim*.py tests/test_keymaps*.py tests/test_workspace.py tests/test_python_lsp_ext.py -q` all green.

### P1 tools/ + pack/ (sub-agent batch 1, acceptEdits; main agent reviews)

- Member 1 (exclusive `tools/smoke_test/**`, `tools/changelog/**`): R-47/R-48/R-49/R-50/R-51/R-52/R-53.

- Member 2 (exclusive `tools/pack/**`, `tools/release/**`, `pack/`): R-54/R-55/R-56/R-66.

- Acceptance (main agent reruns): pyright `tools/` 0; `pytest tests/test_smoke*.py tests/test_pack*.py tests/test_release*.py tests/test_changelog*.py -q` all green.

### P2/P3 tests/ (sub-agent batch 2, acceptEdits; main agent reviews)

- Member 3 (exclusive `tests/conftest.py`, `tests/test_app_textual.py`, `tests/test_command_path_args.py`, `tests/test_completion_popup.py`, `tests/test_action_table.py`, `tests/test_clipboard.py`, `tests/test_key_notation.py`, `tests/test_diff_integration.py`): R-67/R-68/R-69/R-70/R-71/R-72/R-73/R-75/R-77 (shared helpers for R-69/R-70/R-71 land in conftest.py, owned exclusively by this member to avoid conflict with others).

- Member 4 (exclusive `tests/test_lsp.py`, `tests/test_cli.py`, `tests/test_editor_core.py`, `tests/test_terminal.py`, `tests/test_pty_proc.py`, `tests/test_trust.py`, `tests/test_pack_wiki.py`, `tests/test_screensaver.py`): R-74/R-76/R-78/R-79/R-80/R-81/R-82/R-83.

- Acceptance (main agent reruns): pyright `tests/` 0; `pytest tests/ -q` all green; after theme-leak fix in test_app_textual, all-file sequential execution with no cascading failures.

### W7 regression case strengthening (main agent)

- Beyond cases landed across waves, uniformly verify: R-33 (last-line p), R-34 (non-BMP line), R-57/R-61 (vim count/register), R-58 (Windows backslash), R-59 (2048 boundary Chinese), R-20 (single-result Down does not execute), R-40 (OSC interrupted escape) all have locked cases; if missing, add in the corresponding test file.

## IV. Disposition Table (per-item conclusion backfill)

**Actual execution record (2026-10-03 closed loop)**:

| Group | Items | Disposition | Landing |
|---|---|---|---|
| Not fixed | R-19 | Directly conflicts with architectural rule R10, unfixable, keep current state (verification record in review doc) | — |
| Fixed | R-01…R-08 | ✅ Fixed (`90ad524`; `Document.resolved_path` caching involves `editor_core/document.py`, W1 file list deviated, recorded per plan §V) | W1 |
| Fixed | R-09…R-18 | ✅ Fixed (`5a25613`; path expansion converged at `DocumentFlows.resolve_input_path`, `:sp`'s "current file directory" semantics unaffected) | W2 |
| Fixed | R-20…R-31 (except R-19) | ✅ Fixed (`11b4a9d`; R-31 converges 9 subscription boilerplate via `theme.attach/detach` helper, setattr explicit-intent precedent same as `apply_slim_scrollbars`; editor.py's original instance method `apply_scrollbar_theme` also converged into a module-level helper) | W3 |
| Fixed | R-32…R-38 | ✅ Fixed (`22ca26e`; UTF-16 conversion with `isascii()` fast path, `OpenDocState` adds `doc` ref for receiving side conversion) | W4 |
| Fixed | R-39…R-46 | ✅ Fixed (`c8293d9`; R-42 shares table via `keyproto.legacy.modified_key_sequence`, emulator local drift copy deleted) | W5 |
| Fixed | R-57…R-65 | ✅ Fixed (`5c51180`; R-57/R-61 are behavior changes, `test_vim_keymap.py`'s original `test_visual_quote_then_v_exit_does_not_leak_the_wait_state` locked defective behavior, rewritten per new semantics as `test_visual_quote_then_v_names_the_register`) | W6 |
| Fixed | R-47…R-56, R-66 | ✅ Fixed (sub-agent tools-fixer landed, `ad7619a`; includes new `tools/_util.py`, `pack/_common.py`) | P1 |
| Fixed | R-67…R-73, R-77 | ✅ Fixed (sub-agent tests-fix-a landed, `bea5e6a`; shared helpers converged into `tests/conftest.py`) | P2 |
| Fixed | R-74…R-76, R-78…R-83 | ✅ Fixed (sub-agent tests-fix-b landed, `036073b`) | P3 |
| Regression cases | R-20/R-32/R-33/R-34/R-39/R-40/R-42/R-57/R-58/R-59/R-61 | ✅ Locked (main agent `c07b9b5` + `867acea`; LSP private-helper access adds file-level pyright pragma per `test_workspace_filter` precedent) | W7 |

**Gate measurement (final, run by main agent personally)**:

- `pyright yate/ tests/ tools/ pack/` → **0 errors, 0 warnings**;

- `pytest tests/ -q --cov=yate --cov-fail-under=75` → **all green, coverage 91.26%**;

- `pytest tests/test_architecture.py -q` → **22 passed**.

**Deviation log**:

1. An unplanned `1852fc5 Merge branch 'master'` appeared on the branch (sub-agent violated git-op rules; brought in content from the user's rule commit `3fe93c6` added on master — the 100-request-limit continuation hard rule; content is legitimate and retained).

2. tests-fix-a produced zero landings for ~5 minutes on first round (liveness probe sent, not declared dead), then normally produced all 9 owned files; no rebuild triggered.

3. **R-72 review record mislabeled file**: `test_app_textual.py:429/231` actually contains no hardcoded debounce sleep; the real target is `tests/test_diffview.py:231/429` (not in any member's exclusive list). Main agent took over the fix (`wait_until` polling replacing two `asyncio.sleep`), see the test_diffview commit before `b0d1a3c`.

4. **R-81 actual-state deviation**: the wiki missing/stale list product side uses `print()` to stdout (`tools/pack/wiki.py`), not stderr as the task spec assumed; tests-fix-b asserts stdout per actual behavior. If the report is required to go to stderr it's a product change, registered as a follow-up product review item.

5. **R-79 derived product-side residue**: trust loading parses U+FFFD mojibake lines as relative paths against cwd into the trust set (discovered by tests-fix-b in practice); this round only deleted the assertion per the review record, product-side behavior registered as a follow-up review item.

6. Rest executed per plan, no scope/threshold deviation.

## V. Risk List and Rollback

| Risk | Mitigation / Rollback |
|---|---|
| R-34 UTF-16 conversion affects all LSP message paths | BMP fast path + real pyright-langserver smoke (existing test_lsp fake-server matrix) + separate commit, revertable individually |
| R-33/R-57/R-61 change user-visible vim behavior | Verify real vim semantics first, lock with cases before implementing; separate commit |
| R-42 emulator local table deletion causes key-sequence drift | `tests/test_terminal.py` re-exports contract cases as fallback; run full terminal cases before committing |
| R-62 ignore cache introduces stale entries | Cache key includes (path, mtime); `tests/test_workspace.py` full regression |
| R-31/R-26/R-69/R-70/R-71 horizontal refactor touches multiple files | Each item separate commit; architecture tests T1/T2 and pyright gate per wave |
| Sub-agent zero output (historical pitfall) | spawn config explicitly acceptEdits, spawn and liveness-probe close in same round, batch size 2, only trust landed results; after declaring dead, main agent executes directly, no team rebuild |
| Cross-wave type coupling (e.g. `open_path_async` return value change) | Full pyright gate per wave; cross-wave signature changes finalized once in W2 |

Rollback path: each wave is a separate commit; if any wave's gate is not green, revert that wave's commit and redesign; master is unaffected (entire process on worktree branch).

## VI. Final Gate (run by main agent personally, exit code 0 required for closure)

```powershell
.venv\Scripts\python.exe -m pyright yate/ tests/ tools/
.venv\Scripts\python.exe -m pytest tests/ -q --cov=yate --cov-fail-under=75
.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q
```

Final actions: shutdown sub-agents → delete team → full gate → backfill this plan's "disposition table" with real results and deviation log → backfill `.trae/reviews/README.md` quick-reference table and round summary table → commit per wave per `git-commit-message.md` (commit only, no push).
