# 2026-10-17 Repository Structure / Layering / Module Organization Audit

- Branch: `enh/full-repo-audit` (worktree `../yate-full-repo-audit` @ `bdb74eb`)

- Scope: the entire repository (`yate/`, `tests/`, `tools/`, `pack/`, `typings/`, root-level configs and docs) across three dimensions — **project structure, layering dependencies, and module organization** — for confusion / unreasonable items

- Form: **read-only factual document** — records only findings, verification conclusions, and remediation suggestions; contains no fix schedule and no code changes (doc-conventions §二.1)

- Cross-references: same-day / adjacent audits [`2026-10-16-full-repo-audit.md`](2026-10-16-full-repo-audit.md), [`2026-10-16-repo-structure-audit.md`](2026-10-16-repo-structure-audit.md), [`2026-10-07-repo-architecture-audit.md`](2026-10-07-repo-architecture-audit.md); any prior conclusions already covered by the above records are cited rather than re-reported

- Evidence method: read-only probes run personally by the main agent (AST import graph + Tarjan strongly connected components + size / naming / signal scanning + doc path reference checks); all conclusions carry `file:line` and reproducible commands; sub-agents did not participate in the judgment phase of this round

## I. Baseline Gates (verified by main agent, worktree sandbox `.venv`)

| Gate | Command | Result |
|---|---|---|
| Type checking | `.venv\Scripts\python.exe -m pyright yate/ tests/ tools/` | 0 errors / 0 warnings / 0 informations, exit 0 |
| Architecture guard | `.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q` | 31 passed, exit 0 |
| Workspace | `git status --short` | clean (started with zero changes) |
| Code size | `splitlines()` metric | `yate/` 139 `.py` files / 33,174 lines; `tools/` 60 files / 12,729 lines; `tests/` 99 files |

## II. Structure Overview (measured)

| Location | Form | Files / Lines | Notes |
|---|---|---|---|
| `yate/` (root) | 16 single-file modules | 5,488 | L4 shell + L3 scheduling + L1 models + L0 leaf mixed flat layout (allowed by rules, see §一 dependency graph) |
| `yate/editor_view/` | 24 modules flat | 8,822 | 26.6% of `yate/`, largest sub-package |
| `yate/editor_core/` | 9 | 2,724 | |
| `yate/services/` | 10 + `extensions/` sub-package (7) | 4,067 | heterogeneous aggregation package |
| `yate/editor_lsp/` | 5 | 1,750 | |
| `yate/editor_term/` | 6 | 1,746 | |
| `yate/keymaps/` | 5 | 1,775 | **cross-layer package** (see S-1 for details) |
| `yate/flows/` | 11 | 2,234 | aligns one-to-one with the 10 modules enumerated in rule R11 |
| `yate/editor_syntax/` | 8 (+`ts_backend/` 3) | 2,207 | |
| `yate/editor_sprites/` | 29 (`chars/` 27 + `_shared`) | 1,421 | data modules, loaded by name |
| `yate/keyproto/` | 7 | 800 | |
| `yate/extensions/` | 2 `.py` + 9 `*.example` | 140 | bundled examples |
| `tests/` | 99 files **flat**, no sub-dirs | — | by-behavior-domain convention (`tests/README.md`) |
| `tools/` | 8 sub-packages (changelog/pack/probes/release/smoke_test+scenarios/translate/yxp+example) | 12,729 | clear structure, each package has a `__main__` entry |
| `pack/` | 7 files (2 spec + 3 scripts + `_common.py` + ico) | — | build-time only (see S-6 for details) |
| `typings/` | 1 stub (`pyperclip/__init__.pyi`) | — | bare directory, compliant |

## III. Findings by Dimension

Severity levels follow the pr-review convention: `[BLOCKER]` (red gate / hard architecture violation) / `[MAJOR]` (rule-convention gap, structural inconsistency) / `[MINOR]` (readability, maintainability, registry items) / `[INFO]` (records and items to verify). **No BLOCKER this round.**

### Dimension A: Layering and Dependency Direction

Dependency graph measured (AST parsing + longest-prefix resolution + Tarjan SCC, covering all 139 `yate/` modules):

**Only 3 upward edges** (see S-1, S-2); all others strictly downward; no unresolved internal imports.

- **[MAJOR] S-1 The layering registration of the `keymaps` package does not match actual dependencies (the L0 list in rule §一 does not hold)**

  - Rule §一 classifies `keymaps/base|vim|vsc` as **L0 leaves** and `keymaps/registry.py` as **L1**, and the L0 definition requires "does not import upper layers".

  - Measured counterexample: `yate/keymaps/base.py:17` at runtime does `from yate.session import EditorSession` (`yate.session` is L1), and `ActionContext.__init__` (`yate/keymaps/base.py:230,233`) directly holds and exposes `buffer` / `doc` (`:237-245`).

  - The implementer was aware and documented it in the docstring: `yate/registries.py:5-6` "…``keymaps.base`` itself imports :mod:`yate.session`"; the rule text was not synced.

  - The same package also spans two layers: `yate/keymaps/__init__.py:15` re-exports `keymaps.base` (L0), `:23` re-exports `keymaps.registry` (L1).

  - Impact: `import yate.keymaps` pulls in `yate.session` transitively; for new keymap modules there is no definite answer to "what may be depended on"; the rule §一 / §二 tables and the code no longer corroborate each other.

  - Suggestion (choose one, neither changes behavior): **(a) low-cost** — in §一 and §二 register `keymaps/` as a whole as L1 (`base`/`vim`/`vsc`/`registry` same layer), and note the L1 attribution of `ActionContext`/`KeyUi`; **(b) structural** — move `ActionContext` / `KeyUi` / `ActionFunc` / `ActionRunner` (`yate/keymaps/base.py:190-245`) out into an L1 module (`yate/registries.py` or new `yate/action_context.py`), leaving `keymaps/` with only `Keymap`/`KeyBinding`/key parsing (depending only on `editor_core`), so that the L0 list in §一 truly holds; sync §一, R2 description, and the `UI_FREE_FILES` guard surface.

- **[MAJOR] S-2 L2 → L3 upward edge not registered (`editor_view/statusbar.py`)**

  - Measured: `yate/editor_view/statusbar.py:29-30` `from yate.services.extensions import ExtensionLoader`, `from yate.services.extensions.bridges import UiExtensionBridge`.

  - The direct reference to the `bridges` sub-module is already frozen by `EXTENSION_SUBMODULE_FROZEN` (R14) in `tests/test_architecture.py`; but the **facade** `yate.services.extensions` sits at L3 in the §一 dependency graph, so being referenced by an L2 component is an upward edge, and the rule text (§一 dependency graph / R11 / R14) does not register this exception (R11 only constrains the L3 `flows/` → L2 `editor_view` direction and its frozen set).

  - Impact: low (behavior is correct, bridges are guard-locked); but the "dependencies only go downward" convention now has an unregistered gap, and future L2 components copying this upward L3 service access would have no basis.

  - Suggestion: **(a)** explicitly register in the §一 dependency graph and the R14 entry that "L2 status-class components may read the L3 extension facade (public names only)", and add a guard whitelist for it; **(b)** or instead have L3 inject the extension-segment data (callback / L1 data object) into statusbar, restoring strict downward flow.

- **[INFO] Package-root ⇄ sub-module import cycles exist systematically (6 packages)**

  - Counting only explicit internal imports, there are 3 cycles: `editor_core` ⇄ `search` (`yate/editor_core/search.py:8`), `editor_lsp` ⇄ `client` (`yate/editor_lsp/client.py:11`), `editor_syntax` ⇄ `engine` (`yate/editor_syntax/engine.py:6`).

  - After including "sub-module import implicitly pulls in the parent package `__init__`", **6 packages** form cycles in total: `editor_core` (4 nodes), `editor_syntax` (6), `services.extensions` (3), `editor_lsp` (2), `editor_term` (2), `keymaps` (2).

  - The cause is the combination of §三.5③ "leaf package `__init__` limited re-export" + "sub-modules use the package root as a springboard to import sibling sub-modules", which is an inherent side effect of that convention; `from pkg import submodule` has a sys.modules fallback, so it currently runs (pyright 0, 31 architecture cases green, measured).

  - Suggestion: no refactor needed (benefit/risk not worth it), but make this property explicit — annotate the import-order contract in each `editor_*/__init__.py` docstring, or add a guard case locking the existing whitelist of "package root and sub-module mutually referencing each other".

### Dimension B: Package and Module Organization

- **[MINOR] S-3 `editor_view/` 24 modules flat in a single layer, three kinds of responsibilities mixed**

  - Measured composition (`splitlines()`): widget class `editor` 631, `panes` 694, `terminal` 559, `explorer` 542, `completion` 417, `commandline` 405, `chrome` 294, `statusbar` 251, `welcome` 128, `scrollbars` 130; screen/overlay class `palette` 650, `diffview` 581, `find_replace` 517, `manual` 453, `screensaver` 340, `modals` 130; support layer `themes` 575, `diff_pane` 482, `highlighting` 416, `theme` 184, `icons` 179, `cells` 133, `theme_files` 102.

  - Suggestion: split into sub-packages by sub-domain (`widgets/` / `screens/` / `theme/` / `support/`). **Mind the blast radius**: the widget ids frozen by R9, the `yate/resources/*.tcss` selectors, the `paths.load_tcss` resource names, and the `UI_FROZEN_FILES` key paths (`flows/* → yate.editor_view.*`) need to be synced; this belongs to a separate initiative (big-module-split scale), not part of this round.

- **[MINOR] S-4 `services/` is a heterogeneous aggregation; the facade docstring does not cover actual members**

  - `yate/services/__init__.py:1` only declares "workspace tree, shell execution and extension loading", but the actual 10 modules also include `clipboard` / `fonts` / `trust` / `user_setup` / `events` / `idle_tracker` / `yxp`.

  - `yate/services/yxp.py` (705 lines, extension-package installer: read / validate / install-remove / list) and `services/extensions/` (R14 extension-mechanism domain) are in the same domain yet placed separately; the "not relocated" status of `services/events.py` / `user_setup.py` is explicitly endorsed by R14 ("non-extension-mechanism"), while `yxp.py` has no attribution note.

  - Suggestion: complete the responsibility list in `services/__init__.py` (one word per line), and explicitly register the attribution of `yxp.py` in R14 or §二 (either keep it in `services/` or move it into `services/extensions/`), writing one of the two into the rules.

- **[MINOR] S-5 Two `pack` namespaces coexist with different purposes**

  - Repo-root `pack/`: PyInstaller specs and packaging scripts (`yate.spec`, `yate-onefile.spec`, `pack.ps1/sh/bat`, build-time shared `_common.py`).

  - `tools/pack/`: `python -m tools.pack` (wiki bilingual generation 1495 lines, roster / icons / error codes).

  - Impact: only search and reading confusion (in docs, "pack directory / packaging tool" needs context to disambiguate).

  - Suggestion: rename `tools/pack/` (e.g. `tools/pack_assets/` or `tools/wiki/`) and have the two docstrings cross-reference their division of labor; renaming requires a one-time sync of the `python -m tools.pack` references, CI, and docs.

### Dimension C: Documentation and Implementation Consistency

- **[MINOR] S-6 The coverage table in `tests/README.md` contains dead paths and is incomplete**

  - Dead reference 1: `tests/README.md:6,22` still mentions `overlays.py` (renamed to `yate/flows/overlay_flows.py` on 2026-10-07; measured that `yate/flows/` has no `overlays.py`).

  - Dead reference 2: `tests/README.md:26` still mentions `yate/services/extensions.py` (sub-packaged by R14 on 2026-10-13; the probe measured this path does not exist; the extant `yate/services/extensions/` directory exists).

  - Incomplete: the table only lists 7 root modules; measured that among the 139 `yate/` modules, **92** have no same-named `tests/test_<name>.py` (most of `editor_view/*`, 9 of `editor_core/*`, 6 of `editor_term/*`, 4 of `editor_lsp/*`, etc. are unregistered).

  - Suggestion: fix the two dead paths; change the coverage table to a "convention + spot-check" wording (the README already declares the by-behavior-domain convention, and per-module registration costs more than it benefits), or add registration by package.

- **[MINOR] S-7 `editor_view/theme.py` facade re-export conflicts with the §三.5② convention, and the exception is unregistered**

  - §三.5② stipulates "UI / service packages **must not** re-export", and per §三.5③ the location for noting exceptions is "each package's `__init__.py` docstring" (the guard `test_leaf_package_reexports_carry_exception_note` only covers leaf packages).

  - Measured: `yate/editor_view/theme.py:14` docstring states it re-exports, and `:32/:41/:46` re-export symbols from `cells` / `theme_files` / `themes` respectively; the exception is endorsed by the big-module-split wave-d record in §三.7, but `yate/editor_view/__init__.py` does not declare this exception, nor is it registered in §三.5②.

  - Suggestion: explicitly register `editor_view/theme.py` (facade re-export exception) in §三.5② or §三.7, handling it with the same convention as `keymaps/__init__.py`, to avoid it later being judged as a regression by guards / review.

- **[MINOR] S-8 `yate/dist_meta.py` actual layer is unregistered (dual gap in the L0 list and the guard surface)**

  - Measured: 53 lines, stdlib-only (`re` + `importlib.metadata`), consumed at runtime by `yate/diagnostics.py:24` and at build time by `pack/_common.py:169-170` via `importlib.import_module("yate.dist_meta")` — its actual layer is L0.

  - But neither the L0 list in §一 nor the guard surface `UI_FREE_FILES` (`session.py`/`registries.py`/`config.py`/`yaterc.py`/`yaterc_options.py`) registers it, so there is no reference when adding a similar new L0 single file.

  - Suggestion: add `dist_meta.py` to the L0 row in §一; if its UI-free semantics are confirmed, also add it to `UI_FREE_FILES`.

### Dimension D: Size and Single Responsibility

- **[MINOR] S-9 `yate/editor.py` 1024 lines (exemption on record, already registered as the next big-module-split candidate)**

  - Measured composition: construction factory + `:set` setter + command dispatch + explorer section + the only L3 App-capability dispatch (`self.app` measured to exist only in this file across the whole repo, 12 occurrences); rule §三.7 already registers this candidate.

  - Suggestion: continue the existing plan, prioritizing moving out the explorer section and the `:set` setter; the "capability injection" part in §四 (holding `App[None]` and dispatch via semantic Callable) should stay in `editor.py` and not follow the split.

- **[INFO] Zero drift on the threshold front**: exactly 5 files >800 lines in `yate/` + `tools/` + `pack/` — `yate/editor.py` 1024, `yate/editor_core/buffer.py` 1069, `yate/editor_syntax/langdefs.py` 813, `yate/keymaps/vim.py` 1184, `tools/pack/wiki.py` 1495, each matching the `SIZE_EXEMPT_FILES` and §三.7 lists item by item.

### Dimension E: Test and Tool Layout

- **[INFO] S-10 `tests/` 99 files flat with no sub-directories**

  - Distribution: `app_*` 12, `smoke_*` 4, `pack_*` 4, `editor_*`/`extension_*`/`theme_*` 3 each, the remaining ~50 are single-domain single files.

  - `tests/README.md` already declares the convention of "by behavior domain rather than module one-to-one", which is a **documented organization approach**, not a defect.

  - Optional suggestion: split by domain into sub-directories (`ui/`, `core/`, `tools/`), requiring sync of `testpaths` in `pyproject.toml`, CI, and packaging-script references; limited benefit, register but do not initiate.

- **[INFO] `tools/` has a clear structure**: 8 tools each form their own package (`__init__` + `__main__` + `cli.py` + domain modules), smoke scenarios are split by functional domain into `tools/smoke_test/scenarios/` (21 modules); `tools/probes/` has 2 dev-time probes, already excluded by the pyright `exclude` in `pyproject.toml` (`tools/probes/**`), which is an existing design.

### Dimension F: Packaging and Resource Layout

- **[INFO] S-11 `yate/resources/`, `yate/docs/` are namespace directories without `__init__.py` (pending packaging acceptance confirmation)**

  - Read at runtime via `importlib.resources.files("yate.resources")` (`yate/paths.py:76`, `yate/editor_view/manual.py:69`); measured usable in dev state (full test suite green).

  - The comment in `pyproject.toml:166-172` states that hatchling will automatically include non-Python files within the package (`resources/*.tcss`, `resources/manual.*.md`, `docs/*.md`, `extensions/*.example`).

  - **The wheel contents were not measured this time** (hatchling is not installed in the worktree; `pip show hatchling` returned not installed), so it is only registered as a to-verify item: during packaging acceptance, confirm the wheel contains the above resource files; if missing, explicitly declare them in `[tool.hatch.build.targets.wheel]`.

- **[INFO] The dual documentation tracks are documented and not a defect**: the division of labor and authority between `yate/docs/*.md` (off-site authority, 4 bilingual pairs) and `yate/resources/manual.*.md`/`changelog.*.md` (in-app authority) are clearly written in `yate/docs/README.md`; the `resources` side is needed for runtime rendering → keep the status quo.

### Dimension G: Structural Discipline Checks (all measured passing, zero violations)

| Check | Measured Result |
|---|---|
| R1 only `cli.py` imports `yate.app` | within `yate/` only `yate/cli.py` (`tools/`, `tests/` are outside R1's interception surface) |
| R2 Protocol whitelist | exactly 4: `editor_syntax/engine.py:33 SyntaxBackend`, `ts_backend/backend.py:93,98 _TsPoint/_TsNode`, `editor_view/editor.py:50 PaneRegistry` |
| R6 no `TYPE_CHECKING` | 0 (the 2 hits are both assertion strings inside guard tests) |
| Naming guard | 0 violations (AST precise scan of `*Feature`/`*Host`/`*Ops`/`*Delegate`/`*Controller`; `PaneHost` is on the whitelist) |
| Absolute imports | 0 relative imports (`yate/`, `tools/`, `tests/`) |
| R12 log channel | `self.log`/`self.app.log` hit 2 places, both comments/docstrings (`yate/app.py:186-190` comment, `yate/keyproto/driver_windows.py:114` docstring) |
| Capability injection | `self.app` only in `yate/editor.py` (12 places); `*Flows` modules have zero App handles |
| Orphan modules | **none** (the only one not imported internally by `yate/` is `yate/extensions/python_lsp.py`, loaded by the extension loader by path, consistent with the plugin model) |
| Package-root laziness | `editor_view/__init__.py`, `services/__init__.py` explicitly state "deliberately not re-exported"; leaf-package re-exports (`editor_core`, `keymaps`) carry the §三.5③ exception note |
| Size threshold | the 5 files >800 lines match the exemption list item by item (see Dimension D) |

## IV. Disposition Summary

| Level | ID | Topic | Attribution Layer | Suggestion Type |
|---|---|---|---|---|
| MAJOR | S-1 | `keymaps` layering registration does not match actual dependencies | rule §一/§二 + code (choose one) | rule sync (a) / structural governance (b) |
| MAJOR | S-2 | L2 → L3 extension facade upward edge unregistered | rule §一/R14 + code (choose one) | rule registration (a) / injection refactor (b) |
| MINOR | S-3 | `editor_view/` flat with no sub-domain grouping | code structure | separate initiative |
| MINOR | S-4 | `services/` heterogeneous aggregation + facade docstring not covering | docs + rule R14 | doc sync + attribution registration |
| MINOR | S-5 | repo-root `pack/` and `tools/pack/` same name different thing | directory naming | rename (requires cascading references) |
| MINOR | S-6 | `tests/README.md` dead paths + incomplete coverage | docs | doc fix |
| MINOR | S-7 | `editor_view/theme.py` facade exception unregistered | rule §三.5/§三.7 | rule registration |
| MINOR | S-8 | `dist_meta.py` L0 layer unregistered | rule §一 + guard surface | rule/guard sync |
| MINOR | S-9 | `editor.py` 1024 lines mixed responsibilities | code structure | existing split candidate (registered) |
| INFO | 6-package cycles / S-10 / S-11 | import cycles, flat tests, resource namespace directories | — | record / to-verify |

**Note to fix implementers**: S-1, S-2, S-7, S-8 are all "rule text inconsistent with implementation" or "unregistered exceptions", and belong to **convention governance** rather than defect fixes; S-3, S-5, S-9 involve multi-file cascading (guard surface, tcss resource names, CLI references), and before implementation must be initiated per `plan-before-execute.md` with an exclusive file list. **This audit changed no product code.**

> **2026-10-17 Disposition Update (fix plan landed)**: The findings in §四 of this record have been executed per
>
> [`../documents/repo-structure-layering-audit-review-fixes-plan.md`](../documents/repo-structure-layering-audit-review-fixes-plan.md)
>
> (the master plan and sub-plans a–f are in
>
> [`../documents/repo-structure-layering-audit-review-fixes-plans/overview.md`](../documents/repo-structure-layering-audit-review-fixes-plans/overview.md))
>
> and executed to completion:
>
> - **S-1 fixed (clean layer split)**: key notation sunk to L0 single file `yate/keymaps/keys.py`, the rest of `keymaps/` (`base`/`vim`/`vsc`/`registry`/`__init__`) converged to L1, and the L0 consumer `yate/keyproto/legacy.py` now takes notation from `keys.py` — after the split there are **zero L0→L1 edges repo-wide**, requiring no L0 exception (commits `c525d70` / `a4e9bf0`);
>
> - **S-2 registered and frozen**: `editor_view/statusbar.py` (L2) → `yate.services.extensions` (including the frozen `.bridges`) is the **only** upward edge repo-wide after the split, written into rule §一 / R14, and frozen by the new guard `test_no_unregistered_upward_imports` (commits `e13cce3` / `a812261`);
>
> - **S-6 / S-7 / S-8 / S-4 fixed**: dead paths and coverage-table wording in `tests/README.md` (`846e5ed`); `editor_view/theme.py` facade exception, `dist_meta.py` layer and guard surface, `services/yxp.py` attribution (`e13cce3`); `services/` facade docstring member list (`f80727b`);
>
> - **S-11 closed**: isolated wheel build measured — `yate/resources/` 25 items, `yate/docs/` 9 items, `yate/extensions/` 12 items, 215 total entries, exit code 0, the `pyproject.toml` declaration holds;
>
> - **Still separate initiatives**: S-3 (`editor_view/` sub-domain split), S-5 (`tools/pack` rename), S-9 (`editor.py` split), S-10 (`tests/` flat).
>
> Final gate state (run by main agent personally): `pyright yate/ tests/ tools/` 0/0/0 (exit 0); architecture guard **32 passed** (exit 0); full `pytest tests/ -q --cov --cov-fail-under=75` **91.92%** (exit 0); measured upward edges **2** (statusbar ×2).

## V. Fix Suggestions (grouped by cost; this record contains no schedule)

1. **Zero behavioral risk, directly syncable rule/doc fixes**: S-1(a), S-2(a), S-7, S-8 (§一/§二/§三/guard-surface text), S-6 (the two dead paths in `tests/README.md`), S-4 first half (`services/__init__.py` docstring responsibility list).

2. **Structural adjustments that require initiation**: S-1(b) (move `ActionContext`/`KeyUi` out of `keymaps`), S-2(b) (change extension-segment data to injection), S-3 (`editor_view` sub-domain split), S-5 (`tools/pack` rename), S-9(cont.) (`editor.py` split).

3. **Register for observation, take no action**: 6-package import cycles (document the nature or add a guard whitelist), `tests/` flat, `tools/probes/` layout, S-11 (measure wheel resources at packaging acceptance).

4. **Fix initiation format**: if to be landed, per doc-conventions §二.2 create a separate `../documents/repo-structure-layering-audit-review-fixes-plan.md` (cross-linked with this record), spelling out the exclusive file list and acceptance commands per item; this record remains a read-only factual document.

## VI. Reproduction Notes (read-only probes)

The conclusions of this round were produced by a one-off probe; the probe script was placed in an out-of-repo temp directory and not committed (misc-rules §二).

Key metrics can be reproduced with the following minimal snippets (`yate/` is the base directory, run with `.venv\Scripts\python.exe`):

```python

# 1) 体量：splitlines() 口径（守卫同源）

import pathlib

for p in sorted(pathlib.Path("yate").rglob("*.py")):

    n = len(p.read_text(encoding="utf-8").splitlines())

    if n > 600:

        print(n, p.as_posix())



# 2) 向上连线：AST 取内部导入 → 最长前缀解析 → 比对分层表（L0<L1<L2<L3<L4）

#    本轮实测输出：keymaps/base → session；editor_view/statusbar → services.extensions(.bridges)

#    （另有 keymaps/__init__ → keymaps.registry，为"单包跨两层"口径项，并入 S-1）



# 3) 导入环：对内部导入图（含子模块导入隐含拉起父包 __init__）跑 Tarjan SCC

#    本轮实测：6 个包成环（editor_core / editor_syntax / editor_lsp / editor_term /

#    keymaps / services.extensions），环内边均为"包根 re-export ⇄ 子模块导入"

```

Remaining mechanical check commands (directly executable):

```powershell

git ls-files "*.pyc" | Measure-Object -Line                       # 已跟踪 pyc：0

git --no-pager status --short                                     # 工作区干净

```
