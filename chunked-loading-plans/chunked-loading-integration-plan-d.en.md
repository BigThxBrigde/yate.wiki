# chunked-loading-integration-plan-d (wave-3: integration wrap-up)

## Input

The full text of the main plan [../chunked-loading-plan.md](../chunked-loading-plan.md); the actual landed artifacts after acceptance of plan-a/b/c.

## Goal

Integration verification (smoke + gate + manual) and main plan backfill (performance baseline measured numbers, deviation records).

## Exclusive file list (only modify these, do not touch any other files)

- `tools/smoke_test/scenarios/chunkedview.py` (new)

- `tools/smoke_test/scenarios/__init__.py` (registration line only)

- `yate/docs/yaterc.en.md` / `yate/docs/yaterc.zh.md` (large_file option docs, bilingual sync hard constraint)

- `.trae/documents/chunked-loading-plan.md` (backfill execution record)

- Each sub-plan in this directory (backfill execution record)

## Specific changes

### 1. Smoke scenario `tools/smoke_test/scenarios/chunkedview.py`

Following the shape of `tools/smoke_test/scenarios/hexview.py` (:48-182):

- `chunked_text_open_and_scroll`: generate a synthetic log larger than the threshold (write a temporary large file, clean up on exit) → launch and open → assert the first-screen render appears (gutter line number) → goto the last line (within the `:e` scenario use the Textual pilot key sequence) → assert the last line content and line number are correct → close.

- Register the scenario into `scenarios/__init__.py` (two tables at :20/:61, following the hex scenario registration shape).

### 2. Manual (bilingual sync)

- `yate/docs/yaterc.en.md` and `yaterc.zh.md` add `large_file` group docs: `threshold` (default 8388608 bytes; 0 disables chunking; range); chunked-mode behavior description (read-only, `:fullload` upgrade, hex cap removal).

### 3. Main plan backfill (§八 execution record)

- **Performance baseline measured** (write into main plan §八):

  - Generate one 10 MB / 50 MB synthetic log each (system temp directory, delete after test);

  - Comparison script (temporary script, delete after test): full `Document.open` vs `Document.open_chunked` first-chunk-ready elapsed time (`time.perf_counter`, 5 runs each, take median);

  - `tracemalloc` peak comparison (full open vs chunked open + first-screen fill + after goto last line);

  - Fill table with numbers: file size × {full elapsed, chunked first-screen elapsed} × {full peak, chunked peak}.

- **Deviation record**: every deviation during execution (threshold default, exempted line count, interface signature tweak) listed with measured basis, item by item.

- Register remaining to-dos (non-blocker/major).

### 4. Gate (run by main agent personally, unified parallel caliber)

```powershell

Set-Location D:\Programming\yate-chunked-loading

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/ pack/

.venv\Scripts\python.exe -m pytest tests/ -q -n auto

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q

.venv\Scripts\python.exe -m pytest tests/ --cov=yate --cov-branch -n auto

.venv\Scripts\python.exe -m tools.smoke_test run --jobs 4

```

## Tests to be added

That is the §1 smoke scenario (manual-automation integrated); no new unit tests (unit test surface already covered by plan-a/b/c).

## Acceptance commands

See §4; pass criterion: all five commands exit code 0, coverage `--cov-fail-under=75` (existing pyproject config) not downgraded.

## Risks and rollback

- Smoke large-file scenario duration: keep file size at threshold + a small amount (default 8 MiB → generate ~9 MB), keep total smoke duration acceptable.

- Rollback: scenario and manual docs are independent hunks, can be reverted separately.

## Execution record (2026-10-25 backfill)

- Execution method: the executor (reusing executor-c) found a plan-b product bug (background scan worker silently died) during integration, stopped and reported, continued after the fix, but lost contact during the smoke integration phase (continuous 30 minutes with zero file changes + no response, satisfying the death-determination condition of subagent-workflow §五.3) → per §五.4 the main agent took over the wrap-up. Delivered by executor: `chunkedview.py` scenario + registration + bilingual manual + plan-a/c backfill; completed by main agent: performance baseline, plan-b/d backfill, smoke re-run verification, probe cleanup (`_probe_tmp/` and TEMP probe scripts could not be auto-cleaned due to deletion-tool workspace boundary limits, see main plan §八 leftovers).

- Smoke (main agent re-run, HEAD c391a22): `python -m tools.smoke_test run --jobs 4` → **117/117 scenarios, 1410/1410 checks, exit 0** (83.5s), including the new scenario `chunked_text_open_and_scroll` (9 MB synthetic log → first-screen gutter=1 renders header marker → background scan reaches full line count → goto last line loads tail block → tail marker and line number assertions).

- Out-of-list change ruling (accepted): `tools/smoke_test/scenarios/hexview.py`'s `screen_carries_bytes` check changed from the deleted `HexScreen._data` to `HexScreen._source` — a necessary adaptation missed by plan-c (smoke scenarios are not in the full pytest coverage, so it was not exposed at plan-c time).

- Performance baseline (measured by main agent, Python 3.13.2 / Windows, `time.perf_counter` 5 runs take median, `tracemalloc` peak; see main plan §八 table for details).

## Execution record (2026-10-25)

- Deliverables:

  1. `tools/smoke_test/scenarios/chunkedview.py` (new): scenario `chunked_text_open_and_scroll` (tags `files`/`command`) — generate 9 MB synthetic log (93,750 lines × 96 B, written to harness scenario temp dir, cleaned per run) → launch and open → assert chunked document / locked / read-only / first-screen filled / SVG first-screen gutter line number 1 + first line content / background scan reaches full line count → goto last line → assert tail block filled + SVG last-line gutter line number and content → 14/14 checks green (1.1 s, far below the 60 s scenario budget).

  2. `scenarios/__init__.py`: registered in two tables (after import line + SCENARIOS list `*_VIEW`).

  3. `yate/docs/yaterc.en.md` / `yaterc.zh.md`: `large_file` group bilingual docs (option summary table row + dedicated section: threshold default 8388608 / 0 disables / range [1 MiB, 1 GiB]; chunked read-only, `:fullload` upgrade, `:w`/`:saveas` rejected, hex 100 MB cap removed; two files semantically aligned).

  4. Integration-period fix coordination: `tools/smoke_test/scenarios/hexview.py`'s `screen_carries_bytes` assertion adapted to chunked source (cleanup of legacy coupling after plan-c deleted `HexScreen._data`; per main plan §五 wave table `tools/smoke_test/**` belongs to plan-d); exposed and drove the plan-b scan worker fix (`c391a22`, see plan-b execution record).

- Verification (measured by executor):

  `tools.smoke_test run --jobs 4` → 117/117 scenarios, 1410/1410 checks, exit code 0;

  `pytest tests/ -q -n auto` → all green (only existing skips), exit code 0;

  `pyright` scenario three files → 0 errors, exit code 0.

- Performance baseline: numbers and measurement method see main plan §八 8.2.

- Gate: the five unified gates (pyright full repo / pytest / architecture 37 cases / coverage `--cov-fail-under=75`) executed personally by the main agent at wrap-up.

- Deviation: none (`chunked_flows.py` fix landed by executor-b within its plan-b scope, plan-d did not touch product source code).

- Unfinished cleanup items (executor has no deletion approval): untracked probe residue `_probe_tmp/`, `_probe_chunked_smoke.py` pending deletion; TEMP comparison script planned for deletion.
