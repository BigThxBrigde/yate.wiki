# yate Code Review (Review Index)



> This directory was originally named `.trae/issues/`, and after this reorganization it is unified as `.trae/reviews/`.

> The original 111 KB giant file `review.md` has been split chapter by chapter into standalone files following the principle "**one review round = one timestamped document**",

> with content **migrated verbatim** (including evidence and disposition records for fixed items; no review content was deleted).

> The directory depth is unchanged; all relative links within files pointing to `yate/**`, `tests/**`, `tools/**`, `.trae/documents/**`,

> `.trae/rules/**` remain valid and have been verified one by one.



**Naming convention**: `YYYY-MM-DD-<topic>.md` (topic is lowercase English with hyphens). Historical items with no ascertainable date are placed separately in `legacy-issues.md` (see "Legacy Issues" at the end of the document).



---



## I. Overview: Items Still Open / Not Yet Passed



The table below is an overview of outstanding items from each review round (⏸ = deferred/won't fix/suspended, 🔧 = to fix, 👀 = to observe, ✅ fixed = closed out in the 2026-10-01 remediation round). Currently **10 items** remain open; the 11 closed items (#1 / #3 / #5 / #6 / #12 / #13 / #15 / #17 / #18 / #19 / #20) retain their rows with disposition notes. For remediation plans and commit hashes, see [reviews-open-issues-fixes-plan.md](../documents/reviews-open-issues-fixes-plan.md) and [reviews-plans-full-sweep-plan.md](../documents/reviews-plans-full-sweep-plan.md) (2026-10-01 full sweep round).



| # | Date | Open Item | Marker | Source |
|---|---|---|---|---|
| 1 | 2026-09-16 | `ctrl+digit` binding uses the kitty protocol, which is unsupported by most terminals | ✅ Fixed (2026-10-01 backfill: keybinding-fix-wt Phase B win32-input-mode implemented to cover WT (PB6 probe empirically verified ctrl+1 frames); legacy terminal limitations annotated in PB4 bilingual manual; conhost / VS Code residue merged into #10 PB5 manual matrix) | [2026-09-16-full-review.md](2026-09-16-full-review.md) |
| 2 | 2026-09-24 | Windows `os.replace` narrows compatibility surface for externally locked handles | ⏸ Explicitly won't fix (deliberate trade-off: error paths are safe, no data loss, Windows-specific) | [2026-09-24-appprotocol-refactoring-review.md](2026-09-24-appprotocol-refactoring-review.md) |
| 3 | 2026-09-25 | `HighlightProbe.doc` should use the precise type `Document` | ✅ Fixed (2026-10-01, `68ad332`: actually `Document \| None`, can be called before first pass; deviation record see plan document) | [2026-09-25-recheck-supplement.md](2026-09-25-recheck-supplement.md) |
| 4 | 2026-09-26 | Gitee Go 3.12 pipeline has never actually run; image availability unverified | 👀 To observe (not a code defect; confirm on next pipeline trigger) | [2026-09-26-py312-upgrade.md](2026-09-26-py312-upgrade.md) |
| 5 | 2026-09-26 | Full-project review 6 suggestion-level issues (ConPTY handle race / completion worker silent exceptions / highlight degradation zero-logging / extension setup half-registration / `editor.py` assembly overload / weak assertions on failure paths) | ✅ All fixed (2026-10-01 remediation: 4 code fixes `55e1055` / `9c8bd3a` / `aece343` / `962666c` + 2 write-offs, see §8 of that document) | [2026-09-26-full-project-review.md](2026-09-26-full-project-review.md) |
| 6 | 2026-09-26 | Under WT, `ctrl+1` drops keys at the physical layer (conhost does not encode C0 codes, WT has no kitty CSI-u) | ✅ Fixed (2026-10-01 backfill: Phase B core completed — chord driver enables win32-input-mode (CSI ?9001h), ctrl+1 reachable under WT, application-layer pilot assertions in place; conhost / VS Code manual retests folded into #10 PB5 matrix) | [2026-09-26-wt-keybinding-ikh1ra.md](2026-09-26-wt-keybinding-ikh1ra.md) |
| 7 | 2026-09-27 | Input thread broad `except Exception` residual suggestion (`exc_info` / reset driver / UI notification) | 👀 Registered for evaluation (tension with "replicating stock baseline"; needs alignment with upstream fix approach) | [2026-09-27-pr26-keybinding.md](2026-09-27-pr26-keybinding.md) |
| 8 | 2026-09-27 | `explorer._apply_theme` performs full `refresh_tree()` on every theme switch | ⏸ Suspended (current frequency acceptable; will split coloring from rebuild if stutter appears) | [2026-09-27-ui-refine.md](2026-09-27-ui-refine.md) |
| 9 | 2026-09-27 | `scrollbars.py::render_bar` replicates upstream 1/8 granularity algorithm | 📌 Record retained (Textual upgrade requires regression on `tests/test_scrollbars.py`) | [2026-09-27-ui-refine.md](2026-09-27-ui-refine.md) |
| 10 | 2026-09-27 | PB5 three-terminal matrix: conhost / VS Code pending manual retest (WT already covered by real-device harness) | 🔧 Lingering manual item | [2026-09-27-keybinding-branch-review.md](2026-09-27-keybinding-branch-review.md) |
| 11 | 2026-09-29 | Pairing/tag scanning has no search-radius upper bound (AI suggested `max_lines` fallback) | ⏸ Explicitly won't fix (conflicts with approved deviation #8 "unbounded scanning" semantics; truncation would cause silent mismatch of deeply nested pairs) | [2026-09-29-pr35-vim-keymap.md](2026-09-29-pr35-vim-keymap.md) |
| 12 | 2026-09-29 | `_submit_save_as` temporarily lifts the `read_only` flag but only restores it in the OSError/UnicodeError branches; unexpected exceptions have no fallback | ✅ Fixed (2026-10-01, `17e2804`: saved flag + finally fallback + regression case) | [2026-09-29-pr37-editor-split.md](2026-09-29-pr37-editor-split.md) |
| 13 | 2026-09-29 | `test_vsc_has_no_duplicate_raw_keys` assertion only reports count mismatch, does not list the duplicate raw key (the failure output of the guard test silently overridden by `Keymap._index` should name the duplicate key) | ✅ Fixed (2026-10-01, `3c1cee2`: Counter form, failure output names duplicate key) | [2026-09-29-pr38-vscode-keymap.md](2026-09-29-pr38-vscode-keymap.md) |
| 14 | 2026-09-30 | `_TracingGatedTextualHandler` is defined inside the `create_devtools_bridge` factory, recreating the class object on every call (reviewer self-assessment: "keeping as-is is fine, just record it") | ⏸ Explicitly won't fix (cannot inherit at module top level under textual lazy-loading constraint; bridge is constructed at a single point, re-evaluate if reuse is needed) | [2026-09-30-pr40-logs-tcss-shell-refactor.md](2026-09-30-pr40-logs-tcss-shell-refactor.md) |
| 15 | 2026-10-01 | `_collect_bilingual` TOCTOU: the `en_source` confirmed by `exists()` may have been deleted by the time `run()` reads it; the uncaught `FileNotFoundError` crashes the whole process | ✅ Fixed (2026-10-01, `714183b`: OSError downgraded to missing page taking translation path + regression case) | [2026-10-01-pack-wiki-round3-review.md](2026-10-01-pack-wiki-round3-review.md) |
| 16 | 2026-10-02 | PR #43 AI review 3 improvements: the placement of `saved = True` in `_submit_save_as` causes semantic confusion in partially-successful scenarios (Low, functional); `_rebuild_tokens_on_edit` does full traversal in extreme multiline scenarios (Low, performance, reviewer self-assessment that current state is reasonable, just record); `_warn_degraded_once` placeholder `%r`/`%s` style inconsistency (Nit, maintainability) | 👀 Registered for decision (all 3 are Low/Nit, non-blocking) | [2026-10-02-pr43-reviews-sweep-review.md](2026-10-02-pr43-reviews-sweep-review.md) |
| 17 | 2026-10-02 | PR #44 AI review 1 improvement: RST inline markup in the module docstring of `tools/__init__.py` was mis-inserted (an extra pair of backticks before "hatchling", so the inline-literal never closes) | ✅ Fixed (2026-10-02, `56815e0`) | [2026-10-02-pr44-py-style-audit-review.md](2026-10-02-pr44-py-style-audit-review.md) |
| 18 | 2026-10-02 | PR #45 AI review (three rounds): first round vsc paste read-only buffer overwrites unnamed register; second round pending_register lifecycle too broad, missing empty-string mirror guard, redundant clipboard read on read-only paste, missing backend-unavailable pin case; third round vsc cut atomicity (write register then delete), read-only paste suggested to silently return | 🟡 First/second round fixed (2026-10-02, `64f5eeb` + 3 fixes 1 pin); third round ⏸ registered as won't fix (2026-10-02 user decision) | [2026-10-02-pr45-system-clipboard-review.md](2026-10-02-pr45-system-clipboard-review.md) |
| 19 | 2026-10-02 | PR #46 AI review 1 improvement: `_default_css_violations` in `test_app_css.py` only scans `ast.Assign`, silently passing `DEFAULT_CSS: str = "inline"` (`ast.AnnAssign`) | ✅ Fixed (branch commit `5fca69b`: scan Assign + AnnAssign + negative drill for whole module; fix not pushed at review time so PR's visible commits didn't include it, closed with PR after push); this round ⏸ registered as no separate fix (2026-10-02 user decision) | [2026-10-02-pr46-remove-inline-default-css-review.md](2026-10-02-pr46-remove-inline-default-css-review.md) |
| 20 | 2026-10-03 | PR #47 AI review 2 improvements: `_section_packages()` computes column width by canonical name (key) but renders with display name (value), misaligning the `[packages]` column when display names are longer; two specs hardcode core dependency names, conflicting with the "single source of truth" goal | ✅ All fixed (2026-10-03: `2696aa1` extracted stdlib-only `yate/dist_meta.py` + `c9c8348` column width by `.values()` + `736c637` spec derived at build time, see that document) | [2026-10-03-pr47-ai-review.md](2026-10-03-pr47-ai-review.md) |
| 21 | 2026-10-03 | PR #49 AI review 3 improvements: inline diff highlight offset for lines containing tabs (render correctness, not re-reviewed); full `expand_char` expansion for overlong lines is wasteful (performance, not re-reviewed); two `on_unmount` missing `@override` (consistency, verified true) | ⏸ This round registered as no separate fix (2026-10-03 user decision; registered in diff-tool-plan.md leftover todos) | [2026-10-03-pr49-diff-tool-ai-review.md](2026-10-03-pr49-diff-tool-ai-review.md) |



---



## II. Review Rounds Master Table



Conclusions are taken from each document's own records (four-dimension table, ⛔/✅ conclusion rows, item check-off status); "current disposition status" is annotated faithfully. This pass is documentation reorganization only — no code changes were made to any unfixed item.



| Date | Review Scope / Object | Conclusion (Pass/Fail) | Blockers / Improvements Count | Current Disposition | Document |
|---|---|---|---|---|---|
| (early, undated) | Historical issue log: input flicker, hang on non-existent filename | Pass | 0 blockers / 2 items | ✅ All fixed | [legacy-issues.md](legacy-issues.md) |
| 2026-09-16 | **Full code review (first full pass, entire `yate/` repo)** | ❌ Failed (10 Critical must-fix) | 10 Critical / 29 Suggestion / 15 Nice-to-have | ✅ All fixed (2026-10-01 backfill: last item kitty `ctrl+digit` covered by Phase B win32-input-mode, see overview #1) | [2026-09-16-full-review.md](2026-09-16-full-review.md) |
| 2026-09-23 | Full code review (second round: atomic write / undo cap / `modified` O(n) / expected column / extension auto-load / silent except / symlink loop) | ✅ Pass | 0 blockers / 7 items | ✅ All fixed (`05106d5` / `5190225` / `b0d154d` / `a89a720`) | [2026-09-23-full-review.md](2026-09-23-full-review.md) |
| 2026-09-23 | Invalidated items archival (re-check baseline 2026-09-23 current code) | ➖ N/A (invalidated, archive only) | 0 / 0 (3 table rows) | ⬜ Invalidated: Python 3.9 compat, Chinese docstring, unused imports | [2026-09-23-invalidated-items.md](2026-09-23-invalidated-items.md) |
| 2026-09-23 | Smoke scenario gap investigation (`run --coverage` gap, `0984361`) | ✅ Pass | 0 blockers / 2 items | ✅ All fixed (P2 decision gate G2 + wave two SP6, including smoke `terminal_focus_editor`) | [2026-09-23-smoke-scenarios.md](2026-09-23-smoke-scenarios.md) |
| 2026-09-23 | Incidental finding from completion-popup key-pass fix (in-flight worker reopens popup after Esc) | ✅ Pass | 0 blockers / 1 item | ✅ All fixed (three-state flag + 3 guards) | [2026-09-23-completion-popup-race.md](2026-09-23-completion-popup-race.md) |
| 2026-09-23 | Test mock target verification (22 sites / 15 distinct targets, after layered refactor) | ✅ Pass (no changes needed) | 0 blockers / 0 defects | ✅ Conclusion: no silent failures, `tests/` needs no changes | [2026-09-23-test-mock-audit.md](2026-09-23-test-mock-audit.md) |
| 2026-09-24 | **PR #13 review fixes** (Gitee AI review, two triggers) | ❌ Initial fail → ✅ Re-review pass | 2 blockers / 4 improvements (+1 incidental finding) | ✅ All fixed (9/9), gates all green in practice | [2026-09-24-pr13-review.md](2026-09-24-pr13-review.md) |
| 2026-09-24 | **Full code review** (branch `issues/appprotocol-refactoring`, 54 commits / 132 files / +16655−4469) | ❌ Failed (4 reproducible Major regressions M1–M4 + 2 pre-existing functional defects) | 0 Critical / 4 Major / 27 Minor / 12 Suggestion | 🟡 Partially pending: 42/43 fixed, 1 item ⏸ explicitly won't fix (Windows `os.replace`) | [2026-09-24-appprotocol-refactoring-review.md](2026-09-24-appprotocol-refactoring-review.md) |
| 2026-09-24 | Re-review supplement `yate/logs.py` (external review tool, 2 items) | ✅ Pass (both Low) | 0 blockers / 2 items | ✅ All fixed (`warn()` stderr None silently discarded; crash/trace filename gets pid) | [2026-09-24-logs-review.md](2026-09-24-logs-review.md) |
| 2026-09-25 | Re-review supplement (external review tool, 2 items, `issues/nice-to-have-enh`) | 🟡 Partial pass (1 false positive + 1 valid) | 0 blockers / 2 items | ✅ All fixed (2026-10-01 remediation: EOL write-back = ⛔ false positive archived; `HighlightProbe.doc` fixed `68ad332`) | [2026-09-25-recheck-supplement.md](2026-09-25-recheck-supplement.md) |
| 2026-09-26 | Python 3.12 upgrade migration review (branch `py-upgrade-3.12`, 4 commits) | ✅ Pass (no critical / major) | 0 blockers / 2 minor | 🟡 Partially pending: 1 fixed (`harness.py` import flattening); Gitee Go 3.12 image 👀 to observe | [2026-09-26-py312-upgrade.md](2026-09-26-py312-upgrade.md) |
| 2026-09-26 | readonly feature review (two rounds: local self-check + Gitee PR #24) | ⛔ PR initial fail → ✅ pass after fix | 1 blocker / 13 improvements (6 self-check + 8 PR, 1 dedup) | ✅ All fixed (`8b6b1b4` / `d960a08` / `1f82fae` / `dd47be0`) | [2026-09-26-readonly-feature.md](2026-09-26-readonly-feature.md) |
| 2026-09-26 | **Full-project review report** (master `faa6d75`, 5 read-only subagents + main-agent review) | ✅ Pass (overall 8.5/10, no fatal / severe) | 0 blockers / 6 suggestion-level | ✅ All fixed (2026-10-01 remediation round: 4 code fixes + 2 write-offs, see §8 of that document) | [2026-09-26-full-project-review.md](2026-09-26-full-project-review.md) |
| 2026-09-26 | Windows Terminal keybinding failure (Gitee Issue IKH1RA) | 🟡 Partial pass | 0 blockers / 1 item (with 3 sub-root-causes) | ✅ Fixed (2026-10-01 backfill: `ctrl+p` / `ctrl+/` fixed, `ctrl+1` covered by Phase B win32-input-mode; residual manual retest folded into PB5, see overview #6 / #10) | [2026-09-26-wt-keybinding-ikh1ra.md](2026-09-26-wt-keybinding-ikh1ra.md) |
| 2026-09-27 | Logs/devtools bridge review (branch `fix/logging-tracing-wt`, 3 commits, 2 verification subagents cross-checked) | ✅ Pass (no fatal / severe, all suggestion-level) | 0 blockers / 4 items | ✅ All fixed (`44972c9` / `5d3399d` / `e754b27` / `905385f`) | [2026-09-27-devtools-bridge.md](2026-09-27-devtools-bridge.md) |
| 2026-09-27 | Logs/devtools bridge review (**PR #28** Gitee AI review) | ⚠️ No blockers, merge after optimization | 0 blockers / 3 improvements | ✅ All fixed (`c13f407`, all 3 suggestions adopted) | [2026-09-27-pr28-devtools-bridge.md](2026-09-27-pr28-devtools-bridge.md) |
| 2026-09-27 | Branch review `issues/keybinding-fix-wt` (keyproto + layered trace logging) | ✅ Pass (overall 9/10, branch merge-ready quality) | 0 blockers / 2 items (1 severe + 1 suggestion) | ✅ All fixed (`b21ff37`); lingering PB5 three-terminal matrix 🔧 manual retest | [2026-09-27-keybinding-branch-review.md](2026-09-27-keybinding-branch-review.md) |
| 2026-09-27 | **Gitee PR #26** review (keybinding fix branch, AI teammate review) | ⚠️ No blockers, merge after optimization | 0 blockers / 3 improvements | 🟡 Partially pending: 3 items handled, 1 residual suggestion 👀 registered for evaluation | [2026-09-27-pr26-keybinding.md](2026-09-27-pr26-keybinding.md) |
| 2026-09-27 | tcss split implementation review (branch `enh/tcss-enh`, Issue IKINFT) | ✅ Pass (overall 93/100) | 0 blockers / 3 suggestions | ✅ All fixed (all fixed on the spot in `7e51d6b`) | [2026-09-27-tcss-split.md](2026-09-27-tcss-split.md) |
| 2026-09-27 | UI refine review (branch `enh/ui-refine`, Issue IKINF3) + **PR #29** AI review | ❌ PR #29 functional fail (1 blocker) → ✅ fixed | 1 blocker / 3 improvements (PR #29) + 2 architectural tensions | 🟡 Partially pending: blocker and improvements fixed + T1/T2 governed; 1 performance item ⏸ suspended, 1 item 📌 record retained | [2026-09-27-ui-refine.md](2026-09-27-ui-refine.md) |
| 2026-09-29 | **Gitee PR #35** review (vim keymap fidelity branch, AI teammate review) | ⛔ 1 blocker (operator exclusive endpoint not clamped) → ✅ pass after fix | 1 blocker / 3 improvements | ✅ Blocker and 2 improvements fixed (`c7c7f69`); 1 item ⏸ explicitly won't fix (see overview #11) | [2026-09-29-pr35-vim-keymap.md](2026-09-29-pr35-vim-keymap.md) |
| 2026-09-29 | editor-split series review (branch `ref/editor-refactoring`, 5 commits, editor.py 1425→882 lines) | ✅ Pass (0 blockers / 0 major) | 0 blockers / 3 minor | ✅ All 3 fixed (`a4990c2` + same-day TRAE-code-review re-check `8d1fb42`) | [2026-09-29-editor-split.md](2026-09-29-editor-split.md) |
| 2026-09-29 | **Gitee PR #37** review (editor-split branch, AI teammate review) | ⚠️ No blockers, merge after optimization | 0 blockers / 1 improvement | ✅ Fixed (2026-10-01, `17e2804`: `read_only` exception-recovery fallback + regression case) | [2026-09-29-pr37-editor-split.md](2026-09-29-pr37-editor-split.md) |
| 2026-09-29 | **Gitee PR #38** review (vscode keymap review branch, AI teammate review) | ⚠️ No blockers, merge after optimization | 0 blockers / 1 improvement | ✅ Fixed (2026-10-01, `3c1cee2`: Counter assertion form, see overview #13) | [2026-09-29-pr38-vscode-keymap.md](2026-09-29-pr38-vscode-keymap.md) |
| 2026-09-30 | **Gitee PR #40** review (logs/tcss shell refactor branch, AI teammate review) | ⚠️ No blockers, merge after optimization | 0 blockers / 1 improvement | ✅ No change needed (the sole improvement item was self-assessed by the reviewer as "keep as-is", record only, see overview #14) | [2026-09-30-pr40-logs-tcss-shell-refactor.md](2026-09-30-pr40-logs-tcss-shell-refactor.md) |
| 2026-10-01 | **Gitee PR #39** third-round review (wiki generator + translate module, AI teammate review) | ✅ No blockers, merge after optimization | 0 blockers / 1 improvement | ✅ Fixed (2026-10-01, `714183b`: TOCTOU OSError downgrade + regression case, see overview #15) | [2026-10-01-pack-wiki-round3-review.md](2026-10-01-pack-wiki-round3-review.md) |
| 2026-10-02 | **Gitee PR #43** review (reviews-open-issues-fixes branch, full 22 commits, AI teammate review) | ⚠️ No blockers, merge after optimization | 0 blockers / 3 improvements (Low×2 + Nit×1) + 2 positives | 👀 Registered for decision (2 improvement items reviewer self-assessed current state reasonable, record only, see overview #16) | [2026-10-02-pr43-reviews-sweep-review.md](2026-10-02-pr43-reviews-sweep-review.md) |
| 2026-10-02 | **Gitee PR #44** review (py-style-audit style-normalization branch, full, AI teammate review, two rounds) | ⚠️ No blockers, merge after optimization (first round 1 blocker → re-review downgraded to 1 improvement) | First round 1 blocker / 1 improvement → re-review 0 blockers / 1 improvement | ✅ Fixed (2026-10-02, `56815e0`: restore paired RST markers in docstring, see overview #17) | [2026-10-02-pr44-py-style-audit-review.md](2026-10-02-pr44-py-style-audit-review.md) |
| 2026-10-02 | **Gitee PR #45** review (system-clipboard system clipboard integration branch, AI teammate review, three rounds) | ⚠️ No blockers (none in any of three rounds; 2 items in third round registered as won't-fix per user decision) | First round 1 improvement → second round 4 improvements (low) → third round 2 improvements (medium) | 🟡 First/second round fixed (`64f5eeb`: read-only guard; `ec2606e`: pending-prefix lifecycle + empty-string guard + paste zero-read symmetry); ⏸ third round won't fix (read-only contract keeps explicit error raise, see overview #18) | [2026-10-02-pr45-system-clipboard-review.md](2026-10-02-pr45-system-clipboard-review.md) |
| 2026-10-02 | **Gitee PR #46** review (remove-inline-default-css branch, issue IKJHPH, AI teammate review) | ⚠️ No blockers, merge after optimization (risk low) | 0 blockers / 1 improvement | ✅ Improvement already fixed in branch (`5fca69b`, AnnAssign into scan; not pushed at review time); ⏸ this round registered as no separate fix (user decision, see overview #19) | [2026-10-02-pr46-remove-inline-default-css-review.md](2026-10-02-pr46-remove-inline-default-css-review.md) |
| 2026-10-03 | **Gitee PR #47** review (diag-package-sync branch, issue IKJJFI, AI teammate review) | ⚠️ No blockers, merge after optimization (risk low) | 0 blockers / 2 improvements | ✅ All fixed (2026-10-03, `2696aa1` / `c9c8348` / `736c637`, see overview #20) | [2026-10-03-pr47-ai-review.md](2026-10-03-pr47-ai-review.md) |
| 2026-10-03 | **Gitee PR #49** review (diff-tool branch, issue IKJC88, AI teammate review) | ⚠️ No blockers, merge after optimization (risk low) | 0 blockers / 3 improvements | ⏸ This round registered as no separate fix (2026-10-03 user decision, see overview #21) | [2026-10-03-pr49-diff-tool-ai-review.md](2026-10-03-pr49-diff-tool-ai-review.md) |



**Status legend**: ✅ All fixed ｜ 🟡 Partially pending ｜ ⬜ Invalidated ｜ ➖ N/A



---



## III. Appendix A: Original `review.md` Section → New File Mapping



| Original `review.md` section (top-level `##`) | Original line range | New file |
|---|---|---|
| `# yate Code Review` (file title) | 1 | This file (index title) |
| `## 历史问题` | 3–6 | `legacy-issues.md` |
| `## 日志/devtools 桥接评审（fix/logging-tracing-wt）— 2026-09-27` (first, branch review) | 8–57 | `2026-09-27-devtools-bridge.md` |
| `## 日志/devtools 桥接评审（fix/logging-tracing-wt）— 2026-09-27` (second, PR #28 AI review) | 61–97 | `2026-09-27-pr28-devtools-bridge.md` |
| `## Windows Terminal 键位失效（IKH1RA）— 2026-09-26` | 101–123 | `2026-09-26-wt-keybinding-ikh1ra.md` |
| `## 全量代码审查 — 2026-09-16` (with Critical / Suggestion / Nice-to-have subsections) | 126–426 | `2026-09-16-full-review.md` |
| `## 全量代码审查 — 2026-09-23` | 428–448 | `2026-09-23-full-review.md` |
| `## 已失效条目` | 451–461 | `2026-09-23-invalidated-items.md` |
| `## 冒烟补场景调查 — 2026-09-23` | 464–483 | `2026-09-23-smoke-scenarios.md` |
| `## 补全弹窗按键放行修复的附带发现 — 2026-09-23` | 487–503 | `2026-09-23-completion-popup-race.md` |
| `## 测试 mock 目标核对 — 2026-09-23` | 507–532 | `2026-09-23-test-mock-audit.md` |
| `## PR #13 审查修复 — 2026-09-24` | 536–601 | `2026-09-24-pr13-review.md` |
| `## 全量代码审查 — 2026-09-24（issues/appprotocol-refactoring 分支）` | 605–984 | `2026-09-24-appprotocol-refactoring-review.md` |
| `## 复审补充（logs.py）— 2026-09-24` | 988–1010 | `2026-09-24-logs-review.md` |
| `## 复审补充 — 2026-09-25` | 1014–1058 | `2026-09-25-recheck-supplement.md` |
| `## Python 3.12 升级迁移审查 — 2026-09-26` | 1062–1123 | `2026-09-26-py312-upgrade.md` |
| `## readonly feature 评审（两轮）— 2026-09-26` | 1127–1235 | `2026-09-26-readonly-feature.md` |
| `## Gitee PR #26 评审（键位修复分支）— 2026-09-27` | 1237–1283 | `2026-09-27-pr26-keybinding.md` |



**Original standalone file renames:**



| Original file (`.trae/issues/`) | New file (`.trae/reviews/`) |
|---|---|
| `review_20260926.md` | `2026-09-26-full-project-review.md` |
| `review_20260927.md` | `2026-09-27-tcss-split.md` |
| `review_keybinding_20260927.md` | `2026-09-27-keybinding-branch-review.md` |
| `review_ui_refine_20260927.md` | `2026-09-27-ui-refine.md` |



---



## IV. Appendix B: Legacy Issues (Require Main-Agent Decision)



1. **`legacy-issues.md` has no date**: the original `## 历史问题` section recorded no dates (two early UX issues, predating the 2026-09-16 first full review), so it was not named with the `YYYY-MM-DD-` prefix. **(2026-09-29 decision: keep as-is** — the filename retains `legacy-issues.md` without a date prefix**)**.

2. ~~The repo still had 3 references pointing to the old path `.trae/issues/review.md`~~
   **(2026-09-29 fixed**: all three changed to point to `.trae/reviews/2026-09-24-pr13-review.md`, using `tools/changelog/zh_overrides.json` as source to edit and regenerate all four changelog targets, `python -m tools.changelog check` passed; also per the d66ace9 convention backfilled Chinese summaries for 8 newly-merged commits, missing translations 112 → 104, the remainder all backlog before v0.2.6**)**:
   - `CHANGELOG.zh.md` (regenerated)
   - `yate/resources/changelog.zh.md` (regenerated)
   - `tools/changelog/zh_overrides.json` (source)

3. **Same-day same-name section**: in the original `review.md`, "日志/devtools 桥接评审（fix/logging-tracing-wt）— 2026-09-27" appears twice with identical titles (the former is the branch review, the latter is the PR #28 AI review); when splitting, they were distinguished by content into two files `-devtools-bridge` and `-pr28-devtools-bridge`, not merged.
