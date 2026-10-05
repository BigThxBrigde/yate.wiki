# PR #47 Review Fix Plan (pr47-review-fixes)


> **Implementation status**: ✅ Implemented — full reconciliation on 2026-10-05: the document's self-description is consistent with the code artifacts.

> AI teammate review ([note_51433486](https://gitee.com/jermaine/yate/pulls/47#note_51433486_conversation_191338572)).

> Branch: `fix/diag-package-sync`; this plan is an add-on fix for the PR and is merged together with it.

> Documented per plan-before-execute §1 criteria 1/2 (changes span ≥3 files, touching both runtime and build-time sides).


## I. Goals and Non-Goals


**Goals**


1. Fix improvement item 1: compute the `[packages]` section column width based on the **rendered display name**

   (iterating over `groups[group].values()`), eliminating the colon misalignment that occurs when "display name is longer than canonical name",

   and add an alignment guard test (fails before fix, passes after fix).

2. Fix improvement item 2: derive the core dependency dist-info lists of the two specs from

   `importlib.metadata.requires("yate")` at build time, removing the

   hand-written `("pyperclip", "textual")` list; to this end, extract the Requires-Dist parsing into a

   stdlib-only leaf module `yate/dist_meta.py`, shared by both the runtime (diagnostics) and

   the build time (spec) — no new dual-maintenance point.


**Non-Goals**


- Do not change `_SKIPPED_EXTRAS` (dev/build groups are excluded from the report, preserving the user decision for issue IKJJFI);

- Do not touch the spec's ts loop (ts extras are still packaged individually via `find_spec`, behavior unchanged);

- Do not modify pack.ps1 (fixed in the previous round, unrelated to this review);

- Do not add a dist parameter to `requirement_groups()` (its only consumer is yate itself, YAGNI);

- Do not add a "warn if core group is empty" check in the spec (when yate is missing from the build environment,

  `collect_submodules("yate")` already hard-fails first, so the silent-degradation path is never reached);

- Do not change the render indentation shape (2-space labels / 4-space details remain unchanged).


## II. Alternatives and Rejection Rationale


### Improvement Item 1 (Column Width)


- **A. Width iterates over `.values()` (adopted)**: a one-line change, whose semantics are exactly "take max over the rendered set",

  consistent with the reviewer's suggestion.

- B. Render using the canonical name (key): changes the rendered display content, so `Foo_Bar` would display as

  `foo-bar`, losing the metadata declaration form; moreover `_package_version()` probing is more stable against the declared name.

  Rejected.

- C. Independent column width per group: misalignment across groups, visually messier (current design uses one alignment line for the whole section). Rejected.


### Improvement Item 2 (Spec Derivation)


- **A. Extract leaf module `yate/dist_meta.py`, shared by both sides (adopted)**: regex and parsing logic have a

  single source; the spec only imports a stdlib-only module (`re` + `importlib.metadata`),

  so the editor/textual import chain is not pulled in at build time; both the PROJECT_ROOT injected via sys.path

  and the editable install can be resolved by the spec.

- B. Spec directly does `from yate.diagnostics import _REQ_DIST_RE, _REQ_EXTRA_RE`:

  cross-module private-name references; and `diagnostics.py`'s top-level `from yate.editor import Editor`

  would drag the entire editor/textual import chain into the spec execution time — not worth it for two regexes. Rejected.

- C. Copy the two regexes inside the spec (comments cross-referencing): the list is derived, yet the parsing logic becomes

  three copies across diagnostics + two specs, which is exactly the dual-maintenance this review aims to eliminate. Rejected.

- D. Reviewer's original snippet (`split(";")[0].strip().split()[0]` + `"extra ==" not in r`):

  **disproven by actual testing** (probe on 2026-10-03) — for this repo's real metadata

  `'textual>=8.0'` it yields `'textual>=8.0'` (copy_metadata would inevitably fail);

  the no-space marker `extra=='ts'` is missed by the filter. Keep the direction, swap the implementation to regex. Rejected.


## III. Data Flow


```mermaid

flowchart TD

    A["pyproject.toml<br/>dependencies + extras"] -->|hatchling build-time embeds| B["yate dist-info<br/>METADATA Requires-Dist"]

    B -->|importlib.metadata.requires| C["yate.dist_meta.requirement_groups()<br/>{extra: {canonical: display}}"]

    C -->|groups dict| D["diagnostics._section_packages<br/>filter dev/build + sort + column width + render"]

    C -->|sorted get core .values| E["pack/yate.spec / yate-onefile.spec<br/>build-time copy_metadata packages dist-info one by one"]

    D --> F["yate --diag [packages] (column aligned)"]

    E --> G["frozen exe version() probe usable"]

```


## IV. Step-by-Step Implementation


> Commit each step independently; commit messages follow `git-commit-message.md` (English, PowerShell

> here-string). Working directory: worktree `<worktree>`.


### Step 1: Register and Document the Plan (commit first after approval)


- **Input**: this plan + review record (both already documented and pending commit).

- **Files changed**: `.trae/documents/pr47-review-fixes-plan.md` (this file),

  `.trae/reviews/2026-10-03-pr47-ai-review.md`.

- **Output**: two `docs` commits (`docs(plan)` / `docs(reviews)`).

- **Acceptance**: visible via `git log --oneline -2`; relative links within the document are reachable.


### Step 2: Extract `yate/dist_meta.py` (`refactor(diag)` commit)


- **Input**: `yate/diagnostics.py:56-60` (the two regex constants) and

  `yate/diagnostics.py:440-449` (the parsing loop).

- **Files changed**:

  - New `yate/dist_meta.py` (L0 leaf, stdlib only: `re` +

    `importlib.metadata`): migrate `_REQ_DIST_RE` / `_REQ_EXTRA_RE`

    (`#:` doc comments), add the public function

    `requirement_groups() -> dict[str, dict[str, str]]` — parse

    `requires("yate")` into `{extra: {canonical: display}}`, items with no marker go into

    `core`; return `{}` when `requires()` returns `None`; skip malformed entries with no leading distribution name

    (hatchling output is always valid, defensive). The module docstring declares the dual consumers.

  - `yate/diagnostics.py`: remove the two regex constants and the parsing loop,

    `_section_packages()` now calls `requirement_groups()`; `_SKIPPED_EXTRAS` /

    sorting / empty-group filtering / rendering stay in place (display policy belongs to diagnostics).

  - `tests/test_diagnostics.py`: 3 occurrences of

    `patch("yate.diagnostics.importlib_metadata.requires", ...)` repointed to

    `yate.dist_meta.importlib_metadata.requires`

    (the `version` probe is still initiated by diagnostics' `_package_version`, whose

    patch target is unchanged; in total involves

    `test_packages_section_parses_controlled_requirements` /

    `test_packages_section_without_requires_metadata_is_empty` /

    `test_packages_section_without_core_requirements_renders_extras_only`).

- **Output**: behavior-equivalent refactor (package list rendering byte-for-byte unchanged).

- **Acceptance**:

  - `python -m pytest tests/test_diagnostics.py -q` → 27 passed;

  - `python -m pyright yate/ tests/ tools/` → 0 errors;

  - `python -m pytest tests/test_architecture.py -q` → 22 passed

    (new root module is stdlib-only, does not touch any guard allowlist).


### Step 3: Column Width Fix (`fix(diag)` commit)


- **Input**: `yate/diagnostics.py` `_section_packages()` width line;

  review record improvement item 1; probe actual measurement (old column positions `{11, 12}` / new `{12, 12}`).

- **Files changed**:

  - `yate/diagnostics.py`:

    `width = max(len(name) for group in ordered for name in groups[group].values())`

  - `tests/test_diagnostics.py`: add

    `test_packages_section_column_alignment_uses_display_names` —

    controlled requirements `["textual>=8.0", "Foo__Bar>=1.0; extra == 'ts'"]`

    (display name `Foo__Bar` 8 > canonical name `foo-bar` 7), assert that all detail lines' `": "` column position is unique;

    version probe still patches

    `yate.diagnostics.importlib_metadata.version`.

- **Output**: alignment defect fix + guard test.

- **Acceptance**:

  - `python -m pytest tests/test_diagnostics.py -q` → 28 passed

    (the new test fails on pre-fix code and passes after fix; the executor must run a negative rehearsal first then change the code, consistent with code-review-fixes convention);

  - `python -m pyright yate/ tests/ tools/` → 0 errors.


### Step 4: Spec Build-Time Derivation (`fix(pack)` commit)


- **Input**: review record improvement item 2; `pack/yate.spec:82-91` /

  `pack/yate-onefile.spec:89-98` (homomorphic appended section).

- **Files changed**: `pack/yate.spec`, `pack/yate-onefile.spec` (homomorphic modifications):

  - After the sys.path guard block, add

    `from yate.dist_meta import requirement_groups` (must be imported after PROJECT_ROOT

    is added to `sys.path`, with a comment explaining the spec execution-order constraint);

  - Replace the core loop with:

    ```python

    yate_datas = copy_metadata("yate")

    # Core dependencies derive from yate's own dist metadata (same parser

    # as yate.diagnostics): whatever pyproject lists without an extra

    # marker ships its dist-info, so a new core dep never needs a spec edit.

    for _core_pkg in sorted(requirement_groups().get("core", {}).values()):

        yate_datas += copy_metadata(_core_pkg)

    ```

  - Update section comments accordingly (the `pyperclip` example becomes "derived from metadata" wording).

- **Output**: behavior-equivalent for this repo (the derived result is exactly `pyperclip`, `textual` sorted),

  a new core dependency requires zero spec changes.

- **Acceptance**:

  - `python -m py_compile pack/yate.spec pack/yate-onefile.spec` → exit 0

    (pack/ is not in pyright's include; the syntax gate relies on py_compile + a real build);

  - quick derivation probe (temporary script, deleted after verification): assert derived result ==

    `["pyperclip", "textual"]`.


### Step 5: Full Gate + Frozen Smoke Test + Backfill


- **Input**: all changes from steps 2-4.

- **Acceptance commands**:

  - `python -m pytest tests/ -q` → all green (expected 1574 passed, 7 skipped);

  - `python -m pyright yate/ tests/ tools/` → 0 errors;

  - `python -m pytest tests/test_architecture.py -q` → 22 passed;

  - `pack\pack.ps1 -SkipChangelog` rebuild + `dist\yate\yate.exe --diag`

    smoke test: exit 0, `[packages]` core line shows `pyperclip` / `textual` real

    versions (not "not installed") and columns are aligned — simultaneously proving the spec derivation took effect at build time,

    and the dist-info is still fully bundled.

- **Output**: check the review record checkboxes + backfill the commit numbers; backfill the execution record into the plan document

  (actual numbers, deviations if any); push the update to PR #47.


## V. Risks and Rollback


| Risk | Mitigation | Residual risk |
|---|---|---|
| Missing patch-target migration in step 2 | Fix all 3 occurrences in the same commit; pytest exposes it immediately | Low |
| pack/ not in pyright include, spec type/syntax errors escape | py_compile + real rebuild double gate | Low |
| yate not installed in build env causing empty derivation | `collect_submodules("yate")` already hard-fails first, no silent packaging | Very low |
| `copy_metadata` fails to resolve by declared name | declared names identical to the current hardcoded strings (`pyperclip`/`textual`), and importlib.metadata does PEP 503 canonical-name matching | Very low |
| new root module touches architecture guard | `dist_meta.py` is stdlib-only: no Protocol/TYPE_CHECKING/log/App handle involved, confirmed by rerunning 22 cases | Low |


Rollback: each step is an independent commit, just `git revert` the corresponding commit; no data/format migration,

the diagnostics output form is byte-for-byte unchanged except for the column-alignment fix.


## VI. Execution Record (backfilled 2026-10-03)


All steps 1-5 completed, commit sequence (`fix/diag-package-sync`):

`28f4588` docs(plan) → `fc5dd06` docs(reviews) → `2696aa1`

refactor(diag) extracted `yate/dist_meta.py` → `c9c8348` fix(diag) column width →

`736c637` fix(pack) spec derivation → this backfill docs.


Measured gates (worktree):


- `pytest tests/` → **1575 passed, 7 skipped** (all green; includes the new alignment guard

  `test_packages_section_column_alignment_uses_display_names` 1 case; the 1 more than the plan's

  expected 1574 is a baseline recording discrepancy from a prior session; the hard threshold is all-green);

- `pyright yate/ tests/ tools/` → **0 errors, 0 warnings, 0 informations**;

- `pytest tests/test_architecture.py -q` → **22 passed**;

- `py_compile pack/yate.spec pack/yate-onefile.spec` → exit 0;

- derivation probe: `sorted(requirement_groups().get("core", {}).values())` ==

  `['pyperclip', 'textual']` (temporary script deleted after verification);

- frozen rebuild (`pack\pack.ps1 -SkipChangelog`) + `dist\yate\yate.exe --diag`

  smoke test: exit 0, `[packages]` section core line `pyperclip 1.11.0` /

  `textual 8.2.8`, ts line versions normal (dist-info fully bundled, spec derivation took effect at build time),

  all detail lines' `": "` column position unique (column 22 aligned).


Step 3 negative rehearsal: with only the test added the new case failed (column positions `{11, 12}`, exit 1); after fix

28 passed (exit 0).


Deviation record (1 item, disclosed): step 2 also synchronously changed the now-stale `diagnostics._REQ_EXTRA_RE` reference in the `_EXTRA_MARKER_RE` comment of `tests/test_diagnostics.py` to

`dist_meta._REQ_EXTRA_RE` (comment-only, same-file consistency fix).


Verification process correction: during a gate rerun the cwd was mistakenly left in the main repo (ran the master test set),

identified and corrected using the full worktree cwd rerun as authoritative; additionally pyproject `addopts` already includes `-q`,

passing `-q` again on the command line stacks into `-qq` and suppresses the pytest summary line (recorded during investigation).
