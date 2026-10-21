# editor_syntax Language Registry Lift-up — Implementation Plan

- Branch: `ref/editor-syntax-langdefs` (worktree sandbox, repo root is the worktree root)

- Plan path: `.trae/documents/editor-syntax-langdefs-plan.md` (master plan, single file; user has confirmed no sub-plan directory needed)

- Trigger criteria (plan-before-execute §一): changes span ≥ 3 files (9 in total here, see §六); cross-module (4 modules within the editor_syntax package interact); multiple design options (naming, compatibility layer, git mv). → A plan must come first.

- Decision note: All changes occur **inside the L0 leaf package `editor_syntax`** (lifting from an intra-package module to a package-top module). No new cross-layer dependency edges are added, and L1–L4 are untouched. By the large-task criteria (multi-point low-level modifications) this would normally be split into a sub-plan directory, but the main agent has explicitly instructed a single-file master plan; within the plan, the execution-wave table (§六) carries the wave constraints.

## I. Investigation Evidence List (file:line-level facts)

1. `yate/editor_syntax/reregex_langdefs.py` (794 lines, `splitlines` basis) holds the complete registry: `LangSpec` (:42), `_LANGUAGES` (:239), `_NAME_TO_KEY` (:244), `register_language` (:247), `lang_for` (:747), `resolve_filetype` (:755), `language_name` (:770), `available_filetypes` (:776), `format_filetype_candidates` (:781); pure stdlib dependency (only `dataclasses`); `__all__` (:20–34) explicitly exports the two private dicts as well.

2. `yate/editor_syntax/regex_backend.py` (500 lines):

   - :35–45 imports 9 symbols from `regex_langdefs` (`lang_for` + 8 pure forwarding symbols);

   - :48–61 `__all__` re-exports the 8 registry symbols (re-export compatibility layer);

   - The **only** actual in-module call is `lang_for` (:442 and :493, the two tokenize paths fetching the spec); `available_filetypes` / `format_filetype_candidates` / `language_name` / `resolve_filetype` / `register_language` / `_LANGUAGES` / `_NAME_TO_KEY` have **zero calls** within the module body — they appear only in the import block and `__all__` (full-repo grep evidence).

3. `yate/editor_syntax/ts_backend/languages.py:31`: `from yate.editor_syntax.regex_backend import LangSpec, lang_for, register_language` — the ts backend crosses the regex tokenizer engine to borrow the registry, the **dependency smell to be eliminated this time**; the remaining modules in the ts_backend package (backend.py:25–33) do not touch regex_backend.

4. All consumers of the filetype utility functions import via the **package root** `from yate.editor_syntax import ...`, and all lie outside the syntax layer:

   - `available_filetypes`: `yate/services/extensions.py:49–54` (used at :192), `yate/flows/prompt_completion.py:14` (used at :76, :92);

   - `format_filetype_candidates`: `yate/commands.py:17` (:317), `yate/editor.py:35` (:853), `yate/diagnostics.py:313` (lazy import inside function, used at :335);

   - `resolve_filetype`: `yate/editor.py:37` (:848), `yate/diagnostics.py:313` (:321);

   - `language_name`: `yate/commands.py:17` (:313), `yate/editor.py:36` (:858);

   - `lang_for` / `register_language` / `LangSpec`: `ts_backend/languages.py:31`, `services/extensions.py:49–54` (api.highlight.register bridge, :169/:181/:187).

   - `tools/` directory grep: zero hits (no script consumers).

5. Test binding surface (all reference `regex_backend` module attributes):

   - `tests/test_highlight.py`: :10 `from yate.editor_syntax import regex_backend as hl`; accesses via `hl.*` `lang_for` (:125/:148/:196/:210/:215/:219), `resolve_filetype` (:132–156/:197/:228–229), `language_name` (:160–162), `available_filetypes` (:166/:198/:230), `LangSpec` (:14/:189/:213), `register_language` (:195/:214/:217), plus `tokenize_document` (tokenization assertions, ~20 sites) and `hl.Token` (:14);

   - `tests/test_ts_backend.py`: :24 imports regex_backend; `regex_backend._LANGUAGES` (:450/:895, `mock.patch.dict`), `_NAME_TO_KEY` (:451/:772/:896), `regex_backend.lang_for` (:784/:920); `regex_backend.tokenize_document` (:378/:418, tokenizer belongs to regex_backend, untouched);

   - `tests/test_extension_examples.py`: :29 imports; `regex_backend._LANGUAGES` (:79/:86/:87), `_NAME_TO_KEY` (:80/:88/:89), `regex_backend.lang_for` (:159/:162/:191);

   - `tests/test_syntax_engine.py`: uses only `regex_backend.tokenize_document` and the internal state machine `_S_TRIPLE_DQ` etc. (:312–331), **does not bind registry symbols, zero changes**.

6. Package root `yate/editor_syntax/__init__.py`: :28–36 re-exports 7 registry symbols from `regex_backend`; module docstring :17–22 declares this as the architecture-boundaries §三.5 leaf-package public-API exception (the guard `test_leaf_package_reexports_carry_exception_note` asserts the docstring contains the string "architecture-boundaries", `tests/test_architecture.py:888–900`).

7. Docs surface (grep all `*.md` in repo):

   - `yate/docs/` bilingual manuals have **zero hits** for `regex_langdefs` / `regex_backend`; `extensions.en.md:307` / `extensions.zh.md:281` teach plugins `from yate.editor_syntax import LangSpec` (package-root import, unchanged after migration); both manuals mention `yate/editor_syntax/ts_backend/languages.py` (en:421 / zh:386) only as a path description, unrelated to this symbol-ownership change;

   - `README.md:236` / `README.zh.md:254` describe `editor_syntax/` in general terms ("regex tokenizer backend") without listing module names, no change needed;

   - `CHANGELOG.md:3` / `CHANGELOG.zh.md` header notes generation by `python -m tools.changelog`, "do not edit by hand"; grep zero hits for `regex_langdefs`.

8. Size threshold: `tests/test_architecture.py:213` `MAX_SOURCE_LINES = 800`, guarded at :528–546. `regex_langdefs.py` is now **794 lines**; after the lift-up rename, the docstring rewrite can only add a budget of **≤ 6 lines**.

9. Architecture tests currently have **27 cases** (architecture-boundaries §六), among which the relevant guards are: `test_source_files_within_size_threshold` (A11), `test_leaf_package_reexports_carry_exception_note` (package-root docstring keyword), `test_no_type_checking` (R6), `test_no_banned_identifier_names` (naming guard).

## II. Goals and Non-Goals

### Goals

1. Lift the language registry to a package-top shared module `yate/editor_syntax/langdefs.py`: `LangSpec`, `_LANGUAGES`, `_NAME_TO_KEY`, `register_language`, `lang_for`, `resolve_filetype`, `language_name`, `available_filetypes`, `format_filetype_candidates` (including all the lexical-list constants and the `_spec` / `_css_family` private constructors) are migrated wholesale via `git mv`, preserving file history.

2. Eliminate the dependency edge where `ts_backend/languages.py:31` crosses `regex_backend` to borrow the registry: ts_backend and regex_backend depend on `langdefs` **in parallel**.

3. `regex_backend.py` is reduced to a pure tokenization engine: keeping only the single `lang_for` dependency edge to the registry, deleting the 8-symbol forwarding imports at :35–45 and the corresponding re-export entries in `__all__`.

4. The public API surface of package root `yate/editor_syntax/__init__.py` stays symbol-for-symbol unchanged (`from yate.editor_syntax import LangSpec` etc. keep working, the import source now points to `langdefs`).

5. Test bindings are synchronized to point at `langdefs`; add a guard in `tests/test_architecture.py` that hardens "ts_backend must not import regex_backend".

6. Full gate stays green: pyright strict with zero diagnostics, pytest all green, architecture tests 28 cases all green, coverage `--cov-fail-under=75`.

### Non-Goals

1. Do not turn `regex_backend` into a sub-package, and do not do a ts/regex dual-directory mirror (user has rejected this, see §四.A).

2. Do not change any tokenization behavior, registry data, `register_language` semantics, or the engine's backend-selection logic; pure move + wire re-connection.

3. Do not add `Protocol` / `TYPE_CHECKING` / `Any` / compatibility shim; do not change `services/extensions.py` (it depends only on the package root).

4. Do not touch `editor_view/highlighting.py` (only mentions LangSpec in comments, no import).

5. Do not change the `yate/docs/` bilingual manuals or CHANGELOG (evidence conclusion in §四.E).

## III. Conclusions on Two Analysis Questions

### Q1 Should all public functions be lifted up — Conclusion: **lift all up** (`available_filetypes` / `format_filetype_candidates` / `language_name` / `resolve_filetype` migrate into `langdefs.py` together with the registry)

Reasons (all from §一 evidence):

1. **Zero calls inside regex_backend**: regex_backend.py body has no call sites for these four functions (full-repo grep shows them only at import block :39–44 and `__all__` :52–57); the tokenization engine actually consumes only `lang_for` (:442/:493). The only support for "leaving them in regex_backend" is the re-export compatibility layer, which is exactly what this change removes.

2. **Consumer semantics do not belong to the tokenization engine**: all callers of the four functions are in L3 / the service layer (`editor.py` set-filetype path, `commands.py` filetype reporting, `diagnostics.py` syntax-segment reporting, `flows/prompt_completion.py` completion candidates, `services/extensions.py` api.highlight bridge) — they consume the "registry query" capability, not the "line-by-line tokenization" capability. Registry queries belong to the registry module and share the same source and table as `lang_for` (`resolve_filetype` reads `_LANGUAGES`/`_NAME_TO_KEY` directly; `language_name`/`format_filetype_candidates`/`available_filetypes` are built on top of `lang_for`/`resolve_filetype`) — splitting them apart would only create a second cross-module borrow.

3. **Parallel-dependency requirement**: the user's direction is that the two backends depend on the registry in parallel. If the four functions stay in regex_backend, a future ts_backend or new backend needing `resolve_filetype` would resurrect the same smell (ts_backend has already practically borrowed `lang_for`, a cautionary precedent).

4. **Zero public-API change**: the four functions were already exported via the package root; after the lift-up the package-root re-export source changes from `regex_backend` to `langdefs`, and `from yate.editor_syntax import ...` keeps symbol-for-symbol unchanged for both the plugin surface and the L3 import surface, so consumer code needs zero changes.

### Q2 Module naming — Conclusion: **`langdefs.py`**

| Candidate | Decision | Reason |
|---|---|---|
| `langdefs.py` | **Adopted** | Shares lineage with the source `regex_langdefs.py` (minimal rename after git mv, blame/history traceable); two-syllable short name, consistent with the same-package `tokens.py` / `engine.py` naming style (python-coding-style §1.2 module snake_case + the project's de-facto short-name convention); "language definitions" precisely covers module content (LangSpec definition + built-in language table + query utilities) |
| `langspec.py` | Rejected | Named after a single dataclass, but the module body is a 60+ language registry plus four query functions; `LangSpec` is only one of the types — name does not match content |
| `languages.py` | Rejected | Collides semantically with `ts_backend/languages.py`: the latter is **tree-sitter grammar-package registration and discovery** (BUILTIN_PACKS/load_language), while the former is a **lexical-spec registry**; two same-name-but-different-meaning modules at the same layer would inevitably mislead navigation and grep; moreover ts_backend/languages.py's docstring (:10–12) itself needs to reference the "shared registry" concept, and same naming would make mutual references unclear |
| `lang_registry.py` | Rejected | The module is more than a registry dict (it also has the LangSpec definition, lexical-list constants, and query utilities), so "registry" does not cover it all; the three-word long name deviates from the short-name style of `tokens.py` / `engine.py` |

## IV. Alternative Options and Rejection Reasons

### A. Whole-package mirror sub-package option (turn regex_backend into a sub-package mirroring ts_backend structure) — Rejected

Already rejected by the user (decided in the previous round of discussion). Supplementary technical rejection: the regex backend is a single-module responsibility (one 500-line tokenizer + one 794-line definition table); it cannot sustain a package structure; mirroring would add a `regex_backend/` directory and an `__init__` facade layer, changing 9 import sites purely for symmetry's sake, violating "Simple is better than complex".

### B. Keep regex_backend re-export compatibility layer option (regex_backend keeps forwarding registry symbols, tests unchanged) — Rejected

1. **The compatibility layer is the smell itself**: the problem at `ts_backend/languages.py:31` is not "borrowing symbols" but "borrowing symbols via the regex tokenizer engine as an intermediary". Keeping the re-export only relabels the entry name of the dependency-graph smell, and goal 2 directly fails.

2. **Two equivalent import paths** violate "one obvious way": `from yate.editor_syntax.langdefs import lang_for` and `from yate.editor_syntax.regex_backend import lang_for` coexisting leaves future contributors unable to tell which is the authoritative source.

3. **pyright strict noise**: regex_backend would long-term import 8 symbols it uses zero of and maintain the `__all__` declaration (exactly the current state at :35–61), pure liability.

4. **The real external contract is at the package root**: the plugin manual only documents `from yate.editor_syntax import LangSpec` (`yate/docs/extensions.en.md:307`); regex_backend's re-export was a temporary bridge built for the existing test surface during a wave-a split (regex_backend.py:11–15 docstring self-describes "re-exported here for API compatibility"). After tearing down the bridge, the `mock.patch.dict` binding rename would immediately AttributeError — **loud failure is preferable to silent compatibility**, which is exactly the exposure we want.

5. Change cost is controllable: only 3 test files with ~30 attribute-prefix sites need syncing (§六 wave-2 lists them precisely), paid off in one shot.

### C. Directly change test imports option (lift-up + tests synchronously re-bind to `langdefs`) — **Adopted**

This is wave-2 of the present plan. Reason: unlike B, it makes test bindings follow ownership (`mock.patch.dict` now patches the dict object that has only one true home, `langdefs._LANGUAGES`); the package-root public API surface is unchanged, external plugins and L3 consumers are unaware; the change is done in one place with no intermediate state.

### D. New file vs `git mv` — Conclusion: `git mv yate/editor_syntax/regex_langdefs.py yate/editor_syntax/langdefs.py`

Content is 95% unchanged (only docstring and `__all__` comments slightly adjusted); git mv preserves blame history and rename detection; creating a new file would mark the 794-line lexicon as entirely new, permanently losing line-level traceability. Follow the git mv with one docstring edit, and git automatically recognizes it as a rename.

### E. Documentation decisions (docstring and bilingual manuals / CHANGELOG)

- **docstring list that must be synchronized** (4 sites):

  1. `yate/editor_syntax/langdefs.py:1–14` module header — rewrite from "the language registry of the regex backend" to "the syntax layer's shared language registry, which the regex and ts backends depend on in parallel"; :20–34 the comment inside `__all__` (:22–25) from "re-exported by ``regex_backend`` for the existing test surface" to "tests bind these very objects via ``mock.patch.dict`` / in-place clear-update";

  2. `yate/editor_syntax/regex_backend.py:1–15` module header — the paragraph at :11–15 from "registry lives in regex_langdefs and is re-exported here" to "registry lives in the package-top ``langdefs`` (shared with ts_backend); this module keeps only the tokenizer engine and consumes ``lang_for``";

  3. `yate/editor_syntax/__init__.py:1–23` module header — the backend description at :8–15 and the re-export exception statement at :17–22 are rewritten to "registry lives in ``langdefs``, both backends depend on it in parallel"; **hard constraint**: after rewriting, the literal "architecture-boundaries" must be preserved (guard `test_leaf_package_reexports_carry_exception_note`, `tests/test_architecture.py:888–900`);

  4. `yate/editor_syntax/ts_backend/languages.py:1–18` module header — at :10–12 "the canonical language name from the regex registry" becomes "from the shared language registry (``yate.editor_syntax.langdefs``)".

- **Bilingual manuals**: no changes needed. grep across all `*.md` has zero hits for `regex_langdefs` / `regex_backend`; the documented plugin import is the package-root form (`from yate.editor_syntax import LangSpec`), untouched this time. The bilingual-sync hard constraint is not triggered (there is no manual content to change, so there is no half-changed risk surface).

- **CHANGELOG.md / CHANGELOG.zh.md**: generated by `python -m tools.changelog` (`CHANGELOG.md:3`), not hand-edited by this plan; if a refactor entry needs registering, it goes through the generation flow via the refactor commit message, with bilingual consistency ensured by the tool.

- **README / README.zh**: directory descriptions are general and do not name module files, so unchanged.

## V. Target Structure and Dependency Direction (Mermaid)

### Before migration (smell: ts crosses regex to borrow the registry)

```mermaid

flowchart TD

    L3["L3/服务层<br/>editor.py / commands.py / diagnostics.py<br/>flows/prompt_completion.py / services/extensions.py"]

    ROOT["editor_syntax/__init__.py<br/>(包根 re-export)"]

    ENGINE["engine.py"]

    RB["regex_backend.py<br/>(分词引擎 + re-export 兼容层)"]

    RLD["regex_langdefs.py<br/>(LangSpec + 注册表 + filetype 工具)"]

    TSL["ts_backend/languages.py<br/>(语法包注册与发现)"]

    L3 --> ROOT

    ROOT --> RB

    ROOT --> ENGINE

    ENGINE --> RB

    ENGINE --> TSL

    RB --> RLD

    TSL -.->|"⚠ 穿越借用<br/>LangSpec/lang_for/register_language"| RB

    style TSL fill:#ffcdd2

```

### After migration (two backends depend on langdefs in parallel)

```mermaid

flowchart TD

    L3["L3/服务层<br/>editor.py / commands.py / diagnostics.py<br/>flows/prompt_completion.py / services/extensions.py"]

    ROOT["editor_syntax/__init__.py<br/>(包根 re-export, API 面不变)"]

    ENGINE["engine.py"]

    RB["regex_backend.py<br/>(纯分词引擎, 仅 lang_for)"]

    LD["langdefs.py<br/>(LangSpec + 注册表 + filetype 工具)"]

    TSL["ts_backend/languages.py"]

    L3 --> ROOT

    ROOT --> LD

    ROOT --> ENGINE

    ENGINE --> RB

    ENGINE --> TSL

    RB -->|"lang_for"| LD

    TSL -->|"LangSpec / lang_for / register_language"| LD

    style LD fill:#c8e6c9

```

Key point: `langdefs` stays stdlib-only (only `dataclasses`), a deeper leaf; `regex_backend → langdefs` (1 edge), `ts_backend/languages → langdefs` (3 symbols) are fully parallel with no mutual borrowing; acyclic.

## VI. Step-by-step Implementation Plan (Execution Waves)

Complete file-change table (exclusive list, no overlap between waves):

| Wave | File | Nature |
|---|---|---|
| wave-1 | `yate/editor_syntax/langdefs.py` (git mv from `regex_langdefs.py`) | source |
| wave-1 | `yate/editor_syntax/regex_backend.py` | source |
| wave-1 | `yate/editor_syntax/__init__.py` | source |
| wave-1 | `yate/editor_syntax/ts_backend/languages.py` | source |
| wave-2 | `tests/test_highlight.py` | test |
| wave-2 | `tests/test_ts_backend.py` | test |
| wave-2 | `tests/test_extension_examples.py` | test |
| wave-3 | `tests/test_architecture.py` | test (new guard) |
| wave-3 | `.trae/rules/architecture-boundaries.md` | rule-doc sync |

Wave constraint: the three waves execute **serially** (same executor, same commit unit; pytest going red mid wave-1 is the expected state — waves are verification checkpoints, not independent commits). Each wave's acceptance command uniformly uses the worktree-sandbox interpreter (written below with paths relative to the worktree root, per doc-conventions §五 no absolute disk-letter paths, semantically equivalent to `d:\Programming\yate-editor-syntax-langdefs\.venv\Scripts\python.exe`).

### wave-1: atomic source switch (git mv + three import-source re-connections)

**Input**: §一 evidence 1–3, 6; §四.D/E decisions.

**Change 1 — git mv**:

```

git mv yate/editor_syntax/regex_langdefs.py yate/editor_syntax/langdefs.py

```

**Change 2 — `yate/editor_syntax/langdefs.py` (after migration)**:

- Rewrite module docstring :1–14 (wording per §四.E.1, stating parallel dependency of the two backends, import direction still one-way, stdlib-only unchanged);

- Rewrite the comment inside `__all__` :22–25 (per §四.E.1);

- **The remaining 780 lines are unchanged to the letter** (lexicon, `_spec`, `_css_family`, registration calls, `__all__` entries as-is);

- **Line-count hard constraint**: ≤ 800 lines after landing (currently 794, docstring net increase ≤ 6 lines; if exceeded, compress the docstring wording — **do not** register a SIZE_EXEMPT_FILES exception).

**Change 3 — `yate/editor_syntax/regex_backend.py`**:

- :35–45 import block collapses to `from yate.editor_syntax.langdefs import lang_for` (delete the other 8 symbols);

- :48–61 `__all__` deletes the eight entries `LangSpec`, `_LANGUAGES`, `_NAME_TO_KEY`, `available_filetypes`, `format_filetype_candidates`, `language_name`, `register_language`, `resolve_filetype`, keeping `tokenize_document` / `tokenize_document_with_states` / `tokenize_line`;

- :1–15 module-header docstring rewritten per §四.E.2;

- The `lang_for` calls at :442/:493 and all tokenization logic are unchanged.

**Change 4 — `yate/editor_syntax/__init__.py`**:

- :28–36 import source `from yate.editor_syntax.regex_backend import (...)` becomes `from yate.editor_syntax.langdefs import (...)`, the seven symbols unchanged one by one;

- :39–51 `__all__` unchanged (API surface frozen symbol-for-symbol);

- :1–23 module header rewritten per §四.E.3 (preserve the "architecture-boundaries" string).

**Change 5 — `yate/editor_syntax/ts_backend/languages.py`**:

- :31 becomes `from yate.editor_syntax.langdefs import LangSpec, lang_for, register_language`;

- :1–18 module header :10–12 rewritten per §四.E.4;

- The `register_language(LangSpec(name=key), *extensions)` at :272 and the `lang_for(key)` call at :352 are unchanged.

**Output**: dependency graph reaches the §五 "after migration" shape; tests are not yet synchronized, so pytest will be red (`regex_backend._LANGUAGES` attribute access AttributeError) — **expected state, not committed**.

**Acceptance command** (wave-1 exit criteria):

```

.venv/Scripts/python.exe -m pyright yate/ tests/ tools/

```

Pass criterion: exit code 0, zero diagnostics. (After the re-export removal, pyright gives a static proof that regex_backend has only self-used imports and that the package root and ts_backend point to langdefs with consistent types; `tests/` still referencing `regex_backend._LANGUAGES` will surface here as diagnostics, which is expected and eliminated in wave-2.)

### wave-2: test-binding synchronization (3 test files, ~30 prefix rewrites)

**Input**: §一 evidence 5.

**Change 6 — `tests/test_highlight.py`**:

- :10 keep `from yate.editor_syntax import regex_backend as hl` (for tokenization assertions); then add `from yate.editor_syntax import langdefs as reg` (for registry assertions) — `hl` now carries only tokenizer behavior, `reg` only registry behavior, intent split in two;

- :14 `_kinds` signature `list[hl.Token]` becomes `list[Token]`, and add `from yate.editor_syntax.tokens import Token` in the import area (Token no longer borrows via regex_backend attribute);

- Registry-assertion prefix rewrite (`hl.` → `reg.`, limited to these six symbols): `hl.lang_for` (:125/:148/:196/:210/:215/:219), `hl.resolve_filetype` (:132–156/:197/:228–229), `hl.language_name` (:160–162), `hl.available_filetypes` (:166/:198/:230), `hl.LangSpec` (:189/:213), `hl.register_language` (:195/:214/:217);

- All `hl.tokenize_document` calls and tokenization assertions are unchanged.

**Change 7 — `tests/test_ts_backend.py`**:

- :24 import line adds `langdefs`: `from yate.editor_syntax import available_filetypes, engine, langdefs, regex_backend, ts_backend` (regex_backend kept, :378/:418 tokenization assertions still use it);

- Attribute-prefix rewrite: `regex_backend._LANGUAGES` → `langdefs._LANGUAGES` (:450/:895), `regex_backend._NAME_TO_KEY` → `langdefs._NAME_TO_KEY` (:451/:772/:896), `regex_backend.lang_for` → `langdefs.lang_for` (:784/:920);

- `mock.patch.dict` semantics unchanged: what gets patched is the dict object on the `langdefs` module, the same true home written by production code's `register_language`.

**Change 8 — `tests/test_extension_examples.py`**:

- :29 import line becomes `from yate.editor_syntax import engine, langdefs, resolve_filetype, tokenize_document` (regex_backend no longer referenced, removed);

- Attribute-prefix rewrite: `regex_backend._LANGUAGES` → `langdefs._LANGUAGES` (:79/:86/:87), `_NAME_TO_KEY` → `langdefs._NAME_TO_KEY` (:80/:88/:89), `regex_backend.lang_for` → `langdefs.lang_for` (:159/:162/:191).

**Output**: all test bindings point at the true-home module.

**Acceptance command** (wave-2 exit criteria):

```

.venv/Scripts/python.exe -m pytest tests/ -q

```

Pass criterion: exit code 0, all green (including all existing behavioral cases in test_highlight / test_ts_backend / test_extension_examples / test_syntax_engine — this wave is the behavioral proof of "migration changes zero behavior").

### wave-3: architecture guard + rule-doc sync + full gate

**Change 9 — add guard case to `tests/test_architecture.py`** (detail in §七.1):

- Add `test_ts_backend_never_imports_regex_backend` (AST static evidence, scans all `*.py` under `yate/editor_syntax/ts_backend/`); case count 27 → 28.

**Change 10 — sync `.trae/rules/architecture-boundaries.md`**:

- §六 three places counting "27" → "28" (§六 first sentence, comparison-table title, negative-drill trailing note if any);

- §六 comparison table add 28th row: `test_ts_backend_never_imports_regex_backend` | registry ownership (langdefs parallel dependency, ts forbidden to borrow regex);

- §一 (dependency-direction list) or §六 add a clause: "`editor_syntax`'s language registry belongs to package-top `langdefs.py`; `regex_backend` and `ts_backend` depend on it in parallel, and `ts_backend/*` must not import `regex_backend` (guard: §六 #28)".

**Output**: guard hardened + rules consistent with code.

**Acceptance command** (wave-3 = final full gate, plan-before-execute §二.5):

```

.venv/Scripts/python.exe -m pyright yate/ tests/ tools/

.venv/Scripts/python.exe -m pytest tests/test_architecture.py -q

.venv/Scripts/python.exe -m pytest tests/ -q

.venv/Scripts/python.exe -m pytest tests --cov=yate --cov-branch --cov-report=term-missing --cov-fail-under=75

```

Pass criterion: all four commands exit code 0; architecture tests `28 passed`; coverage ≥ 75.

**Commit**: the three waves land as a single commit (suggested message `refactor(editor-syntax): lift the language registry to package-top langdefs`); after committing, run `python -m tools.changelog` as needed for the generation flow (§四.E).

## VII. Tests to Add and Verification Plan

### 1. `tests/test_architecture.py::test_ts_backend_never_imports_regex_backend`

- **Verification goal**: harden the structural conclusion of this refactor — the two backends depend on `langdefs` in parallel, and `ts_backend` must no longer cross `regex_backend` to borrow the registry (exactly the edge at `ts_backend/languages.py:31` is eliminated, preventing regression).

- **Preconditions and fixture**: none (static evidence, same shape as existing R3/R4 AST guards; reuse the in-file import-parsing helper `_module_imports` or the same `ast.walk` traversal).

- **Steps (arrange/act)**: traverse all `*.py` under `yate/editor_syntax/ts_backend/`, parse each file's import statements (both `ast.Import` and `ast.ImportFrom` forms, and relative imports with `ImportFrom.level > 0` expanded and checked too).

- **Assertion**: no import resolving to `yate.editor_syntax.regex_backend` (or any submodule prefixed by it) exists; on violation, fail the assertion with a `(path, lineno)` list. The guard surface is a whitelist-style negative assertion: ts_backend may only depend on `langdefs` / `tokens` / `ts_backend.*` / stdlib / `yate.logs`.

- **Positive/negative paths**: positive = current code all green; negative (negative drill) = temporarily add back `from yate.editor_syntax.regex_backend import lang_for` in `ts_backend/languages.py`, confirm the case goes red, then revert (drill leaves no trace).

- **Verification command**: `.venv/Scripts/python.exe -m pytest tests/test_architecture.py -q` (must also regress: full `pytest tests/ -q`).

- **Pass criterion**: exit code 0, `28 passed`; during the negative drill exit code is non-zero (interception effective).

- **Guard ownership**: not one of the existing R1–R13 clauses, it is a new structural clause added this time, registered into architecture-boundaries §六 (change 10).

### 2. `tests/test_highlight.py::test_package_root_reexports_bind_langdefs_objects` (lightweight identity guard)

- **Verification goal**: the package-root public API surface (architecture §三.5 leaf-package re-export exception) is bound symbol-for-symbol to the `langdefs` true home, preventing someone in future from changing the package-root import source back to regex_backend or another intermediate layer and silently drifting the API surface.

- **Preconditions and fixture**: none.

- **Steps**: `from yate.editor_syntax import LangSpec, available_filetypes, format_filetype_candidates, lang_for, language_name, register_language, resolve_filetype` and `from yate.editor_syntax import langdefs` in the same scope, compare identity one by one with `is`.

- **Assertion**: all seven symbols satisfy `root is langdefs.<same name>` (object identity, not mere equality).

- **Verification command**: `.venv/Scripts/python.exe -m pytest tests/test_highlight.py -q` (must also regress: wave-2 full command).

- **Pass criterion**: exit code 0.

### 3. Note on why no new behavioral tests are needed

The migration is pure move + wire re-connection: registry behavior (`register_language` override semantics, `resolve_filetype` boundary inputs `.PY`/`c++`/`""`/`"."`, `mock.patch.dict` isolation, extension-example end-to-end) is already fully covered by existing cases (`test_highlight.py` :132–230, `test_ts_backend.py` :450–920, `test_extension_examples.py` full set), and wave-2's full regression is the proof of behavioral invariance; do not duplicate cases.

## VIII. Touched Architecture-Boundary Clauses and Guard Mapping

| Clause/Guard | Relationship |
|---|---|
| §三.5 leaf-package limited re-export exception | Package-root API surface unchanged symbol-for-symbol; the exception note in the docstring preserves the "architecture-boundaries" string (guard #24 `test_leaf_package_reexports_carry_exception_note` stays green) |
| §三.7 / A11 file size | `langdefs.py` ≤ 800 lines hard constraint (guard #27 `test_source_files_within_size_threshold`; no new exception added) |
| R2 / R6 / R8 | No new Protocol / TYPE_CHECKING / Any; zero impact (guards #1/#3/#4 green) |
| R1 / R3 / R4 / R5 / R7 / R11–R13 | Not involved (L0 intra-package wire re-connection, no cross-layer edge change), covered by full architecture regression |
| New guard #28 | See §七.1 |

## IX. Risk List and Rollback Path

| # | Risk | Probability/Impact | Mitigation |
|---|---|---|---|
| 1 | `langdefs.py` docstring rewrite exceeds the line budget (794 + Δ > 800) | Low/Low | Budget ≤ 6 lines written into wave-1 change 2; acceptance command adds a line-count check: `.venv/Scripts/python.exe -c "import pathlib; print(len(pathlib.Path('yate/editor_syntax/langdefs.py').read_text(encoding='utf-8').splitlines()))"`; if exceeded, compress the docstring wording, do not register an exception |
| 2 | Test re-binding misses some `regex_backend.<registry symbol>` | Low/Medium | AttributeError fails loudly (no silent compatibility layer); wave-2 full pytest catches it; §六 already lists points file-by-file, line-by-line |
| 3 | Third-party/existing plugins directly `from yate.editor_syntax.regex_backend import LangSpec` | Low/Medium | This path was never documented in the manual (manual only documents the package-root form, `yate/docs/extensions.en.md:307`); the api.highlight bridge (`services/extensions.py`) is unaffected; it is an undocumented internal surface, accept the breakage and leave a trail in the CHANGELOG generation flow via the refactor commit |
| 4 | Circular import | Very low/High | `langdefs` depends only on stdlib and sits at the deepest point of the dependency graph; `regex_backend`/`ts_backend/languages` point one-way down; wave-1 pyright + import smoke test (`pytest` collection imports everything) proves acyclic |
| 5 | Relative-import/package-discovery issue (after git mv) | Very low/Medium | Same-directory rename, no package-boundary change; double-verified by pytest collection and pyright |
| 6 | Architecture-test count drift (27→28 not synced to rule doc) | Low/Low | wave-3 change 10 and the guard case land in the same wave, comparison table synced |

**Rollback path**: the whole change is a single commit (branch `ref/editor-syntax-langdefs`), rollback at the git level suffices —

- Before merge: `git reset --hard <pre-refactor commit>` (or delete the branch and rebuild the worktree state);

- After commit: `git revert <that commit>`;

- File-level verification: the rename detection of `git mv` makes `git log --follow yate/editor_syntax/langdefs.py` still point to `regex_langdefs.py` history after rollback, with no history-breaking risk.

## X. Closing Backfill (2026-10-09 measured)

| Gate | Command (worktree root, `.venv\Scripts\python.exe`) | Measured result | Exit code |
|---|---|---|---|
| wave-1 | `pyright yate/` | 0 errors, 0 warnings | 0 |
| wave-1 line count | `python -c "...splitlines()"` | `langdefs.py` = 796 lines ≤ 800, no exception registered | — |
| wave-2 | `pytest tests/ -q` | all green (all behavioral cases pass after the three-file re-binding) | 0 |
| wave-3 | `pytest tests/test_architecture.py -q` | **28 passed** (27→28) | 0 |
| full | `pyright yate/ tests/ tools/` | 0 errors, 0 warnings, 0 informations | 0 |
| full | `pytest tests/ -q` | all green | 0 |
| coverage | `pytest tests --cov=yate --cov-branch --cov-report=term --cov-fail-under=75` | Total coverage: 91.43% ≥ 75 | 0 |
| negative drill | temporarily inject `from yate.editor_syntax.regex_backend import lang_for` into `ts_backend/languages.py` | guard #28 FAILED (reports the injected line precisely), byte-level revert restores green, diff has no drill residue | — |

Review and iteration record: code-review-expert review conclusion **no blocker / major**; all 4 minors handled on the spot:

1. `tests/test_highlight.py` dual aliases (`langdefs` + `reg`) collapsed to the single `reg`; the identity guard switched to `reg` accordingly;

2. Architecture guard #28 adds `ImportFrom.level > 0` relative-import expansion, closing the bypass surface of `from ..regex_backend import x`;

3. architecture-boundaries.md §三.7 historical narrative adds a parenthetical note on the langdefs lift-up (the original `regex_langdefs.py` path no longer exists);

4. This section backfilled.

Deviation record:

- wave-1's pyright ran at `yate/` scope (tests were expected red then); the full scope was re-run in wave-3 (0 diagnostics);

- The wave-1 change 3 wording "keep only the single `lang_for` dependency edge" is corrected to two symbols `LangSpec, lang_for` — the tokenization-engine function signature annotations use `LangSpec` (`regex_backend.py` :104/:153), so the type import is necessary;

- wave-3's file changes were written early by the main agent while waiting for the wave-2 sub-agent to land (files do not overlap), and the wave-checkpoint order is unchanged: pyright → pytest → architecture → coverage all pass in sequence;

- The three waves landed as a single commit with message `refactor(editor-syntax): lift the language registry to package-top langdefs`.
