# yate Code Review — Logging/devtools Bridge Review (fix/logging-tracing-wt) — 2026-09-27

## Logging/devtools Bridge Review (fix/logging-tracing-wt) — 2026-09-27

> **Scope**: 3 commits on branch `fix/logging-tracing-wt` relative to master (`003263e` driver logging
> switched to tracing + removed the `App` import; `a35a133` R12 rule + TextualHandler bridge + 2 AST
> guards; `036bd2a` bridge moved to the `on_mount`/`on_unmount` lifecycle), cross-checked by 2
> independent verification subagents, all 4 findings confirmed 2/2. After the user's ruling, all 4 were
> fixed (finding 2 was upgraded per the user's instruction into a **real toggle gate**: devtools is
> disabled whenever tracing is disabled), delivered as 4 commits: `44972c9` `5d3399d`
> `e754b27` `905385f`. **Overall verdict: no fatal/severe issues; everything is suggestion-level.**

- [x] **Guard docstring's mount point outdated (Minor)** —
  [test_architecture.py:395](../../tests/test_architecture.py#L395)
  `test_logging_never_touches_devtools_channel` still said the bridge is mounted in `YateApp.__init__`,
  whereas `036bd2a` had already moved it to `on_mount`.
  *✅ Fixed (2026-09-27, `44972c9`) — docstring changed to `on_mount`, consistent with the R12 docs.*

- [x] **"Zero output / bridge not involved when tracing is off" claim too strong (Major, upgraded to a real gate per user instruction)** —
  [app.py](../../yate/app.py) / [architecture-boundaries.md](../rules/architecture-boundaries.md)
  An unconfigured `yate` logger has level NOTSET → effective level inherited from root's WARNING, so
  with tracing off, WARNING+ records still reach TextualHandler and are (when devtools is connected)
  forwarded — the original "zero-cost guarantee" claim contradicted the facts.
  *✅ Fixed (2026-09-27, `5d3399d`) — made into a **real toggle** per the user's instruction: the
  mounted bridge was changed to `_TracingGatedTextualHandler`, whose `emit` first checks
  `tracing.is_enabled()`; tracing disabled means devtools disabled (YATE_TRACE is the single switch
  for yate diagnostics). The gate sits at the handler layer rather than the logger layer: changing the
  logger level would break the test-capture semantics of the `yate.services.extensions` child logger.
  The guard `test_devtools_bridge_forwards_only_while_tracing_enabled` obtains the bridge instance
  through the real mount path, doubly demonstrating "the mounted handler is the gated subclass + the
  two-state forwarding behavior"; the R12 docs' "zero-cost guarantee" section was rewritten as "gate
  semantics".*

- [x] **`on_unmount` removes all TextualHandlers rather than this instance's (Minor)** —
  [app.py on_unmount](../../yate/app.py)
  When multiple App instances alternate within the same process (first one mounted and not removed →
  later one deduplicated and not mounted again), the first one to unmount would wrongly remove the
  bridge still running on the other instance.
  *✅ Fixed (2026-09-27, `e754b27`) — the bridge is stored in `self._devtools_bridge`, and
  `on_unmount` removes by identity only the handler this instance mounted (instances never remove each
  other's); `on_mount` defensively removes any old bridge before re-mounting to prevent leaks. The R12
  docs were updated to record the identity semantics.*

- [x] **Unnecessary win32 skip on the bridge lifecycle guard (Minor)** —
  [test_architecture.py](../../tests/test_architecture.py)
  `test_devtools_bridge_follows_app_lifecycle` carried a `sys.platform != "win32"` skip, but
  `run_test` uses the platform-agnostic HeadlessDriver and never touches the Windows console driver.
  *✅ Fixed (2026-09-27, `905385f`) — removed the skip (comment explains the platform
  independence), cleaned up the `sys` import; runs equally on Linux/macOS.*

### Process Notes (to prevent recurrence)

- **pyright strict caught 10 diagnostics in the first version** (first version of the gate test):
  `pytest` not imported at module top, cross-module reference to the private class
  `_TracingGatedTextualHandler`, unknown lambda parameter types — refactored to obtain the real
  bridge instance via the public mount path + top-level imports + named functions, all eliminated.
- **Verification subagent false positive from reading the main repo path**: one verifier claimed
  app.py had "no mount logic" — in fact it had read the main repo `d:\Programming\yate` (without this
  change) instead of the worktree. Cross-checks must explicitly pin down the worktree's absolute path.
