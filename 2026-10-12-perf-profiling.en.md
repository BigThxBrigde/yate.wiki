---
title: enh/perf-profiling branch pre-review (issue IKKSHY performance fix branch)

date: 2026-10-12

scope: branch-review

status: pass

---



# enh/perf-profiling branch pre-review (2026-10-12)



> Review target: branch `enh/perf-profiling` (issue IKKSHY performance analysis and fix), merge-base

> `4342b2c`, 7 files +427−44 (4 code / 2 test / 1 plan doc); master merge

> (`a0fc004`) did not touch the same batch of files, so the reviewed diff is the final state.

> Review method: `pr-review` skill (Gitee PR Review Bot six-dimensional framework), all gates measured live and exit codes taken,

> not relying on documentation records.

> Fix handling: see [perf-review-fixes-plan.md](../documents/perf-review-fixes-plan.md)

> (records and plan cross-link; this document only records facts, no scheduling).



## I. Gate Measurements



| Gate | Result | Exit Code |
|---|---|---|
| `python -m pyright yate/ tests/ tools/` | 0 errors, 0 warnings, 0 informations | 0 |
| `python -m pytest tests/ -q` | All green (including 28 architecture cases; plus multiple rounds of stress testing 4/4 stable green) | 0 |
| Coverage | 92% (≥75% threshold) | — |
| Smoke | Pilot-driven application-level tests (test_app_render / test_app_palette / test_app_explorer, etc.) all green | — |



## II. Conclusion



**Overall: APPROVE** (AI pre-review; merge decision belongs to humans).



No BLOCKER / MAJOR. 2 MINOR items (next section); both behavior-equivalent and locked by guard tests, non-blocking for merge.



## III. Findings



### M1 (MINOR) `yate/editor_view/cells.py` — `_WIDTH_CACHE` unbounded module-level dict



The memoization dict in `cell_width` (`../../yate/editor_view/cells.py:35`) has no eviction policy, so pathological input (a very large deduplicated character stream) can grow without bound. Mitigating facts: the unicodedata category is fixed with the interpreter's Unicode table, and the mapping is a pure function; in practice it is bounded by the set of distinct characters that appear in a session (on the order of thousands), which is documented in comments. Qualified as informational — this review nonetheless registers it, and per user instruction it is taken into the closed-loop fix (bounding it, see plan M1).



### M2 (MINOR) `yate/editor_view/palette.py` — read-feel change in `refilter` hit branch



The pre-demotion optimization changed the hint branch from flat `elif` to early-continue nesting (`../../yate/editor_view/palette.py:291-303`). Behavior equivalence is locked by the `_match_lowered` ≡ `fuzzy_match` parity test and existing palette regression tests; a pure readability issue (see plan M2).



## IV. Positive Findings



- All three optimizations were located and accepted via cProfile/timeit measurements (render geometry 24.1→0.7 ms/frame, palette refilter 15.2→7.6 ms/keystroke), with equivalence guard tests first locking down the arithmetic contract;

- The three perf commits are mutually independent and can be reverted individually; the pre-existing test race exposed during stress testing (`test_new_file_and_folder_from_explorer`) was fixed separately with clear attribution (master detached control as evidence, not introduced by this branch);

- Zero architecture-boundary touches (all changes fall within `editor_view/*` L2 internals, R1–R13 guard surface all green).
