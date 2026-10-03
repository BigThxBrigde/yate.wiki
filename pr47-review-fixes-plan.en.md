# PR #47 Review Fix Plan (pr47-review-fixes)



> Source: [review log](../reviews/2026-10-03-pr47-ai-review.md) ← Gitee PR #47

> AI teammate review ([note_51433486](https://gitee.com/jermaine/yate/pulls/47#note_51433486_conversation_191338572)).

> Branch: `fix/diag-package-sync`; this plan is an add-on fix for that PR and merges together with it.

> Filed per plan-before-execute §一 criteria 1/2 (changes span ≥3 files, touching both runtime and build-time sides).



## I. Goals and Non-Goals



**Goals**



1. Fix improvement 1: compute the `[packages]` section column width from the **rendered display name**

   (iterate `groups[group].values()`), eliminating the colon misalignment that occurs when

   "display name is longer than canonical name", and add an alignment guard test

   (fails before the fix, passes after).

2. Fix improvement 2: derive the core dependency dist-info lists of both specs automatically at build time from

   `importlib.metadata.requires("yate")`, removing the hand-written

   `("pyperclip", "textual")` list; to do this, extract the Requires-Dist parsing into a

   stdlib-only leaf module `yate/dist_meta.py`, shared by both the runtime (diagnostics) and

   the build-time (spec) sides — no new dual-maintenance point.



**Non-Goals**



- Do not change `_SKIPPED_EXTRAS` (the dev/build groups stay out of the report, per issue IKJJFI user decision);

- Do not touch the spec's ts loop (ts extras are still packaged one-by-one via `find_spec`, behavior unchanged);

- Do not modify pack.ps1 (fixed in the previous round, unrelated to this review);

- Do not add a `dist` parameter to `requirement_groups()` (its only consumer is yate itself, YAGNI);

- Do not add a "warn if core group is empty" check in the spec (when yate is missing in the build environment,

  `collect_submodules("yate")` already hard-fails first, so the silent-degradation path is never reached);

- Do not change the rendered indentation shape (2-space labels / 4-space details remain unchanged).



## II. Alternatives and Rejection Rationale



### Improvement 1 (column width)



- **A. Traverse `.values()` for width (adopted)**: a one-line change, whose semantics is exactly "take max over the rendered set",

  consistent with the reviewer's suggestion.

- B. Render using the canonical name (key): changes what the render side displays, and `Foo_Bar`-like names would show as

  `foo-bar`, losing the metadata declaration shape; moreover `_package_version()` probing is more stable by declared name.

  Rejected.

- C. Independent column width per group: misalignment between groups, visually messier (current design is a single alignment line for the whole section). Rejected.



### Improvement 2 (spec derivation)



- **A. Extract leaf module `yate/dist_meta.py`, shared by both sides (adopted)**: single source of truth for the regex and parsing logic;

  the spec only imports the stdlib-only module (`re` + `importlib.metadata`),

  pulling no editor/textual import chain at build time; resolveable both via the PROJECT_ROOT

  injected into sys.path by the spec and via editable installs.

- B. spec directly does `from yate.diagnostics import _REQ_DIST_RE, _REQ_EXTRA_RE`:

  cross-module reference to private names; and `diagnostics.py`'s top-level `from yate.editor import Editor`

  would drag the entire editor/textual import chain into spec execution time — not worth it for two regexes. Rejected.

- C. Copy the two regexes inside the spec (cross-referencing comments): the list is derived, yet the parsing logic becomes

  three copies across diagnostics + two specs — exactly the dual-maintenance this review aims to eliminate. Rejected.

- D. Reviewer's original snippet (`split(";")[0].strip().split()[0]` + `"extra ==" not in r`):

  **disproven by testing** (probe 2026-10-03) — against this repo's real metadata

  `'textual>=8.0'` it yields `'textual>=8.0'` (copy_metadata would fail);

  the no-space marker `extra=='ts'` slips through filtering. Direction kept, implementation switched to regex. Rejected.



## III. Data Flow



```mermaid

flowchart TD

    A["pyproject.toml<br/>dependencies + extras"] -->|hatchling 构建期烙入| B["yate dist-info<br/>METADATA Requires-Dist"]

    B -->|importlib.metadata.requires| C["yate.dist_meta.requirement_groups()<br/>{extra: {canonical: display}}"]

    C -->|groups dict| D["diagnostics._section_packages<br/>过滤 dev/build + 排序 + 列宽 + 渲染"]

    C -->|sorted get core .values| E["pack/yate.spec / yate-onefile.spec<br/>构建期 copy_metadata 逐个打包 dist-info"]

    D --> F["yate --diag [packages]（列对齐）"]

    E --> G["冻结 exe 内 version() 探测可用"]

```



## IV. Step-by-Step Implementation



> Each step is committed independently; commit messages follow `git-commit-message.md` (English, PowerShell

> here-string). Working directory: worktree `D:\Programming\yate-diag-package-sync`.



### Step 1: Registration and Plan Document (commit first after approval)



- **Input**: this plan + the review log (both already written to disk, pending commit).

- **Files changed**: `.trae/documents/pr47-review-fixes-plan.md` (this file),

  `.trae/reviews/2026-10-03-pr47-ai-review.md`.

- **Output**: two `docs` commits (`docs(plan)` / `docs(reviews)`).

- **Acceptance**: visible via `git log --oneline -2`; relative links within the doc are reachable.



### Step 2: Extract `yate/dist_meta.py` (`refactor(diag)` commit)



- **Input**: `yate/diagnostics.py:56-60` (two regex constants) and

  `yate/diagnostics.py:440-449` (parsing loop).

- **Files changed**:

  - New `yate/dist_meta.py` (L0 leaf, stdlib only: `re` +

    `importlib.metadata`): migrate in `_REQ_DIST_RE` / `_REQ_EXTRA_RE`

    (`#:` doc comments), add public function

    `requirement_groups() -> dict[str, dict[str, str]]` — parse

    `requires("yate")` into `{extra: {canonical: display}}`, entries without a marker go into

    `core`; when `requires()` returns `None`, return `{}`; skip malformed entries with no leading distribution name

    (hatchling output is always valid, defensive). Module docstring declares the dual consumers.

  - `yate/diagnostics.py`: remove the two regex constants and the parsing loop,

    `_section_packages()` now calls `requirement_groups()`; `_SKIPPED_EXTRAS` /

    sorting / empty-group filtering / rendering stay in place (display policy belongs to diagnostics).

  - `tests/test_diagnostics.py`: 3 occurrences of

    `patch("yate.diagnostics.importlib_metadata.requires", ...)` repointed to

    `yate.dist_meta.importlib_metadata.requires`

    (the `version` probe is still initiated by diagnostics' `_package_version`, its

    patch target unchanged; a total of

    `test_packages_section_parses_controlled_requirements` /

    `test_packages_section_without_requires_metadata_is_empty` /

    `test_packages_section_without_core_requirements_renders_extras_only`).

- **Output**: behavior-equivalent refactor (the list rendering is byte-for-byte unchanged).

- **Acceptance**:

  - `python -m pytest tests/test_diagnostics.py -q` → 27 passed;

  - `python -m pyright yate/ tests/ tools/` → 0 errors;

  - `python -m pytest tests/test_architecture.py -q` → 22 passed

    (the new root module is stdlib-only and touches no guard allowlist).



### Step 3: Column Width Fix (`fix(diag)` commit)



- **Input**: the width line of `_section_packages()` in `yate/diagnostics.py`;

  review log improvement 1; probe testing (old column positions `{11, 12}` / new `{12, 12}`).

- **Files changed**:

  - `yate/diagnostics.py`:

    `width = max(len(name) for group in ordered for name in groups[group].values())`

  - `tests/test_diagnostics.py`: add

    `test_packages_section_column_alignment_uses_display_names` —

    controlled requirements `["textual>=8.0", "Foo__Bar>=1.0; extra == 'ts'"]`

    (display name `Foo__Bar` 8 > canonical name `foo-bar` 7), assert all detail rows have a

    unique `": "` column position; the version probe still patches

    `yate.diagnostics.importlib_metadata.version`.

- **Output**: alignment defect fix + guard test.

- **Acceptance**:

  - `python -m pytest tests/test_diagnostics.py -q` → 28 passed

    (the new test fails on the pre-fix code and passes after, so the executor must first run a

    negative rehearsal before changing the code, consistent with the code-review-fixes convention);

  - `python -m pyright yate/ tests/ tools/` → 0 errors.



### Step 4: Spec Build-Time Derivation (`fix(pack)` commit)



- **Input**: review log improvement 2; `pack/yate.spec:82-91` /

  `pack/yate-onefile.spec:89-98` (homomorphic appended sections).

- **Files changed**: `pack/yate.spec`, `pack/yate-onefile.spec` (homomorphic changes):

  - After the sys.path guard block, add

    `from yate.dist_meta import requirement_groups` (must import after PROJECT_ROOT is on

    `sys.path`, with a comment explaining the spec execution-order constraint);

  - Replace the core loop with:

    ```python

    yate_datas = copy_metadata("yate")

    # Core dependencies derive from yate's own dist metadata (same parser

    # as yate.diagnostics): whatever pyproject lists without an extra

    # marker ships its dist-info, so a new core dep never needs a spec edit.

    for _core_pkg in sorted(requirement_groups().get("core", {}).values()):

        yate_datas += copy_metadata(_core_pkg)

    ```

  - Update section comments in sync (the `pyperclip` example reworded to "derived from metadata").

- **Output**: behavior-equivalent for this repo (the derived result is exactly `pyperclip`, `textual` sorted),

  a newly added core dependency requires zero spec changes.

- **Acceptance**:

  - `python -m py_compile pack/yate.spec pack/yate-onefile.spec` → exit 0

    (pack/ is not in pyright's include, so the syntax gate relies on py_compile + a real build);

  - Quick derivation probe (temporary script, deleted after verification): assert derived result ==

    `["pyperclip", "textual"]`.



### Step 5: Full Gate + Frozen Smoke + Backfill



- **Input**: all changes from steps 2-4.

- **Acceptance commands**:

  - `python -m pytest tests/ -q` → all green (expected 1574 passed, 7 skipped);

  - `python -m pyright yate/ tests/ tools/` → 0 errors;

  - `python -m pytest tests/test_architecture.py -q` → 22 passed;

  - `pack\pack.ps1 -SkipChangelog` rebuild + `dist\yate\yate.exe --diag`

    smoke: exit 0, the `[packages]` core row shows `pyperclip` / `textual` real

    versions (not "not installed") and columns are aligned — proving at once that spec derivation takes effect at build time and

    the dist-info is still fully bundled.

- **Output**: review-log checkboxes ticked + commit hashes backfilled; plan doc backfilled with execution record

  (tested numbers, deviations if any); push update to PR #47.



## V. Risks and Rollback



| Risk | Mitigation | Residual Risk |
|---|---|---|
| Missed patch-target migration in step 2 | Fix all 3 spots within the same commit; pytest surfaces it immediately | Low |
| pack/ not in pyright include, spec type/syntax errors escape | py_compile + real rebuild dual gate | Low |
| yate not installed in build env causing empty derivation | `collect_submodules("yate")` already hard-fails first, no silent packaging | Very low |
| `copy_metadata` fails resolving by declared name | Declared names exactly match the current hard-coded strings (`pyperclip`/`textual`), and importlib.metadata does PEP 503 canonical-name matching | Very low |
| New root module touches an architecture guard | `dist_meta.py` is stdlib-only: no Protocol/TYPE_CHECKING/log/App handles, confirmed by re-running the 22 test cases | Low |



Rollback: each step is an independent commit, simply `git revert` the corresponding commit; no data/format migration,

the diagnostics output shape is byte-for-byte unchanged except for the column-alignment fix.



## VI. Execution Record (backfilled 2026-10-03)



All steps 1-5 completed, commit sequence (`fix/diag-package-sync`):

`28f4588` docs(plan) → `fc5dd06` docs(reviews) → `2696aa1`

refactor(diag) extract `yate/dist_meta.py` → `c9c8348` fix(diag) column width →

`736c637` fix(pack) spec derivation → this backfill docs.



Measured gates (worktree):



- `pytest tests/` → **1575 passed, 7 skipped** (all green; includes the new alignment guard

  `test_packages_section_column_alignment_uses_display_names` 1 case, one more than the plan's

  expected 1574 due to a baseline-record口径 discrepancy in a prior session; the hard threshold is all-green);

- `pyright yate/ tests/ tools/` → **0 errors, 0 warnings, 0 informations**;

- `pytest tests/test_architecture.py -q` → **22 passed**;

- `py_compile pack/yate.spec pack/yate-onefile.spec` → exit 0;

- Derivation probe: `sorted(requirement_groups().get("core", {}).values())` ==

  `['pyperclip', 'textual']` (temporary script deleted after verification);

- Frozen rebuild (`pack\pack.ps1 -SkipChangelog`) + `dist\yate\yate.exe --diag`

  smoke: exit 0, the `[packages]` section core row `pyperclip 1.11.0` /

  `textual 8.2.8`, ts row versions normal (dist-info fully bundled, spec derivation in effect at build time),

  all detail rows have a unique `": "` column position (aligned at column 22).



Step 3 negative rehearsal: with only the test added the new case failed (column positions `{11, 12}`, exit 1), after the fix

28 passed (exit 0).



Deviation record (1 item, disclosed): step 2 incidentally also updated the stale `diagnostics._REQ_EXTRA_RE` reference inside the

`_EXTRA_MARKER_RE` comment in `tests/test_diagnostics.py` to

`dist_meta._REQ_EXTRA_RE` (comment-only, same-file consistency fix).



Verification correction: during gate re-runs, once the cwd was mistakenly left in the main repo (running the master test set),

which was identified and corrected by re-running in full from the worktree cwd; also, pyproject's `addopts` already includes `-q`,

so passing `-q` again on the command line stacks into `-qq` and suppresses the pytest summary line (recorded for tracing).
