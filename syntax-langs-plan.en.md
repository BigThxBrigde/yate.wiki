# syntax-langs-plan (issue IKJLTB: extend built-in syntax highlighting)


> **Implementation status**: ✅ Implemented — 2026-10-05 full audit: documentation claims match code artifacts.

worktree: `../yate-syntax-langs`, branch `enh/syntax-langs` (sandbox rebuilt and self-verified:

`.venv\Scripts\python.exe -c "import yate; print(yate.__file__)"` points to worktree).



## I. Goals and Non-Goals



### Goals



1. **Built-in tree-sitter highlighting**: use tree-sitter grammar packages + bundle `queries/*.scm` for the languages listed in the issue: csharp, rust, javascript, typescript, c, cpp, html, css, toml, go, powershell, java, json, lua, make, xml, xaml, php, ruby, markdown, sql, yaml, zig (perl see the "Deviations" section).

2. **regex fallback registration**: add `LangSpec` for languages currently missing from the regex registry (csharp, html, css, powershell, lua, make, xml, xaml, perl, php, ruby, sql, zig), so coloring still works without the `[ts]` dependency, and establish a "suffix → language name" mapping (the ts backend's `resolve()` depends on it, `languages.py:286-317`).

3. **example extensions**: provide 5 `.py.example` templates in `yate/extensions/`, demonstrating syntax highlighting for dos batch, ini, fsharp, git (gitignore/gitconfig), diff via the extension system.

4. **Packaging and docs**: PyInstaller collection manifest, bilingual manual FAQ, extension docs updated in sync.



### Non-Goals



- Do not implement tree-sitter **injections** (cross-syntax coloring of markdown inline elements and html-embedded js/css is out of scope; recorded as a known limitation);

- Do not touch the suffix-inference logic of `Document.filetype` (auto-detection of extensionless files like `Makefile` is out of scope; `:set filetype=` still works);

- Do not lift the py-tree-sitter `<0.26` upper bound (Windows heap-corruption guard retained, `pyproject.toml:36-41`).



## II. Investigation Findings (Key Facts)



| Fact | Evidence |
|---|---|
| ts built-in has only python/bash two entries | `yate/editor_syntax/ts_backend/languages.py:80-83` |
| Adding a language = "filling in 4 tables": `BUILTIN_PACKS` + `queries/<name>.scm` + extras + `_TS_PACKAGES` | `languages.py:160-182`, `pack/_common.py:36-40`, `pyproject.toml:35-44` |
| `resolve()` requires the language name to come from the regex registry `LangSpec.name` | `languages.py:293-297` |
| `api.highlight.register` pins the regex backend via `prefer_regex` | `yate/services/extensions.py:163-164` |
| **csharp is currently pinned by the bundled extension `csharp_highlight.py` via regex** | `yate/extensions/csharp_highlight.py:80-96` |
| 22/23 languages have PyPI grammar packages; `tree-sitter-perl` does not exist | pip index tested (2026-10-04) |
| xaml can reuse the `tree_sitter_xml` module (`_load_builtin` only calls `module.language()`) | `languages.py:169-170` |
| `LangSpec.mode` supports code/json/markdown/config | `regex_backend.py:43` |
| `test_builtin_packs_ship_a_query_file` automatically verifies each new scm exists | `tests/test_ts_backend.py` (2026-10-04 review G8 calibration: original label `:383-386` is obsolete; this test case is in the "cross-module invariants" section, locate it by test-case name when referencing) |
| Subagents must not modify `yate/` product source → 23 scm files written by main agent in person | `subagent-workflow.md` §一.3 |



### PyPI grammar package versions tested (pip index versions, 2026-10-04)



c 0.24.2, cpp 0.23.4, c-sharp 0.23.5, rust 0.24.2, javascript 0.25.0, typescript 0.23.2, html 0.23.2, css 0.25.0, toml 0.7.0, go 0.25.0, powershell 0.26.4, java 0.23.5, json 0.24.8, lua 0.5.0, make 1.1.1, xml 0.7.0, php 0.24.1, ruby 0.23.1, markdown 0.5.1, sql 0.3.11, yaml 0.7.2, zig 1.1.2, fsharp 0.3.12 (only used by example, not added to extras).

**perl: no grammar package on PyPI** (tree-sitter-perl 404).



## III. Alternative Options and Rejection Rationale



1. **tree-sitter-ize perl**

   - ❌ Compile a shared lib in-house and ship it: high cross-platform build cost, violates the lightweight "built-in = fill a table" model;

   - ❌ Introduce a third-party wheel source: untrusted source, not added to the built-in table;

   - ✅ **perl goes through the regex backend** (new LangSpec, pl/pm suffixes), deviating from the issue list and recorded as such; once upstream publishes a package later, it can be added via the existing 4-table filling.

2. **csharp conflict with the existing bundled extension**

   - ❌ Keep `csharp_highlight.py`: its `api.highlight.register` pins `cs` via `prefer_regex`, so ts never takes effect, directly conflicting with the issue goal;

   - ✅ **Delete `csharp_highlight.py`**, and move csharp to built-in (regex LangSpec + ts pack + scm), migrating its tests accordingly.

3. **markdown inline coloring**

   - ❌ Replace regex with ts markdown and then do nothing (inline all gray, worse than current state);

   - ✅ markdown.scm only does block-level (headings/fenced code blocks/quotes/links/code spans), inline emphasis is skipped and the limitation is recorded in docs; the regex backend still keeps the markdown lexicon as a fallback when the dependency is missing.

4. **tree-sitter or regex for example extensions**

   - ini/diff/git have no PyPI grammar packages; whether fsharp/batch have one is secondary;

   - ✅ fsharp example uses `api.syntax.register_tree_sitter` (demonstrates the ts channel, `tree-sitter-fsharp` installed by the user); batch/ini/git/diff examples use `api.highlight.register` (LangSpec declarative channel), covering both extension APIs.

5. **Map `.tsx` to a separate tsx grammar**

   - ❌ `tree_sitter_typescript.language_tsx()` would require changing `_load_builtin` to add a special case, low benefit;

   - ✅ `.tsx` temporarily uses the typescript grammar (jsx nodes uncolored), limitation recorded.



## IV. Step-by-step Implementation Plan



### W1 Core registry and dependencies (main agent)



- Input: the §II fact list of this plan.

- Files to change:

  - `yate/editor_syntax/regex_backend.py`: add 13 `register_language(...)` calls (csharp/html/css/powershell/lua/make/xml/xaml/perl/php/ruby/sql/zig, with suffix mappings: `cs/csx`, `html/htm`, `css/scss/less`, `ps1/psm1/psd1`, `lua`, `mak/mk`, `xml`, `xaml`, `pl/pm`, `php`, `rb`, `sql`, `zig`);

  - `yate/editor_syntax/ts_backend/languages.py`: expand `BUILTIN_PACKS` to python/shell + 22 new mappings (csharp→tree_sitter_c_sharp, xaml→tree_sitter_xml, the rest map by the same name);

  - Create 23 `yate/editor_syntax/ts_backend/queries/*.scm` files (csharp/rust/javascript/typescript/c/cpp/html/css/toml/go/powershell/java/json/lua/make/xml/xaml/php/ruby/markdown/sql/yaml/zig; capture names only use the existing set in `DEFAULT_CAPTURE_MAP`, `languages.py:90-114`);

  - `pyproject.toml`: add 22 grammar packages each to the `ts` and `dev` extras;

  - `pack/_common.py`: add 22 module names to `_TS_PACKAGES`;

  - Delete `yate/extensions/csharp_highlight.py`.

- Output: after dependencies are installed, the per-package probe script passes (each BUILTIN_PACKS entry truly loads + produces tokens on sample text).

- Acceptance commands:

  - `.venv\Scripts\python.exe -m pip install -e ".[dev]"`

  - Probe script (temporary, delete after verification): iterate `BUILTIN_PACKS`, assert `resolve()` is not None and tokenize on sample is non-empty.



### W2 Tests (subagents may take over, files exclusively in `tests/`)



- `tests/test_ts_backend.py`: new-language skipif + one representative highlight assertion per language (at least one each of keyword/comment/string), migrate/delete csharp_highlight-related cases;

- `tests/test_highlight.py`: fallback assertions for the new regex LangSpec;

- `tests/test_extensions.py`: migrate csharp extension-loading cases if any;

- Acceptance command: `.venv\Scripts\python.exe -m pytest tests/ -q`



### W3 example extensions (subagents may take over, files exclusively new `*.example` in `yate/extensions/`)



- Create 5 templates (modeled on `yatesh_syntax.py.example` / the current csharp_highlight structure, not auto-loaded):

  - `batch_syntax.py.example`: `.bat/.cmd`, LangSpec (rem comment, echo etc. keywords, `%VAR%`);

  - `ini_syntax.py.example`: `.ini/.cfg`, LangSpec `config` mode (demonstrates overriding the built-in regex registration);

  - `fsharp_syntax.py.example`: `api.syntax.register_tree_sitter` + `tree-sitter-fsharp`;

  - `git_syntax.py.example`: `.gitignore/.gitconfig`, LangSpec `config`;

  - `diff_syntax.py.example`: `.diff/.patch`, LangSpec (`+++`/`---`/`@@` lines with colorable parts).

- Acceptance: a temporary script strips `.example` from the example, registers it successfully, and tokenizes a sample non-empty (delete the temp file after verification).



### W4 Docs (subagents may take over, files exclusively in docs/manual)



- `yate/docs/extensions.en.md` / `.zh.md`: sync language lists in §4.7/4.8;

- `yate/resources/manual.en.md` / `manual.zh.md`: FAQ "which languages are supported" list (around manual.zh.md:1171-1192);

- `yate/docs/themes.*.md` unchanged (SYNTAX_KINDS unchanged).



### W5 Wrap-up (main agent, mandatory)



- Full gate:

  - `.venv\Scripts\python.exe -m pyright yate/ tests/ tools/` (zero diagnostics)

  - `.venv\Scripts\python.exe -m pytest tests/ -q` (all green)

  - `.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q`

  - `.venv\Scripts\python.exe -m pytest tests/ -q --cov=yate --cov-fail-under=75`

- Backfill the plan doc with real results and deviation records;

- Commit step by step per `git-commit-message.md` (commit only, do not push).



## V. Execution Waves and Subagent Scheduling



```mermaid

flowchart LR

    W1["W1 核心注册表+scm+依赖<br/>(主代理, yate/ 独占)"] --> W2["W2 测试<br/>(子代理, tests/)"]

    W1 --> W3["W3 example 扩展<br/>(子代理, *.example)"]

    W1 --> W4["W4 文档<br/>(子代理, docs/manual)"]

    W2 --> W5["W5 全量门禁+回填+提交<br/>(主代理)"]

    W3 --> W5

    W4 --> W5

```



- W2/W3/W4 files do not overlap and can run 2~3 in parallel per batch (`acceptEdits` explicitly specified);

- `yate/` product source (the W1 registry and 23 scm files) is written by the main agent in person per the rules;

- If a member is declared dead / produces zero output, the main agent takes over directly without blocking the main line.



## VI. Risk List and Rollback



| Risk | Mitigation |
|---|---|
| Individual grammar packages incompatible with py-tree-sitter 0.25 ABI (newer packages like powershell 0.26.4) | W1 probe tests each package; incompatible ones are removed from BUILTIN_PACKS/extras and keep the regex fallback (rollback = delete one mapping line + scm) |
| scm node names do not match the actual grammar node-name → Query construction fails and degrades to regex | Probe script asserts per language that query loads successfully + tokens non-empty; fix scm on failure |
| Adding 22 packages increases `[ts]` install size/duration | Each package is a small precompiled wheel (total roughly 20MB order), acceptable; if exceeded, backfill data and revisit |
| markdown block-level coloring looks poor | Record limitation in docs; if unsatisfactory, the whole mapping can be removed (single-point rollback) |
| Deleting csharp_highlight affects frozen-version extension collection | The extensions Tree in `pack/_common.py` auto-follows directory contents, no spec change needed |
| Rollback path | Whole rollback = `git revert` this task's commit; language-level rollback = delete the corresponding `BUILTIN_PACKS` entry (keeping regex LangSpec returns to the pure-regex current state) |



## VII. Registered Deviations (calibration against the original issue)



1. **perl is not tree-sitter-ized** (no grammar package on PyPI), regex fallback; the other 23 items in the issue list are all done.

2. **markdown/ts inline injections are not done**, block-level coloring + limitation recorded in docs.

3. **ini exists both in built-in (regex) and example**: the example demonstrates the ability to override the built-in, not a new capability.

4. csharp migrated from "bundled regex extension" to "built-in ts + regex fallback", deleting the old extension file.



## VIII. Execution Log (backfilled 2026-10-04)



### W1 Core registry and dependencies (main agent, commit `8aea808`)



- Probe test: **25/25 all passed, 0 failures** — every `BUILTIN_PACKS` entry truly loaded (`importlib` + `ts.Language` + `ts.Query`) and produced non-default token kinds on sample text; the temporary probe script was deleted after verification.

- Important probe-driven calibrations (implementation details deviating from the original plan, not scope deviations):

  - Added a `BUILTIN_ENTRY` table (`languages.py`): the C entry points of multi-language packages like `tree_sitter_typescript` / `tree_sitter_xml` / `tree_sitter_php` are not `language()`, mapped per language to `language_typescript` / `language_xml` / `language_php`;

  - Several grammar packages' token shapes differ from common upstream assumptions; scm corrected empirically via `node_kind_for_id` enumeration (c/cpp `true/false/null` are named nodes while `nullptr`/`NULL` are anonymous tokens; cpp has no `*_cast` token; rust `mut`/`super` are not queryable, `mut` goes through `(mutable_specifier)`; java has no `text_block`/`var`/`const`/`goto` token; xml nodes are `STag/ETag/EmptyElemTag/Attribute` capitalized forms; ruby has no `symbol` node; the markdown package is block-level syntax (`(inline)` is a single catchall, no `heading_content`/inline nodes); php context keywords like `empty/isset/var` are not queryable; make's `function_call` has no direct `word`);

  - `DEFAULT_CAPTURE_MAP` supplemented with `heading` / `emphasis` two capture mappings.

- Dependency test installed 25 tree-sitter packages (runtime + 24 grammar packages).



### W2/W3/W4 parallel output and main-agent fallback



- **Member liveness and output**: `tests-updater` and `docs-updater` both spawned successfully with `acceptEdits`, liveness messages delivered, and **both had real on-disk output** (tests/ 6 files +396 lines; docs/manual/README/yaterc.example 9 files). But both members sent zero replies to progress queries and shutdown requests within ~10 minutes after output (not declared dead as "zero output"; per "only trust on-disk results", verify their artifacts directly).

- **Main agent review found and fixed 7 failing cases** (member assertions did not match real grammar behavior): rust/js/zig samples missing closing `}`, lua missing `end` — under incomplete structure tree-sitter produces no definition captures; css `red` is actually uncolored (no `color_value` capture hit); markdown fenced content token is the whole line of text; `TEMPLATE_RELS` missing 5 new templates; `filetype r` completion missing `rb`/`ruby`. Also cleaned up member-leftover temp files `tests/_pytest_out.txt`, `pytest_out.txt`.

- W3 (main agent): 5 `*.py.example` files landed (commit `0497d39`).



### W5 Full gate (run by main agent in person, worktree sandbox)



| Gate | Command | Result |
|---|---|---|
| pyright strict | `python -m pyright yate/ tests/ tools/` | **0 errors, 0 warnings, 0 informations**, EXIT=0 |
| pytest full | `python -m pytest tests/ -q` | **1718 passed, 7 skipped**, EXIT=0 |
| architecture test | `python -m pytest tests/test_architecture.py -q` | **22 passed**, EXIT=0 |
| coverage | `python -m pytest tests/ -q --cov=yate --cov-fail-under=75` | **91.30%** (≥75), EXIT=0 |



### Commit list (committed only, not pushed)



- `b8c3767` docs(syntax-langs): implementation plan

- `8aea808` feat(syntax): 22 grammar packages + 23 scm + 13 regex fallbacks

- `0497d39` feat(extensions): 5 example extension templates

- `08a6396` test(syntax): new language test coverage

- `ea28852` docs(syntax): bilingual doc sync

- `857a11a` chore(tests): clean up mistakenly committed temp files



### Deviation summary (against the original issue)



1. perl is not tree-sitter-ized (no grammar package on PyPI), regex fallback — plan §III.1, maintained.

2. markdown/ts inline injections are not done, block-level coloring + limitation recorded in docs — maintained.

3. ini exists both in built-in and example — maintained.

4. csharp migrated from bundled extension to built-in (delete `csharp_highlight.py`) — maintained.

5. New: multi-language package entry mapping `BUILTIN_ENTRY` (typescript/xml/xaml/php), an implementation-detail calibration that does not change the delivery scope.
