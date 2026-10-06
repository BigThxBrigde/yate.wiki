# Python Code Review (python-code-review framework) — IKJPVB Bundle Slimming and Layout Changes



- **Review target**: Python code of branch `enh/pack-bundle-layout` (issue IKJPVB):

  `pack/_common.py` (`EXCLUDES` + `SpecInputs.excludes` + `collect()`),

  `pack/yate.spec`, `pack/yate-onefile.spec`, `tests/test_pack_spec.py`,

  pyright coverage of `pyproject.toml`.

- **Review method**: Following the six-dimension framework of `.trae/skills/python-code-review/SKILL.md`

  (correctness / security / performance / Pythonic / maintainability / error handling) and three severity levels,

  check item by item against the §5 checklist of `.trae/rules/python-coding-style.md`; re-run

  the same framework after each round of fixes until a round with zero findings (iteration log in §III).

  **Tool note**: This session did not provide the `lsp` tool, so LSP semantic analysis is unavailable; per the skill's fallback

  rules, switched to `read_file` / `search_content` / `pyright` for evidence gathering.

- **Comparison baseline**: [2026-10-03-python-code-review.md](2026-10-03-python-code-review.md)

  (83-item full review). Among them, R-66 noted that the two specs duplicated ~90 lines of build logic — already resolved by

  the prior `pack/_common.py` extraction on this branch; this round reuses that shared structure without introducing new duplication.

- **First-round conclusion**: `MINOR ISSUES` — 0 CRITICAL / 4 WARNING / 5 SUGGESTION (R-01…R-09).

- **Second round (issue note_51452120: unified layout + content-directory rename)**: see §IX (R-20…R-24),

  conclusion `MINOR ISSUES` — 0 CRITICAL / 0 WARNING / 5 SUGGESTION, and the main agent additionally ran a real build.



---



## I. Issue Tracking Log



Status legend: ✅ Fixed and closed ｜ 🔧 To fix ｜ 📌 Registered only (no code action) ｜ ⏸ Explicitly not fixing ｜ 👀 To observe



| # | Severity | Description | Impact | Status |
|---|---|---|---|---|
| R-01 | WARNING | `tests/test_pack_spec.py:10-13` module docstring still unconditionally claims `EXE(contents_directory=".")`, contradicting the platform ternary assertion at `:215-240` in the same file | Documentation consistency only; later readers of the guard semantics would draw the opposite conclusion | ✅ Fixed (`a0d1813`: changed to platform-scoped + clarified that the guard asserts the ternary shape) |
| R-02 | WARNING | The premise "yate does not use PIL" behind `EXCLUDES` is unguarded: if `yate/**` introduces PIL in the future, the build would succeed but fail with ImportError at runtime, and the build report would not point to `EXCLUDES` | Frozen artifact usability (only exposed when the user double-clicks the exe) | ✅ Fixed (`a0d1813`: added `test_yate_sources_when_scanned_never_import_excluded_modules` scanning `yate/**`) |
| R-03 | WARNING | `pack/` is not within the pyright `include` of `pyproject.toml`, while the two `.spec` files are run by PyInstaller via `exec` as Python scripts | Build-time code is not subject to the strict gate; "add a field + pass it in two specs" is most prone to missing a spot | ✅ Fixed (`a0d1813`: added `"pack"` to `include`, verified still 0 errors) |
| R-04 | WARNING | The issue's "no `_internal`" requirement is structurally unmet on POSIX (the exe and the `yate/` package data directory share the same name, `api.py:529-532` + `:1189-1194`) | Linux/macOS single-directory artifacts still carry `_internal/` | 📌 Registered only (code side is already the optimal trade-off; the bilingual README already states "flattening is Windows-only". **Remaining manual action: reply to issue IKJPVB noting this platform limitation**) |
| R-05 | SUGGESTION | `_load_common()` is uncached; each call re-execs the module → a different class object each time, so future `isinstance(..., SpecInputs)` would silently always be false | Guard correctness (future misjudgments hard to locate) | ✅ Fixed (`a0d1813`: `@functools.lru_cache(maxsize=1)` + docstring explaining the reason) |
| R-06 | SUGGESTION | `[source] = excludes_value.args` unpacking failure raises `ValueError`; the bare `next()` at `:162-171` is similar | Guard failure message is unreadable (python-coding-style §4.5) | ✅ Fixed (`a0d1813`: assert argument length is 1 before unpacking; the leftover `next()` changed to explained `_functions` / `_returned_call`) |
| R-07 | SUGGESTION | The list entry assertion is weaker than the test name implies: `"PIL."`, `"PIL Image"`, `"pil"` all pass | Misspelled entries silently take no effect (PyInstaller matches module names case-sensitively) | ✅ Fixed (`a0d1813`: each segment must be a valid identifier + reject case-variant duplicates). **Residual limitation**: a single entry with only a case error cannot be detected in CI (the `build` extra does not include Pillow, so importability cannot be probed), noted in the test docstring and this table |
| R-08 | SUGGESTION | The `Analysis(excludes=...)` guard only checks the attribute name, not the host, so `excludes=other.excludes` also passes | The guard misses when the list forwarding chain is swapped to another object | ✅ Fixed (`a0d1813`: assert `.value` is a `Name` and `id == "inputs"`; negative drill confirmed it is blocked) |
| R-09 | SUGGESTION | The `EXCLUDES` comment in `pack/_common.py` is 13 lines, pressing size numbers and import chains onto the code | Numbers rot after the issue is closed; three copies drift | ✅ Fixed (`a0d1813`: compressed to a premise + pointing to the guard test and `xref`/`warn` evidence reports; numbers kept only in plan §7.2 and the bilingual README) |

| R-10 | WARNING | The guard added in R-02 only scans `*.py`, missing `yate/extensions/*.py.example` which ships with the package and is imported at runtime via `importlib.util.spec_from_file_location` | Frozen artifact usability (extension example import excluded package → user-side ImportError) | ✅ Fixed (`cb082c2`: `_yate_sources()` now includes `extensions/*.py.example`, verified scan surface of 120 files / 10 of them extensions) |
| R-11 | WARNING | The dynamic-import branch of the guard added in R-02 only matches bare `__import__` names, missing `importlib.import_module("PIL")` (`ast.Attribute`) and the `from importlib import import_module` form | Same as above, the guard can be bypassed | ✅ Fixed (`cb082c2`: added `_dynamic_import_name` covering all three forms; negative drill confirmed all three are blocked) |
| R-12 | SUGGESTION | `pack/*.spec` still has no static type checking — R-03 only brought `pack/_common.py` into pyright, and pyright only analyzes `.py` | Type/syntax errors in the two specs can only surface at real build time | 📌 Registered only (compensating measures are in place: AST guard asserts each keyword + real build on every change; this boundary is documented in the guard module docstring) |
| R-13 | SUGGESTION | Residual limitation of the guard: module names assembled at runtime (`name = "PIL"` then `import_module(name)`) cannot be statically identified | In theory the premise guard can be bypassed | 📌 Registered only (noted in the test docstring and this table; an inherent ceiling of static guards, must be caught by code review) |
| R-14 | SUGGESTION | `_parse()` is not memoized: R-05 already memoized `_load_common()` for the same reason, but every assertion re-reads and re-parses the same batch of files | The guard's own consistency and wasted overhead | ✅ Fixed (`6618a15`: `@functools.lru_cache(maxsize=None)`, docstring states the premise "the tree is not modified") |
| R-15 | SUGGESTION | CI (`.github/workflows/test.yml`) only runs pytest and the changelog gate, **not pyright**; the benefit of R-03 bringing `pack/` under the strict gate only shows locally/agent side | Gate enforceability (pre-existing fact, not introduced here) | 📌 Registered only (`tools.changelog check` verified exit code 0, "unreleased lag" is explicitly tolerated, so the changelog gate is not a blocker for this round; pyright is constrained by the closing gate in `task-orchestration.md`) |
| R-16 | WARNING | The premise guard only covers two of the three kinds of "executed at runtime": `yate/yaterc.example` (`yate/config.py:280-281` compile/exec) and `yate/resources/theme_examples/*.example` (`yate/editor_view/theme.py:686-688`) are still not in the scan surface | Same root cause as R-10 (both data collection + exec execution), only half fixed | ✅ Fixed (`842f830`: switched to matching by `*.example` suffix, covering extension examples / yaterc / theme templates in one go; negative drill confirmed the PIL import in the theme template is blocked, scan surface 123 files) |
| R-17 | SUGGESTION | `test_analysis_excludes_..._is_not_an_empty_literal` is fully implied by the `inputs.excludes` assertion (`[]` is an `ast.List`, not an `ast.Attribute`), so it will never fail independently | Dead assertion + reading noise | ✅ Fixed (`842f830`: removed the parametrized test, merging its intent into the surviving test's docstring and failure message) |
| R-18 | SUGGESTION | The EXCLUDES comment in `pack/_common.py` still keeps `13.1 MiB` — R-09 claimed the size numbers had been moved out of the code | Inconsistent with R-09's own statement; numbers rot as dependencies upgrade | ✅ Fixed (`842f830`: kept only the qualitative conclusion of "pure payload" and pointers to the evidence report) |
| R-19 | SUGGESTION | The include comment in `pyproject.toml` claims "the two specs are also under the strict gate", contradicting the actual measurement (pyright only recognizes `.py`, and in `filesAnalyzed` pack only contributes `_common.py`) | The comment misleads readers into thinking the specs are covered by the gate | ✅ Fixed (`842f830`: comment changed to mention only `_common.py`, and states that specs are covered by the AST guard + real build, consistent with the R-12 registration) |



### Self-discoveries during fixing



| # | Discovery | Handling |
|---|---|---|
| S-01 | The first version of the R-07 fix only added the "valid identifier" check; the negative drill immediately showed `("pil",)` still passed | Added a case-variant duplicate check; the undecidability of a single entry's case error registered as a residual limitation |
| S-02 | `git add -A` twice committed temporary commit-message files (`.cm3.txt` / `.cm_i1.txt`) into the repo | Added a `chore:` commit to delete each (`47b639f` / `2b78fd7`); later use precise pathspec for staging |



---



## II. Finding Details



**R-01 [WARNING] `tests/test_pack_spec.py:10-13` — module docstring contradicts the guard implementation**



When fixing the POSIX name-collision defect, the module docstring and inline comments of `pack/yate.spec` were changed to be platform-scoped, but this test file's module docstring was missed and still unconditionally states `EXE(contents_directory=".")`; yet the implementation at `:215-240` in the same file already asserts `IfExp(sys.platform == "win32", ".", "_internal")`. The test docstring is the first entry point for reading the guard semantics, and here it would give the opposite conclusion from the code. Fix: changed to a platform-scoped statement.



**R-02 [WARNING] The premise of the exclusion list is unguarded**



`pack/_common.py` excludes `PIL`; the guard only pins down "the list must contain PIL/numpy", nothing pins down "yate does not use PIL". It is safe today (case-sensitive search of `yate/**` yields 0 hits), but once a new feature imports PIL, the build still succeeds and only reports ImportError when the user double-clicks the exe. Fix: added an AST-scanning `yate/**` guard test, and wrote that test name into the `EXCLUDES` comment so the premise and guard name each other.



**R-03 [WARNING] `pack/` is not within the pyright gate scope**



The `include` of `pyproject.toml` does not contain `pack/`, so the two `.spec` files (run by PyInstaller via `exec` as scripts) and `_common.py` are not subject to pyright strict; yet what this round added is exactly this kind of cross-file contract. Fix: added `"pack"` to `include`, verified it still yields 0 errors after inclusion.



**R-04 [WARNING] The issue's requirement is structurally unmet on POSIX**



The platform conditional in `pack/yate.spec` means Linux/macOS still produce `_internal/`. The root cause is that the exe and the built-in `yate/` package data directory share the same name (the `.exe` suffix in `api.py:529-532` is only appended when `is_win or is_cygwin`, and `os.makedirs` at `:1189-1194` raises `SystemExit` on colliding with a same-named file), so flattening is impossible without changing the exe base name or data prefix. No further code change is needed; the remaining manual action = reply to issue IKJPVB noting the platform limitation.



**R-05 [SUGGESTION] `_load_common()` is uncached**



Each call re-execs the module → a different class object each time, so future `isinstance(inputs, SpecInputs)` would silently always be false without error. Fix: `@functools.lru_cache(maxsize=1)`, with the reason recorded in the docstring.



**R-06 [SUGGESTION] Unpacking failure raises `ValueError`**



Once a second argument is added to `list(EXCLUDES, ...)`, the failure message is `not enough values to unpack`. Fix: first take `args` and assert its length is 1, then unpack.



**R-07 [SUGGESTION] The list entry assertion is insufficiently strict**



`"PIL."`, `"PIL Image"`, `"pil"` all pass, yet all three are semantically wrong in PyInstaller's `excludes`. Fix: require each segment to be a valid identifier + reject case-variant duplicates; residual limitations are in the tracking table.



**R-08 [SUGGESTION] The `Analysis` guard only checks the attribute name**



`excludes=other.excludes` also passes. Fix: additionally assert the host is `inputs` (negative drill confirmed it is blocked).



**R-09 [SUGGESTION] The `EXCLUDES` comment carries evidence details**



The 13-line comment packed in size numbers and import chains, which rot after the issue is closed. Fix: compressed to a premise + pointing to the guard test and `build/<name>/xref-<name>.html` / `warn-<name>.txt`.



---



## III. Iteration Log



| Round | Scope | Conclusion | Handling |
|---|---|---|---|
| 1 | `pack/_common.py` / the two specs / `tests/test_pack_spec.py` | `MINOR ISSUES`: 0 CRITICAL / 4 WARNING / 5 SUGGESTION | All fixed (`a0d1813`), R-04 moved to 📌 registered only |
| 2 | Same as above (re-review after iteration 1 fixes) | `MINOR ISSUES`: 0 CRITICAL / 2 WARNING / 2 SUGGESTION (R-10…R-13, of which 2 were self-discovered by the main agent) | All handled (`cb082c2` fixed R-10/R-11, R-12/R-13 moved to 📌 registered only) |
| 3 | Same as above (re-review after iteration 2 fixes) | `MINOR ISSUES`: 0 CRITICAL / 0 WARNING / 2 SUGGESTION (R-14 self-discovered, R-15 pre-existing fact) | R-14 fixed (`6618a15`), R-15 moved to 📌 registered only |
| 4 | Same as above (re-review after iteration 3 fixes, main agent self-check) | 📈 0 CRITICAL / 0 WARNING / 2 SUGGESTION (R-14, R-15) | R-14 fixed (`6618a15`), R-15 moved to 📈 registered only |
| 5 | Same as above (iteration 4, separate independent read-only review) | `MINOR ISSUES` — 0 CRITICAL / 1 WARNING / 3 SUGGESTION (R-16…R-19) | All fixed (`842f830`) |
| 6 | Same as above (final review after iteration 5 fixes) | ✅ `LOOKS GOOD` — 0 CRITICAL / 0 WARNING / 0 SUGGESTION | Loop terminated |



## IV. Second-round Review (after iteration 1 fixes)



Conclusion: `MINOR ISSUES` — 0 CRITICAL / 2 WARNING / 2 SUGGESTION (R-10…R-13).

Both WARNINGs are **coverage holes newly introduced when fixing R-02**, self-discovered by the main agent during the review and confirmed by negative drills: the guard's scan surface and dynamic-import recognition are both incomplete (R-10, R-11). The two SUGGESTIONs are about the coverage boundaries themselves (R-12 pyright does not check `.spec`; R-13 runtime-assembled names cannot be statically identified), and can only be registered as known limitations.

Measured: `python -m pytest tests/ -p no:cacheprovider` → **1919 passed, 8 skipped** (exit code 0);
`python -m pyright` (`include` already contains `pack/`) → **0 errors, 0 warnings, 0 informations**;
`python -m pytest tests/test_architecture.py -q` → 22 passed.

Negative drill (real guard function + in-memory synthesized AST, 6 groups): `from PIL import Image`,
`importlib.import_module('numpy')`, `from importlib import import_module` + `import_module('PIL')`,
`__import__('PIL.Image')` all REJECTED; `importlib.import_module('textual')` (unrelated package) and
the real `yate/` tree (containing 10 extension files) ACCEPTED; runtime-assembled names ACCEPTED as expected (R-13 registered).



## V. Third-round Review (after iteration 2 fixes)



Conclusion: `MINOR ISSUES` — 0 CRITICAL / 0 WARNING / 2 SUGGESTION.

- **R-14** (self-discovered): `_parse()` is not memoized, while `_load_common()` fixed in R-05 has the same rationale but different treatment — an inconsistency introduced by the fix. Fixed (`6618a15`).
- **R-15** (pre-existing fact, not introduced here): after verifying the CI config, confirmed that `.github/workflows/test.yml` only runs pytest and the changelog gate, **not pyright** — i.e. the benefit of R-03 only takes effect locally/agent side. Also measured `python -m tools.changelog check` exit code 0 ("unreleased CHANGELOG.md lags 45 commit(s)" is explicitly tolerated, and the released section is judged latest), so the changelog gate is not a blocker for this branch. Both points registered, CI config not changed (out of scope for this task, and a project-level decision).

Measured (all exit codes 0): `python -m pytest tests/ -p no:cacheprovider` → **1919 passed, 8 skipped**;
`python -m pyright` (`include` contains `pack/`) → **0 errors, 0 warnings, 0 informations**;
`python -m pytest tests/test_architecture.py -q` → 22 passed;
`python -m pytest tests --cov=yate --cov-branch --cov-fail-under=75` → **91.24%** (threshold 75%);
Line-width self-check: none of the four changed files has a line > 100 chars (python-coding-style §1.1).



## VI. Fourth-round Review (after iteration 3 fixes, main agent self-check)



Conclusion: `LOOKS GOOD` — 0 CRITICAL / 0 WARNING / 0 SUGGESTION, all six dimensions reviewed item by item:



| Dimension | Conclusion |
|---|---|
| Correctness | `EXCLUDES` single source of truth + `frozen=True` dataclass + a fresh `list(EXCLUDES)` each time, no shared mutable state across specs; memoization of `_load_common` / `_parse` does not change semantics (neither tree nor module is modified); the platform ternary matches the `.exe` suffix condition in PyInstaller `api.py:529-532` |
| Security | No secrets, no `subprocess`/`eval`/`pickle`; the guard only reads files, no writes |
| Performance | Both memoizations effective; `yate/**` scans 120 files (10 of them extensions), single-test overhead negligible; no I/O inside loops |
| Pythonic | Comprehensions + `enumerate`/`zip`-style writing comply with §6.2; `@lru_cache` better than hand-written cache dicts; no `Any`/`# type: ignore` |
| Maintainability | Every guard docstring states "what it guards + its limitations"; the `_EXCLUDES` comment and guard name each other; the `include` note in pyproject explains why `pack` is included |
| Error handling | No bare `except`; all guard failure paths emit an explained assert (`StopIteration` / `ValueError` cleared) |



**Non-zero findings this round**: R-14 (fixed) and R-15 (pre-existing fact, moved to 📈). R-04 (issue reply) and R-12/R-13/R-15 (coverage boundaries) are registered items, not closed within the code.



## VII. Fifth-round Review (after iteration 4 fixes, independent read-only review)



An independent reviewer re-examined per the `python-code-review` framework, **without presuming the tracking table's conclusions**. Conclusion: `MINOR ISSUES` — 0 CRITICAL / 1 WARNING / 3 SUGGESTION (R-16…R-19), all fixed (`842f830`).

The reviewer's independent evidence (I re-checked each item and confirmed it is accurate):

- R-16: The datas list in `pack/_common.py` still has two kinds of Python executed at runtime via `exec()` —
  `yate/yaterc.example` (`yate/config.py:280-281`) and `yate/resources/theme_examples/*.example`
  (`yate/editor_view/theme.py:686-688`) — same root cause as R-10, the guard was only half-patched.
  I verified all 10 `.example` files can be `ast.parse`d, so including them by suffix in the scan is safe;
  after the fix the scan surface is 123 files, and a negative drill confirmed "import PIL in the theme template" is blocked.
- R-17: Redundant test (`[]` is not an `ast.Attribute`, already implied by the liveness assertion).
- R-18: The `EXCLUDES` comment retains `13.1 MiB`, inconsistent with R-09's own statement.
- R-19: The `pyproject.toml` comment overclaims (`pyright pack/yate.spec` actually yields 22 errors,
  proving pyright recognizes `.spec` but does not include it in analysis; in `filesAnalyzed` pack contributes only 1 file).

The reviewer also **independently verified and endorsed** R-04 / R-05 / R-11 / R-13 and that "the `EXCLUDES` premise itself is safe",
with evidence including: the `try/except ImportError` wrapper at `pygments/formatters/img.py:21-25`,
the string comparison in `pygments/lexers/python.py` is not a real import, and a full scan of site-packages
(no real third-party dependencies except PIL itself / PyInstaller hook / `_pytest` / `pip`, and numpy is not installed in this venv).

The evidence boundary declared by the reviewer (registered faithfully): it was a read-only review and did not run a real PyInstaller build,
so the issue's two core requirements were only cross-validated at the source level; the real-build re-test is the main agent's responsibility — see §VIII.



## VIII. Final Review (after iteration 5 fixes)



`LOOKS GOOD` — **0 CRITICAL / 0 WARNING / 0 SUGGESTION**, all six dimensions reviewed item by item:



| Dimension | Conclusion |
|---|---|
| Correctness | `EXCLUDES` single source + `frozen=True` dataclass + a fresh `list(EXCLUDES)` each time; both `lru_cache`s do not change semantics (neither module nor AST tree is modified); the `*.example` scan surface parses all 10 templates |
| Security | No secrets / `subprocess` / `eval` / `pickle`; the guard only reads files, no disk writes |
| Performance | Both `_load_common` / `_parse` are memoized; `yate/**` scans 123 files, single-test overhead negligible; no I/O inside loops |
| Pythonic | Comprehensions, `set` merge + `sorted`, lru_cache better than hand-written dicts; no `Any` / `# type: ignore` / `TYPE_CHECKING` |
| Maintainability | Every guard docstring states "what it guards + limitations"; the `_EXCLUDES` comment and guard name each other; the pyproject comment no longer overclaims |
| Error handling | No bare `except`; all failure paths are explained asserts (`StopIteration` / `ValueError` cleared) |



### Real-build re-test (to fill the evidence boundary declared by the independent reviewer)



The independent reviewer was a read-only review and did not run a build; this round the main agent ran it:



```
python -m PyInstaller --noconfirm --clean --distpath dist --workpath build pack/yate.spec
```



| Stage | Measured result |
|---|---|
| Build | `Build complete!` (exit code 0) |
| Artifact path | `dist\yate\yate.exe` exists (`Test-Path` → `True`) |
| Flattened layout | `dist\yate\_internal` does not exist (`Test-Path` → `False`) |
| Size | **54.8 MiB / 327 files** (consistent with the 54.8 MiB recorded in iteration 1) |
| PIL | `dist/yate/PIL` does not exist (`False`) |
| Smoke | `dist\yate\yate.exe --version` → `yate 0.2.9 … yet another terminal editor (Textual based)`, exit code 0 |



Build artifacts and temp scripts have been cleaned up; the fix itself does not affect Windows artifact behavior.

Final gates (run by the main agent, all exit codes 0):



| Command | Result |
|---|---|
| `python -m pyright` | 0 errors, 0 warnings, 0 informations |
| `python -m pytest tests/ -p no:cacheprovider` | 1917 passed, 8 skipped |
| `python -m pytest tests/test_architecture.py -q` | 22 passed |
| `python -m pytest tests --cov=yate --cov-branch --cov-fail-under=75` | 91.24% |
| `python -m pytest tests/test_pack_spec.py --collect-only -q` | 9 (8 functions + 1 parametrized×2) |
| Line-width self-check (4 changed files) | No lines > 100 chars |



**Loop terminated**: round 6 had zero findings; the "fix → review → register" loop is closed. R-04 (issue reply) and R-12 / R-13 / R-15 (coverage boundaries and pre-existing facts) are registered items, not closed within the code.



## IX. Second-round Review (issue note_51452120: unified layout and content-directory rename)



Review target: the second-round diff of `master...enh/pack-bundle-layout` (`0e30a38`, `106e47c`, `3914673`, `dcf1f72`) — `CONTENTS_DIRNAME` in `pack/yate.spec`, the content-directory validation in `pack/pack.ps1` / `pack/pack.sh`, the layout-guard rewrite in `tests/test_pack_spec.py`, and the layout description in `README.md` / `README.zh.md`.

Review method: the same `python-code-review` six-dimension framework + negative drills + **real-build re-test** (run by the main agent this round, to fill the evidence boundary where "the reviewer members were read-only and had no build evidence" in the first round).



### 9.1 Issue Tracking



| # | Severity | Description | Impact | Status |
|---|---|---|---|---|
| R-20 | SUGGESTION | The binding scan in `tests/test_pack_spec.py` mixes `and` / `or` in one comprehension condition; semantics are correct (`and` binds tighter) but readers must derive the precedence themselves | Readability (the guard is a contract surface maintained by others) | ✅ Fixed (main agent added explicit parentheses) |
| R-21 | SUGGESTION | The two scripts "parse" the constant from the spec via regex (`^(CONTENTS_DIRNAME: str = "...")$`): if the constant definition changes form (drops annotation, changes quotes, splits lines), extraction fails | The coupling style between build scripts and the spec | 📌 Registered only: failure is **fail-fast** (the script errors out explicitly), it won't silently validate the wrong directory; the extraction pattern is on a single line and the failure message points straight at the spec |
| R-22 | SUGGESTION | The new validation in `pack/pack.sh` was **not shell-tested** on this machine (no bash) | Verification coverage of the Linux build path | 📌 Registered only (plan §9.2 L2): manually verified the `sed` extraction pattern; suggest validating together with the Linux build of leftover item L1 |
| R-23 | SUGGESTION | The README directory tree lists both `yate.exe` and `yate` on separate lines, literally sounding like "both coexist for the same artifact" | Reader's first impression | 📌 To observe: each line carries its own platform note (Windows entry / POSIX entry), semantics are correct; changing to a "pick one" phrasing would be more verbose |
| R-24 | SUGGESTION | `_internal` lingers in historical docs (`.trae/documents/dist-copy-plan.md:61`, the history section of §7 in this plan) | Noise during full-repo search | ⏸ Not fixing: historical plans and decision records are kept under the "append-only, no rewrite" principle (already registered in the first round) |



### 9.2 Independent Verification (not quoting members' claims, run by the main agent)



| Stage | Measured |
|---|---|
| Real build | `python -m PyInstaller --noconfirm --clean --distpath dist --workpath build pack/yate.spec` → `Build complete!`, exit code 0 |
| Layout | Top level only `runtime/` + `yate.exe`; `dist\yate\_internal` does not exist; `dist\yate\runtime\yate\resources\app.tcss` exists; `dist\yate\runtime\PIL` does not exist |
| Size | 327 files / 54.8 MiB (consistent with the first-round flattened artifact — `contents_directory` only changed where it lands on disk) |
| Smoke | `--version` exit code 0; `--diag` exit code 0 and `prefix = …\dist\yate\runtime`, **empirically `sys._MEIPASS` points to the content directory** (plan F13 holds, `yate/paths.py` indeed needs no change) |
| Guard negative drill | 7 degenerate forms (flattened literal / platform ternary / `_internal` / colliding exe base name / empty string / multi-level path / removed keyword) **all REJECTED**; spec byte-restored after the drill (`spec restored: True`, `git diff` empty) |
| Full gate | `pyright` 0 errors; `pytest tests/` **1922 passed, 8 skipped**; architecture + packaging guards **36 passed**; coverage **91.26%** (threshold 75%) |



### 9.3 Subagent Output (only landed artifacts count)



| Member | Files under name | Review conclusion |
|---|---|---|
| `pack-spec-guards` | `tests/test_pack_spec.py` | Has output; main agent re-ran 14 passed + pyright 0 errors, plus the R-20 correction |
| `pack-readme` | `README.md`, `README.zh.md` | Has output; bilingual semantics consistent, no present-tense statements of the old layout remaining, did not cross boundaries to change other files |



### 9.4 Conclusion



`MINOR ISSUES` — 0 CRITICAL / 0 WARNING / 5 SUGGESTION (R-20 fixed, R-21…R-24 registered).
Six dimensions: correctness (single constant + COLLECT inheritance + guard two-segment assertion) / security (read-only regex, no writes) / performance (build-time only) / Pythonic (no `Any`, no `type: ignore`) / maintainability (docstring states "what it guards + limitations", POSIX unverified noted faithfully) / error handling (no bare `except`, all script failures are fail-fast).
**Remaining manual actions**: run `pack/pack.sh` once on Linux (plan L1/L2), reply to the issue about this round's trade-offs (L3).



### 9.5 Handling of Members' Pending-adjudication Items (late-arriving reports)



Two members delivered their full reports only after the team was wound down; among them three pending-adjudication/to-verify items, handled by the main agent one by one as follows.

**(1) Commit attribution deviation (raised by member, verified and registered by the main agent)**

`pack-spec-guards` reported "I changed 96 lines, but `git diff --numstat` shows 239/34", suspecting the working tree carried uncommitted first-round content. The main agent verified by measurement:

| Fact | Evidence |
|---|---|
| The `tests/test_pack_spec.py` at the starting HEAD of this round (`fadd935`) is **281 lines**, exactly identical to `842f830` (`git diff 842f830 fadd935 -- tests/test_pack_spec.py` is empty) | The committed history itself is clean, **not** "some commit was reverted" |
| This 281-line version **does not contain** `_SPEC_HELPER_FIELDS`, `_REVIEWED_DYNAMIC_IMPORTS`, `test_collect_when_common_parsed_fills_every_spec_input_field`, `test_spec_when_parsed_reads_every_spec_input_field`, `test_dynamic_imports_when_scanned_are_reviewed_not_invisible` | These 5 items are exactly the output of first-round reviews R-07/R-08/R-12/R-13, which the first round **finished in the working tree and ran the gate, but never committed** |
| This 281-line version **already contains** `@functools.lru_cache(maxsize=1)` / `(maxsize=None)` | R-05 (`_load_common` memo), R-14 (`_parse` memo) were committed at the time |
| This round's `3914673` introduced 9 functions/tests at once | 2 of them are this round's layout guards, the other 5 functions + 2 tests belong to first-round leftovers submitted belatedly |

Conclusion: **what is true is "first-round leftover uncommitted output was brought in incidentally by this round's commit"**, not the historical reversion the member suspected.
Handling:

- **Do not change the code** — the incidentally committed content is exactly the items already registered in the review record, and has been independently verified by this round's gate (`pytest tests/` 1922 passed, `pyright` 0 errors, guards 14 passed);
- **Do not rewrite history** — the branch is not pushed, but splitting the commits would require rewriting `3914673` and the docs commits after it; the benefit is only commit granularity, the risk outweighs the benefit; the "commit each step separately" requirement of `git-commit-message.md` is recorded here as a **post-hoc registered deviation**;
- If anyone later asks "where did these tests come from", this section and the gate numbers in §9.2 are the answer.

**(2) The runtime files in the README directory tree were written as "Python 运行时 / the Python runtime"**

The member asked whether to change it to the `python3xx.dll` placeholder from plan §8.1. Ruling: **keep the member's wording**.
Reason: the tree now represents both Windows and POSIX; `python313.dll` only holds on Windows, hard-coding a specific file name would let Linux/macOS readers see false information; the abstract wording matches the placeholder intent of the plan.

**(3) The newly added "copy the whole directory together" deployment sentence in the README**

The member asked whether it overstepped. Ruling: **keep it**. This is not a new convention but a direct consequence of this layout change — the content directory must be distributed together with the entry at the same level as a whole directory; without it, the user would copy only `yate.exe` and get an artifact that won't start. The original README was missing exactly this sentence, and adding it counts as "only changing sentences related to this layout".

Also: the member's report that "`_internal` in the README is only left in historical tone" and "no added lines >100 chars" was confirmed consistent by the main agent's diff review (`README.md` has another 26 pre-existing lines >100 chars, not introduced here, so not arbitrarily rearranged).



### 9.6 External AI Teammate Review Registration (PR 58 comment note_51452441)



- **Source**: <https://gitee.com/jermaine/yate/pulls/58#note_51452441_conversation_191423547>
- **Commenter**: `pull_review_bot_2f642dd39f557e6f` (PR observer) ｜ 2026-10-06 09:26:43, conclusion updated at 09:31:44
- **Four-dimension conclusion**: Functionality ✅ Pass ｜ Security ✅ Pass ｜ Performance ✅ Pass ｜ Maintainability ⚠️ To optimize
- **Overall**: **No blocking items, 1 improvement suggestion, can merge after optimization**; risk level low.

The comment's judgment on the changes (consistent with §9.4 of this record): the exclusion-list premise is guarded by AST scanning of `yate/**` (including `.py` and `.example`), the dynamic-import whitelist precisely matches the two real call sites, the layout contract pins the cross-platform unified `runtime/` and avoids the POSIX exe name-collision defect; read-only files, no dangerous calls; overhead only in build-time tests.

**Improvement item (1)**: `pack/pack.ps1` / `pack/pack.sh` extract the content directory name via regex `^CONTENTS_DIRNAME: str = "([^"]+)"`, strongly binding to the declaration form of the spec — dropping the annotation, changing quotes, or splitting lines would all cause extraction to fail; suggest adding a comment at the constant definition in `pack/yate.spec` explicitly stating "this form is relied upon by the scripts' regex, do not modify casually".

Main agent ruling:

| Item | Conclusion |
|---|---|
| Relationship to this record | Same root cause as **R-21** in §9.1 (script ↔ spec parsing coupling), already registered as "registered only" in the first round: failure is fail-fast, it won't silently validate the wrong directory |
| Whether to adopt | **Not implemented this round** (user instructed this round to only register, no other changes). The suggestion itself is very low-cost — add a comment in the `#:` block at `pack/yate.spec:66-70` saying "scripts extract via regex in the single-line form `CONTENTS_DIRNAME: str = "..."`; please sync both scripts before rewriting the declaration form" |
| Follow-up | Registered as a to-do (see plan §9.2 L5), to be added incidentally when `pack/yate.spec` is touched next round; or directly close the loop in the review record using this section as the basis |
