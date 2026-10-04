# syntax-langs-review-fixes-plan (Fixes for the issues listed in `2026-10-04-syntax-langs.md`)

Source review: [`../reviews/2026-10-04-syntax-langs.md`](../reviews/2026-10-04-syntax-langs.md) (issue

IKJLTB branch `enh/syntax-langs` review, conclusion MINOR ISSUES: 0 CRITICAL / 5 WARNING / several SUGGESTION).

worktree: `../yate-syntax-langs`, branch `enh/syntax-langs` (**continuation task, reusing the existing worktree and its

`.venv`**; sandbox self-verification `.venv\Scripts\python.exe -c "import yate; print(yate.__file__)"` →

`D:\Programming\yate-syntax-langs\yate\__init__.py`). The review §1 records that **W3 acceptance was not executed**,

and this plan covers that as well.



## I. Goals and Non-Goals



### Goals



1. Fix the issues in review §2 G1–G8 (gap-filling) and §3 H1–H10 (six-dimension findings) that **can be closed within the existing implementation**;

2. Add two static guards (G4) plus a batch of regression cases to lock down the boundary between "documentation/example promises" and "engine capabilities";

3. Complete the W3 leftover acceptance (`*.py.example` can load, registers successfully, tokenize is non-empty), and solidify it into a test,

   eliminating the "templates are entirely outside any quality gate" (H8) zero-defense situation;

4. Keep all gates green: pyright zero diagnostics + pytest all green + architecture tests 22 passed + coverage ≥75.



### Non-Goals



- No new languages, no new tree-sitter grammar packages, no lifting of the `<0.26` upper bound;

- No adding "keep regex fallback when grammar fails" to `api.syntax.register_tree_sitter` — the review H8 judged

  this promise to be invalid, choosing to **correct the documentation** rather than change implementation semantics (reason in §3.7);

- No introducing tree-sitter grammar for SCSS/LESS (no `tree-sitter-scss`/`-less` on PyPI), only fixing

  the routing (no longer misusing the CSS grammar);

- No markdown inline injections, no separate `.tsx` grammar (same as upstream plan §1 non-goals).



## II. Research Findings (Key Facts, with Measurements)



| Fact | Evidence |
|---|---|
| The review file is in the worktree, not the main repo | `../yate-syntax-langs/.trae/reviews/2026-10-04-syntax-langs.md`; main repo `git worktree list` → `D:/Programming/yate-syntax-langs [enh/syntax-langs]` |
| Sandbox has installed **24 grammar packages** (xml also covers xaml), `tree_sitter` 0.25.2 not blocked by `_BLOCKED_TS` | `.venv\Scripts\python.exe -m pip list`; `languages.py:37-67` |
| The only package **missing** is perl (regex by design), plus `tree_sitter_fsharp` involved in 5 examples | `pyproject.toml` extras, `pack/_common.py:36-62` |
| `fsharp` acceptance objectively cannot run (`tree-sitter-fsharp` not installed) | review §1 W3; `load_language_from_grammar` raises `ValueError` on missing package (`languages.py:285-288`) |
| `@builtin` not registered → `kind is None` → `continue` discards | `languages.py:123-149`, `backend.py:68-71` |
| `SYNTAX_KINDS` does contain `builtin` / `heading` / `emphasis` | `tokens.py:29-44` |
| The `heading` / `emphasis` mapping keys have zero usage inside `queries/` | `markdown.scm:8-13` titles use `@keyword`; `grep @heading\|@emphasis queries/` zero hits |
| `scss`/`less` share the same spec with `css` (`spec.name == "css"`), and `resolve()` looks up by `spec.name` | `regex_backend.py:452-458`, `languages.py:328-334` |
| The review H8 judgment about "keep regex fallback on registration failure" holds | `register_language(LangSpec(name=key), ...)` happens **after** `load_language` succeeds (`languages.py:244-255`) |
| The winner between two captures on the same span is decided by `dict(cursor.captures(...))` key order | `backend.py:157-159` `sorted` is stable + no secondary sort key |
| `:set filetype=` candidates currently 62 keys + 28 names (≈77 deduplicated), full join in two places | `commands.py:274`, `editor.py:823`; truncation wording see `diagnostics.py:329-332` |
| `fsharp` template's `_CAPTURE_MAP={"identifier": "function"}` is dead config | query has no `@identifier` capture; `DEFAULT_CAPTURE_MAP` also has no `identifier` |
| `Path('.gitignore').suffix == ''` → `Document.filetype` falls back to `plaintext` | leading-dot filenames have no suffix (review G3 measured) |



## III. Alternatives and Rejection Reasons



1. **G1 (markdown fence language tag)**

   - ❌ Change `@builtin` at `markdown.scm:17` to `@function.builtin`: the value is still the `builtin` kind,

     but the capture-name semantics become "builtin function", unrelated to "the language tag of a fenced code block";

   - ✅ Add `"builtin": "builtin"` to `DEFAULT_CAPTURE_MAP` (`SYNTAX_KINDS` has `builtin`),

     and let G4's static test solidify "scm capture names must be already registered" as an invariant.

2. **G2 (heading/emphasis dead mappings)**

   - ❌ Delete `heading`: `markdown.scm`'s `atx_h*_marker` / `setext_h*_underline` clearly have nodes available;

   - ✅ Change the heading marker to `@heading` (`SYNTAX_KINDS["heading"] = syn_keyword`, **coloring unchanged**, only the

     contract name changes) and sync the assertion in `tests/test_ts_backend.py:297`; `emphasis` the opposite — block-level markdown

     grammar packages have no inline nodes, no scm will use it, **remove from the mapping table** to avoid "looks supported but is actually ineffective".

3. **G5 (scss/less routing)**

   - ❌ Add a "regex-only" list on the ts side: requires `resolve()` to know the regex side's intent in reverse, an extra layer of coupling;

   - ✅ Split `scss` / `less` into independent `LangSpec` (`name="scss"` / `name="less"`): `resolve()`

     naturally degrades to regex when it can't find a `BUILTIN_PACKS` entry, and the extension keys stay unchanged (documentation wording needs no change).

4. **H2 (`@` always treated as decorator) / H3 (`$(VAR)` not recognized)**

   - ❌ Change `_IDENT_RE` to allow `-`/`@` starts: would affect the lexer matching of all 28 specs;

   - ✅ Add **switches** to `LangSpec` (`at_sigil` / `paren_vars`), enabled only on the specs that need them;

     `api.highlight.spec(**kwargs)` passes straight through to `LangSpec`, extension authors share it, and the bilingual field table is synced.

5. **H5 (same-span dual-capture winner decided by dict order)**

   - ❌ Delete the broad-capture fallback (`c.scm:51` and 7 others `(field_identifier) @property`): tree-sitter queries

     **cannot express "not a call"** (no negation predicate); deleting it means `obj.field` gets no color at all;

   - ❌ Rely on pattern writing order: py-tree-sitter's `captures()` returns a dict whose key order has no cross-version contract;

   - ✅ Add an **explicit secondary sort key** (kind priority table) in `backend.py::_tokens_for_row`,

     write the tie-break rule in the docstring, and add a deterministic unit test. scm unchanged.

6. **H8 (example templates have zero gates)**

   - ❌ Add `.py.example` to `pyproject.toml`'s `include` + pyright: the templates intentionally contain

     teaching code (including "demo-only" dead config); including them in static checks would conflict with §1 non-goals;

   - ✅ Add `tests/test_extension_examples.py`: `ast.parse` all templates (blocks syntax rot) +

     actually execute `setup()` with a stub `ExtensionAPI` and assert successful registration, `tokenize_document` non-empty

     (`fsharp` uses `skipif` due to missing grammar package, `yatesh` needs `.so` so also skip) — this also completes the W3 acceptance.

7. **W3 leftover acceptance (fsharp cannot run)**

   - ❌ Squeeze `tree-sitter-fsharp` into the `[ts]` extras: plan §3.4 clearly states examples only demonstrate the channel,

     not entering the builtin table;

   - ✅ Change the template docstring to **truthfully** state "missing dependency / illegal query = extension load fails and is recorded in

     `record.error`, will not silently fall back to plain text" (H8-1), and express "skip if not installed" via `skipif` in tests.



## IV. Step-by-Step Implementation Plan



### W1 Engine and Registry (main agent, exclusively `yate/`)



- Input: the §2 facts list of this plan.

- Files changed and per-issue mapping:



| File | Change | Corresponding issue |
|---|---|---|
| `yate/editor_syntax/regex_backend.py` | `LangSpec` adds three switches `at_sigil` / `paren_vars` / `hyphenated_idents` wired through `_spec()`; `_tokenize_code_line` emits `property` for `@name` per `at_sigil`; `_code_line_pattern` adds `\$\([^)\n]*\)` and a hyphenated-identifier branch | H2, H3, H10-5 |
| Same | perl adds `func_def_words={"sub"}`; `_PERL_KEYWORDS` dedupes literals; perl/ruby builtin functions moved from `keywords` to `builtins`; remove unreachable entries (`_LUA_TYPES.function` / `_PS_TYPES.switch` / `_PHP_TYPES.static`,`callable`); promote SQL case expansion to named constants `_SQL_KEYWORDS_ALL` etc. | H1, H10-1/2/3/4 |
| Same | `css` / `scss` / `less` split into three independent specs (keys unchanged, names separated); `xaml` adds `_XAML_TYPES` element word list | G5, G6 |
| Same | `make` removes dead item `-include` and enables `paren_vars` | H3 |
| `yate/editor_syntax/ts_backend/languages.py` | `DEFAULT_CAPTURE_MAP` adds `"builtin": "builtin"`, removes dead key `emphasis`; `_load_builtin`'s `except` adds `log.debug(..., exc)` | G1, G2, H4 |
| `yate/editor_syntax/ts_backend/backend.py` | add kind priority table + secondary sort key, write tie-break in docstring | H5 |
| `queries/markdown.scm` | heading marker `@keyword` → `@heading` | G2 |
| `queries/xaml.scm` | add a "keep in sync with xml.scm" note line at the top | H6 |
| `queries/html.scm` | remove redundant `:17` subset (produces identical span to `:14`) | H7-4 |
| `queries/php.scm` | add interpolated-string capture after probe confirms node name | H7-2 |
| `queries/yaml.scm` | add quoted-key capture after probe confirms, visually consistent with unquoted key | H7-3 |



- Output: each change has a corresponding regression case (W3), zero-diagnostic gate.

- Acceptance commands:

  - `.venv\Scripts\python.exe -m pytest tests/test_highlight.py tests/test_ts_backend.py -q`

  - Probes (temporary scripts, deleted after verification): assert the node names for `php` interpolated string, `yaml` quoted key, and `markdown` fence

    info_string one by one.



### W2 Example Templates and Docs (main agent, exclusively `yate/`)



- Files changed:

  - `yate/extensions/batch_syntax.py.example`: remove "labels" from docstring (engine has no label/goto handling);

  - `yate/extensions/diff_syntax.py.example`: remove dead item `"GIT"` and case-duplicate `"binary"`;

  - `yate/extensions/fsharp_syntax.py.example`: change docstring to truthfully describe load-failure semantics;

    remove dead config `_CAPTURE_MAP` (replace with a comment saying "add mappings here");

  - `yate/extensions/git_syntax.py.example`: correct docstring that `.gitignore` has no suffix,

    requires manual `:set filetype=gitignore`;

  - `yate/services/extensions.py`: correct `register_tree_sitter` docstring's "minimal regex fallback" promise;

  - `yate/docs/extensions.en.md` / `.zh.md`: remove `%VAR%` promise; add 3 new switches to `LangSpec` field table;

    align §4.7 wording with implementation;

  - `yate/resources/manual.en.md` / `manual.zh.md`: "--setup-defaults"'s "two extension examples" →

    7 (batch/diff/example_ext/fsharp/git/ini/yatesh); keep FAQ language list self-consistent with the "except JSONC, INI,

    Perl" wording; zh side template list add `fsharp_syntax.py.example`;

  - `README.md` / `README.zh.md`: fix the self-contradiction of "everything above plus Python/Shell" and the

    erroneous Perl listing (change to "25 languages (except JSONC, INI, Perl)" wording);

  - `yate/commands.py` / `yate/editor.py` / `yate/diagnostics.py`: shared truncation helper

    (H9).

- Acceptance commands: `.venv\Scripts\python.exe -m pyright yate/ tests/ tools/`;

  `.venv\Scripts\python.exe -m pytest tests/test_docs.py -q` (if documentation-consistency cases exist);

  `rg`-style checks: `%VAR%`, "two extension examples" no longer appear in docs.



### W3 Tests (main agent, exclusively `tests/`)



- Files changed:

  - `tests/test_ts_backend.py`: add

    `test_bundled_queries_only_use_registered_captures` (statically scan `queries/*.scm` non-comment lines'

    `@name` ⊆ `DEFAULT_CAPTURE_MAP`, **without depending on any grammar package**),

    `test_builtin_packs_match_packaging_manifests` (`BUILTIN_PACKS` ≡ `pack/_common.py`

    `_TS_PACKAGES` ≡ `ts` / `dev` extras in `pyproject.toml`), same-span tie-break determinism unit test,

    markdown `heading` assertion sync;

  - `tests/test_highlight.py`: `test_sql_keywords_are_case_insensitive` switch to uppercase SQL

    (actually hits the case-expansion derivation; deleting the derivation turns it red); add perl `sub` function name, perl/ruby `@` sigil,

    make `$(VAR)`, and scss/less not falling to CSS grammar fallback assertions;

  - `tests/test_extension_examples.py` (new): template `ast.parse` + stub API executes `setup()`

    + `tokenize_document` non-empty (completes W3 acceptance).

- Acceptance command: `.venv\Scripts\python.exe -m pytest tests/ -q`.



### W4 Wrap-Up (main agent, mandatory)



- Full gates:

  - `.venv\Scripts\python.exe -m pyright yate/ tests/ tools/`

  - `.venv\Scripts\python.exe -m pytest tests/ -q`

  - `.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q`

  - `.venv\Scripts\python.exe -m pytest tests/ -q --cov=yate --cov-fail-under=75`

- Backfill this plan's §6 execution record (real numbers + deviations) + fix the stale line-number pointers in review G8;

  add this plan's backlink in the review record (`doc-conventions.md` §2.2 requires bidirectional links);

- Commit step by step per `git-commit-message.md` (**commit only, no push**).



## V. Execution Waves and Subagent Scheduling



```mermaid

flowchart TD

    W1["W1 引擎与注册表<br/>regex_backend / languages / backend / 9 个 scm<br/>(主代理, yate/ 独占)"] --> W2["W2 示例模板与文档<br/>7 模板 + 扩展文档 + manual + README<br/>(主代理)"]

    W1 --> W3["W3 测试<br/>test_ts_backend / test_highlight / 新建 test_extension_examples<br/>(主代理)"]

    W2 --> W4["W4 全量门禁 + 回填 + 分步提交<br/>(主代理)"]

    W3 --> W4

```



**Subagent scheduling note (explicit deviation record)**: the delegatable surface this round, per `subagent-workflow.md` §1.3, is only

`tests/`, while W3's assertions all depend on implementation details not yet finalized in W1 (new `LangSpec` switches, tie-break

rules, scm changes) — running in parallel would read unfinalized code; W1/W2 are all under `yate/`, which subagents must not modify.

Therefore, per §1 general principle, keep the main-agent fallback path: **W1–W4 are executed by the main agent personally**, no members dispatched, no team built.



## VI. Risks and Rollback



| Risk | Mitigation |
|---|---|
| After splitting `scss`/`less`, the `available_filetypes()` candidate set changes, breaking existing completion assertions | Verified by measurement: keys (`scss`/`less`) unchanged, only 2 new language names added; `test_available_includes_keys_and_names` has no candidate-count assertion, unaffected |
| `LangSpec` adding fields affects `api.highlight.spec(**kwargs)` and `test_architecture` static assertions | Fields have defaults; pyright + architecture tests dual-gate interception (measured 0 diagnostics / 22 passed) |
| scm changes (php/yaml/markdown) node names mismatch actual grammar → Query construction fails and degrades to regex | Before changes, run probes enumerating real node names (`encapsed_string` / `double_quote_scalar` / `single_quote_scalar` / `info_string`); after changes, all 25 packs load + query successfully, per-language example cases still green |
| tie-break priority table may conflict with some language's existing appearance | Priority only takes effect on **fully same spans**, doesn't change nesting; verified against 25 language example outputs (including json `property` vs `string`, c/js method calls) |
| Example tests use a stub API to execute `setup()`, stub drifts from real `ExtensionAPI` | Use the **real** `ExtensionAPI` (only context is MagicMock), signature drift intercepted by pyright; measured pyright 0 diagnostics |
| Rollback path | Language-level = restore single scm; field-level = restore `LangSpec` three switches; whole round = `git revert` this task's commits |



## VII. Item-by-Item Disposition (Review G1–G8 / H1–H10)



| ID | Disposition | Landing |
|---|---|---|
| G1 | ✅ Fixed | `DEFAULT_CAPTURE_MAP` adds `"builtin": "builtin"`; `markdown.scm` fence language tag measured to yield `builtin` token |
| G2 | 🟡 Partial (intentional deviation) | `heading` changed to be **actually used** (`markdown.scm` heading marker + synced test assertion); `emphasis` **kept** rather than deleted — measured that besides `emphasis` there are 10 more keys (`attribute` / `escape_sequence` / `keyword.*` / `type.definition` …) also unused by any builtin scm; they are reserved word lists for extension authors' grammars, deleting would break upstream conventions. Changed to write this fact above the mapping table, with a comment added |
| G3 | ✅ Fixed (4 places) | Remove `%VAR%` promise (en/zh); "two extension examples" → 7 (en/zh); README bilingual wording changed to "except JSONC, INI, Perl"; `git_syntax.py.example` corrected that `.gitignore` has no suffix and requires manual `:set filetype=gitignore`. Also fixed zh manual template list missing `fsharp` |
| G4 | ✅ Fixed | Added `test_bundled_queries_only_use_registered_captures` (statically scan scm, **no grammar package dependency**) and `test_builtin_packs_match_packaging_manifests` (`BUILTIN_PACKS` ≡ `ts` extra ≡ `pack/_common.py::_TS_PACKAGES`, `dev` is a superset) |
| G5 | ✅ Fixed | `scss`/`less` split into independent `LangSpec` (`_css_family()`), keys unchanged; measured `available_for("css")` true while `scss`/`less` false |
| G6 | 🟡 Partial (intentional deviation) | Only added `xaml`'s `_XAML_TYPES` (60 common WPF/UWP elements); `xml` not added — XML tag set is open, compiling a word list would only give **wrong** expectations; the "still highlighted" of plan §1.2 is already satisfied by comments/attribute values/entities |
| G7 | ✅ Fixed | Cases added with uppercase SQL (`SELECT` / `FROM` / `COUNT`); deleting the case-expansion derivation turns it red |
| G8 | ✅ Fixed | `syntax-langs-plan.md` §2's stale line numbers changed to locate by case name |
| H1 | ✅ Fixed | perl `func_def_words={"sub"}`, measured `sub foo {` → `function foo` |
| H2 | ✅ Fixed | `LangSpec.at_sigil` switch, enabled for perl/ruby/powershell (measured `@items`/`@ivar`/`@rest` → `property`), python still `decorator`; bilingual field table updated |
| H3 | ✅ Fixed | Removed dead item `-include`; added `LangSpec.paren_vars`, enabled for make, measured `$(OS)` → `property` |
| H4 | ✅ Fixed | `except Exception as exc` + `log.debug("tree-sitter load error for %s: %s", ...)`, probe confirmed bad query still degrades without crashing |
| H5 | ✅ Fixed (in-plan deviation) | Went with "code-level deterministic tie-break" instead of deleting scm broad captures: `_KIND_PRECEDENCE` / `_KIND_RANK` + secondary sort key, written in docstring; added order-independence unit test. **scm untouched** — tree-sitter queries have no negation predicate, `obj.field` cannot be distinguished from a call |
| H6 | ✅ Fixed | `xaml.scm` header adds "keep in sync with xml.scm" note |
| H7 | 🟡 3/4 | php adds `encapsed_string` (measured `"a $name b"` colored); yaml adds quoted key (measured `"key"` → `property`); html removes true-subset duplicate line; **`sql.scm` numeric not fixed** — `tree-sitter-sql 0.3.11` only has a single `(literal)` node covering both strings and numbers, syntactically indistinguishable, registered as a known limitation |
| H8 | ✅ Fixed (6 items) | 4 templates' docstring/word-list corrections; fsharp dead config `_CAPTURE_MAP` cleared with a comment explaining its purpose; `services/extensions.py` corrected "minimal regex fallback" promise; **added `tests/test_extension_examples.py`** (7 templates `ast.parse` + 4 declarative templates really registered and asserting tokenize non-empty + template list count aligned with manual) — templates now enter the gate |
| H9 | ✅ Fixed | Extracted `format_filetype_candidates(limit=12)`, reused in `commands.py` / `editor.py` / `diagnostics.py` (originally inline in `diagnostics.py`, the other two full join) |
| H10 | ✅ Fixed (5/6) | perl duplicate literals removed; perl/ruby builtin functions moved into `builtins` (ruby `each` moved out of keywords); unreachable entries deleted (lua/ps/php, 4 total); SQL case expansion promoted to `_SQL_*_ALL` named constants; CSS hyphenated properties fixed via `hyphenated_idents` (`font-size` colored as a whole, values still normal). **php `#` line comment / powershell `<# #>` block comment not done** — `LangSpec` only has single `line_comment` and `block_comment` fields, doing both needs a second field group, benefit below cost, registered as a TODO |



## VIII. Execution Record (2026-10-04 backfill)



### Probes (run once before/after changes, deleted after verification)



- Node names measured: `php` → `encapsed_string` / `string_content`; `yaml` → quoted key is

  `flow_node > double_quote_scalar` (**no** `string_scalar` child node, so existing pattern doesn't cover it);

  `markdown` → `info_string > language`.

- After changes, all 25 `BUILTIN_PACKS` load + `ts.Query` construction succeeded, per-assertion passed (including markdown

  `heading`/`builtin`, php interpolated string, yaml quoted key, json same-span, html tags, scss/less not falling to

  CSS grammar, bad query degradation).

- Probe scripts (`_probe_nodes.py` / `_probe_verify.py`) and their outputs have been deleted.



### W1 Engine and Registry



- Changes: `regex_backend.py` (3 `LangSpec` switches + perl/ruby/xaml/scss/less/make word lists +

  SQL named constants + 4 unreachable entries), `languages.py` (`builtin` mapping + exception debug),

  `backend.py` (`_KIND_PRECEDENCE` tie-break), 5 scm files.



### W2 Example Templates and Docs



- Changes: 4 templates' docstring/word list + `batch` enables `at_sigil` (`@echo off` was originally treated as decorator,

  exposed by the new test) + `yatesh` docstring converted to raw string (original docstring triggered `SyntaxWarning:

  invalid escape sequence '\p'`, exposed by the new test); `services/extensions.py` docstring;

  `extensions.en/zh.md` (remove `%VAR%`, add 3 field-table rows, SCSS/LESS wording);

  `manual.en/zh.md` (7 templates, FAQ wording, zh adds fsharp); `README.md` / `README.zh.md`;

  `commands.py` / `editor.py` / `diagnostics.py` (H9 shared helper).



### W3 Tests



- `tests/test_ts_backend.py`: +4 cases (capture-name invariant, packaging-manifest consistency, markdown two capture names,

  same-span order-independence, scss/less name separation), markdown example assertion synced to `heading` + `builtin`.

- `tests/test_highlight.py`: +9 cases (perl `sub`, `print` builtin, at_sigil three languages + python

  counter-example, make `$(VAR)` + dead item, css hyphenated, scss/less reuse, no dead entries in word list, candidate truncation),

  `test_sql_keywords_are_case_insensitive` added uppercase assertion (G7).

- `tests/test_extension_examples.py` (new, 12 cases): **completes the W3 acceptance that the review §1 could not run manually**.



### W4 Gates Measured (run personally by main agent, worktree sandbox)



| Gate | Command | Result |
|---|---|---|
| pyright strict | `python -m pyright yate/ tests/ tools/` | **0 errors, 0 warnings, 0 informations**, EXIT=0 |
| pytest full | `python -m pytest tests/` | **1740 passed, 8 skipped in 234.39s**, EXIT=0 (baseline 1718/7 → +22 cases +1 skip[fsharp]) |
| Architecture tests | `python -m pytest tests/test_architecture.py` | **22 passed**, EXIT=0 |
| Coverage | `python -m pytest tests/ -q --cov=yate --cov-fail-under=75` | **91.20%** (≥75), EXIT=0 |



### Deviation Summary



1. G2 only changed `heading`, kept `emphasis` (along with the other 10 unused keys) as reserved word lists for extension grammars;

2. G6 only added xaml word list, xml not added (open tag set, word list gives wrong expectations);

3. H5 went with code-level tie-break, scm broad captures kept (query language cannot express "non-call");

4. H7's `sql.scm` numeric coloring not done (grammar only has a single `literal` node);

5. H10's php `#` line comment / powershell `<# #>` block comment not done (needs second comment field group);

6. **No subagents dispatched**: the only delegatable surface is `tests/`, whose assertions depend on W1's unfinalized implementation; W1/W2 are all

   under `yate/` (`subagent-workflow.md` §1.3), so W1–W4 executed by the main agent.

7. Leftover: `_gate_pytest.txt` (this round's gate output, untracked) deleted (see §IX round 2).



## IX. Iteration Record (Round 2: Review-Round Fixes W1–W6 / S1–S7)



> Round 2's re-review conclusion and Round 3's follow-up handling see the next section (§X); this section preserves Round 2's original record.



Dispatched `code-review-expert` member for read-only re-review of `c67c382..0867015`, measured conclusion

**0 CRITICAL / 6 WARNING / 7 SUGGESTION**, all four gates + TUI smoke (932/932

checks, 89/89 scenarios) green. Per `task-orchestration.md` §2.6, WARNINGs are

major, all fixed as follows (member's self-reported numbers not quoted directly, all re-run by main agent).



| ID | Nature | Disposition |
|---|---|---|
| W1 | Extension docs still had "minimal regex fallback" promise, directly contradicting the new test in the same commit | ✅ Fixed: `extensions.en.md` / `.zh.md` §4.8 changed to "registration is all-or-nothing, use `api.highlight.register` separately if you need fallback", aligned with `services/extensions.py` wording |
| W2 | **Regression introduced this round**: `hyphenated_idents` made identifiers "not in word list as a whole" completely colorless (vendor prefix / CSS custom properties) | ✅ Fixed: `_classify_ident` adds a **segmented fallback** (when whole string misses, look up word list left→right per segment), `-webkit-transform` / `-ms-grid-row` / `--brand-color` restored to baseline coloring and the whole word is more complete; `.btn-primary` etc. with all-unknown segments still uncolored; added 2 assertions |
| W3 | `paren_vars` silently depends on `sigils=True`, enabling alone silently drops `$(VAR)` | ✅ Fixed: tokenizer condition changed to `(spec.sigils or spec.paren_vars)`, the two switches independent of each other; added "only `paren_vars` enabled" case |
| W4 | `property` overrode `type` (CSS `:hover` changed from `type` to `property`); "fully determined" claim too strong, its invariant has no test; **root cause: capture names (`function.call` etc.) were mixed into the table while sort keys carry kind, these entries were always dead** | ✅ Fixed: `_KIND_PRECEDENCE` rewritten as a **total order on SYNTAX_KINDS** (`function` > `type` > `property` > `builtin` > `constant` > `string` > `number` > `keyword` > `decorator` > `operator` > `comment` > `heading` > `emphasis` > `link`), `type` moved forward to eliminate CSS side effect; added `_KIND_RANK_OTHER` + docstring noting "extension custom kinds may still tie"; added guards for "total order + no duplicate ranks + bundled-query kinds fully covered + `type` < `property` < `string`" |
| W5 | README language wording wrong (`~28` actually 30, exception list missing SCSS/LESS, while SCSS/LESS are exactly what G5 turned into regex-only this round), manual and extension docs self-contradict within three lines | ✅ Fixed: measured 30 `LangSpec.name` / 25 with grammar packages / those without are `{ini, jsonc, less, perl, scss}` / 72 candidates; README×2, manual×2, extensions×2 unified to "30 builtin languages, 25 of them syntax-tree-driven — except JSONC, INI, Perl, SCSS, LESS" |
| W6 | ruby word list migration half-done: 7 words simultaneously in `keywords` and `builtins` (keywords priority → dead data), `each`/`map` thrown into empty set | ✅ Fixed: `_RUBY_KEYWORDS` removes `require`/`include`/`extend`/`attr_*`, `_RUBY_BUILTINS` adds `each`/`map`; measured `keywords ∩ builtins == ∅` (perl same); invariant test expanded to 5 languages and adds `builtins ∩ keywords` |
| S1 | Capture-name scan false-positives on tree-sitter predicates and `@name` inside string literals | ✅ Fixed: strip `(#...)` predicate tails and quoted strings before scanning; added injected guard case (after injection `not_a_capture` not false-positiveed, `var` still found) |
| S2 | `_PAREN_VAR_RE` insufficient greediness, `$(shell echo $(X))` trailing `)` colorless | ✅ Fixed: allow one level of nesting; added assertion |
| S3 | `format_filetype_candidates(limit=0)` first item empty | ✅ Fixed: `limit = max(1, limit)`; added assertion |
| S4 | `_css_family` is the only file-wide helper, visually breaks the "word list → register" rhythm | ⬜ Not changed (member explicitly marked acceptable; logical position right after CSS word list is reasonable, motivation commented) |
| S5 | `at_sigil` two gaps: ruby `@@rest` leading `@` misses, PowerShell `@(Get-Process)` array subexpression uncolored (latter is pre-existing behavior, not introduced this round) | ⬜ Registered as known limitation (see below) |
| S6 | `cast(Any, MagicMock())` ×6 without reason comments (`python-coding-style.md` §3.3) | ✅ Fixed: merged into a single `mock` variable with R2/R6 reason comments |
| S7 | Template docstring text itself still unguarded (reverting the `.gitignore` lie still keeps all 12 cases green) | ⬜ Registered as known limitation: behavior side already pinned by `tokenize_document(["*.log"], "plaintext") == [[]]`, text-matching prose is high-brittleness assertion, not worth it |



### Round 2 Gates Measured (run personally by main agent)



| Gate | Result |
|---|---|
| pyright strict | **0 errors, 0 warnings, 0 informations** |
| pytest full | **1746 passed, 8 skipped in 238.53s** (up 1740 +6 from round 1) |
| Architecture tests | **22 passed** (midway triggered `test_no_type_checking` due to a forbidden word in a comment, recovered after rewording) |
| Coverage | **91.20%** (≥75) |



Key samples measured after tie-break fix (aligned line-by-line with the direction the review W4 pointed out):

`json '{"k": 1, "s": "v"}'` → `property '"k"'` / `number 1` / `property '"s"'` /

`string '"v"'`; `js 'obj.m();'` → `function 'm'`; `css 'a:hover { b: c }'` →

`type 'a'` / `type 'hover'` / `property 'b'` (**baseline restored**); `yaml 'key: "v"'` →

`property 'key'` / `string '"v"'`.



### Known Limitations Leftover (registered, out of scope this round)



1. `sql.scm` numeric coloring: `tree-sitter-sql 0.3.11` only has a single `(literal)` node covering both

   strings and numbers, syntactically objectively indistinguishable;

2. php `#` line comment / PowerShell `<# #>` block comment: `LangSpec` only has a single comment-field group,

   doing both needs a second group added;

3. `at_sigil` doesn't cover ruby `@@rest`'s leading `@`, PowerShell `@(...)` array subexpression

   (the latter is pre-existing behavior);

4. fsharp template's node names not runtime-verified (`tree-sitter-fsharp` not installed, uses `skipif` +

   static capture-name check); once someone installs that package, the template may fail registration immediately;

5. Template docstring prose promises have no automated guard (behavior side already pinned, see S7);

6. `python.scm` / `shell.scm` carry CRLF line endings in the commit tree (**not introduced this round**, git already tracks them so

   `git status` is clean); adding `.gitattributes` to unify line endings would change the repo-wide policy, out of scope this round.



## X. Iteration Record (Round 3: Review-Round Re-review W2' and 4 New SUGGESTIONs)



Round 2 targeted re-review conclusion: **W1, W3, W4, W5, W6 actually fixed** (W4's root cause — sort keys carry

the kind after `capture_map` mapping, while the old table mixed in capture names — independently confirmed by the member using `raw()` to

replicate `_highlight`'s span collection; the table verified as a total order on SYNTAX_KINDS: 0 missing / 0 extra /

duplicate ranks False, all 12 kinds bound by bundled queries are in the table, 25 languages × 200 shuffles **0 non-deterministic lines**;

line-by-line comparison of old vs new output shows **only the CSS `:hover` line differs**, the other 24

languages completely identical). **W2 partially fixed, and introduced 1 new WARNING.**



| ID | Nature | Disposition |
|---|---|---|
| W2' | **Side effect of Round 2's fix**: segmented fallback "any segment hits → whole string colored" wrongly colored 21 of 23 real CSS class names (`type` 20 via `_CSS_TAGS`, `builtin` 1 via `_CSS_PROPERTIES`), e.g. `.nav-item` / `.main-content` / `.form-control`; the victim surface is exactly the "regex-only install" fallback path this round wants to protect; and the reverse assertion only checked `builtin` kind, only 1 class name, the `type` path completely uncovered | ✅ Fixed: move the fallback **after the `.` and `(` rules** — `.nav-item` falls to the existing "leading dot → `property`" semantics (consistent with today's `.foo`, not new behavior); reverse assertion expanded to 10 class names × `type`/`builtin`/`constant`/`keyword` four kinds all checked. Measured 5 class names all `property` (0 wrong-colored), `-webkit-transform` / `--brand-color` / `var(--brand-color)` / `font-size` still colored (**W2 benefit zero loss**) |
| New S1 | See above (reverse assertion coverage insufficient) | ✅ Fixed (same as above), and assert `red` still colored one by one |
| New S2 | CSS `:hover` only had structural assertion (`ranks["type"] < ranks["property"]`), missing end-to-end sample | ✅ Fixed: `_PackCase`'s css example adds `a:hover {` line, end-to-end assert `type 'a'` + `type 'hover'` (deleting `css.scm`'s `(class_name) @type` would turn red) |
| New S3 | `_classify_ident`'s whole-string and segmented paths look up the table in inconsistent order (pure maintainability; CSS's three tables are pairwise disjoint so currently no misclassification) | ✅ Fixed: both paths unified to keywords → constants → types → builtins |
| New S5 | "30 builtin languages / 25 syntax-tree-driven" is a hardcoded number in 6 docs, not pinned to the engine by any test | ✅ Fixed: added `test_builtin_grammar_coverage_matches_the_documented_counts`, asserting "those without grammar package == `{ini, jsonc, less, perl, scss}`" and the two numbers 30 / 25 — adding a language later makes the test red first, forcing doc sync |
| New S4 | `python.scm` / `shell.scm` carry CRLF line endings (not introduced this round) | ⬜ Registered as known limitation |



### Round 3 Gates Measured (run personally by main agent)



| Gate | Result |
|---|---|
| pyright strict | **0 errors, 0 warnings, 0 informations** |
| pytest full | **1747 passed, 8 skipped in 251.10s** (up 1746 +1 from round 2) |
| Architecture tests | **22 passed** |
| Coverage | **91.19%** (≥75) |



> Pitfall log: in one coverage run, `tests/test_completion_popup.py::

> test_escape_then_ctrl_space_restores_the_popup` failed; per `subagent-workflow.md`

> §3.3 re-ran to confirm — the whole file's 33 cases and that single case both pass in isolation, it's Textual

> pilot timing jitter when running pytest concurrently (review member running verification at the same time), **assertion not changed**; the subsequent coverage run had no failures.
