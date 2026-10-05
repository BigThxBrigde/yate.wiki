# yate Code Review (Review Master Index)

> This directory was originally named `.trae/issues/`; after this reorganization it is unified as `.trae/reviews/`.

> The original 111 KB monolithic file `review.md` has been split chapter by chapter into standalone files following the rule "**one review round = one timestamped document**",

> with content **migrated verbatim** (including evidence and disposition records for already-fixed items; no review content was deleted).

> Directory depth is unchanged; all relative links within files pointing to `yate/**`, `tests/**`, `tools/**`, `.trae/documents/**`,

> and `.trae/rules/**` remain valid and have been verified one by one.

**Naming convention**: `YYYY-MM-DD-<topic>.md` (topic is lowercase English with hyphens). Historical items whose date cannot be established are placed separately in

`legacy-issues.md` (see "Legacy Issues" at the end of this document).

---

## I. At a Glance: Items Not Yet Closed / Not Yet Passing

The table below is an overview of the outstanding items from each review round (⏸ = deferred / won't fix / suspended, 🔧 = to be fixed, 👀 = to be observed,

📌 = record-only, 🟡 = partially closed, ✅ fixed = closed and written off). Total: 29 items:

**13 not closed**, 15 closed (#1 / #3 / #5 / #6 / #12 / #13 / #15 / #17 / #19 /

#20 / #22 / #24 / #25 / #27 / #28), 1 partially closed (#18: first two rounds fixed in three review rounds,

third round registered as won't-fix per user decision). Closed items retain their row and are annotated with disposition;

#26 / #27 were added during the 2026-10-05 full-sweep round (previously missed by the index),

#28 is the full document review of the same round (document governance, not a code defect),

#29 is the AI teammate review of PR !56 (0 blocking / 4 improvements, registered only, not yet disposed).

Remediation plans and commit numbers are in [reviews-open-issues-fixes-plan.md](../documents/reviews-open-issues-fixes-plan.md)

and [reviews-plans-full-sweep-plan.md](../documents/reviews-plans-full-sweep-plan.md) (2026-10-01 full-sweep round).

| # | Date | Outstanding Item | Marker | Source |
|---|---|---|---|---|
| 1 | 2026-09-16 | `ctrl+digit` binding uses the kitty protocol, unsupported by most terminals | ✅ Fixed (2026-10-01 backfill: keybinding-fix-wt Phase B win32-input-mode landed covering WT (PB6 probe empirically confirmed ctrl+1 frame); legacy terminal limitations annotated in PB4 bilingual manual; conhost / VS Code residue merged into #10 PB5 manual matrix) | [2026-09-16-full-review.md](2026-09-16-full-review.md) |
| 2 | 2026-09-24 | Windows `os.replace` has a narrower compatibility surface for externally held handles | ⏸ Explicitly won't fix (established trade-off: error-path safety, no data loss, Windows-only) | [2026-09-24-appprotocol-refactoring-review.md](2026-09-24-appprotocol-refactoring-review.md) |
| 3 | 2026-09-25 | `HighlightProbe.doc` should use the precise type `Document` | ✅ Fixed (2026-10-01, `68ad332`: actually `Document \| None`, callable before first pass; deviation record in plan doc) | [2026-09-25-recheck-supplement.md](2026-09-25-recheck-supplement.md) |
| 4 | 2026-09-26 | Gitee Go 3.12 pipeline never actually ran; image availability unverified | 👀 To be observed (not a code defect; confirm on next pipeline trigger) | [2026-09-26-py312-upgrade.md](2026-09-26-py312-upgrade.md) |
| 5 | 2026-09-26 | Full-project review: 6 suggestion-level issues (ConPTY handle race / completion worker silent exception / highlight downgrade zero logging / extension setup half-registered / `editor.py` assembly overload / weak failure-path assertion) | ✅ All fixed (2026-10-01 remediation: 4 code fixes `55e1055` / `9c8bd3a` / `aece343` / `962666c` + 2 write-offs, see doc §8) | [2026-09-26-full-project-review.md](2026-09-26-full-project-review.md) |
| 6 | 2026-09-26 | Under WT, `ctrl+1` drops keys at the physical layer (conhost doesn't encode C0 codes, WT has no kitty CSI-u) | ✅ Fixed (2026-10-01 backfill: Phase B main body complete — chord driver enabled win32-input-mode (CSI ?9001h), ctrl+1 reachable under WT, application-layer pilot assertion in place; conhost / VS Code manual retest folded into #10 PB5 matrix) | [2026-09-26-wt-keybinding-ikh1ra.md](2026-09-26-wt-keybinding-ikh1ra.md) |
| 7 | 2026-09-27 | Residual suggestion on input thread's broad `except Exception` (`exc_info` / reset driver / UI notification) | 👀 Registered for evaluation (tension with "replicate stock baseline", needs alignment with upstream fix approach) | [2026-09-27-pr26-keybinding.md](2026-09-27-pr26-keybinding.md) |
| 8 | 2026-09-27 | `explorer._apply_theme` does a full `refresh_tree()` on every theme switch | ⏸ Suspended (current frequency acceptable; split coloring from rebuild if stutter appears) | [2026-09-27-ui-refine.md](2026-09-27-ui-refine.md) |
| 9 | 2026-09-27 | `scrollbars.py::render_bar` replicates upstream 1/8 granularity algorithm | 📌 Record retained (Textual upgrade requires regression of `tests/test_scrollbars.py`) | [2026-09-27-ui-refine.md](2026-09-27-ui-refine.md) |
| 10 | 2026-09-27 | PB5 three-terminal matrix: conhost / VS Code pending manual retest (WT already covered by real-hardware harness) | 🔧 Outstanding manual item | [2026-09-27-keybinding-branch-review.md](2026-09-27-keybinding-branch-review.md) |
| 11 | 2026-09-29 | Pair/tag scan has no search-radius upper bound (AI suggested `max_lines` fallback) | ⏸ Explicitly won't fix (conflicts with approved deviation record #8 "unbounded scan" semantics; truncation would silently mismatch deep-nested pairs) | [2026-09-29-pr35-vim-keymap.md](2026-09-29-pr35-vim-keymap.md) |
| 12 | 2026-09-29 | `_submit_save_as` temporarily lifted `read_only` flag only restored in OSError/UnicodeError branches, no fallback for unexpected exceptions | ✅ Fixed (2026-10-01, `17e2804`: saved flag + finally fallback + regression case) | [2026-09-29-pr37-editor-split.md](2026-09-29-pr37-editor-split.md) |
| 13 | 2026-09-29 | `test_vsc_has_no_duplicate_raw_keys` assertion only reports count mismatch, doesn't list duplicate raw keys (`Keymap._index` silently overwrites; guard test's failure output should name the duplicate key) | ✅ Fixed (2026-10-01, `3c1cee2`: Counter form, failure output names duplicate key) | [2026-09-29-pr38-vscode-keymap.md](2026-09-29-pr38-vscode-keymap.md) |
| 14 | 2026-09-30 | `_TracingGatedTextualHandler` defined inside the `create_devtools_bridge` factory, recreating the class object on every call (reviewer self-assessed "keeping as-is is fine, record only") | ⏸ Explicitly won't fix (cannot inherit at module top level under textual lazy-load constraint; bridge constructed at single point only, re-evaluate if reuse need arises) | [2026-09-30-pr40-logs-tcss-shell-refactor.md](2026-09-30-pr40-logs-tcss-shell-refactor.md) |
| 15 | 2026-10-01 | `_collect_bilingual` TOCTOU: `en_source` judged by `exists()` during collection may be deleted by the time `run()` reads it, `FileNotFoundError` uncaught causing full-pipeline crash | ✅ Fixed (2026-10-01, `714183b`: OSError downgraded to missing page taking translation path + regression case) | [2026-10-01-pack-wiki-round3-review.md](2026-10-01-pack-wiki-round3-review.md) |
| 16 | 2026-10-02 | PR #43 AI review 3 improvements: `_submit_save_as`'s `saved = True` position causes semantic confusion in partial-success scenarios (Low, functional); `_rebuild_tokens_on_edit` full traversal in extreme multiline scenarios (Low, performance, reviewer self-assessed current state reasonable, record only); `_warn_degraded_once` placeholder `%r`/`%s` style inconsistent (Nit, maintainability) | 👀 Registered for decision (all 3 Low/Nit, no blocking) | [2026-10-02-pr43-reviews-sweep-review.md](2026-10-02-pr43-reviews-sweep-review.md) |
| 17 | 2026-10-02 | PR #44 AI review 1 improvement: RST inline markup in `tools/__init__.py` module docstring mis-inserted (an extra pair of backticks before "hatchling", inline-literal never closes) | ✅ Fixed (2026-10-02, `56815e0`) | [2026-10-02-pr44-py-style-audit-review.md](2026-10-02-pr44-py-style-audit-review.md) |
| 18 | 2026-10-02 | PR #45 AI review (three rounds): round 1 vsc paste readonly buffer overwrites unnamed register; round 2 pending_register lifecycle too wide, empty-string mirror guard missing, readonly paste redundant clipboard read, missing backend-unavailable pin case; round 3 vsc cut atomicity (write register first then delete), readonly paste suggested silent return | 🟡 Round 1 / Round 2 fixed (2026-10-02, `64f5eeb` + 3 fixes 1 pin); Round 3 ⏸ registered won't fix (2026-10-02 user decision) | [2026-10-02-pr45-system-clipboard-review.md](2026-10-02-pr45-system-clipboard-review.md) |
| 19 | 2026-10-02 | PR #46 AI review 1 improvement: `test_app_css.py`'s `_default_css_violations` only scans `ast.Assign`, `DEFAULT_CSS: str = "inline"` (`ast.AnnAssign`) silently passed | ✅ Fixed (branch commit `5fca69b`: full-module scan Assign + AnnAssign + negative drill; fix not in PR at review time so PR visible commits don't include it, closed with PR after push); this round ⏸ registered no separate fix (2026-10-02 user decision) | [2026-10-02-pr46-remove-inline-default-css-review.md](2026-10-02-pr46-remove-inline-default-css-review.md) |
| 20 | 2026-10-03 | PR #47 AI review 2 improvements: `_section_packages()` column width computed by canonical name (key) but rendered with display name (value), column `[packages]` misaligns when display name is longer; two specs hardcode core dependency names, tension with "single source of truth" goal | ✅ Fixed (2026-10-03: `2696aa1` extracted stdlib-only `yate/dist_meta.py` + `c9c8348` column width by `.values()` + `736c637` spec build-time derived, see that doc) | [2026-10-03-pr47-ai-review.md](2026-10-03-pr47-ai-review.md) |
| 21 | 2026-10-03 | PR #49 AI review 3 improvements: inline diff highlight offset on lines containing tab (render correctness, unreviewed); wasteful full `expand_char` expansion on overlong lines (performance, unreviewed); two `on_unmount` missing `@override` (consistency, verified true) | ⏸ Registered this round no separate fix (2026-10-03 user decision; registered in diff-tool-plan.md legacy todo) | [2026-10-03-pr49-diff-tool-ai-review.md](2026-10-03-pr49-diff-tool-ai-review.md) |
| 22 | 2026-10-03 | Full python-code-review: 83 items (0 CRITICAL / 15 WARNING / 68 SUGGESTION, covering yate/ tools/ tests/ pack/): R-19 (on_key unconditionally swallows keys) conflicts with architecture rule R10, not fixed per rule; remaining 82 items all fixed and backfilled | ✅ All fixed (2026-10-03, `90ad524`…`867acea` ten fix/case commits; plan and disposition table in [python-code-review-fixes-plan.md](../documents/python-code-review-fixes-plan.md), gate measured pyright 0 errors + pytest all green + coverage 91.26%) | [2026-10-03-python-code-review.md](2026-10-03-python-code-review.md) |
| 23 | 2026-10-03 | PR #52 AI teammate review 3 improvements (no blocking, risk low): ① `session.py` split invariant uses `assert` (stripped under `-O`); ② `pack/_common.py` `_pkg_path` duplicates `SpecInputs.pkg_path`; ③ `gitdata.py` `read_tags` space-separated cannot tolerate tag names containing spaces | 👀 Registered for disposition (2026-10-04 registration; review record [2026-10-03-pr52-ai-review.md](2026-10-03-pr52-ai-review.md)) | [2026-10-03-pr52-ai-review.md](2026-10-03-pr52-ai-review.md) |
| 24 | 2026-10-04 | syntax-langs branch review + plan implementation check ([PR !53](https://gitee.com/jermaine/yate/pulls/53#note_51442774_conversation_191380732) note 51442774; issue IKJLTB built-in syntax highlighting extension, 7 commits / 51 files): W3 acceptance not executed (`tree-sitter-fsharp` not installed, fsharp query node names all untested); `@builtin` at `markdown.scm:17` not registered into `DEFAULT_CAPTURE_MAP`, silently ineffective; 4 doc promises exceed implementation (batch `%VAR%` / manual "two extension examples" actually 7 / README counts Perl into ts coverage / `.gitignore` suffix deduction); scss/less routed to CSS grammar; missing two static guards for scm capture-name vs three manifest consistency | ✅ Fixed (2026-10-04, user approved full scope; G1–G8 + H1–H10 disposition one by one in [syntax-langs-review-fixes-plan.md](../documents/syntax-langs-review-fixes-plan.md); W3 acceptance supplemented by new `tests/test_extension_examples.py`; gate pyright 0 + 1747 passed + 22 architecture + coverage 91.19%) | [2026-10-04-syntax-langs.md](2026-10-04-syntax-langs.md) |
| 25 | 2026-10-05 | Gitee PR !54 AI teammate review **two rounds** ([note 51443873](https://gitee.com/jermaine/yate/pulls/54#note_51443873_conversation_191386654) conversation 191386654 + [note 51445224](https://gitee.com/jermaine/yate/pulls/54#note_51445224_conversation_191392268) conversation 191392268; `enh/input-assist` input assist): round 2 ⛔ 1 blocking (`vim.py::_shift_row` over-counts with semantics "current line ×N levels", inconsistent with vim's "`3>` three lines down one level each") + 2 improvements (`delete_backward` bypasses `set_cursor`; G9 baseline takes mean); round 3 ⚠️ 0 blocking + 2 improvements (PR mixes in unrelated ai-specs docs; `closes_block` not wired) | ✅ Round 2 blocking and improvement 1 fixed (2026-10-05, adopted **align-with-vim-semantics** route: `3>` changed to three lines down one level each, truncated at file end, help text `Indent [count] lines` thus corrected; along with `delete_backward`, 3 cases pinning old semantics + 3 wording spots in zh/en manuals; gate pyright 0 + 22 architecture + 1788 passed + coverage 91.27%); round 3 improvement 1 manually disposed by user (`6937900` deleting three ai-specs docs, not registered as todo); ⏸ round 2 improvement 2 per reviewer self-assessment record only; 👀 round 3 improvement 2 registered G9-3 (`closes_block` long-unwired, reviewer endorsed keeping ruling); VISUAL-mode count difference registered won't fix (out of review scope). Disposition in [input-assist-review-fixes-plan.md](../documents/input-assist-review-fixes-plan.md) §5 | [2026-10-05-pr54-input-assist-ai-review.md](2026-10-05-pr54-input-assist-ai-review.md) |
| 26 | 2026-10-03 | Gitee PR #51 AI teammate review ([note 51435445](https://gitee.com/jermaine/yate/pulls/51#note_51435445_conversation_191349311) conversation 191349311; `fix/path-space-handling`, issue IKJK0B, space-containing path parsing `_split_paths` / `_strip_quotes`): 1 improvement — `_saveas` / `_split` / `_vsplit`'s `_strip_quotes` calls missing leading `.strip()` | ⏸ Registered this round no separate fix (2026-10-03 user decision; verification conclusion scenario currently unreachable: `run_command` entry already `text.strip()` + `split(maxsplit=1)`, a defensive consistency issue) | [2026-10-03-pr51-path-space-ai-review.md](2026-10-03-pr51-path-space-ai-review.md) |
| 27 | 2026-10-03 | wiki translation progress change review (PR !50, `feat/wiki-translate-progress`, `tools/pack/wiki.py` pre-scan + rich Progress): 2 major + 3 minor fixed (`19f44f0`), 1 NTH not adopted | ✅ Fixed (2026-10-03, `19f44f0`; this item added during 2026-10-05 full-sweep round, previously missed by index) | [2026-10-03-wiki-translate-progress.md](2026-10-03-wiki-translate-progress.md) |
| 28 | 2026-10-05 | **Full document review** (207 controlled Markdown, excluding rules/agents; mechanical checkup + semantic deep review of 12 user-facing docs + 147 plan-status forensics): naming violations 26→0, real machine paths 51→0, broken links 22→6 files (only truly broken targets remain), `yate/docs` bilingual always paired; found and corrected 9 classes in README, 8 in `yate/docs`, 12 in wikis semantic deviations | ✅ Disposed (2026-10-05, branch `ref/doc-review-sweep`; 2 docs not implemented / 4 partially implemented / 7 superseded uniformly annotated with status blocks and summarized in [`.trae/documents/overview.md`](../documents/overview.md); gate pyright 0 + 1818 tests 0 failures + 22 architecture + coverage 91.27%. This item is a document-governance round, not a code defect) | [2026-10-05-doc-review-sweep.md](2026-10-05-doc-review-sweep.md) |
| 29 | 2026-10-05 | Gitee PR !56 AI teammate review ([note 51450173](https://gitee.com/jermaine/yate/pulls/56#note_51450173_conversation_191412615) conversation 191412615; `enh/pack-wiki-parallel`, issue IKJPEK, self-assessed risk low): 4 improvements — ① `store_manifest` via `_write_page_text` fixed to `WIKI_PAGE_WRITE`, the already-defined `WIKI_MANIFEST_WRITE` (`WIKI-0105`) has no references; ② `_read_source_bytes` reports generic `OSError` as `WIKI_ZH_SOURCE_MISSING`, `WIKI_SOURCE_UNREADABLE` (`WIKI-0103`) unused; ③ `_emit_mode` / `_COLLECTED_FAILURES` module-level globals cleared early in `finally`, `run()` not reentrant; ④ `needs_translation` and `_prepare_pages` have duplicated judgment logic | 👀 Registered undisposed (2026-10-05 registration, 0 blocking / 4 improvements, 2 functional + 2 maintainability) | [2026-10-05-pr56-pack-wiki-parallel-ai-review.md](2026-10-05-pr56-pack-wiki-parallel-ai-review.md) |

---

## II. Review Round Master Table

Conclusions are taken from each document's own records (four-dimension tables, ⛔/✅ conclusion rows, item check-off status); "current disposition status" is annotated faithfully,

this pass is documentation reorganization only; no code changes were made to any unfixed item.

| Date | Review Scope / Target | Conclusion (pass or not) | Blocking / Improvement Count | Current Disposition | Document |
|---|---|---|---|---|---|
| (early, undated) | Historical issue registry: input flicker, hang on non-existent filename | Pass | 0 blocking / 2 items | ✅ All fixed | [legacy-issues.md](legacy-issues.md) |
| 2026-09-16 | **Full code review (first full pass, entire `yate/` repo)** | ❌ Failed (10 Critical items must be fixed) | 10 Critical / 29 Suggestion / 15 Nice-to-have | ✅ All fixed (2026-10-01 backfill: last item kitty `ctrl+digit` covered by Phase B win32-input-mode, see glance #1) | [2026-09-16-full-review.md](2026-09-16-full-review.md) |
| 2026-09-23 | Full code review (round 2: atomic write / undo cap / `modified` O(n) / expected column / extension auto-load / silent except / symlink loop) | ✅ Pass | 0 blocking / 7 items | ✅ All fixed (`05106d5` / `5190225` / `b0d154d` / `a89a720`) | [2026-09-23-full-review.md](2026-09-23-full-review.md) |
| 2026-09-23 | Invalidated-item archive (recheck baseline 2026-09-23 current code) | ➖ N/A (invalidated, archived only) | 0 / 0 (3 table rows) | ⬜ Invalidated: Python 3.9 compatibility, Chinese docstring, unused imports | [2026-09-23-invalidated-items.md](2026-09-23-invalidated-items.md) |
| 2026-09-23 | Smoke-test scenario supplement investigation (`run --coverage` gap, `0984361`) | ✅ Pass | 0 blocking / 2 items | ✅ All fixed (P2 decision gate G2 + wave-2 SP6, including smoke `terminal_focus_editor`) | [2026-09-23-smoke-scenarios.md](2026-09-23-smoke-scenarios.md) |
| 2026-09-23 | Incidental finding from completion-popup key-pass fix (Esc reopens popup with in-flight worker) | ✅ Pass | 0 blocking / 1 item | ✅ All fixed (three-state flag + 3 guards) | [2026-09-23-completion-popup-race.md](2026-09-23-completion-popup-race.md) |
| 2026-09-23 | Test mock target check (22 sites / 15 distinct targets, after layered refactor) | ✅ Pass (no changes needed) | 0 blocking / 0 defects | ✅ Conclusion: no silent failures, `tests/` needs no changes | [2026-09-23-test-mock-audit.md](2026-09-23-test-mock-audit.md) |
| 2026-09-24 | **PR #13 review fix** (Gitee AI review, two triggers) | ❌ Initial fail → ✅ Re-review pass | 2 blocking / 4 improvements (+1 incidental finding) | ✅ All fixed (9/9), gate measured all green | [2026-09-24-pr13-review.md](2026-09-24-pr13-review.md) |
| 2026-09-24 | **Full code review** (branch `issues/appprotocol-refactoring`, 54 commits / 132 files / +16655−4469) | ❌ Failed (4 reproducible Major regressions M1–M4 + 2 existing functional defects) | 0 Critical / 4 Major / 27 Minor / 12 Suggestion | 🟡 Partially pending: 42/43 fixed, 1 item ⏸ explicitly won't fix (Windows `os.replace`) | [2026-09-24-appprotocol-refactoring-review.md](2026-09-24-appprotocol-refactoring-review.md) |
| 2026-09-24 | Recheck supplement `yate/logs.py` (external review tool 2 items) | ✅ Pass (both Low) | 0 blocking / 2 items | ✅ All fixed (`warn()` stderr None silently discarded; crash/trace filename adds pid) | [2026-09-24-logs-review.md](2026-09-24-logs-review.md) |
| 2026-09-25 | Recheck supplement (external review tool 2 items, `issues/nice-to-have-enh`) | 🟡 Partial pass (1 false-positive + 1 valid) | 0 blocking / 2 items | ✅ All fixed (2026-10-01 remediation: EOL write-back = ⛔ false-positive archived; `HighlightProbe.doc` fixed `68ad332`) | [2026-09-25-recheck-supplement.md](2026-09-25-recheck-supplement.md) |
| 2026-09-26 | Python 3.12 upgrade migration review (branch `py-upgrade-3.12`, 4 commits) | ✅ Pass (no critical / major) | 0 blocking / 2 minor | 🟡 Partially pending: 1 fixed (`harness.py` import flattening); Gitee Go 3.12 image 👀 to be observed | [2026-09-26-py312-upgrade.md](2026-09-26-py312-upgrade.md) |
| 2026-09-26 | readonly feature review (two rounds: local self-check + Gitee PR #24) | ⛔ PR initial fail → ✅ pass after fix | 1 blocking / 13 improvements (6 self-check + 8 PR, 1 dedup) | ✅ All fixed (`8b6b1b4` / `d960a08` / `1f82fae` / `dd47be0`) | [2026-09-26-readonly-feature.md](2026-09-26-readonly-feature.md) |
| 2026-09-26 | **Full project review report** (master `faa6d75`, 5 read-only subagents + main-agent review) | ✅ Pass (overall 8.5/10, no fatal / severe) | 0 blocking / 6 suggestion-level | ✅ All fixed (2026-10-01 remediation round: 4 code fixes + 2 write-offs, see doc §8) | [2026-09-26-full-project-review.md](2026-09-26-full-project-review.md) |
| 2026-09-26 | Windows Terminal keybinding failure (Gitee Issue IKH1RA) | 🟡 Partial pass | 0 blocking / 1 item (with 3 sub-root-causes) | ✅ Fixed (2026-10-01 backfill: `ctrl+p` / `ctrl+/` fixed, `ctrl+1` covered by Phase B win32-input-mode; residual manual retest folded into PB5, see glance #6 / #10) | [2026-09-26-wt-keybinding-ikh1ra.md](2026-09-26-wt-keybinding-ikh1ra.md) |
| 2026-09-27 | Logs/devtools bridge review (branch `fix/logging-tracing-wt`, 3 commits, 2 verification subagents cross-check) | ✅ Pass (no fatal / severe, all suggestion-level) | 0 blocking / 4 items | ✅ All fixed (`44972c9` / `5d3399d` / `e754b27` / `905385f`) | [2026-09-27-devtools-bridge.md](2026-09-27-devtools-bridge.md) |
| 2026-09-27 | Logs/devtools bridge review (**PR #28** Gitee AI review) | ⚠️ No blocking, can merge after optimization | 0 blocking / 3 improvements | ✅ All fixed (`c13f407`, all 3 suggestions adopted) | [2026-09-27-pr28-devtools-bridge.md](2026-09-27-pr28-devtools-bridge.md) |
| 2026-09-27 | Branch review `issues/keybinding-fix-wt` (keyproto + layered trace logging) | ✅ Pass (overall 9/10, merge-quality branch) | 0 blocking / 2 items (1 severe + 1 suggestion) | ✅ All fixed (`b21ff37`); residual PB5 three-terminal matrix 🔧 manual retest | [2026-09-27-keybinding-branch-review.md](2026-09-27-keybinding-branch-review.md) |
| 2026-09-27 | **Gitee PR #26** review (keybinding fix branch, AI teammate review) | ⚠️ No blocking, can merge after optimization | 0 blocking / 3 improvements | 🟡 Partially pending: 3 items disposed, 1 residual suggestion 👀 registered for evaluation | [2026-09-27-pr26-keybinding.md](2026-09-27-pr26-keybinding.md) |
| 2026-09-27 | tcss split implementation review (branch `enh/tcss-enh`, Issue IKINFT) | ✅ Pass (overall 93/100) | 0 blocking / 3 suggestions | ✅ All fixed (all fixed in-place at `7e51d6b`) | [2026-09-27-tcss-split.md](2026-09-27-tcss-split.md) |
| 2026-09-27 | UI refine review (branch `enh/ui-refine`, Issue IKINF3) + **PR #29** AI review | ❌ PR #29 functional fail (1 blocking) → ✅ fixed | 1 blocking / 3 improvements (PR #29) + 2 architecture tensions | 🟡 Partially pending: blocking and improvements fixed + T1/T2 governed; 1 performance item ⏸ suspended, 1 item 📌 record retained | [2026-09-27-ui-refine.md](2026-09-27-ui-refine.md) |
| 2026-09-29 | **Gitee PR #35** review (vim keymap fidelity branch, AI teammate review) | ⛔ 1 blocking (operator exclusive endpoint not clamped) → ✅ pass after fix | 1 blocking / 3 improvements | ✅ Blocking and 2 improvements fixed (`c7c7f69`); 1 item ⏸ explicitly won't fix (see glance #11) | [2026-09-29-pr35-vim-keymap.md](2026-09-29-pr35-vim-keymap.md) |
| 2026-09-29 | editor-split series review (branch `ref/editor-refactoring`, 5 commits, editor.py 1425→882 lines) | ✅ Pass (0 blocking / 0 major) | 0 blocking / 3 minor | ✅ All 3 fixed (`a4990c2` + same-day TRAE-code-review recheck `8d1fb42`) | [2026-09-29-editor-split.md](2026-09-29-editor-split.md) |
| 2026-09-29 | **Gitee PR #37** review (editor-split branch, AI teammate review) | ⚠️ No blocking, can merge after optimization | 0 blocking / 1 improvement | ✅ Fixed (2026-10-01, `17e2804`: `read_only` exception-recovery fallback + regression case) | [2026-09-29-pr37-editor-split.md](2026-09-29-pr37-editor-split.md) |
| 2026-09-29 | **Gitee PR #38** review (vscode keymap review branch, AI teammate review) | ⚠️ No blocking, can merge after optimization | 0 blocking / 1 improvement | ✅ Fixed (2026-10-01, `3c1cee2`: Counter assertion form, see glance #13) | [2026-09-29-pr38-vscode-keymap.md](2026-09-29-pr38-vscode-keymap.md) |
| 2026-09-30 | **Gitee PR #40** review (logs/tcss shell refactor branch, AI teammate review) | ⚠️ No blocking, can merge after optimization | 0 blocking / 1 improvement | ✅ No change needed (sole improvement item reviewer self-assessed "keep as-is", record only, see glance #14) | [2026-09-30-pr40-logs-tcss-shell-refactor.md](2026-09-30-pr40-logs-tcss-shell-refactor.md) |
| 2026-10-01 | **Gitee PR #39** round-3 review (wiki generator + translate module, AI teammate review) | ✅ No blocking, can merge after optimization | 0 blocking / 1 improvement | ✅ Fixed (2026-10-01, `714183b`: TOCTOU OSError downgrade + regression case, see glance #15) | [2026-10-01-pack-wiki-round3-review.md](2026-10-01-pack-wiki-round3-review.md) |
| 2026-10-02 | **Gitee PR #43** review (reviews-open-issues-fixes branch, full 22 commits, AI teammate review) | ⚠️ No blocking, can merge after optimization | 0 blocking / 3 improvements (Low×2 + Nit×1) + 2 positives | 👀 Registered for decision (improvement item 2 reviewer self-assessed current state reasonable, record only, see glance #16) | [2026-10-02-pr43-reviews-sweep-review.md](2026-10-02-pr43-reviews-sweep-review.md) |
| 2026-10-02 | **Gitee PR #44** review (py-style-audit style-normalization branch, full, AI teammate review, two rounds) | ⚠️ No blocking, can merge after optimization (round 1 1 blocking → re-review downgraded to 1 improvement) | Round 1 1 blocking / 1 improvement → re-review 0 blocking / 1 improvement | ✅ Fixed (2026-10-02, `56815e0`: restored paired RST markup in docstring, see glance #17) | [2026-10-02-pr44-py-style-audit-review.md](2026-10-02-pr44-py-style-audit-review.md) |
| 2026-10-02 | **Gitee PR #45** review (system-clipboard integration branch, AI teammate review, three rounds) | ⚠️ No blocking (no blocking in any of three rounds; round 3 2 items registered won't-fix per user decision) | Round 1 1 improvement → Round 2 4 improvements (low) → Round 3 2 improvements (medium) | 🟡 Round 1 / Round 2 fixed (`64f5eeb`: readonly guard; `ec2606e`: pending prefix lifecycle + empty-string guard + paste zero-read symmetry); ⏸ Round 3 won't fix (readonly contract keeps explicit raise, see glance #18) | [2026-10-02-pr45-system-clipboard-review.md](2026-10-02-pr45-system-clipboard-review.md) |
| 2026-10-02 | **Gitee PR #46** review (remove-inline-default-css branch, issue IKJHPH, AI teammate review) | ⚠️ No blocking, can merge after optimization (risk low) | 0 blocking / 1 improvement | ✅ Improvement item fixed in branch (`5fca69b`, AnnAssign into scan; not pushed at review time); ⏸ Registered this round no separate fix (user decision, see glance #19) | [2026-10-02-pr46-remove-inline-default-css-review.md](2026-10-02-pr46-remove-inline-default-css-review.md) |
| 2026-10-03 | **Gitee PR #47** review (diag-package-sync branch, issue IKJJFI, AI teammate review) | ⚠️ No blocking, can merge after optimization (risk low) | 0 blocking / 2 improvements | ✅ All fixed (2026-10-03, `2696aa1` / `c9c8348` / `736c637`, see glance #20) | [2026-10-03-pr47-ai-review.md](2026-10-03-pr47-ai-review.md) |
| 2026-10-03 | **Gitee PR #49** review (diff-tool branch, issue IKJC88, AI teammate review) | ⚠️ No blocking, can merge after optimization (risk low) | 0 blocking / 3 improvements | ⏸ Registered this round no separate fix (2026-10-03 user decision, see glance #21) | [2026-10-03-pr49-diff-tool-ai-review.md](2026-10-03-pr49-diff-tool-ai-review.md) |
| 2026-10-03 | **Full python-code-review** (master `2c124a7` entire Python repo, skill six-dimension framework, 7 parallel read-only review subagents + main-agent verify-and-fix) | ⚠️ MINOR ISSUES (0 CRITICAL, no blocking; R-19 conflicts with R10, not fixed per rule) | 0 CRITICAL / 15 WARNING / 68 SUGGESTION | ✅ All fixed (82/83, `90ad524`…`867acea`; disposition table in [python-code-review-fixes-plan.md](../documents/python-code-review-fixes-plan.md)) | [2026-10-03-python-code-review.md](2026-10-03-python-code-review.md) |
| 2026-10-03 | **Gitee PR #52 AI teammate review** (python-code-review fix branch, note 51438554, AI teammate "PR observer") | ⚠️ No blocking, can merge after optimization (risk low) | 0 blocking / 3 improvements | 👀 Registered for disposition (2026-10-04 registration, see glance #23) | [2026-10-03-pr52-ai-review.md](2026-10-03-pr52-ai-review.md) |
| 2026-10-03 | **Gitee PR #51 review** (path-space-handling branch, space-containing path parsing, AI teammate review) | ⚠️ No blocking, can merge after optimization (risk low) | 0 blocking / 1 improvement | ⏸ Registered no separate fix (2026-10-03 user decision; verification: scenario unreachable, defensive consistency) | [2026-10-03-pr51-path-space-ai-review.md](2026-10-03-pr51-path-space-ai-review.md) |
| 2026-10-03 | **PR !50 review** (wiki translation progress change, `tools/pack/wiki.py` pre-scan + rich Progress) | ⚠️ MINOR ISSUES (no blocking) | 2 major / 3 minor / 1 NTH | ✅ 2 major + 3 minor fixed (`19f44f0`); 1 NTH not adopted | [2026-10-03-wiki-translate-progress.md](2026-10-03-wiki-translate-progress.md) |
| 2026-10-04 | **syntax-langs branch review + plan implementation check + three-round fix** ([PR !53](https://gitee.com/jermaine/yate/pulls/53#note_51442774_conversation_191380732) note 51442774; `enh/syntax-langs`, issue IKJLTB, at review time 7 commits / 51 files / +2182 −223; 3 read-only review subagents + 2 rounds `code-review-expert` recheck + main-agent item-by-item recheck) | ⚠️ MINOR ISSUES (0 CRITICAL; W1/W2/W4/W5 pass, W3 acceptance not executed) | 0 CRITICAL / 5 WARNING (plan-check phase G1–G5) / several SUGGESTION (18 total item-by-item: G1–G8 + H1–H10) | ✅ All fixed (full disposition: G1–G8 + H1–H10, 2026-10-04, three rounds: review 6 WARNING → recheck 5 actually fixed + W2' over-coloring → comment residue and assertion hardening; gate pyright 0 + 1747 passed + 22 architecture + coverage 91.19%; see [syntax-langs-review-fixes-plan.md](../documents/syntax-langs-review-fixes-plan.md)) | [2026-10-04-syntax-langs.md](2026-10-04-syntax-langs.md) |
| 2026-10-05 | **Gitee PR !54 AI teammate review** (two rounds: [note 51443873](https://gitee.com/jermaine/yate/pulls/54#note_51443873_conversation_191386654) conversation 191386654 + [note 51445224](https://gitee.com/jermaine/yate/pulls/54#note_51445224_conversation_191392268) conversation 191392268; `enh/input-assist` input assist, issue IKJMQ2, self-assessed risk all low) | ⛔ Round 2 fail (1 blocking + 2 improvements) → ⚠️ Round 3 no blocking (2 improvements, blocking item no longer appears) | Round 2 1 blocking / 2 improvements; Round 3 0 blocking / 2 improvements | ✅ Round 2 blocking and improvement 1 fixed (2026-10-05, align vim multi-line semantics + `delete_backward` goes through `set_cursor`; along with 3 cases and 3 wording spots in zh/en manuals); Round 3 improvement 1 manually disposed by user (`6937900`); ⏸ Round 2 improvement 2 (G9 mean baseline) registered won't fix; 👀 Round 3 improvement 2 registered G9-3; VISUAL count difference registered won't fix (see glance #25) | [2026-10-05-pr54-input-assist-ai-review.md](2026-10-05-pr54-input-assist-ai-review.md) |
| 2026-10-05 | **Full document review (doc-review-sweep)** (207 controlled Markdown, excluding `.trae/rules` and `.trae/agents`; 3 read-only subagents file-parallel + main-agent item-by-item recheck + mechanical checkup script) | ✅ Pass (no blocking) | naming 26 / real path 51 / broken links 22 files; semantic deviation 29 classes (README 9 + `yate/docs` 8 + wikis 12); plan status 147 docs forensics one by one | ✅ Disposed (naming violations→0, real paths→0, broken links→6 files only truly broken targets remain; 147 docs unified status blocks + `.trae/documents/overview.md` summary; gate pyright 0 + 1818 tests + 22 architecture + coverage 91.27%) | [2026-10-05-doc-review-sweep.md](2026-10-05-doc-review-sweep.md) |
| 2026-10-05 | **Gitee PR !56 AI teammate review** ([note 51450173](https://gitee.com/jermaine/yate/pulls/56#note_51450173_conversation_191412615) conversation 191412615; `enh/pack-wiki-parallel`, pack wiki enhancement of issue IKJPEK: thread pool of ≤10 docs per batch + concurrency cap CPU×2, `error[CODE]: message` error-code system, `--jobs`/`--debug`) | ⚠️ No blocking, can merge after optimization (risk low) | 0 blocking / 4 improvements (2 functional + 2 maintainability) | 👀 Registered undisposed (2026-10-05; P1 manifest error code / P2 `_read_source_bytes` OSError code / P3 emitter global teardown race / P4 `needs_translation` duplicates `_prepare_pages` judgment) | [2026-10-05-pr56-pack-wiki-parallel-ai-review.md](2026-10-05-pr56-pack-wiki-parallel-ai-review.md) |

**Status legend**: ✅ All fixed ｜ 🟡 Partially pending ｜ ⬜ Invalidated ｜ ➖ N/A

---

## III. Appendix A: Original `review.md` Section → New File Mapping Table

| Original `review.md` Section (top-level `##`) | Original Line Range | New File |
|---|---|---|
| `# yate Code Review` (file title) | 1 | This file (index title) |
| `## 历史问题` | 3–6 | `legacy-issues.md` |
| `## 日志/devtools 桥接评审（fix/logging-tracing-wt）— 2026-09-27` (first, branch review) | 8–57 | `2026-09-27-devtools-bridge.md` |
| `## 日志/devtools 桥接评审（fix/logging-tracing-wt）— 2026-09-27` (section 2, PR #28 AI review) | 61–97 | `2026-09-27-pr28-devtools-bridge.md` |
| `## Windows Terminal 键位失效（IKH1RA）— 2026-09-26` | 101–123 | `2026-09-26-wt-keybinding-ikh1ra.md` |
| `## 全量代码审查 — 2026-09-16` (with Critical / Suggestion / Nice-to-have three subsections) | 126–426 | `2026-09-16-full-review.md` |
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

| Original File (`.trae/issues/`) | New File (`.trae/reviews/`) |
|---|---|
| `review_20260926.md` | `2026-09-26-full-project-review.md` |
| `review_20260927.md` | `2026-09-27-tcss-split.md` |
| `review_keybinding_20260927.md` | `2026-09-27-keybinding-branch-review.md` |
| `review_ui_refine_20260927.md` | `2026-09-27-ui-refine.md` |

---

## IV. Appendix B: Legacy Issues (Require Main-Agent Decision)

1. **`legacy-issues.md` undated**: The original `## 历史问题` section records no date (two early UX issues,

   predating the 2026-09-16 first full review), so it was not named with the `YYYY-MM-DD-` prefix.

   **(2026-09-29 decision: keep as-is** — filename retains `legacy-issues.md` without date prefix**)**.

2. ~~Repo still had 3 references pointing to the old path `.trae/issues/review.md`~~

   **(2026-09-29 fixed**: all three changed to point to `.trae/reviews/2026-09-24-pr13-review.md`,

   modified via `tools/changelog/zh_overrides.json` as source and regenerated all four changelog targets,

   `python -m tools.changelog check` passed; also per d66ace9 convention backfilled Chinese summaries for 8

   newly-appeared commits after merge, missing translations 112 → 104, the rest all pre-v0.2.6 backlog**)**:

   - `CHANGELOG.zh.md` (regenerated)
   - `yate/resources/changelog.zh.md` (regenerated)
   - `tools/changelog/zh_overrides.json` (source)

3. **Same-day same-name sections**: In the original `review.md`, "日志/devtools 桥接评审（fix/logging-tracing-wt）— 2026-09-27"

   appears twice with identical titles (the former a branch review, the latter a PR #28 AI review); at split time they were distinguished by content into

   `-devtools-bridge` and `-pr28-devtools-bridge` as two separate files, not merged.
