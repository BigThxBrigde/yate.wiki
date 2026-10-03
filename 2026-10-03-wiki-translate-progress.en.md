# Wiki Translation Progress Change Review (PR !50)


- **Date**: 2026-10-03

- **Target**: `feat/wiki-translate-progress` (worktree `../yate-wiki-translate-progress`),

  commits `2ac8453` → `6a03d6b`; PR: <https://gitee.com/jermaine/yate/pulls/50>

- **Reviewer**: code-review-expert subagent (main agent reviewed and re-ran all commands)

- **Reference baseline**: [`.trae/documents/wiki-translate-progress-plan.md`](../documents/wiki-translate-progress-plan.md)

  (sole source of specification), `architecture-boundaries.md`, `python-coding-style.md`


## Review Scope


`tools/pack/wiki.py` (pre-scan `needs_translation` + rich Progress bar),

`tools/pack/cli.py` (KeyboardInterrupt → exit 130), `tests/test_pack_wiki.py`

(4 new cases), `README.md` / `README.zh.md` (bilingual notes).


## Measured Gates (at review time, all exit codes 0)


| Command | Result |
|---|---|
| `pytest tests/test_pack_wiki.py -q` | 30 passed |
| `pyright yate/ tests/ tools/` | 0 errors |
| `pytest tests/ -q` | all green (approx. 1579 passed / 7 skipped) |


## Findings and Resolutions


| # | Severity | Location | Issue | Resolution |
|---|---|---|---|---|
| 1 | major | `tools/pack/wiki.py` `needs_translation` | Under `--translate-all`, recorded-fresh pages advertised "nothing to translate" but the main loop actually translated them, and `pending=0` prevented the progress bar from starting (measured probe: 2 extra translation calls in the second round of a 2-page wiki) | Fixed (`19f44f0`): both adopted/fresh return `translate_all`; matrix test adds this cell |
| 2 | major | `tools/pack/wiki.py` progress description / preview / failure line | Page names entered rich markup directly: `[edit]` lost characters; balanced square brackets (legal in Windows filenames) triggered `MarkupError`, crashing the whole run and bypassing clean exit | Fixed (`19f44f0`): preview / failure line use `markup=False`, progress description uses `rich.markup.escape` |
| 3 | minor | `tools/pack/wiki.py` failure line | `[k/len(pages)]` coexists with progress bar `total=pending` as dual denominators, easy to misread | Fixed (`19f44f0`): unified to `[attempted/pending]` |
| 4 | minor | `tools/pack/wiki.py` summary line | Plan goal "report result and elapsed time after completion" not met (non-TTY hides `TimeElapsedColumn`) | Fixed (`19f44f0`): summary line appends `in N.Ns` |
| 5 | minor | `tests/test_pack_wiki.py` preview count assertion | Hardcoded `8 page(s)` tightly coupled to fixtures | Fixed (`19f44f0`): compute expected value from `needs_translation` at runtime |
| 6 | nice-to-have | `tools/pack/wiki.py` | 92-char genexp exceeds 80-char line-wrap suggestion (compliant ≤100); `pending==0` makes `add_task` semantically noisy | Not adopted (no behavioral impact, noted in comment) |


## Verification Conclusion


- **No blocker / CRITICAL**; both major issues fixed and test-covered before merge;

- Ctrl+C path verified clean: `cli.main` single-layer catch → one stderr line + exit 130,

  `wiki.run`'s `try/finally` guarantees `Progress.stop()`; unit test asserts no "Traceback";

- stdout unpolluted: preview / failure line / progress bar all go through `Console(file=sys.stderr)`,

  stdout keeps only the final summary;

- pyright strict zero diagnostics, no `TYPE_CHECKING`, no new Protocol, prose-style docstring compliant;

  rich provided transitively via `textual>=8.0` (precedent `tools/smoke_test/report.py`);

- Closure gate re-check: full `pytest tests/ -q` all green; first run

  `test_manual_search_step_lands_on_exact_rendered_row` flaky timing failure,

  re-run passed (does not touch `tools/pack`, unrelated to this change).


## Follow-up


- Interactive Ctrl+C smoke test not executed (automation session cannot send SIGINT); the interrupt path is covered by

  `test_keyboard_interrupt_maps_to_exit_130`; the TTY progress bar appearance during real translation

  is pending one manual visual check.
