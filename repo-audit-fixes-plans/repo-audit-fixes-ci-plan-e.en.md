# Sub-plan plan-k: CI Gate Completion (A4 pyright / A14 Python 3.13 / A5-② require-zh gate)

> Belongs to wave: **wave-5** (no file overlap with test-split-plan-e, can run in parallel; executed by sub-agent; depends on wave-1 plan-c being settled).

> Executor: **sub-agent** (`.github/`, `.workflow/`, `tools/changelog/`, `tests/test_changelog_tool.py`, no changes to `yate/`).

> Source: review A4 / A14 / A5-②; investigation fact F1 (`--require-zh` already exists but its semantics are full-history enforcement, must first be corrected to released-only).

## I. Inputs

- A4: `pyproject.toml:97-99` claims strict zero-diagnostics is a merge gate, but `.github/workflows/test.yml` and `.workflow/test.yml` grep `pyright` with zero hits;

- A14: `test.yml:41` pins `'3.12'`; `requires-python >=3.12` has never been verified on 3.13; the venv runtime environment is Python 3.13 (environment fact, evidenced by `pip --version`); tree-sitter `<0.26` upper bound has pinned 3.13 heap corruption (pyproject:58-62);

- A5-②: `tools/changelog/cli.py` `check` already supports `--require-zh` (:296) but CI does not pass it; and `_missing_zh` (:90-93, :197) is based on the full-history `entries` — every new commit in the unreleased section would fail CI, so it must first be changed to released-only (aligned with the released-only semantics of the `check` staleness gate :169-177).

## II. Exclusive File List

1. `.github/workflows/test.yml`

2. `.workflow/test.yml` (comments only)

3. `tools/changelog/cli.py` (`_missing_zh` split-bucket + `require_zh` semantics correction + output)

4. `tools/changelog/segments.py` (if a "published commits" collection helper needs to be exposed; if `release_segments` already contains per-segment commits then only cli.py is changed)

5. `tests/test_changelog_tool.py` (add 2 test cases)

## III. Specific Changes

### 3.1 A5-② — require-zh released-only

- `cli.py`: change `_missing_zh(entries, overrides)` to `_missing_zh(entries, overrides, released_shas)` — `released_shas: frozenset[str]` collected from segments where `version is not None` in `release_segments` (built inside `generate`); the `require_zh` branch (:204-207) is changed to:

  - released section missing → `check failed: missing zh translations in released sections` + exit 1;

  - unreleased section missing → print `warning: N missing zh in unreleased (enforced at release)`, do not fail;

  - stats output splits into two numbers `missing zh (released/unreleased)`;

- Note: the missing statistics in `generate` (non-check mode) also go through the new signature, keeping a single implementation.

### 3.2 A4+A14 — .github/workflows/test.yml

1. Change `matrix` to (3.13 only on the Linux leg, to control cost):

   ```yaml

   strategy:

     fail-fast: false

     matrix:

       os: [ubuntu-latest, windows-latest]

       python-version: ['3.12']

       include:

         - os: ubuntu-latest

           python-version: '3.13'

   ```

   `Set up Python` step `python-version: ${{ matrix.python-version }}`; job name carries the version accordingly.

2. Add a standalone `lint` job (parallel with `test`):

```yaml

   lint:

     name: pyright (strict)

     runs-on: ubuntu-latest

     timeout-minutes: 10

     steps:

       - uses: actions/checkout@v4

         with: { fetch-depth: 0 }        # changelog gate 需要

       - uses: actions/setup-python@v5

         with: { python-version: '3.12', cache: pip, cache-dependency-path: pyproject.toml }

       - run: python -m pip install --upgrade pip

       - run: python -m pip install -e ".[dev]"

       - run: pyright --version          # 预热 npm 侧二进制

       - run: pyright                    # pyproject [tool.pyright] strict，零诊断

   ```

(lint job does not run the changelog gate — that gate stays in its original place in the test job.)

1. Change the `Changelog gate` step command to `python -m tools.changelog check --require-zh` (runs on both legs of the test job; stdlib-only, no extra install).

### 3.3 .workflow/test.yml (Gitee)

Only append a comment block: the pyright gate and 3.13 leg are executed on the GitHub side (build-machine limitation, decided in review A4); enabling `--require-zh` on the Gitee side would cause false positives due to overrides leading/lagging, so it is not enabled for now — state the reason truthfully.

## IV. New Tests and Verification Plan

`tests/test_changelog_tool.py` additions (following the existing fixture style of this file: temporary git repo / constructing entries):

1. `test_require_zh_fails_only_on_released_missing` — arrange: construct two segments: released (version="0.2.9", contains commit A) and unreleased (version=None, contains commit B), overrides contains only B; act: call the `generate(check=True, require_zh=True)`-level entry point (or the extracted pure function); assert: exit code 1 and output contains "released"; when swapped (overrides contains only A) exit code 0 and output contains unreleased warning — pinning the three-state semantics dead.

2. `test_missing_zh_splits_released_and_unreleased_counts` — act: call `_missing_zh` new signature directly; assert: return structure (or dual list) correctly distinguishes the two buckets, the released-missing set does not contain unreleased sha.

Verification commands (exit code 0):

```powershell

.venv\Scripts\python.exe -m pytest tests/test_changelog_tool.py -q

.venv\Scripts\python.exe -m tools.changelog check --require-zh

.venv\Scripts\python.exe -m pyright tools/

.venv\Scripts\python.exe -m pytest tests/ -q

```

- Workflow files cannot be executed locally; verify manually: YAML syntax (`.venv\Scripts\python.exe -c "import yaml; yaml.safe_load(open('.github/workflows/test.yml', encoding='utf-8'))"`, if venv lacks pyyaml then substitute with an actionlint note — report truthfully); after push, observe the lint job and 3.13 leg on the first run of both pipelines (this item is CI interaction, confirmed by the main agent at wave-6 wrap-up).

- Negative drill: locally temporarily clear a released-section translation (edit the sha key in zh_overrides) to confirm `check --require-zh` exits 1, then revert.

## V. Risks and Rollback

- Risk R6 (main plan): pyright runner fails to pull npm → `pyright --version` warm-up step + report truthfully; R7: 3.13 leg exposes compatibility issues → venv already runs on 3.13, low risk, on failure revert the matrix `include` and note it in the workflow.

- Rollback: revert the two commits for workflow and cli.py; after removing the `--require-zh` flag CI returns to the current state.
