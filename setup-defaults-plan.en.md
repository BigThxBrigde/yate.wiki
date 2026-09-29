# `--setup-defaults` / `--cleanup-defaults` User Configuration Init and Cleanup Plan

> **Implementation status (verified 2026-09-22): ✅ Implemented.**
>
> - `yate/services/user_setup.py` has landed (`SetupReport` / `CleanupReport`,
>   `setup_defaults` / `cleanup_defaults`, template manifest, confirmation
>   exception).
> - `yate/cli.py` has mutually exclusive `--setup-defaults` /
>   `--cleanup-defaults`, plus `--force` / `--include-data` and the
>   early-return branches (both options have examples in the epilog).
> - Tests: `tests/test_user_setup.py` (service layer) and
>   `tests/test_cli.py` (mutual exclusion / pass-through / exit codes) cover
>   it; the manual and README have gained a "quick init" section.
> - Templates ship with the package: `_TEMPLATE_MAP` covers
>   `resources/theme_examples/*.example`; extension examples are collected
>   dynamically by `bundled_extensions_dir()` globbing `*.py.example`
>   (currently `example_ext.py.example` and `yatesh_syntax.py.example`).

## Divergences from the Current Implementation (Write-back, 2026-09-22)

- **The line-number references in §1 have drifted** (`config.py` / `cli.py` /
  `app.py` / `crash.py` etc.); re-locate against the current code when
  reading or implementing. Note that `yate/crash.py` has been merged into
  `yate/logs.py`.
- **§3.2 template manifest** (the actual constants live in
  `yate/services/user_setup.py`):
  `RC_TEMPLATE = "yaterc.example"`;
  `_THEME_TEMPLATES = ("dracula_theme.example", "ayu_theme.example")`;
  extension examples are collected dynamically via
  `bundled_extensions_dir().glob("*.py.example")`
  (currently `example_ext.py.example` and `yatesh_syntax.py.example`).
- **§3.1 / §3.3 dataclasses**: `SetupReport` / `CleanupReport` already include
  the `refreshed_templates` / `skipped_templates` fields, matching the plan.
- **§5 tests**: `tests/test_user_setup.py` exists; global isolation is
  provided by `tests/conftest.py::isolated_home`.
- **§3.4 output examples**: the CLI help text and epilog examples have
  landed; wording and examples differ slightly.

> Add two CLI sub-features (both "run then exit", no TUI startup):
>
> - `yate --setup-defaults`: create `~/.yate/`, issue a default `yaterc`,
>   and copy the bundled theme and extension examples with their **original
>   `.example` suffix** into `~/.yate/themes/` and `~/.yate/extensions/` —
>   keeping `.example` means they are not picked up by automatic scanning;
>   they are activated only after the user renames them to `*.py`;
> - `yate --cleanup-defaults`: delete the configuration content under
>   `~/.yate/` (yaterc, themes, extensions), keeping `data/` crash logs by
>   default.

---

## 1. Current State (Based on Code Facts)

| Fact | Evidence |
|------|------|
| User config root | `~/.yate/`; [config.py:115-117](yate/config.py#L115-L117) `user_config_path()` = `~/.yate/yaterc` |
| Default yaterc loading | [config.py:136](yate/config.py#L136) `default_rc_paths()`: loaded only if the user rc exists; a missing one is not an error |
| Theme default scan dirs | [cli.py:175-178](yate/cli.py#L175-L178): `./themes`, `~/.yate/themes`; directory scanning only globs `*.py`, so `.example` is naturally not loaded |
| Extension default scan dirs | [app.py:1805-1811](yate/app.py#L1805-L1811): `./extensions`, `~/.yate/extensions`, only `*.py` is loaded |
| Bundled yaterc template | `yate/yaterc.example` (package root; effective default keymap/theme plus extensive teaching comments — a good initial rc) |
| Bundled theme templates (existing) | `yate/resources/theme_examples/dracula_theme.example`, `ayu_theme.example` |
| Bundled extension examples | `yate/extensions/example_ext.py.example`, `yatesh_syntax.py.example` (the same directory also holds real built-in extensions `*.py`, which must **never** be copied) |
| Unified package resource entry | [paths.py](yate/paths.py) `package_root()` (PyInstaller frozen-aware), `bundled_extensions_dir()` |
| `~/.yate/data/` is runtime data | [crash.py:53-54](yate/crash.py#L53-L54): crash logs `crash-*.err`, auto-cleaned on healthy exit; diagnostic evidence, not configuration |
| Existing CLI "run then exit" pattern | `--install-font`, `--version`, `--changelog`, `--diag` ([cli.py](yate/cli.py)): early return, no YateApp construction |
| Backup convention | [fonts.py:379](yate/services/fonts.py#L379) keeps `*.yate-bak` before writing config |
| Service-layer home | One-shot user-environment operations live in `yate/services/` (fonts.py is the same shape) |
| `--diag` already shows the user dir / extensions paths | diagnostics.py lines 231/366; diagnostics naturally reflect setup — no diagnostic code changes needed |

---

## 2. Frozen Decisions

1. **Option naming**: `--setup-defaults`, `--cleanup-defaults`; the two are
   mutually exclusive (argparse mutually exclusive group; passing both
   errors out with exit code 2).
2. **setup artifact layout**:

   ```text
   ~/.yate/
     yaterc                              # copy of the packaged yaterc.example
     themes/
       dracula_theme.example             # stays .example, not loaded
       ayu_theme.example
     extensions/
       example_ext.py.example
       yatesh_syntax.py.example
     data/                               # setup neither creates nor touches this
   ```

   Activation: rename to `*.py` (themes into `~/.yate/themes/`, extensions
   into `~/.yate/extensions/`); the **existing** default scan loads them on
   the next launch — no new loading logic is added.
3. **Overwrite policy (setup is idempotent; safe to re-run, including after
   version upgrades)**:
   - `yaterc`: if it exists, **skip** and say so (user config is never
     silently overwritten); only with `--force` is it overwritten, and the
     old file is first backed up as `yaterc.yate-bak` (following the fonts
     `.yate-bak` convention; an existing backup is not overwritten again,
     preserving the earliest version);
   - the four `*.example` templates: treated as yate-managed files,
     **always refreshed/overwritten** (re-running setup after a yate
     upgrade updates the templates; user customization should happen after
     renaming to `*.py`; `.example` is not the customization entry point —
     this is written into the file header comments and docs);
   - directories: created if missing, left alone if present.
4. **cleanup deletion scope**:
   - by default delete `yaterc`, `themes/`, `extensions/` (including
     everything the user renamed to `*.py` — that is the "wipe
     configuration" semantics);
   - **`data/` is preserved** (crash diagnostic logs are not configuration);
     only with `--include-data` is `data/` deleted as well;
   - other files/directories not created by yate (future extensions or
     user-created): left **untouched** by default, merely listed as
     "unknown, preserved" in the output;
   - if `~/.yate/` is empty after cleanup, delete it too; if non-empty,
     keep it.
5. **Dangerous-operation confirmation**: when stdin is a TTY, cleanup
   prompts `proceed? [y/N]`; anything other than y cancels (exit code 0,
   prints cancelled); when stdin is not a TTY (scripts/CI), without
   `--force` it refuses to run (exit code 2); `--force` skips the
   confirmation. setup needs no confirmation (only writes/refreshes,
   never deletes).
6. **No network, zero new dependencies**; only stdlib `shutil` / `pathlib` /
   `sys` / `dataclasses`.
7. **Testability**: service-layer functions take an explicit `base_dir`
   parameter (default `Path.home()/".yate"`); tests use
   TemporaryDirectory and do not monkeypatch `Path.home` (also avoiding
   interference with real home writes from `crash.install()`).

---

## 3. Module Design: `yate/services/user_setup.py`

Naming semantics: one-shot init/cleanup of the user directory (not
generic names like bootstrap/ops).

### 3.1 Data Structures

```python
@dataclass(frozen=True)
class SetupReport:
    base_dir: Path
    created_dirs: list[str]      # relative paths, e.g. "themes"
    installed_rc: bool           # whether yaterc was written this run
    rc_skipped: bool             # existed and no --force
    rc_backup: Path | None       # backup path when --force overwrote
    refreshed_templates: list[str]
    skipped_templates: list[str] # when the source is missing (incomplete install)

@dataclass(frozen=True)
class CleanupReport:
    base_dir: Path
    removed_files: list[str]
    removed_dirs: list[str]
    preserved: list[str]         # data/, unknown entries
    base_removed: bool           # whether the empty ~/.yate was removed
    cancelled: bool = False
```

### 3.2 Template Manifest (Single Source of Truth)

```python
# (source within the package (relative to package_root()), target path relative to ~/.yate)
_TEMPLATE_MAP = (
    ("resources/theme_examples/dracula_theme.example", "themes/dracula_theme.example"),
    ("resources/theme_examples/ayu_theme.example",     "themes/ayu_theme.example"),
)
# Extension examples are collected dynamically from bundled_extensions_dir()
# via glob("*.py.example"), avoiding hardcoded names and naturally picking
# up only .example (real built-in .py files in the same dir are never chosen).
```

`yaterc` always comes from `package_root() / "yaterc.example"`.
All source reads go through [paths.py](yate/paths.py),
automatically correct under PyInstaller onefile/onedir.

### 3.3 Functions

```python
def setup_defaults(*, force: bool = False,
                   base_dir: Path | None = None) -> SetupReport: ...

def cleanup_defaults(*, force: bool = False, include_data: bool = False,
                     base_dir: Path | None = None,
                     stdin=None, stdout=None) -> CleanupReport: ...
```

- All disk writes catch `OSError`: a single-file failure is recorded in the
  report's errors list (the dataclass gains `errors: list[str]`), and the
  rest continue; the CLI ultimately decides the exit code from errors
  (setup with errors → 1);
- file copies use `shutil.copyfile` (no permission bits copied; templates
  are read-only text; yaterc keeps normal file permissions after copy);
- cleanup uses `unlink()` / `shutil.rmtree()`; the list is built before
  deletion and, once confirmed, executed in one pass — nothing is deleted
  before confirmation;
- the confirmation prompt explicitly lists the entries to delete, the
  entries to preserve, and the meaning of `--include-data`.

### 3.4 CLI Wiring (cli.py)

argparse gains a mutually exclusive group and options:

```python
group = parser.add_mutually_exclusive_group()
group.add_argument("--setup-defaults", action="store_true",
                   help="create ~/.yate with a default yaterc and bundled "
                        "theme/extension *.example templates, then exit")
group.add_argument("--cleanup-defaults", action="store_true",
                   help="remove ~/.yate configuration (yaterc, themes, "
                        "extensions; data/ kept unless --include-data), then exit")
parser.add_argument("--force", action="store_true",
                    help="with --setup-defaults: overwrite an existing yaterc "
                         "(backup kept); with --cleanup-defaults: skip the "
                         "interactive confirmation")
parser.add_argument("--include-data", action="store_true",
                    help="with --cleanup-defaults: also delete ~/.yate/data")
```

In `main()`, placed at the same level as `--install-font` (before config
parsing and before the TUI import); print a human-readable report and exit:

- setup success 0 (rc skipped because it exists is still 0, noted in the
  output); IO errors 1;
- cleanup: cancelled 0; non-TTY without --force 2; completed 0; IO errors 1;
- `--include-data` combined with setup is ignored (help text already
  scopes its semantics), or left unenforced at the argparse layer and read
  only by cleanup in code.

`crash.install()` still runs first: it creates `~/.yate/data/`, so data
being recreated after cleanup is expected — logically, cleanup
preserves/deletes the pre-execution state; the report notes
"data/ is recreated on the next launch".

### 3.5 Output Examples

```text
$ yate --setup-defaults
yate user directory: C:\Users\i77\.yate
  created  themes/
  created  extensions/
  installed yaterc  (from yaterc.example)
  refreshed themes/dracula_theme.example
  refreshed themes/ayu_theme.example
  refreshed extensions/example_ext.py.example
  refreshed extensions/yatesh_syntax.py.example

edit yaterc to customize; rename a *.example to *.py to activate it.

$ yate --setup-defaults        # second run
  yaterc already exists (skipped; use --force to replace, backup kept)
  refreshed themes/dracula_theme.example
  ...

$ yate --cleanup-defaults
about to remove configuration under C:\Users\i77\.yate:
  yaterc
  themes/        (4 files)
  extensions/    (2 files)
preserved: data/ (crash logs; --include-data to remove)
proceed? [y/N]: y
removed. data/ is recreated automatically on the next launch.
```

---

## 4. Implementation Steps

1. Create `yate/services/user_setup.py`: dataclasses, template manifest,
   setup/cleanup functions (with confirmation logic and error collection).
2. cli.py: mutually exclusive group + `--force` / `--include-data` + two
   early-return branches, epilog examples.
3. Add `tests/test_user_setup.py`; extend `tests/test_cli.py`
   (Section 5).
4. Full pytest + pyright strict.
5. Documentation sync (Section 6).
6. Manual verification (PowerShell + a temporary
   `HOME`/`USERPROFILE`, or carefully run the cleanup confirmation as the
   current user; prefer isolated environment variables unrelated to
   `--yaterc` — service-layer tests already cover real IO, so manual
   checks only verify the CLI surface).

---

## 5. Test Plan (`tests/test_user_setup.py` + CLI cases)

Service layer (all using `tmp_path` as `base_dir`; real package resources
as template sources):

**setup**:

- After running in an empty directory: `yaterc` content is byte-identical
  to the packaged `yaterc.example`; the 4 `.example` files exist under
  `themes/` and `extensions/`; no `*.py` is copied into extensions (assert
  python_lsp/csharp_highlight are absent); no `data/`;
- idempotency: a second run does not error; `yaterc` is marked skipped;
  template content is refreshed (tamper with a template file and re-run to
  see it restored to the packaged version);
- `--force`: a customized yaterc is overwritten and its old content
  appears in `yaterc.yate-bak`; forcing again does not overwrite the
  existing backup;
- missing source: simulate a missing template source (monkeypatch the
  template manifest) → report.errors is non-empty and other files are
  written as usual;
- unwritable target directory (hard to simulate a permission error on
  Windows: trigger OSError by occupying the `themes` path with an
  existing **file**) → errors are collected, no exception raised.

**cleanup**:

- Pre-seed yaterc + themes/*.example + a user-renamed themes/dracula.py +
  extensions/* + data/crash-x.err: after default cleanup the first three
  are all deleted and `data/crash-x.err` is preserved;
- `include_data=True`: data is deleted too; if `~/.yate` becomes empty the
  base directory is removed with `base_removed=True`;
- unknown entries preserved: manually create `~/.yate/notes.txt`; after
  cleanup it is still there, appears in preserved, and the base directory
  is not removed;
- confirmation logic: pass a fake stdin (StringIO): `"y\n"` executes;
  `"n\n"`/`""` yields cancelled=True with files intact; non-TTY without
  force → raises/returns a refusal, CLI maps it to exit code 2 (the
  service layer uses a dedicated exception `ConfirmationRequiredError`,
  which the CLI catches and converts to exit code 2);
- non-existent `~/.yate`: cleanup returns an empty report without error
  (exit 0).

**CLI** (test_cli.py, patching `user_setup.setup_defaults` and friends to
avoid touching the real home):

- `main(["--setup-defaults"])` returns 0, the function is called, and
  YateApp is not constructed;
- `--setup-defaults --cleanup-defaults` → SystemExit code 2;
- `--cleanup-defaults --force` passes through `force=True`;
- `--include-data` passes through;
- help text contains both new options.

```powershell
python -m pytest tests/test_user_setup.py tests/test_cli.py -v
python -m pytest tests/ -v
```

---

## 6. Documentation Updates

| File | Content |
|------|------|
| `yate/resources/manual.zh.md` / `manual.en.md` | Add "quick init" at the start of the configuration chapter: `yate --setup-defaults` one-shot directory/template creation, the rename-to-activate mechanism, `--cleanup-defaults` and the data-preservation policy |
| `yate/yaterc.example` | Add a header comment line: this file can be installed automatically via `yate --setup-defaults` |
| `yate/docs/themes.zh.md` / `themes.en.md` | Before the manual copy commands of "Method E: template install", add the shortcut `yate --setup-defaults` (manual commands kept, noted as equivalent) |
| `yate/docs/yaterc.zh.md` / `yaterc.en.md` | Add setup/cleanup to the config-file location chapter |
| `README.md` / `README.zh.md` | Add one init command line to Quick Start |
| `yate/cli.py` epilog | Add `yate --setup-defaults` / `--cleanup-defaults` examples |
| `.trae/documents/setup-defaults-plan.md` | This document |

The template files themselves (dracula/ayu `.example`, extensions
`*.example`) gain a header comment line: "installed by
`yate --setup-defaults`; rename to .py to activate; this file is refreshed
and overwritten when setup is re-run after an upgrade — do not customize
in this file."

---

## 7. File Change List

| File | Operation | Description |
|------|------|------|
| `yate/services/user_setup.py` | Add | setup/cleanup service layer, template manifest, report dataclasses, confirmation exception |
| `yate/cli.py` | Modify | Mutually exclusive options, `--force`/`--include-data`, early-return branches, epilog |
| `tests/test_user_setup.py` | Add | All service-layer scenarios |
| `tests/test_cli.py` | Modify | Argument mutual exclusion / pass-through / exit codes |
| `yate/resources/theme_examples/*.example` | Modify | Header comments for install/refresh notes |
| `yate/extensions/example_ext.py.example`, `yatesh_syntax.py.example` | Modify | Same as above |
| `yate/yaterc.example` | Modify | Header setup hint |
| `manual.zh/en.md`, `themes.zh/en.md`, `yaterc.zh/en.md`, `README(.zh).md` | Modify | Documentation sync |
| `.trae/documents/setup-defaults-plan.md` | Add | This document |

**Not changed**: any loading logic for themes/extensions/yaterc (cli.py's
existing default scans, config.py, app.py extension loading), paths.py,
the PyInstaller spec, or the `~/.yate/data` write logic.

---

## 8. Possible Future Extensions

- `--setup-defaults --theme dracula`: after setup, rename-activate a
  template directly and write it into yaterc (not in this plan, keeping
  the simple "rename to activate" mental model);
- cleanup dry-run support (print what would be deleted only);
- `yate --install-theme <name>` single-template install (echoes Section 10
  of the themes plan);
- write the setup report to `~/.yate/data/setup.log` to ease troubleshooting
  install issues.
