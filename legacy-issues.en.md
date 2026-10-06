# yate Code Review — Historical Issues (Early Registration, No Date)



## Historical Issues



- [x] Screen flickers during input, hurting the typing experience — add a debounce mechanism.

- [x] When yate is given a non-existent filename, the process hangs with no output. Should behave like vim and open a new buffer via `enew` instead.



## Known Design Trade-offs and Guard Limitations (Registered 2026-10-01)



Source: AI review of the semantic-capability-injection PR (2026-10-01 00:18, round 4 — no blockers, 3 improvement suggestions).

All three are trade-offs or intentional designs already registered in the plan document; not fixed for now — to be re-evaluated if their trigger conditions appear.



- [ ] `spawn` verb signature erasure: the `...` in `Callable[..., Worker[object]]` strips static spell-checking from call-site keyword arguments (`group=` / `exclusive=` / `exit_on_error=`). Currently covered by smoke tests (6 flow modules, e.g. `yate/document_flows.py`). Re-evaluate a more specific Callable signature if `run_worker` call shapes expand or stronger static guarantees are needed (note R2 forbids adding new Protocols).

- [ ] AST guard `_stringified_imprecise` only matches top-level exact forms (`"App[Any]"` / `"App[object]"`), and does not capture nested stringified annotations (e.g. `"list[App[Any]]"`); the repo currently has no such form, and the scan surface is already declared by the plan (three top-level sites: variable / parameter / return value).

- [ ] Guard `test_flow_modules_hold_no_app_handle` is a non-recursive scan (`YATE.glob("*.py")`), covering only the `yate/` top level — L3 flow modules all reside at the top level, while L2 (`editor_view/*`) upward dependencies are covered by the R3 guard; when module layout changes, the scan scope and this test's docstring must be re-reviewed in sync.



## Pack Wiki Progress Refresh and Ctrl+C Governance: Review-Round Issues (Registered 2026-10-06)



> **Moved out**: Findings and item-by-item evidence from this round's skill review are registered per `doc-conventions.md` §2 in a standalone review record [2026-10-06-pack-wiki-progress-skill-review.md](2026-10-06-pack-wiki-progress-skill-review.md). The fix plan and execution log are in [pack-wiki-progress-refresh-plan.md](../documents/pack-wiki-progress-refresh-plan.md) §6.8–§6.12. This section retains only the tracking pointers and the still-unaddressed process risks.



- **Tracking pointers for this round**: The status of R-01…R-32 follows the disposition table in the [review record](2026-10-06-pack-wiki-progress-skill-review.md) §2 / §3 / §4 / §5.2 / §5.3 / §6.5 and the plan; accepted items are R-09 / R-10 / R-13 / R-31 (with reasons), the rest are fixed.
- **R-11 · Branch behind master** → ✅ Disposed (2026-10-06 round 5: `merge master`, the only conflict was a duplicate #29/#30 in the reviews index, resolved: smoke review keeps 30, this round shifts to 31).
- **R-15 · Exit delay after interruption** → ✅ Disposed (2026-10-06 located in round 5, landed in round 6: the cancellation signal is now published by the stage to the worker owning that translation via `threading.local`, so the judgment no longer depends on the emit strategy — the old design was only visible within a roughly 100 ms-wide shutdown window, and polling outside that window never saw the signal).
- **skill relocation** → ✅ Disposed (2026-10-06: the skill copy this session had created under `.codebuddy/skills/` has been deleted; the skill under `.trae/skills/` was **left unchanged**, per the user's explicit request).



### Process Risks (Not Code Defects, Still Unaddressed)



- [ ] **Cross-session unverified changes**: Round 5's changes were left uncommitted in the worktree and never run (4 red + a tautological assertion + reference to a nonexistent symbol), yet this file's pointer had already been booked as "fixed". The closing gate must be run to completion by the main agent before booking; a non-empty `git status` counts as incomplete.

- [ ] **Lack of real-TTY visual verification**: An unattended session cannot deliver SIGINT or visually verify page-level progress and the final frame shape, and can only rely on injected assertions and probes for endorsement (this round reuses the same leftover from round 4).

- [ ] **R-29's pipe handoff is hardening, not a fix**: `proc.stdin = None` removes the race where the main thread's `communicate()` shares one pipe with the write-side thread, but A/B testing showed 3/3 full-page deliveries (relying on `io.BufferedWriter`'s lock) with no observable truncation to serve as a discriminator. If someone later reverts this line, the test case will not turn red — this is a booking note, not an omission.
