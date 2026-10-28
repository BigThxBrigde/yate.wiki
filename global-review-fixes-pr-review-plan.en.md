# global-review-fixes PR Pre-Review Fix Plan (R-1 … R-16)

- Source: PR pre-review of this branch `fix/global-review-fixes` (`pr-review` skill,

  against merge-base `b2ac11f`), conclusion REQUEST_CHANGES: 3 MAJOR + 13 MINOR.

- Preceding record: [global-review-fixes-plans/overview.md](../documents/global-review-fixes-plans/overview.md)

  (execution log for the 38 original findings).

- Scope: only fix pre-review registered items; no out-of-plan refactoring or optimization.

## I. Goals and Non-Goals

**Goals**

1. Eliminate all 3 MAJOR items: vim `;`/`,` count leak, VISUAL forward `f` half-open interval

   deviation, W-14 orphan English page cleanup accidentally deleting "adopted pages".

2. Land all 13 MINOR items: comment precision, exception boundaries, cross-platform test pins,

   performance-property test pins, on_mount race regression test, toolchain ordering/waiting semantics.

3. Make the closing four gates all green: pyright strict, full pytest (including architecture tests), coverage ≥ 75,

   smoke scenarios.

**Non-Goals**

- Do not modify `tools/smoke_test/smoke_baselines/*.json`.

- Do not handle pre-review unregistered legacy issues.

- Do not refactor the size of `vim.py` / `editor.py` / `wiki.py` (only sync line counts per rule §三.7).

## II. Key Design Decisions (including rationale for rejected approaches)

| Item | Adopted Approach | Rejected Alternatives and Rationale |
|---|---|---|
| R-3 (wiki adopted pages) | manifest records `en page name -> sha256 of written bytes` only when the tool actually writes out the en page; prune additionally verifies the current content hash for en pages, and treats a mismatch as user property to preserve | ① Only change docstring + print: does not eliminate the data-loss surface, overturns prune's safety promise; ② Derive en name but not inspect content before deletion (current implementation): adopted pages / hand-edited pages would still be deleted; ③ Add a separate manifest file: one more piece of persistent state, old manifests cannot be migrated |
| R-2 (VISUAL `f`) | In the visual `f` and `;`/`,` forward-repeat branches, move the cursor one column forward (inclusive, half-open interval endpoint falls after the target character) | Change the `select` semantics of `_resolve_find`: would also alter `t`/`T` (whose exclusive column is already correct) and the operator path, breaking the pinned NORMAL semantics |
| R-1 (count leak) | `;`/`,` consume the count and repeat by the count (vim semantics), failing branch `_clear_pending()` | Only clear `count_str` in the failing branch: successful branch `3;` still leaks, defect only partially fixed |
| R-14 (on_mount regression) | In a real App context, directly call `on_mount` on a view already removed from the pane tree, asserting it no longer subscribes to topics | Construct a complete fake collaborator for EditorView: `super().on_mount()` depends on real mount state, fake objects are infeasible |
| R-15 (smoke wait) | `await app.workers.wait_for_complete()` (Textual 8.2.8 experimentally has no `has_group`, `WorkerManager` only has `wait_for_complete`) | Keep `wait_until(popup.is_open)`: predicate already true, it is an empty wait, and the worker landing may still race with down |

## III. Step-by-Step Implementation Plan

### Step 1: vim keymap state machine (R-1 / R-2 / R-12)

- Input: existing conventions in `tests/test_vim_keymap.py`; `_resolve_find` clears `prefix` before returning.

- Files: `yate/keymaps/vim.py`, `tests/test_vim_keymap.py`.

- Changes:

  1. NORMAL `;`/`,` branch (currently lines 806-811): `n = self._take_count()`; when no history,

     call `self._clear_pending()` then prompt; when history exists, loop `n` times `self._repeat_find`.

  2. VISUAL `;`/`,` branch (lines 547-558): also consume count; when no history add

     `ui.message("no previous find")` (R-12); forward `f` (`not backward and not till`)

     after each move, if cursor changed, move one column forward and clamp to end of line.

  3. VISUAL `f`/`F`/`t`/`T` branch (lines 528-538): save `prefix` and `before` before calling,

     when `prefix == "f"` and cursor changed, move one column forward then `_fix_linewise`.

  4. Test updates: `test_visual_find_extends_the_selection` expects selection `((0,0),(0,2))`,

     `"b.c.d"` after `d`; `test_visual_semicolon_repeats_the_find_and_extends`

     expects cursor `(0,4)`; `test_normal_commands_drop_a_leaked_count` adds

     `("3", ";", "x")` parameterization; add inclusive assertions for visual `3;` and backward `F`.

- Acceptance:

  `python -m pytest tests/test_vim_keymap.py -q`;

  `python -m pyright yate/keymaps/vim.py tests/test_vim_keymap.py`.

### Step 2: wiki orphan page safety (R-3)

- Files: `tools/pack/wiki.py`, `tests/test_pack_wiki.py`.

- Changes:

  1. `prune_orphan_pages(target, keep, recorded: dict[str, str])`: `recorded.get(posix)`

     is `None` then skip; for **en pages** read `existing.read_bytes()` and compare sha256 before deletion,

     mismatch (user hand-edit / adoption) then preserve; zh pages keep original semantics (only recognize manifest records).

     On read failure raise `WikiError(WIKI_PRUNE_FAILED)`.

  2. `run()`: `recorded = dict(manifest)`, remove the zh→en derived set.

  3. Record en hash at write point: en_source direct-write branch records `sha256(en_bytes)`;

     translation-landing branch uses `read_bytes()` after `_write_page_text` to get the actual on-disk byte hash,

     and writes to `digests[page.en_target]`.

  4. Manifest filter keeps `collected` (zh) and the current run's en target names, to avoid en records being pruned.

  5. Update module header (manifest semantics) and the docstring promises of `prune_orphan_pages` / `_translation_state` /

     `_assert_prune_safe`.

  6. Tests: existing `test_prune_removes_only_pages_recorded_in_the_manifest` should keep passing;

     add two: "adopt en page + delete zh source → en page preserved" and "hand-edit en page after translation + delete zh source →

     en page preserved".

- Acceptance: `python -m pytest tests/test_pack_wiki.py -q`.

### Step 3: L0 leaves and core / services (R-4 / R-5 / R-6 / R-7 / R-8 / R-9)

- Files: `yate/keyproto/frames.py`, `yate/editor_lsp/parsing.py`,

  `yate/editor_view/cells.py`, `yate/editor_core/document.py`,

  `yate/yaterc_options.py`, `yate/services/data_store.py` + corresponding tests.

- Changes:

  1. `frames.py::char_text`: reject UTF-16 surrogate range `0xD800-0xDFFF`.

  2. `parsing.py::_parse_diagnostics`: clamp line to `len(lines)-1`, clamp column to that line's length

     (when `lines` is non-empty), consistent with the `_range_to_buffer_cols` semantics of W-11;

     update affected tests accordingly.

  3. `cells.py::cell_to_char`: attached zero-width characters are skipped **before** the boundary check

     (`width == 0 and cells`), so clicking the right side of a combining cluster lands on the next base character;

     add `"a\u0301b"` case.

  4. `document.py::_decode`: narrow comment to "legal UTF-8 BOM takes priority", and explain that

     BOM + illegal UTF-8 falls into the fallback loop (behavior unchanged).

  5. `yaterc_options.py`: fill in the whitespace semantics comment for the double `strip()` in filetypes.

  6. `data_store.py`: extract single-line judgment `_has_drive_prefix(first)` and call it in `resolve`;

     complementary to `candidate.drive` (the portable branch is unreachable on Windows, so the judgment function must be pinned directly).

  7. Tests: `test_keyproto` surrogate range, `test_cells` combining-cluster reverse mapping,

     `test_data_store` directly asserts the judgment function, `test_lsp_parsing` clamping semantics.

- Acceptance: `python -m pytest tests/test_keyproto.py tests/test_cells.py
  tests/test_data_store.py tests/test_lsp_parsing.py tests/test_editor_core.py
  tests/test_yaterc_options.py -q`.

### Step 4: editor_view / L3 shell (R-10 / R-11 / R-13 / R-14)

- Files: `yate/editor.py`, `yate/editor_view/themes.py`,

  `tests/test_app_find_replace.py`, `tests/test_app_textual.py` (or the host file for new cases).

- Changes:

  1. `Editor.set_theme`: remove local `strip().lower()`, instead first take

     `previous = theme.active().name`, then use `selected.name` returned by `set_theme`

     to judge `reselected`, take `textual_theme_name(selected.name)` — normalization returns to

     `editor_view.theme.set_theme` single point.

  2. `themes.py::register_theme`: when a custom theme with the same name but different content is overridden,

     `log.warning("custom theme %r overrides a registered theme", key)`;

     add `tracing.get_logger` and a caplog case.

  3. `test_app_find_replace`: restore the count assertion "render path does not trigger `Path.resolve`"

     (call the private render path twice on an already-landed result, assert count is 0).

  4. `test_app_textual`: add an on_mount race regression case — take a mounted view, first

     `on_unmount` to remove subscription, then remove its leaf from the pane tree, directly call `on_mount`,

     assert no exception raised and no re-subscription (`_theme_unsubscribe is None`).

- Acceptance: `python -m pytest tests/test_app_find_replace.py
  tests/test_app_textual.py tests/test_theme_palettes.py -q`.

### Step 5: tools toolchain (R-15 / R-16)

- Files: `tools/lint_lua.py`, `tools/changelog/translations.py`,

  `tools/yxp/cli.py`, `tools/smoke_test/report.py`,

  `tools/smoke_test/scenarios/regression.py` + corresponding tests.

- Changes:

  1. `lint_lua.check_paths`: `except (OSError, UnicodeDecodeError)`.

  2. `translations.load_overrides`: wrap `read_text` in

     `OverrideFileError` (`OSError` / `UnicodeDecodeError`).

  3. `yxp.create_scaffold`: wrap `shutil.rmtree` in `try/except OSError` →

     `YxpError`.

  4. `smoke_test/report._group`: add `x.error is None` to the sort predicate, crash groups go into

     the failing group.

  5. `regression._regress_completion_popup_keys`: after `ctrl+space` change to

     `await app.workers.wait_for_complete()` + `await pilot.pause()`,

     then read `popup.is_open`; remove the empty wait.

  6. Tests: `test_lua_lint` non-UTF-8 file, `test_changelog_tool` non-UTF-8

     override file, `test_tools_yxp` rmtree failure, `test_smoke_tool` crash group ordering.

- Acceptance: `python -m pytest tests/test_lua_lint.py tests/test_changelog_tool.py
  tests/test_tools_yxp.py tests/test_smoke_tool.py -q`;

  `python -m tools.smoke_test run --jobs 4`.

### Step 6: Closing gates and documentation backfill

1. Full gates (parallel semantics within worktree):

   `python -m pyright yate/ tests/ tools/`;

   `python -m pytest tests/ -q -n auto`;

   `python -m pytest tests/test_architecture.py -q`;

   `python -m pytest tests/ --cov=yate --cov-branch --cov-fail-under=75 -n auto`;

   `python -m tools.smoke_test run --jobs 4`.

2. Sync the latest line counts of `vim.py` / `editor.py` /

   `wiki.py` in `.trae/rules/architecture-boundaries.md` §三.7 (update per rule requirement after modifying files).

3. Backfill the §六 execution record of this plan (real numbers, deviations).

## IV. Risks and Rollback

- Risk 1: wiki manifest adding en keys changes the persistent shape. Mitigation: old manifests have no en key → prune conservatively

  preserves, no migration, no accidental deletion; add two behavioral cases "adoption / hand-edit preservation".

- Risk 2: VISUAL `f` semantics fix changes expected values of 3 existing assertions. Mitigation: rewrite each per actual vim

  behavior, and add symmetric assertions for backward `F`/`t` proving no collateral damage.

- Risk 3: diagnostic range clamping changes existing assertions for LSP out-of-bounds lines. Mitigation: rewrite per W-11 same semantics,

  only affects out-of-bounds input.

- Risk 4: smoke wait changing to `wait_for_complete` may wait for unrelated workers. Mitigation: this scenario

  has no LSP/terminal workers; smoke real run 5/5 re-verified.

- Rollback: each step is an independent commit; if any step's acceptance fails, roll back that step and record the failed command and exit code.

## V. Validation Matrix

```mermaid
flowchart LR
    A["Step1 vim"] --> E["Step6 full gates"]
    B["Step2 wiki"] --> E
    C["Step3 leaves/core"] --> E
    D["Step4 editor_view"] --> E
    F["Step5 tools"] --> E
    E --> G["Backfill §六 + rule line counts"]
```

## VI. Execution Record (closing backfill)

- Execution date: 2026-10-23. Execution method: 5 `plan-executor` sub-agents in parallel, file surface mutually exclusive

  (each step has an exclusive file list, no cross-over).

- Step 1 (vim, R-1 / R-2 / R-12): `pytest tests/test_vim_keymap.py -q` →

  183 passed; `pyright yate/keymaps/vim.py tests/test_vim_keymap.py` → 0 errors.

- Step 2 (wiki, R-3): `pytest tests/test_pack_wiki.py -q` → 44 passed.

- Step 3 (L0 / core / services, R-4 … R-9):

  `pytest tests/test_keyproto.py tests/test_cells.py tests/test_data_store.py
  tests/test_lsp_parsing.py tests/test_editor_core.py tests/test_yaterc_options.py -q`

  → 235 passed / 1 skipped.

- Step 4 (editor_view / L3, R-10 / R-11 / R-13 / R-14):

  `pytest tests/test_app_find_replace.py tests/test_app_textual.py
  tests/test_theme_palettes.py -q` → 117 passed; on_mount new case had a negative rehearsal

  (temporarily changed the guard to `if False:` to confirm the case fails, then reverted).

- Step 5 (tools, R-15 / R-16): `pytest tests/test_lua_lint.py
  tests/test_changelog_tool.py tests/test_tools_yxp.py tests/test_smoke_tool.py -q`

  → 132 passed.

- Step 6 (full gates, within worktree):

  - `python -m pyright yate/ tests/ tools/` → `0 errors, 0 warnings, 0 informations`;

  - `python -m pytest tests/ -q -n auto` first round → 1 failed: only

    the two old manifest assertions in `tests/test_pack_wiki_parallel.py` (manifest now contains en keys,

    an inevitable result of the Step 2 design change), after rewriting re-run

    `pytest tests/test_pack_wiki.py tests/test_pack_wiki_parallel.py -q` →

    69 passed / 1 skipped;

  - `python -m pytest tests/test_architecture.py -q` → 36 passed;

  - `python -m pytest tests/ --cov=yate --cov-branch --cov-fail-under=75 -n auto`

    → `2930 passed, 9 skipped`, `TOTAL 91.94%` (threshold 75%, met);

  - `python -m tools.smoke_test run --jobs 4` → 112/112 scenarios passed;

  - `pyright tests/test_pack_wiki_parallel.py` (final-state re-check) → 0 errors.

- Deviations and out-of-plan additions:

  1. **VISUAL digit accumulation** (Step 1): the plan required asserting visual `v3;` repeats three times, while the old semantics

     swallow the digit in VISUAL, so `3` never reaches `;`. The implementation changed to accumulate under the same rule as NORMAL

     (not accumulated under `_ARG_PREFIXES`, `f3` still finds character `"3"`), and clears `count_str` at all VISUAL exit points

     (ESC / `v` close / `y` `d` `x` / `:` `/` `?` / shift / motion / `gg`) to prevent new leaks; the existing case

     `test_visual_mode_swallows_a_count_prefix` premise became invalid, rewritten per new semantics as

     `test_visual_count_applies_to_motions` (`v2l` cursor → `(0,2)`).

  2. **`tests/test_pack_wiki_parallel.py` was not in Step 2's file list** (plan omission):

     en hash records change the manifest shape, the two assertions were synced to zh+en dual-key set assertions;

     this fix happened at the gate stage (the only failure point in the first full run).

  3. **`# pyright: ignore[reportUnknownMemberType]` ×2** (Step 5

     `tools/smoke_test/scenarios/regression.py`): Textual `WorkerManager.

     wait_for_complete` returns a bare `Worker` generic; the repo already has similar precedent

     (`tools/smoke_test/harness.py:61`, `tests/conftest.py:71`), full pyright

     still 0 diagnostics. This is a pyright rule-level ignore, not the `# type: ignore` forbidden by R6.

  4. **`ThemeChanged` payload switched to `selected.name`** (Step 4 implementation detail): the normalized

     canonical name matches the theme table key, avoiding listeners getting un-normalized raw input.

- Rule sync: the three exempted line counts in `.trae/rules/architecture-boundaries.md` §三.7 have been updated to

  `keymaps/vim.py` 1528 lines / `editor.py` 1141 lines / `tools/pack/wiki.py` 1735 lines

  (`splitlines()` semantics, re-measured 2026-10-23).
