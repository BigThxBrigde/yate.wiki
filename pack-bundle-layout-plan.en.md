# pack-bundle-layout-plan (issue IKJPVB: slimmer build artifacts + single-directory flat layout)

> Task keyword: new issue IKJPVB "ENH - Packaging ISSUE and optimization"

> Branch / worktree: `enh/pack-bundle-layout` / `../yate-pack-bundle-layout`

> Status: in progress (this document is the single source of truth, updated live)

## I. Goals and Non-Goals

### Goals (two items from the original issue)

1. **Pillow must no longer be bundled**: in the single-directory build, `PIL/` accounts for 13.1 MiB / 60.6 MiB (21.6%),

   yet it is never used by yate at runtime—it must be detected and removed from the packaging dependencies.

2. **No more `_internal` in the single-directory build**: the entry program `yate.exe` sits at the same level as the rest of the runtime files.

3. **The single-file build must also perform dependency detection and removal** (third paragraph of the issue).

### Non-Goals

- Do not modify `yate/` product source code, and do not change runtime behavior (pure build-time change).

- Do not chase down `libcrypto-3.dll` / `libssl-3.dll` (5.9 MiB)—they are pulled in by the stdlib

  `_ssl` / `_hashlib`, and the risk of removing them outweighs the benefit (see §V Risk R3).

- Do not modify CHANGELOG (it is generated from commit history via `python -m tools.changelog generate`,

  and manual edits would be flagged as stale by `tools.changelog check`).

## II. Fact-Finding (file:line / measured)

| # | Fact | Evidence |
|---|---|---|
| F1 | Both specs have an empty `Analysis(excludes=[])` | `pack/yate.spec:55`、`pack/yate-onefile.spec:64` |
| F2 | Single-directory artifact layout is `dist/yate/{yate.exe, _internal/…}` | Measured `Get-ChildItem dist/yate` (baseline build) |
| F3 | `_internal` is produced by the default `contents_directory` value in PyInstaller ≥6; passing `"."` reverts to the legacy flat layout, and `COLLECT` inherits this value from `EXE` | `.venv/Lib/site-packages/PyInstaller/building/api.py:448` (default `"_internal"`), `:501-508` (`""`/`.` → `None`), `:1114` (`COLLECT` inherits), `:1186` (`dest_path` join) |
| F4 | `PIL` is pulled into the graph by the `try: from PIL import …` in `pygments.formatters.img` | `build/yate/xref-yate.html` (probe trace: PIL.Image ← … ← `pygments.formatters.img` ← `pygments` ← `rich.*`/`textual.*`); `warn-yate.txt:19,41-43` |
| F5 | yate never imports PIL: the only reference in the entire repo is in the icon-generation script, and it is a dynamic import | `tools/pack/icon.py:26,60` (`importlib.import_module`); `pyproject.toml:95` (`build` extra comment explicitly says "not needed when building the executable") |
| F6 | Runtime safety of excluding PIL: `pygments.formatters.img` is wrapped in `try/except ImportError` | `.venv/Lib/site-packages/pygments/formatters/img.py:21-25` |
| F7 | Baseline size (this worktree, including 24 grammar packages): `_internal` totals **60.6 MiB / 334 files**, of which `PIL/` is **13.1 MiB / 7 files** | Baseline build measured (`python -m PyInstaller --noconfirm --clean --distpath dist --workpath build pack/yate.spec`, exit code 0, `dist\yate\yate.exe --version` → `yate 0.2.9`) |
| F8 | `pyinstaller>=6.0` is already the lower bound of the `build` extra, covering the capability in F3 | `pyproject.toml:95` |
| F9 | `pack/` is outside pyright's include scope (`include = ["yate","tools","tests"]`), so build-time scripts are not subject to the pyright strict gate | `pyproject.toml:100-107` |

## III. Alternative Options and Rejection Reasons

### 3.1 Implementation of "removing dependencies"

| Option | Conclusion | Reason |
|---|---|---|
| **A. Shared constant `EXCLUDES` + both specs pass it explicitly to `Analysis(excludes=…)`** | **Adopted** | Consistent with the existing `pack/_common.py` design of "collecting shared steps in one place" (F9: `pack/` is not part of pyright, small change surface); the list and rationale are centralized in one place, and both builds take effect from the same source, avoiding the historical mismatch of "only fixing one spec" (which is exactly why `pack/_common.py` exists) |
| B. Each spec writes its own `excludes=[...]` | Rejected | The two lists will inevitably diverge; violates `_common.py`'s shared design |
| C. Write a PyInstaller hook (`hookspath`) for deep pruning | Rejected | Requires an extra hook file + `hiddenimports` linkage; the only gain is saving a few tens of KB from `pygments.formatters.img` itself; the complexity is not worth it |
| D. Drop the pygments dependency (`--exclude-module pygments`) | Rejected | pygments is a real dependency of `rich`/`textual` (traceback highlighting, etc.); mistakenly removing it would break runtime; the issue only names PIL |
| E. Run an "unused-module detection" pass per build to auto-generate excludes | Rejected | No reliable static criterion (PyInstaller can only report *missing*, it cannot prove *unused*); would make the build a non-deterministic process. The available evidence is the xref/warn output, which is fixed into a list after fact-finding (i.e., approach A) |

### 3.2 Implementation of "removing `_internal`"

| Option | Conclusion | Reason |
|---|---|---|
| **A. `EXE(contents_directory=".")`** | **Adopted** | Official PyInstaller switch (F3), `COLLECT` inherits automatically; the bootloader and `sys._MEIPASS` logic switch back to the legacy flat layout, with no custom post-processing needed |
| B. After build, move `_internal/*` into `dist/yate/` then delete the empty dir | Rejected | Requires writing filesystem post-processing logic in the spec, which is fragile across platforms (win/linux); moreover, PyInstaller's incremental checks and artifact validation would conflict with it |
| C. Fall back to onefile | Rejected | onefile unpacks on every launch, starts slowly, and is more easily blocked by antivirus (`pack/yate-onefile.spec:19-21` already records this trade-off); it is not the right answer for "flatter" |

## IV. Step-by-Step Implementation Plan

Unified acceptance commands (run at the worktree root, in PowerShell, under the `.venv\Scripts\python.exe` interpreter):

```powershell

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

.venv\Scripts\python.exe -m pytest tests/ -q

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q

```

| Step | Input | Files changed | Output | Acceptance command |
|---|---|---|---|---|
| S1 | F1, F5, F6 | `pack/_common.py` | `EXCLUDES` constant + `SpecInputs.excludes` field | `.venv\Scripts\python.exe -m pytest tests/test_pack_spec.py -q` |
| S2 | F2, F3, F8 | `pack/yate.spec` | `Analysis(excludes=inputs.excludes)`; `EXE(contents_directory=".")` | Ibid. + real build (see S6) |
| S3 | Third paragraph of issue | `pack/yate-onefile.spec` | `Analysis(excludes=inputs.excludes)` | Ibid. + real build (see S6) |
| S4 | Contracts of S1-S3 | `tests/test_pack_spec.py` (new) | Static guard: `_common.EXCLUDES` contains `PIL`; both specs' `Analysis` pass excludes with a non-empty literal; the single-directory spec's `EXE` passes `contents_directory="."` | `.venv\Scripts\python.exe -m pytest tests/test_pack_spec.py -q` |
| S5 | Issue semantics | `README.md`, `README.zh.md` | Add "flat layout" and "exclude Pillow/numpy" notes to the build section (bilingual sync) | Manual bilingual equivalence check |
| S6 | All | None (verification only) | One real build each for single-directory and single-file, recording size/file-count/layout before and after + `--version` smoke test | See §VI measured records |

S4 note: the guard test **does not import PyInstaller** (the `build` extra is not in CI's dev dependencies),

so it loads `pack/_common.py` directly via `importlib` (its top level does not import PyInstaller)

- `ast` statically parses the two specs, avoiding new dependencies in CI.

## V. Risk List and Rollback

| # | Risk | Mitigation | Rollback |
|---|---|---|---|
| R1 | Runtime `ImportError` after excluding PIL | F6 proves `pygments.formatters.img` catches `ImportError`; F5 proves yate itself has zero references; S6 verifies with the real exe `--version` + startup smoke test | Revert the one line of `EXCLUDES` in S1 |
| R2 | **Already proven and fixed (see §7.8)**: Windows is spared due to the `.exe` suffix, but on POSIX the exe is `dist/yate/yate`, which collides with the built-in `yate/` package data directory, and `COLLECT.assemble`'s `os.makedirs` raises `SystemExit` (PyInstaller `api.py:1189-1194`) | Implemented as the platform-conditional `contents_directory="." if sys.platform == "win32" else "_internal"` (`api.py:529-532` proves `.exe` is only appended when `is_win or is_cygwin`); `tests/test_pack_spec.py` pins this ternary shape | Reverting to `contents_directory="."` returns to the defective state (the guard would go red) |
| R3 | The tempting `libcrypto/libssl` (5.9 MiB) are not cut | Explicitly listed as non-goals; they come from the stdlib ssl stack, and removing them would affect `hashlib`/LSP-related paths | — |
| R4 | Older PyInstaller (<6.0) does not recognize `contents_directory` | The `build` extra already pins `pyinstaller>=6.0` (F8); this parameter was introduced in 6.0 | — |

Overall rollback: `git revert` each of the S1-S5 commits (each step committed separately for targeted rollback).

## VI. Flowcharts

```mermaid

flowchart TD

    subgraph Collect["pack/_common.py collect()"]

        A1["hiddenimports: collect_submodules('yate') + tree-sitter包"]

        A2["datas: resources/docs/queries/extensions Tree"]

        A3["dist-info: copy_metadata('yate' + core 依赖)"]

        A4["EXCLUDES: PIL, numpy<br/>(issue IKJPVB 第1/3条)"]

    end



    subgraph Specs["两个 spec"]

        B1["pack/yate.spec<br/>Analysis(excludes=inputs.excludes)<br/>EXE(contents_directory='.')"]

        B2["pack/yate-onefile.spec<br/>Analysis(excludes=inputs.excludes)"]

    end



    A1 --> B1

    A2 --> B1

    A3 --> B1

    A4 --> B1

    A1 --> B2

    A2 --> B2

    A3 --> B2

    A4 --> B2



    B1 --> C1["dist/yate/yate.exe + 同级运行时文件<br/>无 _internal"]

    B2 --> C2["dist/yate.exe 单文件"]



    style A4 fill:#fff3e0,color:#e65100

    style C1 fill:#c8e6c9,color:#1a5e20

```

```mermaid

sequenceDiagram

    participant U as 用户

    participant PS as pack/pack.ps1

    participant PY as PyInstaller

    participant C as pack/_common.py

    U->>PS: .\pack\pack.bat

    PS->>PY: -m PyInstaller pack/yate.spec

    PY->>C: import _common; collect(SPECPATH)

    C-->>PY: SpecInputs(excludes=[PIL, numpy], ...)

    PY->>PY: Analysis(excludes=...) → 无 PIL 依赖图

    PY->>PY: EXE(contents_directory=".") → 扁平 COLLECT

    PY-->>PS: dist/yate/yate.exe

    PS->>PS: Test-Path 产物 + 可选 --version 冒烟

```

## VII. Execution Log (backfilled)

### 7.1 Baseline (before changes, measured in the worktree)

`python -m PyInstaller --noconfirm --clean --distpath dist --workpath build pack/yate.spec` (exit code 0, ~32 s elapsed):

| Metric | Baseline value |
|---|---|
| Single-directory whole-package size | **68.4 MiB** |
| File count | 341 (`_internal` 334 + `yate.exe` 1 + 6 others) |
| Layout | `dist/yate/{yate.exe, _internal/…}` |
| `PIL/` | **13.1 MiB / 7 files** |
| `_elementtree.pyd` | 132 KiB (pulled in from the PIL side) |
| Smoke test | `dist\yate\yate.exe --version` → `yate 0.2.9 …`, exit code 0 |

### 7.2 S1-S3 + S6 measured (commit `527a65c`)

Single-directory (`--distpath dist_new`, exit code 0, ~26 s elapsed):

| Metric | Baseline | After change | Delta |
|---|---|---|---|
| Whole-package size | 68.4 MiB | **54.8 MiB** | **-13.5 MiB (-19.8%)** |
| File count | 341 | **327** | -14 |
| Top-level structure | `yate.exe` + `_internal/` | `yate.exe` + 54 sibling dirs + 65 sibling files | **`_internal` gone** |
| `PIL/` | Present | **Absent** (`Test-Path dist_new\yate\PIL` → `False`) | Removed |
| `_elementtree.pyd` | Present | Absent | Gone along with PIL |
| Smoke test | Passed | `dist_new\yate\yate.exe --version` → `yate 0.2.9 …`, exit code 0 | Passed |

Single-file (third paragraph of the issue):

| Metric | Baseline (temporarily set excludes to `[]` for the build) | After change | Delta |
|---|---|---|---|
| `dist*/yate.exe` | 26.6 MiB | **19.5 MiB** | **-7.1 MiB (-26.7%)** |
| Smoke test | — | `--version` → `yate 0.2.9 …`, exit code 0 | Passed |

> **Acceptance environment: `win32`.** All numbers in the table above cover only the Windows build. The flat-layout defect on the POSIX side was not discovered and fixed until the second-round review in §7.8—Windows happens to be the only platform that does not expose this defect (see §V R2), so "build succeeded on Windows" does not constitute a cross-platform conclusion.

Baseline build method note: the single-file baseline was built by **temporarily** changing `pack/yate-onefile.spec`'s `excludes` back to `[]`,

and reverting immediately after one build (not committed), to ensure the same environment and version as the post-change build for direct comparison.

### 7.3 Step Status

- S1 `pack/_common.py`: `EXCLUDES = ("PIL", "numpy")` + `SpecInputs.excludes` → Done (commit `527a65c`)

- S2 `pack/yate.spec`: `excludes=inputs.excludes` + `EXE(contents_directory=".")` → Done (commit `527a65c`)

- S3 `pack/yate-onefile.spec`: `excludes=inputs.excludes` → Done (commit `527a65c`)

- S4 `tests/test_pack_spec.py`: 10 static guards → Done (commit `9730874`)

- S5 `README.md` / `README.zh.md` bilingual notes + corrected the stale "about 16 MB" → Done (commits `d7f6a22`, `d25b111`)

- S6 real build and smoke test: Done (numbers in §7.2, final code re-test in §7.5)

### 7.4 Sub-agent execution (recorded faithfully)

| Member | Files under name | On-disk result | Main-agent review |
|---|---|---|---|
| `pack-spec-tests` | `tests/test_pack_spec.py` | Has output (214 lines) | `pytest tests/test_pack_spec.py -q` → 10 passed; `pyright` → 0 errors. The main agent also fixed one pyright `reportUnknownArgumentType` (`len()` receives `tuple[Unknown, ...]`) and the size figure in the docstring (60.6 → 68.4 MiB) |
| `pack-readme-docs` | `README.md`, `README.zh.md` | Has output (3 paragraphs each, bilingual) | `diff` review passed; the two pending decisions it reported (stale "about 16 MB", Chinese translation) were completed and acknowledged by the main agent |
| `pack-review` | Read-only review | **Has output (arrived late)**: no response to two liveness probes in the first round, so the main agent declared it dead per §V.3 and reviewed on its own (§7.6); the member later sent a complete report after team reclamation, reporting 1 blocker + 3 major + 4 minor | The main agent independently reviewed each item (§7.8), **the blocker is real and has been fixed**; the report itself is a valid output, and the initial "zero output" judgment was corrected per §V.4 rule |

### 7.5 Final code re-test (committed state)

Rebuilt `pack/yate.spec` from the final commit (exit code 0): `dist\yate\yate.exe` exists,

`dist\yate\_internal` **does not exist**, 327 files / 54.8 MiB, `--version` exit code 0

(consistent with §7.2). Build artifacts and temporary probe scripts have been cleaned; only the uncommitted backfill of the plan document remains in the workspace.

### 7.6 Review conclusions (main-agent self-review, round 1)

Line-by-line check of the full `master...HEAD` diff:

| Severity | Count | Description |
|---|---|---|
| blocker | 0 | — |
| major | 0 | — |
| minor | 2 (fixed) | ① The comment in `pack/_common.py` saying "PIL occupies part of the 60.6 MiB" does not clarify that 60.6 MiB is only the `_internal` directory while the whole package is 68.4 MiB, which is misleading; ② The line-wrapping in `pack/yate.spec`'s docstring was broken by a newly inserted paragraph |

Runtime-safety re-check of excluded items: the PIL import in `pygments/formatters.img` is inside `try/except ImportError`

(`img.py:21-25`), and yate has zero static PIL references across the repo (the only reference, `tools/pack/icon.py`, is a dynamic

import and is not inside the frozen entry), and the final artifact's `--version` smoke test passed → exclusion is safe.

### 7.7 Full gate (run by the main agent personally, all exit codes 0)

| Gate | Result |
|---|---|
| `python -m pyright yate/ tests/ tools/` | **0 errors, 0 warnings, 0 informations** |
| `python -m pytest tests/ -q` | **1918 passed, 8 skipped** (4:11) |
| `python -m pytest tests/test_architecture.py -q` | **22 passed** |
| `python -m pytest tests --cov=yate --cov-branch --cov-fail-under=75` | **91.26%** (13126 statements / 928 missing / 4368 branches / 427 missing), threshold 75% met |
| `python -m pytest tests/test_pack_spec.py -q` | 10 passed |

> Note: `pack/` is outside the pyright `include` scope in `pyproject.toml` (F9); its correctness is jointly covered by the above

> real build + the static guards in `tests/test_pack_spec.py`.

### 7.8 Second-round review (`pack-review` report + main-agent review, round 2)

The reviewing member later sent a complete report after reclamation: **1 blocker / 3 major / 4 minor**. The main agent independently reviewed each item:

| # | Severity | Conclusion | Disposition |
|---|---|---|---|
| 1 | blocker | **Real**: `contents_directory="."` makes the single-directory build fail on POSIX | Adopt approach A, see below |
| 2 | major | Real: the optimistic judgment in §V R2 is overturned, and S6 only tested Windows | R2 has been rewritten as an evidence-based conclusion; §7.2 adds a "acceptance environment win32" warning |
| 3 | major | Real: the guard only pinned the literal `"."`, which would go red under approach A | Guard rewritten as a ternary-shape assertion (§7.9) |
| 4 | major | Real: the README quick-ref `~16 MB` contradicts the body text 19.5 MiB | Corrected to `~20 MB` (commit `d25b111`) |
| 5 | minor | The `numpy` entry is currently a no-op (numpy not installed in the build environment) | Added a "defensive" note to the `_common.py` comment |
| 6 | minor | A bare `next()` causes a guard failure to degrade into `StopIteration` | Changed to an annotated assert (`_functions` / `_returned_call`) |
| 7 | minor | Only checks the attribute name, not the host | **No change**: renaming the keyword would first be caught by the `collect()` guard, and "not hard-coding the intermediate variable name" aligns with the direction of this round's fix |
| 8 | minor | `60.6 MiB` (`_internal` basis) and `68.4 MiB` (whole package) coexist and are easy to misread | The `_common.py` comment notes the basis |

**Independent re-check evidence for the blocker** (main agent read the PyInstaller 6.22.3 source directly, not quoting the report):

- `building/api.py:529-532`: the `.exe` suffix is appended inside the `if is_win or is_cygwin:` branch

  → On POSIX the exe base name is `yate`, landing at `dist/yate/yate`;

- `building/api.py:1183-1194`: `EXECUTABLE` goes through `join(self.name, dest_name)`,

  others go through `join(self.name, contents_directory or "", dest_name)`, then

  `os.makedirs(dest_dir, exist_ok=True)`, and after catching `FileExistsError`

  `raise SystemExit("... there already exists a file at that path!")`

  → The data item `yate/resources` requires `dist/yate/yate/` to be a directory, and a name collision with the exe aborts;

- The very reason Windows is spared is that the artifact contains both `yate` (directory) and `yate.exe` (file) coexisting.

**Fix (approach A, chosen jointly by review and main agent)**: `contents_directory="." if sys.platform == "win32" else "_internal"`.

`sys` was already imported at `pack/yate.spec:35`, so there is zero new dependency; the POSIX branch falls on the PyInstaller default value,

allowing single-point rollback. The rejected B (changing the exe base name) would affect `artifact="dist/yate/yate"` in `pack/pack.sh:107`,

and the artifact promise in `README.md:290` / `README.zh.md:307`; C (changing the data prefix) would break the semantics of `yate.paths.package_root()`.

### 7.9 Platform-conditional implementation and guard rewrite

Four coordinated edits (`pack/yate.spec` three places + `tests/test_pack_spec.py` one place), executed under the protocol of "two file edits

completed consecutively without running any commands in between", then the gate is run uniformly:

1. `pack/yate.spec:81` → `contents_directory="." if sys.platform == "win32" else "_internal"`;

2. `pack/yate.spec` inline comment → add platform qualification and the name-collision reason;

3. `pack/yate.spec` module docstring → change from "unconditional flat layout" to "Windows flat + POSIX retains `_internal`";

4. `tests/test_pack_spec.py` → guard rewritten into four assertions: the keyword must exist explicitly / it must be

   an `ast.IfExp` / `ast.unparse(test) == "sys.platform == 'win32'"` / `body == "'.'"` and

   `orelse == "'_internal'"`; the docstring honestly notes the limitation—**it only proves the shape, not the branch semantics**,

   the real POSIX behavior needs a Linux build, which CI is not capable of.

Negative drill (main agent used the real guard function + in-memory synthesized AST, 5 cases):

| Input form | Result |
|---|---|
| `contents_directory="." if sys.platform == "win32" else "_internal"` | ACCEPTED |
| `contents_directory="."` (pre-fix form) | REJECTED: `must be a sys.platform conditional, got Constant` |
| `contents_directory="_internal"` | REJECTED: same as above |
| Two branches swapped | REJECTED |
| `contents_directory` removed | REJECTED: `the one-folder build lost its layout choice` |

Approach A does not change Windows artifact behavior, so the size/file-count/smoke numbers in §7.2 **need no re-test**;

the `dist/yate/yate` promised in `README.md:290` / `README.zh.md:307` is re-established under A.

---

# Round 2: Unified layout and content-directory rename (issue note_51452120)

> Source of requirement: issue IKJPVB comment note_51452120 (Jermaine007, 2026-10-06 08:19:31,

> read via the Gitee API; the web version requires login to view).

> Original:

>

> > The entry `yate.exe` and `_internal` other files are at the same level

> > Since this cannot be achieved on Linux, to keep Windows and Linux consistent, just rename `_internal`

> > to a better, unified layout.

>

> Status: completed (2026-10-06; this document is the single source of truth, measurements and deviation records in §9.2)

## VIII. Requirement Interpretation and Goals

### 8.1 Interpretation (this determines the implementation shape, align first)

The first round made the Windows single-directory artifact **flat** (`contents_directory="."`), while POSIX could only keep

PyInstaller's default `_internal/`—the two platforms diverged in layout. The comment explicitly abandons flat layout and instead adopts

**one unified layout for both platforms**, by giving the content directory a decent name:

```

dist/yate/                     <- top-level directory on both platforms (unchanged)

├── yate.exe  /  yate          <- entry (POSIX has no suffix, so exe occupies the top level alone)

└── runtime/                   <- unified-named content directory (formerly _internal/)

    ├── yate/…                 <- yate package data (resources/docs/extensions…)

    ├── base_library.zip、python3xx.dll、*.pyd、tree-sitter binaries…

```

Key points:

1. **Windows also returns to the content-directory structure**—flat layout (`contents_directory="."`) is no longer used on either platform;

2. The directory name must not equal the exe base name `yate`, otherwise `COLLECT` would abort on the name collision (same defect as F3);

3. Changing the content directory name **does not affect runtime**: `yate/paths.py` only reads `sys._MEIPASS`,

   and PyInstaller itself points `_MEIPASS` at that content directory (`api.py:577-578` writes

   the `pyi-contents-directory <name>` TOC option)—already verified.

### 8.2 Goals / Non-Goals

Goals:

- G1 The single-directory build has **identical layout on Windows and POSIX** (same exe location + same content-directory name);

- G2 The content-directory name departs from PyInstaller's default `_internal`, choosing a cross-platform-neutral, decent name that does not conflict

  with the exe base name;

- G3 The layout contract is pinned by a static guard (the guard goes red if the directory name is changed back to `_internal` / `"."` / `yate`);

- G4 The three packaging scripts and README are synced to the new layout bilingually, and the scripts validate the content directory's existence (layout drift

  is reported at the script level rather than waiting for the user to receive it).

Non-goals:

- Do not change `yate/` product source or runtime behavior (`paths.py` is naturally unrelated, see F13);

- Do not change the onefile artifact (no content-directory concept, `test_exe_call_when_onefile_spec_parsed_omits_contents_directory`

  keeps guarding);

- Do not touch the artifact top-level paths in `pack.sh` / `pack.ps1` / `pack.bat` (`dist/yate/…` unchanged, only adding one layer of validation);

- Do not chase down `libcrypto/libssl` (following §I non-goals and §V R3).

## IX. Round 2 Fact-Finding

| # | Fact | Evidence |
|---|---|---|
| F10 | `contents_directory` only allows a **single-level directory name**: `""`/`"."` = flat, `".."` or containing `/`, `\` directly raises `SystemExit`, **any other name is valid** | `.venv/Lib/site-packages/PyInstaller/building/api.py:501-508` |
| F11 | Default value `"_internal"`, `COLLECT` inherits from `EXE` | `api.py:448`, `api.py:1114` |
| F12 | There is only one name-collision condition: content-directory name == exe base name. `EXECUTABLE` always lands at `join(name, dest)`, while others land at `join(name, contents_directory, dest)` | `api.py:1183-1189` |
| F13 | Runtime resource location is decoupled from the directory name: the bootloader receives `pyi-contents-directory <name>` and `sys._MEIPASS` points to it; `yate/paths.py` only reads `sys._MEIPASS` | `api.py:577-578`; `yate/paths.py:38-49` |
| F14 | The only content-directory value point in the whole repo is `pack/yate.spec:92`; there are 4 AST guards (2 in docstring + 2 in assertions); README has 1 bilingual paragraph each promising "no `_internal`" | `search_content` repo-wide (three rounds: `_internal` / `contents_directory` / `dist/yate`, see §9.1 impact list) |
| F15 | The three packaging scripts only validate **the exe itself** (`pack.ps1:133`, `pack.sh:123`), with no layout/content-directory assertion | `pack/pack.ps1:100-135`, `pack/pack.sh:94-126` |
| F16 | In `tests/`, apart from `test_pack_spec.py`, there are no packaging-layout assertions (`test_paths.py` only monkeypatches `_MEIPASS`) | Confirmed by repo-wide search |

### 9.1 Impact list (must-change / review / no-change)

| Category | Location |
|---|---|
| Must change | `pack/yate.spec` (docstring `:8-19`, inline comment `:84-91`, value `:92`); `tests/test_pack_spec.py` (module docstring `:11-15`, guard `:443-468`); `README.md:317-325`; `README.zh.md:329-335` |
| Review wording | `pack/pack.ps1:8,107,153,185`, `pack/pack.sh:6,101,141,174` (paths unchanged, prompts may mention the content directory) |
| No change | `pack/yate-onefile.spec`, `pack/_common.py` (`_MEIPASS` semantics decoupled from the directory name); `CHANGELOG*` and `yate/resources/changelog.*` (historical entries); `.trae/documents/dist-copy-plan.md:61` (stale illustration, logged but not reverted) |
| Added this round | `pack/pack.ps1`, `pack/pack.sh` each add a content-directory existence check (F15) |

## X. Round 2 Option Selection

### 10.1 Layout shape

| Option | Conclusion | Reason |
|---|---|---|
| **A. Unified `runtime/` content directory for both platforms** | **Adopted** | The comment directly requires "keep Windows and Linux consistent, just change the `_internal` name"; F10/F12 prove there are no constraints other than the name collision |
| B. Windows flat / POSIX `runtime/` | Rejected | Exactly the shape the comment rejected (layout keeps diverging); and the first round already proved flat layout is infeasible on POSIX |
| C. Rename only on POSIX, Windows stays flat | Rejected | Same as B, and it would require maintaining two branch semantics |
| D. After build, move the content directory to the top level and rename it | Rejected | Rejected in the first round (file post-processing conflicts with PyInstaller's incremental checks, see §3.2 B) |
| E. Change the exe base name (e.g. `yate-bin`) to gain flat space | Rejected | Would affect `pack.sh:101` / the README artifact promise and user habits; the user has explicitly abandoned flat layout |

### 10.2 Directory naming

| Candidate | Conclusion | Reason |
|---|---|---|
| **`runtime`** | **Adopted** | Consistent with the repo's existing wording (README "runtime files"); cross-platform neutral; valid per F10; ≠ `yate` (no collision per F12); short, no `_` private connotation, more decent than `_internal` |
| `lib` | Rejected | Semantics too narrow (contains `.pyd`/`.zip`/`.dll`), and collides conceptually with Unix system directory names |
| `yate-runtime` | Rejected | The parent directory is already `yate/`, redundant and verbose semantics |
| `_yate` | Rejected | Continues the underscore-private connotation, still visually close to the default `_internal`, failing the "decent" requirement |
| `_internal` (keep default) | Rejected | The name the comment explicitly asked to replace |

### 10.3 Contract placement

`contents_directory` belongs only to the single-directory build (onefile doesn't use it), so the constant lives at

the top level of `pack/yate.spec` rather than `pack/_common.py`—putting it in `_common.py` would add a field that onefile doesn't consume to `SpecInputs`,

directly conflicting with the guard

`test_spec_when_parsed_reads_every_spec_input_field` (both specs must read all fields)

. The naming follows `CONTENTS_DIRNAME`, with `EXE(contents_directory=CONTENTS_DIRNAME)`.

```mermaid

flowchart LR

    A["pack/yate.spec<br/>CONTENTS_DIRNAME = 'runtime'<br/>EXE(contents_directory=CONTENTS_DIRNAME)"] --> B["COLLECT 继承<br/>(api.py:1114)"]

    B --> C["dist/yate/yate.exe (Win)<br/>dist/yate/yate (POSIX)"]

    B --> D["dist/yate/runtime/<br/>yate/ + dll + pyd + zip"]

    D -.->|"bootloader: pyi-contents-directory<br/>(api.py:577-578)"| E["sys._MEIPASS<br/>→ yate/paths.py 无需改动"]

    style A fill:#bbdefb,color:#0d47a1

    style D fill:#c8e6c9,color:#1a5e20

```

## XI. Round 2 Step-by-Step Implementation Plan

Acceptance commands (same as §IV, run at the worktree root, in PowerShell, under `.venv\Scripts\python.exe`):

```powershell

.venv\Scripts\python.exe -m pytest tests/test_pack_spec.py -q

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

.venv\Scripts\python.exe -m pytest tests/ -q

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q

.venv\Scripts\python.exe -m pytest tests --cov=yate --cov-branch --cov-fail-under=75

.venv\Scripts\python.exe -m PyInstaller --noconfirm --clean --distpath dist --workpath build pack/yate.spec

```

| Step | Input | Files changed | Output | Acceptance command |
|---|---|---|---|---|
| S7 | F10-F12, §10 | `pack/yate.spec` | `CONTENTS_DIRNAME = "runtime"` + `EXE(contents_directory=CONTENTS_DIRNAME)`; docstring/inline comments changed to "cross-platform unified layout" and stating the naming rationale and rollback method; remove the `sys.platform` ternary (`sys` still needed for the SPECPATH section) | `pytest tests/test_pack_spec.py -q` |
| S8 | G3 | `tests/test_pack_spec.py` | Replace `test_exe_call_when_onefolder_spec_parsed_scopes_flat_layout_to_windows` with: `test_exe_call_when_onefolder_spec_parsed_uses_the_named_contents_directory` (asserts `contents_directory` is `ast.Name(id="CONTENTS_DIRNAME")`, i.e. no longer platform-conditional) + `test_contents_dirname_when_onefolder_spec_parsed_is_a_cross_platform_runtime_dir` (asserts: a single string-literal assignment / not `""` `"."` `".."` / not `_internal` / ≠ exe base name `yate` / no path separator / `isidentifier()`); sync module docstring; keep the guard that onefile has no such switch | Ibid. + negative drill (5 forms) |
| S9 | G4, F15 | `pack/pack.ps1`, `pack/pack.sh`, `README.md`, `README.zh.md` | Both scripts add a content-directory existence check in the one-folder branch (`dist\yate\runtime` / `dist/yate/runtime`, error and exit if missing); the README bilingual parts rewrite "Windows flat / POSIX `_internal`" into a unified layout and explain why | `python -m py_compile pack/yate.spec` exit 0; manual bilingual equivalence check |
| S10 | All | None (verification only) | Real Windows build: exe exists, `dist/yate/runtime/yate/resources/app.tcss` exists, `dist/yate/_internal` does not exist, size/file count, `--version` (or `--diag` if needed) smoke test | Exit code 0 (numbers backfilled in §9.2) |
| S11 | All | Gate | pyright + full pytest + architecture tests + coverage → 0 diagnostics | See above |

**Sub-agent division**: S8 (`tests/test_pack_spec.py`) and the README bilingual part of S9

(`README.md` / `README.zh.md`) do not overlap in files, so they are dispatched in parallel per `subagent-workflow.md`;

`pack/*.spec` and `pack/pack.*` are core build-time contracts and are changed directly by the main agent (members must not change `yate/`,

and the correctness of these places is backed by real builds).

## XII. Round 2 Risks and Rollback

| # | Risk | Mitigation | Rollback |
|---|---|---|---|
| RK1 | **No native POSIX verification** (local machine is win32, and CI does not build POSIX packages) | F10/F12/F13 are already proven from the PyInstaller source: single-level name is valid, no constraints other than collision, and `≠ yate` means no collision; the guard pins the shape and value; a manual real Linux build is logged as a leftover item | — |
| RK2 | Windows layout change (flat → one extra `runtime/` layer), opposite to the first round's issue "flat" request | Based on the comment's explicit trade-off; the README bilingual parts state the reason; reverting only requires setting `CONTENTS_DIRNAME` to `"."` (Windows-only, POSIX would fail on collision) | Revert the one constant line in S7 |
| RK3 | The old layout (flat) already distributed to users cannot be upgraded in place | Expected: layout is a packaging-artifact contract, not a runtime compatibility surface; the README states "copy the whole directory together" | — |
| RK4 | bootloader does not recognize `pyi-contents-directory` | exe and bootloader are produced in the same batch; the `build` extra already pins `pyinstaller>=6.0` (F8), and this option was introduced in 6.0 | — |
| RK5 | The newly added check in the scripts may false-positive on old artifact directories (reusing `dist/` without clean) | The scripts build with `--clean`, and the check follows the build immediately; a false positive would only surface layout drift earlier | — |

### 9.2 Round 2 Execution Log

#### Step Status

| Step | Content | Status | Commit |
|---|---|---|---|
| S7 | `pack/yate.spec`: `CONTENTS_DIRNAME = "runtime"` + `EXE(contents_directory=CONTENTS_DIRNAME)`, docstring and inline comments changed to cross-platform unified layout | Done | `0e30a38` |
| S8 | `tests/test_pack_spec.py`: removed the platform-ternary guard, replaced with two cases "references the constant" + "constant value is valid" (14 passed) | Done | `3914673` |
| S9a | `pack/pack.ps1` / `pack/pack.sh`: read `CONTENTS_DIRNAME` from the spec, fail if the single-directory build lacks the content directory | Done | `106e47c` |
| S9b | `README.md` / `README.zh.md`: bilingual rewrite to the unified layout, explaining why not flat | Done | `dcf1f72` |
| S10 | Windows real build re-test | Done (numbers below) | — |
| S11 | Full gate | Done (numbers below) | — |

#### Real Build Measurements (committed state, win32)

`python -m PyInstaller --noconfirm --clean --distpath dist --workpath build pack/yate.spec`

→ `Build complete!`, exit code 0:

| Metric | Round 1 (Windows flat) | Round 2 (unified `runtime/`) |
|---|---|---|
| Top-level structure | `yate.exe` + 54 dirs + 65 files (flat) | **`yate.exe` + `runtime/` (only two items)** |
| `dist/yate/runtime` | — | **Exists** (`Test-Path` → `True`) |
| `dist/yate/_internal` | Absent | **Absent** (`Test-Path` → `False`) |
| File count | 327 | **327** |
| Whole-package size | 54.8 MiB | **54.8 MiB** |
| `dist/yate/runtime/PIL` | Absent | **Absent** |
| `runtime/yate/resources/app.tcss` | — | **Exists** (resource location chain intact) |
| `--version` smoke test | Exit code 0 | Exit code 0 (`yate 0.2.9 …`) |
| `--diag` smoke test | Not run | Exit code 0, `prefix = …\dist\yate\runtime` (**proves `sys._MEIPASS` points to the content directory**, F13 holds) |

Unchanged size and file count are as expected: `contents_directory` only determines the on-disk location, not the collected content.

#### Guard Negative Drill (run by the main agent personally, 7 cases, all REJECTED)

Drilled using the real guard + temporarily modifying `pack/yate.spec` (the drill script was placed outside the repo; after finishing

`spec restored: True`, byte-level restore; `git diff --stat pack/yate.spec` is empty):

| Input form | Result |
|---|---|
| `contents_directory="."` (flat literal) | REJECTED (reference guard) |
| `contents_directory="." if sys.platform == "win32" else "_internal"` (old ternary) | REJECTED (reference guard) |
| `CONTENTS_DIRNAME = "_internal"` | REJECTED (value guard) |
| `CONTENTS_DIRNAME = "yate"` (collides with exe base name) | REJECTED (value guard) |
| `CONTENTS_DIRNAME = ""` | REJECTED (value guard) |
| `CONTENTS_DIRNAME = "lib/x"` (multi-level path) | REJECTED (value guard) |
| `contents_directory` keyword removed | REJECTED (reference guard) |

#### Full Gate (run by the main agent personally, all exit codes 0)

| Gate | Result |
|---|---|
| `python -m pyright` (include contains `pack`) | **0 errors, 0 warnings, 0 informations** |
| `python -m pytest tests/ -p no:cacheprovider` | **1922 passed, 8 skipped** (4:11) |
| `python -m pytest tests/test_architecture.py tests/test_pack_spec.py -p no:cacheprovider` | **36 passed** (22 architecture + 14 packaging guards) |
| `python -m pytest tests --cov=yate --cov-branch --cov-fail-under=75` | **91.26%** (13126 statements / 928 missing / 4368 branches / 427 missing), threshold 75% met |
| `python -m py_compile pack/yate.spec` | Exit code 0 |

#### Sub-agent Execution (recorded faithfully)

| Member | Files under name | On-disk result | Main-agent independent review |
|---|---|---|---|
| `pack-spec-guards` | `tests/test_pack_spec.py` | Has output (-34/+241) | Re-ran `pytest tests/test_pack_spec.py` → **14 passed**; `pyright tests/test_pack_spec.py` → **0 errors**; 7 negative drills (run by the main agent personally) all REJECTED. The main agent also made one readability fix: added explicit parentheses to the mixed `and`/`or` comprehension condition (the original was semantically correct but its precedence was easy to misread) |
| `pack-readme` | `README.md`, `README.zh.md` | Has output (one layout rewrite paragraph each bilingually + quick-ref line sync) | Sentence-by-sentence diff review: both languages are semantically consistent, no residual present-tense phrasing of "Windows flat / `_internal`", no size numbers introduced, no claim that the Linux build was verified; the member did not exceed scope by changing other files |

Neither member modified the `yate/` product source (clearly excluded by the division of labor).

#### Leftovers and Manual Actions (recorded faithfully)

| # | Item | Reason |
|---|---|---|
| L1 | **The real POSIX build has still not been executed**: need to run `pack/pack.sh` once on Linux to confirm the `dist/yate/{yate, runtime/}` layout and startup | Local machine is win32, CI does not build POSIX packages; there is already source-level evidence F10/F12/F13 + static guards, but source reasoning is not a real build (RK1) |
| L2 | The new check in `pack/pack.sh` **has not been shell-syntax tested**: the local machine has no bash (`Get-Command bash` returns nothing), and the `sed` extraction pattern was manually verified | Environment limitation; suggest verifying it alongside the Linux build in L1 |
| L3 | Reply to issue IKJPVB with this round's trade-off: abandon flat layout, unify to `runtime/`, and explain the POSIX collision root cause | Manual action (on the issue side) |
| L4 | The `_internal/` layout illustration in `.trae/documents/dist-copy-plan.md:61` is stale | Historical plan document, not reverted per the "append-only, do-not-rewrite" principle (§9.1) |
| L5 | **AI teammate review suggestion on PR 58** (<https://gitee.com/jermaine/yate/pulls/58#note_51452441_conversation_191423547>, 2026-10-06 09:31): conclusion "no blockers, 1 improvement suggestion, can merge after optimization", suggesting to add a comment at the `CONTENTS_DIRNAME` definition declaring that this single-line declaration form is depended on by the regexes in `pack.ps1` / `pack.sh` | Same root cause as review record R-21 in §9.2; per the user's instruction this round **only logs it, does not implement it**. Adding one line of comment when `pack/yate.spec` is touched next time will close the loop (already logged in review record §9.6) |

#### Deviations from the Plan

- **S9 implementation detail calibration**: the plan said "both scripts add a content-directory existence check", but the implementation instead **reads `CONTENTS_DIRNAME` via regex from the spec**

  rather than hard-coding `runtime` in the scripts—avoiding the drift of "spec renamed, scripts still check the old name"

  (isomorphic to the single source of truth in `_common.EXCLUDES`). The scope is unchanged, only the implementation is stricter.

- **S8 number of drill cases**: the plan said 5 cases, but actually 7 were drilled (adding "multi-level path" and "remove the keyword" two more).
