# global-review-fixes Master Plan (Fixing the 38 findings registered in the 2026-10-22 full-repo review)

- Source record: [2026-10-22 full-repository global code review](../../reviews/2026-10-22-global-review.md)

- Branch: `fix/global-review-fixes` (within the task worktree)

- Scope: all **18 WARNING + 20 SUGGESTION** registered in that review, fixed one by one with tests added;

  excluding entries already deleted/downgraded in the review's "self-critique register", and no unplanned drive-by optimizations.

- Form: master plan (this file) + 6 sub-plans; sub-plans are split by a non-overlapping, exclusive file list.

## I. Goals and Non-Goals

**Goals**

1. All 18 WARNINGs fixed, each with a test that reproduces the original defect and turns green after the fix.

2. All 20 SUGGESTIONs implemented (including type annotations, exception fallbacks, boundary checks, and test cases).

3. Fixes must not break the architecture boundaries (`architecture-boundaries.md` R1–R14) or the coding rules

   (`python-coding-style.md`).

4. At wrap-up, all four gates are green: pyright strict, pytest (including architecture tests), coverage ≥ 75,

   and smoke test `tools.smoke_test`.

**Non-Goals**

- Do not handle entries already deleted/downgraded in section six of the review (e.g. the `_schedule_rerender` timer,

  shadowing the built-in theme of the same name, and resource pre-optimization beyond the `CreatePipe` leak).

- No refactoring, naming cleanup, or performance pre-optimization unrelated to the registered entries.

- Do not modify the contents of `tools/smoke_test/smoke_baselines/*.json`; only when the W-18 change causes

  assertion timing drift in a scenario, follow the "confirm correct behavior first, then update the baseline" process.

## II. Sub-Plan Index

| Sub-Plan | Topic | Covered Entries | Exclusive Files |
|---|---|---|---|
| [plan-a](global-review-fixes-core-plan-a.md) | `editor_core` plain-text layer | W-10 / W-12 / S-14 / S-17 / S-18 / S-20 | `yate/editor_core/{project_search,search,buffer,diff,document}.py` + corresponding tests |
| [plan-b](global-review-fixes-leaf-plan-b.md) | LSP / key-chord / keymap notation / syntax / terminal backend | W-05 / W-07 / W-11 / W-13 / S-12 / S-13 / S-19 | `yate/editor_lsp/{parsing,protocol}.py`, `yate/keyproto/frames.py`, `yate/keymaps/keys.py`, `yate/editor_syntax/ts_backend/languages.py`, `yate/editor_term/pty_proc.py` + corresponding tests |
| [plan-c](global-review-fixes-vim-plan-c.md) | vim keymap state machine | W-06 / W-08 / S-09 / S-10 | `yate/keymaps/vim.py` + `tests/test_vim_keymap.py` |
| [plan-d](global-review-fixes-view-plan-d.md) | `editor_view` components | W-04 / W-09 / S-07 / S-08 / S-11 | `yate/editor_view/{cells,themes,terminal,find_replace,manual}.py` + corresponding tests |
| [plan-e](global-review-fixes-flows-plan-e.md) | L3 flows / L4 shell / services | W-01 / W-02 / W-03 / S-01–S-06 | `yate/yaterc_options.py`, `yate/flows/{prompt,document}_flows.py`, `yate/{app,editor,config,diagnostics}.py`, `yate/editor_view/theme.py`, `yate/services/{data_store,user_setup}.py`, `yate/services/extensions/api.py` + corresponding tests |
| [plan-f](global-review-fixes-tools-plan-f.md) | `tools/` toolchain | W-14 / W-15 / W-16 / W-17 / W-18 / S-15 / S-16 | `tools/pack/wiki.py`, `tools/lint_lua.py`, `tools/yxp/cli.py`, `tools/smoke_test/report.py`, `tools/smoke_test/scenarios/regression.py`, `tools/release/cli.py`, `tools/changelog/{translations,cli}.py` + corresponding tests |

## III. Execution Waves

Sub-plans within the same wave have non-overlapping files and may run in parallel; waves are serial — the next wave

starts only after all acceptance commands of the previous wave exit with code 0.

| Wave | Sub-Plans | Notes |
|---|---|---|
| wave-1 | plan-a ∥ plan-b | L0 pure-logic layer, independent change surface |
| wave-2 | plan-c ∥ plan-d | L1 keymap state machine and L2 components, non-overlapping |
| wave-3 | plan-e | L3/L4/services linkage, depends on wave-1/2 underlying behavior being stable |
| wave-4 | plan-f | `tools/` toolchain, executed last and runs smoke scenarios |

```mermaid

flowchart LR

    A["plan-a<br/>editor_core"] --> E["plan-e<br/>flows / shell / services"]

    B["plan-b<br/>LSP / keyproto / syntax / term"] --> E

    C["plan-c<br/>vim keymap"] --> E

    D["plan-d<br/>editor_view"] --> E

    E --> F["plan-f<br/>tools"]

```

Dependency notes: W-02/W-03 in wave-3 go through the behavior of `SearchEngine` / `Document`;

W-04 in wave-2 changes the semantics of `cell_offsets`. The plan does not assume these changes alter upper-layer

interfaces — it only requires the preceding waves to pass acceptance, avoiding the same file being edited

concurrently by two executors.

## IV. Key Design Decisions (Alternatives and Rejection Rationale)

| Entry | Adopted Approach | Rejected Alternative and Rationale |
|---|---|---|
| W-09 | `validate_theme` iterates all color slots via `dataclasses.fields(Theme)` (excluding `name`/`label`/`dark`/`extra`) | Manually maintaining a second field list: adding a color field would inevitably miss validation, violating the "every color must parse" promise |
| W-14 | In `run()`, **derive** the `*.en.md` record name from the manifest's `*.zh.md` key | Adding an en key to the manifest: changes the persistence schema and old manifests still need migration; the derivation approach requires zero migration |
| W-16 | `--force` only deletes scaffold directories that "contain `manifest` and match `name`" | Only checking directory existence: would still mistakenly delete user projects; requiring interactive confirmation: unusable in unattended scenarios |
| W-04 | `char_to_cell` / `cell_to_char` / `cell_offsets` uniformly adopt zero-width character semantics (attach to previous cell) | Only changing `cell_offsets`: rendering and mouse/column conversion would still be inconsistent, the defect only partially fixed |
| S-01 | Normalize `strip().lower()` at a single point in `editor_view.theme.set_theme` | Only normalizing in L4 `app.py`: extension API / command paths could still bypass, and two normalization points would exist |
| S-09 | VISUAL mode adds prefix handling for `g` / `f` / `F` / `t` / `T` / `;` / `,` / `r` | Only noting in the manual "not supported": the manual's existing "motions extend the selection" promise remains broken |
| S-10 | `dj` / `dk` / `dG` (and `yj` / `cj` etc.) implemented per vim whole-line semantics | Manual note "character range only": contradicts vim user expectations, and changes are concentrated in the same function |
| S-12 | `load_language` rejects `BUILTIN_PACKS` names | Introducing an "override marker": would need new state and a rollback protocol, exceeding the scope of this fix |
| S-17 | When the replacement string contains newlines, switch to whole-segment `replace_range` | Rejecting directly: the extension/API's legitimate multi-line replacement capability would be removed; line-by-line replacement: line-number drift is error-prone |
| S-18 | `align` raising `IndexError` on out-of-bounds | Silent clamping: callers cannot detect coordinate errors, the defect is masked |
| S-15 | Snapshot/rollback using `read_bytes` / `write_bytes` | Keeping text read/write: newline strategy drifts with checkout config, cannot guarantee byte-exact |

## V. Verification and Commit Discipline

- Each sub-plan carries its own acceptance commands; executors run only the in-plan commands, while the full set of gates

  is run uniformly by the main agent at wrap-up.

- Commit once separately after each wave completes (`fix(...)` / `test(...)`), no push.

- Wrap-up gates (same criteria as CI):

```powershell

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

.venv\Scripts\python.exe -m pytest tests/ -q -n auto

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q

.venv\Scripts\python.exe -m pytest tests --cov=yate --cov-branch --cov-report=term-missing --cov-fail-under=75 -n auto

.venv\Scripts\python.exe -m tools.smoke_test run --jobs 4

```

## VI. Entry Tracking Table

| ID | Sub-Plan | Status |
|---|---|---|
| W-01 | plan-e | Done |
| W-02 | plan-e | Done |
| W-03 | plan-e | Done |
| W-04 | plan-d | Done |
| W-05 | plan-b | Done |
| W-06 | plan-c | Done |
| W-07 | plan-b | Done |
| W-08 | plan-c | Done |
| W-09 | plan-d | Done |
| W-10 | plan-a | Done |
| W-11 | plan-b | Done |
| W-12 | plan-a | Done |
| W-13 | plan-b | Done |
| W-14 | plan-f | Done |
| W-15 | plan-f | Done |
| W-16 | plan-f | Done |
| W-17 | plan-f | Done |
| W-18 | plan-f | Done |
| S-01 | plan-e | Done |
| S-02 | plan-e | Done |
| S-03 | plan-e | Done |
| S-04 | plan-e | Done |
| S-05 | plan-e | Done |
| S-06 | plan-e | Done |
| S-07 | plan-d | Done |
| S-08 | plan-d | Done |
| S-09 | plan-c | Done |
| S-10 | plan-c | Done |
| S-11 | plan-d | Done |
| S-12 | plan-b | Done |
| S-13 | plan-b | Done |
| S-14 | plan-a | Done |
| S-15 | plan-f | Done |
| S-16 | plan-f | Done |
| S-17 | plan-a | Done |
| S-18 | plan-a | Done |
| S-19 | plan-b | Done |
| S-20 | plan-a | Done |

## VII. Risks and Rollback

- Risk 1: `cell_offsets` semantic change affects cursor/selection rendering. Mitigation: unify the three functions' semantics and add

  combining-mark cases; run `tests/test_cells.py`, `tests/test_app_render.py`.

- Risk 2: vim linewise operations change existing behavior. Mitigation: only affects the `j`/`k`/`G` branches,

  preserving character semantics like `dw`/`d$`; new cases pin each one down.

- Risk 3: cleanup logic in `tools/pack/wiki.py` mistakenly deletes. Mitigation: only derive the en name from recorded zh keys;

  add a "source file deleted then en page gets cleaned up" case, preserving the existing assertion that user-written pages are left untouched.

- Rollback granularity: each sub-plan is one independent commit; if any wave's acceptance fails, roll back that wave's commit,

  record the failing command and exit code in the plan document, then redesign.

## VIII. Execution Log (filled in at wrap-up)

### 8.1 Wave Execution Results

| Wave | Sub-Plan | Execution Result |
|---|---|---|
| wave-1 | plan-a | pytest 190 items (189 passed / 1 skipped), pyright 0, exit code 0 |
| wave-1 | plan-b | pytest 239 passed / 3 skipped, pyright 0, exit code 0 |
| wave-2 | plan-c | pytest 179 passed, pyright 0, exit code 0 |
| wave-2 | plan-d | pytest 94 passed, pyright 0, exit code 0 |
| wave-3 | plan-e | pytest 169 passed, pyright 0, exit code 0 |
| wave-4 | plan-f | pytest 183 passed / 1 environment conflict (see 8.2), pyright 0; after fix 6 files 184 passed |

### 8.2 Deviation and Calibration Log

1. **plan-a**: the BOM case's `lines[0] == "hello"` assertion was placed before `insert_text`

   (after insertion the first line is already `xhello`, the plan's prose order cannot hold both at once).

2. **plan-b**: the plan fragment `Document(TextBuffer(...))` did not match the constructor signature, changed to

   `Document(None, TextBuffer(...))`; W-11 invalidated the existing out-of-bounds line assertion, synced to

   the clamped `(2, 0, 2, 0)`.

3. **plan-c**: S-10 invalidated 3 existing `dG` character-semantics cases, rewritten per the new whole-line semantics

   (the `d5G` case renamed); `vim.py` measured 1480 lines, line count synced in

   `architecture-boundaries.md` §3.7.

4. **plan-d**: the actual method name is `_search_worker`, not `_run_search`, fixed in place;

   the original `_relative_cached` cache case was removed with the function, replaced with a behavior case for

   "result label is the workspace-relative path".

5. **plan-e**: `diagnostics._kv`'s `# noqa` single line exceeded 100 chars, moved to the parameter line;

   `tests/test_config.py::test_name_and_command_are_stripped` relied on the old "filetypes

   preserved verbatim" behavior, renamed to `test_name_command_and_filetypes_are_stripped`

   and asserts the whitespace-stripped values (necessary out-of-plan sync).

6. **plan-f (environment conflict)**: after W-15 took effect, the local `core.autocrlf=true` made all bundled Lua

   files CRLF, and `test_bundled_lua_files_pass_the_linter` reported 4521 items. Ruling:

   do not loosen the linter, instead add `*.lua text eol=lf` to `.gitattributes` and normalize the working-tree Lua

   to LF (the index was already LF, no content diff).

### 8.3 Review Iterations

- Round 1 `code-review-expert`: 0 CRITICAL / 1 WARNING / 4 SUGGESTION.

  The WARNING was "mixed-case custom theme unreachable after normalization", fixed with a

  canonical key on the `register_theme` side (`5be4f13`).

- Round 2 focused review: found `register_theme` calls `.strip()` on a non-str name first, raising

  `AttributeError`, changed to do a type check first and then let `validate_theme` raise `ValueError`

  (`b213bce`). Among the remaining SUGGESTIONs: the double strip on `filetypes` is fixed;

  `data_store`'s rejection of `a:b` keeps the conservative stance (consistent with the portable "reject drive-letter shape" promise,

  no loosening); plan backfill completed in this section.

- One out-of-plan fix: parallel coverage runs exposed a race between `:only` structure rebuild and `EditorView.on_mount`

  (a deleted leaf still received Mount, `leaf_by_id` assertion crashed). `on_mount` now first checks liveness via

  `leaf_for` and skips drawing (`ef44fd3`), then the full set of gates passed on re-test.

### 8.4 Wrap-up Gate Measurements (2026-10-22, task worktree)

| Gate | Command | Result |
|---|---|---|
| pyright strict | `pyright yate/ tests/ tools/` | 0 errors / 0 warnings / 0 informations, exit 0 |
| Full tests | `pytest tests -n auto` | **2912 passed / 9 skipped**, exit 0 (68.14s) |
| Architecture guard | `pytest tests/test_architecture.py -q` | **36 passed**, exit 0 |
| Coverage | `pytest tests --cov=yate --cov-branch --cov-fail-under=75 -n auto` | **91.90% ≥ 75**, exit 0 |
| Smoke | `tools.smoke_test run --jobs 4` | **112/112 scenarios, 1354/1354 checks**, exit 0 (93.73s) |

### 8.5 Remaining TODO (non-blocking)

- `data_store.resolve` still rejects the POSIX-legal name `a:b` (conservative portable drive-letter check);

  if loosening is desired, open a separate task and add cross-platform cases.

- `architecture-boundaries.md` §3.7 has synced the latest line counts for `vim.py` / `editor.py` /

  `wiki.py`.
