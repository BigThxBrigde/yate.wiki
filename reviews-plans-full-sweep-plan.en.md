# reviews-plans-full-sweep-plan (Full sweep of reviews + plans and remediation of unclosed items)

> **Implementation status**: ✅ Implemented — 2026-10-05 full reconciliation: documentation descriptions are consistent with code artifacts.

> Audit scope: 28 documents under `.trae/reviews/` (index `README.md` §一 + `legacy-issues.md`) and

> all plan documents under `.trae/documents/` (including each sub-plan directory overview). Reconciliation baseline: 2026-10-01 worktree code.

> Prior remediation round: `reviews-open-issues-fixes-plan.md` (F1–F8 closed, 16 commits on this branch).

## I. Goals and Non-Goals

**Goals**

1. Fully audit all unclosed items across reviews + plans, providing verification evidence and disposition for each.

2. Fix two categories of genuine leftovers: end-of-line token boundary drift flicker (F1), `api.sprites` extension registration (F2).

3. Backfill all stale document status headers and index lines (F3) so that reviews/plans contains no "status inconsistent with reality" entries.

4. Maintain existing ⏸/📌 decisions (evidence-backed, no silent reversal).

**Non-Goals**

- DAP support (`dap-support-plan.md` Phase 1 never started, subsystem-level feature roadmap, not a defect, scheduled separately).

- PB5 three-terminal manual retest (conhost / VS Code require physical machines, non-code item), Gitee Go 3.12 pipeline trigger (infrastructure item).

- 3 trade-off items in `legacy-issues.md` dated 2026-10-01 (trigger conditions not yet met) and the `Leaf→Window` rename (separate round).

- highlight plan Step 4 tree-sitter incremental parse (optional performance optimization, not a defect; row-level replacement has already eliminated the flicker).

- Reversal of ⏸/📌/👀 items in README §一 that were verified to be maintained (see §II.3).

## II. Audit Summary Table (per-item verification evidence)

### 2.1 Fix category (done this round)

| # | Source | Problem | Verification evidence (2026-10-01) | Disposition |

|---|---|---|---|---|

| F1 | `highlight-comment-flicker-plan.md:3` (❌ not implemented) + `typing-flicker-debounce-plan.md:11-13` | End-of-line boundary drift flicker across **all token types** in all languages: trailing characters within the debounce window render in the default foreground color (comments/keywords/strings/numbers/decorators all affected) | Repo-wide 0 matches for `_hl_line_snapshot` / `_hl_ml_states` / `tokenize_line` / `_highlight_incremental`; preceding debounce already landed (`editor_view/editor.py:115` `_HIGHLIGHT_DEBOUNCE_S=0.08`, `:321` `_tokens_for` only does full-buffer stale reuse) | W1 |

| F2 | `fancy-sym-plan.md:545-547` §九.1 "to be implemented" + `screensaver-extension-api-plan.md` (plan already landed `1bd6975`) | `api.sprites` extension registration not implemented: code has no `register_character` / SpriteBridge (0 matches in `services/extensions.py`) | Built-in roster `editor_sprites/characters.py` has only import-time registration; extension bridge precedents like `LspExtensionBridge` are present | W2 |

| F3 | Stale status batch in reviews/plans documents (details in §IV W3) | Index/status headers inconsistent with actual execution status: README §一 #1/#6 (Phase B already landed yet still says "to be started"), P2 master plan G1/G3, theme-layer SP0–SP3 status headers ⏳, `steps-plan-g.md:3`, `plan-f.md:3`, `ui-refine-plan.md:6` | See §IV W3 item by item | W3 |

### 2.2 Feature roadmap (not a defect, not included in this round)

| Item | Source | Reason for maintaining |

|---|---|---|

| DAP support | `dap-support-plan.md:3` (❌ not implemented) | Subsystem-level new feature (Phase 1 not started); no review classified it as a defect; `diag-command-plan.md:8` was designed with "no dap section" |

### 2.3 Maintain original disposition (verification basis still holds, no code change)

| Item | Marker | Evidence |

|---|---|---|

| kitty `ctrl+digit` (README #1/#6) | ✅ Already covered by Phase B | `keybinding-fix-wt-plans/overview.md:32` "Phase B main body complete (PB1–PB6)"; `keyproto/driver_windows.py:276` enables win32-input-mode; PB6 probe empirically verified `ctrl+1 → [49;2;0;1;40;1_`; application-layer pilot assertion present (`tests/test_dispatch_guards.py:35-49`); PB4 rewrote bilingual manual terminal-compatibility section. Only conhost/VS Code physical layer unreachable (PB4 doc already noted), deferred to PB5 manual matrix |

| Windows `os.replace` (README #2) | ⏸ | `document.py` implementation unchanged, error-path safety trade-off unchanged (verified last round) |

| Gitee Go 3.12 mirror (README #4) | 👀 | Infrastructure observation item |

| Input-thread broad except residue (README #7) | 👀 | Tension with stock fork baseline remains, pending alignment with upstream |

| explorer full refresh on theme switch (README #8) | ⏸ | `explorer.py` `_apply_theme` frequency acceptable (verified last round) |

| scrollbars replicate upstream (README #9) | 📌 | `tests/test_scrollbars.py` present |

| PB5 three-terminal manual retest (README #10) | 🔧 | Manual item; PB5 row in `steps-plan-g.md` execution status table ⏳ |

| Pairing scan without upper bound (README #11) | ⏸ | Bound to approved deviation #8 |

| Handler factory inner class (README #14) | ⏸ | textual lazy-loading constraint (verified last round) |

| legacy 3 trade-off items | ⏸ | `legacy-issues.md:10-23`, trigger conditions not yet met |

| `Leaf→Window` rename | ⏸ | `app-layering-refactoring-pane-model-to-session-plan-g.md:248` separate round |

## III. Alternative Options and Reasons for Rejection

| Decision point | Selected | Rejected |

|---|---|---|

| F1 implementation scope | Only do Step 1/2/3/5 (row-level regex replacement + snapshot + multiline propagation + tests) | Step 4 ts incremental parse: optional performance optimization (0.6ms vs 3.4ms worker completion time), does not eliminate extra flicker, introduces Parser/Tree lifecycle management risk → registered and maintained |

| F1 snapshot rebuild location | Follow original plan: rebuild within `_tokens_for` version-stale branch, extract standalone method `_rebuild_tokens_on_edit` | Do it in the worker: cross-thread mutation of UI state, violates the existing debounce single-writer model |

| F2 whether to include in this round | Include (plan doc ready, change surface bounded, source is a review-registered to-be-implemented item) | Schedule separately: user instruction was "fix everything", so closable items should not be left as TODO |

| Document backfill approach | Backfill truthfully per actual execution status + note the date | Only fix README index without touching each doc: the status source remains wrong, repeating the same mistake next audit |

## IV. Step-by-step Implementation Plan

Branch: `fix/reviews-open-issues-fixes` (existing worktree, continuing on top of 16 commits). Interpreter: `.venv\Scripts\python.exe` inside the worktree.

```mermaid

flowchart LR

    subgraph W1["W1 缺陷修复（代码）"]

        F1a["regex_backend 公开 tokenize_line<br/>+ engine tokenize_line_sync"]

        F1b["editor.py 行快照<br/>+ 变化行替换 + multiline 传播"]

        F1c["回归用例 ×6<br/>（多 token 类型/语言）"]

    end

    subgraph W2["W2 特性补全（代码）"]

        F2a["characters.py 公开注册 API"]

        F2b["extensions.py SpriteBridge"]

        F2c["双语 extensions 文档 + 测试"]

    end

    subgraph W3["W3 文档回填（doc-only）"]

        F3a["reviews README #1/#6 + P2 G1/G3"]

        F3b["theme-layer SP ×4 + steps-plan-g<br/>+ plan-f + ui-refine 状态头"]

    end

    W1 --> G["全量门禁<br/>pyright + pytest + arch + coverage"]

    W2 --> G

    W3 --> D["回填本方案 §六实施记录"]

    G --> D

```

W1 and W2 have zero file overlap and can run in parallel; W3 is doc-only and can run in parallel.

### W1 — F1 row-level synchronous precise coloring (spec source: `highlight-comment-flicker-plan.md` §Implementation Steps)

- **Exclusive files**: `yate/editor_syntax/regex_backend.py`, `yate/editor_syntax/engine.py`, `yate/editor_view/editor.py`, `tests/test_app_textual.py`.

- **Step 1** `regex_backend.py`: add public `tokenize_line(line, filetype, state=0) -> tuple[list[Token], int]` (when `lang_for` is None return `([], state)`; pattern cache already has `@lru_cache` `_code_line_pattern:427`, reuse directly). Do not add `Optional`/bare `except` (original plan sample code rewritten per current conventions: `X | None`, exception catching must be a specific type or with a stated reason).

- **Step 2** `engine.py`: add `tokenize_line_sync(line, filetype, multiline_state=0)` forwarding to regex backend.

- **Step 3** `editor.py` (core, anchors: `:151-161` `_hl_*` state, `:321-349` `_tokens_for`, `:364-368` state snapshot passing):

  - Add `_hl_line_snapshot: tuple[str, ...] | None`, `_hl_ml_states: tuple[int, ...] | None`;

  - Extract `_rebuild_tokens_on_edit(row)` in the version-stale branch: per-row snapshot diff → unchanged rows reuse old tokens, changed rows run regex synchronous tokenize until multiline state resets to zero; drastic line-count changes (>5 lines added/removed) degrade to the current stale reuse; rebuild result is written back to `_hl_tokens` and both snapshots;

  - The worker completion callback (`_highlight_later`) saves the row snapshot + multiline state sequence; doc/filetype switch clears them.

- **Step 5** Tests (`test_app_textual.py`, beside the existing highlight test region `:353-:504`): keyword/string/number/decorator end-of-line edit boundary instantaneous update ×4, C block comment end-of-line ×1, cursor move hitting snapshot reuse ×1.

- **Acceptance**: `.venv\Scripts\python.exe -m pytest tests/test_app_textual.py -q` all green; `python -m pyright yate/ tests/` 0 diagnostics; textual-pilot-smoke spot-check .py end-of-line edits show no decolorization frames.

### W2 — F2 `api.sprites` extension registration (spec source: `screensaver-extension-api-plan.md`, whose file list is authoritative)

- **Exclusive files**: `yate/editor_sprites/characters.py` (expose `register_character` / `unregister_character`, extract `_validate_one`), `yate/services/extensions.py` (`SpritesExtensionBridge`: `register` / `unregister` / `names`, exceptions propagate through and are caught by the loader into extension error messages), `yate/docs/extensions.en.md` + `yate/docs/extensions.zh.md` (bilingual synchronized new section: frame format/constraints/examples/teardown cleanup), `tests/test_editor_sprites.py` (registration/duplicate-name rejection/validation-failure/unregister cases), `.trae/documents/fancy-sym-plan.md` §九.1 status backfill.

- **Acceptance**: `python -m pytest tests/test_editor_sprites.py -q` all green; pyright 0 diagnostics; bilingual docs updated simultaneously (hard constraint).

### W3 — F3 document status backfill (doc-only, each item noted "2026-10-01 backfill")

| File | Backfill content | Evidence |

|---|---|---|

| `.trae/reviews/README.md` §一 | Line #1 → ✅ fixed (Phase B win32-input-mode covers WT, legacy terminal limitations already noted in PB4 doc); line #6 → Phase B main body complete, only PB5 manual matrix remains (merged into #10) | This plan §II.3 |

| `code-review-fix-plans/code-review-fix-p2-plans/overview.md:76` | G1 line → superseded by keybinding-fix-wt (ctrl+/ fix + ctrl+1 Phase B landed) | `wt-keybinding-fix-plan.md:179` |

| Same as above `:78` | G3 line → ✅ N30 landed by theme-layer-refactor (config.py callback injection) | `theme-layer-refactor-plans/overview.md:3`; `config.py:241-242` |

| `theme-layer-refactor-plans/` SP0–SP3 four files `:3` | Status header ⏳ to be implemented → ✅ (implemented and backfilled on 2026-09-26) | Same overview:3 + 245-248 status table |

| `keybinding-fix-wt-plans/keybinding-fix-wt-steps-plan-g.md:3` | Status header "Phase A in progress / Phase B to be started" → "Phase A ✅ / Phase B main body ✅, only PB5 physical-machine matrix ⏳ remains" | overview:32-40 |

| `keybinding-fix-wt-plans/keybinding-fix-wt-key-reachability-plan-f.md:3` | Add terminal-state note: Phase A/B completed (root-cause hypothesis falsified and actual execution see steps-plan-g) | overview:30-33 |

| `ui-refine-plan.md:6` | Status "to be implemented" → ✅ implemented (branch delivered 2026-09-27, review record `2026-09-27-ui-refine.md`) | Review record §Conclusion |

- **Acceptance**: manual per-file check that links are reachable (relative paths), no code gate.

### W4 — Wrap-up

1. Full gate: `.venv\Scripts\python.exe -m pyright yate/ tests/ tools/` 0 diagnostics → `python -m pytest tests/ -q` all green → `python -m pytest tests/test_architecture.py -q` 22 cases → coverage ≥ 75% → textual-pilot-smoke smoke;

2. Backfill this plan's §VI implementation record (actual results and deviations);

3. Stepwise commits (English conventional, PowerShell multiple `-m`, commit only no push): W1 `fix(syntax): eliminate end-of-line token flicker via row-level regex retokenization`; W2 `feat(extensions): expose api.sprites for custom screensaver characters`; W3 `docs(reviews): backfill executed statuses across review and plan documents`.

## V. Risks and Rollback

| Risk | Mitigation / Rollback |

|---|---|

| `_tokens_for` rebuild logic regression (miscoloring/performance regression) | Standalone method + 6 new cases + existing highlight cases (`test_app_textual.py:353/391/504/4642`) full regression; drastic line changes take the old path as fallback; on problems revert a single commit |

| multiline state rebuild slow on very large files | Limit from the first changed row forward until state resets to zero (original plan measured 2.2μs/row); >5 lines added/removed degrades to stale reuse |

| sprites registration breaks existing roster/whitelist timing | Duplicate names always rejected (per `_validate` rules); startup whitelist warning downgraded to known noise (plan already stated); only add API, do not change existing import-time registration path |

| pyright strict new-code typing not up to standard | Do not introduce `Any` / `type: ignore`; use concrete tuple types for snapshots/states; do not merge if not meeting the bar |

| Document backfill inconsistent with facts | Attach evidence link to each item, double-check before backfilling |

## VI. Implementation Record (backfilled 2026-10-01)

- [x] W1 F1 row-level precise coloring: **landed** (commit `fa71064`).

  `EditorView` adds `_hl_line_snapshot` / `_hl_ml_states` dual snapshots (single-writer discipline, written together with each `_hl_tokens` assignment) and `_rebuild_tokens_on_edit`: per-row diff of snapshots, reuse unchanged rows, synchronously re-tokenize from the first changed row until the multiline state re-matches the recorded state; line add/remove >5 degrades to stale reuse as fallback, anomalous rows downgraded via `log.debug`.

  `regex_backend.tokenize_line` / `engine.tokenize_line_sync` provide row-level entry points; worker-side `_tokenize_with_states` threads the multiline state during tokenization.

  `test_app_textual.py` adds 6 cases (keyword/string/number/decorator/C block comment/snapshot reuse); existing `test_edit_keeps_colors_instead_of_flashing` assertion updated to `syn_function` (after resync `xdef` is no longer a keyword).

  **Deviation record**: the safe-reuse stop point changed from the original plan sample's "state == 0" to "threaded state == recorded state and past the last changed row" — the original condition would wrongly reuse subsequent rows when a multiline construct closes early (e.g., a C block comment ending prematurely).

- [x] W2 F2 api.sprites: **landed** (commit `2ac19ed`).

  `characters.py` adds `_EXTENSION_NAMES` / `register_character` (duplicate name → ValueError) / `unregister_character` (built-in names rejected for deletion, unknown name → KeyError);

  `services/extensions.py` adds `SpriteExtensionBridge` (register/unregister/names, frames normalized `Sequence[Sequence[str]]`→tuple) and `ExtensionAPI.sprites` property; bilingual manual synchronously adds §4.9 screensaver sprites section;

  `test_editor_sprites.py` adds 16 cases (12 registration + 4 bridge).

  **Deviation record**: the frame type was first implemented as a single-frame tuple; after pyright reported 15 diagnostics it was changed to `Sequence[Frame]` + bridge-side normalization (self-reported by subagent, independently re-run by main agent, 41 passed reviewed).

- [x] W3 F3 document backfill: **completed** (8 places, landed with the commit containing this file).

  `reviews/README.md` quick-view #1/#6 lines and §二 2026-09-16 / IKH1RA lines → ✅ backfill notes added; `code-review-fix-plans/code-review-fix-p2-plans/overview.md` G1/G3 lines backfill terminal state and relative links; theme-layer SP0-SP3 four sub-plans status headers ⏳→✅; `keybinding-fix-wt-steps-plan-g.md` status header (Phase A ✅ / Phase B main body ✅, only PB5 physical-machine matrix ⏳ remains) and `keybinding-fix-wt-key-reachability-plan-f.md` terminal-state note added; `ui-refine-plan.md` status header →✅.

- [x] W4 gate numbers (measured 2026-10-01): pyright `0 errors, 0 warnings, 0 informations`; pytest full run **1523 passed / 7 skipped** (exit 0); architecture guard **22 passed**; coverage **90.87%** (≥ 75% threshold met); textual-pilot-smoke **PASS** — .py end-of-line edits (`x = 42`→`x = 423`, appending `ok` to a comment line) show new characters already carrying token color in SVG frames within the debounce window (number `#fab387` / comment `#6c7086`, consistent with baseline token colors, no default-foreground decolorization frames; temporary scripts and screenshots cleaned up); `tools.smoke_test run` **89/89 scenarios, 932/932 checks, exit 0**.
