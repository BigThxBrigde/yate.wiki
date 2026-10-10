# editor_syntax Language Registry Lift-up — Implementation Plan

- Branch: `ref/editor-syntax-langdefs` (worktree sandbox, repo root is the worktree root)

- Plan path: `.trae/documents/editor-syntax-langdefs-plan.md` (main plan, single file, user has decided no sub-plan directory needed)

- Trigger criteria (plan-before-execute §一): changes span ≥ 3 files (this plan touches 9, see §六); cross-module (4 modules within the editor_syntax package move together); multi-option selection (naming, compatibility layer, git mv). → Must plan first.

- Judgment note: All changes occur **inside the L0 leaf package `editor_syntax`** (lifting from within-package modules to package-top modules), adding no new cross-layer dependency edges and touching no L1–L4; under the large-task criteria (multiple low-level modifications) this would normally be split into a sub-plan directory, but the main agent has explicitly instructed a single-file main plan, and the plan uses an execution-wave table (§六) to carry the wave constraints.



## I. Investigation Evidence List (file:line-level facts)



1. `yate/editor_syntax/regex_langdefs.py` (794 lines, `splitlines` basis) holds the complete registry: `LangSpec` (:42), `_LANGUAGES` (:239), `_NAME_TO_KEY` (:244), `register_language` (:247), `lang_for` (:747), `resolve_filetype` (:755), `language_name` (:770), `available_filetypes` (:776), `format_filetype_candidates` (:781); pure stdlib dependency (only `dataclasses`), `__all__` (:20–34) explicitly exports the two private dicts.

2. `yate/editor_syntax/regex_backend.py` (500 lines):

   - :35–45 imports 9 symbols from `regex_langdefs` (`lang_for` + 8 pure-forwarding symbols);

   - :48–61 `__all__` re-exports the 8 registry symbols (re-export compatibility layer);

   - the module's **only** actual call is to `lang_for` (:442 and :493, the two tokenize paths that fetch the spec); `available_filetypes` / `format_filetype_candidates` / `language_name` / `resolve_filetype` / `register_language` / `_LANGUAGES` / `_NAME_TO_KEY` have **zero calls** within the module body — they appear only in the import block and `__all__` (full-text grep evidence).

3. `yate/editor_syntax/ts_backend/languages.py:31`: `from yate.editor_syntax.regex_backend import LangSpec, lang_for, register_language` — the ts backend reaches across the regex tokenizer engine to borrow the registry, **the dependency smell to be eliminated this time**; the rest of the ts_backend package (backend.py:25–33) does not touch regex_backend.

4. Consumers of the filetype utility functions all import via the **package root** `from yate.editor_syntax import ...`, and all live outside the syntax layer:

   - `available_filetypes`: `yate/services/extensions.py:49–54` (:192 used), `yate/flows/prompt_completion.py:14` (:76, :92 used);

   - `format_filetype_candidates`: `yate/commands.py:17` (:317), `yate/editor.py:35` (:853), `yate/diagnostics.py:313` (lazy import inside function, :335 used);

   - `resolve_filetype`: `yate/editor.py:37` (:848), `yate/diagnostics.py:313` (:321);

   - `language_name`: `yate/commands.py:17` (:313), `yate/editor.py:36` (:858);

   - `lang_for` / `register_language` / `LangSpec`: `ts_backend/languages.py:31`, `services/extensions.py:49–54` (api.highlight.register bridge, :169/:181/:187).

   - `tools/` directory grep: zero hits (no script consumers).

5. Test binding surface (all reference `regex_backend` module attributes):

   - `tests/test_highlight.py`: :10 `from yate.editor_syntax import regex_backend as hl`; accesses via `hl.*` `lang_for` (:125/:148/:196/:210/:215/:219), `resolve_filetype` (:132–156/:197/:228–229), `language_name` (:160–162), `available_filetypes` (:166/:198/:230), `LangSpec` (:14/:189/:213), `register_language` (:195/:214/:217), plus `tokenize_document` (tokenize assertions, ~20 sites) and `hl.Token` (:14);

   - `tests/test_ts_backend.py`: :24 imports regex_backend; `regex_backend._LANGUAGES` (:450/:895, `mock.patch.dict`), `_NAME_TO_KEY` (:451/:772/:896), `regex_backend.lang_for` (:784/:920); `regex_backend.tokenize_document` (:378/:418, tokenizer belongs to regex_backend, untouched);

   - `tests/test_extension_examples.py`: :29 import; `regex_backend._LANGUAGES` (:79/:86/:87), `_NAME_TO_KEY` (:80/:88/:89), `regex_backend.lang_for` (:159/:162/:191);

   - `tests/test_syntax_engine.py`: only uses `regex_backend.tokenize_document` and internal state machine `_S_TRIPLE_DQ` etc. (:312–331), **does not bind registry symbols, zero changes**.

6. Package root `yate/editor_syntax/__init__.py`: :28–36 re-exports 7 registry symbols from `regex_backend`; module docstring :17–22 declares this as the leaf-package public-API exception from architecture-boundaries §三.5 (guard `test_leaf_package_reexports_carry_exception_note` asserts docstring contains the word "architecture-boundaries", `tests/test_architecture.py:888–900`).

7. Documentation surface (grep all `*.md` in repo):

   - `yate/docs/` bilingual manuals have **zero hits** for `regex_langdefs` / `regex_backend`; `extensions.en.md:307` / `extensions.zh.md:281` teach plugins `from yate.editor_syntax import LangSpec` (package-root import, unchanged after migration); both manuals mention `yate/editor_syntax/ts_backend/languages.py` (en:421 / zh:386) only as a path description, not concerning this symbol ownership;

   - `README.md:236` / `README.zh.md:254` describe `editor_syntax/` directory in general terms ("regex tokenizer backend"), no module names listed, no change needed;

   - `CHANGELOG.md:3` / `CHANGELOG.zh.md` headers note generation by `python -m tools.changelog`, "do not edit by hand"; grep zero hits for `regex_langdefs`.

8. Size threshold: `tests/test_architecture.py:213` `MAX_SOURCE_LINES = 800`, :528–546 guard. `regex_langdefs.py` is currently **794 lines**; after the lift-rename with docstring rewrite, the net line-budget increase is only **≤ 6 lines**.

9. Architecture tests currently have **27 cases** (architecture-boundaries §六), among which the relevant guards are: `test_source_files_within_size_threshold` (A11), `test_leaf_package_reexports_carry_exception_note` (package-root docstring keyword), `test_no_type_checking` (R6), `test_no_banned_identifier_names` (naming guard).



## II. Goals and Non-Goals



### Goals



1. Lift the language registry to the package-top shared module `yate/editor_syntax/langdefs.py`: `LangSpec`, `_LANGUAGES`, `_NAME_TO_KEY`, `register_language`, `lang_for`, `resolve_filetype`, `language_name`, `available_filetypes`, `format_filetype_candidates` (including all lexicon constants and the `_spec` / `_css_family` private constructors) migrate wholesale via `git mv`, preserving file history.

2. Eliminate the dependency edge at `ts_backend/languages.py:31` that reaches across `regex_backend` to borrow the registry: ts_backend and regex_backend depend on `langdefs` **in parallel**.

3. Converge `regex_backend.py` into a pure tokenizer engine: keep only the `lang_for` dependency edge to the registry, delete the 8-symbol forwarding import at :35–45 and the corresponding re-export entries in `__all__`.

4. The public API surface of the package root `yate/editor_syntax/__init__.py` stays symbol-by-symbol unchanged (`from yate.editor_syntax import LangSpec` etc. continue to hold, import source now points to `langdefs`).

5. Test bindings are synchronized to point at `langdefs`; add a guard in `tests/test_architecture.py` to harden "ts_backend must not import regex_backend".

6. Maintain all gates: pyright strict zero diagnostics, pytest all green, architecture tests 28 cases all green, coverage `--cov-fail-under=75`.



### Non-Goals



1. Do not turn `regex_backend` into a sub-package, do not mirror a ts/regex dual-directory structure (user has rejected, see §四.A).

2. Do not change any tokenization behavior, registry data, `register_language` semantics, or engine backend-selection logic; pure move + wire reconnection.

3. Do not add `Protocol` / `TYPE_CHECKING` / `Any` / compatibility shim; do not change `services/extensions.py` (it only depends on the package root).

4. Do not touch `editor_view/highlighting.py` (only mentions LangSpec in comments, no import).

5. Do not change `yate/docs/` bilingual manuals and CHANGELOG (evidence conclusion see §四.E).



## III. Conclusions on Two Analysis Questions



### Q1 Should all public functions be lifted up — Conclusion: **all lifted up** (`available_filetypes` / `format_filetype_candidates` / `language_name` / `resolve_filetype` migrate into `langdefs.py` together with the registry)



Rationale (all from §一 evidence):



1. **Zero in-body calls in regex_backend**: regex_backend.py has no call sites for these four functions in its body (full-text grep shows them only in the import block :39–44 and `__all__` :52–57); the tokenizer engine truly consumes only `lang_for` (:442/:493). The only support for "leaving them in regex_backend" is the re-export compatibility layer, and that layer is exactly what this change removes.

2. **Consumer semantics do not belong to the tokenizer engine**: all callers of the four functions are in L3 / the service layer (`editor.py` :set filetype path, `commands.py` :filetype report, `diagnostics.py` syntax-section report, `flows/prompt_completion.py` completion candidates, `services/extensions.py` api.highlight bridge); they consume the "registry query" capability, not the "line-by-line tokenization" capability. Registry query belongs to the registry module and shares the same source and table as `lang_for` (`resolve_filetype` reads `_LANGUAGES`/`_NAME_TO_KEY` directly; `language_name`/`format_filetype_candidates`/`available_filetypes` are built on top of `lang_for`/`resolve_filetype`) — splitting them apart would only create a second cross-module borrow.

3. **Parallel-dependency requirement**: the user's direction is for both backends to depend on the registry in parallel. If the four functions stay in regex_backend, a future ts_backend or new backend that needs `resolve_filetype` would revive the same smell (ts_backend already actually borrowed `lang_for`, a cautionary precedent).

4. **Zero public-API change**: the four functions were already exported via the package root; after the lift, the package-root re-export source changes from `regex_backend` to `langdefs`, and the `from yate.editor_syntax import ...` plugin surface and L3 import surface stay symbol-by-symbol unchanged, zero changes to consumer code.



### Q2 Module naming — Conclusion: **`langdefs.py`**



| Candidate | Ruling | Rationale |
|---|---|---|
| `langdefs.py` | **Adopted** | Directly inherits from the source `regex_langdefs.py` (minimal rename after git mv, blame/history traceable); two-syllable short name, consistent with same-package `tokens.py` / `engine.py` naming style (python-coding-style §1.2 module snake_case + project's actual short-name convention); "language definitions" precisely covers the module content (LangSpec definition + built-in language table + query tools) |
| `langspec.py` | Rejected | Named after a single dataclass, but the module body is a registry of 60+ languages and four query functions; `LangSpec` is only one of its types; name does not match content |
| `languages.py` | Rejected | Collides semantically with `ts_backend/languages.py`: the latter is **tree-sitter grammar-pack registration and discovery** (BUILTIN_PACKS/load_language), while the former is a **lexical-spec registry**; two same-name-but-different-meaning modules at the same layer would inevitably mislead navigation and grep; moreover, the docstring of ts_backend/languages.py (:10–12) itself needs to reference the "shared registry" concept, and same names would make cross-references unclear |
| `lang_registry.py` | Rejected | The module is more than just a registry dict (it also has LangSpec definition, lexicon constants, query tools); "registry" does not cover it all; three-word long name deviates from the short-name style of `tokens.py` / `engine.py` |



## IV. Alternative Options and Rejection Rationale



### A. Full-package mirror sub-package option (turn regex_backend into a sub-package mirroring ts_backend structure) — Rejected



Already rejected by the user (decided in the previous round of discussion). Additional technical rejection rationale: the regex backend is a single-module responsibility (one 500-line tokenizer + one 794-line definition table), too small to justify a package structure; mirroring would add a `regex_backend/` directory and an `__init__` facade layer, changing 9 import sites for symmetry's sake alone, violating "Simple is better than complex".



### B. Keep regex_backend re-export compatibility layer option (regex_backend continues to forward registry symbols, tests unchanged) — Rejected



1. **The compatibility layer is the smell itself**: the problem at `ts_backend/languages.py:31` is not "borrowed a symbol", but "borrowed a symbol via the regex tokenizer engine as an intermediary". Keeping the re-export only changes the entry name of the dependency-graph smell; goal 2 of the plan directly fails.

2. **Two equivalent import paths** violate "one obvious way": `from yate.editor_syntax.langdefs import lang_for` and `from yate.editor_syntax.regex_backend import lang_for` coexisting, future contributors cannot tell which is the authoritative source.

3. **pyright strict noise**: regex_backend would long-term import 8 symbols it never uses itself and maintain the `__all__` declaration (the current state :35–61 is exactly this), pure liability.

4. **The real external contract is at the package root**: the plugin manual only records `from yate.editor_syntax import LangSpec` (`yate/docs/extensions.en.md:307`); regex_backend's re-export was a temporary bridge built for the existing test surface when wave-a split the package (regex_backend.py:11–15 docstring says "re-exported here for API compatibility" itself); after removing the bridge, the `mock.patch.dict` binding rename would immediately AttributeError — **loud failure is better than silent compatibility**, which is exactly the exposure we want.

5. The change cost is controllable: only 3 test files with ~30 attribute-prefix sites need syncing (§六 wave-2 lists them precisely), paid off in one go.



### C. Directly change test imports option (lift-up + tests synchronously rebind to `langdefs`) — **Adopted**



This is wave-2 of the plan. Rationale: opposite to B, it makes the test bindings follow ownership (the dict object patched by `mock.patch.dict` now has only one true identity `langdefs._LANGUAGES`); the package-root public API surface is untouched, external plugins and L3 consumers are unaware; the change lands in one shot, no intermediate state.



### D. New file vs `git mv` — Conclusion: `git mv yate/editor_syntax/regex_langdefs.py yate/editor_syntax/langdefs.py`



95% of content unchanged (only docstring and `__all__` comments slightly adjusted); git mv preserves blame history and rename detection; a new file would mark the 794-line lexicon as entirely new, permanently losing line-level provenance. After `git mv`, follow with one docstring edit, and git automatically recognizes it as a rename.



### E. Documentation decisions (docstring and bilingual manuals / CHANGELOG)



- **docstrings that must be synchronized** (4 sites):

  1. `yate/editor_syntax/langdefs.py:1–14` module header — rewrite from "the language registry of the regex backend" to "shared language registry of the syntax layer, depended on in parallel by the regex and ts backends"; :20–34 `__all__` internal comments (:22–25) change from "re-exported by ``regex_backend`` for the existing test surface" to "tests bind these very objects via ``mock.patch.dict`` / in-place clear-update";

  2. `yate/editor_syntax/regex_backend.py:1–15` module header — :11–15 paragraph change from "registry lives in regex_langdefs and is re-exported here" to "registry lives in the package-top ``langdefs`` (shared with ts_backend); this module keeps only the tokenizer engine and consumes ``lang_for``";

  3. `yate/editor_syntax/__init__.py:1–23` module header — :8–15 backend description and :17–22 re-export exception statement rewritten to "registry lives in ``langdefs``, both backends depend on it in parallel"; **hard constraint**: after rewriting, the literal "architecture-boundaries" must be retained (guard `test_leaf_package_reexports_carry_exception_note`, `tests/test_architecture.py:888–900`);

  4. `yate/editor_syntax/ts_backend/languages.py:1–18` module header — :10–12 "the canonical language name from the regex registry" changed to "from the shared language registry (``yate.editor_syntax.langdefs``)".

- **Bilingual manuals**: no change needed. grep all `*.md` shows zero hits for `regex_langdefs` / `regex_backend`; the plugin import recorded in the manuals is package-root form (`from yate.editor_syntax import LangSpec`), untouched this time. The bilingual-sync hard constraint is not triggered (no manual content needs changing, so there is no risk surface of changing only half).

- **CHANGELOG.md / CHANGELOG.zh.md**: generated by `python -m tools.changelog` (`CHANGELOG.md:3`), the plan does not hand-edit; if a refactor entry needs registering, it goes through the generation flow via the refactor commit message, with bilingual guaranteed by the tool.

- **README / README.zh**: directory descriptions are general, do not name module files, no change.



## V. Target Structure and Dependency Direction (Mermaid)



### Before migration (smell: ts reaches across _regex_ to borrow the registry)



```mermaid

flowchart TD

    L3["L3/service layer<br/>editor.py / commands.py / diagnostics.py<br/>flows/prompt_completion.py / services/extensions.py"]

    ROOT["editor_syntax/__init__.py<br/>(package-root re-export)"]

    ENGINE["engine.py"]

    RB["regex_backend.py<br/>(tokenizer engine + re-export compatibility layer)"]

    RLD["regex_langdefs.py<br/>(LangSpec + registry + filetype tools)"]

    TSL["ts_backend/languages.py<br/>(grammar-pack registration and discovery)"]

    L3 --> ROOT

    ROOT --> RB

    ROOT --> ENGINE

    ENGINE --> RB

    ENGINE --> TSL

    RB --> RLD

    TSL -.->|"⚠ reach-across borrow<br/>LangSpec/lang_for/register_language"| RB

    style TSL fill:#ffcdd2

```



### After migration (two backends depend on langdefs in parallel)



```mermaid

flowchart TD

    L3["L3/service layer<br/>editor.py / commands.py / diagnostics.py<br/>flows/prompt_completion.py / services/extensions.py"]

    ROOT["editor_syntax/__init__.py<br/>(package-root re-export, API surface unchanged)"]

    ENGINE["engine.py"]

    RB["regex_backend.py<br/>(pure tokenizer engine, only lang_for)"]

    LD["langdefs.py<br/>(LangSpec + registry + filetype tools)"]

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



Key point: `langdefs` stays stdlib-only (only `dataclasses`), a deeper leaf; `regex_backend → langdefs` (1 edge), `ts_backend/languages → langdefs` (3 symbols) are completely parallel, neither borrows through the other; acyclic.



## VI. Step-by-step Implementation Plan (execution waves)



Total changed-file table (exclusive list, no overlap between waves):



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
| wave-3 | `.trae/rules/architecture-boundaries.md` | rules doc sync |



Wave constraint: the three waves execute **serially** (same executor, same commit unit; pytest going red mid-wave-1 is an expected state; waves are verification checkpoints, not independent commits). Each wave's acceptance command uniformly uses the worktree sandbox interpreter (written below with worktree-root relative paths per doc-conventions §五, no drive-letter absolute paths, semantically equivalent to `d:\Programming\yate-editor-syntax-langdefs\.venv\Scripts\python.exe`).



### wave-1: Atomic source switch (git mv + three import-source reconnections)



**Input**: §一 evidence 1–3, 6; §四.D/E decisions.



**Change 1 — git mv**:

```

git mv yate/editor_syntax/regex_langdefs.py yate/editor_syntax/langdefs.py

```



**Change 2 — `yate/editor_syntax/langdefs.py` (after migration)**:

- Rewrite module docstring :1–14 (wording per §四.E.1, stating parallel dependency of two backends, import direction still one-way, stdlib-only unchanged);

- Rewrite `__all__` internal comments :22–25 (per §四.E.1);

- **The other 780 lines unchanged to the letter** (lexicon, `_spec`, `_css_family`, registry calls, `__all__` entries as-is);

- **Line-count hard constraint**: after landing ≤ 800 lines (currently 794, docstring net increase ≤ 6 lines; if over, compress the docstring wording, **do not** register a SIZE_EXEMPT_FILES exemption).



**Change 3 — `yate/editor_syntax/regex_backend.py`**:

- :35–45 import block converges to `from yate.editor_syntax.langdefs import lang_for` (delete the other 8 symbols);

- :48–61 `__all__` deletes the eight entries `LangSpec`, `_LANGUAGES`, `_NAME_TO_KEY`, `available_filetypes`, `format_filetype_candidates`, `language_name`, `register_language`, `resolve_filetype`, keeping `tokenize_document` / `tokenize_document_with_states` / `tokenize_line`;

- :1–15 module-header docstring rewritten per §四.E.2;

- :442/:493 `lang_for` calls and all tokenizer logic unchanged.



**Change 4 — `yate/editor_syntax/__init__.py`**:

- :28–36 import source `from yate.editor_syntax.regex_backend import (...)` changed to `from yate.editor_syntax.langdefs import (...)`, the seven symbols one-by-one unchanged;

- :39–51 `__all__` unchanged (API surface frozen symbol-by-symbol);

- :1–23 module header rewritten per §四.E.3 (retain the word "architecture-boundaries").



**Change 5 — `yate/editor_syntax/ts_backend/languages.py`**:

- :31 changed to `from yate.editor_syntax.langdefs import LangSpec, lang_for, register_language`;

- :1–18 module header :10–12 rewritten per §四.E.4;

- :272 `register_language(LangSpec(name=key), *extensions)` and :352 `lang_for(key)` calls unchanged.



**Output**: dependency graph reaches §五 "after migration" form; tests not yet synced, pytest must go red (`regex_backend._LANGUAGES` etc. attribute access AttributeError) — **expected state, not committed**.



**Acceptance command** (wave-1 exit criterion):

```

.venv/Scripts/python.exe -m pyright yate/ tests/ tools/

```

Pass criterion: exit code 0, zero diagnostics. (pyright gives static proof that after re-export removal regex_backend has only self-used imports, and the package root and ts_backend pointing at langdefs are type-consistent; tests/ still referencing `regex_backend._LANGUAGES` will surface here as a diagnostic, expected, eliminated in wave-2.)



### wave-2: Test binding synchronization (3 test files, ~30 prefix rewrites)



**Input**: §一 evidence 5.



**Change 6 — `tests/test_highlight.py`**:

- :10 keep `from yate.editor_syntax import regex_backend as hl` (for tokenizer assertions); after it add `from yate.editor_syntax import langdefs as reg` (for registry assertions) — `hl` from now on only carries tokenizer behavior, `reg` only carries registry behavior, intent split in two;

- :14 `_kinds` signature `list[hl.Token]` changed to `list[Token]`, and add `from yate.editor_syntax.tokens import Token` in the import area (Token no longer borrowed via regex_backend attribute);

- Registry assertion prefix rewrite (`hl.` → `reg.`, only for these six symbols): `hl.lang_for` (:125/:148/:196/:210/:215/:219), `hl.resolve_filetype` (:132–156/:197/:228–229), `hl.language_name` (:160–162), `hl.available_filetypes` (:166/:198/:230), `hl.LangSpec` (:189/:213), `hl.register_language` (:195/:214/:217);

- All `hl.tokenize_document` calls and tokenizer assertions unchanged.



**Change 7 — `tests/test_ts_backend.py`**:

- :24 import line add `langdefs`: `from yate.editor_syntax import available_filetypes, engine, langdefs, regex_backend, ts_backend` (regex_backend retained, :378/:418 tokenizer assertions still use it);

- Attribute prefix rewrite: `regex_backend._LANGUAGES` → `langdefs._LANGUAGES` (:450/:895), `regex_backend._NAME_TO_KEY` → `langdefs._NAME_TO_KEY` (:451/:772/:896), `regex_backend.lang_for` → `langdefs.lang_for` (:784/:920);

- `mock.patch.dict` semantics unchanged: what is patched is the dict object on the `langdefs` module, the same true identity that production code `register_language` writes to.



**Change 8 — `tests/test_extension_examples.py`**:

- :29 import line changed to `from yate.editor_syntax import engine, langdefs, resolve_filetype, tokenize_document` (regex_backend no longer referenced, removed);

- Attribute prefix rewrite: `regex_backend._LANGUAGES` → `langdefs._LANGUAGES` (:79/:86/:87), `_NAME_TO_KEY` → `langdefs._NAME_TO_KEY` (:80/:88/:89), `regex_backend.lang_for` → `langdefs.lang_for` (:159/:162/:191).



**Output**: all test bindings point at the true module.



**Acceptance command** (wave-2 exit criterion):

```

.venv/Scripts/python.exe -m pytest tests/ -q

```

Pass criterion: exit code 0, all green (including existing test_highlight / test_ts_backend / test_extension_examples / test_syntax_engine full behavior cases — this wave is the behavioral proof that "migration changed zero behavior").



### wave-3: Architecture guard + rules doc sync + full gate



**Change 9 — `tests/test_architecture.py` new guard case** (detail see §七.1):

- Add `test_ts_backend_never_imports_regex_backend` (AST static evidence, scans all `*.py` in `yate/editor_syntax/ts_backend/`); case count 27 → 28.



**Change 10 — `.trae/rules/architecture-boundaries.md` sync**:

- §六 case count three occurrences of "27" → "28" (§六 first sentence, comparison-table title, negative-trial footnote if any);

- §六 comparison table add row 28: `test_ts_backend_never_imports_regex_backend` | registry ownership (langdefs parallel dependency, ts forbidden to borrow regex);

- §一 (dependency-direction list) or §六 add a clause: "`editor_syntax`'s language registry belongs to package-top `langdefs.py`; `regex_backend` and `ts_backend` depend on it in parallel, `ts_backend/*` is forbidden to import `regex_backend` (guard: §六 #28)".



**Output**: guard hardened + rules consistent with code.



**Acceptance command** (wave-3 = final full gate, plan-before-execute §二.5):

```

.venv/Scripts/python.exe -m pyright yate/ tests/ tools/

.venv/Scripts/python.exe -m pytest tests/test_architecture.py -q

.venv/Scripts/python.exe -m pytest tests/ -q

.venv/Scripts/python.exe -m pytest tests --cov=yate --cov-branch --cov-report=term-missing --cov-fail-under=75

```

Pass criterion: all four commands exit code 0; architecture tests `28 passed`; coverage ≥ 75.



**Commit**: the three waves land as one commit (suggested message `refactor(editor-syntax): lift the language registry to package-top langdefs`); after commit run `python -m tools.changelog` as needed for the generation flow (§四.E).



## VII. Tests and Verification Plans to Add



### 1. `tests/test_architecture.py::test_ts_backend_never_imports_regex_backend`



- **Verification goal**: harden the structural conclusion of this refactor — the two backends depend on `langdefs` in parallel, `ts_backend` must no longer reach across `regex_backend` to borrow the registry (exactly the edge at `ts_backend/languages.py:31` is eliminated, preventing regression).

- **Preconditions and fixture**: none (static evidence, same shape as existing R3/R4 AST guards; reuse the file's existing import-parsing helper `_module_imports` or the same `ast.walk` traversal).

- **Steps (arrange/act)**: traverse all `*.py` under `yate/editor_syntax/ts_backend/`, parse each file's import statements (`ast.Import` and `ast.ImportFrom` both forms, with `ImportFrom.level > 0` relative imports also expanded for checking).

- **Assertion**: no import resolving to `yate.editor_syntax.regex_backend` (or a sub-module prefixed by it) exists anywhere; on violation, fail the assertion with a `(path, lineno)` list. The guard surface is a whitelist-style negative assertion: ts_backend may only depend on `langdefs` / `tokens` / `ts_backend.*` / stdlib / `yate.logs`.

- **Positive/negative paths**: positive = current code all green; negative (negative trial) = temporarily add back `from yate.editor_syntax.regex_backend import lang_for` in `ts_backend/languages.py`, confirm this case turns red, then revert (trial leaves no trace).

- **Verification command**: `.venv/Scripts/python.exe -m pytest tests/test_architecture.py -q` (must also regress: full `pytest tests/ -q`).

- **Pass criterion**: exit code 0, `28 passed`; in the negative trial exit code non-zero (interception effective).

- **Guard ownership**: not an existing R1–R13 clause, a newly added structural clause this time, registered into architecture-boundaries §六 (change 10).



### 2. `tests/test_highlight.py::test_package_root_reexports_bind_langdefs_objects` (lightweight identity guard)



- **Verification goal**: the package-root public API surface (architecture §三.5 leaf-package re-export exception) binds symbol-by-symbol to the `langdefs` true identity, preventing a future someone from changing the package-root import source back to regex_backend or another intermediate layer and silently drifting the API surface.

- **Preconditions and fixture**: none.

- **Steps**: `from yate.editor_syntax import LangSpec, available_filetypes, format_filetype_candidates, lang_for, language_name, register_language, resolve_filetype` together with `from yate.editor_syntax import langdefs` in the same scope, compare `is` identity one by one.

- **Assertion**: all seven symbols `root is langdefs.<same name>` (object identity, not just equality).

- **Verification command**: `.venv/Scripts/python.exe -m pytest tests/test_highlight.py -q` (must also regress: wave-2 full command).

- **Pass criterion**: exit code 0.



### 3. Note on why no new behavior tests are needed



The migration is a pure move + wire reconnection: registry behavior (`register_language` override semantics, `resolve_filetype` boundary inputs `.PY`/`c++`/`""`/`"."`, `mock.patch.dict` isolation, extension-example end-to-end) is already fully covered by existing cases (`test_highlight.py` :132–230, `test_ts_backend.py` :450–920, `test_extension_examples.py` full suite); wave-2's full regression is the proof of behavior invariance; no duplicate cases.



## VIII. Touched Architecture-Boundary Clauses and Guard Mapping



| Clause/Guard | Relation |
|---|---|
| §三.5 leaf-package limited re-export exception | Package-root API surface symbol-by-symbol unchanged; exception note docstring retains "architecture-boundaries" (guard #24 `test_leaf_package_reexports_carry_exception_note` stays green) |
| §三.7 / A11 file size | `langdefs.py` ≤ 800 lines hard constraint (guard #27 `test_source_files_within_size_threshold`; no new exemption) |
| R2 / R6 / R8 | No new Protocol / TYPE_CHECKING / Any; zero impact (guards #1/#3/#4 green) |
| R1 / R3 / R4 / R5 / R7 / R11–R13 | Change does not involve (L0 package-internal wire reconnection, no cross-layer edge change), covered by full architecture regression |
| New guard #28 | See §七.1 |



## IX. Risk List and Rollback Path



| # | Risk | Probability/Impact | Mitigation |
|---|---|---|---|
| 1 | `langdefs.py` docstring rewrite exceeds line budget (794 + Δ > 800) | Low/Low | Budget ≤ 6 lines written into wave-1 change 2; acceptance command adds line check: `.venv/Scripts/python.exe -c "import pathlib; print(len(pathlib.Path('yate/editor_syntax/langdefs.py').read_text(encoding='utf-8').splitlines()))"`; if over, compress the docstring wording, do not register an exemption |
| 2 | Test rebind misses some `regex_backend.<registry symbol>` | Low/Medium | AttributeError fails loudly (no silent compatibility layer); wave-2 full pytest catches it; this plan §六 already lists point-by-point per file per line |
| 3 | Third-party / existing plugin directly does `from yate.editor_syntax.regex_backend import LangSpec` | Low/Medium | This path was never documented in the manual (manual only documents package-root form, `yate/docs/extensions.en.md:307`); api.highlight bridge (`services/extensions.py`) unaffected; it is an undocumented internal surface, accept the breakage and leave a trace in the CHANGELOG generation flow via the refactor commit |
| 4 | Circular import | Very low/High | `langdefs` depends only on stdlib, sits at the deepest point of the dependency graph; `regex_backend`/`ts_backend/languages` point one-way; wave-1 pyright + import smoke test (`pytest` collection is a full import) proves no cycle |
| 5 | Relative-import / package-discovery issue (after git mv) | Very low/Medium | Same-directory rename, no package-boundary change; double-verified by pytest collection and pyright |
| 6 | Architecture-test count drift (27→28 not synced to rules doc) | Low/Low | wave-3 change 10 and guard case land in the same wave, comparison table synced |



**Rollback path**: this change is a single commit (branch `ref/editor-syntax-langdefs`), rollback at the git level suffices —

- Before merge: `git reset --hard <pre-refactor commit>` (or delete the branch and rebuild worktree state);

- After commit: `git revert <that commit>`;

- File-level verification: the rename detection of `git mv` makes `git log --follow yate/editor_syntax/langdefs.py` still point to `regex_langdefs.py` history after rollback, no history-break risk.



## X. Final Backfill (2026-10-09 measured)



| Gate | Command (worktree root, `.venv\Scripts\python.exe`) | Measured result | Exit code |
|---|---|---|---|
| wave-1 | `pyright yate/` | 0 errors, 0 warnings | 0 |
| wave-1 line count | `python -c "...splitlines()"` | `langdefs.py` = 796 lines ≤ 800, no exemption registered | — |
| wave-2 | `pytest tests/ -q` | all green (all behavior cases pass after three-file rebind) | 0 |
| wave-3 | `pytest tests/test_architecture.py -q` | **28 passed** (27→28) | 0 |
| full | `pyright yate/ tests/ tools/` | 0 errors, 0 warnings, 0 informations | 0 |
| full | `pytest tests/ -q` | all green | 0 |
| coverage | `pytest tests --cov=yate --cov-branch --cov-report=term --cov-fail-under=75` | Total coverage: 91.43% ≥ 75 | 0 |
| negative trial | temporarily inject `from yate.editor_syntax.regex_backend import lang_for` into `ts_backend/languages.py` | guard #28 FAILED (precisely reports the injected line), byte-level revert then green again, diff has no trial residue | — |



Review and iteration log: code-review-expert review conclusion — **no blocker / major**; all 4 minors handled on the spot:

1. `tests/test_highlight.py` dual aliases (`langdefs` + `reg`) converged to the single `reg`, identity guard synced to use `reg`;

2. Architecture guard #28 added `ImportFrom.level > 0` relative-import expansion, closing the bypass surface of `from ..regex_backend import x`;

3. `architecture-boundaries.md` §三.7 historical narrative added a langdefs-lift parenthetical (original `regex_langdefs.py` path no longer exists);

4. This section backfilled.



Deviation log:

- wave-1's pyright ran at `yate/` scope (tests were expected red then), the full scope was re-run in wave-3 (0 diagnostics);

- Plan wave-1 change 3 originally "keep only the `lang_for` dependency edge" corrected to two symbols `LangSpec, lang_for` — the tokenizer engine function-signature annotations use `LangSpec` (`regex_backend.py` :104/:153), so the type import is necessary;

- wave-3's file changes were written in advance by the main agent while waiting for the wave-2 sub-agent to land (files do not overlap), the wave-checkpoint order unchanged: pyright → pytest → architecture → coverage all pass in sequence;

- The three waves landed as one commit, message `refactor(editor-syntax): lift the language registry to package-top langdefs`.
