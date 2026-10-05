# syntax-langs-review-fixes-plan (Fix issues listed in `2026-10-04-syntax-langs.md`)

> **Implementation status**: ✅ Implemented — 2026-10-05 full verification: the document's self-description is consistent with the code artifacts.

IKJLTB branch `enh/syntax-langs` review, conclusion MINOR ISSUES: 0 CRITICAL / 5 WARNING / several SUGGESTION).

worktree: `../yate-syntax-langs`, branch `enh/syntax-langs` (a **follow-up task**, reusing the existing worktree and its

`.venv`; sandbox self-verification `.venv\Scripts\python.exe -c "import yate; print(yate.__file__)"` →

`<worktree>\yate\__init__.py`). Review §一 records that **W3 acceptance was not executed**;

this plan addresses that as well.



## 一、Goals and Non-Goals



### Goals



1. Fix the issues in review §二 G1–G8 (gap-filling) and §三 H1–H10 (six-dimension findings) that **can be closed within the existing implementation**;

2. Add two static guards (G4) plus a batch of regression cases, locking down the boundary between "document/example promises" and "engine capabilities";

3. Complete the leftover W3 acceptance (`*.py.example` loads, registers successfully, tokenize is non-empty), and solidify it into a test,

   eliminating the "templates are completely outside any quality gate" (H8) zero-defense situation;

4. Keep all gates green: pyright zero diagnostics + pytest all green + architecture tests 22 passed + coverage ≥75.



### Non-Goals



- No new languages, no new tree-sitter grammar packages, no lifting the `<0.26` upper bound;

- No adding "grammar failure still keeps regex fallback" to `api.syntax.register_tree_sitter` — review H8 determined

  that this promise does not hold, choosing to **fix the documentation** rather than change implementation semantics (reason in §三.7);

- No introducing tree-sitter grammar for SCSS/LESS (PyPI has no `tree-sitter-scss`/`-less`), only fixing

  the routing (no longer misusing the CSS grammar);

- No markdown inline injections, no separate `.tsx` grammar (same as upstream plan §一 non-goals).



## 二、Investigation Findings (Key Facts, with Measurements)



| Fact | Evidence |
|---|---|
| The review file is inside the worktree, not the main repo | `../yate-syntax-langs/.trae/reviews/2026-10-04-syntax-langs.md`; main repo `git worktree list` → `<worktree> [enh/syntax-langs]` |
| The sandbox has **24 grammar packages** installed (xml covers xaml), `tree_sitter` 0.25.2 not blocked by `_BLOCKED_TS` | `.venv\Scripts\python.exe -m pip list`; `languages.py:37-67` |
| The only package **not** installed is perl (regex by design), plus `tree_sitter_fsharp` involved in 5 examples | `pyproject.toml` extras, `pack/_common.py:36-62` |
| `fsharp` acceptance is objectively unexecutable (`tree-sitter-fsharp` not installed) | review §一 W3; `load_language_from_grammar` raises `ValueError` when package missing (`languages.py:285-288`) |
| `@builtin` not registered → `kind is None` → `continue` discards | `languages.py:123-149`, `backend.py:68-71` |
| `SYNTAX_KINDS` does contain `builtin` / `heading` / `emphasis` | `tokens.py:29-44` |
| `heading` / `emphasis` mapping keys are zero-used inside `queries/` | `markdown.scm:8-13` titles use `@keyword`; `grep @heading\|@emphasis queries/` zero hits |
| `scss`/`less` share the same spec with `css` (`spec.name == "css"`), while `resolve()` looks up by `spec.name` | `regex_backend.py:452-458`, `languages.py:328-334` |
| Review H8's judgment about "registration failure still keeps regex fallback" holds | `register_language(LangSpec(name=key), ...)` runs **after** `load_language` succeeds (`languages.py:244-255`) |
| Same-span double capture winner is decided by `dict(cursor.captures(...))` key order | `backend.py:157-159` `sorted` stable + no secondary sort key |
| `:set filetype=` candidates are 62 keys + 28 names (dedup ~77), both places do full join | `commands.py:274`, `editor.py:823`; truncation writing in `diagnostics.py:329-332` |
| `fsharp` template's `_CAPTURE_MAP={"identifier": "function"}` is dead config | query has no `@identifier` capture; `DEFAULT_CAPTURE_MAP` also has no `identifier` |
| `Path('.gitignore').suffix == ''` → `Document.filetype` falls to `plaintext` | leading-dot filename has no suffix (review G3 measured) |



## 三、Alternative Approaches and Rejection Rationale



1. **G1 (markdown fence language tag)**

   - ❌ Change `markdown.scm:17`'s `@builtin` to `@function.builtin`: the value is still the `builtin` kind,

     but the capture-name semantics become "built-in function", unrelated to "the language tag of a fenced code block";

   - ✅ Add `"builtin": "builtin"` to `DEFAULT_CAPTURE_MAP` (`SYNTAX_KINDS` has `builtin`),

     and have G4's static test solidify "scm capture names must be already registered" as an invariant.

2. **G2 (heading/emphasis dead mapping)**

   - ❌ Delete `heading`: `markdown.scm`'s `atx_h*_marker` / `setext_h*_underline` clearly have usable nodes;

   - ✅ Change the title marker to `@heading` (`SYNTAX_KINDS["heading"] = syn_keyword`, **color unchanged**, only the

     contract name changes) and sync `tests/test_ts_backend.py:297` assertion; `emphasis` is the opposite — the block-level markdown

     grammar package has no inline nodes, no scm will use it, so **delete it from the mapping table** to avoid "looks supported, actually invalid".

3. **G5 (scss/less routing)**

   - ❌ Add a "regex-only" list on the ts side: requires `resolve()` to know the regex side's intent in reverse, one more coupling;

   - ✅ Split `scss` / `less` into independent `LangSpec` (`name="scss"` / `name="less"`): `resolve()`

     naturally falls back to regex when it can't find a `BUILTIN_PACKS` entry; the extension key is unchanged (documentation wording needs no change).

4. **H2 (`@` always treated as decorator) / H3 (`$(VAR)` not recognized)**

   - ❌ Change `_IDENT_RE` to allow `-`/`@` start: would affect the lexer matching of all 28 specs at once;

   - ✅ Add **switches** to `LangSpec` (`at_sigil` / `paren_vars`), enabled only on the specs that need them;

     `api.highlight.spec(**kwargs)` passes through to `LangSpec`, extension authors share it, and the bilingual field table is synced.

5. **H5 (same-span double capture winner by dict order)**

   - ❌ Delete the wide-capture fallback (`c.scm:51` etc. 8 places `(field_identifier) @property`): tree-sitter queries

     **cannot express "not a call"** (no negation predicate); deleting it means `obj.field` gets no color at all;

   - ❌ Rely on pattern writing order: py-tree-sitter's `captures()` returned dict key order has no cross-version contract;

   - ✅ Add an **explicit secondary sort key** (kind priority table) in `backend.py::_tokens_for_row`,

     write the tie-break rule in the docstring, and add a deterministic unit test. scm unchanged.

6. **H8 (example templates have zero gate)**

   - ❌ Put `.py.example` into `pyproject.toml`'s `include` + pyright: the templates contain **intentional**

     teaching code (including "demo-only" dead config); bringing them into static checks would conflict with §一 non-goals;

   - ✅ Add `tests/test_extension_examples.py`: `ast.parse` all templates (blocks syntax rot) +

     actually execute `setup()` with a stub `ExtensionAPI` and assert registration success, `tokenize_document` non-empty

     (`fsharp` uses `skipif` for missing grammar package, `yatesh` needs `.so` so also skip) — this also fills the W3 acceptance gap.

7. **W3 leftover acceptance (fsharp unexecutable)**

   - ❌ Stuff `tree-sitter-fsharp` into the `[ts]` extras: plan §三.4 explicitly states examples only demonstrate the channel,

     not entering the built-in table;

   - ✅ Change the template docstring to **honestly** state "missing dependency / illegal query = extension load fails and is recorded in

     `record.error`, no silent fallback to plain text" (H8-1); tests express "skip if not installed" via `skipif`.



## 四、Step-by-Step Implementation Plan



### W1 Engine and Registry (main agent, `yate/` exclusive)



- Input: this plan §二 facts list.

- Files changed and per-issue breakdown:



| File | Change | Corresponding issue |
|---|---|---|
| `yate/editor_syntax/regex_backend.py` | `LangSpec` adds three switches `at_sigil` / `paren_vars` / `hyphenated_idents` and threads them through `_spec()`; `_tokenize_code_line` emits `@name` as `property` per `at_sigil`; `_code_line_pattern` adds `\$\([^)\n]*\)` and hyphenated-identifier branch | H2, H3, H10-5 |
| Same as above | perl adds `func_def_words={"sub"}`; `_PERL_KEYWORDS` dedupes literals; perl/ruby builtins moved from `keywords` to `builtins`; delete unreachable entries (`_LUA_TYPES.function` / `_PS_TYPES.switch` / `_PHP_TYPES.static`,`callable`); SQL case expansion promoted to named constants `_SQL_KEYWORDS_ALL` etc. | H1, H10-1/2/3/4 |
| Same as above | `css` / `scss` / `less` split into three independent specs (key unchanged, name separated); `xaml` adds `_XAML_TYPES` element vocabulary | G5, G6 |
| Same as above | `make` deletes dead item `-include` and enables `paren_vars` | H3 |
| `yate/editor_syntax/ts_backend/languages.py` | `DEFAULT_CAPTURE_MAP` adds `"builtin": "builtin"`, deletes dead key `emphasis`; `_load_builtin`'s `except` adds `log.debug(..., exc)` | G1, G2, H4 |
| `yate/editor_syntax/ts_backend/backend.py` | Add kind priority table + secondary sort key, write tie-break in docstring | H5 |
| `queries/markdown.scm` | Title marker `@keyword` → `@heading` | G2 |
| `queries/xaml.scm` | Add "keep in sync with xml.scm" note line at head | H6 |
| `queries/html.scm` | Delete redundant `:17` subset (produces identical range with `:14`) | H7-4 |
| `queries/php.scm` | After probe confirms node name, add interpolated-string capture | H7-2 |
| `queries/yaml.scm` | After probe confirms, add quoted-key capture, visually consistent with unquoted key | H7-3 |



- Output: each change has a corresponding regression case (W3), gate zero diagnostics.

- Acceptance commands:

  - `.venv\Scripts\python.exe -m pytest tests/test_highlight.py tests/test_ts_backend.py -q`

  - Probes (temporary scripts, deleted after verification): `php` interpolated string, `yaml` quoted key, `markdown` fence

    info_string three node names asserted one by one.



### W2 Example Templates and Docs (main agent, `yate/` exclusive)



- Files changed:

  - `yate/extensions/batch_syntax.py.example`: delete "labels" from docstring (engine has no label/goto handling);

  - `yate/extensions/diff_syntax.py.example`: delete dead item `"GIT"` and case-duplicate `"binary"`;

  - `yate/extensions/fsharp_syntax.py.example`: change docstring to honestly state load-failure semantics;

    delete dead config `_CAPTURE_MAP` (replace with a comment "add new mappings here");

  - `yate/extensions/git_syntax.py.example`: docstring corrects `.gitignore` has no suffix,

    needs manual `:set filetype=gitignore`;

  - `yate/services/extensions.py`: `register_tree_sitter` docstring corrects "minimal regex fallback" promise;

  - `yate/docs/extensions.en.md` / `.zh.md`: delete `%VAR%` promise; `LangSpec` field table adds 3 new switches;

    §4.7 wording aligned with implementation;

  - `yate/resources/manual.en.md` / `manual.zh.md`: "--setup-defaults" "two extension examples" →

    7 (batch/diff/example_ext/fsharp/git/ini/yatesh); FAQ language list is self-consistent with the "except JSONC, INI,

    Perl" wording; zh side template list adds `fsharp_syntax.py.example`;

  - `README.md` / `README.zh.md`: fix the self-contradiction of "everything above plus Python/Shell" and

    the erroneous Perl listing (change to "25 languages (except JSONC, INI, Perl)" wording);

  - `yate/commands.py` / `yate/editor.py` / `yate/diagnostics.py`: shared truncation helper

    (H9).

- Acceptance commands: `.venv\Scripts\python.exe -m pyright yate/ tests/ tools/`;

  `.venv\Scripts\python.exe -m pytest tests/test_docs.py -q` (if doc-consistency cases exist);

  `rg`-style checks: docs no longer contain `%VAR%`, "two extension examples".



### W3 Tests (main agent, `tests/` exclusive)



- Files changed:

  - `tests/test_ts_backend.py`: add

    `test_bundled_queries_only_use_registered_captures` (statically scan non-comment lines of `queries/*.scm`,

    `@name` ⊆ `DEFAULT_CAPTURE_MAP`, **does not depend on any grammar package**),

    `test_builtin_packs_match_packaging_manifests` (`BUILTIN_PACKS` ≡ `pack/_common.py`

    `_TS_PACKAGES` ≡ `ts` / `dev` extras in `pyproject.toml`), same-span tie-break determinism unit test,

    markdown `heading` assertion sync;

  - `tests/test_highlight.py`: `test_sql_keywords_are_case_insensitive` switched to uppercase SQL

    (truly hits the case-expansion derivation; deleting the derivation turns it red); add perl `sub` function name, perl/ruby `@` sigil,

    make `$(VAR)`, scss/less not falling to CSS grammar fallback assertion;

  - `tests/test_extension_examples.py` (new): template `ast.parse` + stub API executes `setup()`

    + `tokenize_document` non-empty (fills W3 acceptance).

- Acceptance commands: `.venv\Scripts\python.exe -m pytest tests/ -q`.



### W4 Wrap-up (main agent, mandatory)



- Full gates:

  - `.venv\Scripts\python.exe -m pyright yate/ tests/ tools/`

  - `.venv\Scripts\python.exe -m pytest tests/ -q`

  - `.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q`

  - `.venv\Scripts\python.exe -m pytest tests/ -q --cov=yate --cov-fail-under=75`

- Backfill this plan §六 execution record (real numbers + deviations) + fix review G8's stale line-number pointers;

  add this plan's back-link in the review record (`doc-conventions.md` §二.2 requires bidirectional links);

- Commit step by step per `git-commit-message.md` (**commit only, no push**).



## 五、Execution Waves and Subagent Scheduling



```mermaid

flowchart TD

    W1["W1 Engine and Registry<br/>regex_backend / languages / backend / 9 scm<br/>(main agent, yate/ exclusive)"] --> W2["W2 Example Templates and Docs<br/>7 templates + extension docs + manual + README<br/>(main agent)"]

    W1 --> W3["W3 Tests<br/>test_ts_backend / test_highlight / new test_extension_examples<br/>(main agent)"]

    W2 --> W4["W4 Full Gates + Backfill + Stepwise Commit<br/>(main agent)"]

    W3 --> W4

```



**Subagent scheduling note (explicit deviation record)**: the delegable surface this round, per `subagent-workflow.md` §一.3, is only

`tests/`, while W3's assertions all depend on implementation details not yet finalized in W1 (new `LangSpec` switches, tie-break

rules, scm changes); parallel work would read unfinalized code; W1/W2 are all under `yate/`, which subagents must not modify.

Therefore, per §一 general principle, keep the main-agent fallback path; **W1–W4 are executed by the main agent personally**, no members dispatched, no team built.



## 六、Risks and Rollback



| Risk | Mitigation |
|---|---|
| After splitting `scss`/`less`, `available_filetypes()` candidate set changes, breaking existing completion assertions | Measured: keys (`scss`/`less`) unchanged, only 2 language names added; `test_available_includes_keys_and_names` has no candidate-count assertion, unaffected |
| `LangSpec` adding fields affects `api.highlight.spec(**kwargs)` and `test_architecture` static assertions | Fields have defaults; pyright + architecture tests double gate intercept (measured 0 diagnostics / 22 passed) |
| scm changes (php/yaml/markdown) node names inconsistent with actual grammar → Query construction fails and falls back to regex | Before change, run probe to enumerate real node names (`encapsed_string` / `double_quote_scalar` / `single_quote_scalar` / `info_string`); after change, all 25 packs load + query succeed, per-language sample cases still green |
| tie-break priority table may conflict with some language's existing appearance | Priority only applies to **fully same-span**, doesn't change nesting; compared 25-language sample outputs (incl. json `property` vs `string`, c/js method calls) |
| Example tests use stub API to execute `setup()`, stub drifts from real `ExtensionAPI` | Use **real** `ExtensionAPI` (only context is MagicMock), signature drift caught by pyright; measured pyright 0 diagnostics |
| Rollback path | Language-level = revert single scm; field-level = revert `LangSpec` three switches; whole round = `git revert` this task's commit |



## 七、Per-Item Disposition Cross-Reference (Review G1–G8 / H1–H10)



| # | Disposition | Landing point |
|---|---|---|
| G1 | ✅ Fixed | `DEFAULT_CAPTURE_MAP` adds `"builtin": "builtin"`; `markdown.scm` fence language tag measured to get `builtin` token |
| G2 | 🟡 Partial (intentional deviation) | `heading` changed to **actually be used** (`markdown.scm` title marker + synced test assertion); `emphasis` **kept** rather than deleted — measured that besides `emphasis` there are 10 more keys (`attribute` / `escape_sequence` / `keyword.*` / `type.definition` …) also unused by any built-in scm; they are reserved vocabulary for extension authors' grammars, deleting them would break upstream conventions. Changed to write this fact above the mapping table, with a comment |
| G3 | ✅ Fixed (4 places) | Delete `%VAR%` promise (en/zh); "two extension examples" → 7 (en/zh); README bilingual wording changed to "except JSONC, INI, Perl"; `git_syntax.py.example` corrects `.gitignore` has no suffix, needs manual `:set filetype=gitignore`. Also fix zh manual template list missing `fsharp` |
| G4 | ✅ Fixed | New `test_bundled_queries_only_use_registered_captures` (statically scan scm, **does not depend on grammar package**) and `test_builtin_packs_match_packaging_manifests` (`BUILTIN_PACKS` ≡ `ts` extra ≡ `pack/_common.py::_TS_PACKAGES`, `dev` is a superset) |
| G5 | ✅ Fixed | `scss`/`less` split into independent `LangSpec` (`_css_family()`), key unchanged; measured `available_for("css")` true while `scss`/`less` false |
| G6 | 🟡 Partial (intentional deviation) | Only add `xaml`'s `_XAML_TYPES` (60 common WPF/UWP elements); `xml` not added — XML tag set is open, compiling a vocabulary would only give **wrong** expectations; the "still has coloring" in plan §一.2 is already satisfied by comments/attribute values/entities |
| G7 | ✅ Fixed | Cases add uppercase SQL (`SELECT` / `FROM` / `COUNT`), deleting the case-expansion derivation turns it red |
| G8 | ✅ Fixed | `syntax-langs-plan.md` §二 stale line numbers changed to locate by case name |
| H1 | ✅ Fixed | perl `func_def_words={"sub"}`, measured `sub foo {` → `function foo` |
| H2 | ✅ Fixed | `LangSpec.at_sigil` switch, enabled for perl/ruby/powershell (measured `@items`/`@ivar`/`@rest` → `property`), python still `decorator`; bilingual field table added |
| H3 | ✅ Fixed | Delete dead item `-include`; new `LangSpec.paren_vars`, enabled for make, measured `$(OS)` → `property` |
| H4 | ✅ Fixed | `except Exception as exc` + `log.debug("tree-sitter load error for %s: %s", ...)`, probe confirms bad query still degrades without crashing |
| H5 | ✅ Fixed (in-plan deviation) | Take "code-layer deterministic tie-break" rather than deleting scm wide captures: `_KIND_PRECEDENCE` / `_KIND_RANK` + secondary sort key, written in docstring; add order-independence unit test. **scm untouched** — tree-sitter query has no negation predicate, `obj.field` can't be distinguished from a call |
| H6 | ✅ Fixed | `xaml.scm` head adds "keep in sync with xml.scm" note |
| H7 | 🟡 3/4 | php adds `encapsed_string` (measured `"a $name b"` colored); yaml adds quoted key (measured `"key"` → `property`); html deletes truly-subset duplicate line; **`sql.scm` numeric not fixed** — `tree-sitter-sql 0.3.11` has only a single `(literal)` node covering both strings and numbers, syntactically indistinguishable, registered as a known limitation |
| H8 | ✅ Fixed (6 items) | 4 templates' docstring/vocabulary corrections; fsharp dead config `_CAPTURE_MAP` cleared with a comment explaining its purpose; `services/extensions.py` corrects "minimal regex fallback" promise; **new `tests/test_extension_examples.py`** (7 templates `ast.parse` + 4 declarative templates truly register and assert tokenize non-empty + template list count aligned with manual) — templates enter the gate from now on |
| H9 | ✅ Fixed | Extract `format_filetype_candidates(limit=12)`, reused in `commands.py` / `editor.py` / `diagnostics.py` (originally inline in `diagnostics.py`, other two full join) |
| H10 | ✅ Fixed (5/6) | perl duplicate literals removed; perl/ruby builtins moved into `builtins` (ruby `each` moved out of keywords); unreachable entries deleted (lua/ps/php, 4 total); SQL case expansion promoted to `_SQL_*_ALL` named constants; CSS hyphenated property fixed via `hyphenated_idents` (`font-size` colored as a whole, numbers still normal). **php `#` line comment / powershell `<# #>` block comment not done** — `LangSpec` has only single `line_comment` and `block_comment` fields, having both needs a second field group, benefit below cost, registered as a TODO |



## 八、Execution Record (2026-10-04 backfill)



### Probes (run once before/after change, deleted after verification)



- Node names measured: `php` → `encapsed_string` / `string_content`; `yaml` → quoted key is

  `flow_node > double_quote_scalar` (**no** `string_scalar` child node, so the existing pattern can't cover it);

  `markdown` → `info_string > language`.

- After change, all 25 `BUILTIN_PACKS` load + `ts.Query` constructs successfully, per-assertion passes (incl. markdown

  `heading`/`builtin`, php interpolated string, yaml quoted key, json same-span, html tags, scss/less not falling to

  CSS grammar, bad query degradation).

- Probe scripts (`_probe_nodes.py` / `_probe_verify.py`) and their outputs deleted.



### W1 Engine and Registry



- Changes: `regex_backend.py` (3 `LangSpec` switches + perl/ruby/xaml/scss/less/make vocabulary +

  SQL named constants + 4 unreachable entries), `languages.py` (`builtin` mapping + exception debug),

  `backend.py` (`_KIND_PRECEDENCE` tie-break), 5 scm.



### W2 Example Templates and Docs



- Changes: 4 templates' docstring/vocabulary + `batch` enables `at_sigil` (`@echo off` was originally treated as decorator,

  exposed by new test) + `yatesh` docstring converted to raw string (original docstring triggered `SyntaxWarning:

  invalid escape sequence '\p'`, exposed by new test); `services/extensions.py` docstring;

  `extensions.en/zh.md` (delete `%VAR%`, add 3 field-table rows, SCSS/LESS wording);

  `manual.en/zh.md` (7 templates, FAQ wording, zh adds fsharp); `README.md` / `README.zh.md`;

  `commands.py` / `editor.py` / `diagnostics.py` (H9 shared helper).



### W3 Tests



- `tests/test_ts_backend.py`: +4 cases (capture-name invariant, packaging-manifest consistency, markdown two capture names,

  same-span order-independence, scss/less name separation), markdown sample assertion synced to `heading` + `builtin`.

- `tests/test_highlight.py`: +9 cases (perl `sub`, `print` builtin, at_sigil three languages + python

  counter-example, make `$(VAR)` + dead item, css hyphenated, scss/less reuse, vocabulary no dead items, candidate truncation),

  `test_sql_keywords_are_case_insensitive` adds uppercase assertion (G7).

- `tests/test_extension_examples.py` (new, 12 cases): **fills the review §一 W3 acceptance that couldn't be executed manually**.



### W4 Gate Measurements (main agent personally ran, worktree sandbox)



| Gate | Command | Result |
|---|---|---|
| pyright strict | `python -m pyright yate/ tests/ tools/` | **0 errors, 0 warnings, 0 informations**, EXIT=0 |
| pytest full | `python -m pytest tests/` | **1740 passed, 8 skipped in 234.39s**, EXIT=0 (baseline 1718/7 → +22 cases +1 skip[fsharp]) |
| Architecture tests | `python -m pytest tests/test_architecture.py` | **22 passed**, EXIT=0 |
| Coverage | `python -m pytest tests/ -q --cov=yate --cov-fail-under=75` | **91.20%** (≥75), EXIT=0 |



### Deviation Summary



1. G2 only changed `heading`, kept `emphasis` (along with the other 10 unused keys) as reserved vocabulary for extension grammars;

2. G6 only added xaml vocabulary, xml not added (open tag set, vocabulary would give wrong expectations);

3. H5 took code-layer tie-break, scm wide captures kept (query language can't express "non-call");

4. H7's `sql.scm` numeric coloring not done (grammar has only a single `literal` node);

5. H10's php `#` line comment / powershell `<# #>` block comment not done (needs second comment field group);

6. **No subagents dispatched**: the delegable surface is only `tests/`, whose assertions depend on W1's unfinalized implementation; W1/W2 are all under

   `yate/` (`subagent-workflow.md` §一.3), so W1–W4 executed by the main agent.

7. Leftover: `_gate_pytest.txt` (this round's gate output, untracked) deleted (see §九 round 2).



## 九、Iteration Record (Round 2: Fix Round Review W1–W6 / S1–S7)



> Round 2's re-review conclusion and round 3's follow-up handling are in the next section (§十); this section keeps round 2's original record.



Dispatched `code-review-expert` member for read-only re-review of `c67c382..0867015`, measured conclusion

**0 CRITICAL / 6 WARNING / 7 SUGGESTION**, four gates + TUI smoke (932/932

checks, 89/89 scenarios) all green. Per `task-orchestration.md` §二.6, WARNING is

major, all fixed as follows (member's self-reported numbers not cited directly, all re-run by main agent).



| # | Nature | Disposition |
|---|---|---|
| W1 | Extension docs still had "minimal regex fallback" promise, directly contradicting the new test in the same commit | ✅ Fixed: `extensions.en.md` / `.zh.md` §4.8 changed to "registration is all-or-nothing, use `api.highlight.register` instead for fallback", aligned with `services/extensions.py` wording |
| W2 | **Regression introduced this round**: `hyphenated_idents` made identifiers "whole string not in vocabulary" lose all color (vendor prefix / CSS custom properties) | ✅ Fixed: `_classify_ident` adds **segmented fallback** (when whole string misses, look up vocabulary segment left→right), `-webkit-transform` / `-ms-grid-row` / `--brand-color` restore baseline coloring and the whole word is more complete; `.btn-primary` etc. fully-unknown segments still uncolored; add 2 assertions |
| W3 | `paren_vars` silently depends on `sigils=True`, enabling alone silently drops `$(VAR)` | ✅ Fixed: tokenizer condition changed to `(spec.sigils or spec.paren_vars)`, two switches independent; add "only `paren_vars` enabled" case |
| W4 | `property` overreached and squashed `type` (CSS `:hover` went from `type` to `property`); "fully deterministic" claim too strong, its invariant has no test; **root cause: the table mixed in capture names (`function.call` etc.) while sort keys carry kinds, these entries were always dead** | ✅ Fixed: `_KIND_PRECEDENCE` rewritten as a **total order on SYNTAX_KINDS** (`function` > `type` > `property` > `builtin` > `constant` > `string` > `number` > `keyword` > `decorator` > `operator` > `comment` > `heading` > `emphasis` > `link`), `type` moved forward to eliminate CSS side effect; new `_KIND_RANK_OTHER` + docstring writes "extension custom kinds may still tie"; add guards for "total order + no duplicate ranks + bundled-query kinds fully covered + `type` < `property` < `string`" |
| W5 | README language wording wrong (`~28` actually 30, exception list missed SCSS/LESS, while SCSS/LESS are exactly what round G5 made regex-only), manual and extension docs self-contradict within three lines | ✅ Fixed: measured 30 `LangSpec.name` / 25 with grammar packages / package-less are `{ini, jsonc, less, perl, scss}` / 72 candidates; README×2, manual×2, extensions×2 unified to "30 built-in languages, 25 driven by syntax tree — except JSONC, INI, Perl, SCSS, LESS" |
| W6 | ruby vocabulary migration half-done: 7 words simultaneously in `keywords` and `builtins` (keywords take priority → dead data), `each`/`map` thrown into empty set | ✅ Fixed: `_RUBY_KEYWORDS` removes `require`/`include`/`extend`/`attr_*`, `_RUBY_BUILTINS` adds `each`/`map`; measured `keywords ∩ builtins == ∅` (perl same); invariant test expanded to 5 languages and adds `builtins ∩ keywords` |
| S1 | Capture-name scan false-positives on tree-sitter predicates and `@name` inside string literals | ✅ Fixed: strip `(#...)` predicate tails and quoted strings before scanning; add injected guard case (after injection `not_a_capture` not false-reported, `var` still found) |
| S2 | `_PAREN_VAR_RE` insufficient greediness, `$(shell echo $(X))` trailing `)` loses color | ✅ Fixed: allow one nesting level; add assertion |
| S3 | `format_filetype_candidates(limit=0)` first item empty | ✅ Fixed: `limit = max(1, limit)`; add assertion |
| S4 | `_css_family` is the only file-wide helper, visually breaks the "vocabulary→register" rhythm | ⬜ No change (member explicitly marked acceptable; logically right after CSS vocabulary is reasonable, motivation commented) |
| S5 | `at_sigil` two gaps: ruby `@@rest` leading `@` misses, PowerShell `@(Get-Process)` array subexpression uncolored (latter is pre-existing behavior, not introduced this round) | ⬜ Registered as known limitation (see below) |
| S6 | `cast(Any, MagicMock())` ×6 with no reason comment (`python-coding-style.md` §3.3) | ✅ Fixed: merged into single `mock` variable with R2/R6 reason comments |
| S7 | Template docstring text itself still unguarded (change the `.gitignore` lie back, 12 cases still all green) | ⬜ Registered as known limitation: behavior side already pinned by `tokenize_document(["*.log"], "plaintext") == [[]]`, text-matching prose is a high-brittleness assertion, not worth the tradeoff |



### Round 2 Gate Measurements (main agent personally ran)



| Gate | Result |
|---|---|
| pyright strict | **0 errors, 0 warnings, 0 informations** |
| pytest full | **1746 passed, 8 skipped in 238.53s** (round 1 was 1740, +6) |
| Architecture tests | **22 passed** (midway triggered `test_no_type_checking` due to a banned word in a comment, recovered after rewording) |
| Coverage | **91.20%** (≥75) |



Key samples measured after tie-break fix (aligned line-by-line with the direction review W4 pointed out):

`json '{"k": 1, "s": "v"}'` → `property '"k"'` / `number 1` / `property '"s"'` /

`string '"v"'`; `js 'obj.m();'` → `function 'm'`; `css 'a:hover { b: c }'` →

`type 'a'` / `type 'hover'` / `property 'b'` (**restored baseline**); `yaml 'key: "v"'` →

`property 'key'` / `string '"v"'`.



### Known Limitations Leftover (registered, out of scope this round)



1. `sql.scm` numeric coloring: `tree-sitter-sql 0.3.11` has only a single `(literal)` node covering

   both strings and numbers, syntactically objectively indistinguishable;

2. php `#` line comment / PowerShell `<# #>` block comment: `LangSpec` has only a single comment-field group,

   having both needs a second group;

3. `at_sigil` doesn't cover ruby `@@rest`'s leading `@`, PowerShell `@(...)` array subexpression

   (latter is pre-existing behavior);

4. fsharp template's node names not runtime-verified (`tree-sitter-fsharp` not installed, takes `skipif` +

   static capture-name check); once someone installs that package, the template may fail at registration;

5. Template docstring prose promises have no automated guard (behavior side pinned, see S7);

6. `python.scm` / `shell.scm` carry CRLF line endings in the commit tree (**not introduced this round**, git already tracks them so

   `git status` is clean); adding `.gitattributes` to unify line endings would change repo-wide policy, out of scope this round.



## 十、Iteration Record (Round 3: Fix Round Re-review W2' and 4 New SUGGESTION)



Round 2 targeted re-review conclusion: **W1, W3, W4, W5, W6 fixed for real** (W4's root cause — sort keys carry the

kind after `capture_map` mapping, while the old table mixed in capture names — independently confirmed by the member using `raw()` to reproduce

`_highlight`'s span collection; table verified as a total order on SYNTAX_KINDS: missing 0 /

extra 0 / duplicate ranks False, the 12 kinds bound by bundled queries are all in the table, 25 languages × 200

shuffles **0 nondeterministic lines**; old vs new output line-by-line diff **only CSS `:hover` one line differs**, the other 24

languages completely identical). **W2 partially fixed, and introduced 1 new WARNING.**



| # | Nature | Disposition |
|---|---|---|
| W2' | **Side effect of round 2's fix**: segmented fallback "any segment hit → whole string colored" mis-colored 21 of 23 real CSS class names (`type` 20 via `_CSS_TAGS`, `builtin` 1 via `_CSS_PROPERTIES`), e.g. `.nav-item` / `.main-content` / `.form-control`; the victim surface is exactly the "regex-only install" fallback path this round wanted to protect; and the counter-assertion only checked `builtin` kind, only 1 class name, `type` path completely uncovered | ✅ Fixed: move the fallback **after the `.` and `(` rules** — `.nav-item` falls to the existing "leading dot → `property`" semantics (consistent with today's `.foo`, not new behavior); counter-assertion expanded to 10 class names × `type`/`builtin`/`constant`/`keyword` four kinds all checked. Measured 5 class names all `property` (0 mis-colored), `-webkit-transform` / `--brand-color` / `var(--brand-color)` / `font-size` still colored (**W2 benefit zero loss**) |
| New S1 | See above (counter-assertion coverage insufficient) | ✅ Fixed (same as above), and assert each `red` still colored |
| New S2 | CSS `:hover` only has structural assertion (`ranks["type"] < ranks["property"]`), missing end-to-end sample | ✅ Fixed: `_PackCase`'s css sample adds `a:hover {` line, end-to-end assert `type 'a'` + `type 'hover'` (deleting `css.scm`'s `(class_name) @type` would turn red) |
| New S3 | `_classify_ident` whole-string and segmented two paths look up table in inconsistent order (pure maintainability; CSS three tables pairwise disjoint so no mis-classification currently) | ✅ Fixed: two paths unified to keywords → constants → types → builtins |
| New S5 | "30 built-in languages / 25 syntax-tree driven" are hardcoded numbers in 6 docs, no test pins them to the engine | ✅ Fixed: new `test_builtin_grammar_coverage_matches_the_documented_counts`, asserts "package-less == `{ini, jsonc, less, perl, scss}`" and the two numbers 30 / 25 — adding a language later turns the test red first, forcing doc sync |
| New S4 | `python.scm` / `shell.scm` carry CRLF line endings (not introduced this round) | ⬜ Registered as known limitation |



### Round 3 Gate Measurements (main agent personally ran)



| Gate | Result |
|---|---|
| pyright strict | **0 errors, 0 warnings, 0 informations** |
| pytest full | **1747 passed, 8 skipped in 251.10s** (round 2 was 1746, +1) |
| Architecture tests | **22 passed** |
| Coverage | **91.19%** (≥75) |



> Pitfall note: in one coverage run `tests/test_completion_popup.py::

> test_escape_then_ctrl_space_restores_the_popup` failed; re-ran per `subagent-workflow.md`

> §三.3 to confirm — the whole file's 33 cases and that single case both pass in isolation, it's Textual

> pilot timing jitter when running pytest concurrently (review member running verification at the same time), **assertion unchanged**; subsequent coverage run had no failures.
