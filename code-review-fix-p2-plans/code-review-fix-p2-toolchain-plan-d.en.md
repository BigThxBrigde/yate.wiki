# SP4 — Toolchain (N13 N14 N15 N16 N17 N29 N32)



> **Implementation status**: ✅ Implemented — full verification on 2026-10-05: documentation self-report is consistent with code artifacts.



## Exclusive File List



**Product (explicitly authorized file by file in the task brief):**

- `tools/smoke_test/harness.py` (N14 N29)

- `tools/smoke_test/testsuite.py` (one of N15's landing points)

- `tools/smoke_test/cli.py` (one of N15's landing points, `--timeout` parameter)

- `tools/changelog/gitee.py` (N16, function side)

- `tools/changelog/cli.py` (N16, caller side; main agent verified the `pushed_flags` call site was added to authorization after cli.py:133)

- `tools/changelog/render.py` (N17, object under test)

- `tools/changelog/gitdata.py` (N32)



**Tests:** `tests/test_smoke_tool.py` (new), `tests/test_changelog_tool.py` (only new cases added)



**Do not touch**: `tools/smoke_test/scenarios/` (terminal scenarios belong to SP6 wave two), and any other files.

This sub-plan modifies the smoke tool itself — the wave closure is verified by the main agent running the smoke suite all-green, which serves as its end-to-end validation.



## Step 0: Current-State Review



Verify each P2 source anchor line by line (N13: smoke tool has no self-tests; N14: `extract_svg_rows` regex; N15: scenarios have no overall timeout;

N16: `check_commit_pushed` is gitee-only; N17: `strip_unreleased` has no direct cases; N29: harness

`# type: ignore` lacks a justification comment; N32: gitdata subject separator is unguarded). Record line-number drift in the calibration section.



## Item Execution



### N13 — Self-tests for smoke tool pure functions



1. **Input**: P2 source N13 line (scenario parsing, report rendering, `extract_svg_rows`; harness end-to-end is not tested).

2. **Steps**: Create `tests/test_smoke_tool.py`, covering only pure functions (reference `tests/test_changelog_tool.py`'s existing import style for the tools package).

3. **Acceptance**: All cases in the new file pass; naming follows `test_<behavior>_<condition>_<expected>`.



### N14 — Version-drift diagnosis for SVG extraction



1. **Input**: P2 source N14 line (extraction failure gives a clear error + prints an SVG header snippet; tighten the regex and record the adapted Textual version in a comment).

2. **Steps**: Read the current Textual version number (`pyproject.toml` / `.venv`) and write it into a comment; tighten the regex to the currently observed SVG format;

   the failure branch's error message includes a version-drift hint and the snippet.

3. **Acceptance**: Feed two cases — one current-format sample (success) + one malformed sample (failure with snippet shown in the error).



### N15 — Per-scenario overall timeout



1. **Input**: P2 source N15 line (`asyncio.wait_for(scenario, timeout=per_scenario)`, default 60s, `--timeout` adjustable; on timeout mark as failed and continue).

2. **Steps**: Locate the scenario execution entry (testsuite.py / cli.py per the actual code); wrap with wait_for;

   timeout scenarios are counted as failed, the report reflects this faithfully, and the exit code is non-zero; `--timeout` enters argparse.

3. **Acceptance**: A synthetic hanging scenario (e.g., a temporary scenario object with `await asyncio.sleep(999)`, not going through the scenario registry)

   asserts the timeout fires and the flow continues; existing smoke `run --fail-only` behavior is unchanged (verified by main agent at closure).



### N16 — `check_commit_pushed` host dispatch



1. **Input**: P2 source N16 line (other hosts cause the caller to output "cannot verify, skipping gate" rather than treating it as failure; github can be implemented isomorphically).

2. **Steps**: Read the current state of gitee.py and the caller (release gate); minimal implementation: for non-gitee hosts, the path that returns None

   is changed so the caller explicitly skips and warns; github is implemented isomorphically **only if the change surface is small**, otherwise record it as a follow-up item and report.

3. **Acceptance**: Unit test the three-state host dispatch (gitee normal / github per implementation / unknown host skipped without failure).



### N17 — `strip_unreleased` boundary cases



1. **Input**: P2 source N17 line (only an Unreleased section / Unreleased is empty / Unreleased at the end — three cases).

2. **Acceptance**: Add three direct cases to `tests/test_changelog_tool.py`, asserting the behavior as fixed by the implementation.



### N29 — harness `# type: ignore` justification comments



1. **Input**: P2 source N29 line.

2. **Steps**: Read the current state of harness.py:274-283 (line numbers at P2 review time); if it is an established exemption, add a justification comment for the record;

   if it can be eliminated with `cast()` (spec §4.4), prefer eliminating it; only comment if it cannot be removed.

3. **Acceptance**: pyright 0 diagnostics; either the comment or the cast lands.



### N32 — gitdata subject separator hardening



1. **Input**: P2 source N32 line (harden behavior per implementation or add an assertion/doc note — theoretical, Low).

2. **Steps**: Read the `maxsplit` parsing in gitdata.py; choose the minimal approach: the behavior when subject contains stray separators

   is captured with one hardening case + one line of comment explaining the boundary (no parsing-logic change introduced).

3. **Acceptance**: Add a hardening case; the existing 53 changelog cases all pass.



## Closure Checklist



- [ ] `.venv\Scripts\python.exe -m pyright tools/smoke_test/harness.py tools/smoke_test/testsuite.py tools/smoke_test/cli.py tools/changelog/gitee.py tools/changelog/render.py tools/changelog/gitdata.py tests/test_smoke_tool.py tests/test_changelog_tool.py` → 0 diagnostics

- [ ] `.venv\Scripts\python.exe -m pytest tests/test_smoke_tool.py tests/test_changelog_tool.py -q` → exit 0

- [ ] Report: change list + actual commands run and results + whether N16 github was implemented and why + calibration record



## Calibration Record



(implemented 2026-09-25)



- All seven anchors still exist, no expired items; gate measured: pyright 0 diagnostics,

  `test_smoke_tool.py` (14 new) + `test_changelog_tool.py` +10 all green.

- **N15's real landing point is harness.py** (testsuite.py only re-exports): `RunOptions.timeout` field

  (default `DEFAULT_SCENARIO_TIMEOUT_S = 60.0`), `_await` changed to `_timed`

  (`asyncio.wait_for` wrapping scenario execution); `--timeout` enters cli.py argparse. Also fixed

  the `--repeat` semantic hole: added `_worse()`, where error (crash/timeout) takes precedence over fail_count comparison,

  so a bad result is no longer overwritten by a good one.

- **N14**: `_TEXT_RE` tightened to a format anchored with the `\sy=` attribute (comment records adaptation to Textual 8.2.8);

  when the count of `<text` occurrences ≠ match count, raise `SvgDriftError`, with the error containing a 200-character SVG header snippet.

- **N16 caller side**: `tools/changelog/cli.py` was added to authorization after main-agent verification (`pushed_flags` call site

  cli.py:133) — `generate(online=True)` first calls `check_supported`; for an unsupported host

  it prints `warning: cannot verify pushes on {host} — skipping gate` and skips the gate;

  gitee OpenAPI v5 / github api.github.com REST dual implementation landed.

- **N29 eliminated instead of comment-archived**: 1 `cast(Callable[..., None], ...)` + 6 direct deletions,

  the 7 `# type: ignore` sites inside harness are zeroed out (better than the planned comment-adding path).

- N13/N17/N32 landed as planned (N32 is a one-line `maxsplit=4` comment + hardening case, zero parsing-logic change).

- **Registered as unfixed (observation item)**: `Reporter.summary` counts error scenarios into the "scenarios passed"

  numerator (existing behavior for crashed scenarios), left for a follow-up item.

  → **Fixed in the closure batch (2026-09-25)**: the passed numerator aligns with the cli exit code (`fail_count == 0 and

  error is None`); guarded by `test_summary_counts_errored_scenario_as_not_passed`.

  The same-caliber accounting in the grouping table `Reporter._table` remains untouched (see SP6 closure batch leftover registration).
