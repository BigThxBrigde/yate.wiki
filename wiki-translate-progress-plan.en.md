# wiki-translate-progress-plan



> Status: Approved (2026-10-03, user revisions: 1. build a worktree to run the closed loop; 2. use the rich library for progress display);

> **Implemented** (see the execution log at the end of the document).



## Goal



Two UX improvements for `python -m tools.pack wiki --translate-cmd ...`:



1. **Translation progress feedback**: preview the number of pages to be translated before starting; during translation, show the current page name and overall progress with a rich progress bar; after completion, report the result and elapsed time;

2. **Graceful Ctrl+C interruption**: do not print a stack trace; output a one-line interruption message and return exit code 130.



## Non-goals



- Do not change the I/O protocol of `translate_via_cmd` or the 900s timeout semantics;

- Do not change the manifest format or the translation decision rules;

- Do not add an explicit dependency entry for rich (rich is transitively provided by `textual>=8.0`; precedent: `tools/smoke_test/report.py:21-25` already imports rich directly).



## Design



### 1. Progress feedback (rich, all on stderr)



- `Console(file=sys.stderr)`: the progress bar and hints do not pollute stdout (stdout keeps only the summary);

- Preview: when `translate_cmd` is not None, pre-scan the number of pending pages before the main loop, `console.print("wiki: N page(s) to translate")`; when N=0, `wiki: nothing to translate (M pages up to date)` followed by normal wrap-up;

- Progress bar: `rich.progress.Progress` (SpinnerColumn / TextColumn / BarColumn / TaskProgressColumn / TimeElapsedColumn, `console=stderr console`), a single overall task (total=N pending pages), description shows `translating <en_target>` — satisfying the "what translation is starting" hint; each page completed calls `advance(1)`; a failed page prints a permanent line via Progress's console `wiki: [k/N] <en_target> failed` (appears above the progress bar, not overwritten);

- **Pre-scan consistency**: `_needs_translation(page, target, manifest, translate_all)` shares the same source as the main loop decision (en_source dual-source pages directly return False; no en / stale → True; fresh → translate_all). Known edge: the TOCTOU path where en_source read fails is treated as "do not translate" by the pre-scan but may be translated by the main loop — declared in comments, probability negligible;

- Under non-TTY (test capsys / output redirection) rich automatically degrades to non-dynamic output; tests only assert key substrings (page name, "to translate", failed), not the layout.



### 2. Graceful Ctrl+C interruption (single-layer catch, `tools/pack/cli.py:main`)



- The dispatch outer layer of `main()` `try ... except KeyboardInterrupt:` → print `\ntools.pack: interrupted` to stderr, return **130**;

- `wiki.run` no longer catches (KeyboardInterrupt bubbles directly up to main); Progress as a context manager properly stops and clears residual screen content on exception propagation; `subprocess.run` interrupted by Ctrl+C causes CPython to kill the child process before re-raising, no zombie;

- **Post-interruption resume cost is naturally zero**: already-written en pages, on the next run, due to `has_en and recorded is None` → non-stale → get adopted (manifest backfills), only the page being translated at the moment of interruption needs re-translation — this behavior already exists in the current decision logic; the plan adds no new mechanism, only documents it in the README.



## Changed files



| File | Change |
|---|---|
| `tools/pack/wiki.py` | Pre-scan `_needs_translation`; preview line; rich Progress per-page progress + permanent failed line |
| `tools/pack/cli.py` | `main()` catches `KeyboardInterrupt` → hint + exit 130 |
| `tests/test_pack_wiki.py` | New: stderr contains preview and page name; pending preview count; KeyboardInterrupt → exit 130 and no traceback |
| `README.md` / `README.zh.md` | wiki subsection adds a sentence on progress and interruption behavior (bilingual sync) |



## Acceptance



```powershell

.venv\Scripts\python.exe -m pytest tests/test_pack_wiki.py -q

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

.venv\Scripts\python.exe -m pytest tests/ -q

# Manual smoke test: point --translate-cmd at a fake command that sleeps then outputs, observe the progress bar; mid-way Ctrl+C shows no stack trace

```



## Risks and rollback



- Risk: pre-scan and main loop decision drift (dual-source truth) → tests lock the pending count;

- Risk: rich output shape under non-TTY is version-dependent → tests only assert substrings;

- Rollback: single-commit revert.



## Process declaration



Per user instruction, build an independent worktree `../yate-wiki-translate-progress` (branch `feat/wiki-translate-progress`, cut from master), rebuild `.venv` inside the worktree and self-verify the sandbox works; commit each step separately, do not push.



## Execution log (backfilled 2026-10-03)



- **Commits**: `2ac8453` (plan) → `6a03d6b` (feat implementation) → review-fix commit (this one);

- **Review** (code-review-expert subagent, all three commands实测 with exit code 0): 2 major + 3 minor, all fixed (itemized registration in [`../reviews/2026-10-03-wiki-translate-progress.md`](../reviews/2026-10-03-wiki-translate-progress.md)):

  1. **major** `--translate-all` pre-scan and main loop drift (recorded-fresh page previewed "nothing to translate" but actually translated, progress bar not started) → `needs_translation` changed so adopted/fresh both return `translate_all`, matrix test adds that cell;

  2. **major** page name fed directly into rich markup (`[edit]` swallowed / balanced brackets trigger MarkupError crashing run) → preview/failed lines `markup=False`, progress description `rich.markup.escape`;

  3. **minor** failed-line denominator inconsistent with progress bar (`[k/len(pages)]` vs `total=pending`) → unified to `[attempted/pending]` (deviates from the literal wording of the plan; empirical basis: two coexisting denominators are easily misread, review suggestion adopted);

  4. **minor** summary line adds total elapsed time (`in N.Ns`, fulfilling the plan's "report result and elapsed time after completion");

  5. **minor** preview-count assertion changed to compute the expected value from `needs_translation` live, removing fixture coupling;

  - Not adopted (nice-to-have): 92-char genexp line wrap (compliant ≤100), `pending==0` `add_task` semantic noise (no behavioral impact).

- **Gate实测**: `pytest tests/test_pack_wiki.py -q` 30 passed (exit 0); `pyright yate/ tests/ tools/` 0 errors (exit 0); full `pytest tests/ -q` all green (exit 0; `test_manual_search_step_lands_on_exact_rendered_row` occasional timing failure on first run, rerun passed and confirmed unrelated to this change — that test does not touch tools/pack);

- **Smoke note**: interactive Ctrl+C smoke test not executed (this session cannot send SIGINT to the child process); the interruption path is covered by `test_keyboard_interrupt_maps_to_exit_130` (asserts exit 130, stderr contains "interrupted", no "Traceback"); non-interactive progress output shape is covered by the preview/failed-line tests (rich non-TTY auto-degrades to plain output).
