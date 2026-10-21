# pack wiki Progress Refresh + Ctrl+C Governance: Skill Review Record (2026-10-06)

> **This document is read-only factual record**: it only records findings and verification conclusions (including empirical evidence), with no fix schedule.

> Fix scheme see

> [pack-wiki-progress-refresh-plan.md](../documents/pack-wiki-progress-refresh-plan.md)

> §6.8–§6.11; tracking status of this round's issues see

> [legacy-issues.md](legacy-issues.md) (write-off basis lies in this document and that scheme).

- **Target**: branch `fix/pack-wiki-progress-refresh` (worktree `../yate-pack-wiki-progress`),

  the two user-feedback-driven fixes of issue **IKJPEK**

- **Trigger**:

  1. issue comment [`note_51450440`](https://gitee.com/jermaine/yate/issues/IKJPEK#note_51450440)

     (2026-10-05 22:42:11 +08:00): "the task progress of each batch does not refresh in real time, only from 0 to 100,

     need real-time progress refresh";

  2. user report (2026-10-06): after pressing `Ctrl+C`, the `KeyboardInterrupt` stack trace floods the screen.

- **Review method**: `python-code-review` skill six dimensions + three-tier severity, with mutation testing and

  one-off probes; 6 rounds total (rounds 1, 2 main agent, rounds 3, 4 read-only review subagent, round 5 main agent

  re-review of uncommitted changes, round 6 confirmatory review).

- **Skill gap**: this round created a machine-local copy of a project-level skill — previously the

  `python-code-review` skill required by the `code-review-expert` playbook did not exist in either the repo or the user directory

  (round 1 review empirically failed to load). That copy has been deleted; the skill under `.trae/skills/`

  **was not modified at all** (user explicitly required), and is now taken over by the tracking version provided by master.

## I. Conclusion Overview

| Round | Conclusion | Disposition |
|---|---|---|
| Round 1 (main agent) | 0 CRITICAL / 7 WARNING / 3 SUGGESTION | R-01…R-08 fixed; R-09/R-10 accepted as risks with rationale |
| Round 2 (main agent) | 1 SUGGESTION + 1 trade-off | R-12 fixed (dead member); R-13 accepted and documented |
| Round 3 (read-only review subagent) | 0 CRITICAL / 5 WARNING / 2 SUGGESTION | R-14…R-18 fixed; R-19/R-20 doc corrections |
| Round 4 (read-only review subagent, confirmatory) | 0 CRITICAL / 1 WARNING / 6 SUGGESTION | R-21 (structural defect missed in all four rounds) fixed and AST guard added; R-22…R-27 fixed; **code converged** |
| Round 5 (main agent, re-review of uncommitted changes) | 0 CRITICAL / 2 WARNING / 2 SUGGESTION | R-28 (cancel-signal attribution) fixed; R-29 (stdin race + unverified WIP) fixed; R-30 fixed; R-31 accepted and doc supplemented |
| Round 6 (main agent, confirmatory review) | 0 CRITICAL / 0 WARNING / 1 SUGGESTION | R-32 fixed (README contract encoding supplemented); nothing new |

> R-11 (branch behind master) is not a code defect but a process risk, registered only in

> [legacy-issues.md](legacy-issues.md), so it does not appear in the numbered table above.

> Cumulative: 0 CRITICAL / **15 WARNING** / **16 SUGGESTION** (R-09/R-10/R-13/R-31 are accepted items).

>

> **Numbering convention**: rounds 1–4 follow R-01…R-27; from round 5 it continues as R-28…R-31

> (the uncommitted draft once labeled the page-write race as "R-31"; this record unifies it as R-29, see §V-II).

No CRITICAL. Round 3 performed an equivalence review of the first two rounds' fixes: the `_translation_state()` refactor is

**branch-by-branch equivalent** to before the refactor (no en page / stale / fresh / adopted × `--translate-all` switch × with/without

`--translate-cmd` full-combination check).

## II. Round 1 Findings (defects introduced by this round's own fix prioritized)

| # | Level | Location | Problem | Evidence | Status |
|---|---|---|---|---|---|
| R-01 | `[WARNING]` | `tools/pack/wiki.py` `_ProgressBoard.page_done` | Overall-line text lags the progress bar by one page: `_description()` is evaluated **as an argument** before `update(advance=1)` | Probe sampled `(completed, text)` per page: `delta=1` always holds, only the batch-end `batch_finished()` catches up | ✅ Fixed |
| R-02 | `[WARNING]` | `tests/test_pack_wiki_parallel.py` | Interrupt chain has no test case: the original case let `translate_via_cmd` throw directly, not covering the real chain "child process exits with `0xC000013A` → parent recognizes → CLI 130" | Code reading: the user report took exactly this path | ✅ Fixed |
| R-03 | `[WARNING]` | `tools/pack/wiki.py` `store_manifest` | Manifest write failure reports `WIKI_PAGE_WRITE` (WIKI-0106), `WIKI_MANIFEST_WRITE` (WIKI-0105) is dead code | Inherited from PR !56 P1 (unhandled item) | ✅ Fixed |
| R-04 | `[WARNING]` | `tools/pack/wiki.py` `_read_source_bytes` | Generic `OSError` (permission/disk) reported as "source file disappeared" (WIKI-0102), `WIKI_SOURCE_UNREADABLE` (WIKI-0103) is dead code | Inherited from PR !56 P2 | ✅ Fixed |
| R-05 | `[WARNING]` | `tools/pack/wiki.py` `_translate_pending.finally` | Teardown race: after the main thread clears the failure list, a still-alive worker ① loses messages ② writes bare stderr interleaved after mode restore | Inherited from PR !56 P3 | ✅ Fixed (round 3 completed the second half, see R-16) |
| R-06 | `[WARNING]` | `tools/pack/wiki.py` `needs_translation` / `_prepare_pages` | Decision logic written twice in two places, rules may drift; and this function has no production caller | Inherited from PR !56 P4 | ✅ Fixed (decision unified; call-surface issue see R-14) |
| R-07 | `[WARNING]` | `tools/pack/wiki.py` `_translate_pending` | Empty `plans` → `min(resolve_jobs(...), 0)` → `ThreadPoolExecutor(max_workers=0)` throws `ValueError` | Mutation verification: without the guard clause the case fails with `ValueError` | ✅ Fixed |
| R-08 | `[SUGGESTION]` | same as above | One object with two names (`_ProgressBoard.progress` vs local `display`) | Code reading | ✅ Fixed |
| R-09 | `[SUGGESTION]` | `_run_batch` | Progress-callback exception reuses the translation-failure channel (theoretically misreports as translation failure and aborts the whole round) | Key source already single, only reachable via a rich defect | ⏸ Accepted: adding a separate warning channel is over-defensive |
| R-10 | `[SUGGESTION]` | `_emit_mode` global | Theoretically non-reentrant | Fix requires changing `translate_via_cmd` public signature | ⏸ Accepted: CLI is single run per process, unreachable |

## III. Round 2 Findings (reviewing one's own refactor)

| # | Level | Location | Problem | Evidence | Status |
|---|---|---|---|---|---|
| R-12 | `[SUGGESTION]` | `_PageState` / `_translation_state` | Newly added `COPIED` member and `has_en_source` parameter have no caller passing `True` (preview short-circuits first, rebuild already handled in the `en_bytes` branch) → dead path, and misleads one into thinking "copy" is still handled in the decisioner | Repo-wide search of call sites | ✅ Fixed (removed member and parameter) |
| R-13 | `[SUGGESTION]` | `_INTERRUPT_EXIT_CODES` | Reading `130` also as "interrupted": a custom `--translate-cmd` that uses 130 to mean ordinary failure would be misjudged as whole-round abort | Semantic analysis | ⏸ Accepted and documented (consistent with POSIX convention and `tools.translate` return value) |

## IV. Round 3 Findings (independent read-only review)

| # | Level | Location | Problem | Evidence | Status |
|---|---|---|---|---|---|
| R-14 | `[WARNING]` | `needs_translation` | Zero production callers (only 14 test references), yet the refactor added a sentinel constant `_PREVIEW_TRANSLATE_HOOK`; R-06's closure description misleads one into thinking production uses it | `git grep` confirms no production caller existed before the change | ✅ Fixed (docstring truthfully notes call surface + registry) |
| R-15 | `[WARNING]` | `_translate_pending.finally` comment | Comment claiming "never blocks the interrupt path" is empirically falsified: CPython joins pool threads during interpreter teardown, so exiting while a custom hook swallows SIGINT is still delayed (measured 0.6s → 3.1s, 3s per page) | Probe: main thread threw at 0.58s, teardown 3.07s | ✅ Fixed (comment changed to measured fact; to truly exit immediately needs daemon worker/`os._exit`, out of scope this round, registered as legacy) |
| R-16 | `[WARNING]` | `_translate_pending.finally` ordering | R-05 only fixed half: `_emit_mode = "print"` is **after** drain, so messages arriving after drain enter the queue but no one ever takes them → permanently stranded and lost; restored messages still write bare stderr interleaved | Probe: inject emit after drain → `residue after run: 1` | ✅ Fixed (restore serial strategy before drain; mutation case turns red) |
| R-17 | `[WARNING]` | `tests/test_pack_wiki_errors.py` | Original `test_a_late_worker_failure_is_not_dropped` is vacuously true: it only asserts queue API (put/qsize/drain), unrelated to "can late message reach terminal"; still passes if switched back to list | Mutation: still green after switching container back | ✅ Fixed (changed to inject report after real drain, assert stderr visible + queue empty) |
| R-18 | `[WARNING]` | `README.md` / `README.zh.md` / scheme §6.3 | "only per-batch line output when redirected" disagrees with measurement: `Live.stop()` renders a final frame once, and under non-TTY stderr still has 4 full progress-bar lines (after the per-batch lines) | Main-agent re-review probe (redirect to file) confirms: `translating 25/25 … 100%` + 3 batch lines | ✅ Fixed (both READMEs and scheme changed to "no real-time refresh, prints a final progress bar once at the end") |
| R-19 | `[SUGGESTION]` | scheme §6.2 / §6.8 | Gate count stale (recorded 67/89, actually measured 77/93; title says "final state of review round") | Measured | ✅ Fixed |
| R-20 | `[SUGGESTION]` | scheme §6.9 | Line-number reference `wiki.py:837` points to the pre-R-01-fix location, now invalid | Code reading | ✅ Fixed (changed to function-based reference) |

## V. Round 4 (confirmatory review): code converged, one WARNING missed in all four rounds remains

Round 3's 5 WARNING + 2 SUGGESTION fixes are **all real and mutation-locked** (subagent disproved each: reverting R-01/R-03/R-04/R-16/R-17 turns red), with no new defects introduced. Four-scenario probes

(normal / all-fail / mid-interrupt / worker throws) all have self-consistent end states: `FAILPAGE`

line count == deduplicated line count (exactly once), queue residue 0, `_emit_mode` final value `print`.

| # | Level | Location | Problem | Evidence | Status |
|---|---|---|---|---|---|
| R-21 | `[WARNING]` | `tools/pack/wiki.py` `_translate_pending` | **Missed in all four rounds**: `global _emit_mode; _emit_mode = "collect"` together with `progress.start()`, `ThreadPoolExecutor(...)` are all **before** `try:`; if any throws then `finally` never executes → strategy permanently stuck at `"collect"`, and thereafter **any** translation failure in the process is pushed into an unread queue (silent error) | Subagent probe: after `Live.start()` fails `emit_mode after: collect`, `later serial failure on stderr: False`, `stranded in collector: 1` | ✅ Fixed (all fallible setup moved into `try`, `pool` null-checked; added **AST structural guard** — this defect cannot be triggered by an external activation test) |
| R-22 | `[SUGGESTION]` | `_emit_translate_failure` / drain site | Same failure message rendered two ways: collect path via rich (ANSI highlight), serial path via bare `print` | Probe compared ANSI differences of the two channels | ✅ Fixed (`console.print(..., highlight=False)`) |
| R-23 | `[SUGGESTION]` | `tests/test_pack_wiki_errors.py` | New case's `failing` stub contains a never-triggered `page03` branch (that fixture file has only 1 page), misleads reader into thinking mixed success/failure is covered | Case output first line `wiki: 1 page(s) to translate` | ✅ Fixed (switched to an honest success stub) |
| R-24 | `[SUGGESTION]` | `_COLLECTED_FAILURES` lifecycle | Queue is module-level and never cleared at entry; residue after drain gets printed by the **next** `run()` (misattributed) | Probe: `queue size before run2: 1`, `run2 printed run1 residue` | ✅ Fixed (drain once on entry) |
| R-25 | `[SUGGESTION]` | `README.md` / `README.zh.md` | `--translate-all` is a no-op when **without** `--translate-cmd`; neither README states this, and no case covers it | Probe confirms code has a hint line and behavior is correct (docs/test missing) | ✅ Fixed (both READMEs add half a sentence + new hint-line case) |
| R-26 | `[SUGGESTION]` | three docs | `§6.11` cross-reference dangles (scheme then only had §6.10); index cumulative count disagrees with per-round summary; R-11 missing from numbered table | `git grep "6\.11"` three hits all point to non-existent section | ✅ Fixed (added §6.11, corrected count to 13 WARNING / 13 SUGGESTION, added R-11 row to overview table) |
| R-27 | `[SUGGESTION]` | registry convention | R-10 "accepted as risk" needs empirical basis: non-reentrancy and cross-run odor (R-24) **still unresolved** | Round 4 probe | ✅ Fixed (registry supplemented) |

**Convergence judgment**: fixes converged at the code level (round 1 had 7 → round 4 had 0 new WARNING; the only R-21 in round 4 is a **structural** defect missed in all four rounds, not a regression).

## V-II. Round 5 (main-agent re-review of uncommitted changes): the draft itself does not hold up

> Trigger: the previous session made changes on R-15's "exit delay" and **left them uncommitted in the working tree**;

> at the start of this round `git status` showed only two modifications: `tools/pack/wiki.py` and

> `tests/test_pack_wiki_errors.py`. This section re-reviews **that draft**.

| # | Level | Location | Problem | Evidence | Status |
|---|---|---|---|---|---|
| R-28 | `[WARNING]` | `_run_translate` polling decision / `_translate_pending.finally` | The cancel signal is **process-level global**, and the decision ANDs the emit strategy: `_STOP_TRANSLATIONS.is_set() and _emit_mode == "collect"`. The stage teardown order is `stop.set()` → global set → `pool.shutdown` → `progress.stop()` → `_emit_mode = "print"` → drain; the worker only looks at this condition in polling, **polling falling outside the window never sees the signal**, and the child process runs the whole page (i.e. the cause of R-15's measured 0.6 s → 3.1 s). The same global is visible to any in-process direct call: library code or an extension calling `translate_via_cmd` during a run gets cancelled by someone else's stage | Code reading (HEAD `f531fd0`) + line-by-line check of teardown order | ✅ Fixed: stage **publishes the signal to the worker that owns that translation** via `threading.local` (`_run_batch` publishes, teardown clears), decision no longer looks at emit strategy; direct calls without a stage are naturally uncancellable |
| R-29 | `[WARNING]` | draft as a whole | Draft was never run, three hard flaws: ①`_ProgressBoard(stop=stop)` written **before** `stop = threading.Event()` → `UnboundLocalError`; ② two new cases monkeypatched a **non-existent** `wiki._active_stage_stop` (production symbol is `_stage_local` / `_stage_stop_requested()`); ③ large-page case asserts `result.startswith("# en ")`, but a child process echoing `# en 0` (empty page) also passes → vacuously true | Measured `pytest tests/test_pack_wiki_errors.py` → **4 failed, 28 passed**; `pyright tools/pack/wiki.py` → 2 errors (`reportUnboundVariable` / `reportUnknownArgumentType`) | ✅ Fixed: reversed creation order; cases use `getattr` to publish thread-local; large-page case changed to echo **sha256 + length of the decoded content** |
| R-30 | `[SUGGESTION]` | `_ProgressBoard` | Draft added a `stop` field to the board, while `_run_batch` already receives the same Event — one object from two sources (same kind as R-08) | Code reading | ✅ Fixed (removed field, worker directly publishes the `stop` it received) |
| R-31 | `[SUGGESTION]` | `translate_via_cmd` protocol | The **encoding contract** for stdin/stdout was never written: the parent writes in UTF-8, and if the hook decodes by local encoding it gets garbage (probe: child `sys.stdin.read()` then `.encode('utf-8')` → `UnicodeEncodeError: surrogates not allowed`); both READMEs only say "stdin takes Chinese in, stdout takes English out" | Probe measured | ⏸ Accepted and documented (README supplemented in round 6) |

**stdin pipe ownership (A/B measured, correcting the draft's wrong conclusion)**: `communicate()` closes `Popen.stdin` on the first call with no input (Windows `_stdin_write(None)`, POSIX

`_communicate`) — probe measured `after first communicate -> closed: True`, meaning the writer thread

and the main thread share one pipe. Fixed: the writer sets `proc.stdin = None` as soon as it gets the pipe, leaving ownership

unique. **But this is hardening, not a fix for observable truncation**: A/B measured 3/3 full-page deliveries

(224 KB page → 233484 bytes, including text-mode CRLF expansion), because

`io.BufferedWriter`'s lock keeps that `close()` after the whole write. The draft's comment

"measured 224 KB truncated, surrogate appeared" is wrong (the surrogate came from the child decoding

UTF-8 by local encoding — a probe artifact), and has been corrected in the code comment and case docstring.

**Discriminating-power measurement (mutation testing)**:

| Mutation | Target case | Result |
|---|---|---|
| M1: remove `_run_batch`'s signal publish | `test_a_torn_down_stage_kills_the_child_its_worker_is_waiting_for` | ✅ Turns red (translator survives the whole round, `_wait_for` 5 s fails; this case is the first end-to-end guard on this chain) |
| M2: switch decision back to "global + AND `collect`" | same as above | ❌ **Does not turn red**: the local teardown window is about 100 ms wide, and the worker's 0.2 s polling may still fall inside the window. The old design's exposure surface can only be proven by on-site measurement (R-15), not deterministically reproduced in-process — this is registered truthfully, not pretending it is locked |
| M3: remove `proc.stdin = None` | large-page integrity case | ❌ Does not turn red (see above: A/B 3/3 delivered) — this line is accounted as "hardening" |

## V-III. Round 6 (confirmatory review)

| # | Level | Location | Problem | Status |
|---|---|---|---|---|
| R-32 | `[SUGGESTION]` | `README.md` / `README.zh.md` | Documentation landing for R-31: both READMEs' `--translate-cmd` description supplements encoding (UTF-8), synced in Chinese and English | ✅ Fixed |

Review conclusion: 0 CRITICAL / 0 WARNING. Confirmed line by line that `_run_batch`'s `finally` clears the

thread-local (pool thread reuse doesn't cross-contaminate), `_feed_stdin` only swallows `OSError`

(including `BrokenPipeError`, the child's real exit code is still reported by `communicate`), and the stderr contract leaks no traceback across the four real child-process paths of large-page /

streaming / early-exit / unstartable-shell.

No new defects introduced this round.

## VI. Gate Measurements (real numbers at each round's end)

| Round | Command | Result |
|---|---|---|
| Round 1 | `pyright yate/ tests/ tools/` | `0 errors, 0 warnings, 0 informations` |
| Round 1 | `pytest tests/` + `--cov=yate --cov-fail-under=75` | All green; coverage 91.26% |
| Round 3 | `pytest tests/test_pack_wiki.py tests/test_pack_wiki_errors.py tests/test_pack_wiki_parallel.py tests/test_tools_translate.py` | **93 passed, 1 skipped** (`skipif win32` `[/x]` case) |
| Round 3 | `pyright yate/ tests/ tools/` | `0 errors` |
| Round 4 | `pytest tests/ --cov=yate --cov-fail-under=75` | **1861 passed, 9 skipped**; coverage **91.27%** |
| Round 4 | `pytest tests/test_architecture.py` | **22 passed** |
| Round 4 | `pytest` (wiki four files) `--cov=tools.pack.wiki --cov=tools.translate` | **96 passed, 1 skipped**; tools side **94%** |
| Round 4 | `pyright yate/ tests/ tools/` | `0 errors, 0 warnings, 0 informations` |
| Round 5/6 | `pyright yate/ tests/ tools/` | `0 errors, 0 warnings, 0 informations` |
| Round 5/6 | `pytest tests/ --cov=yate --cov-fail-under=75` | **1933 passed, 9 skipped** in 417.25s; coverage **91.26%** (threshold 75%) |
| Round 5/6 | `pytest tests/test_architecture.py` | **22 passed** (with wiki four files together: **125 passed, 1 skipped**) |
| Round 5/6 | `pytest` (wiki four files) `--cov=tools.pack.wiki --cov=tools.translate` | **103 passed, 1 skipped**; tools side **94%** (`wiki.py` 96%) |

Mutation testing log (each time revert a fix → target case turns red → restore): R-01 single `update`,

R-03 not passing `code`, R-04 reusing passed-in `code`, R-07 removing guard clause, R-16 restoring old order,

R-17 container semantics, R-21 AST guard (moving `_emit_mode = "collect"` back outside the protected region turns red).

Round 3 review additionally ran 8 groups of in-process mutations (including restoring R-01, restoring batch granularity, emptying

`_INTERRUPT_EXIT_CODES`), all turning red as expected. Round 5's M1–M3 see §V-II, of which

**M2, M3 expected not to turn red** (teardown window too wide, pipe lock blocks truncation), accounted truthfully as "not locked".

## VII. Legacy and Limitations

- **Real TTY visual verification absent**: unattended session cannot deliver SIGINT to the console / cannot visually verify;

  page-level advancement and final-frame shape are backed by injected assertions and probes.

- **Exit delay after interrupt**: R-15 located and fixed in round 5 (signal attribution changed to stage-owned).

  Why the old design is hard to deterministically reproduce locally, and why pipe handoff can only be logged as "hardening", see §V-II

  mutations M2 / M3 and §VII.

- **`_emit_mode` global**: R-09/R-10/R-27 — progress-callback exception reuses translation-failure channel

  (only reachable via rich defect), `run()` theoretically non-reentrant, cross-run odor (R-24 already fixed entry drain,

  but the odor itself depends on "two runs sharing the same global", unreachable under CLI single run).

- **Branch behind master**: handled by `merge master` in round 5 (see

  [legacy-issues.md](legacy-issues.md) R-11 entry).

## VIII. Verification Conclusion

- No CRITICAL; round 1's only "self-introduced defect" (R-01) was located by probe and fixed,

  with post-fix behavior locked by mutation testing; round 4's added R-21 is a **missed-in-all-four-rounds** structural defect,

  now locked by AST structural guard.

- Round 3 confirmed: `_translation_state` refactor is **behavior-equivalent** before and after (full-combination check);

  `page_done`'s two-step update showed no text lag under 2 threads × 6000 iterations stress test

  (`lag samples: 0`, final value consistent with text).

- Round 4 confirmed: the six interrupt-chain locations (main thread / worker child process / before and after batch submission /

  writing en page / writing manifest / `push_wiki`'s git child process) **leak no traceback**,

  and all can exit with 130; the only exception is the exit delay recorded in R-15. `tools/translate/cli.py`

  interrupt boundaries (during stdin read, during temp dir cleanup) also cleanly return 130 and leave no temp dir.

- Round 5 confirmed: R-15's exit delay is not "wrong comment" but **decision wired to wrong state** — signal attribution

  changed from process-global to stage-owned, decision no longer coupled with emit strategy; this chain got its first

  end-to-end guard (stage teardown → worker personally kills its own child process, M1 mutation turns red).

  Also corrected two wrong conclusions in the draft: `_ProgressBoard` does not need a `stop` field (R-30),

  "large page truncated / surrogate appeared" does not hold (probe artifact + `io.BufferedWriter` lock).

- Round 6 confirmed: the stderr contract for the four real child-process paths (large page / streaming early-answer / early-exit / shell won't start)

  leaks no traceback; `_run_batch` teardown clears thread-local, pool thread reuse

  doesn't cross-contaminate; encoding contract written into both READMEs (R-31 / R-32).

- Architecture and style: no R1–R13 violations, no new `Protocol`/`TYPE_CHECKING`/`Any`/

  `# type: ignore`/bare `except:`; naming guards not triggered; `tools/`'s `print`

  is existing convention (R12 only constrains `yate/`).

- Known config friction (not introduced this round): `pyproject.toml`'s `addopts = "-q"`叠加 with command-line

  `-q` swallows the pytest summary line; numbers in the review record need `-o addopts=` to be read out.
