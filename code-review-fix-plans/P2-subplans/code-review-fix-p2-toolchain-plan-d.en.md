# SP4 — Toolchain (N13 N14 N15 N16 N17 N29 N32)

> Wave 1 · Size L · The [P2 original](../code-review-fix-nice-to-have-plan-c.md) is the single
> normative source.

## Exclusive File List

**Product (explicitly authorized file by file in the task brief):**
- `tools/smoke_test/harness.py` (N14 N29)
- `tools/smoke_test/testsuite.py` (one landing point of N15)
- `tools/smoke_test/cli.py` (one landing point of N15, the `--timeout` argument)
- `tools/changelog/gitee.py` (N16, function side)
- `tools/changelog/cli.py` (N16, caller side; the `pushed_flags` call site verified by the main agent
  at cli.py:133 was added to the authorization afterwards)
- `tools/changelog/render.py` (N17, target under test)
- `tools/changelog/gitdata.py` (N32)

**Tests:** `tests/test_smoke_tool.py` (new file), `tests/test_changelog_tool.py` (new cases only)

**Must not touch**: `tools/smoke_test/scenarios/` (terminal scenarios belong to SP6, wave 2) and any
other file. This subplan modifies the smoke tool itself — the wave wrap-up runs the smoke suite all
green by the main agent, which serves as its end-to-end verification.

## Step 0: Current-State Recheck

Verify each anchor of the P2 original item by item (N13: smoke tool has no self-tests; N14:
`extract_svg_rows` regex; N15: scenarios have no overall timeout; N16: `check_commit_pushed` is
gitee-only; N17: `strip_unreleased` has no direct test cases; N29: harness `# type: ignore` without
a reason comment; N32: gitdata subject separator without guarding). Record line-number drift in the
calibration section.

## Item Execution

### N13 — Smoke Tool Pure-Function Self-Tests

1. **Input**: the N13 lines of the P2 original (scenario parsing, report rendering,
   `extract_svg_rows`; harness end-to-end is not tested).
2. **Steps**: create `tests/test_smoke_tool.py` covering only pure functions (for the tools package
   import path, follow the existing import approach for tools in `tests/test_changelog_tool.py`).
3. **Acceptance**: all cases in the new file green; naming follows
   `test_<behavior>_<condition>_<expected>`.

### N14 — Version-Drift Diagnostics for SVG Extraction

1. **Input**: the N14 lines of the P2 original (a clear error on extraction failure + print an SVG
   header fragment; tighten the regex and record the adapted Textual version in a comment).
2. **Steps**: read the current Textual version (`pyproject.toml` / `.venv`) and write it into the
   comment; tighten the regex per the currently verified SVG format; the failure branch's error
   message includes a version-drift hint and a fragment.
3. **Acceptance**: two cases — one current-format sample (success) and one deformed sample
   (failure with the fragment in the error).

### N15 — Per-Scenario Overall Timeout

1. **Input**: the N15 lines of the P2 original (`asyncio.wait_for(scenario, timeout=per_scenario)`,
   default 60s, adjustable via `--timeout`; timed-out scenarios count as failed and execution
   continues).
2. **Steps**: locate the scenario execution entry (testsuite.py / cli.py per the actual code); wrap
   with wait_for; timed-out scenarios count into failed, the report presents them as-is, the exit
   code is nonzero; `--timeout` goes into argparse.
3. **Acceptance**: an artificial hanging scenario (e.g. a temporary scenario object with
   `await asyncio.sleep(999)`, not going through the scenario registry) — assert the timeout
   triggers and the flow continues; the existing smoke `run --fail-only` behavior is unchanged
   (verified in the main agent's wrap-up).

### N16 — `check_commit_pushed` Host Dispatch

1. **Input**: the N16 lines of the P2 original (other hosts make the caller output "cannot verify,
   skipping gate" instead of counting as failure; github can be implemented isomorphically).
2. **Steps**: read the current state of gitee.py and its caller (release gate); minimal
   implementation: change the non-gitee host returns-None path so the caller explicitly skips with
   a notice; an isomorphic github implementation is done **only if the change surface is small**,
   otherwise record it as a follow-up item and report.
3. **Acceptance**: unit tests for the host-dispatch three states (gitee normal / github per
   implementation / unknown host skipped without failing).

### N17 — `strip_unreleased` Boundary Cases

1. **Input**: the N17 lines of the P2 original (three cases: only an Unreleased section / empty
   Unreleased / Unreleased at the end).
2. **Acceptance**: add three direct cases in `tests/test_changelog_tool.py`, asserting the behavior
   as solidified by the implementation.

### N29 — Harness `# type: ignore` Reason Comments

1. **Input**: the N29 lines of the P2 original.
2. **Steps**: read the current state at harness.py:274-283 (line numbers as of the P2 recheck); if
   it is an established exemption, add a reason comment for the record; if it can be eliminated
   with `cast()`, prefer elimination (spec §4.4); comment only if elimination is impossible.
3. **Acceptance**: pyright 0 diagnostics; either a comment or a cast lands.

### N32 — gitdata Subject Separator Solidification

1. **Input**: the N32 lines of the P2 original (solidify behavior per implementation or add an
   assertion/documentation note — theoretical Low).
2. **Steps**: read the `maxsplit` parsing in gitdata.py; choose the minimal approach: solidify the
   behavior when the subject contains a stray separator with one test case plus a one-line comment
   explaining the boundary (no parsing-logic change).
3. **Acceptance**: the solidifying case is added; the existing 53 changelog cases all green.

## Wrap-up Checklist

- [ ] `.venv\Scripts\python.exe -m pyright tools/smoke_test/harness.py tools/smoke_test/testsuite.py tools/smoke_test/cli.py tools/changelog/gitee.py tools/changelog/render.py tools/changelog/gitdata.py tests/test_smoke_tool.py tests/test_changelog_tool.py` → 0 diagnostics
- [ ] `.venv\Scripts\python.exe -m pytest tests/test_smoke_tool.py tests/test_changelog_tool.py -q` → exit 0
- [ ] Report: change list + actually-run commands and results + whether N16 github was implemented and why + calibration record

## Calibration Record

(Implemented 2026-09-25)

- All seven anchors still exist, no invalidated items; gate verification: pyright 0 diagnostics,
  `test_smoke_tool.py` (14 new cases) + `test_changelog_tool.py` +10 all green.
- **N15's actual landing point is harness.py** (testsuite.py only re-exports): the
  `RunOptions.timeout` field (default `DEFAULT_SCENARIO_TIMEOUT_S = 60.0`), `_await` changed to
  `_timed` (`asyncio.wait_for` wrapping scenario execution); `--timeout` went into cli.py argparse.
  Also fixes a `--repeat` semantics hole: added `_worse()`, where error (crash/timeout) takes
  priority in comparison over fail_count, so a bad result is no longer overwritten by a good one.
- **N14**: `_TEXT_RE` tightened to a format anchored with the `\sy=` attribute (comment records
  adaptation to Textual 8.2.8); when the count of `<text` occurrences ≠ the match count, it raises
  `SvgDriftError` with a 200-character SVG header fragment in the error.
- **N16 caller side**: `tools/changelog/cli.py` was added to the authorization after the main
  agent's verification (the `pushed_flags` call site is at cli.py:133) — `generate(online=True)`
  first checks `check_supported`; for an unsupported host it prints
  `warning: cannot verify pushes on {host} — skipping gate` and skips the gate; both the gitee
  OpenAPI v5 and github api.github.com REST implementations landed.
- **N29 eliminated instead of comment-archived**: 1 `cast(Callable[..., None], ...)` + 6 direct
  deletions; the 7 `# type: ignore` occurrences in harness are cleared to zero (better than the
  plan's add-comment path).
- N13/N17/N32 landed per plan (N32 is a one-line comment on `maxsplit=4` + a solidifying case,
  zero parsing-logic change).
- **Registered as unfixed (observation item)**: `Reporter.summary` counts error scenarios into the
  "scenarios passed" numerator (existing behavior for crashed scenarios), left for a follow-up item.
  → **Fixed in the wrap-up batch (2026-09-25)**: the passed numerator's criteria aligned with the
  cli exit code (`fail_count == 0 and error is None`); guard
  `test_summary_counts_errored_scenario_as_not_passed`.
  The same-source criteria in the grouping table `Reporter._table` remains registered as untouched
  (see the SP6 wrap-up batch's leftover registration).
