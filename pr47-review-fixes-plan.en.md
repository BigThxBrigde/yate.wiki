# PR #47 Review Fix Plan (pr47-review-fixes)

> **Implementation status**: ✅ Implemented — full verification on 2026-10-05: document claims are consistent with code artifacts.

> AI teammate review ([note_51433486](https://gitee.com/jermaine/yate/pulls/47#note_51433486_conversation_191338572)).

> Branch: `fix/diag-package-sync`; this plan is an additional fix for the PR, merged together with it.

> Documented per plan-before-execute §1 criteria 1/2 (changes ≥3 files, touching both runtime and build-time sides).

## I. Goals and Non-Goals

**Goals**

1. Fix improvement 1: `[packages]` section column width computed by **rendered display name**

   (iterating `groups[group].values()`), eliminating the colon misalignment when "display name is longer than canonical name",

   plus an alignment guard test (fails before fix, passes after fix).

2. Fix improvement 2: the core dependency dist-info manifests of both specs are auto-derived at build time from

   `importlib.metadata.requires("yate")`, removing the

   hand-written `("pyperclip", "textual")` list; to this end, extract the Requires-Dist parsing into a

   stdlib-only leaf module `yate/dist_meta.py`, shared by runtime (diagnostics) and

   build time (spec) — no new dual maintenance point.

**Non-Goals**

- Do not change `_SKIPPED_EXTRAS` (dev/build groups are excluded from the report, preserving the user decision in issue IKJJFI);

- Do not touch the spec's ts loop (ts extras are still packaged one by one via `find_spec`, behavior unchanged);

- Do not change pack.ps1 (fixed in a previous round, unrelated to this review);

- Do not add a dist parameter to `requirement_groups()` (its only consumer is yate itself, YAGNI);

- Do not add "warn if core group is empty" to the spec (when yate is missing from the build environment,

  `collect_submodules("yate")` already hard-fails first, so the silent degradation path is unreachable);

- Do not change the rendering indentation form (2-space labels / 4-space details remain unchanged).

## II. Alternatives and Rejection Rationale

### Improvement 1 (Column Width)

- **A. Width iterates `.values()` (adopted)**: one-line change, semantics is "take max over the rendered set",

  consistent with the reviewer's suggestion.

- B. Render using canonical name (key): changes the displayed content on the render side, `Foo_Bar` would display as

  `foo-bar`, losing the declared metadata form; and `_package_version()` probing is more stable by declared name.

  Rejected.

- C. Independent column width per group: misalignment between groups, visually messier (current design uses one alignment line for the whole section). Rejected.

### Improvement 2 (Spec Derivation)

- **A. Extract leaf module `yate/dist_meta.py`, shared by both sides (adopted)**: regex and parsing logic

  single source; the spec imports only the stdlib-only module (`re` + `importlib.metadata`),

  so build time does not pull in the editor/textual import chain; the spec resolves both the PROJECT_ROOT injected via sys.path

  and the editable install.

- B. spec directly `from yate.diagnostics import _REQ_DIST_RE, _REQ_EXTRA_RE`:

  cross-module private-name import; and the top-level `from yate.editor import Editor` in `diagnostics.py`

  would drag the entire editor/textual import chain into spec execution time — not worth it for two regexes. Rejected.

- C. Copy the two regexes inside the spec (with cross-referencing comments): the manifest is derived, but the parsing logic becomes

  three copies across diagnostics + two specs — exactly the dual maintenance this review aims to eliminate. Rejected.

- D. Reviewer's original snippet (`split(";")[0].strip().split()[0]` + `"extra ==" not in r`):

  **disproven by experiment** (probe 2026-10-03) — for this repo's real metadata

  `'textual>=8.0'` yields name `'textual>=8.0'` (copy_metadata would inevitably fail);

  a spaceless marker `extra=='ts'` slips through the filter. Direction retained, implementation switched to regex. Rejected.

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

> Each step committed independently; commit messages per `git-commit-message.md` (English, PowerShell

> here-string). Working directory: worktree `<worktree>`.

### Step 1: Register and Plan Document (Commit First After Approval)

- **Input**: this plan + review record (both already on disk, pending commit).

- **Changed files**: `.trae/documents/pr47-review-fixes-plan.md` (this file),

  `.trae/reviews/2026-10-03-pr47-ai-review.md`.

- **Output**: two `docs` commits (`docs(plan)` / `docs(reviews)`).

- **Acceptance**: visible via `git log --oneline -2`; relative links within the document are reachable.

### Step 2: Extract `yate/dist_meta.py` (`refactor(diag)` commit)

- **Input**: `yate/diagnostics.py:56-60` (two regex constants) and

  `yate/diagnostics.py:440-449` (parsing loop).

- **Changed files**:

  - Create `yate/dist_meta.py` (L0 leaf, stdlib only: `re` +

    `importlib.metadata`): migrate `_REQ_DIST_RE` / `_REQ_EXTRA_RE`

    (`#:` doc comments), add a public function

    `requirement_groups() -> dict[str, dict[str, str]]` — parse

    `requires("yate")` into `{extra: {canonical: display}}`, unmarked entries go into

    `core`; return `{}` when `requires()` returns `None`; skip malformed entries without a leading distribution name

    (hatchling output is always valid, defensive). Module docstring declares the dual consumers.

  - `yate/diagnostics.py`: remove the two regex constants and the parsing loop,

    `_section_packages()` now calls `requirement_groups()`; `_SKIPPED_EXTRAS` /

    sorting / empty-group filtering / rendering stay in place (display policy belongs to diagnostics).

  - `tests/test_diagnostics.py`: 3 occurrences of

    `patch("yate.diagnostics.importlib_metadata.requires", ...)` repointed to

    `yate.dist_meta.importlib_metadata.requires`

    (the `version` probe is still initiated by diagnostics' `_package_version`, whose

    patch target is unchanged; involves in total

    `test_packages_section_parses_controlled_requirements` /

    `test_packages_section_without_requires_metadata_is_empty` /

    `test_packages_section_without_core_requirements_renders_extras_only`).

- **Output**: behavior-equivalent refactor (manifest rendering byte-for-byte unchanged).

- **Acceptance**:

  - `python -m pytest tests/test_diagnostics.py -q` → 27 passed;

  - `python -m pyright yate/ tests/ tools/` → 0 errors;

  - `python -m pytest tests/test_architecture.py -q` → 22 passed

    (new root module is stdlib-only, touches no guard whitelist).

### Step 3: Column Width Fix (`fix(diag)` commit)

- **Input**: `yate/diagnostics.py` `_section_packages()` width line;

  review record improvement 1; probe measurement (old column position `{11, 12}` / new `{12, 12}`).

- **Changed files**:

  - `yate/diagnostics.py`:

    `width = max(len(name) for group in ordered for name in groups[group].values())`

  - `tests/test_diagnostics.py`: add

    `test_packages_section_column_alignment_uses_display_names` —

    controlled requirements `["textual>=8.0", "Foo__Bar>=1.0; extra == 'ts'"]`

    (display name `Foo__Bar` 8 > canonical name `foo-bar` 7), assert all detail lines

    have a unique `": "` column position; version probe still patches

    `yate.diagnostics.importlib_metadata.version`.

- **Output**: alignment defect fix + guard test.

- **Acceptance**:

  - `python -m pytest tests/test_diagnostics.py -q` → 28 passed

    (the new test fails on pre-fix code and passes after fix; the executing agent must first run

    a negative rehearsal before changing code, consistent with code-review-fixes convention);

  - `python -m pyright yate/ tests/ tools/` → 0 errors.

### Step 4: Spec Build-Time Derivation (`fix(pack)` commit)

- **Input**: review record improvement 2; `pack/yate.spec:82-91` /

  `pack/yate-onefile.spec:89-98` (isomorphic appended section).

- **Changed files**: `pack/yate.spec`, `pack/yate-onefile.spec` (isomorphic changes):

  - After the sys.path guard block, add

    `from yate.dist_meta import requirement_groups` (must be imported after PROJECT_ROOT

    is added to `sys.path`; add a comment noting the spec execution-order constraint);

  - Replace the core loop with:

```python

    yate_datas = copy_metadata("yate")

    # Core dependencies derive from yate's own dist metadata (same parser
    # as yate.diagnostics): whatever pyproject lists without an extra
    # marker ships its dist-info, so a new core dep never needs a spec edit.

    for _core_pkg in sorted(requirement_groups().get("core", {}).values()):

        yate_datas += copy_metadata(_core_pkg)

```

- Sync the section comments (change the `pyperclip` example to wording like "derived from metadata").

- **Output**: behavior-equivalent for this repo (derived result is exactly `pyperclip`, `textual` sorted),

  zero spec changes needed for new core dependencies.

- **Acceptance**:

-   `python -m py_compile pack/yate.spec pack/yate-onefile.spec` → exit 0

  (pack/ is not in pyright's include, so the syntax gate relies on py_compile + real build);

- Quick derivation probe (temporary script, deleted after verification): assert derived result ==

  `["pyperclip", "textual"]`.

### Step 5: Full Gate + Frozen Smoke Test + Backfill

- **Input**: all changes from steps 2-4.

- **Acceptance commands**:

  - `python -m pytest tests/ -q` → all green (expected 1574 passed, 7 skipped);

  - `python -m pyright yate/ tests/ tools/` → 0 errors;

  - `python -m pytest tests/test_architecture.py -q` → 22 passed;

  - `pack\pack.ps1 -SkipChangelog` rebuild + `dist\yate\yate.exe --diag`

    smoke test: exit 0, `[packages]` core rows show real `pyperclip` / `textual`

    versions (not "not installed") and are column-aligned — proving both that spec derivation takes effect at build time,

    and that dist-info is still fully bundled.

- **Output**: check the review record checkboxes + backfill commit hashes; backfill the plan document with the execution record

  (measured numbers, deviations if any); push to update PR #47.

## V. Risks and Rollback

| Risk | Mitigation | Residual Risk |
|---|---|---|
| patch target migration missed (step 2) | all 3 occurrences fixed within the same commit; pytest exposes it immediately | Low |
| pack/ not in pyright include, spec type/syntax errors escape | py_compile + real rebuild double gate | Low |
| yate not installed in build environment causes empty derivation | `collect_submodules("yate")` already hard-fails first, no silent packaging | Very low |
| `copy_metadata` fails to resolve by declared name | declared names exactly match the current hard-coded strings (`pyperclip`/`textual`), and importlib.metadata does PEP 503 canonical-name matching | Very low |
| new root module touches architecture guards | `dist_meta.py` is stdlib-only: no Protocol/TYPE_CHECKING/log/App handles involved, confirmed by re-running 22 cases | Low |

Rollback: each step is committed independently, just `git revert` the corresponding commit; no data/format migration,

diagnostics output form is byte-for-byte unchanged except for the column-alignment fix.

## VI. Execution Record (Backfilled 2026-10-03)

All steps 1-5 completed; commit sequence (`fix/diag-package-sync`):

`28f4588` docs(plan) → `fc5dd06` docs(reviews) → `2696aa1`

refactor(diag) extracted `yate/dist_meta.py` → `c9c8348` fix(diag) column width →

`736c637` fix(pack) spec derivation → this backfill docs.

Measured gates (worktree):

- `pytest tests/` → **1575 passed, 7 skipped** (all green; includes the new alignment guard

  `test_packages_section_column_alignment_uses_display_names` 1 case; compared to the plan

  expectation of 1574, the extra 1 is a baseline-record-caliber deviation from a prior session; the hard threshold is all-green);

- `pyright yate/ tests/ tools/` → **0 errors, 0 warnings, 0 informations**;

- `pytest tests/test_architecture.py -q` → **22 passed**;

- `py_compile pack/yate.spec pack/yate-onefile.spec` → exit 0;

- Derivation probe: `sorted(requirement_groups().get("core", {}).values())` ==

  `['pyperclip', 'textual']` (temporary script deleted after verification);

- Frozen rebuild (`pack\pack.ps1 -SkipChangelog`) + `dist\yate\yate.exe --diag`

  smoke test: exit 0, `[packages]` section core rows `pyperclip 1.11.0` /

  `textual 8.2.8`, ts rows have normal versions (dist-info fully bundled, spec derivation effective at build time

  ), all detail rows have a unique `": "` column position (aligned at column 22).

Step 3 negative rehearsal: with only the test added, the new case failed (column position `{11, 12}`, exit 1); after the fix

28 passed (exit 0).

Deviation record (1 item, disclosed): step 2 incidentally changed the

  stale `diagnostics._REQ_EXTRA_RE` reference in the `_EXTRA_MARKER_RE` comment of `tests/test_diagnostics.py` to

  `dist_meta._REQ_EXTRA_RE` (comment-only, same-file consistency fix).

Verification correction: during a gate re-run, the cwd was once mistakenly left in the main repo (ran the master test set),

identified and corrected by a full re-run with the worktree cwd as the source of truth; additionally, pyproject's `addopts` already includes `-q`,

passing `-q` again on the command line stacks into `-qq` and suppresses the pytest summary line (troubleshooting note).
