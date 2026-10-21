# yxp-package-plan — Extension Package .yxp (issue IKL74M)

Source: <https://gitee.com/jermaine/yate/issues/IKL74M> (Enhance — Extension System

Enhance STEP 2, following up on IKK4K6 STEP 1 which has been merged into master). Branch `feat/yxp-package`,

developed in an isolated worktree (isolated venv, verified `import yate` points to this worktree).

The main worktree (master checkout) stays read-only, used only for reference.

**Unattended note**: The user has explicitly instructed to execute the closed loop of "understand → plan → execute → review (pr-review iterated until no issues) → commit and push" fully unattended; this plan document is the settled plan under that instruction, and the interactive approval step is waived per the user's instruction, recorded here.

## 1. Goals

- Standard extension package format: `*.yxp` (Yate eXtension Package) zip archive, containing payload files

  and two metadata members: `manifest` (file list + package metadata) and `checksum`

  (per-file SHA-256).

- Packaging tool under `tools/`: `python -m tools.yxp build|verify`.

- yate CLI options: `--install-extension FILE`, `--uninstall-extension NAME`,

  `--list-extensions` (side command, prints report and exits).

- Editor `:` commands: `install-extension` / `uninstall-extension` /

  `list-extensions`.

- Installation = verification + extraction of payload to `~/.yate/extensions/`.

- When `manifest` / `checksum` are present in the package, installation (load handling) must verify the file list

  and checksum. The issue's original `--list-exnteions` was a typo; implement as

  `--list-extensions`.

## 2. Non-goals

- No signing / author trust chain (SHA-256 only, per issue requirement).

- No remote sources, no network installation.

- No change to the startup loader: `ExtensionLoader` still only scans top-level `*.py` / `*.lua`; verification

  happens at package handling time (install / verify), not every startup.

- No per-package subdirectories under `~/.yate/extensions/` (see §4.1).

## 3. Investigation facts list

| Fact | Location |
|---|---|
| side command pattern (parse → handle → exit, lazy import) | `yate/cli.py` `main()`, precedents `--setup-defaults` / `--install-font` |
| loader only globs top-level `*.py` / `*.lua`, skips `_` prefix; directories not part of glob | `yate/services/extensions/loader.py` `load_directory` |
| `~/.yate/extensions` is a managed directory; `cleanup_defaults` removes the whole directory | `yate/services/user_setup.py` `MANAGED_DIRS` |
| built-in `:` commands registered in `register_commands(registry, editor)`; commands may import `yate.editor` (R5) | `yate/commands.py` |
| multi-line output overlay already exists: `OutputScreen(title, output, returncode)` | `yate/editor_view/modals.py` |
| `OverlayFlows` already imports `editor_view.modals` (R11 frozen surface), the correct place for L3 screen push | `yate/flows/overlay_flows.py` |
| `services/*` is a UI-free guard package (R4, `UI_FREE_PACKAGES`) — the correct layer for zip/hash/file logic | `tests/test_architecture.py` |
| architecture tests cover `yate/` + `tools/`: 800-line threshold, no relative imports, lazy %-format logging, PEP 695 type aliases | `tests/test_architecture.py` |
| wheel only packages `yate/`; `tools/` is repo-side (dev tooling), no need to enter the wheel | `pyproject.toml` |

## 4. Design

### 4.1 Package format (.yxp)

`.yxp` is an ordinary zip (the suffix indicates purpose). Members:

- `manifest` — JSON: `{"name", "version", "description", "author",

  "files"}`.`name` is required and must match `^[A-Za-z0-9._-]+$` (also serves as the installation record

  file name); `version` defaults to `"0.1.0"`; `files` must be exactly

  identical to the payload members in the package.

- `checksum` — JSON: `{"<relative path>": "<64-char hex sha256>", ...}`;

  allowed to be absent per the issue, but the official packaging tool always writes it.

- Payload: the extension files themselves (any relative path; only top-level `*.py` / `*.lua` are auto-loaded

  at startup, the rest are extracted as data files).

Illegal member names are uniformly rejected: absolute paths, drive letters, `..` segments, backslashes (zip convention uses `/`),

reserved directory `_manifests/`.

### 4.2 Installation model

- Payload is extracted **flat** into `~/.yate/extensions/` (per issue requirement; loader needs no

  change).

- Ownership record: `~/.yate/extensions/_manifests/<name>.json` — full manifest

  - checksums + installation time. The record directory is invisible to the loader (directories are not part of glob),

  and is removed together with `--cleanup-defaults`.

- Conflict policy: if a target file already exists and does not belong to a same-named package → reject installation (list conflicting files).

  Reinstalling the same name is an upgrade: overwrite its own files, and delete "stale" files that

  the old record had but the new manifest does not.

- Uninstall strictly deletes files per the record (missing tolerated and reported), then deletes the record; the name is first validated

  through `NAME_RE` (prevent traversal), unknown names error out.

- List reads all records, sorted by name; corrupt records are presented with an `error` field rather than failing the whole operation.

- Failure rollback: if any step fails after the first file is written to disk (mid-extraction or while writing the record), precisely

  restore the old installation — restore the old content of overwritten own files, refill just-cleaned stale files,

  delete newly added files, then raise the error; the record is written only after all payload is on disk.

### 4.3 Layering

- New L0 service `yate/services/yxp.py` (pure zip/hash/file logic; `services/*`

  is within the R4 guard surface). Public surface: `YxpManifest` / `YxpPackage` / `InstallReport`

  / `UninstallReport` / `InstalledPackage`, `read_package` /

  `install_package` / `uninstall_package` / `list_packages`,

  `format_install_report` / `format_uninstall_report` /

  `format_package_list`, plus the exception family `YxpError`.

- `yate/cli.py`: the three options go into a mutually exclusive group; lazy

  `from yate.services import yxp`; on error exit 1 (following existing convention).

- `yate/commands.py`: three `:` commands; multi-line output goes through the new

  `OverlayFlows.show_output(title, text)` (pushes `OutputScreen`),

  `commands.py` keeps not importing `editor_view`.

- New tool package `tools/yxp/` (`__init__.py` / `__main__.py` / `cli.py`):

  flag-style CLI (mutually exclusive) `--create NAME` / `--pack DIR` / `--verify FILE`.

  `--create` generates the source directory scaffold (`manifest` metadata file + starter extension module,

  `--dir` selects the parent directory, `--force` replaces an existing scaffold); `--pack` enumerates the source directory

  (skipping `manifest`, `checksum`, `__pycache__`, `.git`, `*.pyc`), requires

  the source directory to carry a `manifest` metadata file, recomputes the `files` and `checksum` members

  (`--output` customizes output, `--force` overwrites); `--verify` reuses

  `yate.services.yxp.read_package`.

- Example package source: `tools/yxp/example/hello_yxp/`.

### 4.4 Flowcharts

```mermaid

flowchart LR

    A["源目录<br/>manifest + *.py"] -->|"tools/yxp build"| B[".yxp zip<br/>manifest + checksum + 载荷"]

    B -->|"yate --install-extension<br/>:install-extension"| C{"校验：<br/>manifest files == 载荷 == checksum keys,<br/>sha256 一致"}

    C -->|通过| D["~/.yate/extensions/<br/>载荷文件 + _manifests/name.json"]

    C -->|失败| E["拒绝安装，报告原因"]

    D -->|启动时| F["ExtensionLoader 加载顶层 *.py / *.lua"]

```

```mermaid

sequenceDiagram

    participant U as 用户

    participant C as CLI / : 命令

    participant Y as yate.services.yxp

    participant D as ~/.yate/extensions

    U->>C: install hello.yxp

    C->>Y: install_package(path)

    Y->>Y: 解析 manifest、校验 checksum、冲突检查

    Y->>D: 解压载荷 + 写 _manifests/hello.json

    Y-->>C: InstallReport

    C-->>U: "installed hello 1.0.0: 3 file(s)"

```

## 5. Alternatives and rejection reasons

1. **Per-package subdirectories** (`~/.yate/extensions/<name>/`) — rejected: the loader only

   globs top-level files; switching to recursive would change the discovery semantics of all existing source extensions, and the issue states

   "extract into the `~/.yate/extensions` directory".

2. **Records in `~/.yate/data/`** — rejected: `data/` is a runtime diagnostics area; ownership records

   should live alongside the installed files so that `--cleanup-defaults` (whole-delete of `extensions/`) stays

   consistent.

3. **Signature verification** — rejected: out of scope, the issue only requires manifest + checksum.

4. **Re-verify installed packages at startup** — rejected: paying the hash cost every startup, not required by the issue;

   the record structure already leaves room for future extension.

5. **Hand-write `files` list in source manifest** — rejected: error-prone; the tool computes the file

   list and rewrites the manifest.

## 6. Implementation waves

Files within a wave are disjoint; order a → (b ∥ c) → d.

### Wave a — L0 service + unit tests (done, commit 60f4878)

- Added: `yate/services/yxp.py`, `tests/test_yxp.py`

- Acceptance: `pytest tests/test_yxp.py -q` all green (42 cases); pyright zero diagnostics.

  Coverage: manifest/checksum validation, zip-slip, tampering, conflict, upgrade stale-file cleanup,

  uninstall, list, corrupt-record tolerance.

### Wave b — CLI options + `:` commands + output overlay (code complete, pending commit)

- Modified: `yate/cli.py` (epilog + mutually exclusive group + handling logic),

  `yate/flows/overlay_flows.py` (`show_output`), `yate/commands.py`

  (three commands); `tests/conftest.py` promotes `make_yxp` public constructor;

  `tests/test_cli.py` appends option parsing/mutual-exclusion/main-level cases; `tests/test_yxp.py`

  appends command-registration and formatting cases.

- Acceptance: `pytest tests/test_cli.py tests/test_yxp.py -q` all green (91 cases);

  pyright zero diagnostics (verified in practice).

### Wave c — Packaging tool + example (done, commit b6f4518 + flag-style revision)

- Added: `tools/yxp/__init__.py`, `tools/yxp/__main__.py`,

  `tools/yxp/cli.py`, `tools/yxp/example/hello_yxp/manifest`,

  `tools/yxp/example/hello_yxp/hello_yxp.py`

- Tests: `tests/test_tools_yxp.py` (scaffold, build layout, exclusions, verify

  round-trip, build→install integration, mutual-exclusion flags)

- Acceptance: `pytest tests/test_tools_yxp.py -q` all green (19 cases).

### Wave d — Bilingual docs + plan backfill

- Modified: `yate/docs/extensions.en.md`, `yate/docs/extensions.zh.md`

  (new "Extension packages (.yxp)" section: format, CLI, `:` commands,

  tools/yxp usage, security notes), this plan backfills real results and deviation records.

- Acceptance: docs only; exempt from tests per misc-rules §三, but the full gate is still run once at closeout

  (mixed change set).

## 7. Risks and rollback

- zip-slip / path traversal → validate each member name before writing to disk; tests cover `..`, absolute paths,

  drive letters, backslashes, reserved directories.

- Overwriting user-placed files → conflict check rejects, error message names the path, user removes first.

- Rollback: purely additive feature (one new service module, one new tool package, additive options/commands),

  reverting the whole branch suffices.

## 8. Closeout gate (measured 2026-10-14)

`python -m pyright yate/ tests/ tools/` zero diagnostics (exit 0);

`pytest tests/ -q` all green (exit 0; added test_yxp.py 48 + test_tools_yxp.py 18

- test_cli.py 43 cases);

`pytest tests/test_architecture.py -q` all green (exit 0);

smoke (real entry points): `--create smoke_ext` → `--pack` →

`--install-extension` → `--list-extensions` → `--uninstall-extension`

full-chain SMOKE OK (temporary home, exit 0).

pr-review two rounds: round 1 had 2 findings (`.gitignore` swallowing the example manifest, doc example filename inconsistency) both fixed and committed (391ed4e); round 2 re-scan found no BLOCKER/MAJOR,

only 2 deferrable MINOR items (record-write-failure recovery path, `--create` prompt line path separator),

non-blocking.

pr-review third round (2026-10-15, user instructed not to defer MINOR either) handled item by item:

| Level | Location | Finding | Handling |
|---|---|---|---|
| MAJOR | `yate/services/yxp.py` `_extract_payload` | When upgrade extraction fails mid-way, rollback would also delete the overwritten own old-version files, violating the "old installation unaffected" promise | Cache old bytes before overwrite (`_rollback_files` / `_restore_stale_files`); both the extraction-failure and record-write-failure paths precisely restore the old installation (overwrite restore + stale refill + new deletion), docstring rewritten accordingly |
| MINOR | `yate/services/yxp.py` `uninstall_package` | Package name not validated, record path traversable via `..` (actual deletion still constrained by the record, no attack boundary) | Name first passes `NAME_RE`; added 4 parameterized cases |
| MINOR | `tools/yxp/cli.py` `build_package` | Packaging defaults to ZIP_STORED, no compression | Switch to `ZIP_DEFLATED`; added case asserting compression takes effect |
| MINOR | `tools/yxp/cli.py` `build_package` | Payload read `OSError` escapes as a bare traceback and leaves a half-finished archive | Convert to `YxpError` and delete the half-finished output; added case |
| MINOR | `tools/yxp/cli.py` `_run_create` | `--create` prompt line prints backslash paths on Windows | `as_posix()` output; added case |
| MINOR | `tools/yxp/cli.py` `create_scaffold` (found this round in testing) | `--create . --force` would `rmtree` the parent directory (`.` passes `NAME_RE`) | Explicitly reject `.` / `..`; added 2 parameterized cases (`--force` precious-file preservation) |

The 2 MINOR items deferred from round 2 (record-write-failure recovery path, prompt-line path separator) were all fixed in this round. Post-fix gate re-test: pyright 0 errors (exit 0);

`pytest tests/ -q` all green (exit 0; test_yxp.py up to 55, test_tools_yxp.py

up to 23 cases).

pr-review fourth round (2026-10-15, code-review-expert; gate measured all green: pyright

zero diagnostics, full pytest no failures, architecture tests 31 passed, new-code coverage yxp.py 91% /

tools cli 93%, `--cov-fail-under=75` met) handled item by item:

| Level | Location | Finding | Handling |
|---|---|---|---|
| MAJOR | `tools/yxp/cli.py` `_run_pack` / `build_package` | `--pack` does not validate the package name via `NAME_RE` (`../evil` could redirect the default output outside cwd), and the re-verify failure path leaves a half-finished `.yxp`; metadata validation and `_run_pack` execute redundantly | Added `_validate_metadata` (name passes `NAME_RE`, version/description/author must be strings — same rules as install-time `_manifest_str`), shared by `build_package` and `_run_pack`; `_run_pack` re-verify failure branch adds `output.unlink(missing_ok=True)`; directory output errors out early; added 3 cases |
| MINOR | `yate/services/yxp.py` `_extract_payload` | TOCTOU between validation and extraction: extraction re-opens the archive and directly `zf.read`, payload could be swapped between the two reads | Added `_member_bytes`: at extraction, recompute SHA-256 per member against `package.checksums`, mismatch triggers rollback and error; added package-swap fault-injection case |
| MINOR | `yate/services/yxp.py` `_write_record` | Record is non-atomic write; a power loss mid-way leaves a truncated record that blocks same-name upgrade | Switch to temp file + `os.replace` atomic write, clean up temp file on failure (`_unlink_quietly`); added 2 cases (success leaves no residue, replace failure preserves old record) |
| MINOR | `tools/yxp/cli.py` `build_package` | `--output` points to an existing directory and with `--force`, the cleanup branch `unlink`s the directory a second time, raising a bare exception | OSError cleanup branch checks `output.is_dir()` first (open already failed, zero writes), `_run_pack` errors out early on directory output; added case |
| MINOR | Bilingual docs + example docstring | Security notes still had `tools.yxp verify` (missing `--`); example docstring still had old `build` subcommand and wrong default output name | `extensions.zh.md` / `extensions.en.md` changed to `--verify`; `hello_yxp.py` docstring changed to `--pack` + `hello_yxp.yxp` |
| MINOR | `tools/yxp/cli.py` | Metadata parsing and name validation duplicated in `_run_pack` and `build_package` | Eliminated together with MAJOR (shared `_validate_metadata`) |

Fourth-round post-fix gate re-test (all measured by main agent): pyright 0 errors (exit 0);

`pytest tests/ -q --cov=... --cov-fail-under=75` all green (exit 0, coverage

91.80%); `pytest tests/test_architecture.py -q` 31 passed (exit 0);

smoke (real entry points, temporary home): `--create` → `--pack` → `--verify` →

`--install-extension` → `--list-extensions` → `--uninstall-extension` →

`--list-extensions` full-chain SMOKE OK (exit 0). Case counts: test_yxp.py 58,

test_tools_yxp.py 27.

## 9. Deviation record

- No design deviations. Two execution-discipline incidents: parts of Wave b and Wave d were edited into the main

  worktree (master checkout) by mistake, both promptly migrated back into this worktree and

  the main worktree restored (`git checkout --`); the main worktree was verified clean; all subsequent

  edits explicitly specify the target file inside the task worktree.

- User supplement design (2026-10-14): `tools.yxp` changed from `build` / `verify` subcommands

  to a flag-style CLI `--create NAME` (new scaffold capability, generates manifest metadata

  file + starter extension module) / `--pack DIR` (original build) / `--verify FILE`,

  mutually exclusive; `yxp.NAME_RE` promoted to a public constant for tool reuse. Docs and tests

  updated accordingly.
