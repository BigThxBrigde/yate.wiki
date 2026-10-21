# big-module-split Plan (issue IKK5F7)

Source: <https://gitee.com/jermaine/yate/issues/IKK5F7> (ENHANCE - large module split).

Branch `ref/big-module-split`, worktree `../yate-big-module-split` (independent `.venv` self-verified).

Sub-plan overview: [`.trae/documents/big-module-split-plans/overview.md`](big-module-split-plans/overview.md).

## I. Goals and Non-Goals

### Goals

1. Split `yate/editor_syntax/regex_backend.py` (measured 1225 lines): extract language definitions (`LangSpec`, lexicon, registry, built-in language registration) into a new module `yate/editor_syntax/regex_langdefs.py` (user-named); `regex_backend.py` keeps only the regex construction and tokenizer engine. Both files brought below 800 lines.

2. The remaining splittable modules are split wave by wave per the sub-plans b–f (each wave independently committed + acceptance commands).

3. On the rules side: add a `test_source_files_within_size_threshold` guard to `tests/test_architecture.py` (>800 lines must register an exemption); simultaneously calibrate the line counts and exemption list in `architecture-boundaries.md` §三.7 (waves b–f shrink the list as each split completes, see the "rules-side sync" section of each sub-plan).

### Non-Goals

- Splitting `keymaps/vim.py` and `yate/editor.py` (§二 argues for maintaining exemptions).

- Architecture layering changes: all splits are intra-package / intra-layer internal divisions that do not alter any dependency direction.

### Module Disposition Summary

> **Line-count basis**: The "measured" column in this table uses the **including blank lines** basis (PowerShell `Get-Content <file> | Measure-Object -Line`, equivalent to `.Count`, 2026-10-08 worktree HEAD ab820d4). The line counts in the original issue use the **excluding blank lines** basis (e.g. regex_backend 1097); the two sets of numbers must not be mixed; the `config.py: 924` listed in the issue is outdated—after the A9 split (loader moved into `yaterc.py`) it measures 330 lines and no longer exceeds the threshold.

| File | Measured | Disposition | Wave | Est. post-split |
|---|---|---|---|---|
| `editor_syntax/regex_backend.py` | 1225 | split → `regex_langdefs.py` | a | ~490 / ~780 |
| `editor_view/diffview.py` | 1035 | split → `diff_pane.py` | b | ~600 / ~490 |
| `editor_view/editor.py` | 1007 | split → `highlighting.py` + `welcome.py` | c | ~680 / ~300 / ~115 |
| `keymaps/vim.py` | 1117 | **maintain exemption** (see §二) | — | 1117 |
| `editor.py` | 933 | **maintain exemption** (see §二) | — | 933 |
| `editor_core/buffer.py` | 888 | split word-motion → `words.py` | e | ~822 (still exempt) / ~85 |
| `editor_term/emulator.py` | 861 | split → `palette.py` + `keys.py` | e | ~775 / ~50 / ~80 |
| `editor_lsp/manager.py` | 833 | split parsing → `parsing.py` | f | ~630 / ~230 |
| `editor_view/theme.py` | 805 | split → `themes.py` + `cells.py` + `theme_files.py` | d | ~140 / ~500 / ~80 / ~75 |
| `yaterc.py` | 803 | split → `yaterc_options.py` | f | ~200 / ~630 |

## II. Files Maintaining Exemption (rejection rationale, all verified by measurement)

- **`keymaps/vim.py` (1117)**: The module docstring can be summarized in one sentence; all responsibility blocks are interwoven via 9 chord state fields on `self` (NORMAL dispatch spans 9 blocks, VISUAL and NORMAL share register state, count semantics scattered in three places), so there are no "mutually unreferenced responsibility blocks" and it fails the A11 split criterion. The only low-coupling candidate (build_bindings + category constants, ~97 lines), once moved out, would still leave vim.py at ~1020 lines—no threshold resolved, pure churn. The clipboard bridge is also pinned by a monkeypatch at `tests/test_vim_keymap.py:1458`. → Maintain exemption and update the registered line count.

- **`yate/editor.py` (933)**: The ~243-line construction-factory group is a direct product of the flow modules' explicit construction-injection discipline (order-sensitive, with comments recording the dependency chain); the Editor class core (~500 lines) is the only L3 App handle holder / capability dispatch point in the whole repo, with methods all being 3–15-line thin verbs; 6 responsibilities have already been moved into flows/* (docstring marked "Extracted from yate.editor"). The only candidate `theme_flows.py` would move only ~78 lines and would trigger a new R11 `UI_FROZEN_FILES` registration plus a commands.py apply-mapping change—cost > benefit. → Maintain exemption and update the registered line count.

## III. Wave Scheduling (sub-plans in big-module-split-plans/)

| Wave | Sub-plan | Content | Touch surface |
|---|---|---|---|
| a | [big-module-split-regex-langdefs-plan-a.md](big-module-split-plans/big-module-split-regex-langdefs-plan-a.md) | regex_langdefs extraction + line-count guard + rule calibration | editor_syntax, tests, .trae/rules |
| b | [big-module-split-diff-pane-plan-b.md](big-module-split-plans/big-module-split-diff-pane-plan-b.md) | diffview → diff_pane | editor_view, 3 tests, tools |
| c | [big-module-split-view-highlight-plan-c.md](big-module-split-plans/big-module-split-view-highlight-plan-c.md) | editor_view/editor → highlighting + welcome | editor_view, 1 test |
| d | [big-module-split-theme-registry-plan-d.md](big-module-split-plans/big-module-split-theme-registry-plan-d.md) | theme → themes/cells/theme_files (facade) | editor_view (40+ references unchanged) |
| e | [big-module-split-leaf-extracts-plan-e.md](big-module-split-plans/big-module-split-leaf-extracts-plan-e.md) | buffer→words; emulator→palette/keys | editor_core, editor_term, keymaps, flows, tests |
| f | [big-module-split-lsp-yaterc-plan-f.md](big-module-split-plans/big-module-split-lsp-yaterc-plan-f.md) | manager→parsing; yaterc→yaterc_options | editor_lsp, yaterc, tests |

**Scheduling discipline (mandatory)**:

- **Wave a goes first**: b–f depend on the line-count guard and full exemption list delivered by a.

- **b–f must run serially, not in parallel**: the product source files do not overlap across waves, but every wave modifies two shared files—`tests/test_architecture.py` (exemption set shrinks each wave) and `.trae/rules/architecture-boundaries.md` §三.7 (exemption list shrinks)—so file overlap makes parallel execution impossible. The next wave starts only after all acceptance commands of the previous wave exit with code 0.

- Each wave ends by running the acceptance commands listed in that wave's sub-plan; after all waves complete, run the unified full gate (pyright + pytest + architecture tests + coverage; commands in the last section of plan f).

See [big-module-split-plans/overview.md](big-module-split-plans/overview.md) for the dependency graph and execution-status tracking table.

## IV. Risks and Rollback

| Risk | Mitigation |
|---|---|
| Circular imports | Each sub-plan explicitly declares the import direction and verifies it is one-way |
| Test monkeypatch on private names breaks | Sub-plans register the patched surface one by one (e.g. `_tokenize_with_states`, `_welcome_lines`, `CHANGE_DEBOUNCE_S`, `copy_text`) and either update the patch target or keep a thin delegation |
| Architecture guard whitelist (UI_FROZEN_FILES / UI_FREE_FILES) drift | Each sub-plan lists the criteria for what must / need not be registered |
| Parallel conflicts from shared guard files | b–f forced serial (§三); each wave exclusively owns the modification window for `tests/test_architecture.py` and rules §三.7 |
| Rollback | Each wave committed independently; `git revert` for single-commit rollback |

## V. Execution Log (backfilled; same structure as the status tracking table in overview.md §三)

| Wave | Status | Acceptance command exit code | Commit (hash/note) | Deviation record |
|---|---|---|---|---|
| a (regex_langdefs + line-count guard) | Completed | 4/4 exit code 0 (pyright `yate/editor_syntax/` zero diagnostics; pytest 5 files `-q` passed, 1 pre-existing skip for optional py-tree-sitter dependency; `available_filetypes()` probe = 72, consistent with HEAD baseline; measured lines regex_langdefs 794 / regex_backend 500) | `074ed7d` refactor(editor_syntax): extract regex_langdefs from regex_backend | Measured lines 794/500, slightly above the estimate ~780/~490 (includes module docstring and `__all__` overhead), both within threshold. Private registry re-export to satisfy pyright zero diagnostics: besides `regex_backend.__all__`, the declaring module `regex_langdefs.__all__` must also register `_LANGUAGES` / `_NAME_TO_KEY` (otherwise `reportPrivateUsage` errors); import direction remains one-way, no behavioral change |
| b (diffview → diff_pane) | Completed | 3/3 exit code 0 (pyright `yate/editor_view/` zero diagnostics; pytest 4 files `-q` 96 passed; measured lines diff_pane 475 / diffview 581). Wave-end prerequisite `pyright yate/ tests/ tools/` also zero diagnostics | `966a686` refactor(editor_view): extract diff_pane from diffview | Measured lines 475/581, consistent with the estimate ~490/~600 (diff_pane makes no log calls on migration, so no `yate.logs` dependency introduced; import surface matches the plan-b dependency list) |
| c (editor_view/editor split) | Completed | 3/3 exit code 0 (pyright `yate/editor_view/` zero diagnostics; pytest 4 files `-q` 41 passed; measured lines highlighting 416 / welcome 128 / editor 599). Wave-end prerequisite `pyright yate/ tests/ tools/` also zero diagnostics | (pending main-agent commit) | highlighting.py measured 416 lines, above the estimate ~300: `HighlightMixin` became a pure mixin (not inheriting Widget)—the dual base classes `EditorView(ScrollView, HighlightMixin)` would split Textual's internal `scroll_to` signature (`ScrollView.scroll_to` lacks `release_anchor`) and surface it as a pyright base-class conflict, so the mixin mirrors the 4 Widget members it uses via pure declaration stubs (doc/is_mounted/refresh/set_timer/run_worker, ~55 lines; at runtime the real Widget members precede in the MRO and the stubs never take effect); `EditorView.doc` gained a corresponding `@override`. On the welcome side, `_WelcomeRow` is registered via `__all__` so editor.py can import it for a cache annotation (following the wave-a private re-export precedent). editor.py measured 599, below the estimate ~680. Commit `7e32bcc` refactor(editor_view): extract highlighting and welcome from editor_view |
| d (theme split) | Completed | 4/4 exit code 0 (pyright `yate/editor_view/` zero diagnostics; pytest `test_theme_palettes.py`+`test_config.py` `-q` all 134 passed; facade probe `from yate.editor_view.theme import THEMES, active, set_theme, cell_len` → `len(THEMES)=8`; measured lines themes 575 / cells 98 / theme_files 102 / theme 182). Wave-end prerequisite `pyright yate/ tests/ tools/` also zero diagnostics | (pending main-agent commit) | Measured lines 575/98/102/182, above the estimate ~500/~80/~75/~140: the gap comes from the module docstrings and `__all__` of the three new modules, plus the theme facade's re-export import section + `__all__` (~40 lines); all four files are far below the 800 threshold. One documented necessary action: `tests/test_theme_palettes.py:191/261` uses the loader namespace via `theme._theme_namespace()`, but that test file is not in wave d's exclusive list; to preserve the "zero external import change" invariant, `_theme_namespace` is registered in `theme_files.__all__` and `theme.__all__` following the wave-a private re-export precedent (import direction remains one-way, acyclic, no behavioral change). Commit `ece4f89` refactor(editor_view): split theme into themes, cells and theme_files |
| e (words + palette/keys) | Completed | 3/3 exit code 0 (pyright `yate/editor_core/` + `yate/editor_term/` zero diagnostics; pytest 6 files `-q` 398 passed / 1 pre-existing skip; measured lines words 82 / buffer 820 / palette 47 / keys 74 / emulator 757) | (pending main-agent commit) | ① The plan-e assertion "buffer.py makes zero internal calls to the word functions and needs no new import" proved false in measurement (4 call sites at buffer.py:578/598/609/625); per the main-agent ruling, adopt Option X: extract words.py as usual and add `from yate.editor_core.words import next_word_start, prev_word_start, word_end` at the top of buffer.py; the criterion is revised to "word_span is zero-coupled with the buffer body + the word functions are stateless pure functions consumed by textobjects/vim/mouse_flows" (plan-e doc updated accordingly); ② emulator.py keeping the `key_to_terminal` re-export import triggered pyright `reportUnusedImport`; changed to the explicit re-export form `from .keys import key_to_terminal as key_to_terminal` to eliminate it (test_terminal_emulator.py's consumer surface needs this re-export, zero behavioral change); ③ Measured lines match the estimate; buffer.py 820 still >800, maintain A11 exemption and update the registration (both rules §三.7 and `SIZE_EXEMPT_FILES` updated in sync). Commit `67e9d9a` refactor(editor_core,editor_term): extract words, palette and keys |
| f (parsing + yaterc_options) | Completed | 3/3 exit code 0 (pyright `yate/editor_lsp/` + `yate/` zero diagnostics; pytest 6 files `-q` 239 passed; measured lines parsing 243 / manager 652 / yaterc_options 669 / yaterc 189). Wave-end prerequisite `pyright yate/ tests/ tools/` also zero diagnostics | (pending main-agent commit) | ① Test pin surfaces not registered in plan-f do exist in measurement: `tests/test_lsp.py:668/684` call `LspManager._parse_diagnostics` as a class attribute directly, and `:873` monkeypatches `LspManager._unwrap_completion` (that patch can only be intercepted when `request_completion` calls via `self._unwrap_completion`); tests/test_lsp.py is not in wave f's exclusive list, so per the master plan §四 "keep thin delegation" contingency: the implementation body is fully moved into `parsing.py`, while manager keeps two forwarding staticmethods `_unwrap_completion` / `_parse_diagnostics` whose call sites go through delegation via `self`; the un-pinned `_parse_completion_item` call site is changed to `parsing.*` (zero test changes); ② manager's forwarding import of `_from_utf16` uses the explicit re-export form `from .parsing import _from_utf16 as _from_utf16` following wave-e precedent to eliminate `reportUnusedImport`; the private functions in parsing / yaterc_options that are imported cross-module are registered in the declaring module's `__all__` to eliminate `reportPrivateUsage` (wave-a precedent); ③ Measured lines parsing 243 / yaterc_options 669 slightly above the estimate ~230/~630 (module docstring and `__all__` overhead), manager 652 / yaterc 189 consistent with the estimate ~630/~200, all four files below the 800 threshold. Commit `c9d2b6f` refactor(editor_lsp,yaterc): extract parsing and yaterc_options |
| Full gate | Completed | Main agent personally verified all green: `pyright yate/ tests/ tools/` zero diagnostics (exit code 0); `pytest tests/test_architecture.py -q` 27 passed; `pytest tests/ -q --cov=yate --cov-fail-under=75` exit code 0 (2045 passed / 9 skipped, coverage 91.44% ≥ 75); smoke test `python -m tools.smoke_test run` 107/107 scenarios, 1286/1286 checks all passed | — | Review agent (code-review-expert) verdict: no blocker / major; 2 minors (rule R4 body and §六 R12 enumeration omitted `yaterc_options.py`, tracking table not backfilled) already fixed; 1 info is a single sporadic failure in `test_app_manual.py` (re-run alone 5×15 all green; pre-existing flaky, no causal link to this branch) |

Backfill discipline: status may only be `待执行 → 执行中 → 已完成` (pending → in progress → completed); "completed" must attach the acceptance command's actual exit code and commit hash; deviations from the plan must state the measured basis in the "deviation record" column. This table corresponds row-by-row with [overview.md §三](big-module-split-plans/overview.md), and both are backfilled in sync.

## VI. Review Log and Outstanding Todo

Review was run in two rounds, both following the `../agents/code-review-expert.md` script + the `../skills/python-code-review/SKILL.md` framework (6 dimensions + three severity levels `[CRITICAL]`/`[WARNING]`/`[SUGGESTION]`):

- **First round** (after all waves a–f committed): no blocker/major; 2 minors (rule R4 body and §六 R12 enumeration omitted `yaterc_options.py`, tracking table not backfilled) fixed in commit `73ba503`.

- **Second round** (full re-review per script, including skill 6-dimension scan of new files + line-by-line migration-fidelity comparison + branch coverage breakdown + smoke test): `Overall: LOOKS GOOD`, no CRITICAL/WARNING; all new modules ≥82% coverage (words/palette/keys/diff_pane/theme/yaterc 100%, lowest `editor_view/cells.py` 82%), no coverage regression. Verdict: mergeable. Main agent's independent re-check: full pytest exit code 0, smoke test 107/107 scenarios / 1286 checks all passed.

Outstanding todo (all `[SUGGESTION]` level, do not block merge; recommend a separate small task after merge):

1. `tests/test_screensaver.py:180` pre-existing timing-sensitive case (`test_parade_keeps_names_distinct_and_sprites_never_overlap`) sporadically fails under coverage-instrumentation load (assertion lower bound 31.3, actually got 27), unrelated to this branch (diff does not touch editor_sprites/screensaver). Recommend fixing the random seed or relaxing the lower-bound assertion to de-flake it. Similar pre-existing flaky: single sporadic failure in `tests/test_app_manual.py` (recorded in first round).

2. The mixin declaration-stub signature in `yate/editor_view/highlighting.py` is a hand-mirrored Textual member (doc/is_mounted/refresh/set_timer/run_worker); when a Textual upgrade changes the signature, stub drift will not auto-alert (the base-class conflict at the composition site would report instead). Recommend adding `highlighting.py` to the same "check this file first on Textual upgrade" list in `keyproto/textual_internals.py` (R12/A2 precedent wording).

Both items are scheduled for fix; the plan and execution log are in §七 (2026-10-09).

## VII. Outstanding Todo Fixes (2026-10-09)

### Fix 1: De-stabilizing two pilot test flakes

- **Root cause 1 (screensaver)**: The real `set_interval(1 / TICKS_PER_SECOND, advance_tick)` in `ScreensaverScreen.on_mount` is still scheduled by the event loop during the test's manual tick driving (more frequently when coverage instrumentation slows the loop), so `_tick_count` leads the test's local `tick`; when the interval spawns a new walker before the test reads the walkers (its `spawn_tick` is greater than the test's local tick), the test calls `walk_x` with a negative tick (the `% travel` at `editor_sprites/render.py:58` wraps negative numbers to the right edge), distorting the position → the gap assertion at `tests/test_screensaver.py:180` false-fails (measured 27 < 31.33).

- **Fix**: `ScreensaverScreen` gains a read-only `tick` property (like `walkers`, a test/telemetry view); the test now samples position via `screen.tick` (the same clock used for retire determination)—an active walker's elapsed is always less than its travel (retire uses the same counter), so `walk_x` never wraps and the spacing invariant strictly holds. The assertion itself is unchanged (observing the "re-run to confirm first, never change the assertion directly" discipline, subagent-workflow §三.3).

- **Root cause 2 (manual search)**: `MarkdownDocScreen._SEARCH_DEBOUNCE_S = 0.12`; the test uses a fixed `pilot.pause(0.15)` leaving only 0.03 s margin, and under coverage instrumentation the debounce flush does not finish in time → state assertion false-fails.

- **Fix**: switch to the file's existing `wait_until` polling helper (the established pattern used by `test_f8_opens_manual_and_esc_closes` in the same file for this kind of issue) to wait for the `"no matches"` / `"type to search"` state transition, replacing the two fixed pauses.

### Fix 2: Textual upgrade mirror-surface note

Add a note in the docstring of `yate/keyproto/textual_internals.py` that the HighlightMixin declaration stub in `yate/editor_view/highlighting.py` (hand-mirrors 5 public widget signatures) is a second mirror surface that must be checked in sync on Textual upgrade (following the R12/A2 "check first on upgrade" precedent wording).

### Acceptance commands

- `pytest tests/test_screensaver.py tests/test_app_manual.py -q` 10 consecutive runs all green;

- Full gate: pyright zero diagnostics + `pytest tests/ -q --cov=yate --cov-fail-under=75` + architecture tests + smoke test (run by the main agent personally).

### Execution Log (backfilled 2026-10-09)

| Item | Status | Measured |
|---|---|---|
| Stability re-run | Completed | `pytest tests/test_screensaver.py tests/test_app_manual.py -q` **10/10 consecutive runs all green** (exit code 0) |
| Full gate | Completed | Main agent personally verified: pyright `yate/ tests/ tools/` zero diagnostics (exit code 0); architecture tests 27 passed; `pytest tests/ -q --cov=yate --cov-fail-under=75` exit code 0 (coverage 91.43% ≥ 75); smoke test 107/107 scenarios / 1286 checks (exit code 0) |
| Commit | Completed | `fix(tests): drive pilot tests off the screensaver clock and poll search debounces` + `docs(keyproto): note highlighting mixin stubs in the upgrade checklist` + this commit |
