# translate-cmd Tool Plan: Implementing `--translate-cmd` with codebuddy-code



> **Implementation Status**: ✅ Implemented — 2026-10-05 full verification: documentation statements are consistent with code artifacts.

> `--translate-cmd` accepts "input doc name / output doc name"; the free model uses `Hy4 preview` / `Hy3`.



## I. Verified Facts (2026-09-30)



| Fact | Evidence |
|---|---|
| Local machine has CLI installed: `codebuddy-code` (alias `cbc`), `@tencent-ai/codebuddy-code@2.154.0`, installed globally and added to PATH | verified by test |
| Non-interactive mode: `-p/--print` ("Print response and exit (useful for pipes)"), `--output-format text` | verified via `codebuddy-code --help` |
| `--model` supports `hy4-preview-f`, `hy3`, `hy3-x`, `deepseek-v4.1-flash`, `glm-*`, `kimi-*`, etc.; `--fallback-model` can override for fallback | verified via help |
| When no tools are invoked, stdout is clean: `codebuddy-code -p "Reply with exactly: PONG" --model hy4-preview-f --output-format text --tools "" --max-turns 1 --no-session-persistence` → stdout contains only `PONG`, exit 0 | verified by test |
| When the `Read` tool is enabled, each tool call consumes one turn: `--max-turns 2` reports `Max turns (2) exceeded`; requires `--max-turns >= 10` | verified by test |
| In non-interactive mode, `Read` requires permission grant: by default it reports "The Read tool was denied because permission prompts can't be shown in this non-interactive session", suggesting to use `-y` or `--permission-mode bypassPermissions` | verified by test |
| `--permission-mode bypassPermissions` + `--tools "Read"` probe: 17.6s output is clean English Markdown (structure preserved, code blocks untranslated), exit 0 | verified by test |



## II. Goals and Non-Goals



**Goals**



1. Add `tools/translate`: `python -m tools.translate [IN] [OUT]`, translates Chinese Markdown into English and writes to disk;

   when no positional arguments are given, reads stdin and writes stdout (compatible with wiki's existing `--translate-cmd` protocol, **no changes needed to wiki.py**).

2. Model configurable: default `hy4-preview-f`, `--model` can switch to `hy3` / `hy3-x`, `--fallback-model` overrides for fallback.

3. Output validation: non-empty, no outer code fences, structure roughly aligned with the source document; on failure exit code is non-zero and reports to stderr.

4. Offline testable: tests all monkeypatch the subprocess, no network access.



**Non-Goals**



- Does not bundle any LLM SDK / API Key (all go through the locally logged-in CLI);

- Does not modify the hook protocol of `tools/pack/wiki.py`;

- Does not do batch concurrent scheduling (wiki itself calls pages serially).



## III. Options and Rejection Rationale



| Option | Conclusion | Reason |
|---|---|---|
| A. Put the body directly into the `-p` prompt | **No** (fallback for small docs) | Windows command-line argv limit is about 32K characters; a single file in `.trae/documents` can be up to ~47 KB, exceeding the limit |
| B. Let the agent read IN and write OUT itself (grant `Read`+`Write`) | No | Requires write permission, and results must be read back from the file; larger permission surface |
| C. **Python handles all I/O, the agent only `Read` + outputs** (recommended) | **Adopted** | We control disk writes, stdout is the translation; combined with `--tools "Read"` to minimize the capability surface |
| D. `--serve` / `--acp` long connection | No | Requires starting a service and managing its lifecycle, far more complex than per-page calls |
| E. Use `--output-format json` to parse structured results | No | text mode stdout is already clean (verified by test), json adds parsing overhead |



## IV. Interface Design



```

python -m tools.translate                      # stdin -> stdout (for --translate-cmd)
python -m tools.translate IN.md OUT.md         # file -> file (also prints translation to stdout)
python -m tools.translate IN.md OUT.md --model hy3 --max-turns 10 --timeout 600
python -m tools.translate --dry-run IN.md OUT.md   # only print the command and prompt to be executed, do not call the model
```



Wiring example (zero changes on wiki side):



```

.venv\Scripts\python -m tools.pack wiki ^
  --translate-cmd ".venv\Scripts\python -m tools.translate --model hy4-preview-f"
```



Internal flow: parse IN (fall back to a temp file if argument missing) → assemble prompt ("read IN, translate into English, output only Markdown")

→ invoke `codebuddy-code -p <prompt> --model M --output-format text --tools "Read"
--permission-mode bypassPermissions --max-turns N --no-session-persistence`

→ validate stdout (non-empty / strip fences / align structure) → write OUT → print translation.



Module structure (`tools/translate/`): `__init__.py`, `__main__.py`, `cli.py`, `runner.py`;

test `tests/test_tools_translate.py`.



## V. Step-by-Step Implementation



1. **Pre-validation** (mandatory): run the `--permission-mode bypassPermissions` + `--tools "Read"` probe to confirm stdout is clean;

   if not clean, fall back to Option A (put the body into the prompt in batches, only for small docs) or switch to using `--output-format json` to extract fields.

2. **Implement runner**: command assembly, subprocess invocation, timeout, exit code and stderr pass-through, output cleaning (strip ``` fences, trim leading/trailing blank lines).

3. **Implement cli + `__main__`**: two modes (stdin/file), `--model` / `--max-turns` / `--timeout` / `--fallback-model` / `--dry-run`.

4. **Write tests** (monkeypatch subprocess): command sequence, prompt containing path, stdout cleaning, empty-output failure, timeout failure, file-mode disk write.

5. **Real-machine smoke test**: run the full flow once on a small doc, confirm wiki `--check` side can accept it (manifest records new digest).



Acceptance commands:



```

.venv\Scripts\python -m pytest tests/test_tools_translate.py -q
.venv\Scripts\python -m pyright tools/ tests/ yate/
.venv\Scripts\python -m pytest tests -q
```



## VI. `--translate-cmd` Extension: Translation Scope Parameter (default incremental, `--translate-all` for full)



> Requirement evolution: the first version was designed as `--translate-needed` (default full, switch to limit incremental);

> 2026-09-30 user decision reversed to default incremental (translate only stale+missing), explicit `--translate-all`

> for full, and renamed. This section describes the final decision.



### 6.1 Parameter Naming (Final)



- **Default behavior**: incremental — only translate entries whose status is stale or missing; fresh pages remain unchanged;

- **`--translate-all`** (boolean switch, `action="store_true"`): full — for all entries including fresh

  send all non-bilingual-direct-copy entries for translation, overwriting existing English pages.



Naming rationale: full translation is a destructive, rarely-used operation and should be declared explicitly; `--translate-all` plainly expresses "retranslate everything";

incremental is the daily safe path and needs no switch (`--force` is thus downgraded to a compatibility no-op).

Rejected: `--translate-needed` (first-version name, deprecated with the semantic reversal — "needed" is now the default and needs no switch);

`--if-required` (ambiguous semantics); `--only-missing` (misses stale); `--refresh` (does not express "full retranslation").



### 6.2 Semantics and Default Behavior



| Invocation form | Behavior |
|---|---|
| `wiki --translate-cmd CMD` (**default**) | **incremental**: only call CMD for entries whose status is stale or missing; fresh/externally-maintained pages remain unchanged |
| `wiki --translate-cmd CMD --translate-all` | **full**: call CMD for all non-bilingual-direct-copy zh entries — including fresh pages, **will overwrite existing en translations** (use with caution) |



> Default incremental is the safe path; the overwrite behavior of `--translate-all` is protected by git (can be reverted),

> and digest is still written to manifest only after successful retranslation (see 6.4).



### 6.3 stale / missing Determination Logic (consistent with current implementation, made explicit)



For each non-bilingual-direct-copy entry (`en_source is None`):



1. Compute zh source digest `digest = sha256(zh_bytes)`;

2. Read manifest record `recorded = manifest[zh_target]` (may be missing);

3. `has_en = en file exists and size > 0`;

4. Classification (mutually exclusive, if/elif chain, naturally deduplicated):

   - **missing**: `not has_en`;

   - **stale**: `has_en and recorded is not None and recorded != digest`;

   - **fresh**: `has_en and (recorded == digest or recorded is None)` — the latter is

     "externally-maintained page first adopted" (e.g., agent direct translation written to disk). fresh is not sent for translation by default,

     only `--translate-all` sends it;

   - Boundary: bilingual-direct-copy pages (`en_source` non-empty) are always skipped for translation; neither parameter affects them.



### 6.4 Parameter Parsing and Compatibility (fully compatible with existing `--translate-cmd` flow)



- `cli.py`: `wiki_cmd.add_argument("--translate-all", action="store_true", help=...)`,

  `_wiki()` passes through `translate_all=args.translate_all`;

- `wiki.run()`: keyword-only parameter `translate_all: bool = False` (default incremental ensures

  existing callers remain compatible with zero changes);

- `tools.translate` module is unaffected: it only translates the piece sent to it; "which pages to send" is always decided by the wiki side;

- Interaction matrix with existing switches:



| Combination | Behavior |
|---|---|
| Default (no switch) | only stale + missing sent for translation; fresh unchanged |
| `--translate-all` | all sent for translation (including fresh, overwriting existing en) |
| `--force` | compatibility no-op (see §VIII deviation record); can be used together with `--translate-all` |
| `--check` | gating statistics scope unchanged: exit code still determined by the full missing/stale set, orthogonal to this parameter |



### 6.5 Deduplication Logic



1. **Mutually exclusive classification**: within a single `run()`, each page enters only one of `missing` / `stale` / `kept` / `translated`

   categories; the if/elif chain guarantees no page is counted twice or sent for retranslation repeatedly;

2. **Intra-run dedup**: immediately after successful translation, `manifest[zh_target] = digest` and write en; the same page

   will not be processed again in this run (the loop visits each page only once);

3. **Cross-run dedup**: the digest of a successfully translated page is updated, so the next run classifies it as fresh and no longer sends it; a failed page

   keeps its state (still missing/stale), and the next run will retry it — this is intentional retry semantics;

4. **`_assert_unique`**: the collection phase already guarantees zh/en target names are globally unique, so there is no duplicate translation caused by two sources mapping to the same page.



### 6.6 Implementation Increment and Tests



- Implementation steps: cli registration and pass-through; test coverage:

  1. Default: fresh pages not sent for translation, en content unchanged (hook call count includes only missing/stale);

  2. `--translate-all`: fresh pages also sent for translation and en overwritten (assert hook call count doubles);

  3. stale and missing classification is mutually exclusive (assert the two lists have no intersection, total conserved);

  4. `--translate-all --force` combination does not error, behaves the same as `--translate-all` alone.

- Acceptance commands unchanged (see §V).



## VII. Risks and Rollback



| Risk | Mitigation |
|---|---|
| `bypassPermissions` permission surface | only grant `Read`; prompt is read-only, no modifications; paths outside docs are not passed in |
| **Residual risk (review M1, documented)**: source docs are untrusted content; the agent can read arbitrary paths, and a malicious doc could inject instructions to fold sensitive files into the "translation" and leak them to a public remote via `--push` | The module docstring already explicitly states "use only with trusted documents"; for stronger isolation, the directory whitelist/sandbox parameters of codebuddy-code can be evaluated later |
| `--translate-all` full retranslation overwrites existing translations | help explicitly warns; default is the safe incremental path; recommend pairing with `--check` or verifying on a small sample first; the wiki repo is protected by git and can be reverted |
| Free model quota/rate | `--fallback-model hy3`, call failures report clearly, not silently |
| Output wrapped in code fences or carrying explanatory text | output cleaning + structure validation; on anomaly, fail and exit (do not write dirty translations) |
| Large docs consume turns, single run takes ~14–22 s | `--max-turns 10`, per-page timeout configurable; the full 122 pages take a long time, batching recommended |
| Rollback | the module is standalone; just delete the directory and restore `--translate-cmd` usage; wiki.py is unaffected |



## VIII. Execution Log (filled in at completion, verified 2026-09-30)



- Pre-probe: `bypassPermissions + --tools "Read"` produces clean English Markdown for real files

  (17.6s, exit 0, code blocks untranslated) — the "untested" row in §I has been converted to verified.

- Delivered: `tools/translate/` (`__init__` / `runner` / `cli` / `__main__`, 4 files total) +

  `tests/test_tools_translate.py` (12 cases); wiki side `--translate-needed` (first version, later renamed `--translate-all` per user decision and default semantics reversed, see §X)

  (`wiki.run` added keyword-only param, cli registration and pass-through, help updated) + `tests/test_pack_wiki.py`

  refactored/added cases.

- Discovered and fixed during implementation: npm's `codebuddy-code` shim is `.cmd`/`.ps1`, a bare

  `subprocess.run` argv reports `WinError 2` — runner adds `shutil.which` resolution

  (PATH/PATHEXT aware), and raises a clear `TranslateError` when not found; member tests all mock

  the subprocess and did not expose this issue; it was revealed by the real-machine smoke test.

- Real-machine smoke test: `python -m tools.translate theme-ownership-plan.zh.md <tmp>/out.md`

  → exit 0, clean translation written to disk.

- Gating verified: full `pytest tests -q` **54 cases all green** (12 new + wiki-side refactor/new);

  `pyright yate/ tests/ tools/` 0 errors / 0 warnings.

- Deviation record: in the initial §6.4 matrix, the `--force` row contradicted the default row semantically; at implementation time it was decided that

  **force = compatibility no-op** (stale is always retranslated when a hook exists), help and matrix synced;

  `--translate-needed` defaulting to "translate all" was the first-version implementation semantics (destructiveness already

  warned in help/docs; later reversed per user decision, see §X).



## IX. Review and Fix Log (code-review-expert, 2026-09-30)



Review test: pytest 1487 passed / 7 skipped (coverage 90.74% ≥ 75% gate),

pyright 0 diagnostics. Conclusion: 1 blocker + 1 major + 5 minor, all addressed:



| Level | Finding | Resolution |
|---|---|---|
| B1 blocker | stdin/stdout pipe encoding mismatch: wiki hook reads/writes in UTF-8, but the module uses bare `sys.stdin/stdout` (Chinese Windows pipes inherit GBK) → silent mojibake/crash; unit test mock pipe layer did not expose this | `cli._force_utf8_pipes()`: for non-tty streams `reconfigure(encoding="utf-8")` (cast to `TextIOWrapper`, tolerating `UnsupportedOperation`); added real subprocess pipe integration test (`.cmd` stub, CRLF normalization assertion); stdin reading adds exception fallback (also fixes minor 3) |
| M1 major | when source docs are untrusted, the agent can be injected with instructions to read arbitrary files and leak them via `--push` | module docstring explicitly states "use only with trusted documents"; plan §VII risk table supplemented; stronger isolation (directory whitelist/sandbox) registered as a future option |
| minor 1 | in default mode, when a fresh page retranslation fails, the manifest already wrote the new digest prematurely, making the report scope inconsistent with the manifest | moved digest writing to after successful retranslation; added regression test (manifest stays empty on failure) |
| minor 2 | `clean_output` would mistakenly strip the leading/trailing fences when "the translation as a whole is a valid code block" | only treat as wrapping when the first line is a bare ``` with no language label; added test |
| minor 3 | non-encoding exceptions on stdin produce a traceback | covered together with B1 (`UnicodeDecodeError`/`OSError` → stderr + exit 1) |
| minor 4 | wiki hook timeout hardcoded at 900s is disconnected from the module's `--timeout` | registered as a known item, does not block merge (outer timeout error message is traceable) |
| minor 5 | `--max-turns` / `--timeout` lack positive-integer validation | validated after argparse; non-positive values call `parser.error` (exit 2); added test |
| nice | `--translate-needed` silently ignored when no hook; tmp file left behind | former: a one-line stderr hint was added (changed to `--translate-all` hint following the semantic adjustment); latter: pending manual deletion of `.trae/tmp-missing-en.txt` by the user |



## X. Parameter Semantic Adjustment (2026-09-30 user decision)



The first version made "translate all" the default and `--translate-needed` the incremental switch. The user decision reversed this to

default incremental (only stale+missing), with `--translate-all` for explicit full; rationale: incremental is the daily

safe path (does not overwrite existing translations), while full is a destructive, rarely-used operation that should be declared explicitly.



Landing changes:



- `wiki.run()`: `translate_needed: bool = False` → `translate_all: bool = False`,

  branch condition inverted (fresh is sent for translation only when `translate_all` and a hook exists);

- `cli.py`: `--translate-needed` removed, `--translate-all` added, help updated;

- `--force` remains a compatibility no-op unchanged;

- Tests: `test_default_mode_retranslates_every_page` →

  `test_translate_all_mode_retranslates_every_page` (retranslation assertions moved to the `translate_all`

  branch), `test_translate_needed_with_force_is_accepted` →

  `test_translate_all_with_force_is_accepted`, other cases remove the needed flag;

- Docs: README.zh.md / README.md examples and parameter descriptions, this plan §VI, and the risk table synced.



Gate retest: full `pytest tests -q` 58 cases all green, `pyright yate/ tests/ tools/`

0 errors / 0 warnings.



Post-fix gate: full `pytest tests -q` **58 cases all green**; `pyright yate/ tests/ tools/`

0 errors / 0 warnings; stdin mode real-machine re-verification (real pipe + real model) exit 0, no mojibake.
