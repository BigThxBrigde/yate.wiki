# reviews-plans-full-sweep-plan (Full audit of reviews + plans and remediation of unclosed items)


> Source: User instruction "Review all documents, reviews + all plans, and fix every issue."

> Audit scope: 28 documents under `.trae/reviews/` (index `README.md` §一 + `legacy-issues.md`) and

> all plan documents under `.trae/documents/` (including each sub-plan directory overview). Verification baseline: 2026-10-01 worktree code.

> Prior remediation round: `reviews-open-issues-fixes-plan.md` (F1–F8 closed, 16 commits on this branch).


## 一、Goals and Non-Goals


**Goals**


1. Fully audit all unclosed items across reviews + plans, providing verification evidence and disposition for each.

2. Fix two real lingering defects: end-of-line token boundary drift flicker (F1), `api.sprites` extension registration (F2).

3. Backfill all expired document status headers and index lines (F3) so that no review/plan entry is "status-inconsistent-with-reality".

4. Preserve existing ⏸/📌 decisions (evidence-backed; no silent reversals).


**Non-Goals**


- DAP support (`dap-support-plan.md` Phase 1 never started; subsystem-level feature on the roadmap, not a defect, scheduled separately).

- PB5 three-terminal manual retest (conhost / VS Code require real hardware, not a code item), Gitee Go 3.12 pipeline trigger (infrastructure item).

- `legacy-issues.md` 3 trade-off items dated 2026-10-01 (trigger conditions not yet met) and the `Leaf→Window` rename (separate round).

- highlight plan Step 4 tree-sitter incremental parse (optional performance optimization, not a defect; line-level replacement already eliminated the flicker).

- Reversal of the ⏸/📌/👀 items verified as maintained in README §一 (see §二.3).


## 二、Audit Summary Table (per-item verification evidence)


### 2.1 Fix category (done this round)


| # | Source | Problem | Verification evidence (2026-10-01) | Disposition |
|---|---|---|---|---|
| F1 | `highlight-comment-flicker-plan.md:3` (❌ not implemented) + `typing-flicker-debounce-plan.md:11-13` | End-of-line boundary drift flicker affecting **all token types** across all languages: characters at line end within the debounce window show the default foreground color (comments/keywords/strings/numbers/decorators all affected) | Repo-wide 0 matches for `_hl_line_snapshot` / `_hl_ml_states` / `tokenize_line` / `_highlight_incremental`; pre-debounce already landed (`editor_view/editor.py:115` `_HIGHLIGHT_DEBOUNCE_S=0.08`, `:321` `_tokens_for` only has whole-buffer stale reuse) | W1 |
| F2 | `fancy-sym-plan.md:545-547` §九.1 "to be implemented" + `screensaver-extension-api-plan.md` (plan already on disk `1bd6975`) | `api.sprites` extension registration not implemented: no `register_character` / SpriteBridge in code (`services/extensions.py` 0 matches) | Built-in roster `editor_sprites/characters.py` only registers at import time; extension bridge precedent `LspExtensionBridge` etc. in place | W2 |
| F3 | reviews/plans document status-expiry batch (details in §四 W3) | Index/status headers inconsistent with actual execution status: README §一 #1/#6 (Phase B landed but still says "to start"), P2 overview G1/G3, theme-layer SP0–SP3 status headers ⏳, `steps-plan-g.md:3`, `plan-f.md:3`, `ui-refine-plan.md:6` | See §四 W3 per item | W3 |


### 2.2 Feature roadmap (not defects, not merged into this round)


| Item | Source | Reason to maintain |
|---|---|---|
| DAP support | `dap-support-plan.md:3` (❌ not implemented) | Subsystem-level new feature (Phase 1 not started); no review listed it as a defect; `diag-command-plan.md:8` already designed per "no dap section" |


### 2.3 Maintain original disposition (verification basis still holds, no code change)


| Item | Marker | Evidence |
|---|---|---|
| kitty `ctrl+digit` (README #1/#6) | ✅ covered by Phase B | `keybinding-fix-wt/overview.md:32` "Phase B body complete (PB1–PB6)"; `keyproto/driver_windows.py:276` enables win32-input-mode; PB6 probe empirical `ctrl+1 → [49;2;0;1;40;1_`; application-layer pilot assertions in place (`tests/test_dispatch_guards.py:35-49`); PB4 rewrote the bilingual manual terminal-compatibility section. Only conhost/VS Code physical layer unreachable (PB4 doc already noted), folded into PB5 manual matrix |
| Windows `os.replace` (README #2) | ⏸ | `document.py` implementation unchanged, error-path safety trade-off unchanged (verified last round) |
| Gitee Go 3.12 mirror (README #4) | 👀 | Infrastructure observation item |
| Input-thread broad except residue (README #7) | 👀 | Tension with stock-replica baseline persists, pending alignment with upstream |
| explorer theme-switch full refresh (README #8) | ⏸ | `explorer.py` `_apply_theme` frequency acceptable (verified last round) |
| scrollbars replica of upstream (README #9) | 📌 | `tests/test_scrollbars.py` in place |
| PB5 three-terminal manual retest (README #10) | 🔧 | Manual item; `steps-plan-g.md` execution-status table PB5 row ⏳ |
| Pair-scan no upper bound (README #11) | ⏸ | Bound to approved deviation #8 |
| handler factory inner classes (README #14) | ⏸ | textual lazy-loading constraint (verified last round) |
| legacy 3 trade-off items | ⏸ | `legacy-issues.md:10-23`, trigger conditions not met |
| `Leaf→Window` rename | ⏸ | `app-layering-refactoring-pane-model-to-session-plan-g.md:248` separate round |


## 三、Alternatives and Rejection Rationale


| Decision point | Selected | Rejected |
|---|---|---|
| F1 scope | Only Step 1/2/3/5 (line-level regex replacement + snapshot + multiline propagation + tests) | Step 4 ts incremental parse: optional performance optimization (0.6ms vs 3.4ms worker completion time), does not eliminate extra flicker, introduces Parser/Tree lifecycle management risk → registered as maintained |
| F1 snapshot rebuild location | Reuse original plan: rebuild within `_tokens_for` version-stale branch, extract standalone method `_rebuild_tokens_on_edit` | Do it in the worker: cross-thread UI state mutation, violates existing debounce single-writer model |
| F2 include in this round | Include (plan doc ready, bounded change surface, source is a review-registered to-implement item) | Schedule separately: user instruction was "fix everything", closable items should leave no TODO |
| Doc backfill approach | Backfill truthfully per actual execution status + note the date | Only edit README index without touching each doc: status source still wrong, repeats next audit |


## 四、Step-by-step Implementation Plan


Branch: `fix/reviews-open-issues-fixes` (existing worktree, continuing on top of 16 commits). Interpreter: `.venv\Scripts\python.exe` within the worktree.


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



W1 and W2 have zero file overlap and can run in parallel; W3 doc-only can run in parallel.


### W1 — F1 line-level synchronous precise highlighting (spec source: `highlight-comment-flicker-plan.md` §Implementation Steps)


- **Exclusive files**: `yate/editor_syntax/regex_backend.py`, `yate/editor_syntax/engine.py`, `yate/editor_view/editor.py`, `tests/test_app_textual.py`.

- **Step 1** `regex_backend.py`: add public `tokenize_line(line, filetype, state=0) -> tuple[list[Token], int]` (returns `([], state)` when `lang_for` is None; pattern cache already has `@lru_cache` `_code_line_pattern:427`, reuse directly). Do not add `Optional`/bare `except` (original plan sample code rewritten per current conventions: `X | None`, exception catch must be specific type or justified).

- **Step 2** `engine.py`: add `tokenize_line_sync(line, filetype, multiline_state=0)` forwarding to regex backend.

- **Step 3** `editor.py` (core, anchors: `:151-161` `_hl_*` states, `:321-349` `_tokens_for`, `:364-368` state-snapshot passing):

  - Add `_hl_line_snapshot: tuple[str, ...] | None`, `_hl_ml_states: tuple[int, ...] | None`;

  - Extract `_rebuild_tokens_on_edit(row)` in the version-stale branch: per-line snapshot diff → unchanged lines reuse old tokens, changed lines run regex synchronous tokenize until multiline state returns to zero; on large line-count changes (>5 lines added/removed) degrade to current stale reuse; write rebuild result back to `_hl_tokens` and both snapshots;

  - Worker completion callback (`_highlight_later`) saves line snapshot + multiline state sequence; clear on doc/filetype switch.

- **Step 5** Tests (`test_app_textual.py`, beside existing highlight case region `:353-:504`): keyword/string/number/decorator line-end edit boundary immediate update ×4, C block comment line-end ×1, cursor-move hits snapshot reuse ×1.

- **Acceptance**: `.venv\Scripts\python.exe -m pytest tests/test_app_textual.py -q` all green; `python -m pyright yate/ tests/` 0 diagnostics; textual-pilot-smoke spot check .py line-end edits show no color-loss frames.


### W2 — F2 `api.sprites` extension registration (spec source: `screensaver-extension-api-plan.md`, file list authoritative from it)


- **Exclusive files**: `yate/editor_sprites/characters.py` (public `register_character` / `unregister_character`, extract `_validate_one`), `yate/services/extensions.py` (`SpritesExtensionBridge`: `register` / `unregister` / `names`, exceptions propagated through and caught by loader as extension error messages), `yate/docs/extensions.en.md` + `yate/docs/extensions.zh.md` (bilingual synchronized new section: frame format/constraints/examples/teardown cleanup), `tests/test_editor_sprites.py` (register/duplicate-name rejection/validation-failure/unregister cases), `.trae/documents/fancy-sym-plan.md` §九.1 status backfill.

- **Acceptance**: `python -m pytest tests/test_editor_sprites.py -q` all green; pyright 0 diagnostics; bilingual docs updated simultaneously (hard constraint).


### W3 — F3 document status backfill (doc-only, each item noted "2026-10-01 backfill")


| File | Backfill content | Evidence |
|---|---|---|
| `.trae/reviews/README.md` §一 | #1 line → ✅ fixed (Phase B win32-input-mode covers WT, legacy terminal limits already noted in PB4 doc); #6 line → Phase B body complete, only PB5 manual matrix remains (folded into #10) | This plan §二.3 |
| `code-review-fix-plans/P2-subplans/overview.md:76` | G1 line → superseded by keybinding-fix-wt (ctrl+/ fix + ctrl+1 Phase B landed) | `wt-keybinding-fix-plan.md:179` |
| Same `:78` | G3 line → ✅ N30 already landed via theme-layer-refactor (config.py callback injection) | `theme-layer-refactor-plans/overview.md:3`; `config.py:241-242` |
| `theme-layer-refactor-plans/` SP0–SP3 four files `:3` | Status header ⏳ to-implement → ✅ (implemented and backfilled 2026-09-26) | Same overview:3 + 245-248 status table |
| `keybinding-fix-wt/keybinding-fix-wt-steps-plan-g.md:3` | Status header "Phase A in progress / Phase B to start" → "Phase A ✅ / Phase B body ✅, only PB5 real-hardware matrix ⏳" | overview:32-40 |
| `keybinding-fix-wt/keybinding-fix-wt-key-reachability-plan-f.md:3` | Add terminal-state note: Phase A/B complete (root-cause hypothesis refuted and actual execution see steps-plan-g) | overview:30-33 |
| `ui-refine-plan.md:6` | Status "to implement" → ✅ implemented (branch delivered 2026-09-27, review record `2026-09-27-ui-refine.md`) | Review record §Conclusion |

- **Acceptance**: per-file manual check that links are reachable (relative paths); no code gate.


### W4 — Wrap-up


1. Full gate: `.venv\Scripts\python.exe -m pyright yate/ tests/ tools/` 0 diagnostics → `python -m pytest tests/ -q` all green → `python -m pytest tests/test_architecture.py -q` 22 cases → coverage ≥ 75% → textual-pilot-smoke smoke test;

2. This plan §六 backfill implementation record (real results and deviations);

3. Stepwise commit (English conventional, PowerShell multi `-m`, commit only no push): W1 `fix(syntax): eliminate end-of-line token flicker via row-level regex retokenization`; W2 `feat(extensions): expose api.sprites for custom screensaver characters`; W3 `docs(reviews): backfill executed statuses across review and plan documents`.


## 五、Risks and Rollback


| Risk | Mitigation / Rollback |
|---|---|
| `_tokens_for` rebuild logic regression (wrong highlight color / perf regression) | Standalone method + 6 new cases + full regression of existing highlight cases (`test_app_textual.py:353/391/504/4642`); large line-count change takes old path as fallback; on problem revert single commit |
| multiline state rebuild slow on very large files | Limit from first changed line forward until state returns to zero (original plan measured 2.2μs/line); >5 lines added/removed degrades to stale reuse |
| sprites registration breaks existing roster/whitelist ordering | Duplicate names always rejected (per `_validate` rules); startup whitelist warning demoted to known noise (plan explicitly stated); only new API added, existing import-time registration path unchanged |
| pyright strict new code fails type bar | Do not introduce `Any` / `type: ignore`; snapshots/states use concrete tuple types; do not commit if bar not met |
| doc backfill inconsistent with facts | Each item carries evidence link; second check before backfill |


## 六、Implementation Record (backfilled 2026-10-01)


- [x] W1 F1 line-level precise highlighting: **landed** (commit `fa71064`).

  `EditorView` adds `_hl_line_snapshot` / `_hl_ml_states` dual snapshots (single-writer discipline,

  written together with every `_hl_tokens` assignment) and `_rebuild_tokens_on_edit`: per-line diff

  of snapshots, reuse unchanged lines, synchronously re-tokenize from first changed line until multiline

  state re-converges with the recorded state; line-count add/remove >5 degrades to stale-reuse fallback,

  anomalous lines downgraded via `log.debug`.

  `regex_backend.tokenize_line` / `engine.tokenize_line_sync` provide the line-level entry points;

  worker-side `_tokenize_with_states` threads multiline state during tokenization.

  `test_app_textual.py` adds 6 cases (keyword/string/number/decorator/

  C block comment/snapshot reuse), existing `test_edit_keeps_colors_instead_of_flashing`

  assertion updated to `syn_function` (after resync `xdef` is no longer a keyword).

  **Deviation record**: safe-reuse stop point changed from the original plan sample's "state == 0" to

  "threaded state == recorded state and past the last changed line" — the original condition would

  wrongly reuse subsequent lines when a multiline construct closes early (e.g. C block comment ends early).

- [x] W2 F2 api.sprites: **landed** (commit `2ac19ed`).

  `characters.py` adds `_EXTENSION_NAMES` / `register_character` (duplicate name →

  ValueError) / `unregister_character` (built-in name rejected for delete, unknown name → KeyError);

  `services/extensions.py` adds `SpriteExtensionBridge` (register/unregister/

  names, frames normalized `Sequence[Sequence[str]]`→tuple) and

  `ExtensionAPI.sprites` property; bilingual manual synchronously adds §4.9 screensaver sprites section;

  `test_editor_sprites.py` adds 16 cases (12 registration + 4 bridge).

  **Deviation record**: first-round frame type implemented as single-frame tuple; after pyright reported

  15 diagnostics, changed to `Sequence[Frame]` + bridge-side normalization (sub-agent self-reported,

  main agent independently re-ran 41 passed to verify).

- [x] W3 F3 doc backfill: **done** (8 places, landed with the commit containing this file).

  `reviews/README.md` quick-view #1/#6 lines and §二 2026-09-16 / IKH1RA lines →

  ✅ backfill notes added; `code-review-fix-plans/P2-subplans/overview.md` G1/G3 lines

  backfilled to terminal state with relative links; theme-layer SP0-SP3 four sub-plans status header ⏳→✅;

  `keybinding-fix-wt-steps-plan-g.md` status header (Phase A ✅ / Phase B body ✅,

  only PB5 real-hardware matrix ⏳) and `keybinding-fix-wt-key-reachability-plan-f.md`

  terminal-state note added; `ui-refine-plan.md` status header →✅.

- [x] W4 gate numbers (measured 2026-10-01): pyright `0 errors, 0 warnings,

  0 informations`; pytest full run **1523 passed / 7 skipped** (exit 0);

  architecture guard **22 passed**; coverage **90.87%** (≥ 75% threshold met);

  textual-pilot-smoke smoke test **PASS** — .py line-end edits (`x = 42`→`x = 423`,

  comment line appended ` ok`) within the debounce window show new characters already carrying token

  color in SVG frames (number `#fab387` / comment `#6c7086`, consistent with baseline token colors,

  no default-foreground color-loss frames; temp scripts and screenshots cleaned up);

  `tools.smoke_test run` **89/89 scenarios, 932/932 checks, exit 0**.
