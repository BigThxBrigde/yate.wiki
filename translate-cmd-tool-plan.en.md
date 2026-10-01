# translate-cmd Tool Plan: Implementing `--translate-cmd` with codebuddy-code

> Requirement: use the `codebuddy-code` CLI to implement a `tools.translate` module as the wiki's

> `--translate-cmd`, accepting "input document name / output document name"; free models use `Hy4 preview` / `Hy3`.

## 1. Measured Facts (2026-09-30)

| Fact | Evidence |
|---|---|
| CLI installed locally: `codebuddy-code` (alias `cbc`), `@tencent-ai/codebuddy-code@2.154.0`, installed globally and on PATH | Measured |
| Non-interactive mode: `-p/--print` ("Print response and exit (useful for pipes)"), `--output-format text` | Measured via `codebuddy-code --help` |
| `--model` supported values include `hy4-preview-f`, `hy3`, `hy3-x`, `deepseek-v4.1-flash`, `glm-*`, `kimi-*`, etc.; `--fallback-model` can override the fallback | Measured via help |
| With no tool calls, stdout is **clean**: `codebuddy-code -p "Reply with exactly: PONG" --model hy4-preview-f --output-format text --tools "" --max-turns 1 --no-session-persistence` → stdout is only `PONG`, exit 0 | Measured |
| With the `Read` tool enabled, **each tool call consumes one turn**: `--max-turns 2` reports `Max turns (2) exceeded`; requires `--max-turns >= 10` | Measured |
| In non-interactive mode `Read` needs permission granted: by default it reports "The Read tool was denied because permission prompts can't be shown in this non-interactive session", suggesting `-y` or `--permission-mode bypassPermissions` | Measured |
| Probe with `--permission-mode bypassPermissions` + `--tools "Read"`: 17.6s, clean English Markdown output (structure preserved, code blocks not translated), exit 0 | Verified by measurement |

## 2. Goals and Non-Goals

**Goals**

1. Add `tools/translate`: `python -m tools.translate [IN] [OUT]`, translating Chinese Markdown into English and writing it to disk;

   with no positional arguments it reads stdin and writes stdout (compatible with the wiki's existing `--translate-cmd` protocol, **no changes to wiki.py needed**).

2. Model is configurable: defaults to `hy4-preview-f`, `--model` can switch to `hy3` / `hy3-x`, `--fallback-model` overrides the fallback.

3. Output validation: non-empty, no outer code fence, structure roughly aligned with the source document; on failure the exit code is non-zero and stderr reports the error.

4. Offline testable: tests monkeypatch away all subprocesses, no network access.

**Non-Goals**

- Do not bundle any LLM SDK / API Key (everything goes through the locally logged-in CLI);

- Do not change the hook protocol of `tools/pack/wiki.py`;

- No batch concurrent scheduling (the wiki itself calls page-by-page serially).

## 3. Options Considered and Reasons for Rejection

| Option | Verdict | Reason |
|---|---|---|
| A. Put the body text directly into the `-p` prompt | **No** (fallback for small documents) | Windows command-line argv limit is about 32K characters; a single `.trae/documents` file can be up to ~47 KB, exceeding the limit |
| B. Let the agent read IN and write OUT itself (grant `Read`+`Write`) | No | Requires write permission, and results must be re-read from files; larger permission surface |
| C. **Python handles all I/O, the agent only does `Read` + output** (recommended) | **Adopted** | Writing to disk is under our control, stdout is the translation; combined with `--tools "Read"` the capability surface is minimized |
| D. `--serve` / `--acp` long-lived connection | No | Requires starting a service and managing its lifecycle, far more complex than per-page calls |
| E. Parse structured results with `--output-format json` | No | Text-mode stdout is already clean (measured); JSON adds parsing overhead |

## 4. Interface Design

```
python -m tools.translate                      # stdin -> stdout (for --translate-cmd)
python -m tools.translate IN.md OUT.md         # file -> file (also prints the translation to stdout)
python -m tools.translate IN.md OUT.md --model hy3 --max-turns 10 --timeout 600
python -m tools.translate --dry-run IN.md OUT.md   # only print the command and prompt to be executed, do not call the model
```

Wiring example (zero changes on the wiki side):

```
.venv\Scripts\python -m tools.pack wiki ^
  --translate-cmd ".venv\Scripts\python -m tools.translate --model hy4-preview-f"
```

Internal flow: parse IN (if arguments are missing, write to a temp file) → assemble the prompt ("read IN, translate to English, output only Markdown")

→ call `codebuddy-code -p <prompt> --model M --output-format text --tools "Read"

--permission-mode bypassPermissions --max-turns N --no-session-persistence`

→ validate stdout (non-empty / strip fences / structure alignment) → write OUT → print the translation.

Module structure (`tools/translate/`): `__init__.py`, `__main__.py`, `cli.py`, `runner.py`;

tests in `tests/test_tools_translate.py`.

## 5. Step-by-Step Implementation

1. **Prerequisite validation** (required): run the probe with `--permission-mode bypassPermissions` + `--tools "Read"` and confirm stdout is clean;

   if it is not clean, fall back to option A (batch the body text directly into the prompt, for small documents only) or switch to `--output-format json` and extract the field.

2. **Implement runner**: command assembly, subprocess invocation, timeout, exit code and stderr passthrough, output cleaning (strip ``` fences, strip leading/trailing blank lines).

3. **Implement cli + `__main__`**: two modes (stdin/file), `--model` / `--max-turns` / `--timeout` / `--fallback-model` / `--dry-run`.

4. **Write tests** (monkeypatch the subprocess): command sequence, prompt contains the path, stdout cleaning, empty output failure, timeout failure, file-mode disk write.

5. **Real-machine smoke test**: run the full flow once on 1 small document and confirm the wiki `--check` side accepts it (manifest records the new digest).

Acceptance commands:

```
.venv\Scripts\python -m pytest tests/test_tools_translate.py -q
.venv\Scripts\python -m pyright tools/ tests/ yate/
.venv\Scripts\python -m pytest tests -q
```

## 6. `--translate-cmd` Extension: Translation Scope Parameter (Incremental by Default, `--translate-all` for Full)

> Requirement evolution: the first version was designed as `--translate-needed` (full by default, switch to limit to incremental);

> on 2026-09-30 the user decision reversed this to **incremental by default (only stale+missing), with explicit `--translate-all`

> for full translation**, and it was renamed. This section describes the final decision.

### 6.1 Parameter Naming (Final)

- **Default behavior**: incremental — only translate entries whose status is stale or missing, fresh pages are left untouched;

- **`--translate-all`** (boolean switch, `action="store_true"`): full — send for translation

  all non-bilingual direct-copy entries, including fresh ones, overwriting existing English pages.

Naming rationale: full translation is a destructive, rarely used operation and should be declared explicitly; `--translate-all` plainly expresses "retranslate everything";

incremental is the everyday safe path and needs no switch (`--force` is therefore demoted to a compatibility no-op).

Rejected: `--translate-needed` (the first-version name, discarded when the semantics were reversed — "needed" is now the default and needs no switch);

`--if-required` (ambiguous); `--only-missing` (omits stale); `--refresh` (does not express "full retranslation").

### 6.2 Semantics and Default Behavior

| Invocation form | Behavior |
|---|---|
| `wiki --translate-cmd CMD` (**default**) | **Incremental**: invoke CMD only for entries whose status is stale or missing; fresh/externally maintained pages stay untouched |
| `wiki --translate-cmd CMD --translate-all` | **Full**: invoke CMD for all non-bilingual direct-copy zh entries — including fresh pages, **overwriting existing en translations** (use with care) |

> Incremental is the safe default; the overwrite behavior of `--translate-all` is protected by git (revertible),

> and the digest is still written to the manifest only after a successful retranslation (see 6.4).

### 6.3 stale / missing Determination Logic (consistent with the current implementation, only made explicit)

For each non-bilingual direct-copy entry (`en_source is None`):

1. Compute the zh source digest `digest = sha256(zh_bytes)`;

2. Read the manifest record `recorded = manifest[zh_target]` (may be absent);

3. `has_en = en file exists and size > 0`;

4. Classification (mutually exclusive, if/elif chain, naturally deduplicated):

   - **missing**: `not has_en`;

   - **stale**: `has_en and recorded is not None and recorded != digest`;

   - **fresh**: `has_en and (recorded == digest or recorded is None)` — the latter is

     "an externally maintained page being adopted for the first time" (e.g., written to disk by a direct agent translation). Fresh pages are not sent for translation by default,

     only `--translate-all` sends them;

   - Edge case: bilingual direct-copy pages (`en_source` non-empty) always skip translation; neither parameter affects them.

### 6.4 Argument Parsing and Compatibility (fully compatible with the existing `--translate-cmd` flow)

- `cli.py`: `wiki_cmd.add_argument("--translate-all", action="store_true", help=...)`,

  `_wiki()` passes through `translate_all=args.translate_all`;

- `wiki.run()`: **keyword-only** argument `translate_all: bool = False` (the incremental default guarantees

  zero-change compatibility for existing callers);

- The `tools.translate` module is unaffected: it only translates the one document sent to it; "which pages to send" is always decided on the wiki side;

- Interaction matrix with existing switches:

| Combination | Behavior |
|---|---|
| Default (no switch) | Only stale + missing are sent; fresh untouched |
| `--translate-all` | Everything is sent (including fresh, overwriting existing en) |
| `--force` | Compatibility no-op (see §8 deviation log); can be used together with `--translate-all` |
| `--check` | Gate statistics semantics unchanged: exit code still determined by the full missing/stale set, orthogonal to this parameter |

### 6.5 Deduplication Logic

1. **Mutually exclusive classification**: within a single `run()` each page falls into exactly one of `missing` / `stale` / `kept` / `translated`;

   the if/elif chain guarantees a page is never counted twice and never sent for translation twice;

2. **Deduplication within a run**: after a successful translation, immediately set `manifest[zh_target] = digest` and write en, so the same page

   is not processed a second time in this run (the loop visits each page once);

3. **Deduplication across runs**: successful pages have their digest updated, so the next run classifies them as fresh and they are not sent again; failed pages

   keep their status (still missing/stale) and the next run retries them — this is the intended retry semantics;

4. **`_assert_unique`**: the collection phase already guarantees globally unique zh/en target names, so no two sources map to the same page and cause duplicate translation.

### 6.6 Implementation Increment and Tests

- Implementation steps: cli registration and passthrough; test coverage:

  1. Default: fresh pages are not sent, en content unchanged (hook call count includes only missing/stale);

  2. `--translate-all`: fresh pages are also sent and en is overwritten (assert hook call count doubles);

  3. stale and missing classifications are mutually exclusive (assert the two lists do not intersect and the total is conserved);

  4. The `--translate-all --force` combination does not error and behaves the same as `--translate-all` alone.

- Acceptance commands unchanged (see §5).

## 7. Risks and Rollback

| Risk | Mitigation |
|---|---|
| `bypassPermissions` permission surface | Grant only `Read`; the prompt is read-only, not modifying; paths outside the document are never passed in |
| **Residual risk (review M1, documented)**: source documents are untrusted content and the agent can read arbitrary paths, so a malicious document can inject instructions to fold sensitive files into the "translation" and leak them via `--push` to a public remote | The module docstring explicitly states "use only with trusted documents"; if stronger isolation is needed, the directory allowlist/sandbox options of codebuddy-code can be evaluated later |
| `--translate-all` full retranslation overwrites existing translations | Explicit warning in help; the default is the safe incremental path; recommended to combine with `--check` or validate on a small sample first; the wiki repo is git-protected and revertible |
| Free model quota/rate limits | `--fallback-model hy3`; call failures raise explicit errors rather than failing silently |
| Output wrapped in code fences or mixed with explanatory text | Output cleaning + structure validation; any anomaly fails and exits (no dirty translation is written) |
| Turn consumption on large documents, ~14–22 s per call | `--max-turns 10`, per-page timeout configurable; a full run of 122 pages takes a long time, batching recommended |
| Rollback | The module is standalone: delete the directory and restore the `--translate-cmd` usage; wiki.py is unaffected |

## 8. Execution Log (backfilled at wrap-up, measured 2026-09-30)

- Prerequisite probe: `bypassPermissions + --tools "Read"` on a real file produced clean English Markdown

  (17.6s, exit 0, code blocks not translated) — the "not measured" row in §1 has been turned into verified.

- Delivered: `tools/translate/` (`__init__` / `runner` / `cli` / `__main__`, 4 files total) +

  `tests/test_tools_translate.py` (12 cases); on the wiki side `--translate-needed` (initial version, later renamed `--translate-all` per user decision with the default semantics reversed, see §10)

  (`wiki.run` gained a keyword-only argument, cli registration and passthrough, help updates) + `tests/test_pack_wiki.py`

  refactored/added cases.

- Found and fixed during implementation: npm's `codebuddy-code` shim is `.cmd`/`.ps1`, so a bare

  `subprocess.run` argv raises `WinError 2` — the runner added `shutil.which` resolution

  (PATH/PATHEXT aware), converting a miss into an explicit `TranslateError`; member tests all mocked

  the subprocess and did not expose this issue; it was exposed by the real-machine smoke test.

- Real-machine smoke test: `python -m tools.translate theme-ownership-plan.zh.md <tmp>/out.md`

  → exit 0, clean translation written to disk.

- Gate measured: full `pytest tests -q` **54 cases all green** (12 new + wiki-side refactor/additions);

  `pyright yate/ tests/ tools/` 0 errors / 0 warnings.

- Deviation log: in the initial draft of the §6.4 matrix, the `--force` row contradicted the default row; during implementation it was settled as

  **force = compatibility no-op** (stale is always retranslated when a hook is present), and help and the matrix were synced;

  the `--translate-needed` default of "translate everything" was the first-version implementation semantics (its destructiveness was already

  warned about in help/docs; later reversed per user decision, see §10).

## 9. Review and Fix Log (code-review-expert, 2026-09-30)

Review measured: pytest 1487 passed / 7 skipped (coverage 90.74% ≥ 75% gate),

pyright 0 diagnostics. Conclusion: 1 blocker + 1 major + 5 minor, all addressed:

| Level | Finding | Disposition |
|---|---|---|
| B1 blocker | stdin/stdout pipe encoding mismatch: the wiki hook reads/writes UTF-8 while the module used bare `sys.stdin/stdout` (on Chinese Windows the pipe inherits GBK) → silent mojibake/crash; unit tests mocked the pipe layer and did not expose it | `cli._force_utf8_pipes()`: `reconfigure(encoding="utf-8")` on non-tty streams (cast to `TextIOWrapper`, tolerating `UnsupportedOperation`); added a **real subprocess pipe integration test** (`.cmd` stub, CRLF-normalized assertions); added exception fallback for stdin reads (minor 3 fixed alongside) |
| M1 major | When source documents are untrusted, the agent can be injected with instructions to read arbitrary files and leak them via `--push` | Module docstring explicitly states "use only with trusted documents"; added to the risk table in §7 of the plan; stronger isolation (directory allowlist/sandbox) logged as a future option |
| minor 1 | In default mode, when a fresh-page retranslation failed the manifest had already been written with the new digest, making the report inconsistent with the manifest | Moved the digest write to **after** a successful retranslation; added a regression test (manifest stays empty after failure) |
| minor 2 | `clean_output` would wrongly strip the leading/trailing fences when "the translation as a whole is one legitimate code block" | Treat it as wrapping only when the first line is a bare ` ``` ` with no language tag; added a test |
| minor 3 | Non-encoding exceptions on stdin produce a traceback | Handled together with B1 (`UnicodeDecodeError`/`OSError` → stderr + exit 1) |
| minor 4 | The wiki hook's hardcoded 900s timeout is disconnected from the module's `--timeout` | Logged as a known issue, not blocking the merge (when the outer timeout hits first, the error message is traceable) |
| minor 5 | `--max-turns` / `--timeout` lack positive-integer validation | Validate after argparse; non-positive values call `parser.error` (exit 2); added tests |
| nice | `--translate-needed` silently ignored when no hook present; tmp files left behind | Former: a one-line stderr hint was added (changed to a `--translate-all` hint along with the semantics adjustment); latter: the user should manually delete `.trae/tmp-missing-en.txt` |

## 10. Parameter Semantics Adjustment (user decision, 2026-09-30)

The first version made "translate everything" the default and `--translate-needed` the incremental switch. The user decision reversed it to

**incremental by default (stale+missing only), with explicit `--translate-all` for full translation**, rationale: incremental is the everyday

safe path (does not overwrite existing translations), while full translation is a destructive, rarely used operation and should be declared explicitly.

Changes made:

- `wiki.run()`: `translate_needed: bool = False` → `translate_all: bool = False`,

  branch condition inverted (fresh is sent for translation only when `translate_all` is set and a hook exists);

- `cli.py`: `--translate-needed` removed, `--translate-all` added, help updated;

- `--force` remains a compatibility no-op, unchanged;

- Tests: `test_default_mode_retranslates_every_page` →

  `test_translate_all_mode_retranslates_every_page` (the send-for-translation assertion moved into the translate_all

  branch), `test_translate_needed_with_force_is_accepted` →

  `test_translate_all_with_force_is_accepted`, and the needed flag removed from remaining cases;

- Docs: README.zh.md / README.md examples and parameter descriptions, §6 of this plan, and the risk table updated in sync.

Gate re-test: full `pytest tests -q` 58 cases all green, `pyright yate/ tests/ tools/`

0 errors / 0 warnings.

Post-fix gate: full `pytest tests -q` **58 cases all green**; `pyright yate/ tests/ tools/`

0 errors / 0 warnings; stdin mode re-verified on a real machine (real pipes + real model) exit 0 with no mojibake.
