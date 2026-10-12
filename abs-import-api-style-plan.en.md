# abs-import-api-style Master Plan (issue IKKS4C)


> Enhance - Packages must use absolute imports exclusively; audit other Python code conventions.

> This plan is the master outline; implementation details are split into `abs-import-api-style-plans/` (see §五).


## I. Goals and Non-Goals


### Goals


1. **Codify the rule**: Rewrite `../rules/python-coding-style.md` §1.3 from "absolute imports preferred… relative imports only used within subpackages" to "absolute imports used exclusively within packages", with positive/negative examples; add to §1.2 a naming clause "public members of the open API must not use an underscore prefix" (codifying topic 2).

2. **Remediation of existing code (topic 1)**: Convert all 72 relative imports in the `yate/` package and 94 relative imports in the `tools/` package to absolute imports (`tests/` already has 0, no remediation needed).

3. **Open API review (topic 2)**: Cross-check the three surfaces — leaf package `__init__.py` re-export surface / `services/extensions.py` ExtensionAPI surface / plugin manual `yate/docs/extensions.*.md` reference surface — to confirm no public member uses an underscore prefix; register exceptions item by item.

4. **Other convention review (topic 3)**: Spot-check 10+ modules against `../rules/python-coding-style.md`, fixing clear errors / outdated statements and low-cost alignment items; record disputed items as observations without acting.

5. **Architecture guard**: Add a relative-import interception test case to `tests/test_architecture.py` to prevent regressions.


### Non-Goals


- No full-repo alphabetical import cleanup (churn with no behavioral benefit; only align the import regions touched by this task).

- No changes to `tools/probes/**` (pyright exclude region, legacy one-off probes, no relative-import hits).

- No changes to `pack/*.spec` (PyInstaller specs are covered by the AST guard in `tests/test_pack_spec.py`, unrelated to import style).

- No renaming of any underscore-prefixed internal member (topic 2 review concluded zero remediation, see §三.2).

- No changes to existing imports in `tests/` (all already in absolute form).


## II. Investigation Facts List (file:line)


### Topic 1: Relative import distribution (`^\s*from\s+\.+` full scan)


- **`yate/` 72 hits, 46 files**:

  - `yate/editor_view/` 16 files 40 hits (forms `from . import theme` / `from .icons import ...` / `from .scrollbars import ...`), e.g. `yate/editor_view/editor.py:33-36`, `yate/editor_view/statusbar.py:28-30`, `yate/editor_view/explorer.py:26-29`, `yate/editor_view/theme.py:32,40,45` (multi-line parenthesized form), `yate/editor_view/welcome.py:17`;

  - `yate/editor_lsp/` 3 files 5 hits: `yate/editor_lsp/parsing.py:24`, `yate/editor_lsp/client.py:30`, `yate/editor_lsp/manager.py:32,33,41,42` (41-42 are explicit re-import form `from .parsing import _from_utf16 as _from_utf16`);

  - `yate/editor_term/` 2 files 6 hits: `yate/editor_term/__init__.py:13-16` (package root re-export), `yate/editor_term/emulator.py:26-27` (line 26 `as key_to_terminal` explicit re-import);

  - `yate/editor_sprites/` 25 files 25 hits: 24 sprite-data files under `chars/` each with 1 `from ._shared import SHARED` (e.g. `yate/editor_sprites/chars/star.py:7`), `yate/editor_sprites/characters.py:25` (multi-line `from .chars import (`).

- **`tools/` 94 hits, 37 files**: `tools/release/` (2 files), `tools/smoke_test/` (5 files) + `tools/smoke_test/scenarios/` (19 files), `tools/changelog/` (6 files), `tools/pack/` (5 files); cross-subpackage form `from .._util import repo_root` (5 hits such as `tools/pack/icon.py:23`), `from ..harness import ...` (all 18 scenario files).

- **`tests/` 0 hits**: full `^\s*(from\s+\.+|import\s+\.+)` scan finds nothing; `tests/conftest.py:37-41` and all tests use the absolute form `from yate.xxx import` / `from tools.xxx import`.

- **Runtime form evidence (feasibility of absolute imports)**: tools are always run from the repo root as `python -m tools.<pkg>` (`.workflow/test.yml:65`, `README.md:361-404`, `CHANGELOG.md:3`); pyproject `packages = ["yate"]` (`pyproject.toml:161`); tests already import tools by package absolute path (`tests/test_changelog_tool.py:19` and 18 other places).

- **Rule status quo**: `../rules/python-coding-style.md:55` (§1.3) "absolute imports preferred… relative imports only used within subpackages" — conflicts with the issue's "absolute imports exclusively", needs rewriting.


### Topic 2: Three-source cross-check of the open API


- **Source ① leaf package `__init__.py` re-export surface**: `yate/editor_core/__init__.py:24-31`, `yate/editor_lsp/__init__.py:33-40`, `yate/editor_syntax/__init__.py:42-54`, `yate/editor_term/__init__.py:18-26`, `yate/keymaps/__init__.py:25-33`, `yate/editor_syntax/ts_backend/__init__.py:28-36` — all members in `__all__` have **no underscore**; `yate/editor_sprites/__init__.py:10-12` explicitly does not re-export; `yate/__init__.py:15-17` only version metadata.

- **Source ② ExtensionAPI surface**: `yate/services/extensions.py:300-526` — `ExtensionAPI` public members (`app`/`buffer`/`doc`/`workspace`/`keymaps`/`lsp`/`highlight`/`syntax`/`sprites` attributes, `register_action`/`bind_key`/`command`/`register_command`/`message`/`shell`/`open_path`/`save`, `start_scope`/`end_scope`/`rollback_scope`) and the four bridges (`LspExtensionBridge`/`HighlightExtensionBridge`/`SyntaxExtensionBridge`/`SpriteExtensionBridge`) public methods all have **no underscore**; `_ctx`/`_lsp`/`_scope` etc. are private implementation, compliant.

- **Source ③ plugin manual reference surface**: `yate/docs/extensions.en.md` / `extensions.zh.md` `api.*` member tables (lines 208-273, 335-360, 490-492) — **all without underscore**.

- **Underscore member identification (expected exceptions)**:

  - `_TsPoint` / `_TsNode` (`yate/editor_syntax/ts_backend/backend.py`, R2 frozen whitelist `tests/test_architecture.py:104-108`): private structured types internal to leaf packages, not in `__all__`, not referenced by the manual → **not open API, keep underscore**;

  - `_from_utf16` / `_to_utf16` (`yate/editor_lsp/parsing.py`, re-imported within module via `yate/editor_lsp/manager.py:41-42`): in-package parsing helpers, manager not on the package-root `__all__` surface → **not open API, keep**;

  - `_WelcomeRow` (`yate/editor_view/welcome.py`, imported via `yate/editor_view/editor.py:36`): internal to L2 component, plugins forbidden from entering `editor_view` (R3) → **not open API, keep**.

- **Reverse check (no underscore but actually internal and mistakenly exposed)**: the public surface of objects reachable via `api.app` — `LspManager` (`yate/editor_lsp/manager.py:98-650`, `set_client_factory`/`register_server`/`states`/`diagnostics_for` etc. all public names), `TextBuffer` (`yate/editor_core/buffer.py:89-632`, private members like `_ensure_writable`/`_commit` all have underscore), `EditorSession` / registry — **no mistaken exposure**; the docstrings of `start_scope`/`end_scope`/`rollback_scope` already note the loader-driven semantics (`extensions.py:316-346`), intentionally public.

- **Conclusion: topic 2 requires zero code remediation**; the deliverable is rule codification (§1.2 new clause) + exception registration.


### Topic 3: Rule and code spot-check (10+ modules)


Spot-check coverage: `extensions.py`, `editor_syntax/__init__.py`, `editor_core/__init__.py`, `editor_lsp/{__init__,manager}.py`, `keymaps/__init__.py`, `keyproto/__init__.py`, `editor_term/__init__.py`, `editor_sprites/chars/_shared.py`, `editor_view/editor.py` (import region), `tools/smoke_test/harness.py`, `tools/changelog/model.py`, `tests/conftest.py`, `tests/test_architecture.py`, `pyproject.toml`.


Horizontal probe results:


- `Optional[` / `Union[` / `TypeVar(` / `Generic[` / `# type: ignore`: **0** across the whole repo (§3.2 / §3.5 / §4.2 compliant);

- Bare `except:`: **0** across the whole repo (§4.5 compliant);

- `from __future__ import annotations`: all 100+ modules in `yate/`, all in `tools/`, all in `tests/` (§4.1 compliant);

- `print(` debug output inside yate/: **0** (§4.6 compliant); print output from tools CLIs is tool-result output, not debug, outside the prohibited semantics.


Findings and disposition (fixes go to plan-c / plan-a; observations not acted on):


| # | Finding | Evidence | Disposition |
|---|---|---|---|
| 1 | §1.3 "relative imports only used within subpackages" conflicts with the issue's "absolute imports exclusively" | `../rules/python-coding-style.md:55` | **plan-c fix** (topic 1 codification) |
| 2 | §1.2 naming table "package \| `snake_case` (single underscore or no prefix)" is ambiguous | `../rules/python-coding-style.md:37` | **plan-c fix** to a clear statement |
| 3 | Missing a written clause "open API public members must not use underscore" (issue point 2) | same file §1.2 | **plan-c addition** (topic 2 codification) |
| 4 | `extensions.py` import-group alphabetical order violation (`editor_lsp.manager` ordered before `editor_lsp.client`) | `yate/services/extensions.py:42-43` | **plan-a quick fix** (file has no relative imports, but is import-region alignment subject matter) |
| 5 | `tools/smoke_test/harness.py:32-37` env injection before imports + `# noqa: E402` | same file (same pattern as `tests/conftest.py:35`) | **Observation**: existing convention to prevent python_lsp extension probe, rule not yet codified, record but do not change |
| 6 | `tests/test_smoke_cli.py:27` white-box imports private `_worse`/`_write_json` | same file | **Observation**: test white-box convention, do not touch |
| 7 | §1.3 "alphabetical within group" not strictly enforced repo-wide | common phenomenon across modules | **Observation**: no full-repo cleanup; only align import regions touched by this task |
| 8 | §1.2 TypeVar line already annotated "legacy, see §3.5" | `../rules/python-coding-style.md:44` | **Observation**: cross-reference already present, keep |


## III. Adjudication of the Three Topics


### 1. Absolute imports: convert all of `yate/` and `tools/` to absolute; `tests/` is inherently compliant


- **Ruling**: convert all relative imports in `yate/` (72 hits, 46 files) and `tools/` (94 hits, 37 files) to absolute imports; `tests/` is already compliant, leave unchanged.

- **Rationale**: the issue's original text says "packages must use absolute imports exclusively"; `yate/` is the published package (wheel), `tools/` is an in-repo package (`tools/__init__.py` exists, tests consume it via `from tools.xxx import`, CI runs it via `python -m tools.changelog`), both are "packages", and relative imports only exist in intra-package mutual references — exactly the form the issue wants to converge. After absolutizing, the import intent (`from yate.editor_view import theme`) is self-explanatory, and it unifies with tests/tools' existing absolute style for yate.

- **Guard**: plan-c adds `test_no_relative_imports` to `tests/test_architecture.py` (AST scan `ast.ImportFrom.level > 0`, scope `yate/` + `tests/` + `tools/`).


### 2. Open API public members: zero remediation, codify + register exceptions


- **Ruling**: three-source cross-check confirms the existing open API has no public member with an underscore (evidence in §二 topic 2); `_TsPoint` / `_TsNode` / `_from_utf16` / `_to_utf16` / `_WelcomeRow` are registered as exceptions "internal private, not open API", not renamed.

- **Rationale**: renaming yields no benefit — they are referenced by none of the three surfaces (`__all__`, ExtensionAPI, plugin manual); `_TsPoint`/`_TsNode` are also on the R2 frozen whitelist (changing them would require syncing architecture rules and guards, pure meaningless churn).

- **Codification**: add an "open API naming" clause to `python-coding-style.md` §1.2: open API members (leaf package re-export surface, `ExtensionAPI`/`ExtensionContext` surface, plugin manual reference surface) must not use an underscore prefix; private implementations must use an underscore; exceptions are registered within that clause.


### 3. Other conventions: two rule-text fixes + one code alignment, rest listed as observations


See §二 topic 3 table #1/#2/#3 (plan-c) and #4 (plan-a); #5–#8 are observations, not acted on.


## IV. Alternatives and Rejection Rationale


| Alternative | Content | Rejection Rationale |
|---|---|---|
| A1 Only change `yate/`, keep relative imports in `tools/` | issue only says "packages"; tools is not a pip artifact | Rejected: `tools/` is equally a package (tests import it absolutely, CI runs it via `-m`, pyright strict covers it), the rule's scope explicitly includes tools; partial change would let the guard test cover only half, re-drifting rule and code |
| A2 Keep rule exception "relative imports allowed within subpackages" | minimal change (no code touched) | Rejected: this is the status quo; the issue explicitly requires tightening to "exclusively"; and the `_Ts*` examples show the exception surface would keep growing, better to converge in one pass |
| A3 Use ruff/isort to automate repo-wide import sorting + absolutization | tooling saves effort | Rejected: introducing a new toolchain exceeds this issue's scope; `force_absolute`-type config would also reorder imports of untouched files, uncontrollable churn; manual changes + AST guard are sufficient |
| B1 Rename underscore members like `_from_utf16`/`_to_utf16` | literal execution of "public members no underscore" | Rejected: three-source check proves they are not open API (see §三.2); `_TsPoint`/`_TsNode` are on the R2 whitelist, renaming would require touching architecture rules and guards, zero benefit |
| C1 Full-repo alphabetical cleanup | incidentally enforce §1.3 alphabetical | Rejected: unrelated diff would drown this issue's semantic change; listed as observation |


## V. Sub-plans and Execution Waves


Changes touch ≥ 3 files (yate 47 + tools 37 + rules + tests), spanning the yate/tools/tests three domains → **large task**, split and persisted to `abs-import-api-style-plans/`:


```
abs-import-api-style-plans/

├── overview.md                                        # master outline: index + wave table + dependency graph

├── abs-import-api-style-yate-abs-import-plan-a.md     # wave-1: yate/ 72 hits to absolute (46+1 files)

├── abs-import-api-style-tools-abs-import-plan-b.md    # wave-1: tools/ 94 hits to absolute (37 files)

└── abs-import-api-style-rules-and-guards-plan-c.md    # wave-2: rule codification + architecture guard + review record

```


| Wave | Sub-plan | Exclusive files | Notes |
|---|---|---|---|
| wave-1 | plan-a ∥ plan-b (zero file overlap, parallelizable) | plan-a: `yate/**` (47 files); plan-b: `tools/**` (37 files) | pure import-form rewrite, zero behavioral change |
| wave-2 | plan-c (serial, depends on wave-1 all green) | `.trae/rules/python-coding-style.md`, `tests/test_architecture.py` | guard covers yate+tests+tools, must be added after both packages converted to avoid mid-process red |


```mermaid

flowchart LR

    A[wave-1<br/>plan-a: yate/ 72 hits to absolute] --> C[wave-2<br/>plan-c: rule codification + guard + record]

    B[wave-1<br/>plan-b: tools/ 94 hits to absolute] --> C

    C --> D[full gate<br/>pyright + pytest + architecture guard]

    style A fill:#bbdefb,color:#0d47a1

    style B fill:#bbdefb,color:#0d47a1

    style C fill:#c8e6c9,color:#1a5e20

    style D fill:#fff3e0,color:#e65100

```


## VI. Risk List and Rollback


| # | Risk | Mitigation | Rollback |
|---|---|---|---|
| 1 | Relative-to-absolute introduces circular import | The two resolve to fully equivalent results (same module object, same import graph), only spelling changes; double gate of pyright + pytest as backstop | revert the corresponding wave commit |
| 2 | tools run directly (non `-m`) causes absolute import failure | Proven whole-repo docs/CI use `python -m tools.<pkg>` form (`.workflow/test.yml:65`, `README.md:361-404`); plan-b acceptance command includes `-m` smoke test | revert plan-b commit |
| 3 | Guard false-positive (tests needing legit relative import in future) | No legitimate scenario exists: `tests/` is not an `__init__.py` package (no package semantics), `from .` under tests already raises ImportError; rule and guard are consistent | adjusting guard scope requires changing rule text first (two places in sync) |
| 4 | Rule text and guard drift (change rule, forget guard) | plan-c changes both in a single wave (same commit); guard docstring references rule clause number | revert together in same commit |
| 5 | wave-1 parallel rewrite collision | plan-a/plan-b file lists have zero intersection (`yate/**` vs `tools/**`), subagents dispatched in parallel per subagent-workflow | independently revert each, no mutual impact |


## VII. Final Acceptance Gate (closing execution)


```
.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

.venv\Scripts\python.exe -m pytest tests/ -q

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q

```


Pass criteria: pyright zero diagnostics; pytest all green (including new `test_no_relative_imports` and the existing 28 architecture guards).


## VIII. Execution Result Backfill (2026-10-11 closing)


### 8.1 Execution Log


| Stage | Executor | Result |
|---|---|---|
| wave-1 plan-a (`yate/**`) | plan-executor | 47 files 72 hits ✅ → `dd68645` |
| wave-1 plan-b (`tools/**`) | plan-executor (parallel with plan-a) | 37 files 94 hits ✅ → `b44dd86` |
| wave-2 plan-c (rules + guard) | plan-executor (serial) | rule codification + `test_no_relative_imports` ✅ → `6abd1db` |
| Review | code-review-expert | Conditional pass: no blocker/major; release condition SUGGESTION-1 (plan backfill, fulfilled in this section) |


### 8.2 Full Gate Measured (run by main agent, with exit codes)


| Gate | Result | Exit code |
|---|---|---|
| `pyright yate/ tests/ tools/` | 0 errors / 0 warnings / 0 informations | 0 |
| `pytest tests/ -q` (junitxml authoritative count) | **2124 tests / 0 errors / 0 failures / 9 skipped** | 0 |
| `pytest tests/test_architecture.py -q` | **29 passed** (28 existing + new guard) | 0 |
| coverage `--cov=yate --cov=tools --cov-fail-under=75` | **Total 81.00%** (threshold 75% passed) | 0 |
| coverage branch measure (review agent measured) | Total 91.55% | 0 |
| smoke `python -m tools.changelog check` | exit 0 (unreleased lag is pre-release normal) | 0 |
| smoke `python -m tools.pack icon --help` | normal usage output | 0 |
| Negative drill | exec agent: injected `from . import os` (paths.py) → `--noconftest` assertion red `[('yate/paths.py', 29)]` → restored green; review agent independently drilled a second time (temp file) red `[('yate/_tmp_guard_drill.py', 1)]` → green | interception effective |


Residual scan: relative-import regex across `yate/`, `tools/`, `tests/` three dirs — **0 hits** (pre-change 72 + 94 + 0).


### 8.3 Final Conclusions of the Three Topics


1. **Packages use absolute imports exclusively**: 166 existing-import remediations complete; rule §1.3 rewritten and codified; `test_no_relative_imports` guard (29 cases) intercepts regressions;

2. **Open API public members no underscore**: three-source cross-check shows **zero remediation** (leaf package `__all__`, ExtensionAPI surface, plugin manual all compliant); 6 underscore members identified as internal private and registered as exceptions in rule §1.2;

3. **Audit other conventions**: corrected 3 items (§1.3 clause body, §1.2 package-name line, extensions.py import order); 4 observations registered without action (master plan §二).


### 8.4 Deviation Record


- **Approval stage**: user explicitly declared unattended bypass; the user approval under plan-before-execute §二.3 is released via pre-authorization (process deviation, not content deviation);

- **wave-1 full pytest run consolidated**: dual exec agents in parallel; to avoid pytest concurrency interference (subagent-workflow §三.3), the full run was consolidated by the main agent after joining, run once;

- **Negative drill `--noconftest` adaptation**: conftest import chain blew up with ImportError (exit 4) before the assertion; switched to `--noconftest` to obtain assertion-level red (execution-method deviation, not design deviation);

- **plan-a grouping count typo fix**: editor_view actually 35 hits (plan wrote 40), editor_lsp actually 6 hits (wrote 5), total 72 unchanged;

- **pytest summary line not echoed**: a characteristic of this workspace's terminal environment; count obtained authoritatively via `--junitxml`.


### 8.5 Commit List (this branch, commit only, no push)


`199e3d0` docs(plan) → `dd68645` refactor(yate) → `b44dd86` refactor(tools) → `6abd1db` chore(rules) → `docs(plan)` this backfill.


### 8.6 Todo Registration (not silent omission)


- architecture-boundaries.md §六 use-case comparison table add a row (28 → 29) and sync the "28 cases" count: per plan-c §四.4c, deferred to the next time this file is touched.
