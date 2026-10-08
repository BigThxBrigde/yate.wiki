# Full Repository Architecture and Structure Audit (repo architecture audit) — 2026-10-07



> Scope: overall repository architecture, project structure clarity, extensibility, soundness, and normativeness (the five dimensions specified by the user).

> Method: 3 read-only exploration subagents audited partitioned regions in parallel (yate root module / yate subpackages / tests·tools·pack·docs·CI),

> the main agent independently re-verified every major conclusion line by line (import scanning, line-count measurement, CI config grep, docstring original-text comparison).

> Relationship to prior reviews: complements [2026-09-26-full-project-review.md](2026-09-26-full-project-review.md)

> (6 code-level recommendations) and [2026-10-03-python-code-review.md](2026-10-03-python-code-review.md)

> (83 style/defect items) — this round focuses on the **architecture and structure** dimension and does not repeat their code-level findings; overlapping items were cross-checked and annotated line by line in §5. This record is a read-only factual document (doc-conventions §2.1) and contains no remediation schedule.

>

> **Fix-round calibration addendum (2026-10-07, measured during solution research; see

> [repo-audit-fixes-plan.md](../documents/repo-audit-fixes-plan.md) §1)**:

> ① A5-② is half outdated — `tools.changelog check --require-zh` already existed at the time, only CI had not enabled it;

> ② the session.py half of A3 is a **false positive** (`editor_core` / `services.*` are both on the rule §1 L0 list,

> the "L0-only" docstring holds; only the registries.py half is genuine); ③ the quick-look #5 commit `55e1055`

> referenced by A13 is actually a ConPTY handle fix, unrelated to this item (half-registered confirmation was not mechanized, but has been landed per the plan);

> ④ line counts keep drifting: regex_backend 1225 / vim.py 1107 / diffview 1035; ⑤ A2's "three underscore

> private modules" are actually two (`windows_driver` has no underscore — a slip of the pen). Disposition: A1–A11, A13–A18,

> A20 fixed (branch `ref/repo-audit-fixes`, gate measurements in plan §11), A12 / A19 registered as not-to-fix.



---



## 1. Overall Conclusion



**Pass (0 Critical / 8 Major / 9 Minor / 3 Suggestion)**, overall score 8.5/10.



yate's architectural discipline is first-tier among projects of comparable size: the L4→L0 dependency direction was verified file-by-file via import inspection with **zero violations**, and is protected against regression by 22 AST architecture guard tests (`tests/test_architecture.py`); all 17 `editor_view` modules have not a single upward import; the registries are a clean function table where built-in capabilities and plugins go through the same registration channel; `tools/` is a systematic tool suite with a unified `python -m tools.<pkg>` entry point rather than a pile of scripts. The main problems cluster around **divergence between rules and implementation** (three layer-level docstring declarations are inaccurate, 5 subpackages' `__init__` re-exports coexist with the "lazy" rule as two parallel practices) and **engineering breakpoints** (no pyright strict CI step, bilingual CHANGELOG Chinese-coverage gap, 26 lines of manual duplication in the dev/ts dependency groups, one 5222-line giant test file).



## 2. Layering Status Diagram (measured import relationships)



```mermaid

flowchart TD

    subgraph L4["L4 外壳"]

        app["app.py 306 行<br/>YateApp（薄外壳）"]

        cli["cli.py 唯一入口"]

    end

    subgraph L3["L3 调度"]

        editor["editor.py 907 行<br/>Editor（App 句柄唯一持有者）"]

        tables["actions.py / commands.py<br/>（内置表，由 L4 装载）"]

        flows["8 个流程模块平铺根目录<br/>document/prompt/window/shell/extension_flows<br/>+ completion / overlays / lsp_sync"]

    end

    subgraph L2["L2 组件"]

        edv["editor_view/* 17 模块<br/>约 6695 行"]

    end

    subgraph L1["L1 会话与模型"]

        session["session.py（窗格树模型）"]

        reg["registries.py"]

        km["keymaps/registry.py"]

    end

    subgraph L0["L0 叶子"]

        core["editor_core / editor_lsp /<br/>editor_syntax / editor_term"]

        misc["config / logs / paths /<br/>keyproto / editor_sprites / services"]

    end

    app --> editor

    cli --> app

    editor --> flows

    editor --> edv

    editor --> session

    tables --> editor

    flows --> edv

    flows --> session

    edv --> core

    edv --> session

    reg -.->|"声明失真：实际依赖<br/>keymaps.base（A3）"| km

    km --> session

    session --> core

    style reg fill:#fff3e0,color:#e65100

```



Hard rules that measured fully green: R1 (only `cli.py` imports `yate.app`), R3 (`editor_view` has zero upward imports), R4 (keymaps/services/keyproto/editor_sprites do not depend on editor_view), R5 (`editor.py` does not import the built-in tables), R6 (0 occurrences of `TYPE_CHECKING` across the repo), R7 (shell loads the built-in tables), R10/R12/R13 sampled and passed. **The divergences between this diagram and `architecture-boundaries.md` are all listed in §4.**



## 3. Five-Dimension Review Conclusions



### 3.1 Overall Architecture — Excellent



- Dependency direction is correct and explicitly protected by design: `actions.py:15` / `commands.py:13` depend unidirectionally on `yate.editor`, `editor.py` does not import back, and the loading closure is established by `app.py:162-165` (with a matching comment at `editor.py:103-104`) — a textbook anti-cyclic solution.

- L4 is extremely thin: `app.py` is only 306 lines, and its docstring declares "owns the Textual lifecycle ... and nothing else" (`app.py:3-7`); all editing operations are delegated to `self.editor.*`.

- L0 is genuinely stdlib-only: `logs.py` lazily loads textual inside the `create_devtools_bridge` factory (`logs.py:26-56`), ensuring the `--help` path does not pull in the TUI stack.

- The pane-tree model (`Leaf`/`Split`/`ViewState`) lives in L1 as pure functions; the UI layer only consumes it and does not re-export it (guarded by architecture test case 13).



### 3.2 Project Structure Clarity — Good (root-level flat layout is the main deduction)



- Strengths: `ls yate/` shows 23 top-level `.py` files that double as a layering manifest; subpackage boundaries are self-described by docstrings (e.g. `editor_sprites/__init__.py:3-4` "no Textual/rich/UI imports, no I/O, no state", verified true); single entry point for resources (all 15 `.tcss` loaded via `paths.load_tcss`, with file headers reverse-annotating the consumer).

- Deduction: 8 L3 flow modules are flat-mixed in the same layer with L4/L1/L0 files, and use two naming schemes (`*_flows.py` vs `completion.py`/`overlays.py`/`lsp_sync.py`), see A10 and §6 structure suggestions.

- Deduction: user docs have two accumulation points (`yate/docs/` and `yate/resources/manual.*.md`), with unwritten responsibility boundaries and overlapping theme-template sections (A16).



### 3.3 Extensibility — Above Average (unified plugin channel, but narrow capability surface)



- Strength: adding an action / `:` command requires only one registration line in `populate()` (`actions.py:36-40` pattern); extensions obtain, via `ExtensionContext`, the **exact same** registry as built-ins (`editor.py:385-386`), with no dual track.

- Strength: the plugin loading mechanism is mature — failures do not crash the host, dedup by resolved path, half-initialized modules are cleared from `sys.modules` (`services/extensions.py:481-523`), and there is a workspace-trust gate (`:627-633`); highlight registration is dual-track declarative + tree-sitter, with 7 `.py.example` templates.

- Deduction: the plugin API has only setup/teardown hooks — no event subscription (document save / mode switch / diagnostic update), no UI contribution point; `api.app` being directly exposed is the only escape hatch (`extensions.py:294-297` self-annotates "advanced use"), which amounts to admitting insufficient encapsulation (A12).

- Deduction: the friction of wiring a new L3 flow module concentrates in `editor.py` (30 class-attribute declarations + manual injection of `OverlayFlows` 16 params, `DocumentFlows` 12 params, `editor.py:220-290`), with no documented integration steps (A18).



### 3.4 Soundness — Good (file size is the main deviation)



- Strength: `Editor.__init__` is reduced to 5 build steps (module-level factories `_build_models` / `_build_widgets` / `_build_pane_stack` / `_build_key_ui`, `editor.py:74-308`), with inline comments explaining the causal build order — this is the post-fix state of review #5 "editor.py assembly overload" from 2026-09-26, a high-quality closure.

- Strength: the 162 plan docs under `.trae/documents/` are 100% compliant with `doc-conventions.md` naming (0 underscores, sub-plan directories uniformly use `overview.md` as the master document), the largest single doc at 70.45 KB is far below the 1 MB split red line.

- Deduction: 8 files exceed 800 lines (measured including blank lines): `regex_backend.py` 1097, `vim.py` 1013, `config.py` 924, `editor.py` 907, `diffview.py` 901, `buffer.py` 871, `emulator.py` 856, `editor_lsp/manager.py` 818; the rules side has no exemption list or split criteria, so the threshold is a no-op (A11).



### 3.5 Normativeness — Excellent (code) / Medium (engineering breakpoints)



- Strength: of 14 sampled root modules, 100% have module docstrings, `from __future__ import annotations`, and complete type annotations; logs uniformly use tracing lazy `%` formatting; no scattered `print` (only the legitimate output sites of cli/diagnostics/logs).

- Strength: the test isolation system is complete — the autouse `isolated_home` fixture redirects HOME (`tests/conftest.py:44-63`), process-level `YATE_PYTHON_LSP=off`, and shared helpers (`wait_until` / `make_key_ui` etc., `conftest.py:66-124`).

- Strength: the dual `pack/` specs share logic sunk into `_common.py` with 560 lines of AST guard tests; `typings/pyperclip` local stub is self-documenting.

- Deduction: a pyright strict zero-diagnostic gate is a written merge gate (`pyproject.toml:97-99`), yet **neither** the GitHub nor the Gitee pipeline has a pyright step (A4); the bilingual CHANGELOG has a Chinese-coverage gap (A5); the dev/ts dependency groups are manually duplicated (A6).



## 4. Issue List (independently re-verified by the main agent as genuine)



### Major



| # | Issue | Evidence (re-verified) | Suggested Fix |
|---|---|---|---|
| A1 | 5 subpackages' `__init__.py` re-export, coexisting as two parallel practices with the rule "package `__init__` stays lazy, does not re-export"; and the re-exports are already consumed by core code, making the rule effectively void | `editor_core/__init__.py:12-18`, `editor_lsp/__init__.py:18-26`, `editor_syntax/__init__.py:25-35`, `editor_term/__init__.py:9-11`, `keymaps/__init__.py:11-19` have `from ... import` + `__all__`; consumers include `services/extensions.py:41,48`, `editor_view/statusbar.py:19-20`; whereas `editor_view/__init__.py:23-26`, `services/__init__.py:3-7` explicitly do not re-export. `editor_lsp`'s re-export causes `import yate.editor_lsp` to immediately load the 818-line `manager.py`, failing to achieve the lazy goal | Pick one and **write it into `architecture-boundaries.md` §3.5**: (a) ban outright — change `services/extensions.py:41,48` etc. to submodule-path imports; (b) acknowledge "pure leaf packages may re-export as the public API surface, UI/service packages are forbidden" as a written exception, and annotate it in the 5 `__init__.py` files. The current "half-enforced" state is the most damaging |
| A2 | keyproto's layer declaration contradicts its implementation: it claims to be L0 and only allowed to depend on `keymaps.base`, but actually imports `yate.logs` and private textual APIs | Declaration at `keyproto/__init__.py:16-17` ("must not import any other yate module except `yate.keymaps.base`"); violations at `keyproto/driver_windows.py:55` (`from yate.logs import tracing`) and `:33-36` (`textual._xterm_parser` / `textual.drivers._writer_thread` / `windows_driver` three underscore private modules with no stability guarantee) | ① Resolve the `yate.logs` dependency one of two ways: exempt it in `__init__.py` with a stated reason (trace logger has no side effects), or switch to stdlib `logging.getLogger`; ② concentrate textual private-API usage into one thin adapter module and centrally record the minimum required Textual version, add a pinned-version import smoke test to CI to surface breakage on upgrade |
| A3 | Layer docstring declarations are inaccurate (registries / session, two places), with the rule doc and code misleading each other | `registries.py:5-6` claims "live in their own leaf module (below `keymaps` ...)", but `registries.py:19` does `from yate.keymaps.base import ActionContext`, while `keymaps/base.py:17` in turn imports `yate.session` — registries is actually **above** keymaps; `session.py:16` claims the pane model "is L1 state with L0-only dependencies", but `session.py:31-34` imports `yate.editor_core` and `yate.services.workspace` (neither on the L0 list) | ① Sink `ActionContext` (data-class only) into a true leaf module (e.g. merge into `session.py` or create `yate.action_context`), with both keymaps.base and registries importing from there; ② or, lowest cost: fix the two docstrings to describe the layers truthfully (declaration is inaccurate, not a runtime risk, hence major not blocker). After fixing, sync the L1 list description in `architecture-boundaries.md` §1 |
| A4 | The pyright strict zero-diagnostic gate has no CI step at all, relying entirely on the merger's local discipline | `pyproject.toml:97-99` comment claims strict zero-diagnostic is the merge bar; `.github/workflows/test.yml` and `.workflow/test.yml` steps are all changelog gate → install → pytest+cov, grep for `pyright` returns zero hits | Add a lint job to `test.yml` (`pip install pyright && pyright`); the Gitee side may keep GitHub-only execution due to build-machine limits; this is a low-cost, high-value item that puts an already-written gate into the pipeline |
| A5 | `CHANGELOG.zh.md` has many untranslated `[缺中文]` (missing Chinese) entries, including released-version sections; the zh_overrides coverage mechanism has not kept up with new commits | `CHANGELOG.zh.md:10-135` (unreleased + v0.2.9 sections) has nearly every line as English original + `[缺中文]` placeholder, 40+ grep hits; `tools/changelog/zh_overrides.json` (34.89 KB) overrides are stale; the changelog CI gate only validates structure, not Chinese coverage | ① Backfill zh_overrides to clear the backlog; ② Add an optional `--require-zh` gate to `python -m tools.changelog check` (mandatory for released-tag sections, warning for unreleased), blocking on missing translations before release |
| A6 | `pyproject.toml` dev and ts dependency groups manually duplicate 26 tree-sitter entries; the only sync mechanism is a one-line comment | `pyproject.toml:24-53` (dev) and `:57-88` (ts) repeat line by line; `:28` comment "# keep in sync with the ts group below"; when the ts group bumps a version but dev misses it, `.[dev]`'s strict type-checking and the ts backend will drift | Migrate to PEP 735 `[dependency-groups]` (`dev = [{include-group = "ts"}, "pyright", ...]`, pip 25.1+/hatchling supported), or add an AST/regex guard test like `test_pack_spec.py` asserting the two groups stay consistent |
| A7 | `tests/test_app_textual.py` is a 5222-line (205.76 KB) giant test file, 3× the second largest (`test_vim_keymap.py`, 1663 lines); another 7 test files are ≥1000 lines | Measured via `(Get-Content).Count`: 5222 lines; across tests/ there are also test_config / test_changelog_tool / test_editor_core / test_diffview / test_ts_backend / test_lsp / test_vim_keymap ≥1000 lines | Split by functional domain into `test_app_explorer.py` / `test_app_terminal.py` / `test_app_panes.py` / `test_app_find.py` etc. (the repo already has the editor-split precedent for splitting `yate/editor.py`), reusing conftest helpers directly; splitting is pure moving + import adjustment, with zero behavioral change |
| A8 | `:set` option knowledge is hardcoded in two copies; adding an option requires editing both places, and a miss makes completion and behavior diverge | `commands.py:190-253` `_set` is an if/elif chain (keymap/theme/shell/terminal_height/show_hidden/readonly/filetype each with its own validation text); `prompt_completion.py:21-24` separately maintains the `_SET_OPTIONS` tuple for completion; the 3..40 range validation for `terminal_height` is inlined in the command handler, separate from config validation | Define a single option table `dict[str, SetOption]` in config.py (L0) (name, parser, value candidates, apply signature); make `_set` table-driven and derive `_SET_OPTIONS` from the table; note this is a config-specific type and does not touch the "no public type layer" red line |



### Minor



| # | Issue | Evidence | Suggested Fix |
|---|---|---|---|
| A9 | `config.py` 924 lines, multiple responsibilities: option schema + 5 config dataclasses + yaterc exec loading + validation all mixed | Measured 924 lines; `config.py:67-81` schema, `:84` onward `LanguageServerSpec`/`ScreenSaverConfig` etc. | Split into `config.py` (dataclasses) + `yaterc.py` (loading/merging/validation), both staying L0 |
| A10 | L3 flow modules use two naming schemes: 5 `*_flows.py` vs 3 suffixless (completion / overlays / lsp_sync), hurting discoverability | `completion.py:51` class name `CompletionFlows`, `overlays.py:33` class name `OverlayFlows` — file name and class name already disagree | Along with the §6 flows/ subpackage migration, unify to `*_flows.py` (lsp_sync keeps the verb-style `LspSync` class name per naming rules; file may become `lsp_flows.py` or stay, must sync with rule §5 naming list) |
| A11 | The 800-line threshold is a no-op: 8 files exceed it, with no exemption list or split criteria | See §3.4 measured list | Add an "over-threshold handling" clause to `architecture-boundaries.md` or coding-style: an exemption list (single-responsibility long files) + split criteria (multi-responsibility hybrids must be split); prioritize splitting `regex_backend.py` (separate LangSpec data table from tokenizer) and `vim.py` (motion/operator/text-object into modules, classes unchanged) |
| A12 | Plugin API capability surface is narrow: only setup/teardown, no event subscription or UI extension point; `api.app` directly exposed as escape hatch | `docs/extensions.en.md:130-133` confirms only two hooks; `services/extensions.py:294-297` | Prioritize adding event subscription (document open/save/close, mode switch, diagnostic update), then a narrow API for one status-bar item per extension; concurrently narrow the `api.app` exposure surface |
| A13 | Extension setup half-registration not being reclaimed is still a documented convention rather than a mechanism; coexists with quick-look #5 (2026-09-26 "extension setup half-registration" already fixed), needs scope reconciliation | `services/extensions.py:6-9` docstring current text: "anything registered before the failure is not guaranteed to be reclaimed -- perform every validation ... ahead of the first registration call" | First reconcile the actual coverage of the 2026-10-01 fix round (`55e1055` etc.); if genuinely not mechanized: have ExtensionAPI record this extension's registration actions (actions/commands/bindings/highlight keys), and have the `load_file` except branch uniformly deregister, moving the invariant from doc into mechanism |
| A14 | CI has no Python 3.13 leg (`requires-python >=3.12` never verified on 3.13; pyproject:58-62 comment also mentions a 3.13 tree-sitter heap-corruption issue, making regression even more needed); no macOS leg | `test.yml:41` pins `'3.12'`; `:28-29` matrix only ubuntu/windows | Expand matrix to os × python `[3.12, 3.13]` (at least run 3.13 on Linux); macOS per user-base demand |
| A15 | `.trae/documents/` mixes in non-document assets | `fancy-sym-plans/roster.svg` (633 KB, largest single file in the periphery); `keybinding-fix-wt-plans/` contains `pb6_real_input_harness.py` / `verify_matrix.ps1` / `win32im_probe.py` | Move executable scripts into `tools/` or a standalone `scripts/`; move svg into a resources directory, keeping the doc tree pure |
| A16 | User docs have two accumulation points with unwritten responsibility boundaries, and overlapping theme-template sections | `yate/docs/` (4 themes × bilingual) coexists with `yate/resources/manual.*.md` (in-app manual 75/72 KB); `resources/manual.zh.md:932-947` and `docs/themes.zh.md:96-120` each explain theme-template usage separately | Add a README at each location stating the division of labor (docs/ = off-site reading, resources/manual = in-app rendering); make the theme-template section single-source, with the other linking to it |
| A17 | The coverage-mapping convention between tests and modules is unwritten: 7 root modules have no same-name `test_<module>.py` (covered indirectly by pilot integration tests), easily misread as a coverage gap by new contributors | `dist_meta.py`, `document_flows.py`, `window_flows.py`, `extension_flows.py`, `overlays.py`, `prompt_flows.py`, `lsp_sync.py` have no same-name test; `actions.py`+`commands.py` merged into `test_action_table.py` | Add a short README in `tests/` or a conftest docstring explaining the "organized by behavior" convention and the indirect-coverage relationships |



### Suggestion



| # | Suggestion | Evidence | Notes |
|---|---|---|---|
| A18 | Friction of wiring a new L3 flow module: 30 class-attribute declarations + manual long injection (`OverlayFlows` 16 params), with no documented integration steps | `editor.py:339-346`, `overlays.py:36-54`, `document_flows.py:48-61` | Do not build a shared context type (approaches the "public type layer" red line); instead document the integration checklist (declare → construct → attach) in `architecture-boundaries.md` or the dev docs, keeping explicit injection |
| A19 | `editor_sprites/chars/` has 24 isomorphic pure-data files (each 30-69 lines, identical structure) | `characters.py:25` imports them all at once | Current scale is acceptable (pure L0, zero logic, ASCII art enjoys editor highlighting); re-evaluate merging into a single data file + generative registration once the character count exceeds 40 |
| A20 | `editor.py` 907 lines is critically over threshold, but already highly partitioned with 300 lines being construction factories | `editor.py:74-308` factories, `:769-840` `:set` backend setters ~70 lines | Could move the setter group into flow modules, or register in A11's exemption list with a stated reason |



## 5. Overlap Reconciliation with Prior Review Items



| This round | Prior item | Conclusion |
|---|---|---|
| A13 (setup half-registration) | Quick-look #5 (2026-09-26, ✅ fixed) | **Partially overlapping**: `extensions.py:6-9` docstring still declares "not guaranteed to be reclaimed", coexisting with #5 "extension setup half-registration fixed"; must reconcile the actual scope of `55e1055` etc. before disposition |
| A20 (editor.py size) | "editor.py assembly overload" inside quick-look #5 (✅ fixed) | **Residual observation of a fixed item**: after the factory split `Editor.__init__` has converged; this round only registers the 907-line critical value, not the same problem |
| A11 (large-file threshold) | [2026-09-29-editor-split.md](2026-09-29-editor-split.md) (editor.py 1425→882 lines) | **Complementary**: editor-split proves the split path is viable; this round extends to the other 7 over-threshold files and points out the rules side lacks judgment criteria |
| A4 (no pyright CI) / A5 (missing Chinese) / A6 (dependency duplication) / A7 (giant test) | None | **New findings**, neither the 34 quick-look items nor the round master list registered them |
| All code-level findings | Quick-look #22 (2026-10-03, 83 items fixed) | This round focuses on the architecture/structure dimension and found no overlapping unfixed code-level issues |



## 6. Structure Adjustment Suggestion: Bring L3 Flow Modules into a `yate/flows/` Subpackage



**Recommended implementation** (one-shot, including the A10 naming unification). Key points (change surface fully verified by subagents):



- **Migration targets**: `document_flows.py`, `prompt_flows.py`, `window_flows.py`, `shell_flows.py`, `extension_flows.py`, `completion.py`, `overlays.py`, `lsp_sync.py` (`prompt_completion.py` pure functions can be moved in together).

- **Change surface**: production code only the 10 imports in `editor.py` (`editor.py:31-66`) and two same-layer cross-references (`window_flows.py:21`, `document_flows.py:26`); tests 4 places (`test_prompt_completion.py:17`, `test_changelog_view.py:23`, `test_app_textual.py:28`, `test_explorer.py:31`). No editor_view reverse references, so the migration creates no new dependency directions.

- **Benefit**: root directory 23 → ~14 `.py` files, `ls yate/` reads the hierarchy directly; `*_flows` naming converges; test-to-source mapping becomes more intuitive.

- **Compliance points**: `flows/__init__.py` must be lazy (empty or docstring only); do not create a public type layer; after migration, sync-revise the L3 list in `architecture-boundaries.md` §1, the R11 frozen-file list (`UI_FROZEN_FILES` paths in `tests/test_architecture.py`), and the `UI_FREE_PACKAGES` guard surface.

- **Timing**: current version 0.2.9, extension ecosystem still small, the breakage surface from external imports via paths like `yate.overlays` is minimal — better sooner than later.

- **Explicitly not doing**: splitting `logs.py` (686 lines, three services cohesive and docstring already argues the coexistence rationale); building a shared context type for flow modules (public type-layer red line); migrating `diagnostics.py` (a one-shot L4-side tool, independently justified).



## 7. Review Process Record (subagent survival and verification)



- Division of labor and output: 3 read-only exploration subagents (root module / subpackages / periphery) dispatched in one batch, 3/3 survived and returned structured reports (37/47/49 tool calls).

- Main-agent independent verification: all major A1-A8 re-evidenced line by line (import original-text grep, line counts via `(Get-Content).Count` measurement, CI config grep, docstring original-text comparison), all genuine; line-count口径 (caliber) differences were unified (subagent reports and the blank-line-inclusive caliber agree; the `Measure-Object -Line` non-blank caliber is ~15% smaller, this document uniformly uses the blank-line-inclusive caliber and annotates each item).

- Gate: pure documentation change (only this record added + index registration), exempt from pyright / pytest / architecture tests per `misc-rules.md` §3.
