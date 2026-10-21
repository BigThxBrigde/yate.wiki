# plan-e (W-E): `tools/` support surface — 8 items (including execution-phase registration m-28)

- Wave: W-E (unified cleanup after W-B/C/D; `tools/` and `yate/` files do not overlap)

- Exclusive files (**only modify these**): `tools/pack/wiki.py`, `tools/pack/cli.py`, `tools/pack/rosters.py`,

  `tools/changelog/cli.py`, `tools/changelog/gitdata.py`;

  Tests: `tests/test_pack_wiki.py`, `tests/test_pack_wiki_errors.py`, `tests/test_pack_wiki_parallel.py`,

  `tests/test_changelog_tool.py`, `tests/test_smoke_cli.py`

- Input: review records §四 B-3, §五 M-9, §六 m-23/m-24/m-25/m-26/m-27

## 1. B-3 (BLOCKER) `tools/pack/wiki.py:458-481` prune incorrectly deletes source documents

**Fix**: Add a pre-check guard `_assert_prune_safe(target: Path, root: Path) -> None`, called before `prune_orphan_pages(...)` (:1467) in `run()`:

```python

def _assert_prune_safe(target: Path, root: Path) -> None:

    """Refuse to prune anything that is not a disposable wiki checkout."""

    resolved = target.resolve()

    if resolved.is_relative_to(root.resolve()):

        raise WikiError(

            f"refusing to prune {target}: target is inside the source repository",

            code=Code.WIKI_PRUNE_FAILED,

            hint="pass --target pointing at the <repo>.wiki checkout",

        )

    if any(target.iterdir()) and not (target / ".git").exists():

        raise WikiError(

            f"refusing to prune {target}: not a wiki repository (no .git)",

            code=Code.WIKI_PRUNE_FAILED,

        )

```

- Empty directories (including the first-time generation directory containing `.translation-manifest.json` but no `.git`) are not blocked — only "non-empty and without `.git`" is blocked;

- Narrow `prune_orphan_pages` one step further: only delete pages **in the complement of `keep` that were recorded by the manifest**

  (the `manifest` is already loaded in `run()`, pass the old manifest's key set to prune); unknown files are always retained.

**Regression tests** (`tests/test_pack_wiki.py`, must be red before fix):

- `test_prune_refuses_a_target_inside_the_source_repository` (`--target repo_root` → `WikiError`, source `*.md` still present)

- `test_prune_refuses_a_non_empty_target_without_git` (place a `foo.md` in a temp directory → `WikiError`, file still present)

- `test_prune_removes_only_pages_recorded_in_the_manifest` (orphan pages recorded in the manifest are deleted, unrecorded user files are retained)

## 2. M-9 (MAJOR) `tools/changelog/cli.py:133-142` `--check` silently passes

**Fix**:

1. Add `is_git_repo(repo: Path) -> bool` in `gitdata.py` (`run_git(["rev-parse", "--git-dir"])`,

   `GitError` → `False`; non-zero return code also `False`);

2. Change the `except gitdata.GitError` branch in `generate()` to:

```python

    except gitdata.GitError as exc:

        if check and not gitdata.is_git_repo(repo):

            # sdist unpack / source archive: nothing to gate against

            print(f"SKIP: no git history ({exc})")

            return 0

        print(f"error: {exc}")

        return 1

```

**Regression tests** (`tests/test_changelog_tool.py`):

- `test_check_skips_when_the_directory_is_not_a_git_repository` (temp directory → 0 + SKIP output)

- `test_check_fails_when_git_history_is_unreadable` (`monkeypatch` makes `run_git(["log", ...])` raise

  `GitError("git timed out")`, and `is_git_repo` is true → returns 1)

## 3. m-23 (MINOR) `tools/pack/wiki.py:571-577` (and :599-600) silent `except OSError: pass`

**Fix**: Change to `print(f"wiki: cannot feed the translator: {exc}", file=sys.stderr)` followed by `return`.

**Regression tests**: `tests/test_pack_wiki_errors.py` existing cases all green (no change needed when stderr content change is not asserted).

## 4. m-24 (MINOR) `tools/pack/wiki.py:78,844-847` hardcoded upstream GitHub wiki

**Fix**: Add `_github_wiki_url(repo_root: Path) -> str`:

- Environment variable `YATE_WIKI_GITHUB_URL` non-empty → use it;

- Otherwise read `origin` (`run_git(repo_root, "remote", "get-url", "origin")`), if the URL host is `github.com`

  → the `<repo>.wiki.git` of the same owner (push one's own wiki in a fork scenario);

- Otherwise fall back to the existing constant `GITHUB_WIKI_URL` (Gitee main repo + GitHub mirror behavior unchanged).

`push_wiki(target: Path, *, github_url: str)` receives the resolved result and no longer reads the module constant.

**Regression tests** (`tests/test_pack_wiki.py`):

- `test_github_wiki_url_follows_a_github_origin` (`github.com/me/yate.git` → `.../me/yate.wiki.git`)

- `test_github_wiki_url_honours_the_environment_override`

- `test_github_wiki_url_falls_back_to_the_published_mirror` (Gitee origin → existing constant)

## 5. m-25 (MINOR) `tools/changelog/cli.py:299` `--limit` has no validation

**Fix**: After parsing, `if args.limit is not None and args.limit <= 0: parser.error("--limit must be a positive integer")`.

**Regression tests** (`tests/test_changelog_tool.py`): `test_cli_rejects_a_non_positive_limit` (`SystemExit` code 2).

## 6. m-26 (MINOR) `tools/pack/cli.py:246-250` unreachable fallback

**Fix**: Delete the two lines `build_parser().error(f"unknown command ...")` (`add_subparsers(required=True)`

  already guarantees exhaustive branches), keep the `return` of the three branches.

**Regression tests**: `tests/test_smoke_cli.py` / `tests/test_pack_wiki.py` existing CLI cases all green.

## 7. m-27 (MINOR) `tools/pack/rosters.py:21` re-exporting via another module

**Fix**: `from tools.pack.icon import repo_root` → `from tools._util import repo_root`.

**Regression tests**: `tests/test_pack_wiki.py` existing cases all green.

## 8. m-28 (MINOR, execution-phase registration) `yate/logs.py:587` tracing reset missing

**Background**: During W-D execution it was found that `tracing.install()` sets the `yate` root logger to `DEBUG` at process level,

`uninstall()` (:605-609) only removes the handler **without resetting the level**; when `tests/test_tracing.py` and

`tests/test_syntax_engine.py` run together, the latter's assertions get polluted (W-D only hardened on the test side in place, root cause unfixed).

**Fix** (`yate/logs.py`, only touch `TracingService`):

1. `__init__` (:515-521) add `self._previous_level: int | None = None`;

2. `install()` records the level at first entry **before** :587 `setLevel(logging.DEBUG)`:

   `if self._previous_level is None: self._previous_level = self._logger.level`;

3. `uninstall()` restores and clears at the end: `if self._previous_level is not None:

   self._logger.setLevel(self._previous_level); self._previous_level = None`.

**Regression tests** (`tests/test_tracing.py`):

- `test_uninstall_restores_the_previous_logger_level` (first set `logging.getLogger("yate")`

   to `WARNING`, `install()` → `DEBUG`, `uninstall()` → back to `WARNING`)

- `test_install_twice_then_uninstall_restores_once` (after two `install()`, `uninstall()`,

   level is restored only to the pre-install value, no leftover `NOTSET`)

- `test_tracing_install_does_not_leak_debug_to_the_next_test`

  (after `install()` + `uninstall()`, send a `debug` to `yate.x`, assert that caplog does not capture it at `WARNING` level)

## Acceptance commands

```powershell

.\.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

.\.venv\Scripts\python.exe -m pytest tests/test_pack_wiki.py tests/test_pack_wiki_errors.py tests/test_pack_wiki_parallel.py tests/test_changelog_tool.py tests/test_smoke_cli.py tests/test_tracing.py tests/test_syntax_engine.py -q --cov-fail-under=0

.\.venv\Scripts\python.exe -m tools.changelog check

```

## Risks and rollback

- B-3's "only delete orphan pages recorded by the manifest" leaves historically leftover orphan pages behind: the first run under the new guard

  may leave old pages (safer than wrongly deleting source documents); state in the help text "to clean up, please delete manually or first run a full generation with `--translate-cmd`".

- M-9 semantics change from "pass even on failure" to "red on failure": the CI environment must be able to run git (current CI is a git checkout),

  local sdist scenarios still take the SKIP branch.

- Rollback: per-item `git revert`.
