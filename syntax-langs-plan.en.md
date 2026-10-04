# syntax-langs-plan (issue IKJLTB: extending built-in syntax highlighting)


Source issue: <https://gitee.com/jermaine/yate/issues/IKJLTB>

worktree: `../yate-syntax-langs`, branch `enh/syntax-langs` (sandbox rebuilt and self-verified:

`.venv\Scripts\python.exe -c "import yate; print(yate.__file__)"` points to the worktree).



## I. Goals and Non-Goals



### Goals



1. **Built-in tree-sitter highlighting**: Use tree-sitter grammar packs + bundled `queries/*.scm` to build in the languages listed in the issue: csharp, rust, javascript, typescript, c, cpp, html, css, toml, go, powershell, java, json, lua, make, xml, xaml, php, ruby, markdown, sql, yaml, zig (perl see the "Deviations" section).

2. **regex fallback registration**: Add `LangSpec` entries for languages currently missing from the regex registry (csharp, html, css, powershell, lua, make, xml, xaml, perl, php, ruby, sql, zig), so that highlighting still works without the `[ts]` dependency, and establish a "suffix → language name" mapping (relied upon by the ts backend's `resolve()`, `languages.py:286-317`).

3. **example expansion**: Provide 5 `.py.example` templates under `yate/extensions/`, demonstrating syntax highlighting via the extension system for dos batch, ini, fsharp, git (gitignore/gitconfig), and diff.

4. **Packaging and docs**: PyInstaller collection manifest, bilingual manual FAQ, and synchronized extension documentation updates.



### Non-Goals



- Do not implement tree-sitter **injections** (cross-grammar highlighting of markdown inline elements, html-embedded js/css is not done; registered as a known limitation);

- Do not touch the suffix inference logic of `Document.filetype` (automatic recognition of extension-less files such as `Makefile` is not done; `:set filetype=` can still be used);

- Do not lift the py-tree-sitter `<0.26` upper bound (Windows heap-corruption protection retained, `pyproject.toml:36-41`).



## II. Research Findings (Key Facts)



| Fact | Evidence |
|---|---|
| ts built-in has only python/bash two entries | `yate/editor_syntax/ts_backend/languages.py:80-83` |
| Adding a language = 4 places of "table-filling": `BUILTIN_PACKS` + `queries/<name>.scm` + extras + `_TS_PACKAGES` | `languages.py:160-182`, `pack/_common.py:36-40`, `pyproject.toml:35-44` |
| `resolve()` requires the language name to come from the regex registry `LangSpec.name` | `languages.py:293-297` |
| `api.highlight.register` `prefer_regex` pins the regex backend | `yate/services/extensions.py:163-164` |
| **csharp is currently pinned via the bundled extension `csharp_highlight.py` using regex** | `yate/extensions/csharp_highlight.py:80-96` |
| 22/23 languages have PyPI grammar packs; `tree-sitter-perl` does not exist | pip index tested (2026-10-04) |
| xaml can reuse the `tree_sitter_xml` module (`_load_builtin` only calls `module.language()`) | `languages.py:169-170` |
| `LangSpec.mode` supports code/json/markdown/config | `regex_backend.py:43` |
| `test_builtin_packs_ship_a_query_file` automatically verifies each new scm exists | `tests/test_ts_backend.py` (2026-10-04 review G8 calibration: original label `:383-386` is stale, the case is in the "cross-module invariants" section, locate by case name when referencing) |
| Subagents must not modify `yate/` product source → the 23 scm files are written by the main agent personally | `subagent-workflow.md` §一.3 |



### PyPI grammar pack versions tested (pip index versions, 2026-10-04)



c 0.24.2, cpp 0.23.4, c-sharp 0.23.5, rust 0.24.2, javascript 0.25.0, typescript 0.23.2, html 0.23.2, css 0.25.0, toml 0.7.0, go 0.25.0, powershell 0.26.4, java 0.23.5, json 0.24.8, lua 0.5.0, make 1.1.1, xml 0.7.0, php 0.24.1, ruby 0.23.1, markdown 0.5.1, sql 0.3.11, yaml 0.7.2, zig 1.1.2, fsharp 0.3.12 (example-only, not in extras).

**perl: no PyPI grammar pack** (tree-sitter-perl 404).



## III. Alternative Options and Rejection Rationale



1. **tree-sitter-izing perl**

   - ❌ Self-compile a shared lib distributed with the package: high cross-platform build cost, violates the lightweight "built-in = table-filling" model;

   - ❌ Introduce a third-party wheel source: untrusted source, not included in the built-in table;

   - ✅ **perl goes through the regex backend** (new LangSpec, pl/pm suffix), deviating from the issue list and registered truthfully; once upstream releases a package later, it can be added via the existing 4-place table-filling.

2. **Conflict between csharp and the existing bundled extension**

   - ❌ Keep `csharp_highlight.py`: its `api.highlight.register` would `prefer_regex` pin `cs`, so ts never takes effect, directly conflicting with the issue goal;

   - ✅ **Delete `csharp_highlight.py`**, change csharp to built-in (regex LangSpec + ts pack + scm), and migrate its tests accordingly.

3. **markdown inline coloring**

   - ❌ Replace regex with the ts markdown and then do nothing (inline all gray, worse than current state);

   - ✅ markdown.scm does only block-level (headings/fenced code blocks/quotes/links/code spans), inline emphasis is not done and the limitation is registered in the docs; the regex backend still retains the markdown lexicon as a fallback when the dependency is missing.

4. **tree-sitter or regex for example extensions**

   - ini/diff/git have no PyPI grammar pack; whether fsharp/batch have one is secondary;

   - ✅ fsharp example uses `api.syntax.register_tree_sitter` (demonstrates the ts channel, `tree-sitter-fsharp` installed by the user); batch/ini/git/diff examples use `api.highlight.register` (LangSpec declarative channel), covering both extension APIs.

5. **Separate `.tsx` mapping to a tsx grammar**

   - ❌ `tree_sitter_typescript.language_tsx()` would require modifying `_load_builtin` to add a special case, low benefit;

   - ✅ `.tsx` temporarily uses the typescript grammar (jsx nodes uncolored), limitation registered.



## IV. Step-by-Step Implementation Plan



### W1 Core registry and dependencies (main agent)



- Input: the §II fact list of this plan.

- Files to modify:

  - `yate/editor_syntax/regex_backend.py`: add 13 `register_language(...)` calls (csharp/html/css/powershell/lua/make/xml/xaml/perl/php/ruby/sql/zig, with suffix mapping: `cs/csx`, `html/htm`, `css/scss/less`, `ps1/psm1/psd1`, `lua`, `mak/mk`, `xml`, `xaml`, `pl/pm`, `php`, `rb`, `sql`, `zig`);

  - `yate/editor_syntax/ts_backend/languages.py`: expand `BUILTIN_PACKS` to python/shell + 22 new mappings (csharp→tree_sitter_c_sharp, xaml→tree_sitter_xml, the rest correspond by the same name);

  - Create 23 `yate/editor_syntax/ts_backend/queries/*.scm` files (csharp/rust/javascript/typescript/c/cpp/html/css/toml/go/powershell/java/json/lua/make/xml/xaml/php/ruby/markdown/sql/yaml/zig; capture names use only the set already in `DEFAULT_CAPTURE_MAP`, `languages.py:90-114`);

  - `pyproject.toml`: add 22 grammar packs to the `ts` and `dev` extras respectively;

  - `pack/_common.py`: add 22 module names to `_TS_PACKAGES`;

  - Delete `yate/extensions/csharp_highlight.py`.

- Output: after dependencies are installed, the per-pack probe script passes (each BUILTIN_PACKS entry genuinely loads + produces tokens on sample text).

- Acceptance commands:

  - `.venv\Scripts\python.exe -m pip install -e ".[dev]"`

  - Probe script (temporary, delete after verification): iterate `BUILTIN_PACKS` asserting `resolve()` is not None and tokenize on sample is non-empty.



### W2 Tests (can be taken by subagents, files exclusively in `tests/`)



- `tests/test_ts_backend.py`: new-language skipif + 1 representative highlight assertion per language (at least one each of keyword/comment/string), migrate/delete csharp_highlight-related cases;

- `tests/test_highlight.py`: fallback assertions for the new regex LangSpec;

- `tests/test_extensions.py`: migrate if there are csharp extension-loading cases;

- Acceptance command: `.venv\Scripts\python.exe -m pytest tests/ -q`



### W3 example extensions (can be taken by subagents, files exclusively new `*.example` in `yate/extensions/`)



- Create 5 templates (modeled on `yatesh_syntax.py.example` / the current csharp_highlight structure, not auto-loaded):

  - `batch_syntax.py.example`: `.bat/.cmd`, LangSpec (rem comment, echo etc. keywords, `%VAR%`);

  - `ini_syntax.py.example`: `.ini/.cfg`, LangSpec `config` mode (demonstrates overriding the built-in regex registration);

  - `fsharp_syntax.py.example`: `api.syntax.register_tree_sitter` + `tree-sitter-fsharp`;

  - `git_syntax.py.example`: `.gitignore/.gitconfig`, LangSpec `config`;

  - `diff_syntax.py.example`: `.diff/.patch`, LangSpec (the colorable portions of `+++`/`---`/`@@` lines).

- Acceptance: temporary script strips `.example` from the example, then registration succeeds and tokenize on sample is non-empty (delete the temporary file after verification).



### W4 Docs (can be taken by subagents, files exclusively in docs/manual)



- `yate/docs/extensions.en.md` / `.zh.md`: sync the language list in §4.7/4.8;

- `yate/resources/manual.en.md` / `manual.zh.md`: FAQ "which languages are supported" list (around manual.zh.md:1171-1192);

- `yate/docs/themes.*.md` not modified (SYNTAX_KINDS unchanged).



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



- W2/W3/W4 files do not overlap, can be run in parallel 2~3 at a time (`acceptEdits` explicitly specified);

- `yate/` product source (W1's registry and 23 scm) is written by the main agent personally per the rules;

- Member judged dead / zero output → switch to main agent doing it directly, do not block the main line.



## VI. Risk List and Rollback



| Risk | Mitigation |
|---|---|
| Individual grammar packs ABI-incompatible with py-tree-sitter 0.25 (newer packs like powershell 0.26.4) | W1 probe tests each pack; incompatible ones removed from BUILTIN_PACKS/extras and keep regex fallback (rollback = delete one mapping line + scm) |
| scm node names do not match actual grammar node-name → Query construction fails and degrades to regex | Probe script asserts per-language that query loads successfully + tokens non-empty; fix scm on failure |
| Adding 22 packs increases `[ts]` install size/duration | Each pack is a small precompiled wheel (total roughly 20MB order of magnitude), acceptable; if exceeds expectation, backfill data and revisit |
| markdown block-level coloring looks poor | Register limitation in docs; if unsatisfied, the mapping can be fully removed (single-point rollback) |
| Deleting csharp_highlight affects frozen-version extension collection | The extensions Tree in `pack/_common.py` automatically follows directory contents, no spec change needed |
| Rollback path | Full rollback = `git revert` this task's commits; language-level rollback = delete the corresponding `BUILTIN_PACKS` entry (keep regex LangSpec to return to pure-regex current state) |



## VII. Registered Deviations (calibration against the issue original)



1. **perl is not tree-sitter-ized** (no PyPI grammar pack), regex as fallback; the other 23 items in the issue list are all done.

2. **markdown/ts inline injections not done**, block-level coloring + registered limitation in docs.

3. **ini exists both in built-in (regex) and example**: the example demonstrates the ability to override built-in via extension, rather than adding new capability.

4. csharp migrated from "bundled regex extension" to "built-in ts + regex fallback", delete the old extension file.



## VIII. Execution Log (2026-10-04 backfill)



### W1 Core registry and dependencies (main agent, commit `8aea808`)



- Probe test: **25/25 all passed, 0 failures** — each `BUILTIN_PACKS` entry genuinely loads (`importlib` + `ts.Language` + `ts.Query`) and produces non-default token kinds on sample text; the temporary probe script was deleted after verification.

- Important calibrations driven by the probe (implementation details deviating from the original plan, not scope deviations):

  - Added a `BUILTIN_ENTRY` table (`languages.py`): the C entry points of multi-language packs like `tree_sitter_typescript` / `tree_sitter_xml` / `tree_sitter_php` are not `language()`, mapped per language to `language_typescript` / `language_xml` / `language_php`;

  - Several grammar packs' token shapes differ from common upstream assumptions; scm corrected per empirical `node_kind_for_id` enumeration (c/cpp's `true/false/null` are named nodes while `nullptr`/`NULL` are anonymous tokens; cpp has no `*_cast` token; rust's `mut`/`super` are not queryable, `mut` goes through `(mutable_specifier)`; java has no `text_block`/`var`/`const`/`goto` tokens; xml nodes are uppercase-initial forms `STag/ETag/EmptyElemTag/Attribute`; ruby has no `symbol` node; the markdown pack is block-level grammar (`(inline)` is a single catchall, no `heading_content`/inline nodes); php's contextual keywords like `empty/isset/var` are not queryable; make's `function_call` has no direct `word`);

  - `DEFAULT_CAPTURE_MAP` supplemented with `heading` / `emphasis` two capture mappings.

- Dependencies installed 25 tree-sitter packs in practice (runtime + 24 grammar packs).



### W2/W3/W4 parallel output and main agent fallback



- **Member survival and output**: `tests-updater` and `docs-updater` were both spawned successfully with `acceptEdits`, liveness messages were delivered, and **both produced real on-disk output** (tests/ 6 files +396 lines; docs/manual/README/yaterc.example 9 files). But both members went silent for ~10 minutes after output on progress queries and shutdown requests (not judged dead as "zero output"; per "only trust on-disk results" verify their artifacts directly).

- **Main agent review found and fixed 7 failing cases** (member assertions did not match real grammar behavior): rust/js/zig samples missing closing `}`, lua missing `end` — under incomplete structure tree-sitter produces no definition captures; css's `red` is actually not colored (no `color_value` capture hit); markdown fenced content token is the whole-line text; `TEMPLATE_RELS` missing 5 new templates; `filetype r` completion missing `rb`/`ruby`. Also cleaned up members' leftover temp files `tests/_pytest_out.txt`, `pytest_out.txt`.

- W3 (main agent): 5 `*.py.example` landed (commit `0497d39`).



### W5 Full gate (run by main agent personally, worktree sandbox)



| Gate | Command | Result |
|---|---|---|
| pyright strict | `python -m pyright yate/ tests/ tools/` | **0 errors, 0 warnings, 0 informations**, EXIT=0 |
| pytest full | `python -m pytest tests/ -q` | **1718 passed, 7 skipped**, EXIT=0 |
| architecture tests | `python -m pytest tests/test_architecture.py -q` | **22 passed**, EXIT=0 |
| coverage | `python -m pytest tests/ -q --cov=yate --cov-fail-under=75` | **91.30%** (≥75), EXIT=0 |



### Commit list (committed only, not pushed)



- `b8c3767` docs(syntax-langs): implementation plan

- `8aea808` feat(syntax): 22 grammar packs + 23 scm + 13 regex fallbacks

- `0497d39` feat(extensions): 5 example extension templates

- `08a6396` test(syntax): new language test coverage

- `ea28852` docs(syntax): bilingual docs sync

- `857a11a` chore(tests): clean up mistakenly committed temp files



### Deviation summary (against issue original)



1. perl not tree-sitter-ized (no PyPI grammar pack), regex as fallback — plan §III.1, maintained.

2. markdown/ts inline injections not done, block-level coloring + registered limitation in docs — maintained.

3. ini exists both in built-in and example — maintained.

4. csharp migrated from bundled extension to built-in (deleted `csharp_highlight.py`) — maintained.

5. New: multi-language pack entry mapping `BUILTIN_ENTRY` (typescript/xml/xaml/php), an implementation-detail calibration that does not change the delivery scope.
