# `--setup-defaults` / `--cleanup-defaults` User Configuration Initialization and Cleanup Plan



> **Implementation status**: ✅ Implemented — verified in full on 2026-10-05: documentation claims are consistent with code artifacts.

>

> - `yate/services/user_setup.py` is in place (`SetupReport` / `CleanupReport`,
>
>   `setup_defaults` / `cleanup_defaults`, template manifest, confirmation exceptions).
>
> - `yate/cli.py` has mutually exclusive `--setup-defaults` / `--cleanup-defaults`, plus
>
>   `--force` / `--include-data` with early-return branches (both options have examples in the epilog).
>
> - Tests: `tests/test_user_setup.py` (service layer) and `tests/test_cli.py` (mutual exclusion / pass-through /
>
>   exit codes) are covered; the manual and README gained a "Quick Initialization" section.
>
> - Templates bundled with the package expanded: `_TEMPLATE_MAP` covers `resources/theme_examples/*.example`,
>
>   extension examples are dynamically collected by `bundled_extensions_dir()` globbing `*.py.example`
>
>   (currently contains `example_ext.py.example` and `yatesh_syntax.py.example`).



## Deviations from the current implementation (write-back, 2026-09-22)



- **§1 line-number references have drifted** (`config.py` / `cli.py` / `app.py` / `crash.py`, etc.);
  re-locate against current code when reading or implementing; `yate/crash.py` has been merged into `yate/logs.py`.

- **§3.2 template manifest** (actual constants in `yate/services/user_setup.py`):

  `RC_TEMPLATE = "yaterc.example"`;

  `_THEME_TEMPLATES = ("dracula_theme.example", "ayu_theme.example")`;

  extension examples are dynamically collected by `bundled_extensions_dir().glob("*.py.example")`

  (currently includes `example_ext.py.example` and `yatesh_syntax.py.example`).

- **§3.1 / §3.3 dataclasses**: `SetupReport` / `CleanupReport` already include

  `refreshed_templates` / `skipped_templates` fields, consistent with the plan.

- **§5 tests**: `tests/test_user_setup.py` exists; global isolation is provided by

  `tests/conftest.py::isolated_home`.

- **§3.4 output example**: CLI help text and epilog examples are in place; wording and examples differ slightly.



> Two new CLI sub-features (both "exit after execution", do not launch the TUI):
>
> - `yate --setup-defaults`: create `~/.yate/`, emit the default `yaterc`, and copy the
>
>   bundled theme and extension examples into `~/.yate/themes/`, `~/.yate/extensions/`
>
>   **keeping their original `.example` suffix** — staying `.example` means they are not
>
>   auto-scanned and loaded; the user renames them to `*.py` to activate;
>
> - `yate --cleanup-defaults`: delete the configuration under `~/.yate/`
>
>   (yaterc, themes, extensions), keeping `data/` crash logs by default.



---

## 1. Current State (based on code facts)



| Fact | Evidence |
|------|------|
| User config root | `~/.yate/`, ](../../yate/config.py#L115-L117) `user_config_path()` = `~/.yate/yaterc` |
| Default yaterc loading | ](../../yate/config.py#L136) `default_rc_paths()`: loaded only if user rc exists; absence is not an error |
| Default theme scan dirs | ](../../yate/cli.py#L175-L178): `./themes`, `~/.yate/themes`; dir scan globs only `*.py`, so `.example` is naturally not loaded |
| Default extension scan dirs | ](../../yate/app.py#L1805-L1811): `./extensions`, `~/.yate/extensions`, loads only `*.py` |
| Bundled yaterc template | `yate/yaterc.example` (package root; contains effective defaults keymap/theme + extensive teaching comments, suitable as the initial rc) |
| Bundled theme templates (already present) | `yate/resources/theme_examples/dracula_theme.example`, `ayu_theme.example` |
| Bundled extension examples | `yate/extensions/example_ext.py.example`, `yatesh_syntax.py.example` (same dir also holds real built-in extensions `*.py`, **must never be copied**) |
| Unified package resource entry | ](../../yate/paths.py) `package_root()` (supports PyInstaller frozen), `bundled_extensions_dir()` |
| `~/.yate/data/` is runtime data | [crash.py:53-54](yate/crash.py#L53-L54): crash logs `crash-*.err`, auto-cleaned on healthy exit; diagnostic evidence, not configuration |
| Existing "exit after execution" CLI pattern | `--install-font`, `--version`, `--changelog`, `--diag` (](../../yate/cli.py)), early return, no YateApp constructed |
| Backup convention | ](../../yate/services/fonts.py#L379) leave `*.yate-bak` before writing config |
| Service layer ownership | one-off user environment operations live in `yate/services/` (homomorphic with fonts.py) |
| `--diag` already shows user dir / extensions paths | diagnostics.py lines 231/366; diagnostics naturally reflect post-setup, no diagnostic code change needed |



---

## 2. Frozen Scope



1. **Option naming**: `--setup-defaults`, `--cleanup-defaults`, mutually exclusive

   (argparse mutually exclusive group; passing both errors out with exit code 2).

2. **Setup artifact layout**:



   ```text

   ~/.yate/

     yaterc                              # copy of the in-package yaterc.example

     themes/

       dracula_theme.example             # keep .example, not loaded

       ayu_theme.example

     extensions/

       example_ext.py.example

       yatesh_syntax.py.example

     data/                               # not created or touched by setup

   ```



   Activation: rename to `*.py` (themes into `~/.yate/themes/`, extensions into

   `~/.yate/extensions/`), loaded automatically by the **existing** default scan on next launch —

   no new loading logic added.

3. **Overwrite strategy (setup is idempotent, can be re-run anytime / on version upgrade)**:

   - `yaterc`: if it already exists, **skip** and notify (user config is never silently overwritten);

     with `--force` it is overwritten, and the old file is backed up to

     `yaterc.yate-bak` before overwrite (reusing fonts' `.yate-bak` convention; an existing

     backup is not overwritten, preserving the earliest version);

   - the four `*.example` templates: treated as yate-managed files, **always refreshed/overwritten**

     (re-running setup after upgrading yate updates the templates; user customization should rename

     to `*.py` first then edit — `.example` is not a customization entry, stated in the file-header

     comment and docs);

   - directories: create if missing, leave untouched if present.

4. **cleanup removal scope**:

   - by default removes `yaterc`, `themes/`, `extensions/` (including all user-renamed `*.py`

     contents — this is the semantics of "clear configuration");

   - **keep `data/`** (crash diagnostic logs are not configuration); only with `--include-data`

     is `data/` also removed;

   - other non-yate-created files/dirs (future extensions or user-created): left untouched by default,

     only listed in output as "unknown, preserved";

   - if `~/.yate/` becomes an empty directory after cleanup, remove it too; keep it if non-empty.

5. **Dangerous-operation confirmation**: cleanup prompts

   `proceed? [y/N]` when stdin is a TTY; anything other than y cancels (exit code 0, prints cancelled);

   when stdin is not a TTY (script/CI) and `--force` is absent, refuse to run (exit code 2);

   `--force` skips confirmation. setup needs no confirmation (only writes/refreshes, no deletion).

6. **No network, zero new dependencies**; only stdlib `shutil` / `pathlib` / `sys` /

   `dataclasses`.

7. **Testability**: service-layer functions take an explicit `base_dir` parameter (default

   `Path.home()/".yate"`), tests use TemporaryDirectory, do not monkeypatch

   `Path.home` (also avoids interfering with `crash.install()`'s real home writes).



---

## 3. Module Design: `yate/services/user_setup.py`



Naming semantics: one-off initialization/cleanup of the user directory (not a generic name like bootstrap/ops).



### 3.1 Data Structures



```python

@dataclass(frozen=True)

class SetupReport:

    base_dir: Path

    created_dirs: list[str]      # relative paths, e.g. "themes"

    installed_rc: bool           # whether yaterc was written this run

    rc_skipped: bool             # already existed and not --force

    rc_backup: Path | None       # backup path when overwritten via --force

    refreshed_templates: list[str]

    skipped_templates: list[str] # when source is missing (incomplete install)





@dataclass(frozen=True)

class CleanupReport:

    base_dir: Path

    removed_files: list[str]

    removed_dirs: list[str]

    preserved: list[str]         # data/, unknown entries

    base_removed: bool           # whether empty ~/.yate dir was deleted

    cancelled: bool = False

```



### 3.2 Template Manifest (single source of truth)



```python

# (in-package source (relative to package_root()), target path relative to ~/.yate)

_TEMPLATE_MAP = (

    ("resources/theme_examples/dracula_theme.example", "themes/dracula_theme.example"),

    ("resources/theme_examples/ayu_theme.example",     "themes/ayu_theme.example"),

)

# Extension examples are dynamically globbed via bundled_extensions_dir() glob("*.py.example"),

# avoiding hard-coded filenames and naturally picking up only .example (real built-in .py in the

# same dir never qualify).

```



`yaterc` always comes from `package_root() / "yaterc.example"`.

All source reads go through ](../../yate/paths.py),

correct automatically under PyInstaller onefile/onedir.



### 3.3 Functions



```python

def setup_defaults(*, force: bool = False,

                   base_dir: Path | None = None) -> SetupReport: ...





def cleanup_defaults(*, force: bool = False, include_data: bool = False,

                     base_dir: Path | None = None,

                     stdin=None, stdout=None) -> CleanupReport: ...

```



- All disk writes catch `OSError`: a single file failure is recorded into the report's errors list

  (dataclasses add `errors: list[str]`), the rest continues; the CLI finally decides the

  exit code based on errors (setup with errors → 1);

- file copy uses `shutil.copyfile` (does not copy permission bits; templates are read-only text;

  yaterc keeps normal file permissions after copy);

- cleanup uses `unlink()` / `shutil.rmtree()`; list the manifest before deletion and execute all at once

  after confirmation, never delete anything before confirmation;

- the confirmation prompt text clearly lists the entries to be removed, the entries preserved, and the meaning of `--include-data`.



### 3.4 CLI Wiring (cli.py)



argparse adds a mutually exclusive group and options:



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



In `main()`, place it at the same level as `--install-font` (before config parsing, before TUI import),

print a human-readable report then exit:



- setup success 0 (rc skipped due to existing is still 0, noted in output); IO error 1;

- cleanup: cancelled 0; non-TTY without --force 2; completed 0; IO error 1;

- `--include-data` passed alongside setup is ignored (help text already limits its semantics), or not enforced

  at the argparse layer, only read by cleanup in code.



`crash.install()` still runs first: it creates `~/.yate/data/`, so data being recreated after cleanup is

expected behavior — cleanup logically preserves/deletes the pre-execution state; the report notes

"data/ is recreated on the next launch".



### 3.5 Output Examples



```text

$ yate --setup-defaults

yate user directory: C:\Users\<user>\.yate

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

about to remove configuration under C:\Users\<user>\.yate:

  yaterc

  themes/        (4 files)

  extensions/    (2 files)

preserved: data/ (crash logs; --include-data to remove)

proceed? [y/N]: y

removed. data/ is recreated automatically on the next launch.

```



---

## 4. Implementation Steps



1. New `yate/services/user_setup.py`: dataclasses, template manifest,

   setup/cleanup functions (with confirmation logic and error collection).

2. cli.py: mutually exclusive group + `--force` / `--include-data` + two early-return branches,

   epilog examples.

3. New `tests/test_user_setup.py`; extend `tests/test_cli.py`

   (section 5).

4. Full pytest + pyright strict.

5. Sync docs (section 6).

6. Manual verification (PowerShell + temporary `HOME`/`USERPROFILE` or directly current user —

   beware cleanup confirmation; recommend the isolated-env-var approach unrelated to `--yaterc` —

   service-layer tests already cover real IO, manual only verifies CLI surface).



---

## 5. Test Plan (`tests/test_user_setup.py` + cli cases)



Service layer (all using `tmp_path` as `base_dir`, template sources from real package resources):



**setup**:



- on empty dir: `yaterc` content byte-identical to in-package `yaterc.example`;

  the 4 `.example` under `themes/`, `extensions/` exist; no `*.py` copied into

  extensions (assert python_lsp/csharp_highlight do not appear); no `data/`;

- idempotent: second run no error; `yaterc` marked skipped; template content refreshed

  (tamper a template then re-run recovers the in-package version);

- `--force`: custom yaterc overwritten, old content appears in `yaterc.yate-bak`;

  a second force does not overwrite the existing backup;

- source missing: simulate a template source not existing (monkeypatch the manifest) → report.errors

  non-empty, other files written as usual;

- target dir not writable (permission errors are hard to forge on Windows: use an already-existing

  **file** occupying the `themes` path to trigger OSError) → collect error without raising.



**cleanup**:



- preset yaterc + themes/*.example + a user-renamed themes/dracula.py +

  extensions/* + data/crash-x.err: default cleanup removes all three,

  `data/crash-x.err` preserved;

- `include_data=True`: data also deleted; `~/.yate` becomes empty so base dir removed,

  `base_removed=True`;

- unknown entry preserved: manually create `~/.yate/notes.txt`, still there after cleanup, appears in

  preserved, base dir not removed;

- confirmation logic: pass a fake stdin (StringIO): `"y\n"` executes, `"n\n"`/`""`

  cancelled=True and files still present; non-TTY without force → raises/returns rejection, CLI layer

  exit code 2 (service layer uses an explicit `ConfirmationRequiredError`, CLI catches and converts to exit code 2);

- non-existent `~/.yate`: cleanup returns empty report, no error (exit 0).



**CLI** (test_cli.py, patch `user_setup.setup_defaults` etc. to avoid touching

real home):



- `main(["--setup-defaults"])` returns 0, function called, YateApp not constructed;

- `--setup-defaults --cleanup-defaults` → SystemExit code 2;

- `--cleanup-defaults --force` passes through `force=True`;

- `--include-data` passes through;

- help text contains the two new options.



```powershell

python -m pytest tests/test_user_setup.py tests/test_cli.py -v

python -m pytest tests/ -v

```



---

## 6. Documentation Updates



| File | Content |
|------|------|
| `yate/resources/manual.zh.md` / `manual.en.md` | Add "Quick Initialization" at the start of the config chapter: `yate --setup-defaults` one-click creates dirs/templates, the rename-to-activate mechanism, `--cleanup-defaults` and the data-preservation policy |
| `yate/yaterc.example` | Add a header comment line: this file can be auto-installed via `yate --setup-defaults` |
| `yate/docs/themes.zh.md` / `themes.en.md` | Before the manual copy command in "Method E: Template Installation", add the shortcut `yate --setup-defaults` (manual command retained, noted as equivalent) |
| `yate/docs/yaterc.zh.md` / `yaterc.en.md` | Add setup/cleanup to the config-file-location chapter |
| `README.md` / `README.zh.md` | Quick Start gains one line for the init command |
| `yate/cli.py` epilog | Add `yate --setup-defaults` / `--cleanup-defaults` examples |
| `.trae/documents/setup-defaults-plan.md` | This document |



The template files themselves (dracula/ayu `.example`, extensions `*.example`) gain a header comment

line: "Installed by `yate --setup-defaults`; rename to .py to activate; this file is refreshed/overwritten

when setup is re-run on upgrade — do not customize in this file."



---

## 7. File Change List



| File | Action | Description |
|------|------|------|
| `yate/services/user_setup.py` | Added | setup/cleanup service layer, template manifest, report dataclasses, confirmation exceptions |
| `yate/cli.py` | Modified | mutually exclusive options, `--force`/`--include-data`, early-return branches, epilog |
| `tests/test_user_setup.py` | Added | all service-layer scenarios |
| `tests/test_cli.py` | Modified | option mutual exclusion / pass-through / exit codes |
| `yate/resources/theme_examples/*.example` | Modified | add install/refresh note header comment |
| `yate/extensions/example_ext.py.example`, `yatesh_syntax.py.example` | Modified | same as above |
| `yate/yaterc.example` | Modified | add setup hint header |
| `manual.zh/en.md`, `themes.zh/en.md`, `yaterc.zh/en.md`, `README(.zh).md` | Modified | doc sync |
| `.trae/documents/setup-defaults-plan.md` | Added | this document |



**Not changed**: any loading logic for themes/extensions/yaterc (cli.py's existing default scan,

config.py, app.py extension loading), paths.py, PyInstaller spec, `~/.yate/data`

write logic.



---

## 8. Future Extensible Directions



- `--setup-defaults --theme dracula`: after setup, directly rename a template to activate and write it into yaterc (not done in this plan, keeping the simple "rename to activate" mental model);

- cleanup supports dry-run (only print what would be deleted);

- `yate --install-theme <name>` single-template install (echoes section 10 of the theme plan);

- setup report written to `~/.yate/data/setup.log` to ease installation troubleshooting.
