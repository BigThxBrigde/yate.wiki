# Release Automation Tool Implementation Plan

> **Implementation status**: ✅ Implemented — full verification on 2026-10-05: the document's self-description matches the code artifacts.

>

> `tools/release/` (`__init__.py` / `__main__.py` / `cli.py`) is in place,

> including `release(version, *, dry_run=False, no_push=False, branch=None)`, the helpers,

> `_VERSION_FILES`, and the two-phase commit order of "bump first, then generate";

> `tools/release/__init__.py` was originally an empty file and is now filled with a docstring.

>

> **(2026-09-28 verification correction)** ① `release()` now has an additional `branch: str | None = None`

> parameter; the CLI adds `--branch` (`tools/release/cli.py:379,456`); ② `_VERSION_FILES`

> **only bumps one location** — now `("yate/__init__.py",)` (`cli.py:39`),

> the static `assertEqual(yate.__version__, ...)` in `tests/test_theme_palettes.py`

> was deleted upstream and replaced with a shape assertion `test_version_matches_semver_shape`

> (`tests/test_theme_palettes.py:270`) and a "single version source" assertion

> `test_pyproject_keeps_the_single_dynamic_version_source` (:278),

> so the helper `bump_test_assertion()` no longer exists; ③ the current

> `yate/__init__.py:13` is `__version__ = "0.2.6"`.

>

> **Follow-up enhancement (2026-09-26)**: the v0.2.5 release practice exposed the risk of this plan's "no automatic rollback"

> decision and the lack of branch/remote guards. The hardening plan is at

> [release-tool-hardening-plan.md](release-tool-hardening-plan.md)

> (pre-guards + automatic rollback, in progress).

## Context (Why this is being done)

The manual release process (version bump → changelog generation → commit → tag → push) has many steps and is error-prone.

In the previous 0.2.1 release, the CI failed with "stale changelog files" because the changelog file was not committed.

The user wants to complete the entire release by entering just one version number, avoiding human omissions.

This tool reuses the existing git gateway (`gitdata.run_git`) and the changelog generation/checking logic (`generate`/`check`) from `tools.changelog`, without reimplementing any git or changelog logic.

## Files to create

| File | Status | Description |
|------|------|------|
| ](../../tools/release/__init__.py) | Exists but empty, fill in docstring | Package description |
| ](../../tools/release/__main__.py) | New | `python -m tools.release` entry point |
| ](../../tools/release/cli.py) | New | Core logic |

Reused (not modified):

- ](../../tools/changelog/gitdata.py) — `run_git()`, `GitError`

- ](../../tools/changelog/cli.py) — `generate()`, `check()`

## CLI Interface

```

python -m tools.release <version>           # full release

python -m tools.release <version> --dry-run # only print the plan, no file/git changes

python -m tools.release <version> --no-push # do everything but do not push

python -m tools.release <version> --branch <name>  # specify the push branch (added in 2026-09-28 verification)

```

- argparse (consistent with `tools.changelog`, not click/typer)

- `main(argv=None)` is testable and returns an int exit code

- `release(version, *, dry_run=False, no_push=False, branch=None) -> int` — core function,

  `no_push=True` corresponds to `--no-push`, `branch` corresponds to `--branch` (when omitted, detected from `origin/HEAD`,

  refuses directly on detection failure, `tools/release/cli.py:404-406`)

## Version files (2026-09-28 verification: bump one location)

1. ](../../yate/__init__.py#L13) — `__version__ = "X.Y.Z"`

> The original second location, the static version assertion in `tests/test_theme_palettes.py`, was deleted upstream

> (now a semver-shape assertion + pyproject single-source assertion, see the verification note at the top),

> so it no longer participates in the bump.

**Do not touch pyproject.toml** — hatchling uses `dynamic = ["version"]` to read the version from `yate/__init__.py`

(`pyproject.toml:8,105-108`).

## Module constants

```python

_VERSION_FILES = ("yate/__init__.py",)

_CHANGELOG_FILES = (

    "CHANGELOG.md",

    "CHANGELOG.zh.md",

    "yate/resources/changelog.en.md",

    "yate/resources/changelog.zh.md",

)

```

## Helper functions (each accepts a dry_run parameter)

| Function | Signature | Description |
|------|------|------|
| `discover_repo_root()` | `-> Path` | `Path(__file__).resolve().parents[2]` (same as changelog's implementation) |
| `read_current_version(repo)` | `-> str` | Reuse `gitdata.read_current_version(repo)` to read `yate/__init__.py` |
| `validate_version(version, current)` | `-> None` | semver `X.Y.Z` format + strictly greater than current; raises `RuntimeError` on failure |
| `files_dirty(repo, files)` | `-> list[str]` | `git status --porcelain -z -- <files>` (2026-09-28 verification: adds `-z` for NUL separation, preserving paths with spaces/quotes/non-ASCII as-is, `cli.py:98`), returns the list of modified file names |
| `bump_init_py(repo, version, *, dry_run)` | `-> None` | Regex-replace `__version__ = "..."`; only prints when dry_run |
| ~~`bump_test_assertion(repo, version, *, dry_run)`~~ | — | **(2026-09-28 verification: deleted)** The static version assertion has been removed from the test side; `_VERSION_FILES` now only contains `yate/__init__.py` |
| `git_add(repo, files, *, dry_run)` | `-> None` | `git add <files>`; only prints when dry_run |
| `git_commit(repo, message, *, dry_run)` | `-> None` | `git commit -m <message>`; only prints when dry_run |
| `generate_changelog(repo, *, dry_run)` | `-> None` | Call `tools.changelog.cli.generate(repo)`; only prints when dry_run |
| `gate_check(repo)` | `-> int` | Call `tools.changelog.cli.check(repo)`, returns exit code |
| `run_version_tests(repo)` | `-> int` | `python -m pytest tests/test_theme_palettes.py -q -k version` (2026-09-28 verification: now `-q -k version`, selects only the two version guards, `cli.py:178-191`), returns exit code |
| `git_tag(repo, version, *, dry_run)` | `-> None` | `git tag -a v{version} -m "Release v{version}"`; only prints when dry_run |
| `git_push(repo, refspec, *, dry_run)` | `-> None` | `git push origin <refspec>`; only prints when dry_run |

All git operations are executed via `gitdata.run_git(args, repo=repo)` (the single git gateway).

## release function main flow

```python

def release(

    version: str, *, dry_run: bool = False, no_push: bool = False,

    branch: str | None = None,

) -> int:

    repo = discover_repo_root()

    current = read_current_version(repo)

    validate_version(version, current)





    # Step 0: check whether version files have uncommitted changes

    dirty = files_dirty(repo, _VERSION_FILES)

    if dirty and not dry_run:

        raise RuntimeError(f"refusing to release: uncommitted changes in {dirty}")





    # Step 0b (added in 2026-09-28 verification): branch/remote/tag pre-guards, see

    # release-tool-hardening-plan.md

    push_branch = branch or _default_branch(repo)   # origin/HEAD, refuse on detection failure

    assert_in_sync(repo, push_branch)

    assert_tag_available(repo, version)





    # Step 1-2: bump version (2026-09-28 verification: only bump yate/__init__.py)

    bump_init_py(repo, version, dry_run=dry_run)





    # Step 3: commit the version bump

    git_add(repo, _VERSION_FILES, dry_run=dry_run)

    git_commit(repo, f"chore(release): v{version}", dry_run=dry_run)





    # Step 4: generate changelog

    generate_changelog(repo, dry_run=dry_run)





    # Step 5: commit changelog

    git_add(repo, _CHANGELOG_FILES, dry_run=dry_run)

    git_commit(repo, f"docs(changelog): release v{version} bilingual changelog", dry_run=dry_run)





    # Step 6: changelog gate

    if gate_check(repo) != 0:

        raise RuntimeError("changelog gate failed")





    # Step 7: version tests

    if run_version_tests(repo) != 0:

        raise RuntimeError("version tests failed")





    # Step 8: tag + push (2026-09-28 verification: push push_branch instead of hardcoding "master")

    git_tag(repo, version, dry_run=dry_run)

    if not no_push:

        git_push(repo, push_branch, dry_run=dry_run)

        git_push(repo, f"v{version}", dry_run=dry_run)

    return 0

```

## main function

```python

def main(argv: Sequence[str] | None = None) -> int:

    parser = argparse.ArgumentParser(

        prog="python -m tools.release",

        description="One-command release: bump version, changelog, commit, tag, push.",

    )

    parser.add_argument("version", help="target version X.Y.Z, must be greater than current")

    parser.add_argument("--dry-run", action="store_true", help="print planned steps, no mutation")

    parser.add_argument("--no-push", action="store_true", help="do everything except push")

    args = parser.parse_args(argv)

    try:

        return release(args.version, dry_run=args.dry_run, no_push=args.no_push)

    except RuntimeError as exc:

        print(f"error: {exc}", file=sys.stderr)

        return 1

```

## Key design decisions

**Two-phase commit order**: commit the version bump first, then generate the changelog. Because `generate()` reads `gitdata.read_current_version(repo)` (the just-changed new value) and `read_version_bumps(repo)` (the just-committed bump commit), thereby correctly generating the changelog section for the new version.

**The tag is created only after the tests pass** — if tests fail, no tag exists, so the operator can fix and rerun without first deleting a tag.

**No automatic rollback** — a mid-process failure raises `RuntimeError`, which `main()` catches, prints, and returns 1. The operator inspects `git log` / `git status` themselves; automatic rollback across two commits + tag is too fragile.

**(2026-09-28 verification: this decision has been overturned)** After the v0.2.5 practice, the hardening plan

[release-tool-hardening-plan.md](release-tool-hardening-plan.md) has implemented automatic rollback

(`_snapshot_texts` + `_abort_with_rollback`, `tools/release/cli.py:277-371`):

a mid-process failure deletes the tag, `reset --mixed` back to the original HEAD, and restores files byte-for-byte, degrading to manual guidance only after the branch has already been pushed.

**Use pytest** — CI uses `python -m pytest tests`, consistent with the project's test framework.

**Each helper handles dry_run itself** — every helper accepts a `dry_run` parameter; when True it only prints the operation it would perform, without actually executing it. `gate_check` and `run_version_tests` do not accept `dry_run` (they are read-only and execute normally).

## Implementation steps

1. Fill in `tools/release/__init__.py` (docstring only)

2. Create `tools/release/__main__.py` (entry point, 4 lines, same as changelog's `__main__.py`)

3. Create `tools/release/cli.py`:

   - Imports: `argparse`, `re`, `subprocess`, `sys`, `Path`, `Sequence`, plus `from ..changelog import gitdata` and `from ..changelog.cli import check, generate`

   - Module constants `_VERSION_FILES`, `_CHANGELOG_FILES`

   - The 13 helper functions in the table above

   - Public function `release(version, *, dry_run=False, no_push=False) -> int`

   - CLI entry point `main(argv=None) -> int`

## Verification

After implementation, test from the repository root:

1. `python -m tools.release 0.2.0 --dry-run` — should error "version 0.2.0 is not greater than current X"

   (2026-09-28 verification: the current in the example was 0.2.1 at the time; now `yate/__init__.py:13` is **0.2.6**,

   please use the actual current version)

2. `python -m tools.release 0.3.0 --dry-run` — should print the dry-run info for each step and exit 0

3. `python -m tools.release 0.3.0` — full release; after completion `git log --oneline -3` shows two new commits, `git tag --list v0.3.0` shows the tag

4. `python -m tools.release 0.3.1 --no-push` — do everything but skip the push
