# Sub-plan plan-l: Splitting of the Giant Test File (A7)



> Belongs to wave: **wave-5** (does not overlap with ci-plan-e files, can run in parallel; executed by sub-agents).

> Executor: **sub-agent** (only `tests/`).

> Source: Review A7.



## I. Input



- `tests/test_app_textual.py` measures **5222 lines** (205.76 KB) in practice, three times the size of the runner-up `test_vim_keymap.py` (1663 lines); within the same file, functionality domains are highly partitioned (explorer / terminal / panes / find / screensaver / palette, etc.);

- The repo already has a precedent for splitting: editor-split (`yate/editor.py` 1425→882) proves the path is viable;

- The split is **pure relocation + import adjustment**, with zero behavioral change; conftest helper (`wait_until` / `make_key_ui`, etc., `tests/conftest.py:66-124`) is reused directly.



## II. Exclusive File List



1. `tests/test_app_textual.py` (thinned into a shell: shared fixtures / pilot infrastructure + retention of generic shell-behavior test cases)

2. New: `tests/test_app_explorer.py`, `tests/test_app_terminal.py`, `tests/test_app_panes.py`, `tests/test_app_find.py`, `tests/test_app_screensaver.py`, `tests/test_app_palette.py` (functionality domains to be determined by the actual partitioning; the sub-agent trims along class/block boundaries, targeting ≤1200 lines per file)

3. Unchanged: `tests/conftest.py` (helpers modified zero, only import reused)



## III. Execution Steps (Iron Rule: pure relocation)



1. Read through `test_app_textual.py`, and list the functionality-domain inventory according to the module-level comment partitions and test-class boundaries (the execution report must provide a "domain → start/end lines → target file" mapping table);

2. `git mv` is not usable per domain (content split); instead copy code blocks to a new file + delete from the original, domain by domain; run that domain's test cases immediately after each domain's migration;

3. Import arrangement: each new file carries its own required imports (including conftest helpers and module-level fixtures); file-level fixtures (e.g., pilot-launch helper) stay in `test_app_textual.py` or are promoted to conftest — **prefer promotion to conftest** if used by ≥2 new files (this is the only conftest appendage; helpers are relocated, not newly written);

4. `test_app_textual.py` retains: module docstring (rewritten as "generic shell behavior + pointers to each functionality-domain file"), shared baseline fixtures, and miscellaneous test cases that belong to no domain;

5. Verify at each step: run `pytest tests/test_app_textual.py tests/test_app_<domain>.py -q` and pass before proceeding to the next domain.



## IV. Test and Verification Plan



No new tests added (pure relocation). Criteria for zero behavioral change:



1. **Test-case count conservation**: the set of test cases collected across the whole repo is character-for-character identical before and after migration —

   ```powershell

   .venv\Scripts\python.exe -m pytest tests/ --collect-only -q > before.txt   # before split

   .venv\Scripts\python.exe -m pytest tests/ --collect-only -q > after.txt    # after split

   ```

   After sorting the two files, `Compare-Object` shows zero differences (changes to the module prefix of node ids are expected; when comparing, strip the path prefix and compare only the `::Class::test` tail segment and the count);

2. Verification commands (exit code 0):



```powershell

.venv\Scripts\python.exe -m pytest tests/test_app_textual.py tests/test_app_explorer.py tests/test_app_terminal.py tests/test_app_panes.py tests/test_app_find.py tests/test_app_screensaver.py tests/test_app_palette.py -q

.venv\Scripts\python.exe -m pytest tests/ -q

.venv\Scripts\python.exe -m pyright tests/

```



3. Manual verification: `git diff --stat` confirms deleted lines ≈ total lines of new files (no extra rewrites smuggled in); sample 3 migrated test cases and diff them character-for-character to confirm assertions were untouched.



## V. Risks and Rollback



- Risk R5 (master plan): missed relocation / smuggled modifications → test-case count conservation + character-for-character diff review; timing interference from sub-agents running pytest concurrently (subagent-workflow §三.3) → acceptance commands limited to this sub-plan's files, full regression deferred to wave-6.

- Rollback: single-commit revert; the original `test_app_textual.py` can be fully restored after revert.

- Registration items: if the wave-1 plan-a exemption list and the A17 README reference the scope description of `test_app_textual.py`, the master agent backfills them in wave-6 (the test file name change does not affect its semantics).
