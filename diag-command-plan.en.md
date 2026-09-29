# `--version` and `--diag` Diagnostic Command Implementation Plan

> **Implementation status (verified 2026-09-22): ✅ Implemented.**
>
> - `yate/diagnostics.py` provides `format_report(editor, *, color=False)` and
>   `print_report(editor)`; the section registry has **12 sections**: system /
>   terminal / shell / paths / yaterc / config / themes / syntax / extensions /
>   lsp / fonts / packages (**no `dap` section**, because DAP is not implemented, see
>   `dap-support-plan.md`).
>   **(2026-09-28 verification correction)**: ① `version_lines()` is **not** in `diagnostics.py`;
>   it is at `yate/cli.py:24` (later moved from diagnostics down to cli in `44b67ea`);
>   `diagnostics.py:61/105` only has `format_report` / `print_report`;
>   ② both functions take **`editor` (an `Editor`), not `app`** — after the layered refactor,
>   diagnostics read from `Editor`, and the CLI call site is
>   `diagnostics.print_report(app.editor)` (`yate/cli.py:330`).
>   The 12-section division and the "no dap section" fact still hold as verified
>   (`diagnostics.py:163-430` has 12 `_section_*` functions in total).
> - `yate/cli.py`: `--version` produces multi-line output (yate / Python / platform);
>   `--diag` goes through the same construction path as a normal start (`YateApp(...)` →
>   `load_startup_services()` → print report → exit, without entering the TUI).
> - `load_startup_services()` and the `LspManager.configs()` read-only accessor have both landed.
>   **(2026-09-28 verification correction)**: that method is **not on `YateApp`** — after the
>   layered refactor it lives at `yate/editor.py:1525` (`Editor.load_startup_services`), called
>   by `Editor.on_mount` (`editor.py:258`); the `--diag` path calls
>   `app.editor.load_startup_services()` (`yate/cli.py:329`).
>   `LspManager.configs()` is verified to still exist (`yate/editor_lsp/manager.py:131`),
>   along with `config_names()` (:128) and `states()` (:147).
> - Not implemented (follow-up directions in §6 of this document): `--diag --check`,
>   the `:diag` in-app command, crash/trace status lines, configurable redaction list.

> Add two command-line exits to yate that do not start the TUI:
> - `yate --version`: print basic version information (yate / Python / operating system)
> - `yate --diag`: print full configuration and environment diagnostics for one-shot info
>   collection when reporting issues
>
> All information comes from the real interfaces of existing repo modules; no probing logic
> is reimplemented.

---

## 1. Current State (Based on Code Facts)

### 1.1 `--version` Current State

[yate/cli.py](yate/cli.py#L95) line 95:

```python
parser.add_argument("--version", action="version", version=f"yate {__version__}")
```

It only prints one line, `yate 0.1.0` — too little information.

### 1.2 Existing Interfaces Available for Reuse (No Reinventing)

| Diagnostic Info | Existing Source |
|----------|----------|
| yate version | `yate.__version__`; `pyproject.toml` declares `requires-python >= 3.12` (2026-09-28 verification: originally written as `>= 3.10`, but `pyproject.toml:10` is actually `>=3.12`, with `[tool.pyright] pythonVersion = "3.12"`); dependency `textual>=8.0` (still holds) |
| Package root / frozen mode | [paths.py](yate/paths.py): `package_root()`, `bundled_extensions_dir()`, `sys.frozen` / `sys._MEIPASS` |
| Python / OS | stdlib `sys`, `platform`, `importlib.metadata` |
| Terminal type | [fonts.py](yate/services/fonts.py#L126): `detect_terminal()` (identifies windows_terminal / vscode / iterm2 / apple_terminal / conhost) |
| Font | [fonts.py](yate/services/fonts.py#L141): `font_status()` → `has_nerd_font` / `installed_fonts` / `terminal` / `detail` |
| Integrated terminal shell | [shells.py](yate/editor_term/shells.py#L21): `resolve_shell(config.shell)` → actual `[executable, ...args]` |
| `:!` command shell | [shell.py](yate/services/shell.py#L53): `shell_name()` |
| yaterc location | [config.py](yate/config.py#L115): `user_config_path()`, `find_project_config()`, `default_rc_paths()`; load results in `config.sources` / `config.errors` |
| All config items | `YateConfig` dataclass: keymap / theme / tab_width / use_spaces / shell / terminal_height / show_hidden / extension_paths / disabled_extensions / theme_dirs / language_servers / sources / errors |
| Themes | `editor_view.theme.available()` (built-in + rc/theme-dir registered) |
| tree-sitter backend | [ts_backend/__init__.py](yate/editor_syntax/ts_backend/__init__.py): `ts_available()`; regex backend `available_filetypes()` |
| Extensions | [extensions.py](yate/services/extensions.py#L300): `ExtensionLoader.loaded` (`LoadedExtension.name/path/error`) |
| LSP servers | [manager.py](yate/editor_lsp/manager.py): `config_names()`, `states()`; `ServerConfig` (name/command/args/filetypes/language_ids/root_markers/env) |
| Crash reports | `~/.yate/data/crash-*.err` (on-disk directory of the previous crash feature stage) |

### 1.3 Key Constraints

- Extensions are only loaded in `YateApp.on_mount()` via `_load_extensions()` / `_register_configured_servers()`;
  constructing `YateApp` (headless usage already exists in tests) does not load extensions; `--diag` must
  trigger them explicitly.
- `LspManager._configs` is a private attribute and cannot be read cross-module under pyright strict;
  a public read-only accessor is needed.
- `ServerConfig.env` may contain tokens/secrets; on output, **values must be redacted**
  (show only key names).

---

## 2. Design

### 2.1 `--version` Output (Concise, Loads No Configuration)

```
yate 0.1.0
Python 3.11.5 (CPython)
Windows-11-10.0.22631-SP0
```

- Change to `store_true` and handle it **earliest** after `parse_args()` (before `--install-font`
  and config loading); after printing, `return 0`
- Output to stdout, exit code 0, consistent with convention

### 2.2 `--diag` Output (Plain Text, Sectioned, Suitable for Pasting into Issues)

```
yate 0.1.0 — diagnostics
========================================

[system]
  platform     : Windows-11-10.0.22631-SP0
  machine      : AMD64
  python       : 3.11.5 (CPython)
  executable   : C:\...\python.exe
  prefix       : C:\...
  frozen       : no

[terminal]
  detected     : windows_terminal
  isatty       : yes (stdout)
  TERM                = xterm-256color
  COLORTERM           = truecolor
  TERM_PROGRAM        = Windows Terminal
  TERM_PROGRAM_VERSION= 1.21
  WT_SESSION          = <set>

[shell]
  integrated   : C:\Program Files\PowerShell\7\pwsh.exe -NoLogo
  :! default   : cmd.exe

[paths]
  package root        : d:\Programming\yate\yate
  bundled extensions  : d:\Programming\yate\yate\extensions
  user dir (~/.yate)  : C:\Users\xxx\.yate
  crash data dir      : C:\Users\xxx\.yate\data (2 .err files)

[yaterc]
  user rc      : C:\Users\xxx\.yate\yaterc (exists)
  project rc   : not found
  actual load order :
    - C:\Users\xxx\.yate\yaterc
  load errors  : none

[config]
  keymap           = vsc
  theme            = mocha
  tab_width        = 4
  use_spaces       = True
  shell            = (default)
  terminal_height  = 12
  show_hidden      = False
  disabled_extensions = []
  extension_paths  = []
  theme_dirs       = []

[themes]
  available themes : frappe, latte, macchiato, mocha, my-custom

[syntax]
  tree-sitter : available (tree-sitter 0.25.x; grammars: python, bash)
  regex langs : bash, c, cpp, csharp, css, go, ...

[extensions]
  candidate dirs :
    bundled : d:\...\yate\extensions (2 scripts)
    user    : C:\Users\xxx\.yate\extensions (does not exist)
    project : d:\Programming\yate\extensions (does not exist)
  loaded :
    [ok]    python_lsp        d:\...\extensions\python_lsp.py
    [ok]    csharp_highlight  d:\...\extensions\csharp_highlight.py
    [error] broken_ext        d:\...\broken_ext.py
            ImportError: No module named 'xxx'

[lsp]
  python-lsp-server
    command      : pylsp
    args         : []
    filetypes    : py
    language_ids : {py: python}
    root markers : .git, pyproject.toml, setup.py
    state        : configured
    env keys     : (none)

[fonts]
  nerd font : yes
  installed : JetBrainsMono NFM (TrueType)
  terminal  : windows_terminal

[packages]
  textual                : 8.0.0
  tree-sitter            : 0.25.12
  tree-sitter-python     : 0.23.6
  tree-sitter-bash       : 0.23.9
```

Design points:

- **Plain text, fixed section order**: no format loss when redirecting to a file / pasting into
  an issue; no Rich dependency
- **Each section is independently best-effort**: an exception probing one section does not affect
  other sections' output (on exception, print `<probe failed: ...>`)
- **Zero side effects**: does not start LSP processes (servers are lazily started), does not change
  the terminal, does not install fonts
- **Redaction**: LSP `env` lists only key names; the yaterc source is not echoed (it is executable
  Python), only parsed config values are listed

---

## 3. Implementation Steps

### Step 1: Add `yate/diagnostics.py`

Precise naming (not *_ops/helpers), single responsibility: collect and format diagnostics.

```python
"""One-shot environment/configuration diagnostics for `yate --diag`."""

def version_lines() -> str:
    """yate/Python/platform basic information (used by --version)."""

def format_report(app: "YateApp") -> str:
    """Collect all diagnostic sections and return a plain-text report."""
```

Internally organized as private functions per section: `_section_system / _terminal / _shell / _paths /
_yaterc / _config / _themes / _syntax / _extensions / _lsp / _fonts /
_packages`, each returning `list[str]`, assembled uniformly by `format_report`;
each section builder is wrapped in an outer `try/except`, degrading to a one-line notice on failure.

Additional details:

- Package versions: `importlib.metadata.version("textual")`; on `PackageNotFoundError`, show
  `not installed`
- tree-sitter: when `ts_available()` is True, also query `tree-sitter / tree-sitter-python /
  tree-sitter-bash` versions
- Crash data directory: when present, count `crash-*.err` files and list the 5 most recent filenames
- Extensions section: candidate dirs come from the same path set as `app._load_extensions()`
  (`config.extension_paths`, `bundled_extensions_dir()`, `ext_dirs`,
  `cwd/extensions`, `~/.yate/extensions`, `ext_files`); load results read
  `app.extension_loader.loaded` (including the `error` field)
- LSP section: read configs via the `app.lsp.configs()` accessor added in Step 3,
  read state via `states()`; `env` outputs only `sorted(env.keys())`

### Step 2: Extract a Public Startup Loading Method (2026-09-28 verification: it landed in
`yate/editor.py`, not `yate/app.py`)

The two lines in `on_mount()`:

```python
self._load_extensions()
self._register_configured_servers()
```

Extract into a public method (eliminating the `--diag` path calling private methods):

```python
def load_startup_services(self) -> None:
    """Load extensions and register LSPs declared by yaterc (headless-safe: depends on no widget)."""
    self._load_extensions()
    self._register_configured_servers()
```

`on_mount()` changes to call this method; `--diag` calls it too. The two have zero logic
difference, guaranteeing "what diagnostics see = what an actual start loads".

### Step 3: `yate/editor_lsp/manager.py` — Add a Read-Only Accessor

```python
def configs(self) -> list[ServerConfig]:
    """Registered server configurations (read-only view, for diagnostics/status bar)."""
    return list(self._configs)
```

### Step 4: `yate/cli.py` — Argument and Branch

1. Change `--version` from argparse action to `store_true`
2. Add `--diag` (`store_true`; help text follows the existing bilingual style)
3. Adjust the `main()` flow:

```python
crash.install()
args = parse_args()

if args.version:
    print(diagnostics.version_lines())
    return 0

if args.install_font:
    ...  # existing logic untouched

# existing config/theme loading
...

if args.diag:
    app = YateApp(...)          # same construction path as normal start
    app.load_startup_services() # extension/LSP registration (headless-safe)
    print(diagnostics.format_report(app))
    return 0

app = YateApp(...)
app.run()
```

Note: currently the app is constructed last in cli; the `--diag` branch needs one construction
before that, while the normal branch keeps a single construction (use `if args.diag: ... return`
to return early, avoiding duplicate construction).

### Step 5: Tests

Extend the existing [tests/test_cli.py](tests/test_cli.py) (reusing the `_FakeApp` + patch style):

- `--version`: output contains `yate 0.1.0`, `Python`, and the platform string; exit code 0;
  assert `YateApp` was not constructed and config was not read
- `--diag`: patch `yate.app.YateApp` and
  `yate.diagnostics.format_report`; assert the report is printed, exit code 0, `run()` not called
- `-u NONE --diag`: the yaterc section of the report shows no rc loaded

Add `tests/test_diagnostics.py` (headless real `YateApp`, following
the approach in test_cli.py of constructing `YateApp(theme_name=...)` directly):

- `version_lines()` contains the three basic pieces of information
- `format_report()` contains all 12 section titles
- Construct an app with a temporary yaterc (`tab_width = 2`, etc.); the parsed values appear in the report
- A temporary extension script (write a bad file without `setup`, passed in via the `--ext`-equivalent
  path); after calling `load_startup_services()`, the report shows `[error]` and the error reason
- LSP env redaction: register a server with `env={"API_TOKEN": "secret123"}`;
  assert the output contains `API_TOKEN` and **does not contain** `secret123`
- When a section's internals raise an exception, the report is still fully generated
  (best-effort degradation)

---

## 4. Verification Plan

```powershell
# Unit tests
python -m pytest tests/test_cli.py tests/test_diagnostics.py -v
python -m pytest tests/ -v   # full regression (small changes in app/manager)

# Manual verification
yate --version
yate --diag
yate --diag -u NONE
yate --diag > diag.txt       # redirect to file, easy to attach to an issue
```

Expected:

- `--version`: three lines of basic information, exit code 0
- `--diag`: all 12 sections present; without yaterc, shows "not found / not loaded";
  extension errors visible; LSP env values invisible; does not enter the TUI

---

## 5. File Change List

| File | Operation | Description |
|------|------|------|
| `yate/diagnostics.py` | Add | Version info and `--diag` report collection/formatting |
| `yate/cli.py` | Modify | `--version` rework, add `--diag` and its branch |
| `yate/app.py` | Modify | Extract the public `load_startup_services()` method |
| `yate/editor_lsp/manager.py` | Modify | Add the `configs()` read-only accessor |
| `tests/test_cli.py` | Modify | `--version` / `--diag` CLI-level cases |
| `tests/test_diagnostics.py` | Add | Report content, redaction, best-effort cases |
| `.trae/documents/diag-command-plan.md` | Add | This document |

---

## 6. Follow-up Extension Directions

- `--diag --check`: for common problems (missing font, LSP command not in PATH, terminal without
  truecolor), emit `[!]` warnings and fix commands (e.g. `yate --install-font`)
- `yate :diag` in-app command: show the same report in OutputScreen (reuse `format_report`)
- Make the report redaction list configurable (by default covers env keys named
  token/key/secret/password)
