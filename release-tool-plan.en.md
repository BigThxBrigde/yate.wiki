# Release Automation Tool Implementation Plan

> **Implementation status (verified 2026-09-22): ✅ Implemented.**
>
> `tools/release/` (`__init__.py` / `__main__.py` / `cli.py`) is in place,
> including `release(version, *, dry_run=False, no_push=False, branch=None)`, the helpers,
> `_VERSION_FILES`, and the two-phase commit order of "bump first, then generate";
> `tools/release/__init__.py`, originally an empty file, now has a docstring.
>
> **(2026-09-28 verification corrections)** ① `release()` now has one more parameter
> `branch: str | None = None`, and the CLI gained `--branch` (`tools/release/cli.py:379,456`); ② `_VERSION_FILES`
> **bumps only one place** — now `("yate/__init__.py",)` (`cli.py:39`);
> the static `assertEqual(yate.__version__, ...)` in `tests/test_theme_palettes.py`
> was removed upstream and replaced by the shape assertion `test_version_matches_semver_shape`
> (`tests/test_theme_palettes.py:270`) and the "single version source" assertion
> `test_pyproject_keeps_the_single_dynamic_version_source` (:278),
> so the helper `bump_test_assertion()` no longer exists; ③ the current
> `yate/__init__.py:13` is `__version__ = "0.2.6"`.
>
> **Follow-up hardening (2026-09-26)**: the v0.2.5 release operation exposed the risk of this
> plan's "no automatic rollback" decision and the lack of branch/remote guards; the hardening plan is at
> [release-tool-hardening-plan.md](release-tool-hardening-plan.md)
> (pre-checks + automatic rollback, in progress).

## Context (why do this)

The manual release flow (version bump → changelog generation → commit → tag → push) has many steps and is error-prone.
In the previous 0.2.1 release, CI failed with "stale changelog files" because the changelog files were not committed.
The user wants to enter a single version number and complete all release operations, avoiding human omission.

This tool reuses `tools.changelog`'s existing git gateway (`gitdata.run_git`) and changelog generation/check logic (`generate`/`check`), without reimplementing any git or changelog logic.

## Files to Create

| File | Status | Description |
|------|------|------|
| [tools/release/\_\_init\_\_.py](tools/release/__init__.py) | Exists but empty; fill in a docstring | Package description |
| [tools/release/\_\_main\_\_.py](tools/release/__main__.py) | New | `python -m tools.release` entry point |
| [tools/release/cli.py](tools/release/cli.py) | New | Core logic |

Reused (not modified):
- [tools/changelog/gitdata.py](tools/changelog/gitdata.py) — `run_git()`, `GitError`
- [tools/changelog/cli.py](tools/changelog/cli.py) — `generate()`, `check()`

## CLI Interface

```
python -m tools.release <version>           # full release
python -m tools.release <version> --dry-run # print the plan only, no file/git changes
python -m tools.release <version> --no-push # do everything but push
python -m tools.release <version> --branch <name>  # specify the push branch (added in the 2026-09-28 verification)
```
- argparse (consistent with `tools.changelog`, not click/typer)
- `main(argv=None)` is testable and returns an int exit code
- `release(version, *, dry_run=False, no_push=False, branch=None) -> int` — core function;
  `no_push=True` corresponds to `--no-push`, and `branch` corresponds to `--branch` (when omitted, probed from `origin/HEAD`;
  if probing fails, it refuses directly, `tools/release/cli.py:404-406`)

## Version Files (2026-09-28 verification: bump one place)

1. [yate/\_\_init\_\_.py:13](yate/__init__.py#L13) — `__version__ = "X.Y.Z"`

> The second place originally listed — the static version assertion in `tests/test_theme_palettes.py` — was removed upstream
> (now a semver shape assertion + a pyproject single-source assertion, see the verification notes at the top),
> so it no longer participates in the bump.

**Do not touch pyproject.toml** — hatchling uses `dynamic = ["version"]` to read the version from `yate/__init__.py`
(`pyproject.toml:8,105-108`).

## Module Constants

```python
_VERSION_FILES = ("yate/__init__.py",)
_CHANGELOG_FILES = (
    "CHANGELOG.md",
    "CHANGELOG.zh.md",
    "yate/resources/changelog.en.md",
    "yate/resources/changelog.zh.md",
)
```

## Helper Functions (each accepts a dry_run parameter)

| Function | Signature | Description |
|------|------|------|
| `discover_repo_root()` | `-> Path` | `Path(__file__).resolve().parents[2]` (same as the changelog implementation) |
| `read_current_version(repo)` | `-> str` | Reuses `gitdata.read_current_version(repo)` to read `yate/__init__.py` |
| `validate_version(version, current)` | `-> None` | semver `X.Y.Z` format + strictly greater than current; raises `RuntimeError` on failure |
| `files_dirty(repo, files)` | `-> list[str]` | `git status --porcelain -z -- <files>` (2026-09-28 verification: added `-z` for NUL separation, preserving paths with spaces/quotes/non-ASCII characters as-is, `cli.py:98`); returns the list of file names with changes |
| `bump_init_py(repo, version, *, dry_run)` | `-> None` | Regex-replaces `__version__ = "..."`; prints only on dry_run |
| ~~`bump_test_assertion(repo, version, *, dry_run)`~~ | — | **(2026-09-28 verification: deleted)** The static version assertion was removed from the test side; `_VERSION_FILES` only contains `yate/__init__.py` |
| `git_add(repo, files, *, dry_run)` | `-> None` | `git add <files>`; prints only on dry_run |
| `git_commit(repo, message, *, dry_run)` | `-> None` | `git commit -m <message>`; prints only on dry_run |
| `generate_changelog(repo, *, dry_run)` | `-> None` | Calls `tools.changelog.cli.generate(repo)`; prints only on dry_run |
| `gate_check(repo)` | `-> int` | Calls `tools.changelog.cli.check(repo)`, returns the exit code |
| `run_version_tests(repo)` | `-> int` | `python -m pytest tests/test_theme_palettes.py -q -k version` (2026-09-28 verification: now `-q -k version`, selecting only the two version guards, `cli.py:178-191`), returns the exit code |
| `git_tag(repo, version, *, dry_run)` | `-> None` | `git tag -a v{version} -m "Release v{version}"`; prints only on dry_run |
| `git_push(repo, refspec, *, dry_run)` | `-> None` | `git push origin <refspec>`; prints only on dry_run |

All git operations go through `gitdata.run_git(args, repo=repo)` (the single git gateway).

## release Function Main Flow

```python
def release(
    version: str, *, dry_run: bool = False, no_push: bool = False,
    branch: str | None = None,
) -> int:
    repo = discover_repo_root()
    current = read_current_version(repo)
    validate_version(version, current)

    # Step 0: 检查版本文件是否有未提交改动
    dirty = files_dirty(repo, _VERSION_FILES)
    if dirty and not dry_run:
        raise RuntimeError(f"refusing to release: uncommitted changes in {dirty}")

    # Step 0b（2026-09-28 核对补入）：分支/远端/tag 前置守卫，见
    # release-tool-hardening-plan.md
    push_branch = branch or _default_branch(repo)   # origin/HEAD，探测失败即拒绝
    assert_in_sync(repo, push_branch)
    assert_tag_available(repo, version)

    # Step 1-2: bump 版本（2026-09-28 核对：只 bump yate/__init__.py）
    bump_init_py(repo, version, dry_run=dry_run)

    # Step 3: 提交版本 bump
    git_add(repo, _VERSION_FILES, dry_run=dry_run)
    git_commit(repo, f"chore(release): v{version}", dry_run=dry_run)

    # Step 4: 生成 changelog
    generate_changelog(repo, dry_run=dry_run)

    # Step 5: 提交 changelog
    git_add(repo, _CHANGELOG_FILES, dry_run=dry_run)
    git_commit(repo, f"docs(changelog): release v{version} bilingual changelog", dry_run=dry_run)

    # Step 6: changelog 门禁
    if gate_check(repo) != 0:
        raise RuntimeError("changelog gate failed")

    # Step 7: 版本测试
    if run_version_tests(repo) != 0:
        raise RuntimeError("version tests failed")

    # Step 8: 打 tag + 推送（2026-09-28 核对：推 push_branch 而非硬编码 "master"）
    git_tag(repo, version, dry_run=dry_run)
    if not no_push:
        git_push(repo, push_branch, dry_run=dry_run)
        git_push(repo, f"v{version}", dry_run=dry_run)
    return 0
```

## main Function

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

## Key Design Decisions

**Two-phase commit order**: commit the version bump first, then generate the changelog. This is because `generate()` reads `gitdata.read_current_version(repo)` (the just-changed new value) and `read_version_bumps(repo)` (the just-committed bump commit), so it correctly generates the changelog section for the new version.

**The tag is created only after tests pass** — if tests fail, no tag exists; the operator can fix and rerun without deleting a tag first.

**No automatic rollback** — a mid-flow failure raises `RuntimeError`; `main()` catches it, prints, and returns 1. The operator inspects `git log` / `git status` themselves; automatic rollback across two commits + a tag is too fragile.
**(2026-09-28 verification: this decision has been overturned)** After the v0.2.5 operation, the hardening plan
[release-tool-hardening-plan.md](release-tool-hardening-plan.md) landed automatic rollback
(`_snapshot_texts` + `_abort_with_rollback`, `tools/release/cli.py:277-371`):
a mid-flow failure deletes the tag, `reset --mixed` back to the original HEAD, and restores files byte-for-byte; only after the branch has been pushed does it downgrade to manual guidance.

**Use pytest** — CI uses `python -m pytest tests`, consistent with the project's test framework.

**dry_run handled by each helper itself** — each helper accepts a `dry_run` parameter; when True, it only prints the operations it would perform, without executing them. `gate_check` and `run_version_tests` do not accept `dry_run` (they are read-only and run normally).

## Implementation Steps

1. Fill in `tools/release/__init__.py` (docstring only)
2. Create `tools/release/__main__.py` (entry point, 4 lines, same as the changelog `__main__.py`)
3. Create `tools/release/cli.py`:
   - Imports: `argparse`, `re`, `subprocess`, `sys`, `Path`, `Sequence`, plus `from ..changelog import gitdata` and `from ..changelog.cli import check, generate`
   - Module constants `_VERSION_FILES`, `_CHANGELOG_FILES`
   - The 13 helper functions in the table above
   - Public function `release(version, *, dry_run=False, no_push=False) -> int`
   - CLI entry `main(argv=None) -> int`

## Verification

After implementation, test from the repository root:

1. `python -m tools.release 0.2.0 --dry-run` — should error "version 0.2.0 is not greater than current X"
   (2026-09-28 verification: the current value in the example was 0.2.1 at the time; now `yate/__init__.py:13` is **0.2.6**;
   defer to the actual current version)
2. `python -m tools.release 0.3.0 --dry-run` — should print dry-run info for each step and exit 0
3. `python -m tools.release 0.3.0` — full release; afterwards `git log --oneline -3` shows two new commits and `git tag --list v0.3.0` shows the tag
4. `python -m tools.release 0.3.1 --no-push` — does everything but skips pushing
