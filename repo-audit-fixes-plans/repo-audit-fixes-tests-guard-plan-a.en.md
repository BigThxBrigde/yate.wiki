# Sub-plan plan-b: Test Guardians and Coverage Documentation (A6 Guardian Test / A17 tests README)


> Belongs to wave: **wave-1** (does not overlap with rules-docstring / changelog-zh / assets files, can run in parallel).

> Executor: **subagent** (only `tests/`, does not modify product source code; subagent-workflow §一.3).

> Source: review A6 / A17; main plan §四.3 (rationale for rejecting PEP 735), F5.



## I. Input



- A6: `pyproject.toml:24-53` (dev) and `:57-88` (ts) — 26 tree-sitter entries repeated line by line; the only synchronization mechanism is the `:28` comment; when ts is upgraded and dev is left unchanged, the strict type checking of `.[dev]` and the ts backend version drift.

- A17: 7 root modules have no same-named `test_<module>.py` (`dist_meta.py`, `document_flows.py`, `window_flows.py`, `extension_flows.py`, `overlays.py`, `prompt_flows.py`, `lsp_sync.py`); coverage is achieved indirectly through pilot integration tests; `actions.py` + `commands.py` are merged into `test_action_table.py`; the convention is unwritten.

- Decision: A6 takes the guardian test route (venv pip 24.3.1 < 25.1, defer PEP 735, see main plan §四.3).



## II. Exclusive File List



1. `tests/test_dependency_groups.py` (new)

2. `tests/README.md` (new)



## III. Specific Changes



### 3.1 A6 — Dependency Group Consistency Guardian Test



`tests/test_dependency_groups.py`: use stdlib `tomllib` to parse the repo-root `pyproject.toml`, taking the `dev` and `ts` groups from `["project"]["optional-dependencies"]`.



Test cases (2 within the file):



1. `test_ts_group_subset_of_dev_group`

   - Precondition: a `pyproject.toml` exists at the repo root, and `project.optional-dependencies` contains `dev` and `ts`;

   - act: parse both groups into `dict[str, str]` (normalized by lowercase package name, with the entire extras/version-constraint string as the value);

   - assert: every package name in the ts group also appears in the dev group, and the **version-constraint string is exactly equal character by character** (e.g. `tree-sitter>=0.24,<0.26`); when missing or versions differ, the assertion message lists the differing package names and the constraints on both sides.

2. `test_dev_group_keeps_pyright_gate_dependencies`

   - Precondition: same as above;

   - act: parse the dev group;

   - assert: the three gate dependencies `pyright`, `pytest`, `pytest-cov` exist in the dev group (to prevent silently dropping the pyright gate during future dependency-group refactors — mutually guards with the A4 CI gate).



Module docstring note: this test is a guardian against dev/ts dual-manifest drift (A6); the rationale for deferring the PEP 735 migration (pip ≥25.1 baseline); when the migration lands, this file should be deleted and this registration removed in sync.



### 3.2 A17 — tests/README.md



Add `tests/README.md` (≤60 lines), contents:

- Organization convention: tests are **organized by behavioral domain**, not one-to-one with the module under test (example: `actions.py` + `commands.py` merged into `test_action_table.py`; L3 flow modules are covered indirectly by Textual pilot tests such as `test_app_textual.py`);

- Indirect coverage mapping table: 7 root modules without same-named tests → the test file that covers them (`dist_meta.py` → `test_diagnostics.py`; `document_flows.py` / `window_flows.py` / `overlays.py` / `prompt_flows.py` / `lsp_sync.py` → `test_app_textual.py` / `test_explorer.py` / `test_changelog_view.py`, etc., fill in based on actual grep results); `extension_flows.py` → `test_extensions.py`;

- Signposting: naming/isolation conventions for new tests are in the `tests/conftest.py` docstring and the autouse `isolated_home` fixture; architecture guards are in `test_architecture.py` and `.trae/rules/architecture-boundaries.md` §六.



## IV. Verification Plan



- Verification goal: A6 drift guardian takes effect; A17 convention is written down. Do not touch any `yate/` file.

- Commands (exit code 0):



```powershell

.venv\Scripts\python.exe -m pytest tests/test_dependency_groups.py -q

.venv\Scripts\python.exe -m pyright tests/test_dependency_groups.py

```



- Negative drill (executor must perform and record output): temporarily change a tree-sitter version in the dev group of `pyproject.toml` to differ from the ts group (e.g. `>=0.24`), confirm `test_ts_group_subset_of_dev_group` fails and lists the differences, then **revert** (leave no diff).

- Manual verification: spot-check each line of the indirect coverage mapping table in the README — each mapped test file does indeed import or reach the corresponding module via pilot.



## V. Risks and Rollback



- Risk: `tomllib` parsing depends on valid pyproject syntax (no risk, the build itself depends on it too); forgetting to revert after the negative drill — at acceptance, `git diff --exit-code pyproject.toml` serves as a fallback.

- Rollback: simply delete the two new files, zero dependencies.
