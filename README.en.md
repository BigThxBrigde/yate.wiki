# yate Code Review (Review Master Index)



> The directory was formerly named `.trae/issues/`, and after this reorganization it has been unified as `.trae/reviews/`.

> The original 111 KB giant file `review.md` has been split chapter by chapter into separate files according to "**one review round = one timestamped document**",

> with content **migrated verbatim** (including evidence and disposition records for already-fixed items; no review content was deleted).

> The directory depth remains unchanged; the relative links within files pointing to `yate/**`, `tests/**`, `tools/**`, `.trae/documents/**`,

> and `.trae/rules/**` all remain valid and have been verified one by one.



**Naming convention**: `YYYY-MM-DD-<topic>.md` (topic is lowercase English hyphenated). Historical entries with no ascertainable date are placed separately in `legacy-issues.md` (see "Legacy Issues" at the end of the document).



---



## I. Overview: Items Not Yet Closed / Not Yet Passed



The table below is an overview of the residual items from each review round (⏸ = deferred / won't fix / suspended, 🔧 = to fix, 👀 = to observe,

✅ Fixed = closed out in the 2026-10-01 remediation round). There are currently **11 items** still open;

the 11 already closed (#1 / #3 / #5 / #6 / #12 / #13 / #15 / #17 / #18 / #19 / #20) are retained as rows with their disposition annotated,

and the remediation plan and commit numbers are in [reviews-open-issues-fixes-plan.md](../documents/reviews-open-issues-fixes-plan.md)

and [reviews-plans-full-sweep-plan.md](../documents/reviews-plans-full-sweep-plan.md) (2026-10-01 full sweep round).



| # | Date | Unclosed Item | Flag | Source |
|---|---|---|---|---|
| 1 | 2026-09-16 | `ctrl+digit` binding uses the kitty protocol, which is unsupported by most terminals | ✅ Fixed (backfilled 2026-10-01: keybinding-fix-wt Phase B win32-input-mode landed covering WT (PB6 probe empirically confirmed ctrl+1 frame); legacy terminal limitations annotated in PB4 bilingual manual; conhost / VS Code residue merged into #10 PB5 manual matrix) | [2026-09-16-full-review.md](2026-09-16-full-review.md) |
| 2 | 2026-09-24 | Windows `os.replace` has a narrowed compatibility surface for externally held handles | ⏸ Explicitly not fixing (deliberate trade-off: error-path safety, no data loss, Windows-specific) | [2026-09-24-appprotocol-refactoring-review.md](2026-09-24-appprotocol-refactoring-review.md) |
| 3 | 2026-09-25 | `HighlightProbe.doc` should use the precise type `Document` | ✅ Fixed (2026-10-01, `68ad332`: in fact `Document \| None`, callable before first pass; deviation record in the plan document) | [2026-09-25-recheck-supplement.md](2026-09-25-recheck-supplement.md) |
| 4 | 2026-09-26 | The Gitee Go 3.12 pipeline has never actually run; image availability is unverified | 👀 Pending observation (not a code defect; confirm on next pipeline trigger) | [2026-09-26-py312-upgrade.md](2026-09-26-py312-upgrade.md) |
| 5 | 2026-09-26 | Full-project review 6 suggestion-level issues (ConPTY handle race / completion worker silent exception / highlight degradation zero logging / extension setup half-registered / `editor.py` assembly overload / weak assertions on failure paths) | ✅ All fixed (2026-10-01 remediation: 4 code fixes `55e1055` / `9c8bd3a` / `aece343` / `962666c` + 2 closed items, see §8 of that document) | [2026-09-26-full-project-review.md](2026-09-26-full-project-review.md) |
| 6 | 2026-09-26 | Under WT, `ctrl+1` key loss at the physical layer (conhost does not encode C0 codes, WT lacks kitty CSI-u) | ✅ Fixed (backfilled 2026-10-01: Phase B main body complete — chord driver enabled win32-input-mode (CSI ?9001h), ctrl+1 reachable under WT, application-layer pilot assertion in place; conhost / VS Code manual retest belongs to #10 PB5 matrix) | [2026-09-26-wt-keybinding-ikh1ra.md](2026-09-26-wt-keybinding-ikh1ra.md) |
| 7 | 2026-09-27 | Residual suggestion regarding the input thread's broad `except Exception` (`exc_info` / reset driver / UI notification) | 👀 Registered for evaluation (tension with "replicating stock baseline"; needs alignment with upstream fix approach) | [2026-09-27-pr26-keybinding.md](2026-09-27-pr26-keybinding.md) |
| 8 | 2026-09-27 | `explorer._apply_theme` triggers a full `refresh_tree()` on every theme switch | ⏸ Suspended (current frequency acceptable; split coloring and rebuild if lag appears) | [2026-09-27-ui-refine.md](2026-09-27-ui-refine.md) |
| 9 | 2026-09-27 | `scrollbars.py::render_bar` replicates the upstream 1/8 granularity algorithm | 📌 Record retained (Textual upgrade requires regression on `tests/test_scrollbars.py`) | [2026-09-27-ui-refine.md](2026-09-27-ui-refine.md) |
| 10 | 2026-09-27 | PB5 three-terminal matrix: conhost / VS Code pending manual retest (WT already covered by real-device harness) | 🔧 Legacy manual item | [2026-09-27-keybinding-branch-review.md](2026-09-27-keybinding-branch-review.md) |
| 11 | 2026-09-29 | Pairing/tag scanning has no upper bound on search radius (AI suggested `max_lines` as a fallback) | ⏸ Explicitly not fixing (conflicts with approved deviation #8 "unbounded scan" semantics; truncation would cause deep nested pairs to silently mismatch) | [2026-09-29-pr35-vim-keymap.md](2026-09-29-pr35-vim-keymap.md) |
| 12 | 2026-09-29 | The `read_only` flag temporarily lifted by `_submit_save_as` is only restored in the OSError/UnicodeError branches; unexpected exceptions have no fallback | ✅ Fixed (2026-10-01, `17e2804`: saved flag + finally fallback + regression test) | [2026-09-29-pr37-editor-split.md](2026-09-29-pr37-editor-split.md) |
| 13 | 2026-09-29 | `test_vsc_has_no_duplicate_raw_keys` only reports count mismatches and does not list the duplicated raw key (the failure output of the test guarding `Keymap._index`'s silent overwrite should name the duplicate key) | ✅ Fixed (2026-10-01, `3c1cee2`: Counter form, failure output names the duplicate key) | [2026-09-29-pr38-vscode-keymap.md](2026-09-29-pr38-vscode-keymap.md) |
| 14 | 2026-09-30 | `_TracingGatedTextualHandler` is defined inside the `create_devtools_bridge` factory and the class object is recreated on every call (reviewer self-assessment: "keeping as-is is fine, just record it") | ⏸ Explicitly not fixing (under textual lazy-load constraints, top-level module inheritance is impossible; the bridge is constructed at a single point, re-evaluate if reuse needs arise) | [2026-09-30-pr40-logs-tcss-shell-refactor.md](2026-09-30-pr40-logs-tcss-shell-refactor.md) |
| 15 | 2026-10-01 | `_collect_bilingual` TOCTOU: the `en_source` determined via `exists()` during collection may have been deleted by the time `run()` reads it; the uncaught `FileNotFoundError` crashes the entire flow | ✅ Fixed (2026-10-01, `714183b`: OSError downgraded to missing page taking the translation path + regression test) | [2026-10-01-pack-wiki-round3-review.md](2026-10-01-pack-wiki-round3-review.md) |
| 16 | 2026-10-02 | PR #43 AI review 3 improvements: the position of `saved = True` in `_submit_save_as` causes semantic ambiguity in partially successful scenarios (Low, functional); `_rebuild_tokens_on_edit` does a full traversal in extreme multiline scenarios (Low, performance, reviewer self-assessed current state reasonable, record only); `_warn_degraded_once` placeholder `%r`/`%s` style inconsistency (Nit, maintainability) | 👀 Registered for decision (all 3 are Low/Nit, non-blocking) | [2026-10-02-pr43-reviews-sweep-review.md](2026-10-02-pr43-reviews-sweep-review.md) |
| 17 | 2026-10-02 | PR #44 AI review 1 improvement: the RST inline markup in the `tools/__init__.py` module docstring was mistakenly inserted (an extra pair of backticks before "hatchling", so inline-literal never closes) | ✅ Fixed (2026-10-02, `56815e0`) | [2026-10-02-pr44-py-style-audit-review.md](2026-10-02-pr44-py-style-audit-review.md) |
| 18 | 2026-10-02 | PR #45 AI review (three rounds): round 1 vsc paste overwrites the unnamed register with a read-only buffer; round 2 pending_register lifecycle too broad, missing empty-string mirror guard, redundant clipboard read on read-only paste, missing backend-unavailable pin test case; round 3 vsc cut atomicity (write register before delete), read-only paste suggested to return silently | 🟡 Round 1/2 fixed (2026-10-02, `64f5eeb` + 3 fixes 1 pin); round 3 ⏸ registered as not fixing (2026-10-02 user decision) | [2026-10-02-pr45-system-clipboard-review.md](2026-10-02-pr45-system-clipboard-review.md) |
| 19 | 2026-10-02 | PR #46 AI review 1 improvement: `_default_css_violations` in `test_app_css.py` only scans `ast.Assign`, so `DEFAULT_CSS: str = "inline"` (`ast.AnnAssign`) is silently allowed through | ✅ Fixed (branch commit `5fca69b`: scan Assign + AnnAssign across the whole module + negative drill; at review time it was not pushed so the PR's visible commits do not include the fix, which closed with the PR after pushing); this round ⏸ registered as not separately fixing (2026-10-02 user decision) | [2026-10-02-pr46-remove-inline-default-css-review.md](2026-10-02-pr46-remove-inline-default-css-review.md) |
| 20 | 2026-10-03 | PR #47 AI review 2 improvements: `_section_packages()` computes column width by spec name (key) but renders with display name (value), so the `[packages]` column misaligns when display name is longer; two specs hardcode core dependency names, conflicting with the "single source of truth" goal | ✅ All fixed (2026-10-03: `2696aa1` extracted stdlib-only `yate/dist_meta.py` + `c9c8348` column width by `.values()` + `736c637` spec derived at build time, see that document) | [2026-10-03-pr47-ai-review.md](2026-10-03-pr47-ai-review.md) |
| 21 | 2026-10-03 | PR #49 AI review 3 improvements: inline diff highlight offset for lines containing tab (rendering correctness, not re-examined); full `expand_char` expansion for overlong lines wastes effort (performance, not re-examined); two `on_unmount` missing `@override` (consistency, verified true) | ⏸ This round registered as not separately fixing (2026-10-03 user decision; registered in diff-tool-plan.md legacy todos) | [2026-10-03-pr49-diff-tool-ai-review.md](2026-10-03-pr49-diff-tool-ai-review.md) |
| 22 | 2026-10-03 | Full python-code-review assessment of 83 items (0 CRITICAL / 15 WARNING / 68 SUGGESTION, covering yate/ tools/ tests/ pack/): R-19 (on_key unconditionally swallows keys) conflicts with architecture rule R10, so per the rules it is not fixed; the other 82 items are all fixed and backfilled | ✅ All fixed (2026-10-03, `90ad524`…`867acea` ten fix/test commits; plan and disposition table in [python-code-review-fixes-plan.md](../documents/python-code-review-fixes-plan.md), gate measured pyright 0 errors + pytest all green + coverage 91.26%) | [2026-10-03-python-code-review.md](2026-10-03-python-code-review.md) |
| 23 | 2026-10-03 | PR #52 AI teammate review 3 improvements (non-blocking, low risk): ① `session.py` split invariant uses `assert` (stripped under `-O`); ② `pack/_common.py` `_pkg_path` duplicates `SpecInputs.pkg_path`; ③ `gitdata.py` `read_tags` space-separated cannot tolerate tag names containing spaces | 👀 Registered for disposition (registered 2026-10-04; review record [2026-10-03-pr52-ai-review.md](2026-10-03-pr52-ai-review.md)) | [2026-10-03-pr52-ai-review.md](2026-10-03-pr52-ai-review.md) |
| 24 | 2026-10-04 | syntax-langs branch review + plan implementation verification ([PR !53](https://gitee.com/jermaine/yate/pulls/53#note_51442774_conversation_191380732) note 51442774; issue IKJLTB built-in syntax highlighting extension, 7 commits / 51 files): W3 acceptance not executed (`tree-sitter-fsharp` not installed, fsharp query node names all untested); `@builtin` at `markdown.scm:17` not registered into `DEFAULT_CAPTURE_MAP`, silently ineffective; 4 documentation promises exceed implementation (batch `%VAR%` / manual "two extension examples" actually 7 / README counts Perl into ts coverage / `.gitignore` suffix deduction); scss/less routed to CSS grammar; missing two static guards for consistency between scm capture names and three lists | ✅ Fixed (2026-10-04, user approved the full scope; G1–G8 + H1–H10 dispositions item by item in [syntax-langs-review-fixes-plan.md](../documents/syntax-langs-review-fixes-plan.md); W3 acceptance supplemented by new `tests/test_extension_examples.py`; gate pyright 0 + 1747 passed + 22 architecture + coverage 91.19%) | [2026-10-04-syntax-langs.md](2026-10-04-syntax-langs.md) |



---



## II. Complete Review Rounds Table



Conclusions are taken from each document's own record (four-dimensional table, ⛔/✅ conclusion lines, item check status); "current disposition status" is annotated truthfully. This pass is document reorganization only; no code modifications were made to any unfixed item.



| Date | Review Scope / Object | Conclusion (Pass/Fail) | Blocking / Improvement Count | Current Disposition Status | Document |
|---|---|---|---|---|---|
| (Early, undated) | Historical issue registration: input flicker, hang on non-existent filename | Pass | 0 blocking / 2 items | ✅ All fixed | [legacy-issues.md](legacy-issues.md) |
| 2026-09-16 | **Full code review (first full pass, entire `yate/` repo)** | ❌ Failed (10 Critical items must be fixed) | 10 Critical / 29 Suggestion / 15 Nice-to-have | ✅ All fixed (backfilled 2026-10-01: the last item kitty `ctrl+digit` covered by Phase B win32-input-mode, see Overview #1) | [2026-09-16-full-review.md](2026-09-16-full-review.md) |
| 2026-09-23 | Full code review (round 2: atomic write / undo cap / `modified` O(n) / expected columns / extension auto-load / silent except / symlink cycle) | ✅ Pass | 0 blocking / 7 items | ✅ All fixed (`05106d5` / `5190225` / `b0d154d` / `a89a720`) | [2026-09-23-full-review.md](2026-09-23-full-review.md) |
| 2026-09-23 | Invalidated items archive (review baseline 2026-09-23 current code) | ➖ Not applicable (invalidated, archived only) | 0 / 0 (3 table rows) | ⬜ Invalidated: Python 3.9 compatibility, Chinese docstrings, unused imports | [2026-09-23-invalidated-items.md](2026-09-23-invalidated-items.md) |
| 2026-09-23 | Smoke scenario supplement investigation (`run --coverage` gap, `0984361`) | ✅ Pass | 0 blocking / 2 items | ✅ All fixed (P2 decision gate G2 + wave 2 SP6, including smoke `terminal_focus_editor`) | [2026-09-23-smoke-scenarios.md](2026-09-23-smoke-scenarios.md) |
| 2026-09-23 | Incidental finding from completion popup key-pass fix (Esc reopens popup with in-flight worker) | ✅ Pass | 0 blocking / 1 item | ✅ All fixed (three-state flag + 3 guards) | [2026-09-23-completion-popup-race.md](2026-09-23-completion-popup-race.md) |
| 2026-09-23 | Test mock target verification (22 sites / 15 distinct targets, after layered refactor) | ✅ Pass (no changes needed) | 0 blocking / 0 defects | ✅ Conclusion: no silent failures, `tests/` needs no changes | [2026-09-23-test-mock-audit.md](2026-09-23-test-mock-audit.md) |
| 2026-09-24 | **PR #13 review fixes** (Gitee AI review, two triggers) | ❌ Initial review failed → ✅ Re-review passed | 2 blocking / 4 improvements (+1 incidental finding) | ✅ All fixed (9/9), gate measured all green | [2026-09-24-pr13-review.md](2026-09-24-pr13-review.md) |
| 2026-09-24 | **Full code review** (branch `issues/appprotocol-refactoring`, 54 commits / 132 files / +16655−4469) | ❌ Failed (4 reproducible Major regressions M1–M4 + 2 pre-existing functional defects) | 0 Critical / 4 Major / 27 Minor / 12 Suggestion | 🟡 Partially pending: 42/43 fixed, 1 item ⏸ explicitly not fixing (Windows `os.replace`) | [2026-09-24-appprotocol-refactoring-review.md](2026-09-24-appprotocol-refactoring-review.md) |
| 2026-09-24 | Re-review supplement `yate/logs.py` (2 items from external review tool) | ✅ Pass (both Low) | 0 blocking / 2 items | ✅ All fixed (`warn()` stderr None silently discarded; crash/trace filename adds pid) | [2026-09-24-logs-review.md](2026-09-24-logs-review.md) |
| 2026-09-25 | Re-review supplement (2 items from external review tool, `issues/nice-to-have-enh`) | 🟡 Partial pass (1 false positive + 1 valid) | 0 blocking / 2 items | ✅ All fixed (2026-10-01 remediation: EOL write-back = ⛔ false positive archived; `HighlightProbe.doc` fixed `68ad332`) | [2026-09-25-recheck-supplement.md](2026-09-25-recheck-supplement.md) |
| 2026-09-26 | Python 3.12 upgrade migration review (branch `py-upgrade-3.12`, 4 commits) | ✅ Pass (no critical / major) | 0 blocking / 2 minor | 🟡 Partially pending: 1 fixed (`harness.py` import flattening); Gitee Go 3.12 image 👀 pending observation | [2026-09-26-py312-upgrade.md](2026-09-26-py312-upgrade.md) |
| 2026-09-26 | readonly feature review (two rounds: local self-check + Gitee PR #24) | ⛔ PR initial review failed → ✅ Passed after fix | 1 blocking / 13 improvements (6 self-check + 8 PR, 1 dedup) | ✅ All fixed (`8b6b1b4` / `d960a08` / `1f82fae` / `dd47be0`) | [2026-09-26-readonly-feature.md](2026-09-26-readonly-feature.md) |
| 2026-09-26 | **Full-project review report** (master `faa6d75`, 5 read-only subagents + main agent review) | ✅ Pass (overall 8.5/10, no fatal / severe) | 0 blocking / 6 suggestion-level | ✅ All fixed (2026-10-01 remediation round: 4 code fixes + 2 closed items, see §8 of that document) | [2026-09-26-full-project-review.md](2026-09-26-full-project-review.md) |
| 2026-09-26 | Windows Terminal Keybinding Failure (Gitee Issue IKH1RA) | 🟡 Partial pass | 0 blocking / 1 item (with 3 sub-root-causes) | ✅ Fixed (backfilled 2026-10-01: `ctrl+p` / `ctrl+/` fixed, `ctrl+1` covered by Phase B win32-input-mode; residual manual retest belongs to PB5, see Overview #6 / #10) | [2026-09-26-wt-keybinding-ikh1ra.md](2026-09-26-wt-keybinding-ikh1ra.md) |
| 2026-09-27 | Logs/devtools bridge review (branch `fix/logging-tracing-wt`, 3 commits, 2 verification subagents cross-checking) | ✅ Pass (no fatal / severe, all suggestion-level) | 0 blocking / 4 items | ✅ All fixed (`44972c9` / `5d3399d` / `e754b27` / `905385f`) | [2026-09-27-devtools-bridge.md](2026-09-27-devtools-bridge.md) |
| 2026-09-27 | Logs/devtools bridge review (**PR #28** Gitee AI review) | ⚠️ No blocking items, can merge after optimization | 0 blocking / 3 improvements | ✅ All fixed (`c13f407`, all 3 suggestions adopted) | [2026-09-27-pr28-devtools-bridge.md](2026-09-27-pr28-devtools-bridge.md) |
| 2026-09-27 | Branch review `issues/keybinding-fix-wt` (keyproto + layered trace logging) | ✅ Pass (overall 9/10, branch mergeable quality) | 0 blocking / 2 items (1 severe + 1 suggestion) | ✅ All fixed (`b21ff37`); residual PB5 three-terminal matrix 🔧 manual retest | [2026-09-27-keybinding-branch-review.md](2026-09-27-keybinding-branch-review.md) |
| 2026-09-27 | **Gitee PR #26** review (keybinding fix branch, AI teammate review) | ⚠️ No blocking items, can merge after optimization | 0 blocking / 3 improvements | 🟡 Partially pending: 3 items disposed, 1 residual suggestion 👀 registered for evaluation | [2026-09-27-pr26-keybinding.md](2026-09-27-pr26-keybinding.md) |
| 2026-09-27 | tcss split implementation review (branch `enh/tcss-enh`, Issue IKINFT) | ✅ Pass (overall 93/100) | 0 blocking / 3 suggestions | ✅ All fixed (all fixed on the spot in `7e51d6b`) | [2026-09-27-tcss-split.md](2026-09-27-tcss-split.md) |
| 2026-09-27 | UI refine review (branch `enh/ui-refine`, Issue IKINF3) + **PR #29** AI review | ❌ PR #29 functional fail (1 blocking) → ✅ Fixed | 1 blocking / 3 improvements (PR #29) + 2 architecture tensions | 🟡 Partially pending: blocking and improvements fixed + T1/T2 governed; 1 performance item ⏸ suspended, 1 item 📌 record retained | [2026-09-27-ui-refine.md](2026-09-27-ui-refine.md) |
| 2026-09-29 | **Gitee PR #35** review (vim keymap fidelity branch, AI teammate review) | ⛔ 1 blocking (operator exclusive endpoint not clamped) → ✅ Passed after fix | 1 blocking / 3 improvements | ✅ Blocking and 2 improvements fixed (`c7c7f69`); 1 item ⏸ explicitly not fixing (see Overview #11) | [2026-09-29-pr35-vim-keymap.md](2026-09-29-pr35-vim-keymap.md) |
| 2026-09-29 | editor-split series review (branch `ref/editor-refactoring`, 5 commits, editor.py 1425→882 lines) | ✅ Pass (0 blocking / 0 major) | 0 blocking / 3 minor | ✅ All 3 fixed (`a4990c2` + same-day TRAE-code-review re-check `8d1fb42`) | [2026-09-29-editor-split.md](2026-09-29-editor-split.md) |
| 2026-09-29 | **Gitee PR #37** review (editor-split branch, AI teammate review) | ⚠️ No blocking items, can merge after optimization | 0 blocking / 1 improvement | ✅ Fixed (2026-10-01, `17e2804`: `read_only` exception recovery fallback + regression test) | [2026-09-29-pr37-editor-split.md](2026-09-29-pr37-editor-split.md) |
| 2026-09-29 | **Gitee PR #38** review (vscode keymap review branch, AI teammate review) | ⚠️ No blocking items, can merge after optimization | 0 blocking / 1 improvement | ✅ Fixed (2026-10-01, `3c1cee2`: Counter assertion form, see Overview #13) | [2026-09-29-pr38-vscode-keymap.md](2026-09-29-pr38-vscode-keymap.md) |
| 2026-09-30 | **Gitee PR #40** review (logs/tcss shell refactor branch, AI teammate review) | ⚠️ No blocking items, can merge after optimization | 0 blocking / 1 improvement | ✅ No changes needed (the only improvement item's reviewer self-assessed "keep as-is", record only, see Overview #14) | [2026-09-30-pr40-logs-tcss-shell-refactor.md](2026-09-30-pr40-logs-tcss-shell-refactor.md) |
| 2026-10-01 | **Gitee PR #39** third-round review (wiki generator + translate module, AI teammate review) | ✅ No blocking items, can merge after optimization | 0 blocking / 1 improvement | ✅ Fixed (2026-10-01, `714183b`: TOCTOU OSError downgrade + regression test, see Overview #15) | [2026-10-01-pack-wiki-round3-review.md](2026-10-01-pack-wiki-round3-review.md) |
| 2026-10-02 | **Gitee PR #43** review (reviews-open-issues-fixes branch full 22 commits, AI teammate review) | ⚠️ No blocking items, can merge after optimization | 0 blocking / 3 improvements (Low×2 + Nit×1) + 2 positives | 👀 Registered for decision (improvement item 2 reviewer self-assessed current state reasonable, record only, see Overview #16) | [2026-10-02-pr43-reviews-sweep-review.md](2026-10-02-pr43-reviews-sweep-review.md) |
| 2026-10-02 | **Gitee PR #44** review (py-style-audit style normalization branch full, AI teammate review, two rounds) | ⚠️ No blocking items, can merge after optimization (round 1 1 blocking → re-review downgraded to 1 improvement) | Round 1 1 blocking / 1 improvement → re-review 0 blocking / 1 improvement | ✅ Fixed (2026-10-02, `56815e0`: restored paired RST markup in docstring, see Overview #17) | [2026-10-02-pr44-py-style-audit-review.md](2026-10-02-pr44-py-style-audit-review.md) |
| 2026-10-02 | **Gitee PR #45** review (system-clipboard system clipboard integration branch, AI teammate review, three rounds) | ⚠️ No blocking items (no blocking in any of three rounds; round 3's 2 items registered as not fixing per user decision) | Round 1 1 improvement → Round 2 4 improvements (low) → Round 3 2 improvements (medium) | 🟡 Round 1/2 fixed (`64f5eeb`: read-only guard; `ec2606e`: pending prefix lifecycle + empty-string guard + paste zero-read symmetry); ⏸ Round 3 not fixing (read-only contract keeps explicit error raise, see Overview #18) | [2026-10-02-pr45-system-clipboard-review.md](2026-10-02-pr45-system-clipboard-review.md) |
| 2026-10-02 | **Gitee PR #46** review (remove-inline-default-css branch, issue IKJHPH, AI teammate review) | ⚠️ No blocking items, can merge after optimization (low risk) | 0 blocking / 1 improvement | ✅ Improvement already fixed in branch (`5fca69b`, AnnAssign added to scan; not pushed at review time); ⏸ This round registered as not separately fixing (user decision, see Overview #19) | [2026-10-02-pr46-remove-inline-default-css-review.md](2026-10-02-pr46-remove-inline-default-css-review.md) |
| 2026-10-03 | **Gitee PR #47** review (diag-package-sync branch, issue IKJJFI, AI teammate review) | ⚠️ No blocking items, can merge after optimization (low risk) | 0 blocking / 2 improvements | ✅ All fixed (2026-10-03, `2696aa1` / `c9c8348` / `736c637`, see Overview #20) | [2026-10-03-pr47-ai-review.md](2026-10-03-pr47-ai-review.md) |
| 2026-10-03 | **Gitee PR #49** review (diff-tool branch, issue IKJC88, AI teammate review) | ⚠️ No blocking items, can merge after optimization (low risk) | 0 blocking / 3 improvements | ⏸ This round registered as not separately fixing (2026-10-03 user decision, see Overview #21) | [2026-10-03-pr49-diff-tool-ai-review.md](2026-10-03-pr49-diff-tool-ai-review.md) |
| 2026-10-03 | **Full python-code-review** (master `2c124a7` entire repo Python, six-dimension skill framework, 7 read-only review subagents in parallel + main agent verification and fixes) | ⚠️ MINOR ISSUES (0 CRITICAL, no blocking; R-19 conflicts with R10 so per rules not fixed) | 0 CRITICAL / 15 WARNING / 68 SUGGESTION | ✅ All fixed (82/83, `90ad524`…`867acea`; disposition table in [python-code-review-fixes-plan.md](../documents/python-code-review-fixes-plan.md)) | [2026-10-03-python-code-review.md](2026-10-03-python-code-review.md) |
| 2026-10-03 | **Gitee PR #52 AI teammate review** (python-code-review fix branch, note 51438554, AI teammate "PR observer") | ⚠️ No blocking items, can merge after optimization (low risk) | 0 blocking / 3 improvements | 👀 Registered for disposition (registered 2026-10-04, see Overview #23) | [2026-10-03-pr52-ai-review.md](2026-10-03-pr52-ai-review.md) |
| 2026-10-04 | **syntax-langs branch review + plan implementation verification + three-round fixes** ([PR !53](https://gitee.com/jermaine/yate/pulls/53#note_51442774_conversation_191380732) note 51442774; `enh/syntax-langs`, issue IKJLTB, at review time 7 commits / 51 files / +2182 −223, final 24 commits / 61 files / +3597 −257; 3 read-only review subagents + 2 rounds of `code-review-expert` re-check + main agent item-by-item re-check) | ⚠️ MINOR ISSUES (0 CRITICAL; W1/W2/W4/W5 passed, W3 acceptance not executed) | 0 CRITICAL / 5 WARNING / 9 SUGGESTION | ✅ All fixed (all disposed: G1–G8 + H1–H10, 2026-10-04, three rounds: review 6 WARNING → re-check 5 actually fixed + W2' over-coloring → comment residue and assertion hardening; gate pyright 0 + 1747 passed + 22 architecture + coverage 91.19%; see [syntax-langs-review-fixes-plan.md](../documents/syntax-langs-review-fixes-plan.md)) | [2026-10-04-syntax-langs.md](2026-10-04-syntax-langs.md) |



**Status legend**: ✅ All Fixed ｜ 🟡 Partially Pending ｜ ⬜ Invalidated ｜ ➖ Not Applicable



---



## III. Appendix A: Original `review.md` Section → New File Mapping Table



| Original `review.md` section (top-level `##`) | Original line range | New file |
|---|---|---|
| `# yate Code Review` (document title) | 1 | This file (index title) |
| `## Historical Issues` | 3–6 | `legacy-issues.md` |
| `## Logs/devtools Bridge Review (fix/logging-tracing-wt) — 2026-09-27` (first, branch review) | 8–57 | `2026-09-27-devtools-bridge.md` |
| `## Logs/devtools Bridge Review (fix/logging-tracing-wt) — 2026-09-27` (second section, PR #28 AI review) | 61–97 | `2026-09-27-pr28-devtools-bridge.md` |
| `## Windows Terminal Keybinding Failure (IKH1RA) — 2026-09-26` | 101–123 | `2026-09-26-wt-keybinding-ikh1ra.md` |
| `## Full Code Review — 2026-09-16` (including three subsections Critical / Suggestion / Nice-to-have) | 126–426 | `2026-09-16-full-review.md` |
| `## Full Code Review — 2026-09-23` | 428–448 | `2026-09-23-full-review.md` |
| `## Invalidated Items` | 451–461 | `2026-09-23-invalidated-items.md` |
| `## Smoke Scenario Supplement Investigation — 2026-09-23` | 464–483 | `2026-09-23-smoke-scenarios.md` |
| `## Incidental Finding from Completion Popup Key-Pass Fix — 2026-09-23` | 487–503 | `2026-09-23-completion-popup-race.md` |
| `## Test Mock Target Verification — 2026-09-23` | 507–532 | `2026-09-23-test-mock-audit.md` |
| `## PR #13 Review Fixes — 2026-09-24` | 536–601 | `2026-09-24-pr13-review.md` |
| `## Full Code Review — 2026-09-24 (issues/appprotocol-refactoring branch)` | 605–984 | `2026-09-24-appprotocol-refactoring-review.md` |
| `## Re-review Supplement (logs.py) — 2026-09-24` | 988–1010 | `2026-09-24-logs-review.md` |
| `## Re-review Supplement — 2026-09-25` | 1014–1058 | `2026-09-25-recheck-supplement.md` |
| `## Python 3.12 Upgrade Migration Review — 2026-09-26` | 1062–1123 | `2026-09-26-py312-upgrade.md` |
| `## readonly feature review (two rounds) — 2026-09-26` | 1127–1235 | `2026-09-26-readonly-feature.md` |
| `## Gitee PR #26 Review (Keybinding Fix Branch) — 2026-09-27` | 1237–1283 | `2026-09-27-pr26-keybinding.md` |



**Original standalone file renames:**



| Original file (`.trae/issues/`) | New file (`.trae/reviews/`) |
|---|---|
| `review_20260926.md` | `2026-09-26-full-project-review.md` |
| `review_20260927.md` | `2026-09-27-tcss-split.md` |
| `review_keybinding_20260927.md` | `2026-09-27-keybinding-branch-review.md` |
| `review_ui_refine_20260927.md` | `2026-09-27-ui-refine.md` |



---



## IV. Appendix B: Legacy Issues (Require Main Agent Decision)



1. **`legacy-issues.md` is undated**: The original `## Historical Issues` section recorded no dates (two early UX issues, predating the first full review on 2026-09-16), hence it was not named with the `YYYY-MM-DD-` prefix. **(2026-09-29 decision: keep as-is** — the filename remains `legacy-issues.md` without a date prefix**)**.

2. ~~The repo still had 3 references pointing to the old path `.trae/issues/review.md`~~ **(fixed 2026-09-29**: all three were changed to point to `.trae/reviews/2026-09-24-pr13-review.md`; using `tools/changelog/zh_overrides.json` as source, all four changelog targets were modified and regenerated, and `python -m tools.changelog check` passed; meanwhile, per the d66ace9 convention, Chinese summaries for the 8 newly appeared commits after merge were backfilled, missing translations 112 → 104, the remainder all being backlog before v0.2.6**)**:

   - `CHANGELOG.zh.md` (regenerated)
   - `yate/resources/changelog.zh.md` (regenerated)
   - `tools/changelog/zh_overrides.json` (source)

3. **Same-name sections on the same day**: In the original `review.md`, "Logs/devtools Bridge Review (fix/logging-tracing-wt) — 2026-09-27" appeared twice with identical titles (the former a branch review, the latter a PR #28 AI review). When splitting, they were distinguished by content into two files `-devtools-bridge` and `-pr28-devtools-bridge`, and not merged.
