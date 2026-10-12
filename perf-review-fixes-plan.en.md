# perf Branch Pre-Review Fix Plan (perf-review-fixes)

Source review record: [2026-10-12-perf-profiling.md](../reviews/2026-10-12-perf-profiling.md)

(enh/perf-profiling branch pre-review, APPROVE, 2 MINOR). User instruction

"record, execute the closed-loop process to fix" = approval of this round of fixes (inheriting the perf task's "unattended" pre-authorization,

no longer waiting for confirmation, recorded as a deviation).



## I. Goals and Non-Goals



**Goals**



1. M1: Bound the `cell_width` memoization cache — eliminate the unbounded module-level dictionary, with no regression in the render hot path performance (select based on probe data).

2. M2: Restore `palette.refilter` to a flat `elif` reading style (zero behavioral change, locked by parity tests).



**Non-Goals**



- Do not change the public behavior and signatures of `fuzzy_match` / `_match_lowered`;

- Do not touch the `cell_offsets` / render path algorithm structure;

- Do not add defensive logic beyond "guarding against pathological input".



## II. Alternatives and Rejection Rationale



### M1 Selection (decided by probe, three candidates)



| Candidate | Description | Prediction |
|---|---|---|
| A. `functools.lru_cache(maxsize=…)` | PEP-idiomatic bounded cache, removes hand-written dict | Hit path slightly slower than bare dict (C lru_cache overhead), needs measurement |
| B. Bounded dict + overflow clear | Keeps dict hit speed, `clear()` and refill sentinel when `len >= MAX` | 3-line change, zero new dependencies; degrades to no-cache baseline under thrash |
| C. Maintain status quo (documentation only) | Review self-rated as informational | Rejected, user has instructed to fix |



Implementation takes the probe's better performer (A preferred — idiomatic and removes code; only fall back to B if hit overhead exceeds A's baseline by more than 15%).



### M2



Restore the original `elif` chain shape (`if match … elif commands_mode and hint … else: continue`),

coexisting with the pre-degradation mirror. Reject "reverting to `str.lower()` every time": would give back IKKSHY's measured 2× gain.



## III. Step-by-Step Implementation



| Step | File Changed | Content | Acceptance |
|---|---|---|---|
| 1 | `.trae/reviews/2026-10-12-perf-profiling.md`, `.trae/documents/perf-review-fixes-plan.md`, `.trae/reviews/README.md` | Record + plan persisted, index registration (quick view #41 + round summary table) | `git commit docs` |
| 2 | Temporary probe (%TEMP%, deleted after use) | M1 three-candidate hit path ns/char measurement | Data-driven selection |
| 3 | `yate/editor_view/cells.py` | M1 implemented per selection | Probe re-measurement shows no regression + `pytest tests/test_app_render.py -q` |
| 4 | `yate/editor_view/palette.py` | M2 elif chain restored | `pytest tests/test_app_explorer.py tests/test_app_palette.py -q` |
| 5 | Full gate | pyright / full pytest / probe re-measurement | Exit code 0 |
| 6 | Wrap-up | Plan backfill + README status flip ✅ + point perf-profiling-plan's MINOR registration line to this | `git commit docs` |



## IV. Risks and Rollback



- M1 if lru_cache chosen: behavior is purely equivalent (pure function memoization), the only risk is hit overhead,

  pre-rejected by the probe; if bounded dict chosen: thrash scenario degrades to no-cache baseline (i.e., pre-optimization state),

  acceptable.

- M2 is pure structural reordering, locked by parity tests + palette regression double-check.

- Rollback: each step committed independently, a single `git revert` suffices.



(This plan is a local cache strategy and code-shape adjustment, involving no business flow / architecture / module interaction,

per plan-before-execute §II no Mermaid diagram is included.)



## V. Execution Result Backfill (2026-10-12)



### M1 Selection Probe (three candidates hit path, ns/char, worktree venv)



| Candidate | ascii line | wide-char line |
|---|---|---|
| A dict try/except (status quo) | 75.9 | 106.7 |
| **B lru_cache(4096)** | **72.4** | **106.7** |
| C capped-dict 8192 | 76.7 | 110.0 |



C: lru_cache is faster than the hand-written try/except dict (no exception overhead on the hit path) and bounded —

per the predetermined rule (A preferred), B is selected without triggering the 15% regression clause. C rejected (slower + more code).



### Implementation and Gate



| Step | Commit | Content | Acceptance |
|---|---|---|---|
| 1 | `d123e06` | Review record + plan + index #41 | docs |
| 3 | `534b53d` | M1: removed `_WIDTH_CACHE` hand-written dict, changed `cell_width` to `@lru_cache(maxsize=4096)`, docstring records probe basis | see below |
| 4 | `899407e` | M2: `refilter` restored to flat `elif commands_mode and hint` chain | see below |
| 6 | this commit | Backfill + index status flip ✅ | docs |



- pyright `yate/ tests/ tools/` → 0 errors (exit code 0)

- Targeted: test_app_render + test_app_explorer + test_app_palette +

  test_palette_preview → 63 passed

- Full `pytest tests/ -q` → exit code 0

- Real module performance probe (converted to per-line basis): `cell_width` 0.0085 ms/line (0.009 before),

  `expand_char` 40 lines 0.817 ms (0.81 before) — zero regression

- Temporary probe script deleted (%TEMP%)



### Deviation Record



- No plan deviation. M2 commit classified as `refactor` (pure reading style, zero behavioral change), M1 as `fix`

  (eliminates unbounded global), each committed independently and individually revertible.
