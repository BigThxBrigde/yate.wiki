# Gitee PR !59 AI Teammate Review Record (pack wiki progress refresh, 2026-10-06)


> **This document is a read-only factual record**: it only records findings and verification conclusions (including empirical evidence), with no remediation schedule.

> For the remediation plan, see

> [pr59-pack-wiki-refresh-review-fixes-plan.md](../documents/pr59-pack-wiki-refresh-review-fixes-plan.md)；

> For the preceding record on the same branch (skill six-dimension, six-round) see

> [2026-10-06-pack-wiki-progress-skill-review.md](2026-10-06-pack-wiki-progress-skill-review.md).



- **Target**: [Gitee PR !59](https://gitee.com/jermaine/yate/pulls/59)

  (`master` → `fix/pack-wiki-progress-refresh`, issue **IKJPEK**, 30 files),

  comment [`note_51456136`](https://gitee.com/jermaine/yate/pulls/59#note_51456136_conversation_191435254)

  conversation 191435254 (author `PR观察者` / `pull_review_bot_...`, 2026-10-06 16:04:19 +08:00,

  last updated 16:17:27).

- **Retrieval method**: Gitee API `repos/jermaine/yate/pulls/59/comments` (the page itself does not expand the comment body;

  scraping the page only yields a summary; same approach as the PR !57 round). The comment is a `pr_comment`, with no line number given,

  so positional information is taken from its code snippet itself.

- **Trigger**: the user posted `@pull_review_bot /review` under PR !59 (`note_51456134`).



## I. Review Self-Assessment Conclusion (registered as-is)



| Review rule | Conclusion |
|---|---|
| Functionality and logic | ❌ Failed |
| Security | ✅ Passed |
| Performance | ✅ Passed |
| Maintainability | ⚠️ To be optimized |



AI teammate conclusion: **⛔ 1 blocker + 3 improvements**, risk level `high`, on the grounds that "under real-world parallel translation scenarios,

single-page latency far exceeds 0.2 s, and output would be falsely judged as lost".



## II. Four Findings This Round and This Repo's Verification Conclusions



| # | Level | Location | Problem Stated in Review | Repo Verification | Disposition |
|---|---|---|---|---|---|
| B1 | ⛔ Blocker | `tools/pack/wiki.py` `_run_translate` polling | Polling repeatedly calls `proc.communicate(timeout=...)`; after the first timeout `_communication_started` is already set, subsequent calls take the "wait only, don't read the pipe" branch, `output` becomes `(None, None)`, and a successful translation is falsely reported as `error[WIKI-0201]` | ❌ **False positive**: the mechanism description does not match the CPython implementation and cannot be reproduced on a real subprocess (§III evidence) | Do not change the polling implementation; **adopt its testing suggestion**, add a slow real-subprocess case to pin the behavior (§IV) |
| I1 | ⚠️ Improvement | `_terminate` | `proc.wait()` has no timeout fallback; when the subprocess is not interruptible the worker hangs permanently, negating the gains of exit-latency governance | ✅ True: inconsistent with the repo's existing convention (`yate/editor_term/pty_proc.py` adds a timeout to `wait`) | ✅ Fixed (added `_TERMINATE_WAIT_S` + timeout warning + test case) |
| I2 | ⚠️ Improvement | `_translate_pending` entry drain | At entry `console.print(message, markup=False)` omits `highlight=False`, inconsistent with the `finally` rendering (R-22's invariant is broken at the second site) | ✅ True: `wiki.py` has two drains, one with `highlight=False` and one without | ✅ Fixed (added at one site + AST structural guard) |
| I3 | ⚠️ Improvement | `_run_translate.finally` | The comment claims "Never let the writer outlive the call", but after `feeder.join(timeout=_STOP_POLL_S)` times out it silently gives up; comment and behavior disagree, worst case +0.2 s per page | ✅ True (the comment indeed promises something it cannot deliver) | ✅ Fixed (comment changed to describe reality; no extra change to pipe ownership, to avoid conflicting with R-29's handoff semantics) |



Conclusion: **0 blockers (1 false positive) / 3 improvements fixed**.



## III. Evidence for B1 (review conclusion does not hold)



### 3.1 The Mechanism Described in the Review Does Not Match the CPython Implementation



The review claims "a subsequent call will take the `_try_wait` branch, directly returning `(None, None)` without reading the pipe again".

On the actual interpreter in this repo (`python --version` → `CPython 3.13.2`, `requires-python = ">=3.12"`),

such a branch **does not exist** in the source of `subprocess.Popen.communicate`: timeout merely causes

`finally: self._communication_started = True` to take effect early, while the reader threads and

`_stdout_buffer` / `_stderr_buffer` are all retained; the next call with timeout re-enters

`_communicate`, **re-joins the reader thread and takes values from the buffer** (Windows implementation:

`_readerthread` is not rebuilt after first start → `join(Remaining)` → `_stdout_buffer.getvalue()`).



### 3.2 Reproduction Attempt on a Real Subprocess: Output Intact



A one-shot probe `_probe_comm.py` (now deleted) fully replicated the scenario described in the review — the subprocess

**sleeps 1.0 s** (far beyond `_STOP_POLL_S = 0.2`) before returning a 200 KB answer; the parent feeds 100 KB of

stdin first, then polls with a 0.2 s timeout:



```text

timeout #1 … timeout #4            （4 次轮询超时，_communication_started=True）

poll timeouts: 4

stdout len: 200006   repr head: '# en\nxxxxx'

stderr: ''      returncode: 0

verdict: OK, output intact

```



That is: slow + large output + multiple timeouts, and `stdout` is **byte-for-byte intact**. The probe also proves the stdin side

(writer thread handoff) is not truncated.



### 3.3 Adopted Portion



The review's criticism of **testing** holds: the existing real-subprocess cases either return immediately or cover only one page, not

"single-page latency far exceeds the polling interval and there is output". This gap is filled by the new case (`tests/test_pack_wiki_errors.py`,

see §IV), so that even if some future interpreter version truly switches to short-circuit returns, the suite will turn red immediately.



### 3.4 Evidence Scope Statement (registered faithfully)



- 3.13.2 has been verified locally (table above); **the CPython 3.12 `subprocess.py` source was not obtained**

  (both `web_fetch` attempts timed out at 10 s), so 3.12 was not separately evidenced — but this repo's gate and CI actually

  run on interpreter 3.13.2, so the conclusion holds for this repo.

- Not visually verified on a real TTY (this session is unattended), but this point does not involve terminal rendering.



## IV. Changes and Gate Verification (empirical)



### 4.1 Changes



| Item | Content |
|---|---|
| Code | `tools/pack/wiki.py`: `_terminate` changed to **return** the note "kill did not take effect" (no longer writing to the terminal directly from the worker), wait carries a budget `_TERMINATE_WAIT_S`; timeout failure message inlines that note; entry drain adds `highlight=False`; `feeder.join` comment changed to describe reality |
| Tests | `tests/test_pack_wiki_errors.py`: slow large-output real-subprocess case (B1 pin), kill-resistant case (I1), two-site drain rendering-parameter consistency AST guard (I2); `tests/test_pack_wiki_parallel.py`: two process stubs accept and record the `wait` budget, torn-down-stage case asserts the budget is used |
| Commit | `6f036cd` (first fix) → `23f536a` (post-review correction, see §4.3) |



### 4.2 Gate (verified in worktree, interpreter `.venv\Scripts\python.exe`)



| Command | Result |
|---|---|
| `pyright yate/ tests/ tools/` | **0 errors, 0 warnings, 0 informations** |
| `pytest tests/ -o addopts= -q --cov=yate --cov-fail-under=75` | **1950 passed, 9 skipped** in 456 s; coverage **91.25%** (threshold 75%) |
| `pytest tests/test_architecture.py -o addopts= -q` | **22 passed** |
| `pytest` (wiki four files) | **106 passed, 1 skipped** (`skipif win32` `[/x]` case) |



Mutation testing (revert fix → target guard turns red → restore):



| Mutation | Target case | Result |
|---|---|---|
| M1: remove the timeout budget from `proc.wait()` | `test_a_child_that_ignores_the_kill_is_announced_not_waited_on` + `test_a_torn_down_stage_kills_the_child_its_worker_is_waiting_for` | ✅ both turn red simultaneously |
| M2: remove `highlight=False` from the entry drain | `test_every_drained_failure_is_rendered_the_same_way` | ✅ turns red (reports the missing keyword argument) |



### 4.3 First Fix Rejected by Self-Review (record retained)



The first version (`6f036cd`) `print`ed "kill did not take effect" directly to stderr, and an independent review round found three problems,

fixed in `23f536a`:



1. **Silent regression (most severe)**: the two process stubs in `tests/test_pack_wiki_parallel.py` still used

   `wait(self)`, so the worker's teardown threw `TypeError` instead of `KeyboardInterrupt`; the main thread had by then

   left the thread pool, the exception was swallowed, and **the full suite still went all green** — i.e. the first version's gate "green" was fake. The stub was given a

   budget parameter and the torn-down-stage case asserts the budget is used (that path previously had no observer at all).

2. **Contract violation**: the worker writing stderr directly would interleave into rich's live redraw region (existing invariant: only the main thread prints during the parallel phase). Changed to `_terminate` returning the note, merged by the caller into that page's failure message.

3. **Comment still not truthful**: in I3's comment rewrite, "no longer touches the subprocess after detached" was wrong —

   that stream is precisely the subprocess's stdin. Changed to describe reality (the daemon thread still holds its own handle).



> Lesson on file: **"unsynced stub + exception swallowed by pool" can fool the full suite**, so when changing a signature across files you must synchronously

> search all stubs, and add explicit assertions to the "main thread has left" path.



## V. Leftover and Limitations



- **3.12 not evidenced**: see §3.4; if needed later, a source comparison can be added in a networked environment.

- **Real TTY visual verification absent**: inherits the limitation of the preceding record; an unattended session cannot deliver SIGINT for visual verification.

- B1 is booked as "false positive + added test", **not counted as a fixed defect**; if the PR bot re-reviews, cite the empirical data of §3.1/§3.2 in reply.

- **O-1 (newly found this review round, pre-existing issue, out of scope for this round)**: `--translate-cmd` goes through

  `shell=True`, `kill()` kills the shell itself, and under POSIX the real translator is a grandchild process that becomes

  an orphan and keeps holding stdin (after the parent exits, writes just get BrokenPipe, but the child does outlive

  `_terminate`'s reclamation window). A real fix needs process groups (`start_new_session=True` /

  `os.killpg`) or a Windows Job Object, which is a design choice change, logged as a separate item.

- **O-2 (pre-existing)**: under the kill-resistant scenario the daemon thread of `_feed_stdin` may still block on

  `stream.write`, leaking at most one thread and one handle per page, dying with process exit; likewise subprocesses not reclaimed after timeout will make `Popen.__del__` raise `ResourceWarning` (`pyproject.toml` only sets

  `RuntimeWarning` to error, so it does not blow up).

- **O-3 (pre-existing, not introduced this round)**: `_emit_translate_failure`'s docstring claims

  "both paths output the same plain text", but the rich path wraps per `Console.width`, and long failure messages

  (which embed the full subprocess stderr) do not have identical terminal forms across the two paths; this round's AST guard

  only guarantees rich-vs-rich consistency.
