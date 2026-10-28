# plan-f: `tools/` Toolchain Fixes

- Wave: wave-4 (depends on the acceptance of the first three waves)

- Coverage: W-14 / W-15 / W-16 / W-17 / W-18 / S-15 / S-16

- Exclusive file list:

  - `tools/pack/wiki.py`

  - `tools/lint_lua.py`

  - `tools/yxp/cli.py`

  - `tools/smoke_test/report.py`

  - `tools/smoke_test/scenarios/regression.py`

  - `tools/release/cli.py`

  - `tools/changelog/translations.py`

  - `tools/changelog/cli.py`

  - `tests/test_pack_wiki.py`

  - `tests/test_lua_lint.py`

  - `tests/test_tools_yxp.py`

  - `tests/test_smoke_tool.py`

  - `tests/test_release_tool.py`

  - `tests/test_changelog_tool.py`

- Only the files above may be modified; no other files may be touched.

## I. Input Facts (verified against source)

- W-14: [wiki.py](../../tools/pack/wiki.py) lines 1534-1539 only record

  `digests[page.zh_target]`; line 1615 `recorded = set(manifest)` only contains

  `*.zh.md`; line 1649 filters the manifest by zh keys.

- W-15: [lint_lua.py](../../tools/lint_lua.py) line 248 `read_text`'s universal

  newline normalizes CRLF to LF, so line 173 `"\r" in source` never matches CRLF.

- W-16: [yxp/cli.py](../../tools/yxp/cli.py) lines 261-266 `--force` unconditionally

  `shutil.rmtree(target)`.

- W-17: [report.py](../../tools/smoke_test/report.py) line 223

  `passed = sum(1 for r in group if r.fail_count == 0)` does not check `r.error`.

- W-18: [regression.py](../../tools/smoke_test/scenarios/regression.py) line 24

  `_SETTLE_S = 0.3`, lines 262/266/279/284/299 depend on real sleeps.

- S-15: [release/cli.py](../../tools/release/cli.py) lines 278-284 snapshot uses

  `read_text`, lines 361-368 rollback uses `write_text`.

- S-16: [translations.py](../../tools/changelog/translations.py) line 44

  `json.loads` has no fallback; [changelog/cli.py](../../tools/changelog/cli.py) lines 147

  and 278 call it directly.

## II. Step-by-Step Changes

### Step F1: W-14 Orphan English Page Cleanup

**File**: `tools/pack/wiki.py`

Add a local comprehension before line 1615 in `run()` (without changing the manifest schema):

```python

    recorded = set(manifest) | {

        key[: -len(_ZH_SUFFIX)] + _EN_SUFFIX

        for key in manifest

        if key.endswith(_ZH_SUFFIX)

    }

```

Delete the original standalone `recorded = set(manifest)` line. The manifest keys

still only write the zh target, so `prune_orphan_pages`'s `recorded` whitelist

therefore also includes the corresponding en target.

### Step F2: W-15 CRLF Detection

**File**: `tools/lint_lua.py`

Change `check_paths` lines 247-251 to:

```python

            try:

                with path.open(encoding="utf-8", newline="") as handle:

                    source = handle.read()

            except OSError as exc:

                issues.append(Issue(path, 1, "read", str(exc)))

                continue

```

### Step F3: W-16 `--force` Removes Only Scaffold

**File**: `tools/yxp/cli.py`

Change `create_scaffold` lines 261-266 to:

```python

    if target.exists():

        if not force:

            raise yxp.YxpError(

                f"{target} already exists (use --force to replace)"

            )

        if not target.is_dir():

            raise yxp.YxpError(

                f"refusing to remove {target}: not a directory"

            )

        try:

            metadata = read_source_metadata(target)

        except yxp.YxpError as exc:

            raise yxp.YxpError(

                f"refusing to remove {target}: not an extension scaffold "

                f"({exc})"

            ) from exc

        if metadata.get("name") != name:

            raise yxp.YxpError(

                f"refusing to remove {target}: scaffold metadata names "

                f"{metadata.get('name')!r}, not {name!r}"

            )

        shutil.rmtree(target)

```

Update the docstring in sync: "With *force* an existing **scaffold** directory of the same

name is removed" is already an accurate description and may be kept.

### Step F4: W-17 Crashed Scenarios Not Counted as Passed

**File**: `tools/smoke_test/report.py`

Change line 223 to:

```python

        passed = sum(

            1 for r in group if r.fail_count == 0 and r.error is None

        )

```

### Step F5: W-18 Remove Fixed Sleeps

**File**: `tools/smoke_test/scenarios/regression.py`

1. Remove the `_SETTLE_S` constant and its corresponding header comment, replacing them with one line:

   "Background work is awaited through ``wait_until``; no wall-clock sleep is

   used as a synchronization primitive."

2. In `_regress_completion_popup_keys` (lines 251-311):

   - Delete line 262 `await pilot.pause(_SETTLE_S)`;

   - Delete line 266 `await pilot.pause(_SETTLE_S)`;

   - Delete line 279, and after `type_text(pilot, "n")` use

     `await wait_until(pilot, lambda: popup.prefix == "prin")` (line 282 already exists);

   - Delete line 284;

   - Delete line 299.

   - After `await type_text(pilot, "pri")` (line 261) add

     `await wait_until(pilot, lambda: popup.is_open)`, to ensure the auto-debounced query has landed;

     add the same wait after the second `type_text(pilot, "pri")` on line 295.

3. For all other usage sites (lines 262/266/279/284/299), keep the key—wait—assert order, and do not add

   any real sleeps.

### Step F6: S-15 Byte-Level Snapshot and Rollback

**File**: `tools/release/cli.py`

```python

def _snapshot_texts(repo: Path, files: Sequence[str]) -> dict[str, bytes | None]:

    snapshots: dict[str, bytes | None] = {}

    for rel in files:

        path = repo / rel

        snapshots[rel] = path.read_bytes() if path.exists() else None

    return snapshots

```

Change the `snapshots` parameter type of `_abort_with_rollback` to `dict[str, bytes | None]`,

and change the rollback write-back to `path.write_bytes(data)` (renaming the variable from `text` to `data`).

### Step F7: S-16 Override File JSON Syntax Error

**File**: `tools/changelog/translations.py`

Add a new exception:

```python

class OverrideFileError(Exception):

    """The hand-maintained override file could not be parsed."""

```

Change `load_overrides`'s `loaded: object = json.loads(text)` to:

```python

    try:

        loaded: object = json.loads(text)

    except json.JSONDecodeError as exc:

        raise OverrideFileError(f"{path}: invalid JSON ({exc})") from exc

```

**File**: `tools/changelog/cli.py`

Wrap the two call sites (line 147, line 278):

```python

    try:

        overrides = translations.load_overrides(overrides_path)

    except translations.OverrideFileError as exc:

        print(f"error: {exc}")

        return 1

```

## III. New/Modified Tests

### `tests/test_pack_wiki.py`

1. Extend the existing `test_prune_removes_only_pages_recorded_in_the_manifest`:

   After the second `run()`, append

   `assert not (target / "orphan.en.md").exists()`.

2. `test_prune_keeps_a_user_written_english_page`

   - Setup: hand-write `target / "manual-note.en.md"` (not in the manifest).

   - Action: `wiki.run(target, None, repo_root=repo)`

   - Assert: the file still exists.

### `tests/test_lua_lint.py`

1. `test_crlf_file_is_reported`

   - Setup: `path.write_bytes(b"local x = 1\r\n")`

   - Action: `lint_lua.check_paths([path], set(), lambda source, name: None)`

   - Assert: the rule set contains `"crlf"`.

### `tests/test_tools_yxp.py`

1. Modify the existing `test_create_force_replaces_existing_dir`:

   - First `main(["--create", "my_ext", "--dir", tmp])` to generate the scaffold;

   - Then `main(["--create", "my_ext", "--dir", tmp, "--force"])`;

   - Assert exit code 0 and that `manifest` exists.

2. `test_create_force_refuses_a_non_scaffold_directory`

   - Setup: `(tmp / "my_ext").mkdir()` and write `precious.txt`.

   - Action: `main(["--create", "my_ext", "--dir", tmp, "--force"])`

   - Assert: exit code 1; `precious.txt` still exists.

3. `test_create_force_refuses_a_scaffold_with_a_different_name`

   - First generate `other`, rename the directory to `my_ext`; then `--create my_ext --force`.

   - Assert: exit code 1, directory preserved.

### `tests/test_smoke_tool.py`

1. `test_group_table_counts_an_errored_scenario_as_not_passed`

   - Setup: `ScenarioResult("boom", tags=("edit",), error="TimeoutError: x")`

   - Action: `reporter.results([errored])`

   - Assert: output contains `"0/1 scenarios"`, not `"1/1 scenarios"`.

### `tests/test_release_tool.py`

1. `test_snapshot_texts_preserves_bytes`

   - Setup: `path.write_bytes(b"a\r\nb\n")`

   - Assert: `cli._snapshot_texts(tmp_path, ["f"]) == {"f": b"a\r\nb\n"}`.

### `tests/test_changelog_tool.py`

1. `test_load_overrides_reports_invalid_json`

   - Setup: `path.write_text("{broken", encoding="utf-8")`

   - Assert: `pytest.raises(translations.OverrideFileError, match="invalid JSON")`.

2. `test_generate_returns_one_for_an_invalid_override_file`

   - Use the `cli_repo` / `stub_gitdata` fixture, and write invalid JSON into the overrides file.

   - Assert: `cli.generate(cli_repo, overrides_path=bad_path) == 1`;

     `capsys`'s out contains `"error:"`.

### Smoke Test (W-18 verification)

```powershell

.venv\Scripts\python.exe -m tools.smoke_test run --scenario regress_completion_popup_keys --jobs 1

```

## IV. Acceptance Commands

```powershell

.venv\Scripts\python.exe -m pytest tests/test_pack_wiki.py tests/test_lua_lint.py tests/test_tools_yxp.py tests/test_smoke_tool.py tests/test_release_tool.py tests/test_changelog_tool.py -q

.venv\Scripts\python.exe -m pyright tools/pack/wiki.py tools/lint_lua.py tools/yxp/cli.py tools/smoke_test/report.py tools/smoke_test/scenarios/regression.py tools/release/cli.py tools/changelog tests/test_pack_wiki.py tests/test_lua_lint.py tests/test_tools_yxp.py tests/test_smoke_tool.py tests/test_release_tool.py tests/test_changelog_tool.py

.venv\Scripts\python.exe -m tools.smoke_test run --scenario regress_completion_popup_keys --jobs 1

```

Pass criterion: all three commands exit with code 0.

## V. Risks and Rollback

- W-14's en-name derivation depends on the `*.zh.md` suffix convention; `Home*` / `_Sidebar*`

  are still intercepted by the `protected` set.

- W-16's behavior tightening makes "bare directory + --force" go from success to failure, which is

  an intended safety fix; the existing tests are rewritten in sync.

- W-18 replaces fixed sleeps with state waits; if a scenario itself depends on a debounce delay, it

  will time out rather than flake; a timeout means the assertion needs changing, and going back to

  sleeps is forbidden.

- S-15's snapshot type change only affects the release rollback path; the release tests cover both

  newly created file and existing file rollbacks.

- Rollback: this sub-plan is committed separately.
