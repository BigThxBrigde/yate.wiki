# pack-wiki Review Fix Plan (PR #39 AI Teammate Review Items)



> **Implementation Status**: ✅ Implemented — 2026-10-05 full verification: documentation description is consistent with code artifacts.

> Change scope: `tools/pack/wiki.py` single file (review instruction is explicit, executed directly per plan-before-execute §1),

> companion test `tests/test_pack_wiki.py`.



## 1. Goals and Non-Goals



**Goal**: Fix 2 blocking items and 5 improvement items, behavior per review recommendations; each with a test.

**Non-goal**: Do not change CLI spec, do not change the existing behavior of page collection/navigation logic, do not touch the wiki repository.



## 2. Fix List (Review Item → Disposition)



| # | Level | Issue | Disposition |
|---|---|---|---|
| 1 | Blocking | When `--force` is set without `--translate-cmd`, stale pages are silently discarded, and `--check` falsely reports 0 | Add `else: stale.append(...)` to the `translate_cmd is None` branch |
| 2 | Blocking | `translate_via_cmd` does not catch `subprocess.TimeoutExpired`; timeout crashes the whole flow and leaves the repo in an inconsistent state | Catch via try/except, report on stderr and return `None` |
| 3 | Improvement | `load_manifest` has zero tolerance for corrupted JSON / non-dict | try/except + `isinstance` check; warn and reset to empty on corruption |
| 4 | Improvement | Strict decoding of `zh_bytes.decode("utf-8")` inside `run()` is inconsistent with the read side | Change to `errors="replace"` |
| 5 | Improvement | `_page_title` reads everything into memory | Iterate line-by-line with `itertools.islice`, short-circuit after reading 30 lines |
| 6 | Improvement | `groups` in `_nav_documents` is taken from all pages instead of the sets bucket | Change to extract from `by_section[SECTION_SETS]` |
| 7 | Improvement | `push_wiki` ignores the return value of `git add -A` | Check the return code; on failure, report on stderr and return 1 |



Rejected approaches: For #1, silently keep the status quo when `--force` has no hook (rejected: violates the `--check` gate contract); for #3, directly delete the corrupted manifest file (rejected: excessive side effect—resetting to empty is enough to recover).



## 3. Implementation and Acceptance



Changed files: `tools/pack/wiki.py`, `tests/test_pack_wiki.py` (added 4 cases:

force-no-hook reports stale, translate timeout returns None, manifest corruption tolerance, git add failure aborts push).



Acceptance commands (all green to pass):



```
.venv\Scripts\python -m pytest tests/test_pack_wiki.py -q
.venv\Scripts\python -m pyright yate/ tests/ tools/
.venv\Scripts\python -m pytest tests -q
```



## 4. Execution Record (Backfilled at close-out, measured 2026-09-30)



- Commit: `f7e0a1e` `fix(tools): harden wiki generator per review` (code + tests, 2 files +111/-20).

- Gate measured: `pytest tests/test_pack_wiki.py -q` all 18 cases green (original 14 + 4 new);

  `pyright yate/ tests/ tools/` 0 errors / 0 warnings; full `pytest tests -q` exit code 0.

- Deviation record: No selection deviation. Test `test_force_without_translator_reports_stale`

  The first version ran `--force` directly on a baseline with no translations, failed because there was no stale to report—corrected to

  first produce a v1 translation via the translator then mutate the source document (a defect in the test itself, not an implementation issue).



## 5. Second-Round Review Fixes (Gitee PR #39 note_51410673, 2026-09-30)



The review, targeting the code after the first-round fixes, gave 2 blocking + 2 improvement:



| # | Level | Issue | Disposition |
|---|---|---|---|
| 1 | Blocking | `push_wiki` indiscriminately tolerates commit failure, possibly pushing an unintended state | Distinguish "nothing to commit" from a real error; on a real error, report on stderr and return 1, and do not push |
| 2 | Blocking | After `load_manifest` catches `OSError` and resets to empty, `store_manifest` then overwrites the file, silently losing all sha256 records | Only tolerate `JSONDecodeError`; after reporting `OSError` on stderr, `sys.exit(1)` to abort |
| 3 | Improvement | Command injection surface of `shell=True` in `translate_via_cmd` | **Deviation from review suggestion**: Keep `shell=True` (on Windows `shlex.split` breaks backslash paths, and users may rely on pipes/redirection); instead, explicitly declare "must come from a trusted source" in the module docstring and the `--translate-cmd` help |
| 4 | Improvement | `--force` misreports as missing when re-translation fails and the page already exists | If `has_en`, classify as `stale`, otherwise `missing` |



Added 4 regression tests: real commit failure aborts push, empty commit continues push, manifest read error

`SystemExit`, force re-translation failure reports stale (capsys assertion).



### Second-Round Measured



- Commit: `92c2e49` `fix(tools): address second-round wiki review findings` (3 files +88/-5);

  backfill note `88f452b` `docs(plans): backfill round-2 review fixes record`.

- Gate measured: `pytest tests/test_pack_wiki.py -q` **22 cases all green** (18 + 4);

  `pyright yate/ tests/ tools/` 0 errors / 0 warnings; full `pytest tests -q` exit code 0.

- Deviation record: Only #3 in the table above (documentation instead of shlex), reason as above, measured basis is

  `shlex.split(r"C:\tools\trans.py")` on Windows breaks the path by treating `\t` as an escape sequence.
