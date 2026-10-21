# full-repo-audit Optimization Report Remediation Plan (2026-10-17 Snapshot #44)

Source review: [`2026-10-17-full-repo-audit.md`](../reviews/2026-10-17-full-repo-audit.md)

(Full-repo defect-hunt optimization report: 0 defects / 5 suggestions; baseline `cd2ca00`, branch `enh/full-repo-audit`.)

Registration per [`../reviews/README.md`](../reviews/README.md) Snapshot #44 and the round summary table row for 2026-10-17.

## I. Goals and Non-Goals

**Goals**

1. O-1 (Report §1): Narrow the `current_screen` query chain `Screen[Any]` to `Screen[object]`

   (aligning with the precise type of upstream `App.screen`), and in turn remove

   `from typing import Any` from `editor.py` (the `Any` count in that file drops to zero);

2. O-4 (Report §4): Extract `_validate_diff_args` / `_manage_extensions` from

   `cli.main` as two module-level helpers, with behavior unchanged verbatim;

3. O-2 / O-3 / O-5: After verifying each item individually, register them as

   maintaining the status quo (the review self-assessed them as "non-defect /

   current state acceptable"), providing evidence.

**Non-Goals**

- Leave `OverlayPusher = Callable[[Screen[Any]], None]` in `flows/__init__.py` and

  `OverlayFlows.push(screen: Screen[Any], ...)` untouched: the push surface accepts

  any Textual Screen (the union of 7+ heterogeneous Screen classes), the `# noqa: Any`

  rationale note is already in place, and the report does not address it;

- Do not change any runtime behavior; do not add new test files (this is a

  behavior-preserving refactor; the existing black-box cases in test_cli.py for the

  diff / extension-management paths + pyright strict + the full gate suite serve as the acceptance surface).

## II. Fact Inventory (Investigation and Evidence)

| # | Fact | Evidence |
|---|---|---|
| F1 | The upstream `App.screen` property return type is `Screen[object]` | `.venv/Lib/site-packages/textual/app.py:1627` |
| F2 | `Screen` is `Generic[ScreenResultType]` (default invariant) | `textual/screen.py:148` |
| F3 | The only production consumer of `current_screen` across the repo is OverlayFlows, and it only does isinstance | `yate/editor.py:242`; `yate/flows/overlay_flows.py:119/143/231` |
| F4 | `Screen[Any]` appears in 5 places across the repo: query chain 2 (editor.py:535, overlay_flows.py:44) + push surface 2 (flows/__init__.py:36, overlay_flows.py:86) + test cast 1 (tests/test_smoke_harness.py:266) | grep `Screen\[Any\]` |
| F5 | `editor.py` has only 2 occurrences of `Any` (import:23, current_screen:535), both removed wholesale with O-1 | grep `\bAny\b` |
| F6 | `overlay_flows.py` has 2 other `Any` occurrences in the push signature (:86 screen param, :87 callback payload), so the import must be retained | grep `\bAny\b` |
| F7 | The test injects `current_screen=lambda: app.screen`, matching `Screen[object]` exactly | tests/test_changelog_view.py:68 |
| F8 | `cli.main` is measured at lines 233–453 (~220 lines); the `--diff` validation block 253–265 and the extension-management block 296–321 are both self-contained with no shared local variables | yate/cli.py |
| F9 | test_cli.py covers diff validation and extension management as a black box via `main([...])` (10 relevant cases), with zero coupling to main's internal structure | tests/test_cli.py |
| F10 | The report's line numbers are systematically drifted (the `Any` import is actually editor.py:23, not the report's :12; nul_keys is actually :627-631, not :403-425; on_unmount is actually :500-520, not :369-387) | cross-checked against measurements |

**Report errata (logged on backfill)**: O-3's illustrative code hands the synchronous

`extension_loader.teardown_all()` (editor.py:510, no await) to `_safe_teardown`'s

`await coro`, so the illustration itself is invalid — this forms a further basis for

keeping O-3 as status quo.

## III. Alternatives and Rejection Rationale

- **O-1 Alt A (adopted)**: Narrow the query chain to `Screen[object]`, aligning

  exactly with upstream `App.screen`, and zero out `editor.py`'s `Any` (F1/F3/F5/F7).

- **O-1 Alt B (rejected)**: Keep `Screen[Any]` with a comment (the report's suggested

  `# noqa: Any` form). Rejection rationale: when a precise type exists, a comment is

  suboptimal; moreover the existing noqa note at `overlay_flows.py:40` — "current_screen

  query returns any Textual Screen" — would become inaccurate.

- **O-1 Alt C (rejected)**: Also remove Any from `push` / `OverlayPusher`. Rejection

  rationale: the push surface is a union of heterogeneous Screens; narrowing it would

  require introducing union types and cross-package import churn with disproportionate

  benefit (§I non-goal; the report also does not address it).

- **O-4 Alt A (adopted)**: Extract two module-level helpers (the two blocks named by the

  report), keeping `main` as an early-return dispatcher.

- **O-4 Alt B (rejected)**: Register as no-fix. Rejection rationale: the report gives a

  concrete split target and both blocks are self-contained (F8), with zero black-box

  test coupling (F9) — a mechanically pure win;

  "refactor optimization is not a defect" is not a reason to skip the fix.

- **O-2 (no fix)**: The nested-if and merged forms are semantically equivalent; the

  review self-assessed "the current style is more readable, and the comments are

  sufficient. This is a style trade-off, not a defect"; the outer `in nul_keys` runs

  parallel to the adjacent TOGGLE_KEYS block, and after merging, `and (editor_focused or ...)`

  actually reads worse.

- **O-3 (no fix)**: The review self-assessed "the current style is also acceptable"; the

  three blocks each carry an independent `# noqa: BLE001` rationale note and logging

  context, so extracting `_safe_teardown` is a thin abstraction (a user-established

  preference rejects thin delegation), and the first block is a synchronous call while

  the report's illustrative code awaits a synchronous return value, which is invalid

  (§II errata).

- **O-5 (no fix)**: The review explicitly stated "no modification needed"; the adaptation

  rationale is already fully covered by the existing comment at editor.py:405-407 (pyright

  strict rejects a value-returning lambda into a None slot).

## IV. Step-by-Step Implementation

### S1 O-1 Type Narrowing

- Changes: `yate/editor.py` (delete :23 `from typing import Any`; :535

  `Screen[Any]` → `Screen[object]`); `yate/flows/overlay_flows.py`

  (delete :40 noqa note, :44 → `Screen[object]`; keep the import for push use, F6).

- Acceptance: `python -m pyright yate/ tests/ tools/` → 0 errors / 0 warnings / 0 notes.

### S2 O-4 CLI Split

- Changes: `yate/cli.py`: between `build_parser` and `main`, add

  `_validate_diff_args(parser, args)` and `_manage_extensions(args) -> int`

  (original comments migrate along), and replace the two spots inside `main()` with

  calls, with behavior unchanged verbatim.

- Acceptance: `python -m pytest tests/test_cli.py tests/test_diffview.py

  tests/test_diff_integration.py -q` all green.

### S3 Registration

- Changes: `.trae/reviews/README.md` (incremental note in the snapshot header +

  "共 41 条"→"共 44 条" — #44 row + the round summary table row for 2026-10-17);

  this plan document is persisted to disk.

- Acceptance: README ↔ report ↔ plan links are mutually reachable.

### S4 Gate (all five, sequentially all green)

1. `python -m pyright yate/ tests/ tools/` → 0 / 0 / 0

2. `python -m pytest tests/ -q` → all green

3. `python -m pytest tests/test_architecture.py -q` → 32 passed

4. `python -m pytest tests/ -q --cov --cov-fail-under=75` → exit 0

5. `python -m tools.smoke_test run --skip-slow --no-color` → all exit 0

### S5 Review Iteration

- `pr-review` re-reviews the incremental diff (the code commits from `cd2ca00...HEAD`);

  if there are issues, handle each one per this round's convention (fix or register with

  evidence) and re-run S4 until 0 issues.

### S6 Backfill and Commit

- Backfill: README #44 and the round-summary-table status → ✅; this plan §VIII measured results.

- Commit (English conventional, PowerShell here-string for multi-line):

  1. `docs(reviews): register the full-repo-audit optimization report` (S3)

  2. `refactor(types): narrow the current_screen query to Screen[object]` (S1)

  3. `refactor(cli): extract diff validation and extension management helpers` (S2)

  4. `docs(audit): backfill optimization fixes results` (S6, including review records)

## V. Risks and Rollback

| Risk | Probability | Mitigation |
|---|---|---|
| `Screen[object]` triggers a pyright invariance error (somewhere needs a narrower Screen type) | Low | F1/F3/F7 already prove the query chain upstream/downstream are the same type; S1 pyright verifies immediately |
| CLI split omits local state | Low | Both blocks have no shared local variables (F8); black-box cases verify in S2 |
| Smoke / coverage fluctuation | Low | No behavioral change; baseline coverage 91.97%, smoke 107/107 |

Rollback: the four commits are independent and each can be reverted individually; no

data / format migration.

## VI. Module Interaction Diagram

```mermaid

flowchart LR

    A["textual App.screen<br/>Screen[object]（F1 上游）"] --> B["Editor.current_screen<br/>→ Screen[object]（O-1 改）"]

    B --> C["OverlayFlows.current_screen<br/>Callable[[], Screen[object]]（O-1 改）"]

    C --> D["isinstance 消费点<br/>MarkdownDocScreen / DiffScreen / ScreensaverScreen"]

    E["OverlayFlows.push(screen: Screen[Any])<br/>OverlayPusher（不动，noqa 注记在位）"] -.-> F["7+ 异构 Screen 推送面"]

    style B fill:#fff3e0,color:#e65100

    style C fill:#fff3e0,color:#e65100

```

## VII. Process Deviation Log (Unattended Pre-Authorization)

- The user instruction "fully unattended" = pre-authorization of step 3

  【User Approval】in the task-orchestration loop: this plan being persisted to disk

  is treated as already approved, with no further waiting for confirmation (the prior

  round full-repo-audit-four-review-fixes-plan had the same deviation, precedent on file).

- All other steps (investigation → registration → plan → implementation → gate →

  review → backfill → commit) are in no way abbreviated.

## VIII. Measured Results (Backfilled 2026-10-17)

**Commit chain**: `0cf9c1e` register + plan → `7834da3` S1 type narrowing → `d8d0248` S2 CLI split.

**Five gates (HEAD `d8d0248`, all green)**:

| # | Gate | Measured Result |
|---|---|---|
| 1 | `pyright yate/ tests/ tools/` | 0 errors / 0 warnings / 0 informations |
| 2 | `pytest tests/ -q` | all green (9 skipped, 0 failures) |
| 3 | `pytest tests/test_architecture.py -q` | 32 passed |
| 4 | `pytest tests/ -q --cov --cov-fail-under=75` | coverage 91.95%, exit 0 |
| 5 | `tools.smoke_test run --skip-slow` | 107/107 scenarios, 1304/1304 checks, exit 0 |

**Gate execution deviation record**: In the first round, to save time, gate 2 and gate 4

were run in parallel, triggering two load-induced flakes

(`test_shell.py::test_run_shell_timeout_kills_the_grandchild_process` — the

grandchild-process liveness probe's 2s window was crushed by the reload;

`test_diff_integration.py::test_diff_close_returns_keys_to_editor` — a race between

the App's idle timer and screen-stack teardown during unload, `yate/app.py:262

poll_idle`). Both turned green on isolated re-runs and are unrelated to this change (the

change did not touch the shell / App-unload paths); subsequently gates 2/3/4/5 were

strictly re-run serially, and the table above shows the serial measured results. Lesson:

always run the full gate suite serially.

**S5 Review (pr-review, scope `cd2ca00...HEAD`, including the two code commits)**:

- Six-dimension item-by-item check: functional equivalence (line-by-line moves, call-site

  replacement semantics unchanged); no new security surface; no performance change

  (lazy imports retained); maintainability (docstrings / annotations complete, section

  labels consistent with the existing `# --- version` style, cli.py 505 lines < 800);

  architecture boundaries (net removal of one `Any`, no new Protocol / TYPE_CHECKING;

  `Screen[object]` does not trigger `test_app_annotations_are_precise` — that AST guard

  only matches `App` subscripts; no banned suffixes like `*Host` / `*Ops` in naming);

  hard gates all green (measured in the table above).

- One observation (non-blocking, not introduced by this round): the uninstall-failure

  branch of `_manage_extensions` (cli.py:273-275 `except yxp.YxpError`) has no dedicated

  case — the install-failure path has `test_main_install_extension_failure_exit_code`,

  while the uninstall-failure path had the same coverage gap before and after the move, so

  it is registered as a pre-existing coverage boundary and does not constitute a round issue.

- **Overall: APPROVE —— 0 BLOCKER / 0 MAJOR / 0 MINOR. Zero issues, iteration closed, no next round needed.**

**Disposition write-off**: O-1 ✅ (`7834da3`); O-2 ⏸ maintain status quo (review self-assessed

current state more readable, comments sufficient); O-3 ⏸ maintain status quo (thin

abstraction + report illustrative code awaits a synchronous call, which is invalid);

O-4 ✅ (`d8d0248`); O-5 ⏸ maintain status quo (review explicitly stated no modification

needed, existing comments already cover it).

**Report errata landed**: F10 line-number drift and the O-3 illustration issue are noted in

§II; the review document was kept read-only and not modified.
