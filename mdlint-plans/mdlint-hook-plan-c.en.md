# mdlint git hook + dependencies (plan_c)

**Wave**: wave-1 (parallel with plan_a)

## I. Input

- `python -m tools.mdlint` CLI produced by plan_a;

- The repo has no `.pre-commit-config.yaml`, no `.githooks/`, no existing lint config;

- `[project.optional-dependencies] dev` in `pyproject.toml` needs to add `pymarkdownlnt`.

## II. Exclusive file list

**New**:

| File | Responsibility |
|---|---|
| `.githooks/pre-commit` | Repository-provided pre-commit hook script |

**Modified**:

| File | Change |
|---|---|
| `pyproject.toml` | `[project.optional-dependencies] dev` adds `"pymarkdownlnt>=0.9.41,<1.0"` |

**New tests**:

| File | Number of cases |
|---|---|
| `tests/test_githook.py` | ~6 |

**Not touched**: `yate/`, `tools/mdlint/`, `tools/pack/`, `tools/translate/`.

## III. git hook design

### 3.1 Script content (`.githooks/pre-commit`)

```bash

#!/usr/bin/env bash

# Pre-commit hook: lint staged Markdown files.

# Enable: git config core.hooksPath .githooks

# Bypass: git commit --no-verify



set -euo pipefail



# Collect staged Markdown files (Added/Copied/Modified only).

FILES=$(git diff --cached --name-only --diff-filter=ACM | grep -E '\.md$' || true)

if [ -z "$FILES" ]; then

    exit 0

fi



# Determine language per file and lint.

EXIT=0

for f in $FILES; do

    case "$f" in

        *.zh.md|yate/docs/*.zh.md)

            LANG="zh"

            ;;

        *.en.md|yate/docs/*.en.md|README.md|CHANGELOG.md)

            LANG="en"

            ;;

        .trae/*)

            LANG="zh"

            ;;

        *)

            LANG="en"

            ;;

    esac



    # Fix pass: auto-fix what is fixable.

    python -m tools.mdlint --fix --lang "$LANG" --quiet "$f" || true



    # Re-stage if the file was modified by fix.

    git add "$f"



    # Check pass: any remaining violations?

    if ! python -m tools.mdlint --check --lang "$LANG" --quiet "$f"; then

        echo "mdlint: $f has remaining violations (lang=$LANG)" >&2

        EXIT=1

    fi

done



exit $EXIT

```

**Note**: This script is in bash. Git for Windows ships with bash on Windows.

If a PowerShell version is needed, `.githooks/pre-commit.ps1` can be added later, but the first release only ships bash (for cross-platform consistency).

### 3.2 Language determination rules

| Path pattern | Language |
|---|---|
| `*.zh.md` | zh |
| `*.en.md` | en |
| `.trae/**/*.md` | zh (repository-internal docs are primarily in Chinese) |
| `README.md` | en |
| `CHANGELOG.md` | en |
| other `*.md` | en (default) |

### 3.3 Enablement

```powershell

git config core.hooksPath .githooks

```

**Idempotency**: Re-running does not error (git config overwrites).

### 3.4 Bypass

```powershell

git commit --no-verify -m "message"

```

### 3.5 Pure documentation commits

Pure Markdown documentation commits **will** go through hook lint. This is expected behavior — ensuring Markdown committed to the repo is always compliant. For urgent commits, bypass with `--no-verify`.

## IV. `pyproject.toml` modification

At the end of the `[project.optional-dependencies] dev` list (L24-54), add:

```toml

    "pymarkdownlnt>=0.9.41,<1.0",

```

Position: L53 (after `"lupa>=2.0",`).

## V. Test cases

### 5.1 `tests/test_githook.py`

| Case | Precondition | Action | Assertion |
|---|---|---|---|
| `test_githook_file_exists_and_executable` | - | `Path(".githooks/pre-commit").exists()` | `True` |
| `test_githook_filters_md_files_only` | Simulate `git diff --cached` output containing `.py` and `.md` | hook script logic | Only `.md` files are processed |
| `test_githook_lang_routing_zh` | Filename `foo.zh.md` | language determination logic | `lang == "zh"` |
| `test_githook_lang_routing_en` | Filename `README.md` | language determination logic | `lang == "en"` |
| `test_githook_lang_routing_trae` | Filename `.trae/documents/plan.md` | language determination logic | `lang == "zh"` |
| `test_pyproject_has_pymarkdownlnt_dep` | - | read `pyproject.toml` | `dev` list contains `pymarkdownlnt` |

## VI. Acceptance commands

```powershell

# 1. pyright strict zero diagnostics (test files only)

pyright --pythonplatform Windows tests/test_githook.py



# 2. New tests all green

.venv\Scripts\python.exe -m pytest tests/test_githook.py -q



# 3. hook enablement smoke test (manual)

git config core.hooksPath .githooks

git config --get core.hooksPath

# Expected output: .githooks



# 4. Dependency install verification

.venv\Scripts\python.exe -m pip install -e ".[dev]"

.venv\Scripts\python.exe -c "import pymarkdown; print('ok')"

```

## VII. Risks and rollback

| Risk | Mitigation |
|---|---|
| bash unavailable on Windows | Git for Windows ships with bash; if missing, the hook does not run (`exit 0` fallback) |
| Hook modifies staged files causing unexpected `git add` | The hook only `git add`s files modified by lint, leaving other staged content untouched |
| `pymarkdownlnt` version conflict | Pin `>=0.9.41,<1.0` |
| Rollback | Delete `.githooks/` + `git config --unset core.hooksPath` + remove the dependency line from `pyproject.toml` |

## IX. Execution results and review fixes (2026-10-20)

1. **Non-ASCII filenames missed**: `git diff --cached --name-only` by default outputs non-ASCII paths quoted with octal escapes (e.g. `"\344\270\255..."`), so the original `grep -E '\.md$'` could not match, meaning Chinese-named Markdown was never checked. Changed to `-z` + `read -r -d ''` to read entries one by one and judge by the `*.md` suffix (`--diff-filter=ACM` unchanged).

2. **Missing backend misjudged as "has violations"**: pymarkdownlnt is an optional dev dependency; when missing, `python -m tools.mdlint` exits 1 with a traceback, and the hook would print "has remaining violations" and block the commit. Changed so the hook first probes with `--list-rules` at startup; on failure it warns + `exit 0` (same strategy as the "no interpreter" downgrade).

3. **Exit code 2 only warns, does not block**: `--check` returns 1 (violations present) to block the commit; returning 2 (that file's lint backend crashed — in practice 3 real documents triggered an assertion inside pymarkdown) only warns and skips.

4. **Re-stage only when actually changed**: after fix, judge with `git diff --quiet -- "$f"`, avoiding redundant `git add` on unchanged files.

## X. Voided: git hook removed (2026-10-21)

As requested by the user, **linting is no longer done at commit time**:

- Delete `.githooks/pre-commit` and the `.githooks/*` LF rule in `.gitattributes`;

- Delete `tests/test_githook.py` (hook integration tests are voided accordingly);

- This machine never set `core.hooksPath`, so no config rollback is needed;

- The `tools/mdlint` CLI (with `--check` / `--fix` / `--parallel`) and the pre-publish lint in `tools/pack/wiki.py` remain unchanged;

- Sections I through IX of this document serve only as historical record; the behavioral descriptions are no longer in effect.
