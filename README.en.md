# yate Code Review (Review Master Index)

> This directory was originally named `.trae/issues/` and has been consolidated into `.trae/reviews/`.
> The original 111 KB monolithic file `review.md` has been split chapter by chapter into separate
> files under the principle of "**one review round = one timestamped document**",
> with content **migrated verbatim** (including evidence and disposition records for fixed items;
> no review content was deleted).
> The directory depth is unchanged, and all relative links inside the files pointing to `yate/**`,
> `tests/**`, `tools/**`, `.trae/documents/**`, and `.trae/rules/**` remain valid — each has been verified one by one.

**Naming convention**: `YYYY-MM-DD-<topic>.md` (topic in lowercase English with hyphens). Historical
entries with no ascertainable date are placed separately in `legacy-issues.md` (see "Legacy Issues" at the end).

---

## 1. Quick View: Items Still Open / Not Yet Passed

The following 11 items are entries that **remain open** across review rounds (⏸ = deferred / won't fix / suspended,
🔧 = to fix, 👀 = to observe), sorted by the date of the round they belong to. All other rounds have
**passed with everything fixed**.

| # | Date | Open Item | Marker | Source |
|---|---|---|---|---|
| 1 | 2026-09-16 | `ctrl+digit` bindings use the kitty protocol, unsupported by most terminals | ⏸ Deferred (P2 decision gate G1; to be handled together with `FOCUS_EDITOR_KEY` after the WT keybinding refactor) | [2026-09-16-full-review.md](2026-09-16-full-review.md) |
| 2 | 2026-09-24 | Windows `os.replace` compatibility narrowed for externally locked handles | ⏸ Explicitly won't fix (established trade-off: safe error path, no data loss, Windows-only) | [2026-09-24-appprotocol-refactoring-review.md](2026-09-24-appprotocol-refactoring-review.md) |
| 3 | 2026-09-25 | `HighlightProbe.doc` should use the precise type `Document` | 🔧 Unfixed (valid, Low/maintainability) | [2026-09-25-recheck-supplement.md](2026-09-25-recheck-supplement.md) |
| 4 | 2026-09-26 | Gitee Go 3.12 pipeline has never actually run; mirror availability unverified | 👀 To observe (not a code defect; confirm on next pipeline trigger) | [2026-09-26-py312-upgrade.md](2026-09-26-py312-upgrade.md) |
| 5 | 2026-09-26 | 6 suggestion-level issues from the full-project review (ConPTY handle race / silent exceptions in completion worker / zero logging on highlight fallback / half-registered extension setup / `editor.py` assembly overload / weak failure-path assertions) | 🔧 Awaiting scheduling (P1×3, P2×2, P3×1) | [2026-09-26-full-project-review.md](2026-09-26-full-project-review.md) |
| 6 | 2026-09-26 | Physical-layer key loss for `ctrl+1` under WT (conhost does not emit C0 codes, WT lacks kitty CSI-u) | 🔧 Partially to fix (`ctrl+p`/`ctrl+/` fixed; `ctrl+1` requires a self-built input channel in Phase B, pending start) | [2026-09-26-wt-keybinding-ikh1ra.md](2026-09-26-wt-keybinding-ikh1ra.md) |
| 7 | 2026-09-27 | Residual suggestions on the broad `except Exception` in the input thread (`exc_info` / reset-driven / UI notification) | 👀 Registered for evaluation (in tension with "replicating the stock baseline"; needs alignment with the upstream fix) | [2026-09-27-pr26-keybinding.md](2026-09-27-pr26-keybinding.md) |
| 8 | 2026-09-27 | `explorer._apply_theme` performs a full `refresh_tree()` on every theme switch | ⏸ Suspended (current frequency acceptable; split recoloring from rebuild if lag appears) | [2026-09-27-ui-refine.md](2026-09-27-ui-refine.md) |
| 9 | 2026-09-27 | `scrollbars.py::render_bar` replicates the upstream 1/8 granularity algorithm | 📌 Record kept (Textual upgrades require regression on `tests/test_scrollbars.py`) | [2026-09-27-ui-refine.md](2026-09-27-ui-refine.md) |
| 10 | 2026-09-27 | PB5 three-terminal matrix: conhost / VS Code pending manual retesting (WT already covered by the real-machine harness) | 🔧 Outstanding manual item | [2026-09-27-keybinding-branch-review.md](2026-09-27-keybinding-branch-review.md) |
| 11 | 2026-09-29 | Pair/tag scanning has no search radius cap (AI suggested an `max_lines` fallback) | ⏸ Explicitly won't fix (conflicts with the semantics of approved deviation record #8 "unbounded scan"; truncation would cause deeply nested pairs to silently mismatch) | [2026-09-29-pr35-vim-keymap.md](2026-09-29-pr35-vim-keymap.md) |

---

## 2. Review Round Summary Table

Conclusions are taken from each document's own records (four-dimension table, ⛔/✅ conclusion lines,
item checkbox status); "current disposition status" is annotated as-is. This effort only reorganized
documents; no code changes were made to any unfixed item.

| Date | Review Scope / Target | Conclusion (pass or not) | Blockers / Improvements Count | Current Disposition Status | Document |
|---|---|---|---|---|---|
| (early, no date) | Historical issue registry: input flicker, stuck on nonexistent filename | Passed | 0 blockers / 2 items | ✅ All fixed | [legacy-issues.md](legacy-issues.md) |
| 2026-09-16 | **Full code review (first full pass, entire `yate/` repo)** | ❌ Not passed (10 Critical items must be fixed) | 10 Critical / 29 Suggestion / 15 Nice-to-have | 🟡 Partially to fix: 53/54 fixed, 1 item ⏸ deferred (kitty `ctrl+digit`) | [2026-09-16-full-review.md](2026-09-16-full-review.md) |
| 2026-09-23 | Full code review (second round: atomic write / undo cap / `modified` O(n) / desired column / extension auto-load / silent except / symlink loop) | ✅ Passed | 0 blockers / 7 items | ✅ All fixed (`05106d5` / `5190225` / `b0d154d` / `a89a720`) | [2026-09-23-full-review.md](2026-09-23-full-review.md) |
| 2026-09-23 | Archiving of invalidated items (recheck baseline: code as of 2026-09-23) | ➖ N/A (invalidated, archive only) | 0 / 0 (3 table rows) | ⬜ Invalidated: Python 3.9 compatibility, Chinese docstrings, unused imports | [2026-09-23-invalidated-items.md](2026-09-23-invalidated-items.md) |
| 2026-09-23 | Smoke test scenario gap investigation (`run --coverage` gap, `0984361`) | ✅ Passed | 0 blockers / 2 items | ✅ All fixed (P2 decision gate G2 + Wave 2 SP6, including smoke `terminal_focus_editor`) | [2026-09-23-smoke-scenarios.md](2026-09-23-smoke-scenarios.md) |
| 2026-09-23 | Incidental finding from the completion popup key passthrough fix (in-flight worker reopens the popup after Esc) | ✅ Passed | 0 blockers / 1 item | ✅ All fixed (three-state flag + 3 guards) | [2026-09-23-completion-popup-race.md](2026-09-23-completion-popup-race.md) |
| 2026-09-23 | Test mock target audit (22 sites / 15 distinct targets, after layered refactor) | ✅ Passed (no changes needed) | 0 blockers / 0 defects | ✅ Conclusion: no silent invalidation; `tests/` unchanged | [2026-09-23-test-mock-audit.md](2026-09-23-test-mock-audit.md) |
| 2026-09-24 | **PR #13 review fixes** (Gitee AI review, triggered twice) | ❌ Initial review not passed → ✅ Passed on re-review | 2 blockers / 4 improvements (+1 incidental finding) | ✅ All fixed (9/9), gates verified all green | [2026-09-24-pr13-review.md](2026-09-24-pr13-review.md) |
| 2026-09-24 | **Full code review** (branch `issues/appprotocol-refactoring`, 54 commits / 132 files / +16655−4469) | ❌ Not passed (4 reproducible Major regressions M1–M4 + 2 pre-existing functional defects) | 0 Critical / 4 Major / 27 Minor / 12 Suggestion | 🟡 Partially to fix: 42/43 fixed, 1 item ⏸ explicitly won't fix (Windows `os.replace`) | [2026-09-24-appprotocol-refactoring-review.md](2026-09-24-appprotocol-refactoring-review.md) |
| 2026-09-24 | Recheck supplement on `yate/logs.py` (2 items from external review tool) | ✅ Passed (both Low) | 0 blockers / 2 items | ✅ All fixed (`warn()` silently dropped when stderr is None; crash/trace filenames include pid) | [2026-09-24-logs-review.md](2026-09-24-logs-review.md) |
| 2026-09-25 | Recheck supplement (2 items from external review tool, `issues/nice-to-have-enh`) | 🟡 Partially passed (1 false positive + 1 valid) | 0 blockers / 2 items | 🟡 Partially to fix: EOL write-back = ⛔ false positive, archived; `HighlightProbe.doc` precise type 🔧 unfixed | [2026-09-25-recheck-supplement.md](2026-09-25-recheck-supplement.md) |
| 2026-09-26 | Python 3.12 upgrade migration review (branch `py-upgrade-3.12`, 4 commits) | ✅ Passed (no critical / major) | 0 blockers / 2 minor | 🟡 Partially to fix: 1 fixed (`harness.py` import flattening); Gitee Go 3.12 mirror 👀 to observe | [2026-09-26-py312-upgrade.md](2026-09-26-py312-upgrade.md) |
| 2026-09-26 | readonly feature review (two rounds: local self-check + Gitee PR #24) | ⛔ PR initial review not passed → ✅ Passed after fixes | 1 blocker / 13 improvements (6 self-check + 8 PR, 1 deduplicated) | ✅ All fixed (`8b6b1b4` / `d960a08` / `1f82fae` / `dd47be0`) | [2026-09-26-readonly-feature.md](2026-09-26-readonly-feature.md) |
| 2026-09-26 | **Full-project review report** (master `faa6d75`, 5 read-only subagents + main-agent recheck) | ✅ Passed (overall 8.5/10, no fatal / critical) | 0 blockers / 6 suggestion-level | 🟡 Partially to fix: P1×3 / P2×2 / P3×1 awaiting scheduled remediation | [2026-09-26-full-project-review.md](2026-09-26-full-project-review.md) |
| 2026-09-26 | Windows Terminal keybinding failure (Gitee Issue IKH1RA) | 🟡 Partially passed | 0 blockers / 1 item (with 3 sub-root-causes) | 🟡 Partially to fix: `ctrl+p` / `ctrl+/` fixed; `ctrl+1` requires Phase B, 🔧 pending start | [2026-09-26-wt-keybinding-ikh1ra.md](2026-09-26-wt-keybinding-ikh1ra.md) |
| 2026-09-27 | Logging/devtools bridge review (branch `fix/logging-tracing-wt`, 3 commits, cross-checked by 2 verification subagents) | ✅ Passed (no fatal / critical, all suggestion-level) | 0 blockers / 4 items | ✅ All fixed (`44972c9` / `5d3399d` / `e754b27` / `905385f`) | [2026-09-27-devtools-bridge.md](2026-09-27-devtools-bridge.md) |
| 2026-09-27 | Logging/devtools bridge review (**PR #28** Gitee AI review) | ⚠️ No blockers, mergeable after optimization | 0 blockers / 3 improvements | ✅ All fixed (`c13f407`, all 3 suggestions adopted) | [2026-09-27-pr28-devtools-bridge.md](2026-09-27-pr28-devtools-bridge.md) |
| 2026-09-27 | Branch review of `issues/keybinding-fix-wt` (keyproto + layered trace logging) | ✅ Passed (overall 9/10, branch mergeable quality) | 0 blockers / 2 items (1 major + 1 suggestion) | ✅ All fixed (`b21ff37`); outstanding PB5 three-terminal matrix 🔧 manual retest | [2026-09-27-keybinding-branch-review.md](2026-09-27-keybinding-branch-review.md) |
| 2026-09-27 | **Gitee PR #26** review (keybinding fix branch, AI teammate review) | ⚠️ No blockers, mergeable after optimization | 0 blockers / 3 improvements | 🟡 Partially to fix: 3 items addressed, 1 residual suggestion 👀 registered for evaluation | [2026-09-27-pr26-keybinding.md](2026-09-27-pr26-keybinding.md) |
| 2026-09-27 | tcss split implementation review (branch `enh/tcss-enh`, Issue IKINFT) | ✅ Passed (overall 93/100) | 0 blockers / 3 suggestions | ✅ All fixed (all fixed on the spot in `7e51d6b`) | [2026-09-27-tcss-split.md](2026-09-27-tcss-split.md) |
| 2026-09-27 | UI refine review (branch `enh/ui-refine`, Issue IKINF3) + **PR #29** AI review | ❌ PR #29 not passed functionally (1 blocker) → ✅ Fixed | 1 blocker / 3 improvements (PR #29) + 2 architectural tensions | 🟡 Partially to fix: blocker and improvements fixed + T1/T2 remediated; 1 performance item ⏸ suspended, 1 item 📌 record kept | [2026-09-27-ui-refine.md](2026-09-27-ui-refine.md) |
| 2026-09-29 | **Gitee PR #35** review (vim keymap fidelity branch, AI teammate review) | ⛔ 1 blocker (operator exclusive endpoint not clamped) → ✅ Passed after fix | 1 blocker / 3 improvements | ✅ Blocker and 2 improvements fixed (`c7c7f69`); 1 item ⏸ explicitly won't fix (see Quick View #11) | [2026-09-29-pr35-vim-keymap.md](2026-09-29-pr35-vim-keymap.md) |

**Status legend**: ✅ All fixed ｜ 🟡 Partially to fix ｜ ⬜ Invalidated ｜ ➖ N/A

---

## 3. Appendix A: Original `review.md` Section → New File Mapping Table

| Original `review.md` section (top-level `##`) | Original line range | New file |
|---|---|---|
| `# yate Code Review` (file title) | 1 | This file (index title) |
| `## 历史问题` (Historical Issues) | 3–6 | `legacy-issues.md` |
| `## 日志/devtools 桥接评审（fix/logging-tracing-wt）— 2026-09-27` (first occurrence, branch review) | 8–57 | `2026-09-27-devtools-bridge.md` |
| `## 日志/devtools 桥接评审（fix/logging-tracing-wt）— 2026-09-27` (second occurrence, PR #28 AI review) | 61–97 | `2026-09-27-pr28-devtools-bridge.md` |
| `## Windows Terminal 键位失效（IKH1RA）— 2026-09-26` | 101–123 | `2026-09-26-wt-keybinding-ikh1ra.md` |
| `## 全量代码审查 — 2026-09-16` (with Critical / Suggestion / Nice-to-have subsections) | 126–426 | `2026-09-16-full-review.md` |
| `## 全量代码审查 — 2026-09-23` | 428–448 | `2026-09-23-full-review.md` |
| `## 已失效条目` (Invalidated Items) | 451–461 | `2026-09-23-invalidated-items.md` |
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

**Renames of originally separate files:**

| Original file (`.trae/issues/`) | New file (`.trae/reviews/`) |
|---|---|
| `review_20260926.md` | `2026-09-26-full-project-review.md` |
| `review_20260927.md` | `2026-09-27-tcss-split.md` |
| `review_keybinding_20260927.md` | `2026-09-27-keybinding-branch-review.md` |
| `review_ui_refine_20260927.md` | `2026-09-27-ui-refine.md` |

---

## 4. Appendix B: Legacy Issues (Require Main-Agent Decisions)

1. **`legacy-issues.md` has no date**: the original `## 历史问题` (Historical Issues) section records
   no date at all (two early UX issues, predating the first full review on 2026-09-16), so it was
   not named with the `YYYY-MM-DD-` prefix.
   **(Decision of 2026-09-29: keep as is** — the filename stays `legacy-issues.md` without a date
   prefix**)**.
2. ~~The repo still contains 3 references to the old path `.trae/issues/review.md`~~
   **(Fixed on 2026-09-29**: all three now point to `.trae/reviews/2026-09-24-pr13-review.md`,
   with `tools/changelog/zh_overrides.json` as the source; all four changelog targets were
   regenerated and `python -m tools.changelog check` passed. Additionally, following the d66ace9
   convention, Chinese summaries were back-filled for 8 newly merged commits; missing translations
   went from 112 → 104, with the remainder all pre-v0.2.6 backlog**)**:
   - `CHANGELOG.zh.md` (regenerated)
   - `yate/resources/changelog.zh.md` (regenerated)
   - `tools/changelog/zh_overrides.json` (source)
3. **Same-day sections with identical titles**: in the original `review.md`, "日志/devtools 桥接评审
   （fix/logging-tracing-wt）— 2026-09-27" appears twice with exactly the same title (the former is
   a branch review, the latter the PR #28 AI review). When splitting, they were separated by content
   into two files, `-devtools-bridge` and `-pr28-devtools-bridge`, rather than merged.
