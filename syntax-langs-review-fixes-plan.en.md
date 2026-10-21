# syntax-langs-review-fixes-plan (Fixing the issues listed in `2026-10-04-syntax-langs.md`)

> **Implementation status**: ✅ Implemented — full verification on 2026-10-05: the document's self-description is consistent with the code artifacts.

Review of IKJLTB branch `enh/syntax-langs`, conclusion MINOR ISSUES: 0 CRITICAL / 5 WARNING / several SUGGESTION).

worktree: `../yate-syntax-langs`, branch `enh/syntax-langs` (**continuation task, reusing the existing worktree and its `.venv`**; sandbox self-verifies `.venv\Scripts\python.exe -c "import yate; print(yate.__file__)"` → `<worktree>\yate\__init__.py`). Review §I records that **W3 acceptance was not executed**; this plan covers it as well.

## I. Goals and Non-goals

### Goals

1. Fix the issues within §II G1–G8 (gap-filling) and §III H1–H10 (six-dimension findings) that **can be closed within the existing implementation**;

2. Add two static guards (G4) plus a batch of regression cases, locking down the boundary between "document/example promises" and "engine capabilities";

3. Complete the leftover W3 acceptance (`*.py.example` loads, registers successfully, tokenize is non-empty), and harden it into a test, eliminating the zero-defense situation where "templates are entirely outside any quality gate" (H8);

4. Keep all gates green: pyright zero diagnostics + pytest all green + architecture tests 22 passed + coverage ≥75.

### Non-goals

- No new languages, no new tree-sitter grammar packages, no lifting of the `<0.26` upper bound;

- Do not add "grammar failure still keeps regex fallback" to `api.syntax.register_tree_sitter` — review H8 judged this promise invalid, choosing to **fix the documentation** rather than change implementation semantics (rationale in §III.7);

- Do not introduce tree-sitter grammar for SCSS/LESS (no `tree-sitter-scss`/`-less` on PyPI), only fix the routing (no longer misusing the CSS grammar);

- No markdown inline injections, no separate `.tsx` grammar (same as upstream plan §I non-goals).

## II. Investigation Findings (key facts, with measurements)

| Fact | Evidence |
|---|---|
| Review file is in the worktree, not the main repo | `../yate-syntax-langs/.trae/reviews/2026-10-04-syntax-langs.md`; main repo `git worktree list` → `<worktree> [enh/syntax-langs]` |
| Sandbox has **24 grammar packages** installed (xml also covers xaml), `tree_sitter` 0.25.2 not blocked by `_BLOCKED_TS` | `.venv\Scripts\python.exe -m pip list`; `languages.py:37-67` |
| The only package **not** installed is perl (uses regex by design), plus `tree_sitter_fsharp` involved in 5 examples | `pyproject.toml` extras, `pack/_common.py:36-62` |
| fsharp acceptance objectively cannot run (`tree-sitter-fsharp` not installed) | Review §I W3; `load_language_from_grammar` raises `ValueError` when package missing (`languages.py:285-288`) |
| `@builtin` not registered → `kind is None` → `continue` discards | `languages.py:123-149`, `backend.py:68-71` |
| `SYNTAX_KINDS` does contain `builtin` / `heading` / `emphasis` | `tokens.py:29-44` |
| `heading` / `emphasis` mapping keys have zero usage within `queries/` | `markdown.scm:8-13` titles use `@keyword`; `grep @heading\|@emphasis queries/` zero hits |
| `scss`/`less` share the same spec with `css` (`spec.name == "css"`), while `resolve()` looks up by `spec.name` | `regex_backend.py:452-458`, `languages.py:328-334` |
| Review H8's judgment about "registration failure still leaves regex fallback" holds | `register_language(LangSpec(name=key), ...)` runs **after** `load_language` succeeds (`languages.py:244-255`) |
| Win/lose of dual capture on same span decided by `dict(cursor.captures(...))` key order | `backend.py:157-159` `sorted` stable + no secondary sort key |
| `:set filetype=` candidates currently 62 keys + 28 names (≈77 deduped), both places do full join | `commands.py:274`, `editor.py:823`; truncation style see `diagnostics.py:329-332` |
| fsharp template's `_CAPTURE_MAP={"identifier": "function"}` is dead config | query has no `@identifier` capture; `DEFAULT_CAPTURE_MAP` also has no `identifier` |
| `Path('.gitignore').suffix == ''` → `Document.filetype` falls back to `plaintext` | leading-dot filenames have no suffix (review G3 measurement) |

## III. Alternative Approaches and Veto Reasons

1. **G1 (markdown fence language label)**

   - ❌ Change `@builtin` at `markdown.scm:17` to `@function.builtin`: value is still `builtin` kind, but the capture-name semantics become "builtin function", unrelated to "language label of fenced code block";

   - ✅ Add `"builtin": "builtin"` to `DEFAULT_CAPTURE_MAP` (`SYNTAX_KINDS` has `builtin`), and harden "scm capture names must be registered" into an invariant via G4's static test.

2. **G2 (heading/emphasis dead mappings)**

   - ❌ Delete `heading`: `markdown.scm`'s `atx_h*_marker` / `setext_h*_underline` clearly have nodes available;

   - ✅ Change title marker to `@heading` (`SYNTAX_KINDS["heading"] = syn_keyword`, **color unchanged**, only the contract name changes) and sync `tests/test_ts_backend.py:297` assertion; `emphasis` conversely — the block-level markdown grammar package has no inline nodes, no scm will use it, **remove from the mapping table** to avoid "appears supported, actually ineffective".

3. **G5 (scss/less routing)**

   - ❌ Add a "regex-only" list on the ts side: would require `resolve()` to know the regex side's intent in reverse, adding a layer of coupling;

   - ✅ Split `scss` / `less` into independent `LangSpec` (`name="scss"` / `name="less"`): when `resolve()` can't find a `BUILTIN_PACKS` entry it naturally degrades to regex, extension keys unchanged (no doc wording change needed).

4. **H2 (`@` always treated as decorator) / H3 (`$(VAR)` unrecognized)**

   - ❌ Change `_IDENT_RE` to allow `-`/`@` starts: would affect word-list matching across all 28 specs;

   - ✅ Add **switches** to `LangSpec` (`at_sigil` / `paren_vars`), only enabling on the specs that need them; `api.highlight.spec(**kwargs)` passes through to `LangSpec`, extension authors share it, and the bilingual field table is synced.

5. **H5 (same-span dual capture win/lose by dict order)**

   - ❌ Delete the wide-capture fallback (`c.scm:51` and 8 similar `(field_identifier) @property`): tree-sitter queries **cannot express "not a call"** (no negation predicate), deleting it would leave `obj.field` entirely uncolored;

   - ❌ Rely on pattern writing order: py-tree-sitter's `captures()` returned dict key order has no cross-version contract;

   - ✅ Add an **explicit secondary sort key** (kind priority table) in `backend.py::_tokens_for_row`, write the tie-break rule in the docstring, and add a deterministic unit test. scm unchanged.

6. **H8 (example templates zero gate)**

   - ❌ Include `.py.example` in `pyproject.toml`'s `include` + pyright: the templates are **intentionally** teaching code (including "demo" dead config); including them in static checks would conflict with §I non-goals;

   - ✅ Add `tests/test_extension_examples.py`: `ast.parse` all templates (blocks syntax rot) + actually execute `setup()` with a stub `ExtensionAPI` and assert successful registration, `tokenize_document` non-empty (`fsharp` uses `skipif` for missing grammar package, `yatesh` needs `.so` also skips) — this also completes the W3 acceptance.

7. **W3 leftover acceptance (fsharp cannot run)**

   - ❌ Stuff `tree-sitter-fsharp` into `[ts]` extras: plan §III.4 explicitly states examples only demonstrate the channel, not entering the builtin table;

   - ✅ Change template docstring to **truthfully** state "missing dependency / invalid query = extension load fails and is recorded in `record.error`, no silent fallback to plain text" (H8-1), test uses `skipif` to express "skip if not installed".

## IV. Step-by-step Implementation Plan

### W1 Engine and Registry (main agent, `yate/` exclusive)

- Input: this plan §II fact list.

- Files changed and per-issue mapping:

| File | Change | Issue |
|---|---|---|
| `yate/editor_syntax/regex_backend.py` | `LangSpec` adds three switches `at_sigil` / `paren_vars` / `hyphenated_idents` and wires them through `_spec()`; `_tokenize_code_line` emits `@name` as `property` per `at_sigil`; `_code_line_pattern` adds `\$\([^)\n]*\)` and hyphenated-identifier branch | H2, H3, H10-5 |
| same | perl adds `func_def_words={"sub"}`; `_PERL_KEYWORDS` dedupes literals; perl/ruby builtin functions moved from `keywords` to `builtins`; remove unreachable entries (`_LUA_TYPES.function` / `_PS_TYPES.switch` / `_PHP_TYPES.static`,`callable`); SQL case expansion promoted to named constants `_SQL_KEYWORDS_ALL` etc. | H1, H10-1/2/3/4 |
| same | `css` / `scss` / `less` split into three independent specs (keys unchanged, names separated); `xaml` adds `_XAML_TYPES` element word list | G5, G6 |
| same | `make` removes dead item `-include` and enables `paren_vars` | H3 |
| `yate/editor_syntax/ts_backend/languages.py` | `DEFAULT_CAPTURE_MAP` adds `"builtin": "builtin"`, removes dead key `emphasis`; `_load_builtin`'s `except` adds `log.debug(..., exc)` | G1, G2, H4 |
| `yate/editor_syntax/ts_backend/backend.py` | Add kind priority table + secondary sort key, write tie-break in docstring | H5 |
| `queries/markdown.scm` | Title marker `@keyword` → `@heading` | G2 |
| `queries/xaml.scm` | Add header line "keep in sync with xml.scm" | H6 |
| `queries/html.scm` | Remove redundant `:17` subset (produces identical span as `:14`) | H7-4 |
| `queries/php.scm` | After probe confirms node names, add interpolated-string capture | H7-2 |
| `queries/yaml.scm` | After probe confirms, add quoted-key capture, visually consistent with unquoted key | H7-3 |

- Output: each change has a corresponding regression case (W3), gates zero diagnostics.

- Acceptance commands:

  - `.venv\Scripts\python.exe -m pytest tests/test_highlight.py tests/test_ts_backend.py -q`

  - Probe (temporary script, delete after verification): `php` interpolated string, `yaml` quoted key, `markdown` fence info_string — assert each node name one by one.

### W2 Example Templates and Docs (main agent, `yate/` exclusive)

- Files changed:

  - `yate/extensions/batch_syntax.py.example`: remove "labels" from docstring (engine has no label/goto handling);

  - `yate/extensions/diff_syntax.py.example`: remove dead item `"GIT"` and case-duplicate `"binary"`;

  - `yate/extensions/fsharp_syntax.py.example`: change docstring to truthfully describe load-failure semantics; remove dead config `_CAPTURE_MAP` (replace with comment "add mappings here");

  - `yate/extensions/git_syntax.py.example`: docstring corrects that `.gitignore` has no suffix, requires manual `:set filetype=gitignore`;

  - `yate/services/extensions.py`: `register_tree_sitter` docstring corrects "minimal regex fallback" promise;

  - `yate/docs/extensions.en.md` / `.zh.md`: remove `%VAR%` promise; `LangSpec` field table adds 3 new switches; §4.7 wording aligned with implementation;

  - `yate/resources/manual.en.md` / `manual.zh.md`: "--setup-defaults" "two extension examples" → 7 (batch/diff/example_ext/fsharp/git/ini/yatesh); FAQ language list kept self-consistent with "except JSONC, INI, Perl" wording; zh side template list adds `fsharp_syntax.py.example`;

  - `README.md` / `README.zh.md`: fix the self-contradiction of "everything above plus Python/Shell" and the erroneous Perl listing (change to "25 langs (except JSONC, INI, Perl)" wording);

  - `yate/commands.py` / `yate/editor.py` / `yate/diagnostics.py`: shared truncation helper (H9).

- Acceptance commands: `.venv\Scripts\python.exe -m pyright yate/ tests/ tools/`;

  `.venv\Scripts\python.exe -m pytest tests/test_docs.py -q` (if doc-consistency cases exist);

  `rg`-style checks: docs no longer contain `%VAR%`, "two extension examples".

### W3 Tests (main agent, `tests/` exclusive)

- Files changed:

  - `tests/test_ts_backend.py`: add `test_bundled_queries_only_use_registered_captures` (statically scan `queries/*.scm` non-comment lines' `@name` ⊆ `DEFAULT_CAPTURE_MAP`, **without depending on any grammar package**), `test_builtin_packs_match_packaging_manifests` (`BUILTIN_PACKS` ≡ `pack/_common.py` `_TS_PACKAGES` ≡ `pyproject.toml`'s `ts` / `dev` extras), same-span tie-break deterministic unit test, markdown `heading` assertion synced;

  - `tests/test_highlight.py`: `test_sql_keywords_are_case_insensitive` switched to uppercase SQL (truly hits the case-expansion derivation, removing the derivation turns it red); add perl `sub` function name, perl/ruby `@` sigil, make `$(VAR)`, scss/less not falling to CSS grammar fallback assertions;

  - `tests/test_extension_examples.py` (new): template `ast.parse` + stub API executes `setup()` - `tokenize_document` non-empty (completes W3 acceptance).

- Acceptance command: `.venv\Scripts\python.exe -m pytest tests/ -q`.

### W4 Wrap-up (main agent, mandatory)

- Full gates:

  - `.venv\Scripts\python.exe -m pyright yate/ tests/ tools/`

  - `.venv\Scripts\python.exe -m pytest tests/ -q`

  - `.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q`

  - `.venv\Scripts\python.exe -m pytest tests/ -q --cov=yate --cov-fail-under=75`

- Backfill this plan §VI execution record (real numbers + deviations) + fix review G8's stale line-number pointers; add a back-link to this plan in the review record (`doc-conventions.md` §II.2 requires bidirectional links);

- Commit step-by-step per `git-commit-message.md` (**commit only, do not push**).

## V. Execution Waves and Sub-agent Scheduling

```mermaid
flowchart TD
    W1["W1 引擎与注册表<br/>regex_backend / languages / backend / 9 个 scm<br/>(主代理, yate/ 独占)"] --> W2["W2 示例模板与文档<br/>7 模板 + 扩展文档 + manual + README<br/>(主代理)"]
    W1 --> W3["W3 测试<br/>test_ts_backend / test_highlight / 新建 test_extension_examples<br/>(主代理)"]
    W2 --> W4["W4 全量门禁 + 回填 + 分步提交<br/>(主代理)"]
    W3 --> W4
```

**Sub-agent scheduling note (explicit deviation record)**: The delegatable surface this round, per `subagent-workflow.md` §I.3, is only `tests/`, while W3's assertions all depend on implementation details not yet finalized in W1 (new `LangSpec` switches, tie-break rules, scm changes); parallelism would read unfinalized code; W1/W2 are entirely under `yate/`, which sub-agents must not modify.

Therefore, per §I general rule, keep the main-agent fallback path: **W1–W4 executed by the main agent personally**, no members dispatched, no team built.

## VI. Risks and Rollback

| Risk | Mitigation |
|---|---|
| After splitting `scss`/`less`, `available_filetypes()` candidate set changes, breaking existing completion assertions | Verified by measurement: keys (`scss`/`less`) unchanged, only 2 language names added; `test_available_includes_keys_and_names` has no candidate-count assertion, unaffected |
| `LangSpec` adding fields affects `api.highlight.spec(**kwargs)` and `test_architecture` static assertions | Fields have defaults; pyright + architecture test double gates intercept (measured 0 diagnostics / 22 passed) |
| scm changes (php/yaml/markdown) node names mismatch actual grammar → Query construction fails and degrades to regex | Before changing, run probe to enumerate real node names (`encapsed_string` / `double_quote_scalar` / `single_quote_scalar` / `info_string`); after changing, all 25 packs load + query succeed, per-language sample cases still green |
| tie-break priority table may conflict with some language's existing appearance | Priority only applies to **fully same-span**, does not change nesting relations; compared 25-language sample outputs (incl. json `property` vs `string`, c/js method calls) |
| Example tests execute `setup()` with stub API, stub drifts from real `ExtensionAPI` | Use **real** `ExtensionAPI` (only context is MagicMock), signature drift intercepted by pyright; measured pyright 0 diagnostics |
| Rollback path | Language-level = revert single scm; field-level = revert `LangSpec` three switches; whole-round = `git revert` this task's commits |

## VII. Per-item Disposition (Review G1–G8 / H1–H10)

| ID | Disposition | Landing |
|---|---|---|
| G1 | ✅ Fixed | `DEFAULT_CAPTURE_MAP` adds `"builtin": "builtin"`; `markdown.scm` fence language label measured to get `builtin` token |
| G2 | 🟡 Partial (intentional deviation) | `heading` changed to **actually be used** (`markdown.scm` title marker + synced test assertion); `emphasis` **kept** rather than deleted — measured that besides `emphasis` there are 10 more keys (`attribute` / `escape_sequence` / `keyword.*` / `type.definition` …) also unused by any builtin scm; they are reserved vocabulary for extension authors' grammars, deleting would break upstream conventions. Changed to write this fact above the mapping table, and added a comment |
| G3 | ✅ Fixed (4 places) | Remove `%VAR%` promise (en/zh); "two extension examples" → 7 (en/zh); README bilingual wording changed to "except JSONC, INI, Perl"; `git_syntax.py.example` corrects `.gitignore` has no suffix, requires manual `:set filetype=gitignore`. Also fix zh manual template list missing `fsharp` |
| G4 | ✅ Fixed | Add `test_bundled_queries_only_use_registered_captures` (static scm scan, **no grammar package dependency**) and `test_builtin_packs_match_packaging_manifests` (`BUILTIN_PACKS` ≡ `ts` extra ≡ `pack/_common.py::_TS_PACKAGES`, `dev` is superset) |
| G5 | ✅ Fixed | `scss`/`less` split into independent `LangSpec` (`_css_family()`), keys unchanged; measured `available_for("css")` true while `scss`/`less` false |
| G6 | 🟡 Partial (intentional deviation) | Only add `xaml`'s `_XAML_TYPES` (60 common WPF/UWP elements); `xml` not added — XML tag set is open, compiling a word list would only give **wrong** expectations; the "still colored" in plan §I.2 is already satisfied by comments/attribute values/entities |
| G7 | ✅ Fixed | Cases add uppercase SQL (`SELECT` / `FROM` / `COUNT`), removing case-expansion derivation turns red |
| G8 | ✅ Fixed | `syntax-langs-plan.md` §II stale line numbers changed to locate by case name |
| H1 | ✅ Fixed | perl `func_def_words={"sub"}`, measured `sub foo {` → `function foo` |
| H2 | ✅ Fixed | `LangSpec.at_sigil` switch, enabled for perl/ruby/powershell (measured `@items`/`@ivar`/`@rest` → `property`), python still `decorator`; bilingual field table added |
| H3 | ✅ Fixed | Remove dead item `-include`; add `LangSpec.paren_vars`, make enabled, measured `$(OS)` → `property` |
| H4 | ✅ Fixed | `except Exception as exc` + `log.debug("tree-sitter load error for %s: %s", ...)`, probe confirms bad query still degrades without crash |
| H5 | ✅ Fixed (in-plan deviation) | Use "code-level deterministic tie-break" rather than delete scm wide captures: `_KIND_PRECEDENCE` / `_KIND_RANK` + secondary sort key, write in docstring; add order-independence unit test. **scm unchanged** — tree-sitter queries have no negation predicate, `obj.field` cannot be distinguished from a call |
| H6 | ✅ Fixed | `xaml.scm` header adds "keep in sync with xml.scm" note |
| H7 | 🟡 3/4 | php adds `encapsed_string` (measured `"a $name b"` colored); yaml adds quoted key (measured `"key"` → `property`); html removes true-subset duplicate line; **`sql.scm` numeric not fixed** — `tree-sitter-sql 0.3.11` has only a single `(literal)` node covering both strings and numbers, indistinguishable at grammar level, registered as known limitation |
| H8 | ✅ Fixed (6 items) | 4 templates' docstring/word-list corrections; fsharp dead config `_CAPTURE_MAP` cleared and commented for purpose; `services/extensions.py` corrects "minimal regex fallback" promise; **add `tests/test_extension_examples.py`** (7 templates `ast.parse` + 4 declarative templates truly register and assert tokenize non-empty + template list count aligned with manual) — templates enter gate henceforth |
| H9 | ✅ Fixed | Extract `format_filetype_candidates(limit=12)`, reused in `commands.py` / `editor.py` / `diagnostics.py` (originally `diagnostics.py` inline, other two full join) |
| H10 | ✅ Fixed (5/6) | perl duplicate literals removed; perl/ruby builtin functions moved into `builtins` (ruby `each` moved out of keywords); unreachable entries deleted (lua/ps/php total 4); SQL case expansion promoted to `_SQL_*_ALL` named constants; CSS hyphenated properties fixed via `hyphenated_idents` (`font-size` colored as whole, numbers still normal). **php `#` line comment / powershell `<# #>` block comment not done** — `LangSpec` has only single `line_comment` and `block_comment` fields, having both needs a second field group, benefit below cost, registered as todo |

## VIII. Execution Record (backfilled 2026-10-04)

### Probe (run once before/after change, delete after verification)

- Node names measured: `php` → `encapsed_string` / `string_content`; `yaml` → quoted key is `flow_node > double_quote_scalar` (**no** `string_scalar` child node, so existing pattern doesn't cover it); `markdown` → `info_string > language`.

- After change, all 25 `BUILTIN_PACKS` load + `ts.Query` construction succeed, per-assertion passes (incl. markdown `heading`/`builtin`, php interpolated string, yaml quoted key, json same-span, html tags, scss/less not falling to CSS grammar, bad query degradation).

- Probe scripts (`_probe_nodes.py` / `_probe_verify.py`) and their output have been deleted.

### W1 Engine and Registry

- Changes: `regex_backend.py` (3 `LangSpec` switches + perl/ruby/xaml/scss/less/make word lists + SQL named constants + 4 unreachable entries), `languages.py` (`builtin` mapping + exception debug), `backend.py` (`_KIND_PRECEDENCE` tie-break), 5 scm.

### W2 Example Templates and Docs

- Changes: 4 templates docstring/word lists + `batch` enables `at_sigil` (`@echo off` was originally treated as decorator, exposed by new test) + `yatesh` docstring converted to raw string (original docstring triggered `SyntaxWarning: invalid escape sequence '\p'`, exposed by new test); `services/extensions.py` docstring; `extensions.en/zh.md` (remove `%VAR%`, add 3 field-table rows, SCSS/LESS wording); `manual.en/zh.md` (7 templates, FAQ wording, zh adds fsharp); `README.md` / `README.zh.md`; `commands.py` / `editor.py` / `diagnostics.py` (H9 shared helper).

### W3 Tests

- `tests/test_ts_backend.py`: +4 cases (capture-name invariant, packaging manifest consistency, markdown two capture names, same-span order-independence, scss/less name separation), markdown sample assertion synced to `heading` + `builtin`.

- `tests/test_highlight.py`: +9 cases (perl `sub`, `print` builtin, at_sigil three languages + python counter-example, make `$(VAR)` + dead item, css hyphenated, scss/less reuse, word list no dead items, candidate truncation), `test_sql_keywords_are_case_insensitive` adds uppercase assertion (G7).

- `tests/test_extension_examples.py` (new, 12 cases): **completes the W3 acceptance that review §I could not run manually**.

### W4 Gate Measurements (main agent personally ran, worktree sandbox)

| Gate | Command | Result |
|---|---|---|
| pyright strict | `python -m pyright yate/ tests/ tools/` | **0 errors, 0 warnings, 0 informations**, EXIT=0 |
| pytest full | `python -m pytest tests/` | **1740 passed, 8 skipped in 234.39s**, EXIT=0 (baseline 1718/7 → +22 cases +1 skip[fsharp]) |
| architecture tests | `python -m pytest tests/test_architecture.py` | **22 passed**, EXIT=0 |
| coverage | `python -m pytest tests/ -q --cov=yate --cov-fail-under=75` | **91.20%** (≥75), EXIT=0 |

### Deviation Summary

1. G2 only changed `heading`, kept `emphasis` (along with the other 10 unused keys) as reserved vocabulary for extension grammars;

2. G6 only added xaml word list, xml not added (open tag set, word list would give wrong expectations);

3. H5 uses code-level tie-break, scm wide captures kept (query language cannot express "non-call");

4. H7's `sql.scm` numeric coloring not done (grammar has only single `literal` node);

5. H10's php `#` line comment / powershell `<# #>` block comment not done (need second comment field group);

6. **No sub-agents dispatched**: delegatable surface only `tests/`, whose assertions depend on W1's unfinalized implementation; W1/W2 entirely under `yate/` (`subagent-workflow.md` §I.3), so W1–W4 executed by main agent.

7. Leftover: `_gate_pytest.txt` (this round's gate output, untracked) deleted (see §IX round 2).

## IX. Iteration Record (Round 2: fix-round review W1–W6 / S1–S7)

> Round 2's re-review conclusion and round 3's follow-up handling see next section (§X); this section keeps round 2's original record.

Dispatched `code-review-expert` member read-only re-review of `c67c382..0867015`, measured conclusion **0 CRITICAL / 6 WARNING / 7 SUGGESTION**, four gates + TUI smoke (932/932 checks, 89/89 scenarios) all green. Per `task-orchestration.md` §II.6, WARNING is major, all fixed as follows (member's self-reported numbers not directly cited, all re-run by main agent).

| ID | Nature | Disposition |
|---|---|---|
| W1 | Extension doc residual "minimal regex fallback" promise, directly contradicting the new test in same commit | ✅ Fixed: `extensions.en.md` / `.zh.md` §4.8 changed to "registration is all-or-nothing, use `api.highlight.register` separately for fallback", aligned with `services/extensions.py` wording |
| W2 | **Regression introduced this round**: `hyphenated_idents` makes identifiers "whole string not in word list" completely uncolored (vendor prefix / CSS custom properties) | ✅ Fixed: `_classify_ident` adds **segmented fallback** (when whole string misses, look up word list left→right per segment), `-webkit-transform` / `-ms-grid-row` / `--brand-color` restore baseline coloring and whole-word more complete; `.btn-primary` etc. all-unknown segments still uncolored; add 2 assertions |
| W3 | `paren_vars` silently depends on `sigils=True`, enabling alone silently drops `$(VAR)` | ✅ Fixed: tokenizer condition changed to `(spec.sigils or spec.paren_vars)`, two switches independent; add "only `paren_vars` enabled" case |
| W4 | `property` overreaches `type` (CSS `:hover` changed from `type` to `property`); "fully deterministic" claim too strong, its relied-upon invariant untested; **root cause: table mixed in capture names (`function.call` etc.) while sort keys carry kind, these entries were always dead** | ✅ Fixed: `_KIND_PRECEDENCE` rewritten as **total order over SYNTAX_KINDS** (`function` > `type` > `property` > `builtin` > `constant` > `string` > `number` > `keyword` > `decorator` > `operator` > `comment` > `heading` > `emphasis` > `link`), `type` moved forward eliminates CSS side effect; add `_KIND_RANK_OTHER` + docstring writes "extension custom kind may still tie"; add guards "total order + no duplicate ranks + bundled-query kinds fully covered + `type` < `property` < `string`" |
| W5 | README language wording wrong (`~28` actually 30, exception list missing SCSS/LESS, while SCSS/LESS are exactly what this round's G5 turned regex-only), manual and extension doc self-contradict within three lines | ✅ Fixed: measured 30 `LangSpec.name` / 25 with grammar packages / no-package ones are `{ini, jsonc, less, perl, scss}` / 72 candidates; README×2, manual×2, extensions×2 unified to "30 builtin languages, of which 25 are syntax-tree driven — except JSONC, INI, Perl, SCSS, LESS" |
| W6 | ruby word list migration half-done: 7 words simultaneously in `keywords` and `builtins` (keywords priority → dead data), `each`/`map` thrown into empty set | ✅ Fixed: `_RUBY_KEYWORDS` removes `require`/`include`/`extend`/`attr_*`, `_RUBY_BUILTINS` adds `each`/`map`; measured `keywords ∩ builtins == ∅` (perl same); invariant test expanded to 5 languages and adds `builtins ∩ keywords` |
| S1 | Capture-name scan falsely reports tree-sitter predicates and `@name` inside string literals | ✅ Fixed: strip `(#...)` predicate tail and quoted strings before scanning; add injection guard case (after injection `not_a_capture` not falsely reported, `var` still found) |
| S2 | `_PAREN_VAR_RE` insufficient greediness, `$(shell echo $(X))` trailing `)` uncolored | ✅ Fixed: allow one level of nesting; add assertion |
| S3 | `format_filetype_candidates(limit=0)` first item empty | ✅ Fixed: `limit = max(1, limit)`; add assertion |
| S4 | `_css_family` is the only file-wide helper, visually breaks "word list → register" rhythm | ⬜ Not changed (member explicitly marked acceptable; logical position right after CSS word list is reasonable, motivation commented) |
| S5 | `at_sigil` two gaps: ruby `@@rest` leading `@` misses, PowerShell `@(Get-Process)` array subexpression uncolored (latter is pre-existing behavior, not introduced this round) | ⬜ Registered as known limitation (see below) |
| S6 | `cast(Any, MagicMock())` ×6 without reason comments (`python-coding-style.md` §3.3) | ✅ Fixed: merged into single `mock` variable and added R2/R6 reason comments |
| S7 | Template docstring text itself still unguarded (change the `.gitignore` lie back, 12 cases still all green) | ⬜ Registered as known limitation: behavior side already nailed by `tokenize_document(["*.log"], "plaintext") == [[]]`, text-matching prose is high-brittleness assertion, not worth trading for |

### Round 2 Gate Measurements (main agent personally ran)

| Gate | Result |
|---|---|
| pyright strict | **0 errors, 0 warnings, 0 informations** |
| pytest full | **1746 passed, 8 skipped in 238.53s** (vs round 1's 1740 +6) |
| architecture tests | **22 passed** (midway triggered `test_no_type_checking` due to a banned word appearing in a comment, restored after rewording) |
| coverage | **91.20%** (≥75) |

Key samples measured after tie-break fix (aligned one-by-one with review W4's indicated direction):
`json '{"k": 1, "s": "v"}'` → `property '"k"'` / `number 1` / `property '"s"'` / `string '"v"'`; `js 'obj.m();'` → `function 'm'`; `css 'a:hover { b: c }'` → `type 'a'` / `type 'hover'` / `property 'b'` (**restored baseline**); `yaml 'key: "v"'` → `property 'key'` / `string '"v"'`.

### Leftover Known Limitations (registered, outside this round's scope)

1. `sql.scm` numeric coloring: `tree-sitter-sql 0.3.11` has only a single `(literal)` node covering both strings and numbers, objectively indistinguishable at grammar level;

2. php `#` line comment / PowerShell `<# #>` block comment: `LangSpec` has only single comment field group, having both needs a second group;

3. `at_sigil` does not cover ruby `@@rest` leading `@`, PowerShell `@(...)` array subexpression (latter is pre-existing behavior);

4. fsharp template's node names not runtime-verified (`tree-sitter-fsharp` not installed, uses `skipif` + static capture-name check); once someone installs that package, the template may fail registration immediately;

5. Template docstring's prose promises have no automated guard (behavior side already nailed, see S7);

6. `python.scm` / `shell.scm` carry CRLF line endings in the commit tree (**not introduced this round**, git already tracks them so `git status` clean); adding `.gitattributes` to unify line endings would touch repo-wide policy, beyond this round's scope.

## X. Iteration Record (Round 3: fix-round re-review W2' and 4 new SUGGESTIONs)

Round 2 targeted re-review conclusion: **W1, W3, W4, W5, W6 fixed for real** (W4's root cause — sort keys carry the kind after `capture_map` mapping, while the old table mixed in capture names — independently confirmed by member using `raw()` to replicate `_highlight` span collection; table verified as total order over SYNTAX_KINDS: 0 missing / 0 extra / duplicate ranks False, the 12 kinds bound by bundled queries all in table, 25 languages × 200 shuffles **0 non-deterministic lines**; old-vs-new output line-by-line comparison shows **only CSS `:hover` one-line diff**, other 24 languages completely identical). **W2 partially fixed, and introduced 1 new WARNING.**

| ID | Nature | Disposition |
|---|---|---|
| W2' | **Side effect of round 2's fix**: segmented fallback "any segment hit → whole string colored" wrongly colored 21 of 23 real CSS class names (`type` 20 via `_CSS_TAGS`, `builtin` 1 via `_CSS_PROPERTIES`), e.g. `.nav-item` / `.main-content` / `.form-control`; the victim surface is exactly the "regex-only install" fallback path this round wants to protect; and the reverse assertion only checks `builtin` kind, only 1 class name, `type` path completely uncovered | ✅ Fixed: move the fallback **after the `.` and `(` rules** — `.nav-item` falls to existing "leading dot → `property`" semantics (consistent with today's `.foo`, not new behavior); reverse assertion expanded to 10 class names × `type`/`builtin`/`constant`/`keyword` four kinds all checked. Measured 5 class names all `property` (0 wrong colored), `-webkit-transform` / `--brand-color` / `var(--brand-color)` / `font-size` still colored (**W2 benefit zero loss**) |
| New S1 | See above (reverse assertion coverage insufficient) | ✅ Fixed (same as above), and assert `red` still colored one-by-one |
| New S2 | CSS `:hover` only has structural assertion (`ranks["type"] < ranks["property"]`), missing end-to-end sample | ✅ Fixed: `_PackCase`'s css sample adds `a:hover {` line, end-to-end assert `type 'a'` + `type 'hover'` (removing `css.scm`'s `(class_name) @type` would turn red) |
| New S3 | `_classify_ident` whole-string and segmented two paths have inconsistent table-lookup order (pure maintainability; CSS three tables pairwise disjoint so currently no misclassification) | ✅ Fixed: two paths unified to keywords → constants → types → builtins |
| New S5 | "30 builtin languages / 25 syntax-tree driven" are hardcoded numbers in 6 doc places, not nailed to the engine by any test | ✅ Fixed: add `test_builtin_grammar_coverage_matches_the_documented_counts`, assert "no-grammar-package ones == `{ini, jsonc, less, perl, scss}`" and the two numbers 30 / 25 — adding a language in future makes test red first, forcing doc sync |
| New S4 | `python.scm` / `shell.scm` carry CRLF line endings (not introduced this round) | ⬜ Registered as known limitation |

### Round 3 Gate Measurements (main agent personally ran)

| Gate | Result |
|---|---|
| pyright strict | **0 errors, 0 warnings, 0 informations** |
| pytest full | **1747 passed, 8 skipped in 251.10s** (vs round 2's 1746 +1) |
| architecture tests | **22 passed** |
| coverage | **91.19%** (≥75) |

> Pitfall record: in one coverage run `tests/test_completion_popup.py::test_escape_then_ctrl_space_restores_the_popup` failed, per `subagent-workflow.md` §III.3 re-run to confirm — the whole file's 33 cases and that single case alone both pass, belongs to concurrency-run pytest Textual pilot timing jitter (review member running verification concurrently), **assertion not changed**; subsequent coverage run had no failures.
