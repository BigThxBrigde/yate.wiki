# plan-a: diagnostics package inventory derivation logic + tests (wave-1)

> Part of the master plan: [overview.md](overview.md) | wave-1, runs in parallel with plan-b (no file overlap)

## 1. Exclusive file list

Only these two files are modified; nothing else is touched:

- `yate/diagnostics.py`
- `tests/test_diagnostics.py`

## 2. Current-state evidence (file:line)

- [yate/diagnostics.py](../../yate/diagnostics.py#L18): `from importlib import
  metadata as importlib_metadata` (existing import, reused);
- [yate/diagnostics.py](../../yate/diagnostics.py#L415-L428):
  `_section_packages()` hardcodes
  `names = ["textual", "tree_sitter", "tree_sitter_python", "tree_sitter_bash"]`
  → pyperclip is missing (root cause of the issue);
- [yate/diagnostics.py](../../yate/diagnostics.py#L431-L436):
  `_package_version(name)` probes the version, returning `None` when absent
  (reused, unchanged);
- [yate/diagnostics.py](../../yate/diagnostics.py#L49-L55): coloring regexes
  `_KV_LINE_RE = r"^( +)([^ -].*?): (.+)$"` and `_LABEL_LINE_RE =
  r"^( +)(\S.*):$"` — group label lines (e.g. `  core:`) match the latter,
  detail kv lines match the former; the format is compatible;
- [yate/diagnostics.py](../../yate/diagnostics.py#L87-L93): `format_report`
  best-effort mechanism — a single-section exception degrades to a
  `<probe failed: ...>` line;
- Measured (worktree sandbox): `importlib.metadata.requires("yate")` returns 13
  Requires-Dist entries, extras carry the `; extra == 'x'` marker;
  `version("tree-sitter")` resolves via the canonical name to `0.25.2`; for a
  dist with no Requires-Dist, `requires()` returns `None`.

## 3. Concrete changes

### 3.1 Add two module-level regexes and one skip set (placed after `_LABEL_LINE_RE`, near `_SECTION_TITLE_RE`)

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

### 3.2 Rewrite `_section_packages()` (replaces lines 415-428 entirely)

The signature is unchanged (`() -> list[str]`); the data flow:
`requires("yate")` → parse entry by entry (name + extra group) → aggregate by
group (`dict[str, dict[str, str]]`, deduped within a group by canonical name)
→ core always first, extra groups sorted by name, members sorted by name within
a group → label lines + kv lines (name width aligned globally).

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

- `requires()` raises `PackageNotFoundError` (a weird install with no yate
  dist-info) → propagates upward and is degraded by `format_report` into a
  `<probe failed: ...>` line rather than blowing up the whole report;
- `requires()` returns `None` (should not happen in theory) or no group remains
  to display after filtering → an empty inventory, and the section renders
  `(none)`;
- The `dev` / `build` extra groups are filtered according to `_SKIPPED_EXTRAS`
  (a display policy — membership is still derived automatically); the three
  tree-sitter packages are declared by the ts extra and show up as usual — even
  if a given environment only installed the dev extra, the members declared by
  the ts group are in the inventory (showing their install status);
- No dedup across groups: tree-sitter belongs to both dev and ts and gets one
  line in the ts group (the dev group is filtered out wholesale, so there is no
  duplicate line);
- The display name uses the spelling form from Requires-Dist (e.g. the hyphenated
  form `tree-sitter-python`).

## 4. New test cases (all three elements present)

Test file: `tests/test_diagnostics.py` (reusing the existing patch style:
`patch("yate.diagnostics.importlib_metadata.requires", ...)` /
`patch("yate.diagnostics.importlib_metadata.version", ...)` — the module object
is shared, so both call sites take effect in sync).

### T1 `test_packages_section_derives_core_dependencies_from_metadata`

- **Verification target**: driven by real metadata (pyproject as the single
  source of truth), core dependencies are complete (the issue's main complaint:
  pyperclip is no longer missing).
- **Preconditions**: worktree sandbox (yate installed editable, dist-info carries
  Requires-Dist); no fixture needed.
- **Action**: `lines = diagnostics._section_packages()`.
- **Assertions**:
  - `"  core:" in lines`;
  - within the core group slice there are detail lines for `pyperclip` and
    `textual` (the name appears in the line, and the line contains a `": "`
    separator);
  - neither line's value is `"not installed"` (core dependencies are necessarily
    installed alongside yate).

### T2 `test_packages_section_lists_declared_feature_extras_and_skips_tooling`

- **Verification target**: feature extras are grouped automatically (the core
  promise of automatic sync); dev / build toolchain extras are filtered per
  policy.
- **Preconditions**: same as T1.
- **Action**: `lines = diagnostics._section_packages()`; parse the declared set
  of extra names out of `importlib.metadata.requires("yate")`.
- **Assertions**:
  - for every declared extra name `e` that is not in `_SKIPPED_EXTRAS`,
    `f"  {e}:" in lines` (with the current pyproject, that is the `ts` group
    appearing);
  - the `  dev:` and `  build:` label lines do not exist;
  - `pyright` / `pytest` / `pyinstaller` / `pillow` do not appear in any line;
  - the core label line index is lower than every extra label line index (core
    is always first);
  - `tree-sitter` appears within the ts group slice.

### T3 `test_packages_section_parses_controlled_requirements`

- **Verification target**: determinism of the parsing logic — extra grouping,
  in-group dedup, canonical name keys, display names preserving their written
  form, `not installed` degradation, and skip-set filtering.
- **Preconditions**: patch `yate.diagnostics.importlib_metadata.requires` to
  return:

  ```python
  [
      "textual>=8.0",
      "pyperclip>=1.8.2; extra == 'ts'",
      "pyperclip>=1.8.2; extra == 'ts'",  # duplicate within group -> deduped to 1 line
      "Foo_Bar>=1.0; extra == 'ts'",      # canonical name foo-bar, display name preserved
      "pyright>=1.1.400; extra == 'dev'", # skip-set member -> not displayed
  ]
  ```

  patch `yate.diagnostics.importlib_metadata.version` with a plain-function
  `side_effect`: returns `"9.9"` for `Foo_Bar`, and raises
  `importlib.metadata.PackageNotFoundError` for any other name.
- **Action**: `lines = diagnostics._section_packages()`; group into slices by
  label line.
- **Assertions**:
  - the `core` group has exactly 1 textual line;
  - the `ts` group has exactly 2: pyperclip (`not installed`) and
    `Foo_Bar : 9.9` (the display name preserves the case/underscore spelling);
  - the `dev` group is not rendered, and `pyright` does not appear in any line;
  - detail lines are indented 4 spaces, label lines 2 spaces (the form that the
    coloring regexes match).

### T4 `test_packages_section_without_requires_metadata_is_empty`

- **Verification target**: the boundary where `requires()` returns `None` → an
  empty inventory (the section renders `(none)`).
- **Preconditions**: patch `requires` to return `None`.
- **Action / assertions**: `diagnostics._section_packages() == []`.

### T6 `test_packages_section_without_core_requirements_renders_extras_only` (added in review round 1)

- **Verification target**: when every requirement carries an extra marker (the
  core group is empty), there is no `KeyError: 'core'` and no empty core label
  is rendered (regression guard for the major defect found in review round 1).
- **Preconditions**: patch `requires` to return two entries that only carry
  `extra == 'ts'`; patch `version` to always raise `PackageNotFoundError`.
- **Action**: `lines = diagnostics._section_packages()`.
- **Assertions**: `lines` is non-empty; `"  core:" not in lines`; the groups are
  exactly `["ts"]` and all lines contain `not installed`.

### T5 existing `test_missing_packages_are_reported_as_not_installed` (unchanged, regression)

- **Verification target**: after patching `version` to always raise, the report
  still contains `not installed` (degradation semantics), and the new derivation
  logic does not blow up under that patch (`requires` is not patched → real
  metadata is parsed as usual).

## 5. Verification plan

| Target | Command | Pass criteria |
|---|---|---|
| New cases + existing regressions | `.venv\Scripts\python.exe -m pytest tests/test_diagnostics.py -q` | exit code 0, all green |
| End-to-end check | `.venv\Scripts\python.exe -m yate --diag` | the `[packages]` section contains the `core:` label and a pyperclip line |
| Architecture guard | `python -m pytest tests/test_architecture.py -q` | 22 passed |

Parts that cannot be automated: none (group rendering is plain text and can be
asserted directly).

## 6. Risks and rollback

- Coloring regex conflict: the T3 indentation-form assertion is the guard;
  rollback = revert the changes in this file;
- Controlled-test patch leakage: everything is restored automatically via the
  `patch` context manager (the same mechanism used by existing tests).
