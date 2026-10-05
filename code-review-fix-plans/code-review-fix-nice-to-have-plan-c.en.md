# P2 Nice-to-have Fix Plan

> **Implementation status**: ✅ Implemented — 2026-10-05 full audit: document self-description is consistent with code artifacts.

> (entries that still remain). All are nice-to-haves, non-blocking for release; just clean up opportunistically, no separate scheduling.

> **Implementation status (2026-09-25)**: all 29 items accounted for — wave one 14 items + wave two 12 items (✅ in table),

> three decision gates resolved: N18 chose option ① and is implemented (✅), N8 suspended with note (⏸),

> N30 implemented per the refactoring plan on 2026-09-26 (✅, see below).**

>

> **2026-09-24 status review**: original N1–N17 checked line-by-line against current code, **all still present** (line numbers corrected to current state); additionally, low-impact items still unfixed from each review section in review.md dated 2026-09-23 / 2026-09-24

> were added as **N18–N31**. Fixed items (e.g., missing e2e git test) see the corresponding [x] marker in review.md.

> Numbers N9 / N11 / N12 are gaps at registration time (no corresponding entries), not omissions.

>

> Unified gate same as [P0](code-review-fix-critical-plan-a.md) (pyright zero diagnostics, pytest all green,

> **smoke `python -m tools.smoke_test run --fail-only` all green** — must run at the end of each batch;

> pure-comment / pure-doc items are no exception, verified per batch).

| # | Item | Location | Strategy | Test |
|---|---|---|---|---|
| N1 ✅ | Always save as LF, ignore original/platform line endings | [document.py:50-61](../../../yate/editor_core/document.py) | On open, record the original dominant EOL (crlf/lf/cr), and write it back on save accordingly; default to keeping LF. Only applies to existing files; new files always use LF | crlf file round-trip assertion that EOL is unchanged |
| N2 ✅ | config tokenizer overlapping tokens | [regex_backend.py:651-677](../../../yate/editor_syntax/regex_backend.py) | Each `finditer` emits independently; change to sort by start and take the first-come for overlapping ranges (or merge into a single alternating scan) | `"true1"` / numeric-within-string cases assert no double-coloring |
| N3 ✅ | Error on missing symbol has no context | [ts_backend/languages.py:249-255](../../../yate/editor_syntax/ts_backend/languages.py) | Wrap `getattr(dll, symbol)` in try, `raise RuntimeError(f"{library_path} lacks entry point {symbol!r} ...") from e` (`_FAILED` cache already prevents duplicates) | monkeypatch fake dll missing symbol, assert error message contains path and symbol name |
| N4 ✅ | `_to_char` byte-offset boundary lacks comment | [ts_backend/backend.py:127-133](../../../yate/editor_syntax/ts_backend/backend.py) | Pure comment addition: explain that a mid-UTF-8-multibyte offset discards subsequent bytes via `errors="ignore"`, mapping to the first column of the character | None (comment) |
| N5 ✅ | Outdent uses tab_width rather than previous tab stop | [buffer.py:510-535](../../../yate/editor_core/buffer.py) | For space lines, compute `rrem = removed % tab_width`, `removed - (rrem or tab_width)` to align to previous stop; full Tab stripping preserved | 3-space indent + tab_width=4 → remove 3; 8 spaces → remove 4 |
| N6 ✅ | `replace_current` can be simplified with `replace_range` | [search.py:102-116](../../../yate/editor_core/search.py) | Internally call `replace_range(buffer, match_span, replacement)`, remove duplicated implementation | Existing replace cases all green |
| N7 ✅ | `_soft_reset` (ESC c) does not exit alternate screen | [emulator.py:387-397](../../../yate/editor_term/emulator.py) | Add `self._exit_alt_screen()` (or equivalent state reset), aligning with xterm RIS partial semantics | Write `ESC c` then assert alt_screen is False |
| N8 ✅ | ctrl+digit uses kitty CSI-u | [base.py:118-121](../../../yate/keymaps/base.py) | **Implemented (2026-09-26)**: keep kitty binding + bilingual doc noting terminal requirements and alternative path; `ctrl+/` same-family naming drift issue fixed with [keybinding-fix-wt](../keybinding-fix-wt-plans/overview.md) | 255 targeted / 1354 full passed (2026-09-28 audit correction: current full is 1354, originally 1228), pyright 0 |
| N10 ✅ | `cycle_tab` no-op loop | [editor.py:489-493](../../../yate/editor.py) | With single tab, no-op and no prompt (or keep prompt but verbose only); prefer silent no-op | Single-tab repeated press asserts no message, no exception |
| N13 ✅ | smoke tool itself has no tests | [tools/smoke_test/](../../../tools/smoke_test/) | For pure-function parts (scenario parsing, report rendering, `extract_svg_rows`) add `tests/test_smoke_tool.py`; harness end-to-end not tested (smoke itself is the verification) | New test file |
| N14 ✅ | SVG extraction regex depends on Textual version | [harness.py:130](../../../tools/smoke_test/harness.py) | On extraction failure, give a clear error and print the SVG header snippet (to diagnose version drift); tighten regex to currently verified format and record the adapted Textual version in a comment | Feed old/new SVG samples and assert behavior |
| N15 ✅ | Single-scenario execution has no overall timeout | [tools/smoke_test/](../../../tools/smoke_test/) | harness uses `asyncio.wait_for(scenario, timeout=per_scenario)` (default 60s, `--timeout` adjustable), timeout recorded as failed and continues | Synthetic hang scenario asserts timeout takes effect |
| N16 ✅ | `check_commit_pushed` only supports gitee | [gitee.py:62-72](../../../tools/changelog/gitee.py) | When other hosts return `None`, caller outputs "cannot verify, skip gate" rather than treating as failure; github can use `api.github.com` with isomorphic implementation | Unit test host dispatch |
| N17 ✅ | `strip_unreleased` boundary untested | [render.py:89-108](../../../tools/changelog/render.py) | Add cases: only Unreleased section, Unreleased empty, Unreleased at end — three cases | 3 new unit tests added |
| N18 ✅ | action `quit` registered making UI unreachable (redundant registration, Low) | [vsc.py:87](../../../yate/keymaps/vsc.py) | Three options: ① `YateApp.action_quit` calls `editor.execute_action("quit")`; ② panel keeps same-named action; ③ remove redundant vsc `<ctrl+q>` binding. Prefer ① (keep panel dedup semantics) | Smoke `quit_action_dispatch` already covers reachability |
| N19 ✅ | Terminal panel cannot refocus editor via key after gaining focus | [terminal.py:193-204](../../../yate/editor_view/terminal.py) | Besides `TOGGLE_KEYS`, allow `ctrl+1` (`focus_editor`); `Esc` first confirms whether shell depends on it before deciding | Smoke asserts `ctrl+1` refocuses edit area when terminal has focus |
| N20 ✅ | visual mode `gg` never jumps (dead code) | [vim.py:240-245](../../../yate/keymaps/vim.py) | `pending` is always empty and `"g"` ∈ motion table, so second branch is unreachable; remove dead branch or fix condition to make it reachable | visual `gg` jump case (if support is decided) |
| N21 ✅ | `if key == "o": pass` dead code | [vim.py:372-373](../../../yate/keymaps/vim.py) | Remove | Existing vim cases all green |
| N22 ✅ | `score += 0  # consecutive: best` dead statement | [palette.py:58-59](../../../yate/editor_view/palette.py) | Remove | Existing palette cases all green |
| N23 ✅ | `add_binding` overwrites `_index` but old binding lingers (help duplicate entry) | [keymaps/base.py:229-240](../../../yate/keymaps/base.py) | On overwrite, remove old entry with same raw key from `bindings` list | After repeated `add_binding` with same key, assert modal help shows only one entry |
| N24 ✅ | `PromptBar.on_cancel` falls into Textual `on_*` reflection namespace | [commandline.py:213](../../../yate/editor_view/commandline.py) | Rename instance attribute to `cancel_hook` (currently no conflict message, pure naming hazard) | Existing prompt cases all green |
| N25 ✅ | Two unrelated types share name `Action` | [base.py:160](../../../yate/keymaps/base.py) / [registries.py:26](../../../yate/registries.py) | Rename callable alias to `ActionFunc`, less confusing for extension authors | pyright all green + extension docs synced |
| N26 ✅ | `handle_key` docstring "every check is pure" is inaccurate | [editor.py:529-535](../../../yate/editor.py) | Fix wording (`try_window_prefix` mutates `_window_pending`, popup branch executes `accept_completion`) | None (comment) |
| N27 ✅ | Internal import group not alphabetical | [extensions.py:49-53](../../../yate/services/extensions.py) | Sort | None |
| N28 ✅ | trust.py uses `Path \| None` throughout | [trust.py:27,50,71](../../../yate/services/trust.py) | Unify to `Optional[X]` (same kind as explorer item, can be fixed together) | pyright all green |
| N29 ✅ | harness rewrite line reuses `# type: ignore` without reason comment | [harness.py:274-283](../../../tools/smoke_test/harness.py) | Add reason comment archiving the exemption (tool code, if it qualifies as an established exemption) | None (comment) |
| N30 ✅ | L0 config lazily imports L2 `editor_view.theme` (layering debt) | [config.py](../../../yate/config.py) | **Implemented (2026-09-26)**: injection-callback approach — `load_config` adds keyword-only `register_theme` / `load_theme_paths` (PEP 695 alias), L4 `cli.py` injects same-named functions; default `None` means headless. `config.py` absorbs `UI_FREE_FILES` (negatively verified); R4 / §四 interaction table / §六 already registered. Comparison and measurements: [theme-layer-refactor-plans](../theme-layer-refactor-plans/overview.md) | Architecture test 20 passed (2026-09-28 audit correction: currently 20 cases; originally 13 was the count at implementation) + pyright whole-repo 0 ✅ |
| N31 ✅ | `warn()` degrades to stdout when `sys.stderr` is None | [logs.py:85-87](../../../yate/logs.py) | `if sys.stderr is not None:` then print — silently discard when stderr unavailable, consistent with docstring "Never raises" | monkeypatch `sys.stderr = None` assert no raise and no stdout write |
| N32 ✅ | subject field may contain embedded separators (theoretical, Low) | tools/changelog/gitdata.py | body preserves stray separators via maxsplit, subject field itself unprotected; either codify behavior per implementation or add assertion/doc note (added in 2026-09-25 review — the only unregistered item from review.md 2026-09-16 Suggestion section) | Existing changelog tests all green |

## Implementation status and remaining handling (updated after wave-two closeout on 2026-09-25)

- **Wave one completed 14 items (✅ in table)**: N1–N7 (SP1/SP2/SP3), N13–N17 + N29 + N32 (SP4).

- **Wave two completed 12 items (✅ in table)**: N20/N21/N23/N25 (SP5), N10/N19/N22/N24/N26 (SP6),

  N27/N28/N31 (SP7). Gate measurements (one run at each wave closeout, identical numbers): pyright whole-repo 0 diagnostics;

  pytest full run all green (7 pre-existing POSIX skips); smoke **87/87 scenarios · 907/907 checks · exit 0**

  (after `terminal_focus_editor` added in closeout batch, 88/88 · 917/917, see below).

  Per-item evidence in [review.md](../../reviews/2026-09-16-full-review.md) corresponding ✅ notes.

- **N1 behavior change pending manual user confirmation**: CRLF file keeps CRLF after save (no longer forced to LF) — please edit and save once on a real

  CRLF file to confirm; if unsatisfied, low-cost rollback available (`Document.eol` single point).

- **Wave two calibration**: N10 anchor is `session.docs` (plan wrote `tabs`, actual attribute name is `docs`); existing case

  `test_cycle_tab_with_one_tab_warns` rewritten per new behavior as silent no-op guard; N19 smoke scenario not newly added

  (`tools/smoke_test/scenarios/` not in SP6 exclusive domain), pilot case covers same assertion, smoke scenario done

  in closeout batch (see below); N22 dead statement equivalently rewritten via `penalty` variable (direct deletion would change consecutive-branch semantics);

  N25 review strengthened — `docs/` directory does not exist (plan recorded as "zero references"), `keymaps/__init__` does not

  re-export, rename confined to base.py single file; N27 sort scope expanded to full-group alphabetical (moving only `registries` would leave

  `trust`/`shell` secondary disorder); N28 measured line numbers 45/68/115 (anchor 27/50/71 were old numbers before P1 change).

- **Decision gates resolved (2026-09-25)**:

  - **N18 → option ① implemented**: `YateApp.action_quit` calls `editor.execute_action("quit")`

    ([app.py](../../../yate/app.py)), ctrl+q and palette/extension go through same registry entry;

    both quit smoke scenarios' docstrings synced; guard `test_ctrl_q_routes_through_the_registered_quit_action`

    (re-register `quit` with spy proves key path goes through registry). Gate: pyright whole-repo 0 diagnostics, pytest all green

    (1 pre-existing flaky timing rerun ×3 all green), smoke 87/87 · 907/907 · exit 0.

  - **N8 → implemented (✅, 2026-09-26, branch `issues/keybinding-fix-wt`)**: IKH1RA (Windows Terminal

    keybinding failure) closed with keybinding-fix plan — `ctrl+/` (`\x1f`→Textual `ctrl+underscore` naming drift)

    fixed via `keys.py` `_CTRL_PUNCT` entry addition (all platforms), `ctrl+1` keeps kitty CSI-u binding and bilingual

    manual/README notes "only available on kitty/CSI-u terminals" + alternative path. Measurement: Textual 8.2.8 XTermParser outputs

    `ctrl+underscore` for `\x1f`; WT/conhost lack kitty protocol and Textual win32 driver does not read modifiers,

    `ctrl+1` physically unreachable; full cure needs self-built input channel (option B in `win-keybinding-plan.md`, scheduled separately).

    See [keybinding-fix-wt](../keybinding-fix-wt-plans/overview.md) and

    [wt-keybinding-fix-plan.md](../wt-keybinding-fix-plan.md); N19's `FOCUS_EDITOR_KEY`

    single-point constant handled together with option B. Gate: 255 targeted / 1354 full passed (2026-09-28 audit correction: current full is 1354), pyright 0 diagnostics.

  - **N30 → implemented (✅, 2026-09-26)**: per original strategy "choose one of two", **injection callback** chosen and implemented as separate project;

    comparison, 19-step breakdown, and gate measurements in

    [theme-layer-refactor-plans](../theme-layer-refactor-plans/overview.md) (branch `issues/refine-arch`).

- **Closeout batch (2026-09-25, clearing registry items)**: ① N19 smoke scenario `terminal_focus_editor` done

  ([integration.py](../../../tools/smoke_test/scenarios/integration.py): in-memory fake PTY

  does not start a real shell, so not marked `slow`; asserts focus returns to edit area + `ctrl+1` bytes not entering shell stream);

  ② `Reporter.summary`'s "scenarios passed" numerator excludes error scenarios (aligns with cli exit-code口径,

  guard `test_summary_counts_errored_scenario_as_not_passed`); ③ `commandline.py`

  `active_mode` changed to `Optional[str]`; ④ `terminal.py` `start()` two `Any` spots add `# noqa: Any`

  reason comments. Incidental: 3 full-load timing-sensitive pilot cases hardened (manual_search etc. layout ready,

  palette etc. input focus in place, f8 worker timeout relaxed to 15s; before hardening full run 5 times 3 failures,

  single run always green, root cause all key/search before layout or focus complete, after hardening two consecutive full runs all green).

  Closeout gate: pyright whole-repo 0 diagnostics, pytest two consecutive full runs all green, smoke **89/89 scenarios · (2026-09-28 audit correction: currently 89/89·932/932; original 88/88·917/917)

  932/932 checks · exit 0**.

- **Wave one calibration**: N16's caller `tools/changelog/cli.py` measured by main agent (`pushed_flags`

  call site at cli.py:133) added to SP4 authorization; N15 real landing is harness.py (testsuite.py only re-exports);

  N14 equivalence verification of old/new regex done before tightening; N29 eliminated (cast + direct delete, 7 ignores cleared) rather than comment-archived;

  **N25 blast radius verified narrowed** — `keymaps/__init__` does not re-export `Action`, `docs/` zero references,

  rename confined to base.py single file, no extension doc sync needed.
