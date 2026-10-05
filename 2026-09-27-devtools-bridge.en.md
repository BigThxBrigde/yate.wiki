# yate Code Review — Logging/devtools Bridge Review (fix/logging-tracing-wt) — 2026-09-27



## Logging/devtools Bridge Review (fix/logging-tracing-wt) — 2026-09-27



> **Scope**: 3 commits on branch `fix/logging-tracing-wt` relative to master (`003263e` driving logging change

> to tracing + removing `App` import; `a35a133` R12 rule + TextualHandler bridge + 2 AST guards;

> `036bd2a` bridge moved to `on_mount`/`on_unmount` lifecycle), cross-reviewed by 2 independent verification subagents,

> all 4 findings confirmed 2/2. After user adjudication all 4 were fixed (with issue 2 upgraded per user instruction to a **real toggle

> gate**: when tracing is disabled, devtools is disabled as well), split across 4 commits: `44972c9` `5d3399d`

> `e754b27` `905385f`. **Overall verdict: no fatal/serious issues; all are suggestion-level.**



- [x] **Guard docstring mounting point outdated (Minor)** —

  [test_architecture.py:395](../../tests/test_architecture.py#L395)

  `test_logging_never_touches_devtools_channel` still states the bridge is mounted in `YateApp.__init__`,

  whereas `036bd2a` has moved it to `on_mount`.

  *✅ Fixed (2026-09-27, `44972c9`) — docstring changed to `on_mount`, consistent with the R12 documentation.*



- [x] **The statement "zero output / bridge does not participate when tracing is off" was too strong (Major, upgraded by user to a real gate)** —

  [app.py](../../yate/app.py) / [architecture-boundaries.md](../rules/architecture-boundaries.md)

  An unconfigured `yate` logger level is NOTSET → effective level inherits root's WARNING, so when tracing is off

  WARNING+ records still reach TextualHandler and (when devtools is connected) get forwarded — the original "zero-cost guarantee"

  statement contradicts the facts.

  *✅ Fixed (2026-09-27, `5d3399d`) — made into a **real toggle** per user instruction: the mounted bridge is now

  `_TracingGatedTextualHandler`, whose `emit` first checks `tracing.is_enabled()`; when tracing is disabled,

  devtools is disabled as well (YATE_TRACE is the sole switch for yate diagnostics). The gate is placed at the handler layer rather than

  the logger layer: changing the logger level would break the test-capture semantics of the `yate.services.extensions` child logger. The guard

  `test_devtools_bridge_forwards_only_while_tracing_enabled` obtains the bridge instance via the real mounting path,

  doubly proving "the mounted one is the gated subclass + dual-state forwarding behavior"; the R12 document's "zero-cost guarantee" section was rewritten as "gate

  semantics".*



- [x] **`on_unmount` removes all TextualHandlers rather than this instance's (Minor)** —

  [app.py on_unmount](../../yate/app.py)

  When multiple App instances in the same process alternate (first mounted without unmounting → second mount dedupes and does not re-mount), the first unloaded one would wrongly remove the still-running instance's bridge.

  *✅ Fixed (2026-09-27, `e754b27`) — bridge stored in `self._devtools_bridge`, `on_unmount`

  removes by identity the handler mounted by this instance (instances do not wrongly remove each other's); `on_mount` defensively removes the old one before re-mounting to

  prevent leaks. The R12 documentation records the identity semantics in sync.*



- [x] **Unnecessary win32 skip in the bridge lifecycle guard (Minor)** —

  [test_architecture.py](../../tests/test_architecture.py)

  `test_devtools_bridge_follows_app_lifecycle` carries a `sys.platform != "win32"` skip, but

  `run_test` uses the platform-independent HeadlessDriver, which does not touch the Windows console driver.

  *✅ Fixed (2026-09-27, `905385f`) — removed the skip (with a comment explaining platform independence), cleaned up the `sys`

  import; runs on Linux/macOS as well.*



### Process Notes (to avoid repeating mistakes)



- **pyright strict caught 10 diagnostics in the first pass** (first version of the gate test): `pytest` not imported at module top,

  private class `_TracingGatedTextualHandler` referenced cross-module, lambda parameter type unknown — refactored to obtain

  the real bridge instance via the public mounting path + top-level import + named functions, eliminating all of them.

- **Verification subagent misread the main repo path**: one verifier claimed app.py "has no mounting logic" — it was actually reading

  the main repo's `<worktree>` (which has no such change) rather than the worktree. When cross-reviewing, the

  worktree absolute path must be explicitly pinned.
