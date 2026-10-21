# plan-a: diagnostics package inventory derivation logic + tests (wave-1)

> **Implementation status**: ✅ Implemented — 2026-10-05 full cross-check: document self-description is consistent with code artifacts.

## I. Exclusive file list

Only the following two files are modified; no other files are touched:

- `yate/diagnostics.py`

- `tests/test_diagnostics.py`

## II. Current-state evidence (file:line)

- ](../../../yate/diagnostics.py#L18)：`from importlib import

  metadata as importlib_metadata` (existing import, reused);

- ](../../../yate/diagnostics.py#L415-L428)：

  `_section_packages()` hardcodes

  `names = ["textual", "tree_sitter", "tree_sitter_python", "tree_sitter_bash"]`

  → pyperclip missing (root cause of issue);

- ](../../../yate/diagnostics.py#L431-L436)：

  `_package_version(name)` probes the version, returns `None` when missing (reused, not changed);

- ](../../../yate/diagnostics.py#L49-L55)：coloring regexes

  `_KV_LINE_RE = r"^( +)([^ -].*?): (.+)$"` and `_LABEL_LINE_RE =

  r"^( +)(\S.*):$"` — grouped label lines (e.g. `core:`) match the latter, detail kv lines match

  the former; format compatible;

- ](../../../yate/diagnostics.py#L87-L93)：`format_report`

  best-effort mechanism — a single section exception degrades to a `<probe failed: ...>` line;

- Measured (worktree sandbox): `importlib.metadata.requires("yate")` returns 13

  Requires-Dist entries, extras carry the `; extra == 'x'` marker; `version("tree-sitter")`

  matches the canonical name `0.25.2`; a dist with no Requires-Dist has `requires()` return `None`.

## III. Specific changes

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

### 3.2 Rewrite `_section_packages()` (replace the entire 415-428 line block)

Signature unchanged (`() -> list[str]`), data flow:

`requires("yate")` → parse each entry (name + extra group) → aggregate by group

(`dict[str, dict[str, str]]`, dedupe within group by canonical name) → core always first, extra groups sorted by

name, within-group sorted by name → label line + kv line (name width aligned globally).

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

- `requires()` raises `PackageNotFoundError` (a bizarre install without yate dist-info) →

  propagates upward, degraded by `format_report` to a `<probe failed: ...>` line, does not crash the whole report;

- `requires()` returns `None` (theoretically should not happen) or, after filtering, there are no groups to display → empty list,

  section renders `(none)`;

- `dev` / `build` extra groups are filtered per `_SKIPPED_EXTRAS` (display strategy, membership still

  derived automatically); the three tree-sitter packages are declared by the ts extra and display normally — even if some environment

  installed only the dev extra, members declared by the ts group still appear in the inventory (displaying install status);

- No cross-group deduplication: tree-sitter belongs to both dev and ts, shows one line in the ts group (the dev group is filtered as a whole, no duplicate lines);

- Display name uses the written form from Requires-Dist (e.g. the hyphenated form `tree-sitter-python`).

## IV. New test cases (all three elements present)

Test file: `tests/test_diagnostics.py` (reusing the existing patch style:

`patch("yate.diagnostics.importlib_metadata.requires", ...)` /

`patch("yate.diagnostics.importlib_metadata.version", ...)`, the module object is shared,

both call sites take effect synchronously).

### T1 `test_packages_section_derives_core_dependencies_from_metadata`

- **Verification goal**: real-metadata-driven (pyproject single source of truth), core dependencies complete

  (issue main complaint: pyperclip no longer missing).

- **Precondition**: worktree sandbox (yate editable install, dist-info carries Requires-Dist);

  no fixture needed.

- **Action**: `lines = diagnostics._section_packages()`.

- **Assertions**:

  - `"  core:" in lines`;

  - within the core group slice there exist detail lines for `pyperclip` and `textual` (name in line, line contains

    `": "` separator);

  - neither line's value is `"not installed"` (core dependencies necessarily install with yate).

### T2 `test_packages_section_lists_declared_feature_extras_and_skips_tooling`

- **Verification goal**: feature extras auto-group (the core promise of automatic sync); dev / build

  toolchain extras are filtered by policy.

- **Precondition**: same as T1.

- **Action**: `lines = diagnostics._section_packages()`; parse the declared extra-name set from

  `importlib.metadata.requires("yate")`.

- **Assertions**:

  - for each declared extra name `e` not in `_SKIPPED_EXTRAS`, `f"  {e}:" in

    lines` (current pyproject → the `ts` group appears);

  - the `dev:` and `build:` label lines do not exist;

  - `pyright` / `pytest` / `pyinstaller` / `pillow` do not appear in any line;

  - the core label-line index is less than all extra label-line indexes (core always first);

  - `tree-sitter` appears within the ts group slice.

### T3 `test_packages_section_parses_controlled_requirements`

- **Verification goal**: determinism of the parsing logic — extra grouping, within-group dedupe, canonical-name keys,

  display name preserves written form, not-installed degradation, skip-set filtering.

- **Precondition**: patch `yate.diagnostics.importlib_metadata.requires` to return:

  ```python

  [

      "textual>=8.0",

      "pyperclip>=1.8.2; extra == 'ts'",

      "pyperclip>=1.8.2; extra == 'ts'",  # intra-group duplicate → dedupe to 1 line

      "Foo_Bar>=1.0; extra == 'ts'",      # canonical name foo-bar, display name preserved

      "pyright>=1.1.400; extra == 'dev'", # skip-set member → not displayed

  ]

  ```

  patch `yate.diagnostics.importlib_metadata.version` with a plain function

  `side_effect`: `Foo_Bar` returns `"9.9"`, all other names raise

  `importlib.metadata.PackageNotFoundError`.

- **Action**: `lines = diagnostics._section_packages()`; slice and group by label lines.

- **Assertions**:

  - `core` group has exactly 1 textual line;

  - `ts` group has exactly 2: pyperclip (not installed) and `Foo_Bar : 9.9`

    (display name preserves case/underscore written form);

  - `dev` group not rendered, `pyright` does not appear in any line;

  - detail lines indented 4 spaces, label lines indented 2 spaces (form matching the coloring regex).

### T4 `test_packages_section_without_requires_metadata_is_empty`

- **Verification goal**: boundary where `requires()` returns `None` → empty list (section renders `(none)`).

- **Precondition**: patch `requires` to return `None`.

- **Action / Assertion**: `diagnostics._section_packages() == []`.

### T6 `test_packages_section_without_core_requirements_renders_extras_only` (audit round 1 addition)

- **Verification goal**: when all entries carry an extra marker (core group empty), do not raise `KeyError: 'core'`,

  do not render an empty core label (regression guard for the review-round-1 major defect).

- **Precondition**: patch `requires` to return only the two entries with `extra == 'ts'`; patch

  `version` to always raise `PackageNotFoundError`.

- **Action**: `lines = diagnostics._section_packages()`.

- **Assertions**: `lines` is non-empty; `"  core:" not in lines`; groups are exactly `["ts"]` and

  all lines contain `not installed`.

### T5 existing `test_missing_packages_are_reported_as_not_installed` (unchanged, regression)

- **Verification goal**: after patching `version` to always raise, the report still contains `not installed` (degradation semantics),

  and the new derivation logic does not crash under this patch (`requires` not patched → real metadata parses normally).

## V. Verification plan

| Goal | Command | Pass criterion |
|---|---|---|
| New cases + existing regression | `.venv\Scripts\python.exe -m pytest tests/test_diagnostics.py -q` | Exit code 0, all green |
| End-to-end check | `.venv\Scripts\python.exe -m yate --diag` | `[packages]` section contains `core:` label and pyperclip line |
| Architecture guard | `python -m pytest tests/test_architecture.py -q` | 22 passed |

Parts that cannot be automated: none (group rendering is plain text, directly assertable).

## VI. Risk and rollback

- Coloring regex conflict: T3 asserts indentation form as guard; rollback = revert changes to this file;

- Controlled test patch leakage: all restored automatically via the `patch` context manager (same mechanism as existing tests).
