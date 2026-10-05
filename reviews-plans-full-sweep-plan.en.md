# reviews-plans-full-sweep-plan (Full audit of reviews + plans and remediation of unclosed items)

> **Implementation status**: ✅ Implemented — 2026-10-05 full reconciliation: documentation self-description is consistent with code artifacts.

> Audit scope: 28 documents under `.trae/reviews/` (index `README.md` §一 + `legacy-issues.md`) and

> all plan documents under `.trae/documents/` (including each sub-plan directory overview). Verification baseline: 2026-10-01 worktree code.

> Prior remediation round: `reviews-open-issues-fixes-plan.md` (F1–F8 closed, 16 commits on this branch).



## I. Goals and Non-Goals



**Goals**



1. Conduct a full audit of all unclosed items in reviews + plans, providing verification evidence and disposition for each item;

2. Fix two categories of genuine leftover defects: end-of-line token boundary drift/flicker (F1), and `api.sprites` extension registration (F2);

3. Backfill all expired document status headers and index lines (F3), so that reviews/plans contain no entries where "status does not match reality";

4. Maintain existing ⏸/📌 decisions (supported by evidence, no silent reversals).



**Non-Goals**



- DAP support (`dap-support-plan.md` Phase 1 never started, a subsystem-level feature on the roadmap, not a defect, to be scheduled separately);

- PB5 three-terminal manual retest (conhost / VS Code require physical machines, not a code item), and Gitee Go 3.12 pipeline trigger (an infrastructure item);

- 3 trade-off items in `legacy-issues.md` dated 2026-10-01 (trigger conditions not yet met) and the `Leaf→Window` rename (a separate round);

- highlight plan Step 4 tree-sitter incremental parse (optional performance optimization, not a defect; line-level replacement has already eliminated the flicker);

- Reversing the ✅/📌/👀 items in README §一 that have been verified as maintained (see §二.3).



## II. Audit Summary Table (per-item verification evidence)



### 2.1 Fix category (done this round)



| # | Source | Problem | Verification evidence (2026-10-01) | Disposition |
|---|---|---|---|---|
| F1 | `highlight-comment-flicker-plan.md:3` (❌ not implemented) + `typing-flicker-debounce-plan.md:11-13` | **All token types** across all languages suffer end-of-line boundary drift/flicker: within the debounce window, end-of-line characters display the default foreground color (comments/keywords/strings/numbers/decorators all affected) | 0 matches across the repo for `_hl_line_snapshot` / `_hl_ml_states` / `tokenize_line` / `_highlight_incremental`; pre-debounce already landed (`editor_view/editor.py:115` `_HIGHLIGHT_DEBOUNCE_S=0.08`, `:321` `_tokens_for` only has whole-block stale reuse) | W1 |
| F2 | `fancy-sym-plan.md:545-547` §九.1 "to be implemented" + `screensaver-extension-api-plan.md` (plan landed `1bd6975`) | `api.sprites` extension registration not implemented: code has no `register_character` / SpriteBridge (0 matches in `services/extensions.py`) | built-in roster `editor_sprites/characters.py` only has import-time registration; extension bridge precedent `LspExtensionBridge` etc. in place | W2 |
| F3 | reviews/plans document status-expiry batch (details in §四 W3) | index/status headers inconsistent with actual execution status: README §一 #1/#6 (Phase B already landed yet still says "to be started"), P2 master G1/G3, theme-layer SP0–SP3 status headers ⏳, `steps-plan-g.md:3`, `plan-f.md:3`, `ui-refine-plan.md:6` | see §四 W3 per-item | W3 |



### 2.2 Feature roadmap (not defects, not merged into this round)



| Item | Source | Reason to maintain |
|---|---|---|
| DAP support | `dap-support-plan.md:3` (❌ not implemented) | Subsystem-level new feature (Phase 1 not started); no review listed it as a defect; `diag-command-plan.md:8` already designed per "no dap section" |



### 2.3 Maintain original disposition (verification basis still holds, no code change)



| Item | Marker | Evidence |
|---|---|---|
| kitty `ctrl+digit` (README #1/#6) | ✅ covered by Phase B | `keybinding-fix-wt-plans/overview.md:32` "Phase B body complete (PB1–PB6)"; `keyproto/driver_windows.py:276` enables win32-input-mode; PB6 probe empirically shows `ctrl+1 → [49;2;0;1;40;1_`; application-layer pilot assertions in place (`tests/test_dispatch_guards.py:35-49`); PB4 already rewrote the bilingual manual terminal-compatibility section. Only conhost/VS Code physical layer remains unreachable (PB4 docs already annotated), folded into PB5 manual matrix |
| Windows `os.replace` (README #2) | ⏸ | `document.py` implementation unchanged, safe error-path trade-off unchanged (verified last round) |
| Gitee Go 3.12 image (README #4) | 👀 | Infrastructure observation item |
| Input-thread broad except residue (README #7) | 👀 | Tension with stock-fork baseline persists, pending upstream alignment |
| explorer theme-switch full refresh (README #8) | ⏸ | `explorer.py` `_apply_theme` frequency acceptable (verified last round) |
| scrollbars fork upstream (README #9) | 📌 | `tests/test_scrollbars.py` in place |
| PB5 three-terminal manual retest (README #10) | 🔧 | Manual item; `steps-plan-g.md` execution-status table PB5 row ⏳ |
| Pairing scan unbounded (README #11) | ⏸ | Bound to approved deviation #8 |
| Handler factory inner class (README #14) | ⏸ | textual lazy-loading constraint (verified last round) |
| legacy 3 trade-off items | ⏸ | `legacy-issues.md:10-23`, trigger conditions not yet met |
| `Leaf→Window` rename | ⏸ | `app-layering-refactoring-pane-model-to-session-plan-g.md:248` separate round |



## III. Alternatives and Rejection Rationale



| Decision point | Chosen | Rejected |
|---|---|---|
| F1 scope | Only do Step 1/2/3/5 (line-level regex replacement + snapshot + multiline propagation + tests) | Step 4 ts incremental parse: optional performance optimization (0.6ms vs 3.4ms worker completion time), does not eliminate extra flicker, introduces Parser/Tree lifecycle management risk → register as maintained |
| F1 snapshot rebuild location | Reuse original plan: rebuild inside `_tokens_for` when version lags, extract independent method `_rebuild_tokens_on_edit` | Inside the worker: mutating UI state across threads, violates the existing debounce single-writer model |
| F2 whether to include this round | Include (plan doc ready, change surface bounded, source is a review-registered to-be-implemented item) | Schedule separately: user instruction was "fix everything", closable items should not be left as todos |
| Doc backfill approach | Backfill truthfully per actual execution status + annotate date | Only change README index without touching each doc: status source still wrong, next audit repeats the mistake |



## IV. Step-by-Step Implementation Plan



Branch: `fix/reviews-open-issues-fixes` (existing worktree, continuing on top of 16 commits). Interpreter: `.venv\Scripts\python.exe` inside worktree.



```mermaid

flowchart LR

    subgraph W1["W1 Defect fix (code)"]

        F1a["regex_backend exposes tokenize_line<br/>+ engine tokenize_line_sync"]

        F1b["editor.py line snapshot<br/>+ changed-line replacement + multiline propagation"]

        F1c["regression cases ×6<br/>(multi token types/languages)"]

    end

    subgraph W2["W2 Feature completion (code)"]

        F2a["characters.py public registration API"]

        F2b["extensions.py SpriteBridge"]

        F2c["bilingual extensions docs + tests"]

    end

    subgraph W3["W3 Doc backfill (doc-only)"]

        F3a["reviews README #1/#6 + P2 G1/G3"]

        F3b["theme-layer SP ×4 + steps-plan-g<br/>+ plan-f + ui-refine status headers"]

    end

    W1 --> G["Full gate<br/>pyright + pytest + arch + coverage"]

    W2 --> G

    W3 --> D["Backfill this plan §六 implementation record"]

    G --> D

```



W1 and W2 have zero file overlap and can be parallelized; W3 doc-only can be parallelized.



### W1 — F1 line-level synchronous precise coloring (spec source: `highlight-comment-flicker-plan.md` §Implementation Steps)



- **Exclusive files**: `yate/editor_syntax/regex_backend.py`, `yate/editor_syntax/engine.py`, `yate/editor_view/editor.py`, `tests/test_app_textual.py`.

- **Step 1** `regex_backend.py`: add public `tokenize_line(line, filetype, state=0) -> tuple[list[Token], int]` (when `lang_for` is None return `([], state)`; pattern cache already has `@lru_cache` `_code_line_pattern:427`, reuse directly). Do not add `Optional`/bare `except` (original plan sample code rewritten per current spec: `X | None`, exception capture must be concrete type or include a reason).

- **Step 2** `engine.py`: add `tokenize_line_sync(line, filetype, multiline_state=0)` forwarding to regex backend.

- **Step 3** `editor.py` (core, anchors: `:151-161` `_hl_*` state, `:321-349` `_tokens_for`, `:364-368` state snapshot passing):

  - Add `_hl_line_snapshot: tuple[str, ...] | None`, `_hl_ml_states: tuple[int, ...] | None`;

  - Extract `_rebuild_tokens_on_edit(row)` from the version-lag branch: per-line snapshot comparison → unchanged lines reuse old tokens, changed lines run regex synchronous tokenize until multiline state resets to zero; on drastic line count change (>5 lines added/removed) degrade to current stale reuse; write rebuild result back to `_hl_tokens` and both snapshots;

  - worker completion callback (`_highlight_later`) saves line snapshot + multiline state sequence; clear on doc/filetype switch.

- **Step 5** tests (`test_app_textual.py`, next to existing highlight case area `:353-:504`): keyword/string/number/decorator end-of-line edit boundary immediate update ×4, C block comment end-of-line ×1, cursor move hits snapshot reuse ×1.

- **Acceptance**: `.venv\Scripts\python.exe -m pytest tests/test_app_textual.py -q` all green; `python -m pyright yate/ tests/` 0 diagnostics; textual-pilot-smoke spot check .py end-of-line edit shows no decolor frames.



### W2 — F2 `api.sprites` extension registration (spec source: `screensaver-extension-api-plan.md`, per its file list)



- **Exclusive files**: `yate/editor_sprites/characters.py` (expose `register_character` / `unregister_character`, extract `_validate_one`), `yate/services/extensions.py` (`SpritesExtensionBridge`: `register` / `unregister` / `names`, exceptions pass through and are caught by loader into extension error messages), `yate/docs/extensions.en.md` + `yate/docs/extensions.zh.md` (bilingual synchronized new section: frame format/constraints/examples/teardown cleanup), `tests/test_editor_sprites.py` (registration/duplicate-name rejection/validation failure/unregister cases), `.trae/documents/fancy-sym-plan.md` §九.1 status backfill.

- **Acceptance**: `python -m pytest tests/test_editor_sprites.py -q` all green; pyright 0 diagnostics; bilingual docs updated simultaneously (hard constraint).



### W3 — F3 document status backfill (doc-only, each annotated "2026-10-01 backfill")



| File | Backfill content | Evidence |
|---|---|---|
| `.trae/reviews/README.md` §一 | #1 line → ✅ Fixed (Phase B win32-input-mode covers WT, legacy terminal limits already annotated by PB4 docs); #6 line → Phase B body complete, only PB5 manual matrix remains (merged into #10) | This plan §二.3 |
| `code-review-fix-plans/code-review-fix-p2-plans/overview.md:76` | G1 line → superseded by keybinding-fix-wt (ctrl+/ fix + ctrl+1 Phase B landed) | `wt-keybinding-fix-plan.md:179` |
| same `:78` | G3 line → ✅ N30 already landed by theme-layer-refactor (config.py callback injection) | `theme-layer-refactor-plans/overview.md:3`; `config.py:241-242` |
| `theme-layer-refactor-plans/` SP0–SP3 four files `:3` | status header ⏳ to-be-implemented → ✅ (implemented and backfilled 2026-09-26) | same overview:3 + 245-248 status table |
| `keybinding-fix-wt-plans/keybinding-fix-wt-steps-plan-g.md:3` | status header "Phase A in progress / Phase B to be started" → "Phase A ✅ / Phase B body ✅, only PB5 physical-machine matrix ⏳" | overview:32-40 |
| `keybinding-fix-wt-plans/keybinding-fix-wt-key-reachability-plan-f.md:3` | add final-state note: Phase A/B complete (root-cause hypothesis falsified and actual execution see steps-plan-g) | overview:30-33 |
| `ui-refine-plan.md:6` | status "to be implemented" → ✅ implemented (2026-09-27 branch delivered, review record `2026-09-27-ui-refine.md`) | review record §Conclusion |



- **Acceptance**: per-file manual check that links are reachable (relative paths), no code gate.



### W4 — Wrap-up



1. Full gate: `.venv\Scripts\python.exe -m pyright yate/ tests/ tools/` 0 diagnostics → `python -m pytest tests/ -q` all green → `python -m pytest tests/test_architecture.py -q` 22 cases → coverage ≥ 75% → textual-pilot-smoke smoke test;

2. This plan §六 backfill implementation record (real results and deviations);

3. Stepwise commits (English conventional, PowerShell multiple `-m`, commit only no push): W1 `fix(syntax): eliminate end-of-line token flicker via row-level regex retokenization`; W2 `feat(extensions): expose api.sprites for custom screensaver characters`; W3 `docs(reviews): backfill executed statuses across review and plan documents`.



## V. Risks and Rollback



| Risk | Mitigation / Rollback |
|---|---|
| `_tokens_for` rebuild logic regression (wrong highlight colors / performance regression) | Independent method + 6 new cases + existing highlight cases (`test_app_textual.py:353/391/504/4642`) full regression; drastic line-count change takes old path as fallback; on problem revert single commit |
| multiline state rebuild slow on very large files | Limit from first changed line forward until state resets (original plan measured 2.2μs/line); >5 lines added/removed degrades to stale reuse |
| sprites registration breaks existing roster/whitelist ordering | Duplicate names always rejected (per `_validate` rules); startup whitelist warning downgraded to known noise (plan states explicitly); only new API added, no change to existing import-time registration path |
| pyright strict new code types not met | Do not introduce `Any` / `type: ignore`; snapshots/state use concrete tuple types; do not commit if not met |
| doc backfill inconsistent with facts | Each item includes evidence link, double-checked before backfill |



## VI. Implementation Record (2026-10-01 backfill)



- [x] W1 F1 line-level precise coloring: **landed** (commit `fa71064`).

  `EditorView` added `_hl_line_snapshot` / `_hl_ml_states` dual snapshots (single-writer discipline,

  written together with each `_hl_tokens` assignment) and `_rebuild_tokens_on_edit`: per-line diff

  of snapshots, reuse unchanged lines, synchronously re-tokenize from the first changed line until

  the multiline state re-converges with the recorded state; line count add/remove >5 degrades to

  stale reuse as fallback, anomalous lines downgraded via `log.debug`.

  `regex_backend.tokenize_line` / `engine.tokenize_line_sync` provide the line-level entry points;

  on the worker side `_tokenize_with_states` threads the multiline state during tokenization.

  `test_app_textual.py` added 6 cases (keyword/string/number/decorator/

  C block comment/snapshot reuse), and the existing `test_edit_keeps_colors_instead_of_flashing`

  assertion updated to `syn_function` (after resync `xdef` is no longer a keyword).

  **Deviation record**: the safe-reuse stop point changed from the original plan sample's "state == 0" to

  "threaded state == recorded state and past the last changed line" — the original condition would

  incorrectly reuse subsequent lines when a multiline construct closes early (e.g., C block comment ending early).

- [x] W2 F2 api.sprites: **landed** (commit `2ac19ed`).

  `characters.py` added `_EXTENSION_NAMES` / `register_character` (duplicate name →

  ValueError) / `unregister_character` (built-in name rejection, unknown name → KeyError);

  `services/extensions.py` added `SpriteExtensionBridge` (register/unregister/

  names, frames normalized `Sequence[Sequence[str]]`→tuple) and the

  `ExtensionAPI.sprites` property; bilingual manual synchronously added §4.9 screensaver sprites section;

  `test_editor_sprites.py` added 16 cases (12 registration + 4 bridge).

  **Deviation record**: the frame type was first implemented as a single-frame tuple, after pyright

  reported 15 diagnostics it was changed to `Sequence[Frame]` + bridge-side normalization

  (self-reported by subagent, main agent independently re-ran 41 passed for verification).

- [x] W3 F3 doc backfill: **complete** (8 places, landed with the commit containing this file).

  `reviews/README.md` quick-view #1/#6 lines and §二 2026-09-16 / IKH1RA lines →

  ✅ backfill annotations added; `code-review-fix-plans/code-review-fix-p2-plans/overview.md` G1/G3 lines

  backfilled final state and relative links; theme-layer SP0-SP3 four sub-plan status headers ⏳→✅;

  `keybinding-fix-wt-steps-plan-g.md` status header (Phase A ✅ / Phase B body ✅,

  only PB5 physical-machine matrix ⏳) and `keybinding-fix-wt-key-reachability-plan-f.md`

  final-state note added; `ui-refine-plan.md` status header →✅.

- [x] W4 gate numbers (2026-10-01 measured): pyright `0 errors, 0 warnings,

  0 informations`; pytest full run **1523 passed / 7 skipped** (exit 0);

  architecture guard **22 passed**; coverage **90.87%** (≥ 75% threshold met);

  textual-pilot-smoke smoke test **PASS** — .py end-of-line edit (`x = 42`→`x = 423`,

  comment line appended ` ok`) within the debounce window already carries token color on new

  characters in the SVG frame (number `#fab387` / comment `#6c7086`, consistent with baseline token

  colors, no default-foreground decolor frame; temp script and screenshots cleaned up);

  `tools.smoke_test run` **89/89 scenarios, 932/932 checks, exit 0**.
