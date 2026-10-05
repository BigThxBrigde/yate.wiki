# Implementation Plan for `--version` and `--diag` Diagnostic Commands


> **Implementation status**: ✅ Implemented — 2026-10-05 full review: documentation claims are consistent with code artifacts.

>

> - `yate/diagnostics.py` provides `format_report(editor, *, color=False)` and

>   `print_report(editor)`, with a **12-section** registry: system /

>   terminal / shell / paths / yaterc / config / themes / syntax / extensions /

>   lsp / fonts / packages (**no `dap` section**, since DAP is not implemented; see

>   `dap-support-plan.md`).

>   **(2026-09-28 review correction)**: ① `version_lines()` is **not** in `diagnostics.py`;

>   it lives in `yate/cli.py:24` (later moved from diagnostics to cli via `44b67ea`),

>   `diagnostics.py:61/105` only has `format_report` / `print_report`;

>   ② both functions take **`editor` (`Editor`) rather than `app`** as argument — after the

>   layering refactor, diagnostics read from `Editor`, and the CLI call site is

>   `diagnostics.print_report(app.editor)` (`yate/cli.py:330`).

>   The 12-section split and the "no dap section" finding still hold

>   (`diagnostics.py:163-430` has 12 `_section_*` functions in total).

> - `yate/cli.py`: `--version` produces multi-line output (yate / Python / platform);

>   `--diag` follows the same construction path as a normal launch (`YateApp(...)` →

>   `load_startup_services()` → print report → exit, without entering the TUI).

> - `load_startup_services()` and the `LspManager.configs()` read-only accessor are both in place.

>   **(2026-09-28 review correction)**: this method is **not on `YateApp`** — after the

>   layering refactor it lives in `yate/editor.py:1525` (`Editor.load_startup_services`),

>   called by `Editor.on_mount` (`editor.py:258`); the `--diag` path call site is

>   `app.editor.load_startup_services()` (`yate/cli.py:329`).

>   `LspManager.configs()` is confirmed still present (`yate/editor_lsp/manager.py:131`),

>   alongside `config_names()` (:128) and `states()` (:147).

> - Not implemented (future directions in §6 of this document): `--diag --check`, the `:diag`

>   in-app command, crash/trace status line, configurable redaction list.



> Add two CLI exits for yate that do not launch the TUI:

> - `yate --version`: output basic version info (yate / Python / OS)

> - `yate --diag`: output full configuration and environment diagnostics, for one-click

>   info collection when reporting issues

>

> All information comes from real interfaces of existing repository modules; no probing

> logic is re-implemented.



---



## 1. Current State (based on code facts)



### 1.1 `--version` current state



](../../yate/cli.py#L95) line 95:



```python

parser.add_argument("--version", action="version", version=f"yate {__version__}")

```



Only outputs a single line `yate 0.1.0` — too little information.



### 1.2 Reusable existing interfaces (don't reinvent the wheel)



| Diagnostic info | Existing source |
|----------|----------|
| yate version | `yate.__version__`; `pyproject.toml` declares `requires-python >= 3.12` (2026-09-28 review: originally wrote `>= 3.10`, actually `pyproject.toml:10` is already `>=3.12`, `[tool.pyright] pythonVersion = "3.12"`), depends on `textual>=8.0` (still holds) |
| Package root / frozen mode | ](../../yate/paths.py): `package_root()`, `bundled_extensions_dir()`, `sys.frozen` / `sys._MEIPASS` |
| Python / OS | standard library `sys`, `platform`, `importlib.metadata` |
| Terminal type | ](../../yate/services/fonts.py#L126): `detect_terminal()` (recognizes windows_terminal / vscode / iterm2 / apple_terminal / conhost) |
| Fonts | ](../../yate/services/fonts.py#L141): `font_status()` → `has_nerd_font` / `installed_fonts` / `terminal` / `detail` |
| Integrated terminal shell | ](../../yate/editor_term/shells.py#L21): `resolve_shell(config.shell)` → actual `[executable, ...args]` |
| `:!` command shell | ](../../yate/services/shell.py#L53): `shell_name()` |
| yaterc location | ](../../yate/config.py#L115): `user_config_path()`, `find_project_config()`, `default_rc_paths()`; load results in `config.sources` / `config.errors` |
| All config items | `YateConfig` dataclass: keymap / theme / tab_width / use_spaces / shell / terminal_height / show_hidden / extension_paths / disabled_extensions / theme_dirs / language_servers / sources / errors |
| Theme | `editor_view.theme.available()` (built-in + rc/theme-dir registered) |
| tree-sitter backend | ](../../yate/editor_syntax/ts_backend/__init__.py): `ts_available()`; regex backend `available_filetypes()` |
| Extensions | ](../../yate/services/extensions.py#L300): `ExtensionLoader.loaded` (`LoadedExtension.name/path/error`) |
| LSP servers | ](../../yate/editor_lsp/manager.py): `config_names()`, `states()`; `ServerConfig` (name/command/args/filetypes/language_ids/root_markers/env) |
| Crash reports | `~/.yate/data/crash-*.err` (crash dump directory from the previous crash-feature phase) |



### 1.3 Key constraints



- Extensions are only loaded inside `YateApp.on_mount()` via `_load_extensions()` / `_register_configured_servers()`; constructing `YateApp` (headless usage already exists in tests) does not load extensions, so `--diag` must trigger it explicitly.

- `LspManager._configs` is a private attribute and cannot be read across modules under pyright strict, so a public read-only accessor must be added.

- `ServerConfig.env` may contain tokens/secrets; its **values must be redacted** when output (only the key names are shown).



---



## 2. Design



### 2.1 `--version` output (concise, loads no config)



```

yate 0.1.0

Python 3.11.5 (CPython)

Windows-11-10.0.22631-SP0

```



- Change to `store_true`, handled **earliest** after `parse_args()` (before `--install-font` and config loading); print then `return 0`

- Output to stdout, exit code 0, consistent with common conventions



### 2.2 `--diag` output (plain text, sectioned, suitable to paste into an issue)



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

  package root        : <worktree>\yate

  bundled extensions  : <worktree>\yate\extensions

  user dir (~/.yate)  : C:\Users\xxx\.yate

  crash data dir      : C:\Users\xxx\.yate\data (2 个 .err 文件)



[yaterc]

  user rc      : C:\Users\xxx\.yate\yaterc (存在)

  project rc   : 未找到

  实际加载顺序 :

    - C:\Users\xxx\.yate\yaterc

  加载错误     : 无



[config]

  keymap           = vsc

  theme            = mocha

  tab_width        = 4

  use_spaces       = True

  shell            = (默认)

  terminal_height  = 12

  show_hidden      = False

  disabled_extensions = []

  extension_paths  = []

  theme_dirs       = []



[themes]

  可用主题 : frappe, latte, macchiato, mocha, my-custom



[syntax]

  tree-sitter : 可用 (tree-sitter 0.25.x; grammars: python, bash)

  regex 语言  : bash, c, cpp, csharp, css, go, ...



[extensions]

  候选目录 :

    bundled : d:\...\yate\extensions (2 个脚本)

    user    : C:\Users\xxx\.yate\extensions (不存在)

    project : <worktree>\extensions (不存在)

  已加载 :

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

    env keys     : (无)



[fonts]

  nerd font : 是

  已安装    : JetBrainsMono NFM (TrueType)

  terminal  : windows_terminal



[packages]

  textual                : 8.0.0

  tree-sitter            : 0.25.12

  tree-sitter-python     : 0.23.6

  tree-sitter-bash       : 0.23.9

```



Design points:



- **Plain text, fixed section order**: redirecting to a file / pasting into an issue preserves formatting and does not depend on Rich

- **Each section is independent best-effort**: an exception probing one section does not affect other sections (print `<probe failed: ...>` on error)

- **Zero side effects**: does not start LSP processes (servers are lazily started), does not change the terminal, does not install fonts

- **Redaction**: LSP `env` only lists key names; does not echo yaterc source (it is executable Python), only lists parsed config values



---



## 3. Implementation Steps



### Step 1: Add `yate/diagnostics.py`



Use a precise name (not *_ops/helpers), single responsibility: collect and format diagnostic info.



```python

"""One-shot environment/configuration diagnostics for `yate --diag`."""





def version_lines() -> str:

    """yate/Python/platform basic info (used by --version)."""





def format_report(app: "YateApp") -> str:

    """Collect all diagnostic sections and return a plain-text report."""

```



Internally organize private functions per section: `_section_system / _terminal / _shell / _paths /

_yaterc / _config / _themes / _syntax / _extensions / _lsp / _fonts /

_packages`, each returning `list[str]`, assembled uniformly by `format_report`;

each section builder is wrapped in a `try/except` and degrades to a one-line hint on failure.



Additional details:



- Package versions: `importlib.metadata.version("textual")`; show `未安装` when `PackageNotFoundError`

- tree-sitter: only query `tree-sitter / tree-sitter-python / tree-sitter-bash` versions when `ts_available()` is True

- crash data dir: when present, count `crash-*.err` files and list the most recent 5 filenames

- extensions section: candidate directories come from the same path set as `app._load_extensions()`

  (`config.extension_paths`, `bundled_extensions_dir()`, `ext_dirs`,

  `cwd/extensions`, `~/.yate/extensions`, `ext_files`); load results read from

  `app.extension_loader.loaded` (includes the `error` field)

- LSP section: read config via `app.lsp.configs()` added in Step 3,

  read state via `states()`; `env` only outputs `sorted(env.keys())`



### Step 2: Extract a public startup-loading method (2026-09-28 review: the landing location is `yate/editor.py`, not `yate/app.py`)



The two lines in `on_mount()`:



```python

self._load_extensions()

self._register_configured_servers()

```



Extract into a public method (eliminating the problem of the `--diag` path calling a private method):



```python

def load_startup_services(self) -> None:

    """Load extensions and register yaterc-declared LSPs (headless-safe: depends on no widget)."""

    self._load_extensions()

    self._register_configured_servers()

```



`on_mount()` is changed to call this method; `--diag` calls it too. The logic is identical,

ensuring "what the diagnostics show = what actually gets loaded on startup".



### Step 3: `yate/editor_lsp/manager.py` — add a read-only accessor



```python

def configs(self) -> list[ServerConfig]:

    """Registered server configs (read-only view, for diagnostics/status bar)."""

    return list(self._configs)

```



### Step 4: `yate/cli.py` — arguments and branching



1. Change `--version` from an argparse action to `store_true`

2. Add `--diag` (`store_true`, help text follows the existing Chinese/English style)

3. Adjust `main()` flow:



```python

crash.install()

args = parse_args()



if args.version:

    print(diagnostics.version_lines())

    return 0



if args.install_font:

    ...  # existing logic unchanged



# existing config/theme loading

...



if args.diag:

    app = YateApp(...)          # same construction path as normal launch

    app.load_startup_services() # extension/LSP registration (headless-safe)

    print(diagnostics.format_report(app))

    return 0



app = YateApp(...)

app.run()

```



Note: currently the app is constructed at the end of cli; the `--diag` branch needs to construct

it once before that. The normal branch keeps a single construction (use `if args.diag: ... return`

to return early, without constructing twice).



### Step 5: Tests



Extend the existing ](../../tests/test_cli.py) (following the `_FakeApp` + patch style):



- `--version`: output contains `yate 0.1.0`, `Python`, platform string; exit code 0;

  assert `YateApp` is not constructed and config is not read

- `--diag`: patch `yate.app.YateApp` and

  `yate.diagnostics.format_report`, assert the report is printed, exit code 0, `run()` is not called

- `-u NONE --diag`: the yaterc section in the report shows no rc loaded



Add `tests/test_diagnostics.py` (headless real `YateApp`, following the

approach in test_cli.py of constructing `YateApp(theme_name=...)` directly):



- `version_lines()` contains the three basic pieces of info

- `format_report()` contains all 12 section titles

- Construct app with a temp yaterc (`tab_width = 2` etc.); the parsed values appear in the report

- Temp extension script (write a bad file with no `setup`, passed via the `--ext`-equivalent path),

  after calling `load_startup_services()`, the report shows `[error]` with the error reason

- LSP env redaction: register a server with `env={"API_TOKEN": "secret123"}`,

  assert the output contains `API_TOKEN` and does **not** contain `secret123`

- When a section throws internally, the report is still generated completely (best-effort degradation)



---



## 4. Verification Plan



```powershell

# Unit tests

python -m pytest tests/test_cli.py tests/test_diagnostics.py -v

python -m pytest tests/ -v   # full regression (app/manager have minor changes)



# Manual verification

yate --version

yate --diag

yate --diag -u NONE

yate --diag > diag.txt       # redirect to file, convenient to attach with an issue

```



Expected:



- `--version` three lines of basic info, exit code 0

- `--diag` all 12 sections present; shows "not found/not loaded" when no yaterc;

  extension errors visible; LSP env values invisible; does not enter TUI



---



## 5. File Change List



| File | Operation | Description |
|------|------|------|
| `yate/diagnostics.py` | Add | Version info and `--diag` report collection/formatting |
| `yate/cli.py` | Modify | `--version` revamp, add `--diag` and its branch |
| `yate/app.py` | Modify | Extract `load_startup_services()` public method |
| `yate/editor_lsp/manager.py` | Modify | Add `configs()` read-only accessor |
| `tests/test_cli.py` | Modify | `--version` / `--diag` CLI-layer cases |
| `tests/test_diagnostics.py` | Add | Report content, redaction, best-effort cases |
| `.trae/documents/diag-command-plan.md` | Add | This document |



---



## 6. Future Extensible Directions



- `--diag --check`: for common problems (missing font, LSP command not in PATH, terminal without truecolor support)

  give a `[!]` warning and a fix command (e.g. `yate --install-font`)

- `yate :diag` in-app command: display the same report in OutputScreen (reuse `format_report`)

- Make the report's redaction list configurable (default covers env keys named token/key/secret/password)
