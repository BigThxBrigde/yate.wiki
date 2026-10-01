# yate Code Review — Historical Issues (Registered Early, No Date)



## Historical Issues



- [x] When typing, the screen flickers, which affects the input experience; add an anti-jitter mechanism.

- [x] If yate is given a filename that does not exist, the process hangs with no output at all. It should behave like vim and go straight into `enew` to create a new bug.



## Known Design Trade-offs and Guard Limitations (Registered 2026-10-01)



Source: AI review of the semantic capability injection PR (2026-10-01 00:18, round 4 — no blockers, 3 improvement suggestions).

All three are trade-offs or intentional designs already recorded in the proposal document; they will not be fixed for now and will be re-evaluated once the triggering conditions appear.



- [ ] `spawn` verb signature erasure: the `...` in `Callable[..., Worker[object]]` causes call-site keyword

  arguments (`group=` / `exclusive=` / `exit_on_error=`) to lose static spelling validation; currently covered

  by smoke tests as a safety net (6 flow modules, e.g. `yate/document_flows.py`). If the `run_worker` call shapes

  expand or stronger static guarantees are needed, re-evaluate a more specific Callable signature (note that R2 forbids adding new Protocols).

- [ ] The AST guard `_stringified_imprecise` only matches top-level exact forms (`"App[Any]"` /

  `"App[object]"`); it does not catch nested stringified annotations (e.g. `"list[App[Any]]"`); the current repo has no

  such forms, and the scan surface is declared by the proposal (the three top-level locations: variables / parameters / return values).

- [ ] The guard `test_flow_modules_hold_no_app_handle` performs a non-recursive scan

  (`YATE.glob("*.py")`), covering only the `yate/` top level — all L3 flow modules live at the top level, and L2

  (`editor_view/*`) upward dependencies are covered by the R3 guard; when the module layout changes, the scan scope

  and this test's docstring must be reviewed together.
