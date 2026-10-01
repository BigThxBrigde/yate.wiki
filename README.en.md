# yate Code Review (Master Review Index)

> This directory was originally named `.trae/issues/` and has been unified into `.trae/reviews/` after this reorganization.

> The original 111 KB giant file `review.md` has been split chapter-by-chapter into standalone files following the principle of "**one review round = one timestamped document**",

> with content migrated **verbatim** (including evidence and disposition records for already-fixed items; no review content was deleted).

> Directory depth is unchanged; relative links inside the files pointing to `yate/**`, `tests/**`, `tools/**`, `.trae/documents/**`,

> and `.trae/rules/**` all remain valid and have been verified one by one.

**Naming convention**: `YYYY-MM-DD-<topic>.md` (topic is lowercase hyphenated English). Historical items with no ascertainable date are placed separately in

`legacy-issues.md` (see "Legacy Issues" at the end).

---

## I. Quick Overview: Items Still Open / Not Yet Passed

The following 15 items are entries **still not closed** across the various review rounds (⏸ = deferred/won't-fix/suspended, 🔧 = to be fixed, 👀 = under observation),

ordered by the date of the round they belong to. All other rounds have **passed and been fully fixed**.

| # | Date | Open Item | Marker | Source |
|---|---|---|---|---|
| 1 | 2026-09-16 | `ctrl+digit` binding uses the kitty protocol, unsupported by most terminals | ⏸ Deferred (P2 decision gate G1, to be handled together with `FOCUS_EDITOR_KEY` after the WT keybinding refactor) | [2026-09-16-full-review.md](2026-09-16-full-review.md) |
| 2 | 2026-09-24 | Windows `os.replace` compatibility surface narrowed for externally held handles | ⏸ Explicitly won't fix (established tradeoff: error path is safe, no data loss, Windows-only) | [2026-09-24-appprotocol-refactoring-review.md](2026-09-24-appprotocol-refactoring-review.md) |
| 3 | 2026-09-25 | `HighlightProbe.doc` should use the precise type `Document` | 🔧 Unfixed (valid, Low/maintainability) | [2026-09-25-recheck-supplement.md](2026-09-25-recheck-supplement.md) |
| 4 | 2026-09-26 | The Gitee Go 3.12 pipeline has never actually run; image availability unverified | 👀 Under observation (not a code defect; confirm at next pipeline trigger) | [2026-09-26-py312-upgrade.md](2026-09-26-py312-upgrade.md) |
| 5 | 2026-09-26 | Full-project review: 6 suggestion-level issues (ConPTY handle race / completion worker silent exception / highlight fallback zero logging / extension half-registered setup / `editor.py` assembly overload / weak failure-path assertions) | 🔧 Pending scheduling (P1×3, P2×2, P3×1) | [2026-09-26-full-project-review.md](2026-09-26-full-project-review.md) |
| 6 | 2026-09-26 | Under WT, `ctrl+1` loses the key at the physical layer (conhost does not encode C0 codes, WT lacks kitty CSI-u) | 🔧 Partially to be fixed (`ctrl+p`/`ctrl+/` already fixed; `ctrl+1` needs a self-built input channel in Phase B, not yet started) | [2026-09-26-wt-keybinding-ikh1ra.md](2026-09-26-wt-keybinding-ikh1ra.md) |
| 7 | 2026-09-27 | Residual suggestions about the broad `except Exception` in the input thread (`exc_info` / driver reset / UI notification) | 👀 Registered for evaluation (tension with "replicating the stock baseline"; needs alignment with the upstream fix) | [2026-09-27-pr26-keybinding.md](2026-09-27-pr26-keybinding.md) |
| 8 | 2026-09-27 | `explorer._apply_theme` performs a full `refresh_tree()` on every theme switch | ⏸ Suspended (current frequency acceptable; split coloring from rebuilding if lag appears) | [2026-09-27-ui-refine.md](2026-09-27-ui-refine.md) |
| 9 | 2026-09-27 | `scrollbars.py::render_bar` replicates the upstream 1/8 granularity algorithm | 📌 Kept on record (Textual upgrade requires regression against `tests/test_scrollbars.py`) | [2026-09-27-ui-refine.md](2026-09-27-ui-refine.md) |
| 10 | 2026-09-27 | PB5 three-terminal matrix: conhost / VS Code pending manual retest (WT already covered by the real-machine harness) | 🔧 Remaining manual item | [2026-09-27-keybinding-branch-review.md](2026-09-27-keybinding-branch-review.md) |
| 11 | 2026-09-29 | Pairing/tag scanning has no search radius limit (AI suggested a `max_lines` fallback) | ⏸ Explicitly won't fix (conflicts with approved deviation record #8 "unbounded scanning"; truncation would cause silently mismatched deeply nested pairs) | [2026-09-29-pr35-vim-keymap.md](2026-09-29-pr35-vim-keymap.md) |
| 12 | 2026-09-29 | The `read_only` flag temporarily lifted in `_submit_save_as` is only restored on the OSError/UnicodeError branch, with no fallback for unexpected exceptions | 🔧 To be fixed (Low/maintainability; pre-existing baseline issue not introduced by the PR) | [2026-09-29-pr37-editor-split.md](2026-09-29-pr37-editor-split.md) |
| 13 | 2026-09-29 | `test_vsc_has_no_duplicate_raw_keys` only asserts a count mismatch without listing the duplicated raw keys (the failure output of the `Keymap._index` silent-overwrite guard test should name the duplicate keys) | 🔧 To be fixed (Low/maintainability; PR #38 AI improvement item) | [2026-09-29-pr38-vscode-keymap.md](2026-09-29-pr38-vscode-keymap.md) |
| 14 | 2026-09-30 | `_TracingGatedTextualHandler` is defined inside the `create_devtools_bridge` factory, recreating the class object on every call (reviewer self-assessment: "keeping the status quo is fine, recorded for reference only") | ⏸ Explicitly won't fix (cannot inherit at module top level under textual's lazy-loading constraint; the bridge is constructed at a single point; re-evaluate if reuse needs arise) | [2026-09-30-pr40-logs-tcss-shell-refactor.md](2026-09-30-pr40-logs-tcss-shell-refactor.md) |
| 15 | 2026-10-01 | `_collect_bilingual` TOCTOU: the `en_source` determined by `exists()` during collection may already be deleted when `run()` reads it, and `FileNotFoundError` is not caught, crashing the whole flow | 🔧 To be fixed (Low/maintainability; PR #39 round-3 AI improvement item) | [2026-10-01-pack-wiki-round3-review.md](2026-10-01-pack-wiki-round3-review.md) |

---

## II. Master Table of Review Rounds

Conclusions are taken from each document's own records (four-dimension table, ⛔/✅ conclusion rows, item checkbox states); "current disposition" is marked as-is.

This round was documentation reorganization only; no code changes were made to any unfixed item.

| Date | Review Scope / Target | Conclusion (pass or not) | Blocking / Improvement Item Count | Current Disposition | Document |
|---|---|---|---|---|---|
| (early, no date) | Historical issue registration: input flicker, hanging on nonexistent filename | Passed | 0 blocking / 2 items | ✅ Fully fixed | [legacy-issues.md](legacy-issues.md) |
| 2026-09-16 | **Full code review (first full pass, entire `yate/` repo)** | ❌ Failed (10 Critical items must be fixed) | 10 Critical / 29 Suggestion / 15 Nice-to-have | 🟡 Partially to be fixed: 53/54 fixed, 1 item ⏸ deferred (kitty `ctrl+digit`) | [2026-09-16-full-review.md](2026-09-16-full-review.md) |
| 2026-09-23 | Full code review (second round: atomic write / undo cap / `modified` O(n) / expected columns / extension auto-loading / silent except / symlink cycles) | ✅ Passed | 0 blocking / 7 items | ✅ Fully fixed (`05106d5` / `5190225` / `b0d154d` / `a89a720`) | [2026-09-23-full-review.md](2026-09-23-full-review.md) |
| 2026-09-23 | Archive of invalidated items (recheck baseline: current code as of 2026-09-23) | ➖ Not applicable (invalidated, archive only) | 0 / 0 (3 rows) | ⬜ Invalidated: Python 3.9 compatibility, Chinese docstrings, unused imports | [2026-09-23-invalidated-items.md](2026-09-23-invalidated-items.md) |
| 2026-09-23 | Smoke test scenario supplement investigation (`run --coverage` gap, `0984361`) | ✅ Passed | 0 blocking / 2 items | ✅ Fully fixed (P2 decision gate G2 + wave two SP6, including smoke test `terminal_focus_editor`) | [2026-09-23-smoke-scenarios.md](2026-09-23-smoke-scenarios.md) |
| 2026-09-23 | Incidental finding from the completion popup key passthrough fix (in-flight worker reopens popup after Esc) | ✅ Passed | 0 blocking / 1 item | ✅ Fully fixed (three-state flag + 3 guards) | [2026-09-23-completion-popup-race.md](2026-09-23-completion-popup-race.md) |
| 2026-09-23 | Test mock target audit (22 sites / 15 distinct targets, after layered refactor) | ✅ Passed (no changes needed) | 0 blocking / 0 defects | ✅ Conclusion: no silent failures, no changes needed in `tests/` | [2026-09-23-test-mock-audit.md](2026-09-23-test-mock-audit.md) |
| 2026-09-24 | **PR #13 review fixes** (Gitee AI review, triggered twice) | ❌ Initial review failed → ✅ Re-review passed | 2 blocking / 4 improvements (+1 incidental finding) | ✅ Fully fixed (9/9), gates verified all green | [2026-09-24-pr13-review.md](2026-09-24-pr13-review.md) |
| 2026-09-24 | **Full code review** (branch `issues/appprotocol-refactoring`, 54 commits / 132 files / +16655−4469) | ❌ Failed (4 reproducible Major regressions M1–M4 + 2 pre-existing functional defects) | 0 Critical / 4 Major / 27 Minor / 12 Suggestion | 🟡 Partially to be fixed: 42/43 fixed, 1 item ⏸ explicitly won't fix (Windows `os.replace`) | [2026-09-24-appprotocol-refactoring-review.md](2026-09-24-appprotocol-refactoring-review.md) |
| 2026-09-24 | Re-review supplement for `yate/logs.py` (2 items from external review tool) | ✅ Passed (both Low) | 0 blocking / 2 items | ✅ Fully fixed (`warn()` silently discarded when stderr is None; pid added to crash/trace filenames) | [2026-09-24-logs-review.md](2026-09-24-logs-review.md) |
| 2026-09-25 | Re-review supplement (2 items from external review tool, `issues/nice-to-have-enh`) | 🟡 Partially passed (1 false positive + 1 valid) | 0 blocking / 2 items | 🟡 Partially to be fixed: EOL write-back = ⛔ false positive archived; `HighlightProbe.doc` precise type 🔧 unfixed | [2026-09-25-recheck-supplement.md](2026-09-25-recheck-supplement.md) |
| 2026-09-26 | Python 3.12 upgrade migration review (branch `py-upgrade-3.12`, 4 commits) | ✅ Passed (no critical / major) | 0 blocking / 2 minor | 🟡 Partially to be fixed: 1 fixed (`harness.py` import flattening); Gitee Go 3.12 image 👀 under observation | [2026-09-26-py312-upgrade.md](2026-09-26-py312-upgrade.md) |
| 2026-09-26 | readonly feature review (two rounds: local self-check + Gitee PR #24) | ⛔ PR initial review failed → ✅ Passed after fixes | 1 blocking / 13 improvements (6 self-check + 8 PR, 1 deduplicated) | ✅ Fully fixed (`8b6b1b4` / `d960a08` / `1f82fae` / `dd47be0`) | [2026-09-26-readonly-feature.md](2026-09-26-readonly-feature.md) |
| 2026-09-26 | **Full-project review report** (master `faa6d75`, 5 read-only subagents + main agent recheck) | ✅ Passed (overall 8.5/10, no fatal / severe) | 0 blocking / 6 suggestion-level | 🟡 Partially to be fixed: P1×3 / P2×2 / P3×1 pending scheduled remediation | [2026-09-26-full-project-review.md](2026-09-26-full-project-review.md) |
| 2026-09-26 | Windows Terminal keybinding failure (Gitee Issue IKH1RA) | 🟡 Partially passed | 0 blocking / 1 item (with 3 sub-root-causes) | 🟡 Partially to be fixed: `ctrl+p` / `ctrl+/` fixed; `ctrl+1` needs Phase B, 🔧 pending start | [2026-09-26-wt-keybinding-ikh1ra.md](2026-09-26-wt-keybinding-ikh1ra.md) |
| 2026-09-27 | Logging/devtools bridge review (branch `fix/logging-tracing-wt`, 3 commits, cross-checked by 2 verification subagents) | ✅ Passed (no fatal / severe, all suggestion-level) | 0 blocking / 4 items | ✅ Fully fixed (`44972c9` / `5d3399d` / `e754b27` / `905385f`) | [2026-09-27-devtools-bridge.md](2026-09-27-devtools-bridge.md) |
| 2026-09-27 | Logging/devtools bridge review (**PR #28** Gitee AI review) | ⚠️ No blocking items, can be merged after optimization | 0 blocking / 3 improvements | ✅ Fully fixed (`c13f407`, all 3 suggestions adopted) | [2026-09-27-pr28-devtools-bridge.md](2026-09-27-pr28-devtools-bridge.md) |
| 2026-09-27 | Branch review `issues/keybinding-fix-wt` (keyproto + layered trace logging) | ✅ Passed (overall 9/10, branch is mergeable quality) | 0 blocking / 2 items (1 severe + 1 suggestion) | ✅ Fully fixed (`b21ff37`); remaining PB5 three-terminal matrix 🔧 manual retest | [2026-09-27-keybinding-branch-review.md](2026-09-27-keybinding-branch-review.md) |
| 2026-09-27 | **Gitee PR #26** review (keybinding fix branch, AI teammate review) | ⚠️ No blocking items, can be merged after optimization | 0 blocking / 3 improvements | 🟡 Partially to be fixed: 3 items handled, 1 residual suggestion 👀 registered for evaluation | [2026-09-27-pr26-keybinding.md](2026-09-27-pr26-keybinding.md) |
| 2026-09-27 | tcss split implementation review (branch `enh/tcss-enh`, Issue IKINFT) | ✅ Passed (overall 93/100) | 0 blocking / 3 suggestions | ✅ Fully fixed (all fixed on the spot in `7e51d6b`) | [2026-09-27-tcss-split.md](2026-09-27-tcss-split.md) |
| 2026-09-27 | UI refine review (branch `enh/ui-refine`, Issue IKINF3) + **PR #29** AI review | ❌ PR #29 functionally failed (1 blocking) → ✅ Fixed | 1 blocking / 3 improvements (PR #29) + 2 architectural tensions | 🟡 Partially to be fixed: blocking and improvements fixed + T1/T2 addressed; 1 performance item ⏸ suspended, 1 item 📌 kept on record | [2026-09-27-ui-refine.md](2026-09-27-ui-refine.md) |
| 2026-09-29 | **Gitee PR #35** review (vim keymap fidelity branch, AI teammate review) | ⛔ 1 blocking (operator exclusive endpoint not clamped) → ✅ Passed after fix | 1 blocking / 3 improvements | ✅ Blocking item and 2 improvements fixed (`c7c7f69`); 1 item ⏸ explicitly won't fix (see overview #11) | [2026-09-29-pr35-vim-keymap.md](2026-09-29-pr35-vim-keymap.md) |
| 2026-09-29 | editor-split series review (branch `ref/editor-refactoring`, 5 commits, editor.py 1425→882 lines) | ✅ Passed (0 blocking / 0 major) | 0 blocking / 3 minor | ✅ All 3 fixed (`a4990c2` + same-day TRAE-code-review recheck `8d1fb42`) | [2026-09-29-editor-split.md](2026-09-29-editor-split.md) |
| 2026-09-29 | **Gitee PR #37** review (editor-split branch, AI teammate review) | ⚠️ No blocking items, can be merged after optimization | 0 blocking / 1 improvement | 🟡 1 item 🔧 registered as to-do (`read_only` exception recovery fallback, pre-existing baseline issue) | [2026-09-29-pr37-editor-split.md](2026-09-29-pr37-editor-split.md) |
| 2026-09-29 | **Gitee PR #38** review (vscode keymap review branch, AI teammate review) | ⚠️ No blocking items, can be merged after optimization | 0 blocking / 1 improvement | 🟡 1 item 🔧 registered as to-do (duplicate-key assertion diagnostic info, see overview #13) | [2026-09-29-pr38-vscode-keymap.md](2026-09-29-pr38-vscode-keymap.md) |
| 2026-09-30 | **Gitee PR #40** review (logs/tcss shell refactor branch, AI teammate review) | ⚠️ No blocking items, can be merged after optimization | 0 blocking / 1 improvement | ✅ No change needed (the sole improvement item was self-assessed by the reviewer as "keeping the status quo", recorded only, see overview #14) | [2026-09-30-pr40-logs-tcss-shell-refactor.md](2026-09-30-pr40-logs-tcss-shell-refactor.md) |
| 2026-10-01 | **Gitee PR #39** round-3 review (wiki generator + translate module, AI teammate review) | ✅ No blocking items, can be merged after optimization | 0 blocking / 1 improvement | 🟡 1 item 🔧 registered as to-do (`_collect_bilingual` TOCTOU, see overview #15) | [2026-10-01-pack-wiki-round3-review.md](2026-10-01-pack-wiki-round3-review.md) |

**Status legend**: ✅ Fully fixed ｜ 🟡 Partially to be fixed ｜ ⬜ Invalidated ｜ ➖ Not applicable

---

## III. Appendix A: Original `review.md` Chapter → New File Mapping Table

| Original `review.md` chapter (top-level `##`) | Original line range | New file |
|---|---|---|
| `# yate Code Review` (file title) | 1 | This file (index title) |
| `## Historical Issues` | 3–6 | `legacy-issues.md` |
| `## Logging/devtools bridge review (fix/logging-tracing-wt) — 2026-09-27` (first, branch review) | 8–57 | `2026-09-27-devtools-bridge.md` |
| `## Logging/devtools bridge review (fix/logging-tracing-wt) — 2026-09-27` (second section, PR #28 AI review) | 61–97 | `2026-09-27-pr28-devtools-bridge.md` |
| `## Windows Terminal keybinding failure (IKH1RA) — 2026-09-26` | 101–123 | `2026-09-26-wt-keybinding-ikh1ra.md` |
| `## Full code review — 2026-09-16` (including Critical / Suggestion / Nice-to-have subsections) | 126–426 | `2026-09-16-full-review.md` |
| `## Full code review — 2026-09-23` | 428–448 | `2026-09-23-full-review.md` |
| `## Invalidated items` | 451–461 | `2026-09-23-invalidated-items.md` |
| `## Smoke test scenario supplement investigation — 2026-09-23` | 464–483 | `2026-09-23-smoke-scenarios.md` |
| `## Incidental finding from the completion popup key passthrough fix — 2026-09-23` | 487–503 | `2026-09-23-completion-popup-race.md` |
| `## Test mock target audit — 2026-09-23` | 507–532 | `2026-09-23-test-mock-audit.md` |
| `## PR #13 review fixes — 2026-09-24` | 536–601 | `2026-09-24-pr13-review.md` |
| `## Full code review — 2026-09-24 (issues/appprotocol-refactoring branch)` | 605–984 | `2026-09-24-appprotocol-refactoring-review.md` |
| `## Re-review supplement (logs.py) — 2026-09-24` | 988–1010 | `2026-09-24-logs-review.md` |
| `## Re-review supplement — 2026-09-25` | 1014–1058 | `2026-09-25-recheck-supplement.md` |
| `## Python 3.12 upgrade migration review — 2026-09-26` | 1062–1123 | `2026-09-26-py312-upgrade.md` |
| `## readonly feature review (two rounds) — 2026-09-26` | 1127–1235 | `2026-09-26-readonly-feature.md` |
| `## Gitee PR #26 review (keybinding fix branch) — 2026-09-27` | 1237–1283 | `2026-09-27-pr26-keybinding.md` |

**Renamed original standalone files:**

| Original file (`.trae/issues/`) | New file (`.trae/reviews/`) |
|---|---|
| `review_20260926.md` | `2026-09-26-full-project-review.md` |
| `review_20260927.md` | `2026-09-27-tcss-split.md` |
| `review_keybinding_20260927.md` | `2026-09-27-keybinding-branch-review.md` |
| `review_ui_refine_20260927.md` | `2026-09-27-ui-refine.md` |

---

## IV. Appendix B: Remaining Issues (Awaiting Main Agent Decision)

1. **`legacy-issues.md` has no date**: the original `## Historical Issues` chapter recorded no date (two early UX issues,

   predating the first full review on 2026-09-16), so it was not named with a `YYYY-MM-DD-` prefix.

   **(2026-09-29 decision: keep the status quo** — the filename stays `legacy-issues.md` without a date prefix**)**.

2. ~~There are still 3 references in the repo pointing to the old path `.trae/issues/review.md`~~

   **(Fixed on 2026-09-29**: all three now point to `.trae/reviews/2026-09-24-pr13-review.md`,

   modified with `tools/changelog/zh_overrides.json` as the source and all four changelog targets regenerated;

   `python -m tools.changelog check` passes; meanwhile, following the d66ace9 convention, Chinese summaries were backfilled for

   the 8 commits newly appearing after the merge, reducing missing translations from 112 → 104, the remainder being pre-v0.2.6 backlog**)**:

   - `CHANGELOG.zh.md` (regenerated)

   - `yate/resources/changelog.zh.md` (regenerated)

   - `tools/changelog/zh_overrides.json` (source)

3. **Same-day identically-titled chapters**: in the original `review.md`, "Logging/devtools bridge review (fix/logging-tracing-wt) — 2026-09-27"

   appeared twice with completely identical titles (the former being a branch review, the latter a PR #28 AI review). When splitting, they were distinguished by content into

   two files, `-devtools-bridge` and `-pr28-devtools-bridge`, and were not merged.
