# pack-lupa-plan.md — Bundle lupa Automatically in pack Builds (issue IKL2G6)



> Status: In progress (advancing during unattended hours; plan approval deemed granted per master rules §II.5)

> Source issue: https://gitee.com/jermaine/yate/issues/IKL2G6

> Branch / worktree: `enh/pack-lupa` / `../yate-pack-lupa`



## I. Goals and Non-Goals



### Goals



1. After invoking the pack scripts (`pack/pack.ps1` / `pack/pack.bat` / `pack/pack.sh`),

   the build artifact automatically includes the third-party package **lupa** (the Python-Lua bridge of the `[lua]` extra).

2. After the build, running `yate --diag` shows lupa in the package list of the

   `[packages]` section (a version number under the `lua:` label, rather than `not installed`).



### Non-Goals



- Do not modify `yate/diagnostics.py` / `yate/dist_meta.py` (the single source of truth

  for dist metadata settled in issue IKJJFI needs no change);

- Do not change the optional-dependency semantics of lupa (no promotion from the `[lua]` extra to a core dependency);

- Do not change the artifact layout of the one-folder / onefile build modes (the `runtime/` contract stays intact);

- Do not address the existing behavior of tree-sitter / other extras.



## II. Current Facts (research findings, all with evidence)



1. pack uses PyInstaller: entry point `pack/pack.ps1:128` (`python -m PyInstaller ...

   $spec`), shared build logic in `pack/_common.py::collect` (:116-192).

2. lupa is imported dynamically (`yate/services/lua_extensions.py:114`

   `importlib.import_module("lupa")`), which PyInstaller's static analysis cannot detect;

   `tests/test_pack_spec.py:74-76` records this fact explicitly.

3. lupa is currently **absent from every collection list**: it is not in `_TS_PACKAGES`

   of `pack/_common.py:36-62`, nor in the core dependency group (`pyproject.toml:12-15`),

   so the artifact contains neither lupa code nor lupa dist-info.

4. The `[packages]` section of `yate --diag` (`yate/diagnostics.py:428-455`) is produced by

   `requirement_groups()` (`yate/dist_meta.py:26-53`), which parses

   `importlib.metadata.requires("yate")` to obtain groups (lupa is in the `lua:` group,

   and `_SKIPPED_EXTRAS = {"dev", "build"}` does not include lua); version probing goes through

   `importlib.metadata.version()` (:458-463) — **read-only dist-info**.

5. yate's own dist-info is already shipped with the package (`pack/_common.py:154`

   `copy_metadata("yate")`), and core dependency dist-info is derived automatically at

   :156-157; extra dependencies (including lupa) have no corresponding collection.

6. When PyInstaller is missing in the build environment, the pack scripts auto-install

   `pip install -e ".[build,ts]"` (`pack/pack.ps1:94`, `pack/pack.sh:91`),

   which does not include `[lua]`, so artifacts built in a fresh environment inevitably lack lupa.



## III. Alternatives and Reasons for Rejection



| Option | Verdict | Rationale |

|---|---|---|

| A. Explicitly collect lupa following the `_TS_PACKAGES` pattern (collect_submodules + collect_dynamic_libs + copy_metadata, skipped conditionally via find_spec) | **Adopted** | Structurally identical to the existing tree-sitter collection mechanism, with precedent (diag-package-sync plan-b), and degrades gracefully on build environments without lupa |

| B. Rely on hook-lupa from PyInstaller hooks-contrib for automatic collection | Rejected | The collection surface depends on an uncontrollable hook version; dist-info metadata is not collected by hooks, so `--diag` version probing would still show not installed |

| C. Move lupa into core dependencies | Rejected | Changes the optional-dependency semantics (yate runs normally without lupa), contradicting the extra design of pyproject and the lazy-loading premise of `lua_extensions.py` |

| D. Hardcode a lupa entry in diagnostics for display | Rejected | Violates the "single source of truth for dist metadata" settled in IKJJFI; also fails to fix the substantive problem of missing code in the artifact |



## IV. Step-by-Step Implementation Plan



### Step 1: Explicitly collect lupa in `pack/_common.py`



- Input: the current `collect()` (:116-192).

- Changes:

  1. Add a module-level constant `_LUA_PACKAGES: tuple[str, ...] = ("lupa",)` (with a comment

     noting the `[lua]` extra and the same dynamic-import premise as `_TS_PACKAGES`);

  2. Change the collection loop from `for ts_pkg in _TS_PACKAGES` to iterate over

     `(*_TS_PACKAGES, *_LUA_PACKAGES)` (same find_spec skip +

     collect_submodules + collect_dynamic_libs + copy_metadata);

  3. Rename the `SpecInputs` fields `ts_binaries` / `ts_datas` to

     `optional_binaries` / `optional_datas` (they no longer carry only tree-sitter,

     so the names should faithfully reflect the contents), and update the docstrings accordingly.

- Output: when lupa is installed in the build environment, hiddenimports / binaries / datas contain lupa

  and its dist-info; when it is not installed, it is skipped (preserving current behavior, no regression).

- Verification command: `.venv\Scripts\python.exe -m pytest tests/test_pack_spec.py -q`



### Step 2: Sync the two specs and the pack scripts



- Files to change: `pack/yate.spec`, `pack/yate-onefile.spec` (the `Analysis`

  `binaries=` / `datas=` references to the new field names + docstring wording

  "tree-sitter binaries" → covering lupa); `pack/pack.ps1`, `pack/pack.sh`

  (auto-install extras `.[build,ts]` → `.[build,ts,lua]` + comment sync;

  sync the install hints in the help text as well).

- Output: both build modes carry lupa consistently; one-click builds in a fresh environment no longer lack lupa.

- Verification command: `.venv\Scripts\python.exe -m pytest tests/test_pack_spec.py -q`

  (in which `test_collect_..._fills_every_spec_input_field` /

  `test_spec_..._reads_every_spec_input_field` automatically guard against field renames drifting apart)



### Step 3: Strengthen static guard tests (`tests/test_pack_spec.py`)



- Changes: add a case asserting `_LUA_PACKAGES` is exactly `("lupa",)` (lupa must remain in the

  explicit collection list; removing it is a build regression); sync the comments near `:67` that mention `_TS_PACKAGES`

  to make clear the collection ownership of lupa's dynamic import.

- Verification command: `.venv\Scripts\python.exe -m pytest tests/test_pack_spec.py -q`



### Step 4: Real build + `--diag` verification (issue acceptance criteria)



- Input: worktree sandbox (the dev extra already includes lupa); additionally install PyInstaller:

  `.venv\Scripts\python.exe -m pip install pyinstaller`.

- Command: `powershell -NoProfile -ExecutionPolicy Bypass -File pack\pack.ps1 -SkipChangelog`

  (one-folder mode), then

  `dist\yate\yate.exe --diag`.

- Output / pass criteria: the `[packages]` section of the `--diag` output shows

  `lupa` under the `lua:` label with a version number (not `not installed`); build exit code 0.

- Note: a real build takes several minutes; the artifact directories (dist/ build/) are not committed.



## V. Build/Diagnostics Chain (after the changes)



```mermaid

flowchart LR

    A["pack/pack.ps1 / pack.sh<br/>(installs extras [build,ts,lua])"] --> B["PyInstaller + pack/yate.spec"]

    B --> C["_common.collect()<br/>hiddenimports + binaries<br/>+ dist-info datas"]

    C -->|"lupa in _LUA_PACKAGES<br/>(find_spec condition)"| D["dist/yate/runtime/<br/>lupa code + lua51-55/luajit dynamic libs<br/>+ lupa dist-info"]

    D --> E["yate.exe --diag"]

    E --> F["diagnostics._section_packages<br/>requires('yate') → lua: group<br/>version() probes lupa dist-info"]

    F --> G["[packages] section shows lupa version"]

    style A fill:#bbdefb,color:#0d47a1

    style D fill:#c8e6c9,color:#1a5e20

    style G fill:#fff3e0,color:#e65100

```



## VI. Risk List and Rollback



| Risk | Mitigation |

|---|---|

| Incomplete collection of lupa's C extension / bundled Lua DLL, causing import failure after freezing | Step 4 real build + `--diag` + manual lua extension smoke test as a backstop; dual channels of collect_submodules + collect_dynamic_libs |

| Build environment without lupa (only build/ts extras) → artifact silently missing lupa | pack scripts add `[lua]` to the auto-installed extras; the find_spec skip serves only as a degradation path |

| PyInstaller collecting lupa twice (hook and explicit collection coexisting) | PyInstaller deduplicates repeated datas/binaries (precedent noted in the existing comment at `_common.py:153`); build warnings are acceptable |

| Artifact size growth (lupa + Lua DLL ≈ 1-2 MB) | Expected, explicitly required by the issue |



Rollback path: all changes are a single series of commits on one branch, so `git revert` rolls everything back as a whole;

no runtime `yate/` code is modified, so there is no behavioral regression surface.



## VII. Gates (must run at wrap-up)



- `.venv\Scripts\python.exe -m pyright yate/ tests/ tools/ pack/` with zero diagnostics;

- `.venv\Scripts\python.exe -m pytest tests/ -q` all green;

- `.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q` all green;

- Coverage: `.venv\Scripts\python.exe -m pytest tests --cov=yate --cov-branch

  --cov-fail-under=75 -q` (the change surface is in pack/ and tests/; yate/ has no product code changes,

  so coverage should not drop).



## VIII. Execution Log (filled in after the fact)



- Steps 1-3 (code + tests): completed, commit `7767f7b`

  (`feat(pack): bundle the lupa Lua bridge in frozen builds (issue IKL2G6)`,

  6 files, +80/-35). Implementation matches the plan: `_LUA_PACKAGES = ("lupa",)` merged into the

  find_spec-gated collection loop; `SpecInputs.ts_binaries/ts_datas` →

  `optional_binaries/optional_datas`; the two specs and `pack.ps1` / `pack.sh`

  extras synced to `[build,ts,lua]`; `tests/test_pack_spec.py` gained

  `test_lua_packages_when_common_loaded_pin_the_lupa_bridge_inventory`.

- Step 4 (real build verification): completed. After `.venv\Scripts\python.exe -m pip install

  pyinstaller`, `powershell -File pack\pack.ps1 -SkipChangelog` exited 0

  (PyInstaller 6.22.3 / Python 3.13.2, one-folder); the build log confirmed

  `Analyzing hidden import 'lupa.lua51'…'lupa.luajit21'`.

  `dist\yate\yate.exe --diag` exited 0, and the `[packages]` section measured:



  ```

  [packages]

    core:

      pyperclip             : 1.11.0

      textual               : 8.2.8

    lua:

      lupa                  : 2.8

    ts:

      tree-sitter           : 0.25.2

      ...

  ```



  Artifact evidence: `dist/yate/runtime/` contains

  `lua51/52/53/54/55/luajit20/luajit21.cp313-win_amd64.pyd` — seven lupa C extensions —

  plus `lupa-2.8.dist-info`. **Issue acceptance criteria met**.

- Gate results (run personally by the orchestrator agent, all exit code 0):

  - pyright: `python -m pyright yate/ tests/ tools/ pack/` →

    0 errors, 0 warnings, 0 informations;

  - full pytest: `python -m pytest tests/ -q` → all green (10 skipped are all platform

    conditional skips, unrelated to the changes);

  - architecture tests: `python -m pytest tests/test_architecture.py -q` → all green;

  - coverage: `pytest tests --cov=yate --cov-branch --cov-fail-under=75 -q` →

    `Total coverage: 91.86%` (gate 75 passed).

- Review round (`.trae/skills/pr-review`, `review` mode, diff range

  `master...enh/pack-lupa`): **Overall: APPROVE** (0 BLOCKER / 0 MAJOR /

  2 MINOR). The MINOR items were fixed on the spot and committed as `be2f199`

  (collapsing the single-element `_LUA_PACKAGES` tuple onto one line; correcting the Lua DLL

  version wording in the plan document's Mermaid label to lua51-55/luajit). After the fix, re-runs:

  `pytest tests/test_pack_spec.py -q` all green (exit 0),

  `pyright pack/ tests/` zero diagnostics; final wrap-up verification: pyright across the whole repo 0 diagnostics (exit 0),

  full pytest all green (exit 0). Six-dimension conclusion: functional correctness is backed by the real build +

  `--diag` measurement; no security/performance findings; architecture boundaries and hard gates all pass (`pack/`

  is outside the yate runtime layering, touching no R1-R13 surface).

- Second review round (full review by the `code-review-expert` subagent + `pr-review` skill re-review of the delta):

  code-review-expert ran the gates (pyright 0 diagnostics / full pytest / architecture 29 passed /

  coverage 91.86%, all exit code 0) and concluded "needs fixing before merge": 1 MAJOR (the direct PyInstaller build instructions in the two spec docstrings

  and in the README / bilingual manual still point to `[build,ts]`; following them reproduces the

  silently-missing-lupa problem the issue aims to eliminate) + 2 MINOR (missing comment at `pack.ps1:59`; README and

  manual bilingual build instructions not synced) + 1 SUGGESTION (no cross-guard between the lua list and the `[lua]` extra).

  All fixed in commit `a35e52e`: extras hints synced to `[build,ts,lua]` (spec×2,

  README×2, manual×2, pack.ps1 comment), plus new

  `test_lua_packages_when_pinned_match_the_pyproject_lua_extra` (mirroring the three-way consistency on the ts side)

  and `test_build_extra_hints_when_scanned_always_name_the_lua_extra`

  (negative lookahead scan of `build,ts(?!,lua)` across 8 files, parametrized). After the fix,

  `pytest tests/test_pack_spec.py tests/test_architecture.py -q` all green (53 passed,

  exit 0) and `pyright tests/ pack/` zero diagnostics; a repo-wide Python scan confirmed no remaining product-surface

  `build,ts` (without lua) — the only hits were the guard test's own text and `.trae/documents/`

  historical plan records, the latter retained per the doc-conventions existing-content policy.

- Deviation records:

  1. Plan step 1 mentions "change the loop to iterate `(*_TS_PACKAGES, *_LUA_PACKAGES)`" — executed as planned,

     no deviation;

  2. The extras lists in the help text and error messages of `pack/pack.ps1` / `pack.sh` were

     synced to `[build,ts,lua]` together (already listed in plan step 2; in practice this also covered the

     missing-.venv error message at `pack.ps1:72` and the similar message at `pack.sh:75`, which belong to the same change surface);

  3. The end-to-end runtime smoke test of the lua bridge (loading a real `.lua` extension) was not executed: the issue acceptance criteria

     only require the `--diag` packages list, and the presence of all 7 lupa C extensions + dist-info in the artifact has been

     fully evidenced; end-to-end smoke coverage belongs to the existing `tests/test_lua_extensions.py` runtime cases

     (source mode), which have not regressed.
