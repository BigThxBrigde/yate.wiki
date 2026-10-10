# big-module-split Plan (issue IKK5F7)



Source: <https://gitee.com/jermaine/yate/issues/IKK5F7> (ENHANCE - large module split).

Branch `ref/big-module-split`, worktree `../yate-big-module-split` (independent `.venv` self-verified).

Sub-plan overview: [`.trae/documents/big-module-split-plans/overview.md`](big-module-split-plans/overview.md).



## I. Goals and Non-Goals



### Goals



1. Split `yate/editor_syntax/regex_backend.py` (measured 1225 lines): extract the language definitions

   (`LangSpec`, lexicon, registry, built-in language registration) into the new module

   `yate/editor_syntax/regex_langdefs.py` (user-named); `regex_backend.py` keeps only

   the regex construction and tokenizer engine. Both files drop below 800 lines.

2. Split the remaining splittable modules wave-by-wave per sub-plans b–f (each wave an independent commit + acceptance command).

3. Land the rules side: add `test_source_files_within_size_threshold` guard to `tests/test_architecture.py`

   (>800 lines must be registered for exemption);

   simultaneously calibrate `architecture-boundaries.md` §三.7 line counts and exemption list

   (waves b–f shrink the list as each split completes, see each sub-plan's "Rules-side sync" section).



### Non-Goals



- Splitting of `keymaps/vim.py` and `yate/editor.py` (§二 argues for maintaining exemption).

- Architecture layering changes: all splits are same-package/same-layer internal divisions, changing no dependency direction.



### Module Disposition Summary



> **Line-count convention**: The "measured" column in this table uses the **including blank lines** convention (PowerShell

> `Get-Content <file> | Measure-Object -Line`, equivalent to `.Count`, 2026-10-08

> worktree HEAD ab820d4). The issue's original line counts use the **excluding blank lines** convention (e.g.

> regex_backend 1097), and the two sets of numbers must not be mixed; the issue's listed `config.py: 924` is

> outdated — after the A9 split (loader migrated into `yaterc.py`) it measures 330 lines and no longer exceeds the threshold.



| File | Measured | Disposition | Wave | Post-split estimate |
|---|---|---|---|---|
| `editor_syntax/regex_backend.py` | 1225 | Split → `regex_langdefs.py` | a | ~490 / ~780 |
| `editor_view/diffview.py` | 1035 | Split → `diff_pane.py` | b | ~600 / ~490 |
| `editor_view/editor.py` | 1007 | Split → `highlighting.py` + `welcome.py` | c | ~680 / ~300 / ~115 |
| `keymaps/vim.py` | 1117 | **Maintain exemption** (see §二) | — | 1117 |
| `editor.py` | 933 | **Maintain exemption** (see §二) | — | 933 |
| `editor_core/buffer.py` | 888 | Extract word motion → `words.py` | e | ~822 (still exempt) / ~85 |
| `editor_term/emulator.py` | 861 | Split → `palette.py` + `keys.py` | e | ~775 / ~50 / ~80 |
| `editor_lsp/manager.py` | 833 | Split parsing → `parsing.py` | f | ~630 / ~230 |
| `editor_view/theme.py` | 805 | Split → `themes.py` + `cells.py` + `theme_files.py` | d | ~140 / ~500 / ~80 / ~75 |
| `yaterc.py` | 803 | Split → `yaterc_options.py` | f | ~200 / ~630 |



## II. Files Maintaining Exemption (Rejection Rationale, All Verified by Measurement)



- **`keymaps/vim.py` (1117)**: The module docstring can be summarized in one sentence; all responsibility blocks

  are intertwined via 9 chord state fields on `self` (NORMAL dispatch spans 9 blocks, VISUAL and

  NORMAL share register state, count semantics scattered across three places), so there is no "responsibility block

  with no cross-references" — failing the A11 split criterion. The only loosely-coupled candidate (build_bindings + category constants, ~97 lines)

  would leave vim.py still ~1020 lines after extraction, offering no path to the threshold, pure churn. The clipboard bridge is also

  pinned by `tests/test_vim_keymap.py:1458` monkeypatch. → Maintain exemption and update the registered line count.

- **`yate/editor.py` (933)**: The constructor/factory group ~243 lines is a direct product of the process module's explicit-construction-injection discipline

  (order-sensitive, comments record the dependency chain); the Editor class core ~500 lines is the only

  L3 App handle holder / capability dispatch point in the whole repo, with methods all being 3–15 line thin verbs; 6 responsibilities have already

  migrated to flows/* (docstring annotated "Extracted from yate.editor"). The only candidate

  `theme_flows.py` would migrate only ~78 lines, and would trigger a new R11 `UI_FROZEN_FILES` registration +

  commands.py apply-mapping changes, cost > benefit. → Maintain exemption and update the registered line count.



## III. Wave Scheduling (Sub-plans under big-module-split-plans/)



| Wave | Sub-plan | Content | Touch surface |
|---|---|---|---|
| a | [big-module-split-regex-langdefs-plan-a.md](big-module-split-plans/big-module-split-regex-langdefs-plan-a.md) | regex_langdefs extraction + line-count guard + rules calibration | editor_syntax, tests, .trae/rules |
| b | [big-module-split-diff-pane-plan-b.md](big-module-split-plans/big-module-split-diff-pane-plan-b.md) | diffview → diff_pane | editor_view, 3 tests, tools |
| c | [big-module-split-view-highlight-plan-c.md](big-module-split-plans/big-module-split-view-highlight-plan-c.md) | editor_view/editor → highlighting + welcome | editor_view, 1 test |
| d | [big-module-split-theme-registry-plan-d.md](big-module-split-plans/big-module-split-theme-registry-plan-d.md) | theme → themes/cells/theme_files (facade) | editor_view (40+ references unchanged) |
| e | [big-module-split-leaf-extracts-plan-e.md](big-module-split-plans/big-module-split-leaf-extracts-plan-e.md) | buffer→words; emulator→palette/keys | editor_core, editor_term, keymaps, flows, tests |
| f | [big-module-split-lsp-yaterc-plan-f.md](big-module-split-plans/big-module-split-lsp-yaterc-plan-f.md) | manager→parsing; yaterc→yaterc_options | editor_lsp, yaterc, tests |



**Scheduling discipline (hard)**:



- **Wave a goes first**: b–f depend on a's landed line-count guard and full exemption list.

- **b–f must be serial, not parallel**: product source files do not overlap across waves, but each wave modifies

  `tests/test_architecture.py` (exemption set shrinks wave by wave) and

  `.trae/rules/architecture-boundaries.md` §三.7 (exemption list shrinks) — two shared

  files; overlapping files means they cannot be parallel. The next wave begins only after all acceptance commands of the previous wave exit with code 0.

- Each wave ends by running that wave's sub-plan listed acceptance commands; after all waves, run the unified full gate

  (pyright + pytest + architecture tests + coverage, command in plan f's final section).



See [big-module-split-plans/overview.md](big-module-split-plans/overview.md) for the dependency graph and execution-status tracking table.



## IV. Risks and Rollback



| Risk | Mitigation |
|---|---|
| Circular import | Each sub-plan explicitly declares the import direction and verifies it is one-way |
| Test monkeypatch on private name失效 | Each sub-plan registers the patch surface one by one (e.g. `_tokenize_with_states`, `_welcome_lines`, `CHANGE_DEBOUNCE_S`, `copy_text`) and synchronously changes the patch target or keeps a thin delegate |
| Architecture guard whitelist (UI_FROZEN_FILES / UI_FREE_FILES) drift | Each sub-plan lists the judgment of what needs / need not be registered |
| Shared guard file causing parallel conflict | b–f forced serial (§三), each wave exclusively owns the modification window for `tests/test_architecture.py` and rules §三.7 |
| Rollback | Each wave an independent commit, `git revert` to roll back a single commit |



## V. Execution Log (backfilled, isomorphic to overview.md §三 status tracking table)



| Wave | Status | Acceptance command exit code | Commit (hash/note) | Deviation record |
|---|---|---|---|---|
| a (regex_langdefs + line-count guard) | Completed | 4/4 exit code 0 (pyright `yate/editor_syntax/` zero diagnostics; pytest 5 files `-q` passed, 1 py-tree-sitter optional dependency pre-existing skip; `available_filetypes()` probe = 72, consistent with HEAD baseline; measured lines regex_langdefs 794 / regex_backend 500) | `074ed7d` refactor(editor_syntax): extract regex_langdefs from regex_backend | Measured lines 794/500, slightly above estimate ~780/~490 (includes module docstring and `__all__` overhead), both within threshold. Private registry re-export needed to satisfy pyright zero diagnostics: besides `regex_backend.__all__`, the declaring module `regex_langdefs.__all__` must also register `_LANGUAGES` / `_NAME_TO_KEY` (otherwise `reportPrivateUsage` errors); import direction remains one-way, no behavioral change |
| b (diffview → diff_pane) | Completed | 3/3 exit code 0 (pyright `yate/editor_view/` zero diagnostics; pytest 4 files `-q` 96 passed; measured lines diff_pane 475 / diffview 581). Pre-wave-end `pyright yate/ tests/ tools/` separately tested zero diagnostics | `966a686` refactor(editor_view): extract diff_pane from diffview | Measured lines 475/581, consistent with estimate ~490/~600 (diff_pane made no log calls during migration, did not introduce `yate.logs` dependency; import surface consistent with plan-b dependency list) |
| c (editor_view/editor split) | Completed | 3/3 exit code 0 (pyright `yate/editor_view/` zero diagnostics; pytest 4 files `-q` 41 passed; measured lines highlighting 416 / welcome 128 / editor 599). Pre-wave-end `pyright yate/ tests/ tools/` separately tested zero diagnostics | (pending main-agent commit) | highlighting.py measured 416 lines, above estimate ~300: `HighlightMixin` became a pure mixin (not inheriting Widget) — the dual base classes `EditorView(ScrollView, HighlightMixin)` would split Textual's internal `scroll_to` signature (`ScrollView.scroll_to` lacks `release_anchor`) and expose it as a pyright base-class conflict, so the mixin mirrors the 4 Widget members it uses via pure declaration stubs (doc/is_mounted/refresh/set_timer/run_worker, ~55 lines; at runtime Widget's real members come first in MRO, stubs never take effect); `EditorView.doc` accordingly adds `@override`. On the welcome side, `_WelcomeRow` is registered via `__all__` for editor.py's caching annotation import (following the wave-a private re-export precedent). editor.py measured 599 below estimate ~680. Commit `7e32bcc` refactor(editor_view): extract highlighting and welcome from editor_view |
| d (theme split) | Completed | 4/4 exit code 0 (pyright `yate/editor_view/` zero diagnostics; pytest `test_theme_palettes.py`+`test_config.py` `-q` all 134 pass; facade probe `from yate.editor_view.theme import THEMES, active, set_theme, cell_len` → `len(THEMES)=8`; measured lines themes 575 / cells 98 / theme_files 102 / theme 182). Pre-wave-end `pyright yate/ tests/ tools/` separately tested zero diagnostics | (pending main-agent commit) | Measured lines 575/98/102/182 above estimate ~500/~80/~75/~140: the gap comes from the three new modules' module docstrings and `__all__`, plus theme facade's re-export import section + `__all__` (~40 lines); all four files far below the 800 threshold. One on-record necessary handling: `tests/test_theme_palettes.py:191/261` uses the loader namespace via `theme._theme_namespace()`, and that test file is not in wave d's exclusive list; to preserve the "zero external import change" invariant, per the wave-a private re-export precedent `_theme_namespace` is registered in `theme_files.__all__` and `theme.__all__` (import direction still one-way acyclic, no behavioral change). Commit `ece4f89` refactor(editor_view): split theme into themes, cells and theme_files |
| e (words + palette/keys) | Completed | 3/3 exit code 0 (pyright `yate/editor_core/` + `yate/editor_term/` zero diagnostics; pytest 6 files `-q` 398 passed / 1 pre-existing skip; measured lines words 82 / buffer 820 / palette 47 / keys 74 / emulator 757) | (pending main-agent commit) | ① Plan-e's assertion "buffer.py makes zero internal calls to word functions, needs no new import" measured false (buffer.py:578/598/609/625, 4 call sites), adopted option X per main-agent ruling: split out words.py as usual and add `from yate.editor_core.words import next_word_start, prev_word_start, word_end` at buffer.py's top; criterion corrected to "word_span has zero coupling with buffer body + word functions are stateless pure functions, consumed by textobjects/vim/mouse_flows" (plan-e doc synced); ② emulator.py kept `key_to_terminal` re-export import triggering pyright `reportUnusedImport`, changed to explicit re-export form `from .keys import key_to_terminal as key_to_terminal` to eliminate (test_terminal_emulator.py consumes the re-export, zero behavioral change); ③ measured lines consistent with estimate, buffer.py 820 still >800 maintains A11 exemption and updates registration (rules §三.7 and `SIZE_EXEMPT_FILES` synced in both places). Commit `67e9d9a` refactor(editor_core,editor_term): extract words, palette and keys |
| f (parsing + yaterc_options) | Completed | 3/3 exit code 0 (pyright `yate/editor_lsp/` + `yate/` zero diagnostics; pytest 6 files `-q` 239 passed; measured lines parsing 243 / manager 652 / yaterc_options 669 / yaterc 189). Pre-wave-end `pyright yate/ tests/ tools/` separately tested zero diagnostics | (pending main-agent commit) | ① Test patch surfaces not registered in plan-f measured present: `tests/test_lsp.py:668/684` directly call `LspManager._parse_diagnostics` class attribute, `:873` monkeypatches `LspManager._unwrap_completion` (this patch only intercepts when `request_completion` calls via `self._unwrap_completion`); tests/test_lsp.py not in wave f's exclusive list, handled per master plan §四 "keep thin delegate" contingency — implementation body all migrated to `parsing.py`, manager keeps `_unwrap_completion` / `_parse_diagnostics` two forwarding staticmethods and call sites go through `self` for delegation, `_parse_completion_item` call site with no test pin changed to `parsing.*` (zero test change); ② manager's forwarding import of `_from_utf16` per wave-e precedent uses `from .parsing import _from_utf16 as _from_utf16` explicit re-export form to kill `reportUnusedImport`; parsing / yaterc_options private functions imported cross-module registered in declaring module's `__all__` to kill `reportPrivateUsage` (wave-a precedent); ③ measured lines parsing 243 / yaterc_options 669 slightly above estimate ~230/~630 (module docstring and `__all__` overhead), manager 652 / yaterc 189 consistent with estimate ~630/~200, all four files below 800 threshold. Commit `c9d2b6f` refactor(editor_lsp,yaterc): extract parsing and yaterc_options |
| Full gate | Completed | Main-agent personally tested all green: `pyright yate/ tests/ tools/` zero diagnostics (exit code 0); `pytest tests/test_architecture.py -q` 27 passed; `pytest tests/ -q --cov=yate --cov-fail-under=75` exit code 0 (2045 passed / 9 skipped, coverage 91.44% ≥ 75); smoke `python -m tools.smoke_test run` 107/107 scenarios, 1286/1286 checks all passed | — | Review agent (code-review-expert) conclusion: no blocker / major; 2 minor (rule R4 body and §六 R12 enum missing `yaterc_options.py`, tracking table not backfilled) already fixed; 1 info is `test_app_manual.py` single-point intermittent (re-ran 5×15 all green separately, pre-existing flaky, no causal relation to this branch) |



Backfill discipline: status only allows `pending → in-progress → completed`; "completed" must attach the acceptance command's

actual exit code and commit hash; deviations from plan must be written in the "Deviation record" column with measured evidence. This table corresponds row-by-row with

[overview.md §三](big-module-split-plans/overview.md), both backfilled synchronously.



## VI. Review Log and Outstanding TODOs



Review ran two rounds, both per the `../agents/code-review-expert.md` script + `../skills/python-code-review/SKILL.md`

framework (6 dimensions + `[CRITICAL]`/`[WARNING]`/`[SUGGESTION]` three-level grading):



- **First round** (after all waves a–f committed): no blocker/major; 2 minor (rule R4 body and

  §六 R12 enum missing `yaterc_options.py`, tracking table not backfilled) fixed with commit `73ba503`.

- **Second round** (full re-review per script, including skill 6-dimension scan of new files + migration-fidelity line-by-line diff +

  branch coverage detail + smoke): `Overall: LOOKS GOOD`, no CRITICAL/WARNING;

  new module coverage all ≥82% (words/palette/keys/diff_pane/theme/yaterc 100%,

  lowest `editor_view/cells.py` 82%), no coverage regression. Conclusion: mergeable.

  Main-agent independent re-review: full pytest exit code 0, smoke 107/107 scenarios / 1286 checks all passed.



Outstanding TODOs (all `[SUGGESTION]` level, non-blocking for merge, suggested as separate small tasks after merge):



1. `tests/test_screensaver.py:180` pre-existing timing-sensitive case (`test_parade_keeps_names_distinct_and_sprites_never_overlap`)

   intermittently fails under coverage-instrumentation load (assertion lower bound 31.3, got 27), unrelated to this branch

   (diff did not touch editor_sprites/screensaver). Suggest fixing flakiness by pinning the random seed or relaxing the lower-bound assertion.

   Similar pre-existing flaky: `tests/test_app_manual.py` single-point intermittent (first-round measured record).

2. `yate/editor_view/highlighting.py`'s mixin declaration stub signatures are hand-mirrored from Textual members

   (doc/is_mounted/refresh/set_timer/run_worker); when a Textual upgrade changes a signature the stub drift won't auto-alert

   (the base-class conflict at the composition site would instead alert). Suggest adding `highlighting.py` to the same

   "check this file first when upgrading Textual" list in `keyproto/textual_internals.py` (R12/A2 precedent wording).



Both items are already filed for fix; plan and execution log see §七 (2026-10-09).



## VII. Outstanding TODO Fixes (2026-10-09)



### Fix 1: De-stabilize two pilot test intermittencies



- **Root cause 1 (screensaver)**: `ScreensaverScreen.on_mount`'s real

  `set_interval(1 / TICKS_PER_SECOND, advance_tick)` is still scheduled by the event loop during the test's manual tick driving

  (more frequent when coverage instrumentation slows the loop), so `_tick_count` gets ahead of the test's local

  `tick`; when the interval spawns a new walker before the test reads the walkers (its `spawn_tick`

  greater than the test's local tick), the test calls `walk_x` with a negative tick

  (`editor_sprites/render.py:58`'s `% travel` wraps negative numbers to the right edge), distorting position

  → `tests/test_screensaver.py:180` gap assertion false positive (measured 27 < 31.33).

- **Fix**: `ScreensaverScreen` gains a read-only `tick` property (same as `walkers`, a test/telemetry view); the test samples position via `screen.tick`

  (the same clock used for retire judgment) — an active walker's elapsed is always less than its travel (retire uses the same counter),

  `walk_x` never wraps, the spacing invariant strictly holds. The assertion itself is unchanged (obeying the

  "re-run to confirm first, never change the assertion directly" discipline, subagent-workflow §三.3).

- **Root cause 2 (manual search)**: `MarkdownDocScreen._SEARCH_DEBOUNCE_S = 0.12`,

  the test uses a fixed `pilot.pause(0.15)` leaving only 0.03 s margin; under coverage instrumentation the debounce

  flush doesn't finish in time → status assertion false positive.

- **Fix**: switch to this file's existing `wait_until` polling helper (same file's

  `test_f8_opens_manual_and_esc_closes` etc. established pattern for handling the same class of problem) to wait for

  the `"no matches"` / `"type to search"` status flip, replacing the two fixed pauses.



### Fix 2: Textual Upgrade Mirror-surface Note



`yate/keyproto/textual_internals.py` docstring adds a note that

`yate/editor_view/highlighting.py`'s HighlightMixin declaration stubs (hand-mirroring 5

public widget signatures) are the second mirror surface to check in sync when upgrading Textual

(following the R12/A2 "check first on upgrade" precedent wording).



### Acceptance Commands



- `pytest tests/test_screensaver.py tests/test_app_manual.py -q` 10 consecutive runs all green;

- Full gate: pyright zero diagnostics + `pytest tests/ -q --cov=yate --cov-fail-under=75`

  + architecture tests + smoke (run by main agent personally).



### Execution Log (backfilled 2026-10-09)



| Item | Status | Measured |
|---|---|---|
| Stability re-run | Completed | `pytest tests/test_screensaver.py tests/test_app_manual.py -q` **10/10 consecutive runs all green** (exit code 0) |
| Full gate | Completed | Main-agent personally tested: pyright `yate/ tests/ tools/` zero diagnostics (exit code 0); architecture tests 27 passed; `pytest tests/ -q --cov=yate --cov-fail-under=75` exit code 0 (coverage 91.43% ≥ 75); smoke 107/107 scenarios / 1286 checks (exit code 0) |
| Commit | Completed | `fix(tests): drive pilot tests off the screensaver clock and poll search debounces` + `docs(keyproto): note highlighting mixin stubs in the upgrade checklist` + this commit |
