# pack-wiki Review Fix Plan (PR #39 AI Teammate Review Items)

> Task source: Gitee PR #39 comment `note_51410631` (2026-09-30, 2 blockers + 5 improvements).

> Scope of changes: single file `tools/pack/wiki.py` (review instructions are explicit, execute directly per plan-before-execute §I),

> accompanying tests `tests/test_pack_wiki.py`.

## I. Goals and Non-Goals

**Goals**: Fix 2 blocker items and 5 improvement items, with behavior following the review suggestions; each item gets a test.

**Non-Goals**: Do not change the CLI spec, do not change existing behavior of page collection/navigation logic, do not touch the wiki repository.

## II. Fix List (Review Item → Disposition)

| # | Level | Issue | Disposition |
|---|---|---|---|
| 1 | Blocker | With `--force` and no `--translate-cmd`, stale pages are silently dropped and `--check` falsely reports 0 | Add `else: stale.append(...)` to the `translate_cmd is None` branch |
| 2 | Blocker | `translate_via_cmd` does not catch `subprocess.TimeoutExpired`; a timeout crashes the whole flow and leaves the repo state inconsistent | Catch with try/except, report to stderr and return `None` |
| 3 | Improvement | `load_manifest` has zero tolerance for corrupt JSON / non-dict | try/except + `isinstance` validation; warn and reset to empty when corrupt |
| 4 | Improvement | `zh_bytes.decode("utf-8")` inside `run()` is strict decoding, inconsistent with the read side | Change to `errors="replace"` |
| 5 | Improvement | `_page_title` reads the whole file into memory | Iterate line by line with `itertools.islice`, short-circuit after 30 lines |
| 6 | Improvement | `_nav_documents` takes `groups` from all pages instead of the sets bucket | Extract from `by_section[SECTION_SETS]` |
| 7 | Improvement | `push_wiki` ignores the return value of `git add -A` | Check the return code; on failure report to stderr and return 1 |

Abandoned approaches: for #1, let `--force` silently keep the current state when no hook is present (rejected: violates the `--check` gate contract); for #3, directly delete the corrupt manifest file (rejected: exceeds necessary side effects, resetting to empty is enough to recover).

## III. Implementation and Acceptance

Changed files: `tools/pack/wiki.py`, `tests/test_pack_wiki.py` (4 new cases: force-without-hook reports stale, translate timeout returns None, manifest corruption tolerance, git add failure aborts push).

Acceptance commands (all green means pass):

```
.venv\Scripts\python -m pytest tests/test_pack_wiki.py -q

.venv\Scripts\python -m pyright yate/ tests/ tools/

.venv\Scripts\python -m pytest tests -q

```

## IV. Execution Record (Backfilled at Wrap-up, Measured 2026-09-30)

- Commit: `f7e0a1e` `fix(tools): harden wiki generator per review` (code + tests, 2 files +111/-20).

- Gate results: `pytest tests/test_pack_wiki.py -q` 18 cases all green (original 14 + 4 new);

  `pyright yate/ tests/ tools/` 0 errors / 0 warnings; full `pytest tests -q` exit code 0.

- Deviation record: no selection deviations. The test `test_force_without_translator_reports_stale`

  initially ran `--force` directly on a baseline with no translations and failed because there was no stale to report — fixed by

  first producing a v1 translation through the translator and then mutating the source document (a defect in the test itself, not an implementation issue).

## V. Second-Round Review Fixes (Gitee PR #39 note_51410673, 2026-09-30)

The review targeted the code after the first-round fixes and raised 2 blockers + 2 improvements:

| # | Level | Issue | Disposition |
|---|---|---|---|
| 1 | Blocker | `push_wiki` indiscriminately tolerates commit failure, possibly pushing an unintended state | Distinguish "nothing to commit" from real errors; on a real error report to stderr and return 1, no push |
| 2 | Blocker | `load_manifest` catches `OSError` then resets to empty, after which `store_manifest` overwrites the file, silently losing all sha256 records | Only tolerate `JSONDecodeError`; on `OSError` report to stderr and abort with `sys.exit(1)` |
| 3 | Improvement | Command injection surface of `shell=True` in `translate_via_cmd` | **Deviation from review suggestion**: keep `shell=True` (on Windows, `shlex.split` breaks backslash paths, and users may rely on pipes/redirection); instead explicitly state in the module docstring and `--translate-cmd` help that it "must come from a trusted source" |
| 4 | Improvement | With `--force`, a failed re-translation on an existing page is misreported as missing | Classify as `stale` when `has_en`, otherwise `missing` |

Added 4 regression tests: real commit failure aborts push, empty commit continues push, manifest read error raises

`SystemExit`, force re-translation failure reports stale (capsys assertions).

### Second-Round Measurements

- Commit: `92c2e49` `fix(tools): address second-round wiki review findings` (3 files +88/-5);

  backfill commit `88f452b` `docs(plans): backfill round-2 review fixes record`.

- Gate results: `pytest tests/test_pack_wiki.py -q` **22 cases all green** (18 + 4);

  `pyright yate/ tests/ tools/` 0 errors / 0 warnings; full `pytest tests -q` exit code 0.

- Deviation record: only #3 in the table above (documentation instead of shlex), for the reason stated above; the measured evidence is that

  `shlex.split(r"C:\tools\trans.py")` on Windows treats `\t` as an escape sequence and breaks the path.
