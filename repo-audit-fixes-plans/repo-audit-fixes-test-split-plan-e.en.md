# Sub-plan plan-l: Giant test file split (A7)

> Belongs to wave: **wave-5** (no file overlap with ci-plan-e, can run in parallel; executed by sub-agent).

> Executor: **sub-agent** (only `tests/`).

> Source: review A7.

## I. Input

- `tests/test_app_textual.py` measures **5222 lines** (205.76 KB), three times the runner-up `test_vim_keymap.py` (1663 lines); the same file is highly partitioned by functional domain (explorer / terminal / panes / find / screensaver / palette, etc.);

- The repo already has a split precedent: editor-split (`yate/editor.py` 1425→882) proves the path is viable;

- The split is **pure move + import adjustment**, with zero behavioral change; conftest helpers (`wait_until` / `make_key_ui`, etc., `tests/conftest.py:66-124`) are reused directly.

## II. Exclusive file list

1. `tests/test_app_textual.py` (slimmed into a shell: shared fixtures / pilot scaffolding + retained generic shell-behavior cases)

2. New: `tests/test_app_explorer.py`, `tests/test_app_terminal.py`, `tests/test_app_panes.py`, `tests/test_app_find.py`, `tests/test_app_screensaver.py`, `tests/test_app_palette.py` (functional domains follow the actual partitions; the sub-agent trims along class/block boundaries, targeting ≤1200 lines per file)

3. Untouched: `tests/conftest.py` (helpers modified zero, only reused via import)

## III. Execution steps (iron rule: pure move)

1. Read through `test_app_textual.py`, list the functional domain inventory according to module-level comment partitions and test-class boundaries (the execution report gives a "domain → start/end lines → target file" mapping table);

2. `git mv` is unavailable per domain (content split), so copy code blocks to new files + delete from the original, domain by domain; run that domain's cases immediately after each domain's migration;

3. Import placement: each new file carries its own required imports (including conftest helpers and module-level fixtures); file-level fixtures (e.g. pilot launch helpers) stay in `test_app_textual.py` or are promoted to conftest—**prefer promoting to conftest** if used by ≥2 new files (this is the only conftest addition; the helper is moved, not newly written);

4. `test_app_textual.py` keeps: the module docstring (rewritten as "generic shell behavior + pointers to each functional domain file"), shared baseline fixtures, and stray cases not belonging to any domain;

5. Per-step verification: `pytest tests/test_app_textual.py tests/test_app_<domain>.py -q` passes before proceeding to the next domain.

## IV. Testing and verification plan

No new tests added (pure move). Criteria for zero behavioral change:

1. **Test count conservation**: the set of test cases collected across the whole repo is identical word-for-word before and after migration—

   ```powershell

   .venv\Scripts\python.exe -m pytest tests/ --collect-only -q > before.txt   # before split

   .venv\Scripts\python.exe -m pytest tests/ --collect-only -q > after.txt    # after split

   ```

   After sorting the two files, `Compare-Object` shows zero differences (module-prefix changes on node ids are expected; when comparing, strip the path prefix and compare only the `::Class::test` tail segment and the count);

2. Verification commands (exit code 0):

```powershell

.venv\Scripts\python.exe -m pytest tests/test_app_textual.py tests/test_app_explorer.py tests/test_app_terminal.py tests/test_app_panes.py tests/test_app_find.py tests/test_app_screensaver.py tests/test_app_palette.py -q

.venv\Scripts\python.exe -m pytest tests/ -q

.venv\Scripts\python.exe -m pyright tests/

```

1. Manual verification: `git diff --stat` confirms deleted lines ≈ total lines of new files (no hidden rewrites); spot-check 3 migrated cases with word-for-word diff to confirm assertions are untouched.

## V. Risks and rollback

- Risk R5 (master plan): missed move / hidden modification → test-count conservation + word-for-word diff review; timing interference when the sub-agent runs pytest concurrently (subagent-workflow §三.3) → acceptance commands limited to this sub-plan's files, full regression deferred to wave-6.

- Rollback: single-commit revert; the original `test_app_textual.py` can be fully restored after revert.

- Registration item: if the wave-1 plan-a exemption list and A17 README reference the scope description of `test_app_textual.py`, the main agent backfills it in wave-6 (the test file name change does not affect its semantics).
