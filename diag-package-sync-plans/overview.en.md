# diag-package-sync Sub-plan Overview (issue IKJJFI)



> **Implementation status**: ✅ Implemented — full cross-check on 2026-10-05: documentation statements are consistent with code artifacts.

> "The package info from `yate --diag` is incomplete (missing pyperclip)... Can `pyproject.toml` and `_section_packages` be synced automatically, without manually editing two places?"

> worktree / branch: `../yate-diag-package-sync` @ `fix/diag-package-sync`

> (Sandbox rebuilt; `.venv\Scripts\python.exe -c "import yate; print(yate.__file__)"` points to the worktree, verified working)



## I. Goals and Non-goals



**Goals**



1. The `[packages]` section of `yate --diag` automatically derives the full dependency list from yate's own installed distribution metadata (`importlib.metadata.requires("yate")`); `pyproject.toml` becomes the single source of truth, with zero manual synchronization when adding/removing dependencies;

2. pyperclip (a core dependency) appears in the report; the `not installed` degradation semantics are preserved;

3. The frozen build (`pack/yate.spec` / `pack/yate-onefile.spec`) additionally carries yate's own dist-info, so the `[packages]` section is also available inside the exe.



**Non-goals**



- Does not touch the `--version` output or the Windows tree-sitter version guard (continues `version()` targeted probing);

- Does not display version specifier constraints (only shows dist name + installed version);

- Does not introduce a `packaging` dependency (parses the Requires-Dist string with stdlib `re`).



## II. Root Cause and Approach Selection (overview; details in sub-plans)



- Root cause: ](../../../yate/diagnostics.py#L415-L428)
  `_section_packages()` hardcodes 4 package names, maintained in two places alongside `pyproject.toml`;

- Approach: At runtime, read yate's own dist metadata `requires("yate")` (hatchling bakes pyproject's dependencies + extras into the Requires-Dist header of the dist-info METADATA during build/install), so the three install forms (editable / wheel / frozen) take effect uniformly. Rejected approaches: parsing the source-tree pyproject.toml at runtime (wheel/exe don't carry that file), generating a manifest resource at build time (an extra set of artifacts), and merely adding one hardcoded line (does not fix the root cause);

- Display form: Grouped by extra (`core` always first, extra groups sorted by name; within a group sorted by name, deduplicated by canonical name); **the two toolchain extras `dev` / `build` are excluded from the diagnostic list** (user decision: pyinstaller / pillow / pytest etc. are unrelated to running diagnostics; filtering by extra group name is a display strategy — membership is still auto-derived from metadata, and future new feature extras are shown by default). The three tree-sitter packages are declared by the ts extra and displayed as usual.



## III. Sub-plan Index and Execution Waves



Large-task criterion: product file changes = diagnostics.py + 2 specs = **3** (≥3).
The wave table is the sole basis for execution scheduling and must not be reordered once approved.



| wave | sub-plan | exclusive files | parallelism |
|---|---|---|---|
| wave-1 | [plan-a: diagnostics derivation logic + tests](diag-package-sync-diagnostics-plan-a.md) | `yate/diagnostics.py`, `tests/test_diagnostics.py` | ∥ plan-b (no file overlap) |
| wave-1 | [plan-b: frozen build adds yate dist-info](diag-package-sync-pack-metadata-plan-b.md) | `pack/yate.spec`, `pack/yate-onefile.spec` | ∥ plan-a (no file overlap) |
| wave-2 | joint acceptance (overview closing section) | no new changes | serial, after all of wave-1 pass |



## IV. Dependency Graph



```mermaid

flowchart LR

    A["pyproject.toml<br/>dependencies + extras"] -->|"hatchling build/install"| B["yate dist-info<br/>METADATA Requires-Dist"]

    B -->|"requires('yate')<br/>plan-a"| C["_section_packages()"]

    C --> D["[packages] 节<br/>core / extras 分组"]

    E["copy_metadata('yate')<br/>plan-b"] -.->|frozen build| B

    F["wave-2 联合验收<br/>exe --diag 含 pyperclip"]

    C --> F

    E --> F

```



## V. Architecture Boundary Annotations



- **No new cross-layer dependency edges**: diagnostics.py belongs to the existing `--diag` flow surface (already imports `yate.editor.Editor`); this change only adds usage of stdlib `re` / `importlib.metadata`, with no upward imports and no new `editor_view` imports (not subject to R11 whitelist registration);

- R2/R6/R12 not involved: no new Protocol, no `TYPE_CHECKING`, no logging calls (the R12 lazy-format guard naturally imposes no violation on the new code);

- Guard: no new `tests/test_architecture.py` cases; the existing 22 cases must all pass green.



## VI. wave-2 Joint Acceptance and Wrap-up (executed by main agent)



1. Full gate (worktree sandbox):

   - `.venv\Scripts\python.exe -m pyright yate/ tests/ tools/` → 0 diagnostics;

   - `.venv\Scripts\python.exe -m pytest tests/ -q` → all green;

   - `python -m pytest tests/test_architecture.py -q` → 22 passed;

   - coverage gate: `python -m pytest tests --cov=yate --cov-branch --cov-report=term-missing --cov-fail-under=75` → ≥75%.

2. Frozen joint smoke test: `powershell -File pack\pack.ps1` → the `[packages]` section of `dist\yate\yate.exe --diag` contains pyperclip and the grouped form.

3. Backfill the design doc with real numbers and deviation records; commit in separate chunks per `git-commit-message.md` (`feat(diag)` / `fix(pack)` / `docs(plan)`), commit only, do not push.



## VII. Execution Log (backfilled at wrap-up)



**wave-1 (2026-10-02, two sub-plans dispatched in parallel to plan-executor members, independently reviewed by the main agent)**



- plan-a: `tests/test_diagnostics.py` 26→27 passed (including T6 added in review round 1), `pyright yate/diagnostics.py tests/test_diagnostics.py` 0 diagnostics, `python -m yate --diag` verified that the `[packages]` section is core: (pyperclip 1.11.0 / textual 8.2.8) + ts: (tree-sitter 0.25.2 / tree-sitter-bash 0.25.1 / tree-sitter-python 0.25.0), with no dev/build/toolchain lines;

- plan-b: the appended sections and datas concatenation of the two specs are byte-identical in structure; `compile()` syntax smoke test exit 0;

- Commits: `feat(diag)` 8d5ba7a, `fix(pack)` 79d41ac; iterations: `fix(diag)` 8ec8e92 (review round 1 major), `fix(pack)` eb8d8af (frozen smoke iteration 2); follow-up assigned: `fix(pack)` pack.ps1 stderr fragility fix + `docs(plan)` backfill of this section.



**wave-2 (executed by main agent)**



- Full gate: `pytest tests/ -q` → 1573 passed / 7 skipped, exit 0; `pyright yate/ tests/ tools/` → 0 errors 0 warnings 0 informations, exit 0; `tests/test_architecture.py` → 22 passed; coverage gate → 90.97% (≥75), exit 0;

- Frozen smoke test (`pack\pack.ps1` → `dist\yate\yate.exe --diag`, exit 0, no `<probe failed>`):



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



  The first smoke test exposed iteration 2: pyperclip displayed "not installed" inside the exe (code was bundled, but dist-info was not; textual was coincidentally correct due to a contrib hook) → plan-b added a core-dependency dist-info loop (eb8d8af), and retest passed (the table above is the retest result); during this, one smoke test misread stale artifacts (executed before rebuild completed) and was rerun and corrected;

- Final-state confirmation: `tests/test_diagnostics.py + tests/test_architecture.py` 49 passed, `pyright yate/ tests/ tools/` 0 diagnostics (all exit 0);

- Build byproduct: pack.ps1 refreshed `yate/resources/changelog.*.md` (including entries for this commit); whether to commit it with the release is a release decision — per the script's guidance it is kept as an uncommitted change and recorded here.



**Review (code-review-expert, round 1) conclusions and handling**



- major: empty core group `KeyError` (`ordered` unconditionally includes core, but `groups` may lack that key; the review probe reproduced it) → fixed (drop empty groups before rendering, 8ec8e92) and synced the plan-a §3.2 snippet, added T6 guard case;

- minor (`_group_slices` detail rows before the first label row "silently fall into the empty group"): verified as **non-issue** — in that scenario `slices[""]` is never seeded, so it actually raises `KeyError` (fail-loud, tests would error); the suggested `assert "" not in slices` is not adopted (dead code);

- nit (`_REQ_EXTRA_RE` compound marker takes the first group): hatchling outputs one line per extra, so the current metadata cannot reach this; accept the status quo;

- nit (deviation not backfilled): already recorded in this section.



**Deviation Records**



1. The plan-a template `_kv()` (2-space indented detail rows) contradicts design T3 'detail rows indented 4 spaces'; the implementation uses a 4-space f-string, consistent with the '2-space label + 4-space entry' convention of the paths/yaterc/extensions sections in this file, and `_KV_LINE_RE`'s docstring explicitly marks that form as legal;

2. Tests access module-private members via `_private()` getattr (writing `diagnostics._...` directly triggers pyright strict `reportPrivateUsage`); test_fonts.py / test_completion_popup.py follow the same existing convention, with zero ignore comments;

3. Under Windows PowerShell 5.1 + `$ErrorActionPreference = "Stop"`, when PyInstaller is missing, the stderr from `import PyInstaller` triggers a NativeCommandError premature exit (a pre-existing script fragility, unrelated to this issue); initially worked around by first running `pip install -e ".[build,ts]"` and then rerunning. **Follow-up user-assigned fix**: the script no longer redirects native-command stderr (under 5.1, redirected stderr is a terminating error, fixed in 7.2); PyInstaller detection switched to `importlib.util.find_spec` (zero output); the other two `2>&1` were also removed, uniformly judged by `$LASTEXITCODE`; verified from a PyInstaller-missing state → auto-installs dependencies → build completes exit 0 (`fix(pack)` commit, see wave-2 commit list).



- [x] wave-1 plan-a measured results
- [x] wave-1 plan-b measured results
- [x] wave-2 gate numbers and frozen smoke test
- [x] deviation records
