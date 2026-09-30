# pack-wiki review fixes plan (Gitee PR #39 AI teammate review items)

> Source: comments `note_51410631` (2026-09-30, 2 blocking + 5 improvements)
> and `note_51410673` (2026-09-30, 2 blocking + 2 improvements) on Gitee PR #39.
> Scope: `tools/pack/wiki.py` (single file; the review instructions are
> explicit, so it is executed directly per plan-before-execute §1), with
> `tests/test_pack_wiki.py` as the companion test file.

## 1. Goals and non-goals

**Goals**: fix the 2 blocking and 5 improvement items of the first round and
the 2 blocking and 2 improvement items of the second round, following the
review suggestions; cover every item with a test.
**Non-goals**: no change to the CLI contract, no change to the existing
behaviour of page collection and navigation, no change to the wiki repo.

## 2. Fix list round 1 (review item -> action)

| # | Level | Problem | Action |
|---|---|---|---|
| 1 | Blocking | With `--force` and no `--translate-cmd`, stale pages were silently dropped and `--check` wrongly returned 0 | Added `else: stale.append(...)` to the `translate_cmd is None` branch |
| 2 | Blocking | `translate_via_cmd` did not catch `subprocess.TimeoutExpired`; a timeout crashed the whole run | Caught the exception, reported it and returned `None` |
| 3 | Improvement | `load_manifest` had zero tolerance for corrupt JSON or non-dict content | Added a try/except plus an `isinstance` check; warns and resets to empty |
| 4 | Improvement | `run()` decoded with strict `zh_bytes.decode("utf-8")`, inconsistent with the reading side | Switched to `errors="replace"` |
| 5 | Improvement | `_page_title` loaded the whole file into memory | `itertools.islice` iterates lazily and short-circuits after 30 lines |
| 6 | Improvement | `groups` in `_nav_documents` came from all pages instead of the sets bucket | Now taken from `by_section[SECTION_SETS]` |
| 7 | Improvement | `push_wiki` ignored the return value of `git add -A` | Return code checked; failures are reported and return 1 |

Rejected routes: letting `--force` without a hook silently keep the current
behaviour for #1 (rejected: it violates the `--check` gate contract); deleting
the corrupt manifest file outright for #3 (rejected: unnecessary side effect --
resetting to empty is enough to recover).

## 3. Round 2 (Gitee PR #39 note_51410673, 2026-09-30)

The review targeted the code after the round-1 fixes and reported 2 blocking
and 2 improvement items:

| # | Level | Problem | Action |
|---|---|---|---|
| 1 | Blocking | `push_wiki` tolerated every commit failure, so it could push an unexpected state | Distinguish "nothing to commit" from real errors; real errors are reported on stderr, return 1 and skip the push |
| 2 | Blocking | `load_manifest` caught `OSError`, reset to empty, and `store_manifest` then overwrote the file, silently losing every sha256 record | Only `JSONDecodeError` is tolerated; an `OSError` is reported on stderr and aborts with `sys.exit(1)` |
| 3 | Improvement | `shell=True` in `translate_via_cmd` widens the command-injection surface | **Deviation from the review**: `shell=True` is kept (`shlex.split` breaks Windows backslash paths and users may rely on pipes/redirection); the module docstring and the `--translate-cmd` help now state that the value must come from a trusted source |
| 4 | Improvement | A `--force` re-translation failure on an existing page was misreported as missing | Reported as `stale` when `has_en`, otherwise `missing` |

4 new regression tests: real commit failure aborts the push, an empty commit
still pushes, a manifest read error raises `SystemExit`, and a failed forced
re-translation reports stale (asserted through capsys).

## 4. Implementation and acceptance

Changed files: `tools/pack/wiki.py`, `tools/pack/cli.py` (help text only) and
`tests/test_pack_wiki.py`.

Acceptance commands (all green means pass):

```
.venv\Scripts\python -m pytest tests/test_pack_wiki.py -q
.venv\Scripts\python -m pyright yate/ tests/ tools/
.venv\Scripts\python -m pytest tests -q
```

## 5. Execution record (backfilled at wrap-up)

### Round 1 (measured 2026-09-30)

- Commit: `f7e0a1e` `fix(tools): harden wiki generator per review` (code +
  tests, 2 files, +111/-20).
- Gate measurements: `pytest tests/test_pack_wiki.py -q` **18 cases all green**
  (14 existing + 4 new); `pyright yate/ tests/ tools/` 0 errors / 0 warnings;
  full `pytest tests -q` exit code 0.
- Deviations: none. The first version of
  `test_force_without_translator_reports_stale` ran `--force` directly on a
  baseline without translations and failed because no page could be stale --
  fixed by producing a v1 translation first and then mutating the source
  document (a defect in the test itself, not in the implementation).

### Round 2 (measured 2026-09-30)

- Commits: `92c2e49` `fix(tools): address second-round wiki review findings`
  (3 files, +88/-5); `88f452b` `docs(plans): backfill round-2 review fixes record`.
- Gate measurements: `pytest tests/test_pack_wiki.py -q` **22 cases all green**
  (18 + 4); `pyright yate/ tests/ tools/` 0 errors / 0 warnings; full
  `pytest tests -q` exit code 0.
- Deviations: only item #3 above (documentation instead of `shlex`); the
  measured reason is that `shlex.split(r"C:\tools\trans.py")` treats `\t` as an
  escape sequence on Windows and mangles the path.
