# P2 Nice-to-have Fix Plan

> Source: [review.md](../../reviews/2026-09-16-full-review.md) — the 2026-09-16 review's
> Nice-to-have section (items still present after the 2026-09-23 re-check). All are
> nice-to-haves and do not block release; clean them up in passing, no separate scheduling.
> **Implementation status (2026-09-25): all 29 items booked — wave one 14 items + wave two
> 12 items (✅ in the table); the three decision gates have been settled: N18 option ①
> landed (✅), N8 suspended with note (⏸), N30 landed on 2026-09-26 per the refactoring
> plan (✅, see below).**
>
> **2026-09-24 status re-check**: the original N1–N17 were verified one by one against the
> current code — **all still present** (line numbers corrected to current state); low-impact
> items still unfixed from review.md's 2026-09-23 / 2026-09-24 review sections were added
> as **N18–N31**. Fixed items (e.g. missing e2e git tests) are marked [x] in review.md.
> Numbers N9 / N11 / N12 were skipped during registration (no corresponding items), not omissions.
>
> Unified gates, same as [P0](code-review-fix-critical-plan-a.md) (pyright zero diagnostics,
> pytest all green, **smoke `python -m tools.smoke_test run --fail-only` all green** —
> must run at every batch wrap-up; pure-comment / pure-documentation items are no exception
> and are verified with the batch).

| # | Item | Location | Strategy | Test |
|---|---|---|---|---|
| N1 ✅ | Saving always LF, ignoring original/platform EOLs | [document.py:50-61](../../../yate/editor_core/document.py) | On open record the dominant original EOL (crlf/lf/cr), write it back on save; default remains LF. Only applies to existing files; new files are always LF | crlf file round-trip asserting EOL unchanged |
| N2 ✅ | config tokenizer overlapping tokens | [regex_backend.py:651-677](../../../yate/editor_syntax/regex_backend.py) | Each `finditer` emits independently; change to sort by start and for overlapping spans take the earlier one (or merge into a single alternation scan) | `"true1"` / number-in-string cases assert no double highlighting |
| N3 ✅ | Missing-symbol error lacks context | [ts_backend/languages.py:249-255](../../../yate/editor_syntax/ts_backend/languages.py) | Wrap `getattr(dll, symbol)` in try, `raise RuntimeError(f"{library_path} lacks entry point {symbol!r} ...") from e` (the `_FAILED` cache already prevents repeats) | monkeypatch a fake dll missing the symbol, assert the error message contains path and symbol name |
| N4 ✅ | `_to_char` byte-offset boundary lacks comment | [ts_backend/backend.py:127-133](../../../yate/editor_syntax/ts_backend/backend.py) | Pure comment addition: explain that mid-UTF-8-multibyte offsets are dropped via `errors="ignore"` and map to the character's first column | none (comment) |
| N5 ✅ | Outdent uses tab_width instead of the previous tab stop | [buffer.py:510-535](../../../yate/editor_core/buffer.py) | For space lines compute `rrem = removed % tab_width`, `removed - (rrem or tab_width)` to align to the previous stop; whole-Tab stripping kept | 3-space indent + tab_width=4 → removes 3; 8 spaces → removes 4 |
| N6 ✅ | `replace_current` can be simplified with `replace_range` | [search.py:102-116](../../../yate/editor_core/search.py) | Internally call `replace_range(buffer, match_span, replacement)`, delete the duplicated implementation | existing replace cases all green |
| N7 ✅ | `_soft_reset` (ESC c) doesn't leave the alternate screen | [emulator.py:387-397](../../../yate/editor_term/emulator.py) | Add `self._exit_alt_screen()` (or equivalent state reset), aligning with xterm RIS partial semantics | after writing `ESC c` assert alt_screen is False |
| N8 ✅ | ctrl+digit uses kitty CSI-u | [base.py:118-121](../../../yate/keymaps/base.py) | **Landed (2026-09-26)**: keep kitty binding + bilingual doc note on terminal requirements and alternative paths; the `ctrl+/` same-family naming-drift issue was fixed along with [keybinding-fix-wt](../keybinding-fix-wt/overview.md) | 255 targeted / 1354 full passed (2026-09-28 verification correction: full is now 1354, originally 1228), pyright 0 |
| N10 ✅ | `cycle_tab` no-op loop | [editor.py:489-493](../../../yate/editor.py) | With a single tab make it a silent no-op without notice (or keep the notice but verbose only); leaning silent no-op | pressing repeatedly with a single tab asserts no message, no exception |
| N13 ✅ | smoke tool itself untested | [tools/smoke_test/](../../../tools/smoke_test/) | Add `tests/test_smoke_tool.py` for the pure-function parts (scenario parsing, report rendering, `extract_svg_rows`); the harness end-to-end is not tested (the smoke itself is the verification) | new test file |
| N14 ✅ | SVG extraction regex depends on the Textual version | [harness.py:130](../../../tools/smoke_test/harness.py) | On extraction failure give a clear error and print the SVG header fragment (diagnose version drift); tighten the regex to the currently measured format and record the adapted Textual version in a comment | feed old/new SVG samples and assert behavior |
| N15 ✅ | Single-scenario execution has no overall timeout | [tools/smoke_test/](../../../tools/smoke_test/) | Harness uses `asyncio.wait_for(scenario, timeout=per_scenario)` (default 60s, tunable via `--timeout`); on timeout record failed and continue | an artificially hanging scenario asserts the timeout works |
| N16 ✅ | `check_commit_pushed` only supports gitee | [gitee.py:62-72](../../../tools/changelog/gitee.py) | When other hosts return `None` the caller outputs "cannot verify, skip gate" instead of failing; github can be implemented isomorphically via `api.github.com` | unit test host dispatch |
| N17 ✅ | `strip_unreleased` boundary untested | [render.py:89-108](../../../tools/changelog/render.py) | Add cases: only an Unreleased section, empty Unreleased, Unreleased at the end | 3 new unit tests |
| N18 ✅ | action `quit` unreachable from UI after registration (redundant registration, Low) | [vsc.py:87](../../../yate/keymaps/vsc.py) | Three options: ① change `YateApp.action_quit` to call `editor.execute_action("quit")`; ② keep the same-named action in the palette; ③ delete the redundant vsc `<ctrl+q>` binding. Leaning ① (keeps palette dedup semantics) | smoke `quit_action_dispatch` already covers reachability |
| N19 ✅ | After the terminal panel takes focus, keys can't return focus to the editor | [terminal.py:193-204](../../../yate/editor_view/terminal.py) | Besides `TOGGLE_KEYS` let `ctrl+1` through (`focus_editor`); `Esc` pending confirmation whether the shell depends on it | smoke asserts that when the terminal has focus `ctrl+1` refocuses the editor |
| N20 ✅ | visual mode `gg` never jumps (dead code) | [vim.py:240-245](../../../yate/keymaps/vim.py) | `pending` is always empty and `"g"` ∈ the motion table, so the second branch is unreachable; delete the dead branch or fix the condition to make it reachable | `gg` jump case in visual (if support is decided) |
| N21 ✅ | `if key == "o": pass` dead code | [vim.py:372-373](../../../yate/keymaps/vim.py) | Delete | existing vim cases all green |
| N22 ✅ | `score += 0  # consecutive: best` dead statement | [palette.py:58-59](../../../yate/editor_view/palette.py) | Delete | existing palette cases all green |
| N23 ✅ | `add_binding` overwrites `_index` but the old binding lingers (help shows duplicates) | [keymaps/base.py:229-240](../../../yate/keymaps/base.py) | On overwrite remove the old entry with the same raw key from the `bindings` list | after repeated `add_binding` with the same key assert the modals help shows only one entry |
| N24 ✅ | `PromptBar.on_cancel` falls into Textual's `on_*` reflection namespace | [commandline.py:213](../../../yate/editor_view/commandline.py) | Rename the instance attribute to `cancel_hook` (currently no conflicting message, pure naming hazard) | existing prompt cases all green |
| N25 ✅ | Two unrelated types with the same name `Action` | [base.py:160](../../../yate/keymaps/base.py) / [registries.py:26](../../../yate/registries.py) | Rename the callable alias to `ActionFunc` so extension authors are less confused | pyright all green + extension docs synced |
| N26 ✅ | `handle_key` docstring "every check is pure" is inaccurate | [editor.py:529-535](../../../yate/editor.py) | Fix the wording (`try_window_prefix` mutates `_window_pending`, the popup branch executes `accept_completion`) | none (comment) |
| N27 ✅ | Internal import group not alphabetized | [extensions.py:49-53](../../../yate/services/extensions.py) | Sort | none |
| N28 ✅ | trust.py uses `Path \| None` throughout | [trust.py:27,50,71](../../../yate/services/trust.py) | Unify to `Optional[X]` (same kind as the explorer item, can be fixed together) | pyright all green |
| N29 ✅ | harness rewritten lines keep `# type: ignore` without reason comments | [harness.py:274-283](../../../tools/smoke_test/harness.py) | Add reason comments to archive the exemptions (tool code, if part of the established exemptions) | none (comment) |
| N30 ✅ | L0 config lazily imports L2 `editor_view.theme` (layering debt) | [config.py](../../../yate/config.py) | **Landed (2026-09-26)**: injection-callback scheme — `load_config` gains keyword-only `register_theme` / `load_theme_paths` (PEP 695 aliases); L4 `cli.py` injects the same-named functions; default `None` means headless. `config.py` absorbs `UI_FREE_FILES` (verified negatively); registered in R4 / §four interaction table / §six. Plan comparison and measurements: [theme-layer-refactor-plans](../theme-layer-refactor-plans/overview.md) | architecture tests 20 passed (2026-09-28 verification correction: 20 cases now; the original 13 was measured at landing) + pyright whole-repo 0 ✅ |
| N31 ✅ | `warn()` degrades to stdout when `sys.stderr` is None | [logs.py:85-87](../../../yate/logs.py) | `if sys.stderr is not None:` before print — silently drop when stderr is unavailable, consistent with the docstring "Never raises" | monkeypatch `sys.stderr = None` assert no raise and no stdout write |
| N32 ✅ | subject field may contain an embedded separator (theoretical Low) | tools/changelog/gitdata.py | body keeps stray separators via maxsplit, the subject field itself is unprotected; either solidify the behavior per implementation or add an assertion/doc note (added in the 2026-09-25 re-check — the only unregistered item from review.md's 2026-09-16 Suggestion section) | existing changelog tests all green |

## Implementation status and remaining handling (updated after wave-two wrap-up, 2026-09-25)

- **Wave one completed 14 items (✅ in the table)**: N1–N7 (SP1/SP2/SP3), N13–N17 + N29 + N32 (SP4).
- **Wave two completed 12 items (✅ in the table)**: N20/N21/N23/N25 (SP5), N10/N19/N22/N24/N26 (SP6),
  N27/N28/N31 (SP7). Gate measurements (one round at each wave's wrap-up, same numbers):
  pyright whole-repo 0 diagnostics; pytest full run all green (7 pre-existing POSIX skips);
  smoke **87/87 scenarios · 907/907 checks · exit 0**
  (after the wrap-up batch added `terminal_focus_editor` it became 88/88 · 917/917, see below).
  Item-by-item evidence in review.md's corresponding ✅ notes [review.md](../../reviews/2026-09-16-full-review.md).
- **N1 behavior change awaiting manual user confirmation**: CRLF files keep CRLF after save
  (no longer forced to LF) — please edit and save once on a real CRLF file to confirm;
  low-cost rollback available if unsatisfactory (single point at `Document.eol`).
- **Wave-two calibrations**: N10's anchor is `session.docs` (the plan wrote `tabs`; the actual
  attribute name is `docs`); the existing case `test_cycle_tab_with_one_tab_warns` was
  rewritten per the new behavior as a silent no-op guard; the N19 smoke scenario was not
  added (`tools/smoke_test/scenarios/` is outside SP6's exclusive domain); the pilot case
  covers the same assertion, and the smoke scenario was added at the wrap-up batch (below);
  N22's dead statement was equivalently rewritten via the `penalty` variable (deleting
  outright would change the consecutive branch semantics); N25 re-check strengthened —
  the `docs/` directory doesn't exist (the plan recorded it as "zero references"),
  `keymaps/__init__` doesn't re-export, so the rename converged to the single base.py file;
  N27's sort scope widened to alphabetical order of the whole group (moving only
  `registries` would leave `trust`/`shell` secondarily unordered); N28's measured line
  numbers are 45/68/115 (anchors 27/50/71 were the pre-P1 old numbers).
- **Decision gates settled (2026-09-25)**:
  - **N18 → option ① landed**: `YateApp.action_quit` now calls
    `editor.execute_action("quit")` ([app.py](../../../yate/app.py)); ctrl+q, the palette,
    and extensions share one registry entry; the two quit smoke scenarios' docstrings
    updated in sync; guard `test_ctrl_q_routes_through_the_registered_quit_action`
    (a spy re-registers `quit`, proving the key path goes through the registry).
    Gates: pyright whole-repo 0 diagnostics, pytest all green (1 pre-existing timing flake
    re-run individually ×3 all green), smoke 87/87 · 907/907 · exit 0.
  - **N8 → landed (✅, 2026-09-26, branch `issues/keybinding-fix-wt`)**: IKH1RA
    (Windows Terminal keybinding failures) closed with the keybinding-fix plans —
    `ctrl+/` (`\x1f`→Textual `ctrl+underscore` naming drift) fixed via a `keys.py`
    `_CTRL_PUNCT` entry (all platforms); `ctrl+1` keeps the kitty CSI-u binding, with a
    bilingual manual/README note "kitty/CSI-u terminals only" + alternative paths.
    Measured: Textual 8.2.8 XTermParser maps `\x1f` to `ctrl+underscore`; WT/conhost lack
    the kitty protocol and Textual's win32 driver doesn't read modifier state, so
    `ctrl+1` is physically unreachable; a thorough fix requires a custom input channel
    (`win-keybinding-plan.md` option B, scheduled separately).
    See [keybinding-fix-wt](../keybinding-fix-wt/overview.md) and
    [wt-keybinding-fix-plan.md](../wt-keybinding-fix-plan.md); N19's `FOCUS_EDITOR_KEY`
    single-point constant will be handled with option B as well.
    Gates: 255 targeted / 1354 full passed (2026-09-28 verification correction: full is now 1354), pyright 0 diagnostics.
  - **N30 → landed (✅, 2026-09-26)**: settled on **injected callbacks** per the original
    "choose one of two" strategy and implemented as its own initiative;
    plan comparison, the 19-step breakdown, and gate measurements are in
    [theme-layer-refactor-plans](../theme-layer-refactor-plans/overview.md) (branch `issues/refine-arch`).
- **Wrap-up batch (2026-09-25, clearing the registered items)**: ① the N19 smoke scenario
  `terminal_focus_editor` added ([integration.py](../../../tools/smoke_test/scenarios/integration.py)):
  the in-memory fake PTY doesn't start a real shell, hence not marked `slow`; asserts focus
  returns to the editor + `ctrl+1` bytes never enter the shell stream);
  ② `Reporter.summary`'s "scenarios passed" numerator excludes error scenarios (aligning
  with the cli exit-code semantics; guard `test_summary_counts_errored_scenario_as_not_passed`);
  ③ `commandline.py` `active_mode` changed to `Optional[str]`; ④ `terminal.py` `start()`'s
  two `Any`s get `# noqa: Any` reason comments. Incidental: 3 timing-sensitive pilot cases
  hardened under full load (manual_search waits for layout, palette waits for input focus,
  f8 worker timeout relaxed to 15s; before hardening 3 failures across 5 full runs,
  always green alone; root cause was keys/search arriving before layout or focus; after
  hardening two consecutive full runs all green).
  Wrap-up gates: pyright whole-repo 0 diagnostics, pytest two consecutive full runs all
  green, smoke **89/89 scenarios · (2026-09-28 verification correction: now 89/89·932/932; original text 88/88·917/917)
  932/932 checks · exit 0**.
- **Wave-one calibrations**: N16's caller `tools/changelog/cli.py` was added to SP4's
  authorization after the main agent's measurement (the `pushed_flags` call site is at
  cli.py:133); N15's real landing spot is harness.py (testsuite.py only re-exports);
  N14 did an old-vs-new regex equivalence check before tightening; N29 was resolved by
  elimination (cast + direct deletion, 7 ignores cleared to zero) rather than archived in
  comments; **N25's blast radius was verified narrower** — `keymaps/__init__` doesn't
  re-export `Action` and `docs/` has zero references, so the rename converged to the
  single base.py file with no extension doc sync needed.
