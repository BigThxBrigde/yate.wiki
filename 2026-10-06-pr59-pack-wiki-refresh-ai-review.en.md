# Gitee PR !59 AI Teammate Review Record (pack wiki progress refresh, 2026-10-06)

> **This document is a read-only factual record**: it only records findings and verification conclusions (including empirical evidence), and contains no remediation schedule.

> Remediation plan see

> [pr59-pack-wiki-refresh-review-fixes-plan.md](../documents/pr59-pack-wiki-refresh-review-fixes-plan.md)；

> prior record on the same branch (skill six-dimension, six-round) see

> [2026-10-06-pack-wiki-progress-skill-review.md](2026-10-06-pack-wiki-progress-skill-review.md).

- **Subject**: [Gitee PR !59](https://gitee.com/jermaine/yate/pulls/59)

  (`master` → `fix/pack-wiki-progress-refresh`, issue **IKJPEK**, 30 files),

  comment [`note_51456136`](https://gitee.com/jermaine/yate/pulls/59#note_51456136_conversation_191435254)

  conversation 191435254 (author `PR观察者` / `pull_review_bot_...`, 2026-10-06 16:04:19 +08:00,

  last updated 16:17:27).

- **Retrieval method**: Gitee API `repos/jermaine/yate/pulls/59/comments` (the page itself does not expand the comment body;

  scraping the page only yields a summary; same approach as the PR !57 round). The comment is of type `pr_comment`, with no line number given,

  and its position information was taken from the code snippet itself.

- **Trigger**: The user posted `@pull_review_bot /review` under PR !59 (`note_51456134`).

## I. Self-Assessment Conclusion (Registered As-Is)

| Review Rule | Conclusion |
|---|---|
| Functionality and Logic | ❌ Failed |
| Security | ✅ Passed |
| Performance | ✅ Passed |
| Maintainability | ⚠️ To be optimized |

AI teammate conclusion: **⛔ 1 blocker + 3 improvement items**, risk level `high`, on the grounds that "under real-world parallel-translation scenarios,

single-page latency far exceeds 0.2 s, and output would be misjudged as lost".

## II. Four Findings This Round and This-Repo Verification Conclusions

| # | Level | Location | Problem Stated in Review | This-Repo Verification | Disposition |
|---|---|---|---|---|---|
| B1 | ⛔ Blocker | `tools/pack/wiki.py` `_run_translate` polling | Polling repeatedly calls `proc.communicate(timeout=...)`; after the first timeout `_communication_started` is already set, subsequent calls take the "wait only, do not read pipe" branch, `output` becomes `(None, None)`, and a successful translation is misreported as `error[WIKI-0201]` | ❌ **False positive**: the mechanism description does not match the CPython implementation and cannot be reproduced on a real subprocess (evidence in §III) | Do not change the polling implementation; **adopt its testing suggestion** and add a slow real-subprocess case to pin down this behavior (§IV) |
| I1 | ⚠️ Improvement | `_terminate` | `proc.wait()` has no timeout fallback; when the subprocess is uninterruptible the worker hangs permanently, offsetting the benefits of the exit-latency governance | ✅ True: inconsistent with the repo's existing convention (`yate/editor_term/pty_proc.py` adds a timeout to `wait`) | ✅ Fixed (added `_TERMINATE_WAIT_S` + timeout warning + test case) |
| I2 | ⚠️ Improvement | `_translate_pending` entry drain | At entry, `console.print(message, markup=False)` omits `highlight=False`, inconsistent with the `finally` rendering (the R-22 invariant is broken at the second site) | ✅ True: `wiki.py` has two drains, one with `highlight=False` and one without | ✅ Fixed (completed at one site + AST structural guard) |
| I3 | ⚠️ Improvement | `_run_translate.finally` | Comment claims "Never let the writer outlive the call", but after `feeder.join(timeout=_STOP_POLL_S)` times out it silently gives up; comment and behavior disagree, worst case an extra 0.2 s per page | ✅ True (the comment does promise something it cannot do) | ✅ Fixed (comment rewritten to truthfully describe; no extra change to pipe ownership to avoid conflict with R-29's handoff semantics) |

Conclusion: **0 blockers (1 false positive) / 3 improvements fixed**.

## III. Evidence for B1 (Review Conclusion Does Not Hold)

### 3.1 The Mechanism Described in the Review Does Not Match the CPython Implementation

The review claims "a subsequent call will take the `_try_wait` branch, returning `(None, None)` directly without reading the pipe again".

Empirical testing of this repo's interpreter (`python --version` → `CPython 3.13.2`, `requires-python = ">=3.12"`)

shows **no such branch exists** in the source of `subprocess.Popen.communicate`: the timeout merely makes

`finally: self._communication_started = True` take effect early; the reading threads and

`_stdout_buffer` / `_stderr_buffer` are all preserved; the next call with timeout re-enters

`_communicate`, **re-joins the reading threads and takes values from the buffer** (Windows implementation:

`_readerthread` is not recreated after its first start → `join(Remaining)` → `_stdout_buffer.getvalue()`).

### 3.2 Reproduction Attempt on a Real Subprocess: Output Intact

A one-off probe `_probe_comm.py` (deleted) fully reproduced the scenario described in the review — the subprocess

**sleeps 1.0 s** (far exceeding `_STOP_POLL_S = 0.2`) before returning a 200 KB answer; the parent feeds 100 KB of

stdin first, then polls with a 0.2 s timeout:

```text

timeout #1 … timeout #4            （4 次轮询超时，_communication_started=True）

poll timeouts: 4

stdout len: 200006   repr head: '# en\nxxxxx'

stderr: ''      returncode: 0

verdict: OK, output intact

```

That is: slow speed + large output + multiple timeouts, and `stdout` is **letter-for-letter intact**. The probe also proves that the stdin side

(writer thread handoff) had no truncation.

### 3.3 The Adopted Part

The review's criticism of the **testing** holds: the existing real-subprocess cases either return immediately or only cover a single page, and do not cover

"single-page latency far exceeds the polling interval yet there is output". This gap is filled by the new case (`tests/test_pack_wiki_errors.py`,

see §IV), so that even if some future interpreter version truly switches to short-circuit returns, the suite will turn red immediately.

### 3.4 Scope-of-Evidence Statement (Registered Truthfully)

- 3.13.2 has been empirically tested locally (table above); **the `subprocess.py` source for CPython 3.12 was not obtained**

  (both `web_fetch` attempts timed out at 10 s), so 3.12 was not separately evidenced — but this repo's gate and CI actually

  run interpreter 3.13.2, so the conclusion holds for this repo.

- Not visually verified under a real TTY (this session is unattended), but this item does not involve terminal rendering.

## IV. Changes and Gate Measurements

### 4.1 Changes

| Item | Content |
|---|---|
| Code | `tools/pack/wiki.py`: `_terminate` changed to **return** a note of "kill not effective" (no longer written directly to the terminal by the worker), wait carries budget `_TERMINATE_WAIT_S`; the timeout-failure message inlines this note; entry drain adds `highlight=False`; `feeder.join` comment rewritten to truthfully describe |
| Test | `tests/test_pack_wiki_errors.py`: slow large-output real-subprocess case (B1 pin), kill-resistant case (I1), two-drain rendering-parameter-consistency AST guard (I2); `tests/test_pack_wiki_parallel.py`: two process stubs accept and record the `wait` budget, torn-down-stage case asserts the budget is used |
| Commit | `6f036cd` (first fix) → `23f536a` (post-review correction, see §4.3) |

### 4.2 Gate (measured inside worktree, interpreter `.venv\Scripts\python.exe`)

| Command | Result |
|---|---|
| `pyright yate/ tests/ tools/` | **0 errors, 0 warnings, 0 informations** |
| `pytest tests/ -o addopts= -q --cov=yate --cov-fail-under=75` | **1950 passed, 9 skipped** in 456 s; coverage **91.25%** (threshold 75%) |
| `pytest tests/test_architecture.py -o addopts= -q` | **22 passed** |
| `pytest` (wiki four files) | **106 passed, 1 skipped** (`skipif win32` `[/x]` case) |

Mutation testing (revert fix → target guard turns red → restore):

| Mutation | Target Case | Result |
|---|---|---|
| M1: remove the timeout budget from `proc.wait()` | `test_a_child_that_ignores_the_kill_is_announced_not_waited_on` + `test_a_torn_down_stage_kills_the_child_its_worker_is_waiting_for` | ✅ both turn red simultaneously |
| M2: remove `highlight=False` from entry drain | `test_every_drained_failure_is_rendered_the_same_way` | ✅ turns red (reports the missing keyword argument) |

### 4.3 First Fix Rejected by Self-Review (Record Retained)

The first version (`6f036cd`) directly `print`ed "kill not effective" to stderr, and an independent review round found three issues,

fixed in `23f536a`:

1. **Silent regression (most severe)**: the two process stubs in `tests/test_pack_wiki_parallel.py` still used

   `wait(self)`, so the worker's teardown threw `TypeError` instead of `KeyboardInterrupt`; the main thread had by then

   left the thread pool, the exception was swallowed, and **the full suite still went all-green** — i.e., the first version's gate "green" was fake. Stubs now take

   the budget parameter and the torn-down-stage case asserts the budget is used (that path previously had no observer at all).

2. **Contract violation**: the worker writing directly to stderr would interleave into rich's live redraw region (existing invariant: only the main thread prints during the parallel phase).

   Changed to `_terminate` returning a note, merged by the caller into that page's failure message.

3. **Comment still not truthful**: in I3's comment rewrite, "no longer touches the subprocess after detached" was wrong —

   that stream is the subprocess's stdin. Rewritten to describe truthfully (the daemon thread still holds its own handle).

> Lesson archived: **"unsynced stub + exception swallowed by pool" can fool the full suite**, so when changing signatures across files one must synchronously

> search all stubs, and add explicit assertions to paths where "the main thread has left".

## V. Leftovers and Limitations

- **3.12 not evidenced**: see §3.4; if needed later, a source comparison can be added in a networked environment.

- **Real-TTY visual verification absent**: per the limitation carried over from the prior record; an unattended session cannot deliver SIGINT for visual verification.

- B1 is booked as "false positive + added test", **not as a fixed defect**; if the PR bot re-reviews, cite the empirical data in §3.1/§3.2

  in the reply.

- **O-1 (newly found this review round, pre-existing issue, out of scope this round)**: `--translate-cmd` goes through

  `shell=True`, so `kill()` kills the shell itself; under POSIX the actual translator is a grandchild process, which becomes

  an orphan and keeps holding stdin (after the parent exits, writes simply get BrokenPipe, but the child does outlive

  `_terminate`'s reclamation window). A real fix needs a process group (`start_new_session=True` /

  `os.killpg`) or a Windows Job Object, which is a selection change and is registered as a separate item.

- **O-2 (pre-existing)**: under the kill-resistant scenario, `_feed_stdin`'s daemon thread may still block on

  `stream.write`, leaking at most one thread and one handle per page, dying with process exit; similarly, child processes not reclaimed after timeout make `Popen.__del__` raise `ResourceWarning` (`pyproject.toml` only sets

  `RuntimeWarning` to error, so it does not blow up).

- **O-3 (pre-existing, not introduced this round)**: `_emit_translate_failure`'s docstring claims

  "both paths output the same plain text", but the rich path wraps per `Console.width`, so long failure messages

  (which embed the full subprocess stderr) do not have an identical terminal form across the two paths; this round's AST guard

  only guarantees rich-vs-rich consistency.
