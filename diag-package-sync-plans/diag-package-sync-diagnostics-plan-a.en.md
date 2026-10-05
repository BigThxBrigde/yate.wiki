# plan-a: diagnostics package manifest derivation logic + tests (wave-1)



> **Implementation status**: ✅ Implemented —— 2026-10-05 full cross-check: the document's self-description matches the code artifacts.



## I. Exclusive file manifest



Only modify the following two files; do not touch any other files:



- `yate/diagnostics.py`

- `tests/test_diagnostics.py`



## II. Current-state evidence (file:line)



- ](../../../yate/diagnostics.py#L18): `from importlib import metadata as importlib_metadata` (existing import, reused);

- ](../../../yate/diagnostics.py#L415-L428): `_section_packages()` hardcodes `names = ["textual", "tree_sitter", "tree_sitter_python", "tree_sitter_bash"]` → pyperclip missing (root cause of issue);

- ](../../../yate/diagnostics.py#L431-L436): `_package_version(name)` probes version, returns `None` when missing (reused, not changed);

- ](../../../yate/diagnostics.py#L49-L55): coloring regex `_KV_LINE_RE = r"^( +)([^ -].*?): (.+)$"` and `_LABEL_LINE_RE = r"^( +)(\S.*):$"` —— grouped label lines (e.g. `  core:`) match the latter, detail kv lines match the former; format-compatible;

- ](../../../yate/diagnostics.py#L87-L93): `format_report` best-effort mechanism — a single section's exception is downgraded to a `<probe failed: ...>` line;

- Empirical (worktree sandbox): `importlib.metadata.requires("yate")` returns 13 `Requires-Dist` entries, extras carry `; extra == 'x'` markers; `version("tree-sitter")` resolves the canonical name to `0.25.2`; a dist with no Requires-Dist returns `None` from `requires()`.



## III. Specific changes



### 3.1 Add two module-level regexes and a skip set (place after `_LABEL_LINE_RE`, near `_SECTION_TITLE_RE`)



```python

#: Distribution name at the start of a Requires-Dist string.

_REQ_DIST_RE: re.Pattern[str] = re.compile(r"^\s*([A-Za-z0-9][A-Za-z0-9._-]*)")



#: Extra group inside a requirement marker (``; extra == 'ts'``).

_REQ_EXTRA_RE: re.Pattern[str] = re.compile(r"\bextra\s*==\s*['\"]([^'\"]+)['\"]")



#: Tooling extras kept out of the diagnostics inventory: their members are

#: development / build machinery, not runtime packages (user decision on

#: issue IKJJFI). Membership still comes from metadata -- only the display

#: of these extra groups is filtered.

_SKIPPED_EXTRAS: frozenset[str] = frozenset({"dev", "build"})

```



### 3.2 Rewrite `_section_packages()` (replace lines 415-428 in full)



Signature unchanged (`() -> list[str]`); data flow: `requires("yate")` → parse each entry (name + extra group) → aggregate by group (`dict[str, dict[str, str]]`, dedupe within group by canonical name) → core always first, extra groups sorted by name, members within group sorted by name → label line + kv line (name width aligned globally).



```python

def _section_packages() -> list[str]:

    """Derive the package inventory from yate's own dist metadata.



    Single source of truth (issue IKJJFI): hatchling bakes pyproject.toml's

    dependencies and extras into the installed dist-info (Requires-Dist

    headers), so the report always matches what was declared at build time

    -- no hand-kept list to drift. Core requirements render under a

    ``core:`` label first, then one label per extra in name order; the

    tooling extras in :data:`_SKIPPED_EXTRAS` stay out of the report.

    """

    raw = importlib_metadata.requires("yate")

    if raw is None:

        return []

    groups: dict[str, dict[str, str]] = {}

    for req in raw:

        name_match = _REQ_DIST_RE.match(req)

        if name_match is None:

            continue  # malformed entry -- hatchling output is always valid

        name = name_match.group(1)

        marker = _REQ_EXTRA_RE.search(req)

        group = marker.group(1) if marker else "core"

        canonical = re.sub(r"[-_.]+", "-", name).lower()

        groups.setdefault(group, {})[canonical] = name

    ordered = ["core"] + sorted(

        name for name in groups if name != "core" and name not in _SKIPPED_EXTRAS

    )

    # "core" leads unconditionally but may be empty (every requirement

    # carries an extra marker); drop empty groups before rendering.

    ordered = [name for name in ordered if groups.get(name)]

    if not ordered:

        return []

    width = max(len(name) for group in ordered for name in groups[group])

    lines: list[str] = []

    for group in ordered:

        lines.append(f"  {group}:")

        for name in sorted(groups[group].values()):

            version = _package_version(name)

            display = version if version is not None else "not installed"

            lines.append(_kv(name, display, width=width))

    return lines

```



Behavior notes:



- `requires()` raises `PackageNotFoundError` (anomalous install without yate dist-info) → propagates upward and is downgraded by `format_report` to a `<probe failed: ...>` line; the whole report does not crash;

- `requires()` returns `None` (theoretically should not happen) or, after filtering, there are no groups to display → empty manifest; the section renders `(none)`;

- The `dev` / `build` extra groups are filtered out per `_SKIPPED_EXTRAS` (display policy; membership is still auto-derived); the three tree-sitter packages are declared by the ts extra and shown as usual — even if an environment only installed the dev extra, the members declared by the ts group still appear in the manifest (showing install status);

- No cross-group deduplication: tree-sitter belongs to both dev and ts, shown once under the ts group (the dev group is filtered out entirely, so no duplicate lines);

- The display name uses the written form from Requires-Dist (e.g. the hyphenated `tree-sitter-python`).



## IV. New test cases (all three elements present)



Test file: `tests/test_diagnostics.py` (reusing the existing patch style: `patch("yate.diagnostics.importlib_metadata.requires", ...)` / `patch("yate.diagnostics.importlib_metadata.version", ...)`, the module object is shared, both calls take effect in sync).



### T1 `test_packages_section_derives_core_dependencies_from_metadata`



- **Verification goal**: Driven by real metadata (pyproject single source of truth), core dependencies are complete (the issue's main complaint: pyperclip is no longer missing).

- **Precondition**: worktree sandbox (yate installed editable, dist-info carries Requires-Dist); no fixture needed.

- **Action**: `lines = diagnostics._section_packages()`.

- **Assertions**:

  - `"  core:" in lines`;

  - a detail line for `pyperclip` and `textual` exists within the core group slice (name appears in the line, line contains `": "` separator);

  - neither line's value is `"not installed"` (core dependencies must be installed along with yate).



### T2 `test_packages_section_lists_declared_feature_extras_and_skips_tooling`



- **Verification goal**: Feature extras are auto-grouped (the core promise of auto-sync); the dev / build toolchain extras are filtered by policy.

- **Precondition**: same as T1.

- **Action**: `lines = diagnostics._section_packages()`; parse the set of declared extra names from `importlib.metadata.requires("yate")`.

- **Assertions**:

  - for each declared extra name `e` not in `_SKIPPED_EXTRAS`, `f"  {e}:" in lines` (in the current pyproject the `ts` group appears);

  - the label lines `  dev:` and `  build:` do not exist;

  - `pyright` / `pytest` / `pyinstaller` / `pillow` do not appear in any line;

  - the index of the core label line is less than the index of every extra label line (core always first);

  - `tree-sitter` appears within the ts group slice.



### T3 `test_packages_section_parses_controlled_requirements`



- **Verification goal**: Determinism of the parsing logic — extra grouping, intra-group dedupe, canonical-name key, display name preserving written form, `not installed` downgrade, skip-set filtering.

- **Precondition**: patch `yate.diagnostics.importlib_metadata.requires` to return:



  ```python

  [

      "textual>=8.0",

      "pyperclip>=1.8.2; extra == 'ts'",

      "pyperclip>=1.8.2; extra == 'ts'",  # duplicate within group → dedupe to 1 line

      "Foo_Bar>=1.0; extra == 'ts'",      # canonical name foo-bar, display name preserved

      "pyright>=1.1.400; extra == 'dev'", # skip-set member → not shown

  ]

  ```



  patch `yate.diagnostics.importlib_metadata.version` as a plain function `side_effect`: `Foo_Bar` returns `"9.9"`, all other names raise `importlib.metadata.PackageNotFoundError`.

- **Action**: `lines = diagnostics._section_packages()`; slice and group by label line.

- **Assertions**:

  - the `core` group has exactly 1 textual line;

  - the `ts` group has exactly 2 entries: pyperclip (not installed) and `Foo_Bar : 9.9` (display name preserves the case/underscore written form);

  - the `dev` group is not rendered, `pyright` does not appear in any line;

  - detail lines indented 4 spaces, label lines indented 2 spaces (matching the coloring regex form).



### T4 `test_packages_section_without_requires_metadata_is_empty`



- **Verification goal**: boundary where `requires()` returns `None` → empty manifest (section renders `(none)`).

- **Precondition**: patch `requires` to return `None`.

- **Action / Assertion**: `diagnostics._section_packages() == []`.



### T6 `test_packages_section_without_core_requirements_renders_extras_only` (review round 1 addition)



- **Verification goal**: When every entry carries an extra marker (the core group is empty), no `KeyError: 'core'` is raised and no empty core label is rendered (regression guard for review round 1's major defect).

- **Precondition**: patch `requires` to return only two entries containing `extra == 'ts'`; patch `version` to always raise `PackageNotFoundError`.

- **Action**: `lines = diagnostics._section_packages()`.

- **Assertion**: `lines` is non-empty; `"  core:" not in lines`; the groups are exactly `["ts"]` and all lines contain `not installed`.



### T5 existing `test_missing_packages_are_reported_as_not_installed` (unchanged, regression)



- **Verification goal**: After patching `version` to always raise, the report still contains `not installed` (downgrade semantics), and the new derivation logic does not crash under this patch (`requires` is unpatched → real metadata is parsed as usual).



## V. Verification plan



| Goal | Command | Pass criterion |
|---|---|---|
| New cases + existing regression | `.venv\Scripts\python.exe -m pytest tests/test_diagnostics.py -q` | exit code 0, all green |
| End-to-end check | `.venv\Scripts\python.exe -m yate --diag` | the `[packages]` section contains the `core:` label and a pyperclip line |
| Architecture guard | `python -m pytest tests/test_architecture.py -q` | 22 passed |



Parts that cannot be automated: none (group rendering is plain text and can be asserted directly).



## VI. Risks and rollback



- Coloring-regex conflict: T3's assertion of the indentation form serves as the guard; rollback = revert this file's changes;

- Controlled-test patch leakage: all are auto-restored via the `patch` context manager (same mechanism as existing tests).
