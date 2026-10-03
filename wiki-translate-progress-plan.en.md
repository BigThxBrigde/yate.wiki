# wiki-translate-progress-plan

> Status: Approved (2026-10-03, user revisions: 1. use a new worktree to run the closed-loop process; 2. use the rich library for progress display);
> **Implemented** (see execution log at the end of the document).

## Goal

Two UX improvements for `python -m tools.pack wiki --translate-cmd ...`:

1. **Translation progress feedback**: preview the number of pages pending translation before starting; show the current page name and overall progress with a rich progress bar during translation; report the result and elapsed time after completion;
2. **Graceful Ctrl+C interruption**: do not print the call stack; output a single interruption message and exit with code 130.

## Non-goals

- Do not change the I/O protocol of `translate_via_cmd` or its 900s timeout semantics;
- Do not change the manifest format or the translation decision rules;
- Do not add an explicit dependency entry for rich (rich is transitively provided by `textual>=8.0`; precedent: `tools/smoke_test/report.py:21-25` already imports rich directly).

## Design

### 1. Progress feedback (rich, all routed to stderr)

- `Console(file=sys.stderr)`: the progress bar and hints do not pollute stdout (stdout keeps only the summary);
- Preview: when `translate_cmd` is not None, pre-scan the number of pending pages before the main loop, `console.print("wiki: N page(s) to translate")`; when N=0, print `wiki: nothing to translate (M pages up to date)` and finish normally as usual;
- Progress bar: `rich.progress.Progress` (SpinnerColumn / TextColumn / BarColumn / TaskProgressColumn / TimeElapsedColumn, `console=stderr console`), a single overall task (total=N pending pages), the description shows `translating <en_target>` — satisfying the hint of "what translation is starting"; `advance(1)` on each page completion; a failed page prints a permanent line `wiki: [k/N] <en_target> failed` via Progress's console (appears above the progress bar and is not overwritten);
- **Pre-scan consistency**: `_needs_translation(page, target, manifest, translate_all)` shares the same source as the main loop decision (en_source dual-source pages return False directly; no en / stale → True; fresh → translate_all). Known edge: the TOCTOU path where en_source read fails is treated as "do not translate" by the pre-scan but may be translated by the main loop — declared in a comment; the probability is negligible;
- Under non-TTY (tests with capsys / output redirection) rich automatically degrades to non-dynamic output; test cases only assert key substrings (page name, "to translate", failed), without locking the layout.

### 2. Graceful Ctrl+C interruption (single-layer capture, `tools/pack/cli.py:main`)

- The dispatch outer layer of `main()` has `try ... except KeyboardInterrupt:` → prints `\ntools.pack: interrupted` to stderr and returns **130**;
- `wiki.run` no longer catches (KeyboardInterrupt propagates directly up to main); Progress, as a context manager, correctly stops and clears residual output when exceptions propagate; when `subprocess.run` is interrupted by Ctrl+C, CPython kills the child process before re-raising, leaving no zombie;
- **The natural cost of resuming after interruption is zero**: en pages already written to disk, on the next run, due to `has_en and recorded is None` → non-stale → are adopted (manifest is backfilled), only the page being translated at the moment of interruption needs to be re-translated — this behavior already exists in the current decision logic; the plan adds no new mechanism, only documents it in the README.

## Changed Files

| File | Change |
|---|---|
| `tools/pack/wiki.py` | Pre-scan `_needs_translation`; preview line; rich Progress per-page progress + permanent failure line |
| `tools/pack/cli` | `main()` catches `KeyboardInterrupt` → hint + exit 130 |
| `tests/test_pack_wiki.py` | Added: stderr contains preview and page name; pending preview count; KeyboardInterrupt → exit 130 and no traceback |
| `README.md` / `README.zh.md` | wiki subsection adds a sentence about progress and interruption behavior (bilingual sync) |

## Acceptance

```powershell
.venv\Scripts\python.exe -m pytest tests/test_pack_wiki.py -q
.venv\Scripts\python.exe -m pyright yate/ tests/ tools/
.venv\Scripts\python.exe -m pytest tests/ -q
# Manual smoke test: --translate-cmd points to a fake command that sleeps then outputs, observe the progress bar; Ctrl+C midway shows no stack
```

## Risks and Rollback

- Risk: pre-scan and main loop decision drift (dual-source truth) → test cases lock the pending count;
- Risk: rich's output form under non-TTY is version-dependent → test cases only assert substrings;
- Rollback: single-commit revert.

## Process Declaration

Per the user's instruction, create a separate worktree `../yate-wiki-translate-progress` (branch `feat/wiki-translate-progress`, cut from master), rebuild `.venv` inside the worktree and self-verify the sandbox takes effect; commit each step separately, do not push.

## Execution Log (backfilled 2026-10-03)

- **Commits**: `2ac8453` (plan) → `6a03d6b` (feat implementation) → review fix commit (this one);
- **Review** (code-review-expert subagent, all three commands measured with exit code 0 in practice): 2 major + 3 minor, all fixed:
  1. **major** pre-scan and main loop drift under `--translate-all` (recorded-fresh pages preview "nothing to translate" but are actually translated, progress bar does not start) → `needs_translation` changed so adopted/fresh both return `translate_all`; matrix test adds that cell;
  2. **major** page name fed directly into rich markup (`[edit]` swallowed / balanced brackets trigger MarkupError crashing run) → preview/failure lines use `markup=False`; progress description uses `rich.markup.escape`;
  3. **minor** failure line denominator inconsistent with progress bar (`[k/len(pages)]` vs `total=pending`) → unified to `[attempted/pending]` (deviates from the plan's literal wording; practical basis: two coexisting denominators are easily misread, review suggestion adopted);
  4. **minor** summary line adds total elapsed time (`in N.Ns`, fulfilling the plan's "report result and elapsed time after completion");
  5. **minor** preview count assertion changed to compute expected value via `needs_translation` on the fly, decoupling from the fixture;
  - Not adopted (nice-to-have): 92-char genexp line wrap (compliant ≤100), `add_task` semantic noise when `pending==0` (no behavioral impact).
- **Gate measured in practice**: `pytest tests/test_pack_wiki.py -q` 30 passed (exit 0); `pyright yate/ tests/ tools/` 0 errors (exit 0); full `pytest tests/ -q` all green (exit 0; `test_manual_search_step_lands_on_exact_rendered_row` had an occasional timing failure on the first run, rerun passed and confirmed unrelated to this change — that test does not touch tools/pack);
- **Smoke test note**: interactive Ctrl+C smoke test not executed (this session cannot send SIGINT to the child process); the interruption path is covered by `test_keyboard_interrupt_maps_to_exit_130` (asserts exit 130, stderr contains "interrupted", no "Traceback"); non-interactive progress output form is covered by the preview/failure line test cases (rich auto-degrades to plain output under non-TTY).
