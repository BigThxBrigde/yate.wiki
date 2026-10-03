# diag-package-sync Sub-Plan Overview (issue IKJJFI)

> Source: <https://gitee.com/jermaine/yate/issues/IKJJFI>

> "The package info from `yate --diag` is incomplete (missing pyperclip)... can
> pyproject.toml and `_section_packages` be auto-synced so there's no need to
> manually edit two places"

> worktree / branch: `../yate-diag-package-sync` @ `fix/diag-package-sync`

> (Sandbox rebuilt, `.venv\Scripts\python.exe -c "import yate; print(yate.__file__)"`
> points to the worktree, verified working)

## I. Goals and Non-Goals

**Goals**

1. The `[packages]` section of `yate --diag` automatically derives the full
   dependency list from yate's own installed dist metadata
   (`importlib.metadata.requires("yate")`);
   pyproject.toml becomes the single source of truth, with zero manual syncing
   when adding/removing dependencies;

2. pyperclip (a core dependency) appears in the report; the "not installed"
   fallback semantics are preserved;

3. Frozen builds (`pack/yate.spec` / `pack/yate-onefile.spec`) also ship yate's
   own dist-info, so the `[packages]` section works inside the exe as well.

**Non-Goals**

- Leave `--version` output and the Windows tree-sitter version guard untouched
  (continue with targeted `version()` probing);

- Do not display version specifier constraints (show only dist name + installed
  version);

- Do not introduce a `packaging` dependency (parse Requires-Dist strings with
  stdlib `re`).

## II. Root Cause and Approach (summary, see sub-plans for details)

- Root cause: [yate/diagnostics.py](../../yate/diagnostics.py#L415-L428)
  `_section_packages()` hardcodes 4 package names, maintained in two places
  alongside pyproject.toml;

- Approach: read yate's own dist metadata `requires("yate")` at runtime
  (hatchling bakes pyproject's dependencies + extras into dist-info
  METADATA Requires-Dist headers during build/install), which works uniformly
  across all three install forms (editable / wheel / frozen). Rejected
  alternatives: parsing the source-tree pyproject.toml at runtime (wheels/exe
  don't ship that file), generating a manifest resource at build time (an extra
  generated artifact), merely adding one hardcoded line (doesn't fix the root
  cause);

- Display form: grouped by extra (`core` always first, extra groups sorted by
  name; within a group sorted by name, deduplicated by canonical name);
  **the two toolchain extras `dev` / `build` are excluded from the diagnostics
  list** (user decision: pyinstaller / pillow / pytest etc. are irrelevant to
  runtime diagnostics; filtering by extra group name is a display policy,
  membership is still derived automatically from metadata, so newly added
  feature extras show up by default).
  The three tree-sitter packages are declared by the ts extra and display as
  usual.

## III. Sub-Plan Index and Execution Waves

Large-task criterion: product file changes = diagnostics.py + 2 specs = **3**
(≥3).
The wave table is the sole basis for execution scheduling; no reordering after
approval.

| wave | sub-plan | exclusive files | parallelism |
|---|---|---|---|
| wave-1 | [plan-a: diagnostics derivation logic + tests](diag-package-sync-diagnostics-plan-a.md) | `yate/diagnostics.py`, `tests/test_diagnostics.py` | ∥ plan-b (no file overlap) |
| wave-1 | [plan-b: add yate dist-info to frozen builds](diag-package-sync-pack-metadata-plan-b.md) | `pack/yate.spec`, `pack/yate-onefile.spec` | ∥ plan-a (no file overlap) |
| wave-2 | joint acceptance (overview closing section) | no new changes | serial, after all of wave-1 passes |

## IV. Dependency Graph

```mermaid

flowchart LR

    A["pyproject.toml<br/>dependencies + extras"] -->|"hatchling build/install"| B["yate dist-info<br/>METADATA Requires-Dist"]

    B -->|"requires('yate')<br/>plan-a"| C["_section_packages()"]

    C --> D["[packages] section<br/>core / extras grouping"]

    E["copy_metadata('yate')<br/>plan-b"] -.->|frozen build| B

    F["wave-2 joint acceptance<br/>exe --diag contains pyperclip"]

    C --> F

    E --> F

```

## V. Architecture Boundary Notes

- **No new cross-layer dependency edges**: diagnostics.py belongs to the existing
  `--diag` flow surface (already imports `yate.editor.Editor`); this change only
  adds stdlib `re` / `importlib.metadata` usage, no upward imports, no new
  `editor_view` imports (no R11 allowlist registration needed);

- R2/R6/R12 not involved: no new Protocol, no `TYPE_CHECKING`, no logging calls
  (the R12 lazy-format guard naturally has no violation in the new code);

- Guard: no new `tests/test_architecture.py` cases; the existing 22 cases must
  all be green.

## VI. wave-2 Joint Acceptance and Wrap-Up (executed by the lead agent)

1. Full gate (worktree sandbox):

   - `.venv\Scripts\python.exe -m pyright yate/ tests/ tools/` → 0 diagnostics;

   - `.venv\Scripts\python.exe -m pytest tests/ -q` → all green;

   - `python -m pytest tests/test_architecture.py -q` → 22 passed;

   - Coverage gate: `python -m pytest tests --cov=yate --cov-branch
     --cov-report=term-missing --cov-fail-under=75` → ≥75%.

2. Frozen joint smoke test: `powershell -File pack\pack.ps1` →
   `dist\yate\yate.exe --diag`'s `[packages]` section contains pyperclip and
   the grouping form.

3. Backfill real numbers and deviation records into the plan doc; commit in
   separate changes per `git-commit-message.md`
   (`feat(diag)` / `fix(pack)` / `docs(plan)`), commit only, do not push.

## VII. Execution Log (backfilled at wrap-up)

**wave-1 (2026-10-02, both sub-plans dispatched in parallel to plan-executor members, independently reviewed by the lead agent)**

- plan-a: `tests/test_diagnostics.py` 26→27 passed (including T6 added in review
  round 1),
  `pyright yate/diagnostics.py tests/test_diagnostics.py` 0 diagnostics,
  `python -m yate --diag` measured `[packages]` section as core: (pyperclip
  1.11.0 / textual 8.2.8) + ts: (tree-sitter 0.25.2 / tree-sitter-bash 0.25.1 /
  tree-sitter-python 0.25.0), with no dev/build/toolchain rows;

- plan-b: the appended sections and datas concatenation in both specs are
  verbatim isomorphic, `compile()` syntax smoke test exit 0;

- Commits: `feat(diag)` 8d5ba7a, `fix(pack)` 79d41ac; iterations: `fix(diag)`
  8ec8e92 (review round 1 major), `fix(pack)` eb8d8af (frozen smoke iteration
  2); subsequent assignments: `fix(pack)` pack.ps1 stderr fragility fix +
  `docs(plan)` backfill of this entry.

**wave-2 (executed by the lead agent)**

- Full gate: `pytest tests/ -q` → 1573 passed / 7 skipped, exit 0;
  `pyright yate/ tests/ tools/` → 0 errors 0 warnings 0 informations, exit 0;
  `tests/test_architecture.py` → 22 passed;
  coverage gate → 90.97% (≥75), exit 0;

- Frozen smoke test (`pack\pack.ps1` → `dist\yate\yate.exe --diag`, exit 0,
  no `<probe failed>`):

  ```ini

  [packages]

    core:

      pyperclip         : 1.11.0

      textual           : 8.2.8

    ts:

      tree-sitter       : 0.25.2

      tree-sitter-bash  : 0.25.1

      tree-sitter-python: 0.25.0

  ```

  The first smoke round exposed iteration 2: inside the exe pyperclip showed
  "not installed" (code was bundled, dist-info was not; textual happened to be
  correct thanks to the contrib hook) → plan-b added
  a core-dependency dist-info loop (eb8d8af), retest passed (the table above is
  the retest result);
  during this, one smoke run misread a stale artifact (executed before the
  rebuild finished), it was re-run and corrected;

- Final state confirmed: `tests/test_diagnostics.py + tests/test_architecture.py`
  49 passed, `pyright yate/ tests/ tools/` 0 diagnostics (all exit 0);

- Build side effect: pack.ps1 refreshed `yate/resources/changelog.*.md`
  (including entries for this commit); whether to commit it along with the
  release is a release decision — per the script's guidance it is kept as
  uncommitted changes and recorded here.

**Review (code-review-expert, round 1) conclusions and handling**

- major: `KeyError` on an empty core group (`ordered` unconditionally contains
  core, `groups` may lack that key; reproduced by the reviewer's probe) → fixed
  (discard empty groups before rendering, 8ec8e92), and plan-a §3.2 snippet
  updated accordingly, guard test case T6 added;

- minor (`_group_slices` detail rows before the first label line "silently
  falling into the empty group"): verified to be a **non-issue** — in that
  scenario `slices[""]` is never seeded and a `KeyError` is actually raised
  (loud failure, tests would error out); the suggested `assert "" not in slices`
  (dead code) was not adopted;

- nit (`_REQ_EXTRA_RE` composite marker takes the first group): hatchling emits
  one line per extra, unreachable with current metadata, accepted as-is;

- nit (deviations not backfilled): now recorded by this section.

**Deviation Log**

1. plan-a's blueprint `_kv()` (detail rows indented 2 spaces) contradicts the
   plan's T3 "detail rows indented 4 spaces"; the implementation uses a
   4-space f-string, consistent with this file's paths/yaterc/extensions
   sections' "2-space label + 4-space entry" convention, and the
   `_KV_LINE_RE` docstring explicitly states that form is valid;

2. Tests access module-private members via `_private()` getattr (writing
   `diagnostics._...` directly triggers pyright strict `reportPrivateUsage`);
   test_fonts.py / test_completion_popup.py follow the same existing
   convention, with zero ignore comments;

3. Under Windows PowerShell 5.1 + `$ErrorActionPreference = "Stop"`, when
   PyInstaller is missing, `import PyInstaller`'s stderr triggers a
   NativeCommandError and exits early (a pre-existing fragility of the script,
   unrelated to this issue);
   initially worked around by running `pip install -e ".[build,ts]"` first and
   then re-running, **fix assigned by the user as a follow-up**:
   the script no longer redirects native command stderr (under 5.1, redirected
   stderr counts as a terminating error, fixed in 7.2), PyInstaller detection
   switched to `importlib.util.find_spec` (zero output),
   the other two `2>&1` occurrences removed as well, with uniform
   `$LASTEXITCODE` checks; measured from a PyInstaller-missing state →
   dependencies auto-installed → build completed with exit 0
   (`fix(pack)` commit, see the wave-2 commit list).

- [x] wave-1 plan-a measured results

- [x] wave-1 plan-b measured results

- [x] wave-2 gate numbers and frozen smoke test

- [x] deviation log
