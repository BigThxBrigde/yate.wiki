# syntax-langs Branch Review (issue IKJLTB built-in syntax highlighting extension) — 2026-10-04



> Source: Gitee PR #53 comment

> [`note_51442774`](https://gitee.com/jermaine/yate/pulls/53#note_51442774_conversation_191380732)

> (conversation `191380732`). This entry is the written record of the branch review corresponding to that comment and the subsequent three rounds of fixes: the review conclusion is below, and the fix plan and gatehouse backfill are in

> [`../documents/syntax-langs-review-fixes-plan.md`](../documents/syntax-langs-review-fixes-plan.md).



- **Review target**: branch `enh/syntax-langs` (worktree `../yate-syntax-langs`, baseline `master`), 7 commits / 51 files / +2182 −223. Core consists of `yate/editor_syntax/` (23 new `.scm` + 13 regex fallback `LangSpec` + `BUILTIN_ENTRY`), the 22 syntax packages in `pyproject.toml` and `pack/_common.py`, 5 `*.py.example` templates in `yate/extensions/`, and 7 documentation files.

- **Review method**: two things in parallel — ① reconcile implementation completeness wave by wave (W1–W5) against the plan doc [`../documents/syntax-langs-plan.md`](../documents/syntax-langs-plan.md); ② perform code review under the six-dimension framework of `.trae/skills/python-code-review/SKILL.md` (correctness / security / performance / Pythonic / maintainability / error handling), with 3 read-only `code-explorer` subagents split over non-overlapping files working in parallel (regex backend + `tests/test_highlight.py` / ts backend + 23 scm + `tests/test_ts_backend.py` / examples + pack + docs), the main agent summarizing and **verifying each item** — all problem descriptions in this document carry main-agent empirical evidence, and subagent self-reported numbers are not cited directly.

- **Baseline gates** (re-run in person by the main agent in the worktree sandbox): `python -m pyright yate/ tests/ tools/` → 0 errors / 0 warnings / 0 informations; `python -m pytest tests/` → **1718 passed, 7 skipped**; `python -m pytest tests/test_architecture.py` → **22 passed**; `python -m pytest tests/ -q --cov=yate --cov-fail-under=75` → **91.29%**. All four EXIT=0, consistent with plan §八.

- **Overall conclusion**: `MINOR ISSUES` — 0 CRITICAL / 5 WARNING (plan-check phase G1–G5) / several SUGGESTION. **Implementation completeness: W1/W2/W4/W5 pass, W3 acceptance not executed** (see §一).

- **Disposition**: **fixed** (2026-10-04, user approved "full scope"). Plan, per-item disposition, and gatehouse backfill are in [`../documents/syntax-langs-review-fixes-plan.md`](../documents/syntax-langs-review-fixes-plan.md) (this document is a read-only factual record; the conclusion is not rewritten because of the fixes). The "acceptance not executed" of W3 in §一 has been retroactively covered by `tests/test_extension_examples.py`: 4 declarative templates were registered through a real `ExtensionAPI` and asserted to tokenize non-empty; fsharp goes through `skipif` + static capture-name check due to the missing `tree-sitter-fsharp`.



---



## 一、 Plan Implementation Reconciliation (W1–W5 item-by-item)



| Wave | Conclusion | Reconciliation evidence |
|---|---|---|
| W1 core registry + scm + deps | ✅ pass | `BUILTIN_PACKS` 25 entries (`yate/editor_syntax/ts_backend/languages.py:80-106`) + new `BUILTIN_ENTRY` (`:111-116`); 23 new `queries/*.scm` all on disk and bidirectionally closed with the 25 mappings; `ts` / `dev` extras each +22 packages (`pyproject.toml:31-52`, `:66-87`); `pack/_common.py:36-62` +22 module names; 13 regex fallback `LangSpec` complete (`regex_backend.py:384-662`); `yate/extensions/csharp_highlight.py` deleted with no residual references anywhere in the repo (only the "assert it does not exist" in tests) |
| W2 tests | ✅ pass | `tests/test_ts_backend.py` +228 lines, `tests/test_highlight.py` +157 lines; `test_builtin_packs_ship_a_query_file` (`tests/test_ts_backend.py:611-614`) hardens "every pack must have an scm" as an invariant |
| W3 example extensions | ⚠️ **acceptance not executed** | The 5 templates are indeed on disk (`batch` / `ini` / `fsharp` / `git` / `diff`), but the acceptance "register successfully after removing `.example` and tokenize a sample non-empty" mandated by plan §四 W3 is **objectively unexecutable** — the main agent verified `importlib.util.find_spec("tree_sitter_fsharp") is None` (`tree-sitter-fsharp` is in neither the `ts` extras nor `_TS_PACKAGES`, and the sandbox did not install it); the §八 execution record only says "5 `*.py.example` on disk" with no acceptance conclusion. The node names in `fsharp_syntax.py.example:29-47` (`function_or_value_definition` / `typar` / `triple_quoted_string`) and the 60-plus anonymous keyword tokens were all unverified — yet §八 W1 precisely recorded that the many node names of the 22 built-in scm had to be corrected per empirical testing |
| W4 docs | ⚠️ **4 inaccuracies** | Bilingual paired updates are in place (`extensions.*.md` §4.7/4.8, manual FAQ, `yaterc.*.md`, `README.*`); suffix-per-language and the actual registration keys in `regex_backend.py` are **item-by-item consistent, not a single mismatch**; but 4 statements are inconsistent with the implementation, see §二 G3 |
| W5 gates | ✅ pass | Main agent re-ran all four gates green; numbers consistent with §八 (see gatehouse block at top) |



## 二、 Gap Analysis (G1–G8, all verified by main-agent re-test)



**G1 [WARNING] `yate/editor_syntax/ts_backend/queries/markdown.scm:17` `@builtin` is not registered in `DEFAULT_CAPTURE_MAP`, silently ineffective**

Problem: the capture name `builtin` used by `(fenced_code_block (info_string) @builtin)` is not in the mapping table at `languages.py:123-149` (verified `'builtin' in DEFAULT_CAPTURE_MAP == False`; the table only has `function.builtin` / `variable.builtin`). `ts_backend/backend.py::_highlight` does `continue` and discards captures where `kind is None` → the language label of fenced code blocks (`` ```py ``) is never colored, and this violates plan W1's explicit rule "capture names only use the existing set in `DEFAULT_CAPTURE_MAP`". Existing tests cannot catch it: the markdown case in `tests/test_ts_backend.py:295-298` does not touch `info_string`, and `test_capture_map_targets_are_valid_token_kinds` (`:606-608`) only validates that the **values** of the mapping ⊆ `SYNTAX_KINDS`, not that the **keys** in the scm exist.

Fix: add `"builtin": "builtin"` to `DEFAULT_CAPTURE_MAP` (`SYNTAX_KINDS` does have `builtin`, `tokens.py:37`), or change the capture name to the already-registered `function.builtin` (also more semantically accurate).



**G2 [SUGGESTION] `heading` / `emphasis` added to `DEFAULT_CAPTURE_MAP` are dead entries**

Problem: `git grep "@heading|@emphasis" queries/` returns zero hits; the heading markers in `markdown.scm:8-13` use `@keyword`, inconsistent with the regex backend `regex_backend.py:975` which emits the `heading` kind. The **values** of both keys are legal (`tokens.py:41`/`43`), so existing tests still pass.

Fix: have `markdown.scm` use `@heading` for headings and sync the assertion in `tests/test_ts_backend.py:297`; or confirm the ts side does not need them and remove them from the mapping table, to avoid a contract that "looks supported but is actually invalid".



**G3 [WARNING] Docs promise things the engine cannot do (4 instances)**

- `yate/docs/extensions.en.md:363` / `.zh.md:333` claim the batch template supports `%VAR%` variables. Verified `_SIGIL_RE = \$\{?[A-Za-z_][A-Za-z0-9_]*\}?` (`regex_backend.py:712`) only recognizes the `$VAR` form, and `batch_syntax.py.example:33-38` has no field that can do it either; the plan §七 deviation list does not register this as dropped.

- `yate/resources/manual.en.md:721` / `.zh.md:670` still say "two extension examples", but verified `yate/extensions/*.py.example` is now **7** (`batch` / `diff` / `example_ext` / `fsharp` / `git` / `ini` / `yatesh`).

- `README.md:32` "upgrades 25 built-in languages (**everything above** plus Python/Shell)": the parenthetical enumeration includes **Perl**, but Perl has no syntax package (`BUILTIN_PACKS` has no perl entry, plan §三.1 already registered this deviation), self-contradictory with the wording in `manual.en.md:1311-1314` / `.zh.md:1185-1186` "except JSONC, INI and Perl"; "everything above plus Python/Shell" is itself self-contradictory (Python is in "above").

- `yate/extensions/git_syntax.py.example:11-12` says "`.gitignore` files have no leading basename -- their suffix is `.gitignore` itself, which becomes the filetype key `gitignore`". Verified `Path('.gitignore').suffix == ''` (leading-dot filenames have no suffix), `Document.filetype` falls back to `plaintext`, `lang_for` returns `None` → the promised "copy and `.gitignore` auto-highlights" does not hold (requires manually `:set filetype=gitignore`), and plan §七 does not register this deviation.



**G4 [WARNING] Missing two static guards — the root cause of zero defense against G1/G3-type problems**

- No test for "scm capture names must be registered in `DEFAULT_CAPTURE_MAP`": the 23 cases in `tests/test_ts_backend.py:329-332` only run when the corresponding grammar pack is installed; under a pure-regex install config they all skip, and at that point `test_builtin_packs_ship_a_query_file` (which only checks file existence) also cannot find unregistered capture names. Suggest adding a static test that does not depend on any grammar: AST/regex scan `queries/*.scm` and assert every `@name` in a non-comment line is in `DEFAULT_CAPTURE_MAP`.

- `BUILTIN_PACKS` (`languages.py:80-106`), the two `ts` + `dev` extras in `pyproject.toml`, and `_TS_PACKAGES` in `pack/_common.py` are three line-by-line duplicated lists, held together only by the prose sentence "keep in sync" at `pyproject.toml:28`. This manual check confirmed all three are fully consistent (24 syntax packages = 25 languages minus deduplicated `tree_sitter_xml`; module names match the sandbox `site-packages` one by one), but suggest adding a consistency test modeled on `test_builtin_packs_ship_a_query_file` to harden it.



**G5 [WARNING] `scss` / `less` get routed to CSS's tree-sitter grammar**

Problem: `regex_backend.py:452-458` points the three keys `css` / `scss` / `less` to the same spec (`spec.name == "css"`), while ts `resolve()` uses `spec.name` to look up `BUILTIN_PACKS` (`languages.py:92` has no scss/less entry) → users with `[ts]` installed opening `.scss` will parse `$var` / `@mixin` / `//` comments with the CSS grammar, producing ERROR nodes and misaligned coloring.

Fix: either set a "regex-only" list (`scss` / `less`) at the shared layer, or register a separate spec for each so their `name` is `scss` / `less` respectively.



**G6 [SUGGESTION] `xml` / `xaml` regex LangSpec has no word lists at all**

Problem: the two specs at `regex_backend.py:517-524` only have `block_comment`; in `<root attr="1">x</root>` only comments and attribute values get two token classes, and none of the common XAML elements (`Grid` / `TextBlock` / …) are recognized, falling short of the intent in plan §一.2 "still colored when no `[ts]` dependency".



**G7 [SUGGESTION] `test_sql_keywords_are_case_insensitive` is a misnomer**

Problem: the three assertions in `tests/test_highlight.py:358-365` are all lowercase `select` / `from` / `where`; while the case expansion under test (`{w.upper() for w in _SQL_KEYWORDS}` at `regex_backend.py:629-632`) is precisely the only clever part of this batch. Delete that derivation and the cases still pass green.



**G8 [SUGGESTION] Plan doc evidence line numbers are stale**

Problem: `../documents/syntax-langs-plan.md:45` uses `tests/test_ts_backend.py:383-386` to label `test_builtin_packs_ship_a_query_file`, but the test is actually at `:611-614` (383-386 is now a blocked-version case). The plan is the only source of truth for this effort; evidence pointers should be synced and corrected as positions change.



## 三、 Six-Dimension Review Findings



### 3.1 Correctness / Maintainability (regex backend, `regex_backend.py`)



**H1 [WARNING] `regex_backend.py:537-540` — perl's `sub` not wired to `func_def_words`**

Problem: in `sub foo {`, `sub` is a keyword, but after `foo` comes a space + `{`, which does not satisfy `_classify_ident`'s `after.startswith("(")` check → perl function names are not colored. In the same batch lua (`:501`), php (`:566`), ruby (`:593`), zig (`:658`), csharp (`:390`) all explicitly wire it; perl alone was omitted.

Fix: `_spec("perl", ..., func_def_words=frozenset({"sub"}))`.



**H2 [WARNING] `regex_backend.py:712-713` — `@` is treated as decorator in all specs; perl / ruby / powershell sigils distorted**

Problem: `_DECORATOR_RE = @[A-Za-z_][\w.]*` unconditionally enters the master alternation, and `_SIGIL_RE` only covers `$`, so perl `@array`, ruby `@ivar`, powershell `@splat` are all dyed as decorator. This is an inherent tradeoff of the word-list backend, but none of the new specs can turn it off.

Fix: add a switch to `LangSpec` (e.g. `at_sigil: bool`); with perl enabled, `@name` emits `property`; or at least register this limitation in a comment beside the spec.



**H3 [WARNING] `regex_backend.py:512-515` — make's `sigils=True` is basically ineffective; `-include` is a permanently-unmatchable dead entry**

Problem: `_SIGIL_RE` only recognizes `$name` / `${name}`, while Makefiles actually use `$(VAR)` / `$@` / `$<` (the `(` does not satisfy `[A-Za-z_]`) → all variables gray, exactly the scenario `sigils=True` was meant to solve; `-include` starts with `-`, but `_IDENT_RE = [A-Za-z_]\w*` does not include `-`, so it can never match.

Fix: remove `-include`; to cover `$(VAR)`, add a `paren_vars` switch to `LangSpec` and append `\$\([^)\n]*\)` to `_code_line_pattern`.



**H4 [WARNING] `ts_backend/languages.py:209-213` — load failure swallows all exception details**

Problem: the broad `except` only emits a generic warning without the exception object. Yet "scm node name does not match the actual grammar node-name → Query construction fails and degrades to regex" is the #1 risk in plan §六, and the only clue for debugging that risk is the swallowed `QueryError` text.

Fix: keep the warning and additionally add `log.debug("tree-sitter load error for %s: %s", name, exc)` (lazy `%` placeholder, consistent with §4.6).



**H5 [WARNING] Same node captured by two patterns at the same span — winner depends on `captures` dict iteration order**

Problem: `backend.py` declares "shortest span wins", but when the same node is captured by both a wide and a narrow pattern the sort keys are identical, `sorted` is stable → the result depends on the key insertion order of `dict(cursor.captures(node))` (py-tree-sitter has no cross-version contract). This diff has 8 spots where the `@property` fallback overlaps with narrow captures (`c.scm:50-51`, `cpp.scm:42/44-45`, `go.scm:40-41`, `rust.scm:46-47`, `javascript.scm:40-41`, `typescript.scm:50-51`, `json.scm:6`). `tests/test_ts_backend.py:228` asserts `("property", '"k"')` relying precisely on the undocumented detail "property enters the queue first".

Fix: remove the faces in the fallback that overlap with narrow captures (use `@property` only for member access that is not a call), and write the actual tie-break rule into `backend.py`'s docstring.



**H6 [SUGGESTION] `xml.scm` and `xaml.scm` are byte-for-byte duplicates with no sync convention**

Problem: `_load_builtin` takes the file by `QUERIES_DIR / f"{name}.scm"` (`languages.py:199`); the two queries must have identical content; currently no mechanism guarantees sync, and `xaml.scm:1-3` lost the "unmapped captures inherit default foreground" note line that the other 22 scm all have.

Fix: add a header comment to `xaml.scm`: `NOTE: body is intentionally identical to xml.scm -- keep the two in sync.`



**H7 [SUGGESTION] Other scm gaps**

- `sql.scm` has no `@number` (verified `grep @number sql.scm` returns zero hits): tree-sitter-sql has no `number_literal` node, `literal` covers both strings and numbers → numeric literals get dyed the string color; `tests/test_ts_backend.py:246-252` does not cover numbers so it was not exposed.

- `php.scm` only captures `(string)`; double-quoted strings with interpolation are modeled as a separate `encapsed_string` node → no coloring at all (plan §八's probe calibration list did not record this — an omission, not a tradeoff).

- `html.scm:17` is a true subset of `html.scm:14`, producing an exactly identical duplicate range (the `claimed` mask absorbs it, no functional impact).

- `yaml.scm:21` only handles unquoted plain scalars as keys; `"key": v` falls to `@string`, visually inconsistent with unquoted keys.



**H8 [SUGGESTION] Doc vs implementation deviations in example templates**

- `fsharp_syntax.py.example:10-11` says it "falls back to plain text" when deps are missing: actually `load_language_from_grammar` `raise RuntimeError` when `tree_sitter` is missing (`languages.py:274-279`) and `raise ValueError` when the grammar package is missing (`:285-288`), bubbling up to the extension loader which records it as `record.error` → **extension loading fails, nothing gets registered**, rather than a plain-text fallback; the "stops matching" at `:20-22` is the same — an illegal node name makes `ts.Query` raise directly at registration (`languages.py:244`).

- `_CAPTURE_MAP = {"identifier": "function"}` at `fsharp_syntax.py.example:49-51` is dead config: the query has no `@identifier` capture, and `DEFAULT_CAPTURE_MAP` does not contain `identifier` either; once someone adds `@identifier`, **all** identifiers would turn function-colored. Suggest deleting it or turning it into a comment that "demonstrates how to add a new mapping".

- `batch_syntax.py.example:10-11` claims the engine processes "labels": `_tokenize_code_line` has no label / goto handling at all.

- `diff_syntax.py.example:18-22` keyword list has dead item `"GIT"` (git output is lowercase) and case-duplicated `"Binary"` / `"binary"` (case-sensitive match, actually only the former hits).

- The "grammar load failure still keeps a minimal regex fallback" in `extensions.*.md` §4.7 and `services/extensions.py:206-209` is a false promise: `register_language(LangSpec(name=key), *extensions)` sits **after** `load_language` succeeds (`languages.py:244-255`), and the three real failure types (missing `tree_sitter` / missing package / illegal query) all happen before it, at which point the extension key is simply not registered.

- The 5 new templates are completely outside any quality gate: `pyproject.toml`'s `include` does not contain `.py.example`, so pyright does not check them; `tests/test_extensions.py` has no example-related case at all. Contrast with theme templates which have exec tests (`tests/test_theme_palettes.py:255-261`).



### 3.2 Consistency and Observability (cross-cutting)



**H9 [SUGGESTION] `:set filetype=` (no arg) candidate hints get truncated**

Problem: the candidate set grew from 41 keys + 14 names to 62 keys + 28 names (~77 items after dedup); both `commands.py:274` and `editor.py:823` do a full `', '.join(...)`, and `prompt_bar.write` truncates by width → the latter half is completely invisible. `diagnostics.py:329-332` already has the ready-made pattern "show first 12 + `(N total)`".

Fix: extract a shared truncation helper reused by both spots.



**H10 [SUGGESTION] Word-list dead items and deviations from existing conventions**

- `_PERL_KEYWORDS` has duplicate literals: `local` and `sub` each appear at `:528` and `:534` (frozenset silently dedupes, no functional impact but it hides "appended twice").

- perl / ruby put a batch of builtin functions (`print` / `open` / `keys` / `require` / `puts` / `raise` …) into `keywords`, making their kind `keyword` rather than `builtin`, inconsistent with the existing classification convention of `_PY_BUILTINS` / `_GO_BUILTINS` (ruby's `each` is not even a keyword).

- Entries that can never be reached (keywords judged before types): `_LUA_TYPES`'s `function` (`:492`), `_PS_TYPES`'s `switch` (`:470`), `_PHP_TYPES`'s `static` / `callable` (`:558-559`).

- `_SQL_KEYWORDS | {w.upper() …}` (`:629-632`) is the only anonymous set comprehension after all named constants in this file; readers cannot tell the final vocabulary size; suggest promoting it to a named constant like `_SQL_KEYWORDS_ALL`.

- CSS hyphenated properties are split in two: `_IDENT_RE` does not include `-`, so in `font-size: 12px` `font` hits builtins, `-` becomes operator, and `size` is left unaccounted for (`background-color` having both segments in the word list is pure coincidence); `scss` / `less` are similarly affected.

- `make` only registers `mak` / `mk`, and `ruby` only registers `rb`, but `register_language` does `setdefault` to also write `spec.name` into `_NAME_TO_KEY` (`:245`), so `:set filetype=make` / `=ruby` and the completion candidates **still work** (verified `resolve_filetype` falls back by name); what is truly missing is the `.makefile` suffix (`workspace.py:38` already lists `.makefile` as editable text).

- php lacks the `#` line comment, powershell lacks the `<# #>` block comment (`LangSpec` has only a single `line_comment` field, no way to express it).

- Suffix coverage beyond `:set filetype=` is incomplete (low priority): php `.phtml` / `.inc`, perl `.t`, ruby `.rake` / `.gemspec`, powershell `.psrc`.



## 四、 Gatehouse Re-run Measurements (run in person by main agent, worktree sandbox)



| Gate | Command | Result |
|---|---|---|
| pyright strict | `.venv\Scripts\python.exe -m pyright yate/ tests/ tools/` | **0 errors, 0 warnings, 0 informations**, EXIT=0 |
| pytest full | `.venv\Scripts\python.exe -m pytest tests/` | **1718 passed, 7 skipped in 238.15s**, EXIT=0 |
| architecture tests | `.venv\Scripts\python.exe -m pytest tests/test_architecture.py` | **22 passed**, EXIT=0 |
| coverage | `.venv\Scripts\python.exe -m pytest tests/ -q --cov=yate --cov-fail-under=75` | **91.29%** (≥75), EXIT=0 |



> Pitfall log: the `addopts = "-q"` at `pyproject.toml:111` already includes `-q`; stacking another `-q` on the command becomes `-qq`, and the pytest summary line gets swallowed (only progress dots visible) — when verifying gatehouse numbers, use the default addopts or read the summary with `-o addopts=`.



## 五、 Strengths



1. **Delivery scope highly aligned with plan**: the "fill in 4 tables" of W1 (`BUILTIN_PACKS` + `queries/*.scm` + extras + `_TS_PACKAGES`) is complete with nothing missing; the 25 mappings and 25 scm are bidirectionally closed and hardened by tests; after `csharp_highlight.py` is deleted there are zero residual references in the whole repo (not even `pack/_common.py`'s extensions `Tree` needs changing).

2. **`BUILTIN_ENTRY` mapping empirically correct**: the C entry of multi-language packages is not `language()` (typescript → `language_typescript`, xml/xaml → `language_xml`, php → `language_php`) — this is the only place the pure table-filling pattern needs an opening, and it is handled cleanly and bidirectionally traceable in both plan §八 and code comments.

3. **Honest probe-driven calibration**: plan §八 records item-by-item the 22 empirically-observed differences of scm such as "c/cpp's `nullptr` is an anonymous token", "rust's `mut` goes through `(mutable_specifier)`", "markdown is block-level syntax", avoiding misjudgment cost on future grammar upgrades.

4. **Complete degradation chain that does not pay twice**: `_FAILED` remembers failures (avoids retry on every keystroke), `_DEGRADED_WARNED` warns only once per language and re-arms on success, `_BLOCKED_TS` fully disables on the 0.26 corrupt version; the regex fallback, backed by 13 new `LangSpec`, genuinely holds up.

5. **Word-list quality higher than the existing baseline**: `_CS_KEYWORDS` captures all C# contextual keywords (LINQ, async/await, primary ctor's `record`/`init`/`required`), `_ZIG_KEYWORDS` misses nothing including `errdefer`/`orelse`/`linksection`/`anyframe`; the 21 new registration keys are fully consistent with `Document.filetype` derivation (no undeducible keys like `CS` / `cs.py`), and **no existing registration is overridden**.

6. **Third-party packaging strictly 1:1**: the module names of extras / `_TS_PACKAGES` match the sandbox `site-packages` one by one on measurement; version lower bounds uniformly take the `major.minor` of the measured version; the `<0.26` upper bound and its rationale comment are preserved.

7. **Zero style deviations**: new code uses 4-space indent, line width ≤100, `from __future__ import annotations` in place, no `Any` / `type: ignore` / bare `except`; all 22 new word lists carry type annotations, and the section comments match the existing style.
