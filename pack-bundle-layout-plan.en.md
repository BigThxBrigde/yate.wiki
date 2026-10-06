# pack-bundle-layout-plan (issue IKJPVB: slimmer bundle + single-directory flat layout)


> Task keyword: new issue IKJPVB "ENH - packaging ISSUE and optimization"

> Branch / worktree: `enh/pack-bundle-layout` / `../yate-pack-bundle-layout`

> Status: in progress (this document is the single source of truth, updated in real time)


## I. Goals and Non-Goals


### Goals (two points from the original issue)


1. **Pillow must no longer be packaged**: in the single-directory build `PIL/` takes 13.1 MiB / 60.6 MiB (21.6%),

   yet it is never used by yate at runtime — it must be detected and removed from packaging dependencies.

2. **The single-directory build must no longer contain `_internal`**: the entry program `yate.exe` lives at the same level as the rest of the runtime files.

3. **The single-file build must also perform dependency detection and removal** (issue, third paragraph).


### Non-Goals


- Do not modify `yate/` product source code, do not change runtime behavior (pure build-time change).

- Do not chase removal of `libcrypto-3.dll` / `libssl-3.dll` (5.9 MiB) — they are pulled in by stdlib

  `_ssl` / `_hashlib`; the risk of deleting them outweighs the benefit (see §V risk R3).

- Do not modify CHANGELOG (generated from commit history by `python -m tools.changelog generate`;

  manual edits would be flagged as stale by `tools.changelog check`).


## II. Fact-Finding (`file:line` / measured)


| # | Fact | Evidence |
|---|---|---|
| F1 | Both specs' `Analysis(excludes=[])` are empty | `pack/yate.spec:55`, `pack/yate-onefile.spec:64` |
| F2 | Single-directory product layout is `dist/yate/{yate.exe, _internal/…}` | measured `Get-ChildItem dist/yate` (baseline build) |
| F3 | `_internal` is produced by PyInstaller ≥6's `contents_directory` default; passing `"."` reverts to the old-style flat layout, and `COLLECT` inherits this value from `EXE` | `.venv/Lib/site-packages/PyInstaller/building/api.py:448` (default `"_internal"`), `:501-508` (`""`/`"."` → `None`), `:1114` (`COLLECT` inherits), `:1186` (`dest_path` join) |
| F4 | `PIL` is dragged in by `pygments.formatters.img`'s `try: from PIL import …` | `build/yate/xref-yate.html` (probe trace: PIL.Image ← … ← `pygments.formatters.img` ← `pygments` ← `rich.*`/`textual.*`); `warn-yate.txt:19,41-43` |
| F5 | yate never imports PIL: the only repo-wide reference is in the icon-generation script, and it is a dynamic import | `tools/pack/icon.py:26,60` (`importlib.import_module`); `pyproject.toml:95` (the `build` extra comment explicitly says "it is not needed when building the executable") |
| F6 | PIL exclusion is runtime-safe: `pygments.formatters.img` wraps it in `try/except ImportError` | `.venv/Lib/site-packages/pygments/formatters/img.py:21-25` |
| F7 | Baseline size (this worktree, including 24 grammar packages): `_internal` totals **60.6 MiB / 334 files**, of which `PIL/` is **13.1 MiB / 7 files** | baseline build measured (`python -m PyInstaller --noconfirm --clean --distpath dist --workpath build pack/yate.spec`, exit code 0, `dist\yate\yate.exe --version` → `yate 0.2.9`) |
| F8 | `pyinstaller>=6.0` is already the lower bound of the `build` extra, covering F3 | `pyproject.toml:95` |
| F9 | `pack/` is outside pyright's include scope (`include = ["yate","tools","tests"]`), so build-time scripts are not subject to the pyright strict gate | `pyproject.toml:100-107` |


## III. Alternative Approaches and Rejection Reasons


### 3.1 Ways to implement "dependency removal"


| Approach | Conclusion | Reason |
|---|---|---|
| **A. Shared constant `EXCLUDES` + explicitly pass to both specs' `Analysis(excludes=…)`** | **Adopted** | Consistent with the existing `pack/_common.py` design of "collect shared steps once" (F9: `pack/` is not covered by pyright, small change surface); the list and its rationale live in one place and take effect for both builds from the same source, avoiding the historical misalignment of "fixing only one spec" (exactly why `pack/_common.py` exists) |
| B. Write a separate `excludes=[...]` in each spec | Rejected | The two lists would inevitably drift; violates `_common.py`'s shared design |
| C. Write a PyInstaller hook (`hookspath`) for deep pruning | Rejected | Requires an extra hook file + `hiddenimports` coordination, with the only gain being the few dozen KB of `pygments.formatters.img` itself; complexity not worth it |
| D. Drop the pygments dependency (`--exclude-module pygments`) | Rejected | pygments is a real dependency of `rich`/`textual` (traceback highlighting, etc.); deleting it by mistake would break the runtime; the issue only named PIL |
| E. Run a "unused-module detection" each build to auto-generate excludes | Rejected | No reliable static criterion (PyInstaller can only report *missing*, cannot prove *unused*); would make the build a non-deterministic process. The available evidence is the xref/warn artifacts — after investigation, freeze the list (i.e. approach A) |


### 3.2 Ways to implement "remove `_internal`"


| Approach | Conclusion | Reason |
|---|---|---|
| **A. `EXE(contents_directory=".")`** | **Adopted** | Official PyInstaller switch (F3), `COLLECT` inherits automatically; the bootloader and `sys._MEIPASS` logic switch back to the old-style flat layout with no custom post-processing needed |
| B. After build, move `_internal/*` into `dist/yate/` then delete the empty directory | Rejected | Requires filesystem post-processing logic in the spec, fragile across platforms (win/linux); and PyInstaller's incremental checks and product verification would conflict with it |
| C. Switch to onefile to avoid the issue | Rejected | onefile unpacks on every launch, slow to start and more likely to be blocked by antivirus (`pack/yate-onefile.spec:19-21` already records this trade-off); not the correct "flatter" solution |


## IV. Step-by-Step Implementation Plan


Unified acceptance commands (run at the worktree root, in PowerShell, under the `.venv\Scripts\python.exe` interpreter):


```powershell

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

.venv\Scripts\python.exe -m pytest tests/ -q

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q

```


| Step | Input | Changed files | Output | Acceptance command |
|---|---|---|---|---|
| S1 | F1, F5, F6 | `pack/_common.py` | `EXCLUDES` constant + `SpecInputs.excludes` field | `.venv\Scripts\python.exe -m pytest tests/test_pack_spec.py -q` |
| S2 | F2, F3, F8 | `pack/yate.spec` | `Analysis(excludes=inputs.excludes)`; `EXE(contents_directory=".")` | same as above + real build (see S6) |
| S3 | issue third paragraph | `pack/yate-onefile.spec` | `Analysis(excludes=inputs.excludes)` | same as above + real build (see S6) |
| S4 | S1-S3 contract | `tests/test_pack_spec.py` (new) | Static guard: `_common.EXCLUDES` contains `PIL`; both specs' `Analysis` pass excludes as a non-empty literal; the single-directory spec's `EXE` passes `contents_directory="."` | `.venv\Scripts\python.exe -m pytest tests/test_pack_spec.py -q` |
| S5 | issue semantics | `README.md`, `README.zh.md` | Build section adds "flat layout" and "exclude Pillow/numpy" notes (bilingual sync) | manual bilingual equivalence check |
| S6 | all | none (verification only) | one real build each for single-directory + single-file, recording before/after size / file count / layout + `--version` smoke test | see §VI measured record |


S4 note: the guard test **does not import PyInstaller** (the `build` extra is not in CI's dev dependencies);

instead it uses `importlib` to load `pack/_common.py` directly (its top level does not import PyInstaller)

+ `ast` to statically parse both specs, avoiding introducing new dependencies into CI.


## V. Risk List and Rollback


| # | Risk | Mitigation | Rollback |
|---|---|---|---|
| R1 | `ImportError` at runtime after excluding PIL | F6 proves `pygments.formatters.img` catches `ImportError`; F5 proves yate itself has zero references; S6 verifies with real exe `--version` + launch smoke test | Revert S1's `EXCLUDES` line |
| R2 | **Already empirically proven and fixed (see §7.8)**: Windows was spared due to the `.exe` suffix, but on POSIX the exe is `dist/yate/yate`, same name as the built-in `yate/` package data directory, so `COLLECT.assemble`'s `os.makedirs` raises `SystemExit` (PyInstaller `api.py:1189-1194`) | Implemented as platform-conditional `contents_directory="." if sys.platform == "win32" else "_internal"` (`api.py:529-532` proves `.exe` is only appended when `is_win or is_cygwin`); `tests/test_pack_spec.py` pins this ternary shape | Reverting to `contents_directory="."` returns to the defective state (guard turns red) |
| R3 | The tempting `libcrypto/libssl` (5.9 MiB) not cut | Explicitly listed as non-goal; they come from the stdlib ssl stack, deleting them would affect `hashlib`/LSP-related paths | — |
| R4 | Older PyInstaller (<6.0) does not recognize `contents_directory` | The `build` extra pins `pyinstaller>=6.0` (F8); the parameter was introduced in 6.0 | — |


Overall rollback: `git revert` each of S1-S5's individual commits (each step committed separately for targeted rollback).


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


## VII. Execution Record (filled back in)


### 7.1 Baseline (before changes, measured in worktree)


`python -m PyInstaller --noconfirm --clean --distpath dist --workpath build pack/yate.spec` (exit code 0, ~32 s):


| Metric | Baseline value |
|---|---|
| Single-directory total package size | **68.4 MiB** |
| File count | 341 (`_internal` 334 + `yate.exe` 1 + other 6) |
| Layout | `dist/yate/{yate.exe, _internal/…}` |
| `PIL/` | **13.1 MiB / 7 files** |
| `_elementtree.pyd` | 132 KiB (introduced from the PIL side) |
| Smoke | `dist\yate\yate.exe --version` → `yate 0.2.9 …`, exit code 0 |


### 7.2 S1-S3 + S6 measured (commit `527a65c`)


Single-directory (`--distpath dist_new`, exit code 0, ~26 s):


| Metric | Baseline | After change | Change |
|---|---|---|---|
| Total package size | 68.4 MiB | **54.8 MiB** | **-13.5 MiB (-19.8%)** |
| File count | 341 | **327** | -14 |
| Top-level structure | `yate.exe` + `_internal/` | `yate.exe` + 54 sibling directories + 65 sibling files | **`_internal` gone** |
| `PIL/` | present | **absent** (`Test-Path dist_new\yate\PIL` → `False`) | removed |
| `_elementtree.pyd` | present | absent | gone together with PIL |
| Smoke | passed | `dist_new\yate\yate.exe --version` → `yate 0.2.9 …`, exit code 0 | passed |


Single-file (issue third paragraph):


| Metric | Baseline (temporarily built with excludes emptied) | After change | Change |
|---|---|---|---|
| `dist*/yate.exe` | 26.6 MiB | **19.5 MiB** | **-7.1 MiB (-26.7%)** |
| Smoke | — | `--version` → `yate 0.2.9 …`, exit code 0 | passed |


> **Acceptance environment: `win32`.** All numbers in the table above cover only the Windows build. The

> flat-layout defect on the POSIX side was not discovered and fixed until the second round of review in §7.8 —

> Windows happens to be the only platform that does not expose this defect (see §V R2), so "build succeeded on

> Windows" does not constitute a cross-platform conclusion.


Baseline build note: the single-file baseline was built by **temporarily** reverting `pack/yate-onefile.spec`'s `excludes` to `[]`,

then restored immediately after one build (not committed), to ensure the same environment, same version, and direct comparability with the post-change build.


### 7.3 Step status


- S1 `pack/_common.py`: `EXCLUDES = ("PIL", "numpy")` + `SpecInputs.excludes` → done (commit `527a65c`)
- S2 `pack/yate.spec`: `excludes=inputs.excludes` + `EXE(contents_directory=".")` → done (commit `527a65c`)
- S3 `pack/yate-onefile.spec`: `excludes=inputs.excludes` → done (commit `527a65c`)
- S4 `tests/test_pack_spec.py`: 10 static guards → done (commit `9730874`)
- S5 `README.md` / `README.zh.md` bilingual notes + corrected the stale "about 16 MB" → done (commit `d7f6a22`, `d25b111`)
- S6 real build and smoke test: done (numbers in §7.2, final code retest in §7.5)


### 7.4 Sub-agent execution (faithfully recorded)


| Member | Files owned | On-disk result | Main-agent review |
|---|---|---|---|
| `pack-spec-tests` | `tests/test_pack_spec.py` | produced output (214 lines) | `pytest tests/test_pack_spec.py -q` → 10 passed; `pyright` → 0 errors. Main agent also fixed one pyright `reportUnknownArgumentType` (`len()` receiving `tuple[Unknown, ...]`) and the size figure in a docstring (60.6 → 68.4 MiB) |
| `pack-readme-docs` | `README.md`, `README.zh.md` | produced output (3 paragraphs each, bilingual) | diff review passed; its two flagged items for decision (stale "about 16 MB", Chinese translation) were resolved and acknowledged by the main agent |
| `pack-review` | read-only review | **produced output (arrived late)**: two initial liveness probes got no reply, main agent declared it dead per §V.3 and reviewed itself (§7.6); member sent a full report after team reclaim, reporting 1 blocker + 3 major + 4 minor | Main agent independently reviewed each item (§7.8), **blocker confirmed and fixed**; the report itself is valid output, the initial "zero output" judgment corrected per §V.4 rule |


### 7.5 Final code retest (committed state)


Rebuilt `pack/yate.spec` from the final commit (exit code 0): `dist\yate\yate.exe` exists,

`dist\yate\_internal` **does not exist**, 327 files / 54.8 MiB, `--version` exit code 0

(consistent with §7.2). Build artifacts and temporary probe scripts cleaned up; only the uncommitted plan-doc fill-in remains in the working tree.


### 7.6 Review conclusion (main-agent self-assessment, round 1)


File-by-file check of the full `master...HEAD` diff:


| Severity | Count | Note |
|---|---|---|
| blocker | 0 | — |
| major | 0 | — |
| minor | 2 (fixed) | ① `pack/_common.py` comment "PIL is part of the 60.6 MiB" did not clarify that 60.6 MiB is only the `_internal` directory while the whole package is 68.4 MiB, easily misleading; ② `pack/yate.spec` docstring line-wrap was broken by a newly inserted paragraph |


Runtime-safety recheck of the excluded items: PIL import in `pygments/formatters.img` is inside `try/except ImportError`

(`img.py:21-25`), yate has zero static PIL references repo-wide (the only reference `tools/pack/icon.py` is a dynamic

import and not inside the frozen entry), and the final artifact's `--version` smoke test passed → exclusion is safe.


### 7.7 Full gate (run by main agent personally, exit code 0)


| Gate | Result |
|---|---|
| `python -m pyright yate/ tests/ tools/` | **0 errors, 0 warnings, 0 informations** |
| `python -m pytest tests/ -q` | **1918 passed, 8 skipped** (4:11) |
| `python -m pytest tests/test_architecture.py -q` | **22 passed** |
| `python -m pytest tests --cov=yate --cov-branch --cov-fail-under=75` | **91.26%** (13126 statements / 928 missing / 4368 branches / 427 missing), threshold 75% met |
| `python -m pytest tests/test_pack_spec.py -q` | 10 passed |


> Note: `pack/` is outside the pyright `include` scope in `pyproject.toml` (F9); its correctness is covered jointly

> by the real build above + the `tests/test_pack_spec.py` static guard.


### 7.8 Second round of review (`pack-review` report + main-agent review, round 2)


The review member sent a full report after reclaim: **1 blocker / 3 major / 4 minor**. Main agent independently reviewed each item:


| # | Severity | Conclusion | Disposition |
|---|---|---|---|
| 1 | blocker | **Confirmed**: `contents_directory="."` makes the single-directory build fail on POSIX | Adopt approach A, see below |
| 2 | major | Confirmed: the optimistic judgment in §V R2 was overturned, and S6 only verified Windows | R2 rewritten as an empirical conclusion; §7.2 adds a "acceptance environment win32" warning |
| 3 | major | Confirmed: the guard only pinned the literal `"."`, which would turn red under approach A | Guard rewritten as a ternary-shape assertion (§7.9) |
| 4 | major | Confirmed: README quick-ref `~16 MB` contradicts the body text 19.5 MiB | Corrected to `~20 MB` (commit `d25b111`) |
| 5 | minor | The `numpy` entry is currently a no-op (numpy not installed in the build environment) | `_common.py` comment adds "defensive" note |
| 6 | minor | Bare `next()` let a guard failure degrade into `StopIteration` | Changed to an explanatory assert (`_functions` / `_returned_call`) |
| 7 | minor | Only checks attribute name, not the host | **No change**: renaming a keyword would first be caught by the `collect()` guard, and "not binding to an intermediate variable name" aligns with this round's fix direction |
| 8 | minor | `60.6 MiB` (`_internal` basis) and `68.4 MiB` (whole package) coexist and are easily misread | `_common.py` comment notes the basis |


**Blocker's independent review evidence** (main agent personally read PyInstaller 6.22.3 source, not quoting the report):


- `building/api.py:529-532`: the `.exe` suffix is appended inside the `if is_win or is_cygwin:` branch

  → on POSIX the exe base name is `yate`, landing at `dist/yate/yate`;

- `building/api.py:1183-1194`: `EXECUTABLE` goes through `join(self.name, dest_name)`,

  others go through `join(self.name, contents_directory or "", dest_name)`, then

  `os.makedirs(dest_dir, exist_ok=True)`, and after catching `FileExistsError` it

  `raise SystemExit("... there already exists a file at that path!")`

  → the data item `yate/resources` requires `dist/yate/yate/` to be a directory, which collides with the exe name and aborts;

- The reason Windows was spared is precisely that the product has `yate` (directory) and `yate.exe` (file) coexisting.


**Fix (approach A, agreed by both review and main agent)**: `contents_directory="." if sys.platform == "win32" else "_internal"`.

`sys` is already imported at `pack/yate.spec:35`, zero new dependencies; the POSIX branch falls back on PyInstaller's default value,

allowing single-point rollback. Rejected B (renaming the exe base name) would affect `pack/pack.sh:107`'s `artifact="dist/yate/yate"`,

`README.md:290` / `README.zh.md:307`'s product promise; C (changing the data prefix) would break `yate.paths.package_root()` semantics.


### 7.9 Platform-conditional implementation and guard rewrite


Four coordinated edits (`pack/yate.spec` three places + `tests/test_pack_spec.py` one place), executed under the protocol "two file edits

done consecutively with no command run in between", then the gates were run together:


1. `pack/yate.spec:81` → `contents_directory="." if sys.platform == "win32" else "_internal"`;
2. `pack/yate.spec` inline comment → add platform limiter and the collision reason;
3. `pack/yate.spec` module docstring → change from "unconditionally flat" to "Windows flat + POSIX keeps `_internal`";
4. `tests/test_pack_spec.py` → guard rewritten into four assertions: keyword must be explicitly present / must be

   an `ast.IfExp` / `ast.unparse(test) == "sys.platform == 'win32'"` / `body == "'.'"` and

   `orelse == "'_internal'"`; docstring honestly notes the limitation — **it proves shape only, not branch semantics**,

   POSIX's real behavior needs a Linux build, which CI cannot do.


Negative drill (main agent with the real guard function + in-memory synthesized AST, 5 cases):


| Input shape | Result |
|---|---|
| `contents_directory="." if sys.platform == "win32" else "_internal"` | ACCEPTED |
| `contents_directory="."` (pre-fix shape) | REJECTED: `must be a sys.platform conditional, got Constant` |
| `contents_directory="_internal"` | REJECTED: same as above |
| Two branches swapped | REJECTED |
| `contents_directory` removed | REJECTED: `the one-folder build lost its layout choice` |


Approach A does not change Windows product behavior, so the size / file-count / smoke numbers in §7.2 **need no retest**;

the `dist/yate/yate` promised at `README.md:290` / `README.zh.md:307` holds again under A.


---


# Second Round: Unified Layout and Content-Directory Rename (issue note_51452120)


> Requirement source: issue IKJPVB comment note_51452120 (Jermaine007, 2026-10-06 08:19:31,

> read via Gitee API; the web version requires login to view).

> Original text:

>

> > Entry `yate.exe` and `_internal`'s other files are at the same level

> > Since it cannot be done on Linux, to keep Windows and Linux consistent, just rename `_internal`

> > to a nicer, unified layout.

>

> Status: completed (2026-10-06; this document is the single source of truth, measured and deviation records in §9.2)


## VIII. Requirement Interpretation and Goals


### 8.1 Interpretation (this determines the implementation shape, align first)


The first round made the Windows single-directory product **flat** (`contents_directory="."`), while POSIX could only keep

PyInstaller's default `_internal/` — the two platforms' layouts diverged. The comment explicitly abandons flat layout and instead

makes **both platforms share one layout**, by giving the content directory a decent name:


```

dist/yate/                     <- top-level directory for both platforms (unchanged)

├── yate.exe  /  yate          <- entry (POSIX has no suffix, so exe独占 the top level)

└── runtime/                   <- uniformly named content directory (formerly _internal/)

    ├── yate/…                 <- yate package data (resources/docs/extensions…)

    ├── base_library.zip、python3xx.dll、*.pyd、tree-sitter binaries…

```


Key points:


1. **Windows also returns to a content-directory structure** — flat layout (`contents_directory="."`) is no longer used on either platform;
2. The directory name must not equal the exe base name `yate`, otherwise `COLLECT` collides and aborts (same defect as F3);
3. The content-directory name change **does not affect runtime**: `yate/paths.py` only reads `sys._MEIPASS`,

   and PyInstaller itself points `_MEIPASS` at that content directory (`api.py:577-578` writes

   the `pyi-contents-directory <name>` TOC option) — already evidenced.


### 8.2 Goals / Non-Goals


Goals:


- G1 Single-directory build has **identical layout on Windows and POSIX** (same exe position + same content-directory name);
- G2 The content-directory name is freed from PyInstaller's default `_internal`, taking a cross-platform neutral, decent name that does not conflict with the exe base name;
- G3 The layout contract is pinned by a static guard (guard turns red if the directory name is changed back to `_internal` / `"."` / `yate`);
- G4 The three packaging scripts and README are synced to the new layout bilingually, and the scripts validate the content directory's existence (layout drift errors out at the script layer, rather than waiting until the user gets it).


Non-goals:


- Do not modify `yate/` product source, do not change runtime behavior (`paths.py` is naturally unaffected, see F13);
- Do not change the onefile product (no content-directory concept, `test_exe_call_when_onefile_spec_parsed_omits_contents_directory` keeps guarding it);
- Do not touch `pack.sh` / `pack.ps1` / `pack.bat`'s top-level product path (`dist/yate/…` unchanged, only one more layer of validation added);
- Do not chase cutting `libcrypto/libssl` (carry over §I non-goal and §V R3).


## IX. Second-Round Fact-Finding


| # | Fact | Evidence |
|---|---|---|
| F10 | `contents_directory` only allows a **single-level directory name**: `""`/`"."` = flat, `".."` or containing `/`, `\` directly `SystemExit`, **any other name is valid** | `.venv/Lib/site-packages/PyInstaller/building/api.py:501-508` |
| F11 | Default value `"_internal"`, `COLLECT` inherits from `EXE` | `api.py:448`, `api.py:1114` |
| F12 | There is only one collision condition: content-directory name == exe base name. `EXECUTABLE` always lands at `join(name, dest)`, others at `join(name, contents_directory, dest)` | `api.py:1183-1189` |
| F13 | Runtime resource location is decoupled from the directory name: the bootloader receives `pyi-contents-directory <name>`, `sys._MEIPASS` points to it; `yate/paths.py` only reads `sys._MEIPASS` | `api.py:577-578`; `yate/paths.py:38-49` |
| F14 | The only content-directory value point in the whole repo is `pack/yate.spec:92`; AST guard in 4 places (docstring 2 + assertion 2); README bilingual each has 1 paragraph promising "no `_internal`" | `search_content` full-repo search (`_internal` / `contents_directory` / `dist/yate` three rounds, see §9.1 impact list) |
| F15 | The three packaging scripts only validate **the exe itself** (`pack.ps1:133`, `pack.sh:123`), with no layout / content-directory assertion | `pack/pack.ps1:100-135`, `pack/pack.sh:94-126` |
| F16 | `tests/` has no packaging-layout assertion other than `test_pack_spec.py` (`test_paths.py` only monkeypatches `_MEIPASS`) | confirmed by full-repo search |


### 9.1 Impact List (must-change / review / no-change on rename)


| Category | Location |
|---|---|
| Must change | `pack/yate.spec` (docstring `:8-19`, inline comment `:84-91`, value `:92`); `tests/test_pack_spec.py` (module docstring `:11-15`, guard `:443-468`); `README.md:317-325`; `README.zh.md:329-335` |
| Review wording | `pack/pack.ps1:8,107,153,185`, `pack/pack.sh:6,101,141,174` (paths unchanged, hints may add content directory) |
| No change | `pack/yate-onefile.spec`, `pack/_common.py` (`_MEIPASS` semantics decoupled from directory name); `CHANGELOG*` and `yate/resources/changelog.*` (historical entries); `.trae/documents/dist-copy-plan.md:61` (stale illustration, registered but not reverted) |
| New this round | `pack/pack.ps1`, `pack/pack.sh` each add a content-directory existence check (F15) |


## X. Second-Round Approach Selection


### 10.1 Layout form


| Approach | Conclusion | Reason |
|---|---|---|
| **A. Unified `runtime/` content directory on both platforms** | **Adopted** | The comment directly requires "keep Windows and Linux consistent, just rename `_internal`"; F10/F12 prove no other constraint except collision |
| B. Windows flat / POSIX `runtime/` | Rejected | Exactly the form the comment rejected (layout keeps diverging); and the first round proved flat is infeasible on POSIX |
| C. Rename only on POSIX, Windows stays flat | Rejected | Same as B, and requires maintaining two branch semantics |
| D. After build, move the content directory to the top level then rename | Rejected | Rejected in the first round (file post-processing conflicts with PyInstaller incremental checks, see §3.2 B) |
| E. Rename the exe base name (e.g. `yate-bin`) to free flat space | Rejected | Affects `pack.sh:101` / README product promise and user habits; user already explicitly abandoned flat layout |


### 10.2 Directory naming


| Candidate | Conclusion | Reason |
|---|---|---|
| **`runtime`** | **Adopted** | Consistent with the repo's existing wording (README "runtime files"); cross-platform neutral; F10 valid; ≠ `yate` (no collision per F12); short, no `_` private connotation, more decent than `_internal` |
| `lib` | Rejected | Semantics too narrow (contains `.pyd`/`.zip`/`.dll`), and collides conceptually with Unix system directory names |
| `yate-runtime` | Rejected | Parent directory is already `yate/`, semantically redundant and verbose |
| `_yate` | Rejected | Carries the underscore private connotation, still looks close to the default `_internal`, failing the "decent" request |
| `_internal` (keep default) | Rejected | The name the comment explicitly asked to replace |


### 10.3 Contract placement


`contents_directory` belongs only to the single-directory build (onefile does not use it), so the constant lives in

`pack/yate.spec` top level rather than `pack/_common.py` — putting it in `_common.py` would add a field that onefile does not consume to `SpecInputs`, directly conflicting with the guard

`test_spec_when_parsed_reads_every_spec_input_field` (both specs must read all fields).

Naming follows `CONTENTS_DIRNAME`, `EXE(contents_directory=CONTENTS_DIRNAME)`.


```mermaid

flowchart LR

    A["pack/yate.spec<br/>CONTENTS_DIRNAME = 'runtime'<br/>EXE(contents_directory=CONTENTS_DIRNAME)"] --> B["COLLECT 继承<br/>(api.py:1114)"]

    B --> C["dist/yate/yate.exe (Win)<br/>dist/yate/yate (POSIX)"]

    B --> D["dist/yate/runtime/<br/>yate/ + dll + pyd + zip"]

    D -.->|"bootloader: pyi-contents-directory<br/>(api.py:577-578)"| E["sys._MEIPASS<br/>→ yate/paths.py 无需改动"]

    style A fill:#bbdefb,color:#0d47a1

    style D fill:#c8e6c9,color:#1a5e20

```


## XI. Second-Round Step-by-Step Plan


Acceptance commands (same as §IV, run at worktree root, in PowerShell, under `.venv\Scripts\python.exe`):


```powershell

.venv\Scripts\python.exe -m pytest tests/test_pack_spec.py -q

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

.venv\Scripts\python.exe -m pytest tests/ -q

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q

.venv\Scripts\python.exe -m pytest tests --cov=yate --cov-branch --cov-fail-under=75

.venv\Scripts\python.exe -m PyInstaller --noconfirm --clean --distpath dist --workpath build pack/yate.spec

```


| Step | Input | Changed files | Output | Acceptance command |
|---|---|---|---|---|
| S7 | F10-F12, §10 | `pack/yate.spec` | `CONTENTS_DIRNAME = "runtime"` + `EXE(contents_directory=CONTENTS_DIRNAME)`; docstring/inline comment changed to "cross-platform unified layout" and state the naming reason and rollback; remove the `sys.platform` ternary (`sys` still imported for the SPECPATH section) | `pytest tests/test_pack_spec.py -q` |
| S8 | G3 | `tests/test_pack_spec.py` | Replace `test_exe_call_when_onefolder_spec_parsed_scopes_flat_layout_to_windows` with: `test_exe_call_when_onefolder_spec_parsed_uses_the_named_contents_directory` (assert `contents_directory` is `ast.Name(id="CONTENTS_DIRNAME")`, i.e. no longer platform-conditional) + `test_contents_dirname_when_onefolder_spec_parsed_is_a_cross_platform_runtime_dir` (assert: single string-literal assignment / not `""` `"."` `".."` / not `_internal` / ≠ exe base name `yate` / no path separator / `isidentifier()`); sync module docstring; keep the onefile-has-no-such-switch guard | same + negative drill (5 shapes) |
| S9 | G4, F15 | `pack/pack.ps1`, `pack/pack.sh`, `README.md`, `README.zh.md` | Both scripts add a content-directory existence check in the one-folder branch (`dist\yate\runtime` / `dist/yate/runtime`, error out and exit if missing); README bilingual rewrites "Windows flat / POSIX `_internal`" into the unified layout with the reason | `python -m py_compile pack/yate.spec` exit 0; manual bilingual equivalence check |
| S10 | all | none (verification only) | Windows real build: exe exists, `dist/yate/runtime/yate/resources/app.tcss` exists, `dist/yate/_internal` does not exist, size / file count, `--version` (or `--diag` if needed) smoke | exit code 0 (numbers filled in §9.2) |
| S11 | all | gate | pyright + full pytest + architecture test + coverage → 0 diagnostics | see above |


**Sub-agent division**: S8 (`tests/test_pack_spec.py`) and S9's README bilingual part

(`README.md` / `README.zh.md`) have non-overlapping files, dispatched in parallel per `subagent-workflow.md`;

`pack/*.spec` and `pack/pack.*` are build-time core contracts, edited directly by the main agent (members must not change `yate/`,

and these places' correctness is backed by real builds).


## XII. Second-Round Risks and Rollback


| # | Risk | Mitigation | Rollback |
|---|---|---|---|
| RK1 | **No native POSIX verification** (local win32, CI also does not build POSIX packages) | F10/F12/F13 already proven from PyInstaller source: single-level name valid, no constraint except collision, and `≠ yate` means no collision; guard pins shape and value; a real Linux build is registered as a leftover item | — |
| RK2 | Windows layout change (flat → one extra `runtime/` layer), opposite to the first round issue's original "flat" request | Based on the comment's explicit trade-off; README bilingual states the reason; to revert just set `CONTENTS_DIRNAME` to `"."` (Windows only; POSIX would collide and fail) | Revert S7's constant line |
| RK3 | Users who already distributed the old (flat) layout cannot upgrade in place | Expected: the layout is a packaging-product contract, not a runtime-compatibility surface; README states "copy the whole directory together" | — |
| RK4 | bootloader does not recognize `pyi-contents-directory` | exe and bootloader are produced in the same batch; `build` extra pins `pyinstaller>=6.0` (F8), this option introduced in 6.0 | — |
| RK5 | Script's new check false-positives on an old product directory (reusing `dist/` without clean) | The script itself builds with `--clean`, and the check runs immediately after the build; a false positive only surfaces layout drift earlier | — |


### 9.2 Second-Round Execution Record


#### Step status


| Step | Content | Status | Commit |
|---|---|---|---|
| S7 | `pack/yate.spec`: `CONTENTS_DIRNAME = "runtime"` + `EXE(contents_directory=CONTENTS_DIRNAME)`, docstring and inline comment changed to cross-platform unified layout | Done | `0e30a38` |
| S8 | `tests/test_pack_spec.py`: removed platform-ternary guard, changed to two cases "references constant" + "constant value valid" (14 passed) | Done | `3914673` |
| S9a | `pack/pack.ps1` / `pack/pack.sh`: read `CONTENTS_DIRNAME` from spec, fail if single-directory build lacks the content directory | Done | `106e47c` |
| S9b | `README.md` / `README.zh.md`: bilingual rewrite to unified layout, explaining why not flat | Done | `dcf1f72` |
| S10 | Windows real build retest | Done (numbers below) | — |
| S11 | Full gate | Done (numbers below) | — |


#### Real build measured (committed state, win32)


`python -m PyInstaller --noconfirm --clean --distpath dist --workpath build pack/yate.spec`

→ `Build complete!`, exit code 0:


| Metric | First round (Windows flat) | Second round (unified `runtime/`) |
|---|---|---|
| Top-level structure | `yate.exe` + 54 dirs + 65 files (flat) | **`yate.exe` + `runtime/` (only two items)** |
| `dist/yate/runtime` | — | **exists** (`Test-Path` → `True`) |
| `dist/yate/_internal` | absent | **absent** (`Test-Path` → `False`) |
| File count | 327 | **327** |
| Total package size | 54.8 MiB | **54.8 MiB** |
| `dist/yate/runtime/PIL` | absent | **absent** |
| `runtime/yate/resources/app.tcss` | — | **exists** (resource location chain intact) |
| `--version` smoke | exit code 0 | exit code 0 (`yate 0.2.9 …`) |
| `--diag` smoke | not run | exit code 0, `prefix = …\dist\yate\runtime` (**empirically proves `sys._MEIPASS` points to the content directory**, F13 holds) |


Unchanged size and file count is expected: `contents_directory` only decides the on-disk location, not the collected content.


#### Guard negative drill (run by main agent personally, 7 cases, all REJECTED)


Drilled by using the real guard + temporarily modifying `pack/yate.spec` (drill script placed outside the repo; after finishing,

`spec restored: True`, byte-level restored; `git diff --stat pack/yate.spec` is empty):


| Input shape | Result |
|---|---|
| `contents_directory="."` (flat literal) | REJECTED (reference guard) |
| `contents_directory="." if sys.platform == "win32" else "_internal"` (old ternary) | REJECTED (reference guard) |
| `CONTENTS_DIRNAME = "_internal"` | REJECTED (value guard) |
| `CONTENTS_DIRNAME = "yate"` (collides with exe base name) | REJECTED (value guard) |
| `CONTENTS_DIRNAME = ""` | REJECTED (value guard) |
| `CONTENTS_DIRNAME = "lib/x"` (multi-level path) | REJECTED (value guard) |
| `contents_directory` keyword removed | REJECTED (reference guard) |


#### Full gate (run by main agent personally, all exit codes 0)


| Gate | Result |
|---|---|
| `python -m pyright` (include contains `pack`) | **0 errors, 0 warnings, 0 informations** |
| `python -m pytest tests/ -p no:cacheprovider` | **1922 passed, 8 skipped** (4:11) |
| `python -m pytest tests/test_architecture.py tests/test_pack_spec.py -p no:cacheprovider` | **36 passed** (22 architecture + 14 packaging guards) |
| `python -m pytest tests --cov=yate --cov-branch --cov-fail-under=75` | **91.26%** (13126 statements / 928 missing / 4368 branches / 427 missing), threshold 75% met |
| `python -m py_compile pack/yate.spec` | exit code 0 |


#### Sub-agent execution (faithfully recorded)


| Member | Files owned | On-disk result | Main-agent independent review |
|---|---|---|---|
| `pack-spec-guards` | `tests/test_pack_spec.py` | produced output (-34/+241) | Reran `pytest tests/test_pack_spec.py` → **14 passed**; `pyright tests/test_pack_spec.py` → **0 errors**; 7-case negative drill (main agent personally ran) all REJECTED. Main agent also made one readability fix: added explicit parentheses around `and`/`or` mixed comprehension conditions in a list comprehension (original was semantically correct but easy to misread precedence) |
| `pack-readme` | `README.md`, `README.zh.md` | produced output (one layout rewrite paragraph each, bilingual + quick-ref line sync) | diff reviewed sentence by sentence: both languages semantically consistent, no residual "Windows flat / `_internal`" present-tense wording, no size figures introduced, no claim of verified Linux build; member did not overstep into other files |


Neither member modified `yate/` product source (division clearly excluded).


#### Leftover and manual actions (faithfully registered)


| # | Item | Reason |
|---|---|---|
| L1 | **POSIX real build still not executed**: need to run `pack/pack.sh` once on Linux to confirm `dist/yate/{yate, runtime/}` layout and launch | local win32, CI does not build POSIX packages; F10/F12/F13 source-level evidence + static guard exist, but source reasoning ≠ real build (RK1) |
| L2 | `pack/pack.sh`'s new check **not shell-syntax tested**: no bash locally (`Get-Command bash` returns nothing), `sed` extraction verified manually | environment limit; suggest verifying alongside the L1 Linux build |
| L3 | Reply to issue IKJPVB with this round's trade-off: abandon flat, unify to `runtime/`, and explain the POSIX collision root cause | manual action (issue side) |
| L4 | `.trae/documents/dist-copy-plan.md:61`'s `_internal/` layout illustration is stale | historical plan doc, not reverted per "append-only, no rewrite" principle (§9.1) |
| L5 | **PR 58 AI teammate review suggestion** (<https://gitee.com/jermaine/yate/pulls/58#note_51452441_conversation_191423547>, 2026-10-06 09:31): conclusion "no blockers, 1 improvement suggestion, merge after optimization", suggested adding a comment at the `CONTENTS_DIRNAME` definition declaring that this single-line declaration form is depended on by the regex in `pack.ps1` / `pack.sh` | same root cause as §9.2 review record R-21; per user instruction this round **only registers, does not implement**. Next time `pack/yate.spec` is touched, add one comment line to close the loop (review record §9.6 already registered) |


#### Deviation from plan


- **S9 implementation detail calibration**: the plan said "both scripts add a content-directory existence check", the implementation changed to **read `CONTENTS_DIRNAME` via regex from the spec** rather than hardcode `runtime` in the script — avoiding the drift of "spec renamed but script checks old name"

  (isomorphic to the `_common.EXCLUDES` single source of truth). Scope unchanged, only stricter implementation.

- **S8 drill case count**: plan said 5, actually drilled 7 (extra coverage of "multi-level path" and "keyword removed" two cases).
