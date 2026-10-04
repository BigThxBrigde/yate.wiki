# python-code-review Remediation Plan (Disposition of 83 Review Entries)


- **Source review record**: [`../reviews/2026-10-03-python-code-review.md`](../reviews/2026-10-03-python-code-review.md) (master `2c124a7`, numbered R-01…R-83; 0 CRITICAL / 15 WARNING / 68 SUGGESTION).

- **User instruction (2026-10-03)**: Attempt to fix all registered items, even those marked "won't fix" in the source; only items verified to be genuinely un-fixable after investigation are retained as records without being addressed; backfill all fixed issues upon completion.

- **Branch / worktree**: `fix/python-code-review` @ `D:\Programming\yate-python-code-review` (sandbox has self-verified it points to this worktree).

- **Baseline gate measurement** (`2c124a7`): pyright `yate/ tests/ tools/` → 0 errors; `pytest tests/ -q` → all green.


## I. Goals and Non-Goals


**Goals**

1. For R-01…R-83, **verify first, then fix** each item: a subagent's finding must be re-examined and confirmed by the main agent against the actual code before any code is touched; items whose investigation does not hold up (false positives) or that conflict with hard architectural rules are recorded with a reason in the disposition table and skipped (expected only R-19, which directly conflicts with R10).

2. Behavior-changing fixes (R-09/R-10/R-20/R-33/R-34/R-57/R-58/R-60/R-61/R-20, etc.) must be accompanied by regression test cases.

3. Full gate at closeout: pyright strict with zero diagnostics + pytest all green + `tests/test_architecture.py` passes + coverage `--cov-fail-under=75`; backfill the closed-loop status into the review-record README quick-reference table.


**Non-Goals**

- No refactoring beyond what the review registered (8-component theme-subscription consolidation R-31, scrollbar theme helper R-26, pack spec deduplication R-66, etc. are implemented only within the registered scope, not expanded).

- No upgrade of Textual / tree-sitter; no changes to the two-table shared structure other than R-42 (R-42 uses the minimal "emulator reuses legacy codec" approach).


## II. Alternative Approaches and Rejection Rationale


| Approach | Rejection rationale |
|---|---|
| All 83 items done serially by the main agent | `tools/` and `tests/` files do not overlap and can be dispatched in parallel per subagent-workflow; doing everything serially needlessly stretches the timeline (parallel portion rejected; `yate/` still edited by the main agent personally — subagents are forbidden from modifying product source) |
| Dispatch subagents to modify `yate/` in parallel | Violates subagent-workflow §I.3 (subagents must not modify product source); infeasible |
| Register but don't fix SUGGESTION-level items | User instruction explicitly states "fix regardless of whether it's marked as not-to-fix"; rejected |
| "Fix" R-19 in a way other than R10 (let unconsumed keys bubble up) | Violates architectural rule R10 (a single keypress is dispatched only once); an **un-fixable** item — retain current state and record it |


## III. Execution Waves (files mutually exclusive; each wave committed separately and verified within the wave upon completion)


```mermaid

flowchart LR

    V[Verify R-01..R-83] --> W1[W1 yate core L4/L1]

    W1 --> W2[W2 scheduling layer L3]

    W2 --> W3[W3 editor_view]

    W3 --> W4[W4 L0 leaf packages core/lsp/syntax]

    W4 --> W5[W5 L0 leaf packages term/keyproto]

    W5 --> W6[W6 keymaps/services/extensions]

    W1 & W2 & W3 & W4 & W5 & W6 --> G1[within-wave gate + commit]

    G1 --> P1[P1 subagent batch 1: tools/ + pack]

    G1 --> P2[P2 subagent batch 2: tests/ first half]

    G1 --> P3[P3 subagent batch 2: tests/ second half + conftest]

    P1 & P2 & P3 --> F[main agent review of on-disk results + rerun gates]

    F --> W7[W7 regression test hardening + architecture tests]

    W7 --> FINAL[full gates + README backfill + changelog]

```


### W1 yate core L4/L1 (main agent)

- Files: `yate/dist_meta.py` (R-01), `yate/config.py` (R-02/R-03), `yate/cli.py` (R-04/R-05), `yate/logs.py` (R-06), `yate/session.py` (R-07/R-08).

- Acceptance: `.venv\Scripts\python.exe -m pyright yate/` → 0; `.venv\Scripts\python.exe -m pytest tests/test_config.py tests/test_crash.py tests/test_session*.py tests/test_diag*.py -q` → all green.


### W2 scheduling layer L3 (main agent)

- Files: `yate/document_flows.py` (R-09/R-10 convergence point/R-14/R-15), `yate/commands.py` (R-10/R-11), `yate/prompt_completion.py` (R-09 align semantics), `yate/completion.py` (R-12/R-13), `yate/shell_flows.py` (R-16), `yate/diagnostics.py` (R-17), `yate/window_flows.py` (R-18).

- Key decision: R-09/R-10 relative-path and `~` expansion **unified into the `document_flows._open_document` entry point** done once (`expanduser` + workspace-root relativization); `_edit` / `_diff` / `_submit_open` all go through this entry point, avoiding three places drifting their own semantics.

- Acceptance: pyright `yate/` 0; `pytest tests/test_command_path_args.py tests/test_completion_popup.py tests/test_diff_integration.py tests/test_shell.py -q` all green.


### W3 editor_view (main agent)

- Files: `yate/editor_view/palette.py` (R-20/R-29), `editor.py` (R-21/R-22), `terminal.py` (R-23), `diffview.py` (R-24/R-25), `scrollbars.py` + three components (R-26), `chrome.py` (R-27), `completion.py` (R-28), `manual.py` (R-30), 8 components + `theme.py` (R-31). R-19 recorded as "won't fix per R10".

- Acceptance: pyright `yate/` 0; `pytest tests/test_palette.py tests/test_diffview.py tests/test_terminal*.py tests/test_manual.py -q` all green; `pytest tests/test_architecture.py -q` all green (T1/T2 guards no regression).


### W4 L0: editor_core / editor_lsp / editor_syntax (main agent)

- Files: `yate/editor_lsp/manager.py` (R-32/R-34/R-36), `protocol.py` (R-35), `yate/editor_core/buffer.py` (R-33/R-37), `ts_backend/languages.py` (R-38).

- Key decision: R-34 UTF-16 conversion adds a BMP-only fast path (`line.isascii()` or pre-scan) to avoid ASCII hot-path performance regression; new regression cases placed in `tests/test_lsp.py`.

- Acceptance: pyright 0; `pytest tests/test_lsp.py tests/test_editor_core.py -q` all green (including new R-33/R-34 cases).


### W5 L0: editor_term / keyproto (main agent)

- Files: `yate/editor_term/emulator.py` (R-39/R-40/R-41/R-42/R-46), `pty_proc.py` (R-43), `shells.py` (R-44), `yate/keyproto/frames.py` (R-45).

- Key decision: R-42 lets the emulator key→terminal-sequence path reuse `keyproto.legacy.textual_key_to_raw` (L0→L0 edge, explicitly permitted in docstring), removing the local `_MOD_ARROWS` drifted copy; R-39 incremental decoder held on the emulator instance.

- Acceptance: pyright 0; `pytest tests/test_terminal*.py tests/test_keyproto.py -q` all green.


### W6 keymaps / services / extensions (main agent)

- Files: `yate/keymaps/vim.py` (R-57/R-60/R-61), `yate/keymaps/base.py` (R-63), `yate/services/workspace.py` (R-59/R-62), `yate/services/extensions.py` (R-64), `yate/extensions/python_lsp.py` (R-58), `yate/extensions/csharp_highlight.py` (R-65).

- Key decision: R-57/R-61 vim semantic fixes must first be verified against real vim behavior (`d2dd` deletes 2 lines, `"v` in visual mode enters register-wait), with new regression cases locking it down; R-58 selects posix per `os.name != "nt"`.

- Acceptance: pyright 0; `pytest tests/test_vim*.py tests/test_keymaps*.py tests/test_workspace.py tests/test_python_lsp_ext.py -q` all green.


### P1 tools/ + pack/ (subagent batch 1, acceptEdits; main agent review)

- Member 1 (exclusive `tools/smoke_test/**`, `tools/changelog/**`): R-47/R-48/R-49/R-50/R-51/R-52/R-53.

- Member 2 (exclusive `tools/pack/**`, `tools/release/**`, `pack/`): R-54/R-55/R-56/R-66.

- Acceptance (main agent rerun): pyright `tools/` 0; `pytest tests/test_smoke*.py tests/test_pack*.py tests/test_release*.py tests/test_changelog*.py -q` all green.


### P2/P3 tests/ (subagent batch 2, acceptEdits; main agent review)

- Member 3 (exclusive `tests/conftest.py`, `tests/test_app_textual.py`, `tests/test_command_path_args.py`, `tests/test_completion_popup.py`, `tests/test_action_table.py`, `tests/test_clipboard.py`, `tests/test_key_notation.py`, `tests/test_diff_integration.py`): R-67/R-68/R-69/R-70/R-71/R-72/R-73/R-75/R-77 (shared helpers for R-69/R-70/R-71 land in `conftest.py`, owned exclusively by this member to avoid conflicts with others).

- Member 4 (exclusive `tests/test_lsp.py`, `tests/test_cli.py`, `tests/test_editor_core.py`, `tests/test_terminal.py`, `tests/test_pty_proc.py`, `tests/test_trust.py`, `tests/test_pack_wiki.py`, `tests/test_screensaver.py`): R-74/R-76/R-78/R-79/R-80/R-81/R-82/R-83.

- Acceptance (main agent rerun): pyright `tests/` 0; `pytest tests/ -q` all green; after the test_app_textual theme-leak fix, full-suite sequential execution has no cascading failures.


### W7 regression test hardening (main agent)

- Beyond the cases landed with each wave, collectively verify: R-33 (last line p), R-34 (non-BMP line), R-57/R-61 (vim count/register), R-58 (Windows backslash), R-59 (2048 boundary with Chinese text), R-20 (single-result Down does not execute), R-40 (OSC interrupted escape) all have locking test cases; add any missing ones to the corresponding test file.


## IV. Disposition Table (per-item conclusion backfill)


**Actual execution record (2026-10-03 closed loop)**:


| Group | Items | Disposition | Landing |
|---|---|---|---|
| Won't fix | R-19 | Directly conflicts with architectural rule R10; un-fixable; retain current state (verification record in review doc) | — |
| Fixed | R-01…R-08 | ✅ Fixed (`90ad524`; `Document.resolved_path` caching involves `editor_core/document.py`, W1 file list deviated, recorded per plan §V) | W1 |
| Fixed | R-09…R-18 | ✅ Fixed (`5a25613`; path expansion converged in `DocumentFlows.resolve_input_path`; `:sp`'s "current file directory" semantics unaffected) | W2 |
| Fixed | R-20…R-31 (except R-19) | ✅ Fixed (`11b4a9d`; R-31 consolidates 9 subscription boilerplate sites via `theme.attach/detach` helper, setattr explicit-intent precedent same as `apply_slim_scrollbars`; editor.py's existing instance method `apply_scrollbar_theme` also consolidated into module-level helper) | W3 |
| Fixed | R-32…R-38 | ✅ Fixed (`22ca26e`; UTF-16 conversion with `isascii()` fast path; `OpenDocState` gains a `doc` reference for receiver-side conversion) | W4 |
| Fixed | R-39…R-46 | ✅ Fixed (`c8293d9`; R-42 shares table via `keyproto.legacy.modified_key_sequence`, local emulator drifted copy removed) | W5 |
| Fixed | R-57…R-65 | ✅ Fixed (`5c51180`; R-57/R-61 are behavior changes; `test_vim_keymap.py`'s original `test_visual_quote_then_v_exit_does_not_leak_the_wait_state` locked a defective behavior, rewritten per new semantics as `test_visual_quote_then_v_names_the_register`) | W6 |
| Fixed | R-47…R-56, R-66 | ✅ Fixed (subagent tools-fixer landed, `ad7619a`; includes new `tools/_util.py`, `pack/_common.py`) | P1 |
| Fixed | R-67…R-73, R-77 | ✅ Fixed (subagent tests-fix-a landed, `bea5e6a`; shared helpers consolidated into `tests/conftest.py`) | P2 |
| Fixed | R-74…R-76, R-78…R-83 | ✅ Fixed (subagent tests-fix-b landed, `036073b`) | P3 |
| Regression cases | R-20/R-32/R-33/R-34/R-39/R-40/R-42/R-57/R-58/R-59/R-61 | ✅ Locked (main agent `c07b9b5` + `867acea`; LSP private-helper access gets file-level pyright pragma per `test_workspace_filter` precedent) | W7 |


**Gate measurement at closeout (main agent personally ran)**:

- `pyright yate/ tests/ tools/ pack/` → **0 errors, 0 warnings**;

- `pytest tests/ -q --cov=yate --cov-fail-under=75` → **all green, coverage 91.26%**;

- `pytest tests/test_architecture.py -q` → **22 passed**.


**Deviation record**:

1. An unplanned `1852fc5 Merge branch 'master'` appeared on the branch (subagent illegally performed git operations; the brought-in content is a rules commit `3fe93c6` the user added on master — the 100-request upper-limit continuation hard rule; content is legal and retained).

2. tests-fix-a's first round had ~5 minutes of zero on-disk output (liveness ping sent, not declared dead), then normally produced all 9 files under its name; no rebuild triggered.

3. **R-72 review record mislabeled the file**: `test_app_textual.py:429/231` actually contains no hardcoded-debounce sleep; the real target is `tests/test_diffview.py:231/429` (not in any member's exclusive list). Picked up and fixed by the main agent (`wait_until` polling replacing two `asyncio.sleep` calls), see the test_diffview commit before `b0d1a3c`.

4. **R-81 actual-state deviation**: the wiki's missing/stale list outputs to **stdout** on the product side (`tools/pack/wiki.py`), not stderr as assumed in the task brief; tests-fix-b asserts stdout per actual behavior. Requiring the report to go to stderr is a product change — registered as a follow-up product-review item.

5. **R-79 derivative product-side residue**: trust loading parses U+FFFD garbled lines as relative paths against cwd into the trust set (discovered by tests-fix-b in practice); this round only removes the assertion per the review record, and the product-side behavior is registered as a follow-up review item.

6. Everything else executed per plan, no scope/threshold deviations.


## V. Risk List and Rollback


| Risk | Mitigation / Rollback |
|---|---|
| R-34 UTF-16 conversion affects all LSP message paths | BMP fast path + real pyright-langserver smoke (existing test_lsp fake-server matrix) + separate commit, revertable independently |
| R-33/R-57/R-61 change user-visible vim behavior | Verify real vim semantics first, implement only after cases lock it down; separate commit |
| R-42 key-sequence drift after removing emulator local table | `tests/test_terminal.py` re-exported contract cases as backstop; run full terminal cases before committing |
| R-62 ignore cache introduces stale entries | Cache key includes (path, mtime); full regression in `tests/test_workspace.py` |
| R-31/R-26/R-69/R-70/R-71 horizontal refactors touch multiple files | Each item a separate commit; architecture tests T1/T2 and pyright gate per wave |
| Subagent zero output (historical pitfall) | spawn with explicit acceptEdits, spawn and liveness check closed in same round, batch size 2, only on-disk results accepted; on declared death switch to main agent direct execution, no team rebuild |
| Cross-wave type coupling (e.g. `open_path_async` return value change) | Full pyright gate per wave; cross-wave signature changes consolidated into W2 once |


Rollback path: each wave is a separate commit; if any wave's gate goes red, revert that wave's commit and redesign; master is unaffected (entire process on the worktree branch).


## VI. Closeout Gates (main agent runs personally; exit code 0 required for closed loop)


```powershell

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

.venv\Scripts\python.exe -m pytest tests/ -q --cov=yate --cov-fail-under=75

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q

```


Closeout actions: shut down subagents → delete team → full gates → backfill this plan's "Disposition Table" with real results and deviation record → backfill `.trae/reviews/README.md` quick-reference table and round-summary table → commit per wave per `git-commit-message.md` (commit only, no push).
