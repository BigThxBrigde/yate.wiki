# wiki-translate-progress-plan



> **Implementation Status**: ✅ Implemented — 2026-10-05 full review: document self-description is consistent with code artifacts.

> **Implemented** (see execution record at the end).



## Goal



Two UX improvements for `python -m tools.pack wiki --translate-cmd ...`:



1. **Translation progress feedback**: announce the number of pages pending translation before starting; during translation, show current page name and overall progress with a rich progress bar; after finishing, report the result and elapsed time;

2. **Graceful Ctrl+C interruption**: do not print a stack trace, output a one-line interruption notice, exit code 130.



## Non-goals



- Do not change the I/O protocol of `translate_via_cmd` or its 900s timeout semantics;

- Do not change the manifest format or translation decision rules;

- Do not add an explicit dependency entry for rich (rich is transitively provided by `textual>=8.0`; precedent:

  `tools/smoke_test/report.py:21-25` already directly imports rich).



## Design



### 1. Progress feedback (rich, all via stderr)



- `Console(file=sys.stderr)`: progress bar and notices do not pollute stdout (stdout keeps only the summary);

- Announce: when `translate_cmd` is not None, pre-scan the number of pending pages before the main loop,

  `console.print("wiki: N page(s) to translate")`; when N=0,

  `wiki: nothing to translate (M pages up to date)`, then finish as usual;

- Progress bar: `rich.progress.Progress` (SpinnerColumn / TextColumn / BarColumn /

  TaskProgressColumn / TimeElapsedColumn, `console=stderr console`),

  single overall task (total=N pending pages), description shows

  `translating <en_target>` — satisfying the "what translation is starting" hint; on each page completion

  `advance(1)`; failed pages print a permanent line via Progress's console

  `wiki: [k/N] <en_target> failed` (appears above the progress bar, not overwritten);

- **Pre-scan consistency**: `_needs_translation(page, target, manifest, translate_all)`

  shares the same source as the main loop decision (en_source dual-source pages directly return False; no en / stale → True;

  fresh → translate_all). Known edge: the TOCTOU path where en_source read fails —

  pre-scan treats it as not translating, main loop may translate — declared in a comment, probability negligible;

- Under non-TTY (test capsys / output redirection), rich automatically degrades to non-dynamic output;

  test cases only assert key substrings (page name, "to translate", failed), not the exact layout.



### 2. Graceful Ctrl+C interruption (single-layer catch, `tools/pack/cli.py:main`)



- Outside the dispatch in `main()`, `try ... except KeyboardInterrupt:` →

  print `\ntools.pack: interrupted` to stderr, return **130**;

- `wiki.run` no longer catches (KeyboardInterrupt bubbles directly up to main);

  Progress as a context manager correctly stops and clears residual screen on exception propagation;

  when `subprocess.run` is interrupted by Ctrl+C, CPython kills the child process before re-raising, no zombie;

- **Resume cost after interruption is naturally zero**: already-written en pages, on the next run, due to

  `has_en and recorded is None` → non-stale → are adopted (manifest backfills),

  only the page being translated at the moment of interruption needs re-translation — this behavior already exists in the current decision logic,

  the plan adds no new mechanism, only documents it in the README.



## Changed files



| File | Change |
|---|---|
| `tools/pack/wiki.py` | Pre-scan `_needs_translation`; announce line; rich Progress per-page progress + failed permanent line |
| `tools/pack/cli.py` | `main()` catches `KeyboardInterrupt` → notice + exit 130 |
| `tests/test_pack_wiki.py` | Added: stderr contains announce and page name; pending announce count; KeyboardInterrupt → exit 130 and no traceback |
| `README.md` / `README.zh.md` | wiki subsection adds a line on progress and interruption behavior (bilingual sync) |



## Acceptance



```powershell

.venv\Scripts\python.exe -m pytest tests/test_pack_wiki.py -q

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

.venv\Scripts\python.exe -m pytest tests/ -q

# Manual smoke test: point --translate-cmd at a fake command that sleeps then outputs, observe the progress bar; mid-way Ctrl+C with no stack trace

```



## Risk and rollback



- Risk: pre-scan and main loop decision drift (dual-source truth) → test cases lock the pending count;

- Risk: rich's non-TTY output form is version-dependent → test cases only assert substrings;

- Rollback: single commit revert.



## Process statement



Per user instruction, build an independent worktree `../yate-wiki-translate-progress`

(branch `feat/wiki-translate-progress`, cut from master), rebuild `.venv` inside the worktree and self-verify the sandbox takes effect; commit each step separately, do not push.



## Execution record (2026-10-03 backfill)



- **Commits**: `2ac8453` (plan) → `6a03d6b` (feat implementation) → review-fix commit (this one);

- **Review** (code-review-expert subagent, all three commands measured with exit code 0 in practice):

  2 major + 3 minor, all fixed (per-item registration in

  [`../reviews/2026-10-03-wiki-translate-progress.md`](../reviews/2026-10-03-wiki-translate-progress.md)):

  1. **major** Under `--translate-all`, pre-scan and main loop drift (recorded-fresh page announced

     "nothing to translate" but actually got translated, progress bar never started) → `needs_translation`

     changed so adopted/fresh both return `translate_all`, matrix test fills that cell;

  2. **major** Page name fed directly into rich markup (`[edit]` swallowed / balanced brackets triggered

     MarkupError crashing run) → announce/failed lines use `markup=False`, progress description uses

     `rich.markup.escape`;

  3. **minor** Failed-line denominator inconsistent with progress bar (`[k/len(pages)]` vs `total=pending`)

     → unified to `[attempted/pending]` (deviates from the literal plan wording; basis in practice: two coexisting denominators

     are easily misread, review suggested adopting it);

  4. **minor** Summary line adds total elapsed time (`in N.Ns`, fulfilling the plan's "report result and elapsed time after finishing");

  5. **minor** Announce-count assertion changed to compute the expected value from `needs_translation` live, decoupling from fixtures;

  - Not adopted (nice-to-have): 92-char genexp line wrap (compliant ≤100),

    `pending==0` `add_task` semantic noise (no behavioral impact).

- **Gate measurements**: `pytest tests/test_pack_wiki.py -q` 30 passed (exit 0);

  `pyright yate/ tests/ tools/` 0 errors (exit 0); full `pytest tests/ -q`

  all green (exit 0; `test_manual_search_step_lands_on_exact_rendered_row` had an occasional first-run

  timing flake, re-run passed and confirmed unrelated to this change — that test does not touch tools/pack);

- **Smoke note**: interactive Ctrl+C smoke test not executed (this session cannot send SIGINT to the child process),

  interruption path covered by `test_keyboard_interrupt_maps_to_exit_130` (asserts exit 130,

  stderr contains "interrupted", no "Traceback"); non-interactive progress output form covered by

  the announce/failed-line test cases (rich non-TTY automatically degrades to plain output).
