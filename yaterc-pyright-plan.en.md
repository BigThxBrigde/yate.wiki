# yate: yaterc configuration system + strict pyright type checking + VSCode-style redesign + keymap rename to vsc

> **Implementation status**: ✅ Implemented — full verification on 2026-10-05: the documentation's self-description is consistent with the code artifacts.

>

> - **yaterc**: `yate/config.py` has implemented user-level + project-level layering, `-u/--rc` (including `NONE`), `yate.map/unmap/alias_command`, and unknown-option warnings.

> - **keymap rename**: `yate/keymaps/vsc.py` is the current module (`keymaps/normal.py` no longer exists); `normal` is retained as a silent alias.

> - **UI**: VSCode-style sidebar/breadcrumbs/flat status bar, command palette and quick-open (`yate/editor_view/palette.py`), and welcome page have all been implemented.

> - **pyright**: `pyproject.toml` uses `typeCheckingMode = "strict"`, `include = ["yate", "tools", "tests"]` (stricter than the basic/override approach in §4 of this document), currently 0 diagnostics.

> - **Outdated content**: The "single VSCode Dark Modern theme constants" described in §3 have been replaced by a later theme system (8 built-in + templates + Textual theme bridge; see `themes-expansion-plan.md` / `overlay-theme-consistency-plan.md`).

## Differences from current implementation (writeback, 2026-09-22)

- **§4 pyright**: Upgraded from "basic + directory-level `overrides`" to global `typeCheckingMode = "strict"`, `include = ["yate", "tools", "tests"]`, targeting zero diagnostics; the `[tool.pyright.basic]` section and directory overrides no longer exist.

- **The VSCode Dark Modern constants in §3** have been replaced by the theme system: `yate/editor_view/theme.py` now has 8 built-in themes (Catppuccin 4 + One/Gruvbox 4) and `resources/theme_examples/*.example` templates, and bridges to `yate-<name>` Textual themes (`textual_theme_name` / `to_textual_theme` / `validate_theme`); all overlay screens follow the current theme (see `themes-expansion-plan.md` / `overlay-theme-consistency-plan.md`).

- **§2 rename**: `yate/keymaps/vsc.py` exists, `keymaps/normal.py` does not; `render_tabbar` is now `build_tabbar(width)` (with `TabBar` click hit-testing; see `scrollbar-tab-click-plan.md`).

- **§5 / §6 tests**: Migrated to pytest; `tests/conftest.py::isolated_home` provides global isolation; the `unittest`-related descriptions in the body and the old assertions in `tests/test_editor_core.py` are outdated.

- **§1 yaterc**: `yate/config.py` + `yaterc.example` have implemented user-level/project-level layering and `-u/--rc` (including `NONE`); subsequent newly added options are documented in `yate/docs/yaterc.*.md`.

## Background

The user requested: ① all code strictly comply with pyright type checking; ② all settings be centralized into a Python config file named `yaterc` (precedence similar to vimrc/init.vim, all options configurable, e.g. keymap); ③ rename the `normal` keymap to `vsc`; ④ modernize the TUI with a VSCode-like layout.

Confirmed decisions: yaterc uses **user-level + project-level layering** loading; the UI is **fully VSCode-style** (including command palette/quick-open/welcome page); pyright uses **strict mode + a few type exemptions**; provide `yaterc.example`.

Architecture constraints unchanged: `editor_core`/`keymaps`/`services` are UI-agnostic layers, only minimal necessary changes; `editor_view` is the UI layer. venv execution uses `.\.venv\Scripts\python.exe` uniformly; set `$env:PYTHONDONTWRITEBYTECODE=1` before running tests (sandbox artifact warnings can be ignored).

---

## 1. yaterc configuration system (new `yate/config.py`)

**Settings** (dataclass, fields = current hardcoded defaults): `keymap="vsc"`, `tab_width=4`, `use_spaces=True`, `explorer_width=34`.

**Loading `load_config(rc_file: Path | str | None) -> ConfigResult`** (`ConfigResult` contains `settings`, `ops`, `warnings: list[str]`):

- `rc_file` explicitly given → only load that file (vim `-u` semantics; value `"NONE"` → skip entirely).

- Otherwise: first execute `~/.yate/yaterc` (user-level), then execute `./yaterc` (project-level overlay); silently skip if not present.

- Each rc runs in an isolated namespace via `exec(compile(src, path, "exec"))`: predefined `yate = _ConfigAPI(ops)` and a sentinel `_UNSET` for each known option name. After execution: if a value changed → write to settings; an unknown global name appears (not `_`-prefixed, not `yate`, not a module/callable) → warning; the entire exec is wrapped in try/except → exceptions become warnings (`yaterc: {name}: {exc}`), never crash on startup.

**`_ConfigAPI`** (the name visible inside the rc file is `yate`):

- `map(key_spec, action, keymap="vsc", description="")` — action is an action name or `Callable[[ActionContext], None]`, only records the op.

- `unmap(key_spec, keymap=None)` — None means all keymaps.

- `alias_command(name, target)` — `:` command alias.

**YateApp integration** (`yate/app.py`):

1. At the very start of `__init__`, call `load_config(rc_file)` (new parameter `rc_file=None`, placed before `keymap`); change the `keymap` parameter to `Optional[str]`: `None` uses `settings.keymap`, an explicit CLI value overrides the config.

2. After building `self.keymaps = {"vsc": VscKeymap(), "vim": VimKeymap()}`, apply the ops: map → `km.add_binding(..., category="user")`, unmap → remove from `bindings/_index`, alias applied after `_register_commands()`. Order (vim semantics): yaterc bindings → extensions (loaded in on_mount, can override user bindings).

3. `_config_warnings` is merged into the existing `_ext_messages` startup notice.

4. `tab_width/use_spaces` propagation: a private helper `_apply_buffer_settings(buf)` (assigns `buf.tab_width/use_spaces`; read as runtime attributes so post-assignment is effective), called in `_open_document_path` (after `Document.open` at L179) and `new_buffer` (L205). `document.py`'s default `TextBuffer()` (test path) is unchanged.

**CLI** (`yate/cli.py`): add `-u FILE` / `--rc FILE` (`NONE` supported); normalize `"normal"` for `--keymap` to `"vsc"` in `main()`.

**`yate/keymaps/vim.py` L104**: relax `_extension_binding`'s `category == "extension"` to `in ("extension", "user")`, otherwise keys mapped via yaterc to vim won't take effect in NORMAL mode.

**Repo root**: create `yaterc.example`: fully commented options + `yate.map` examples.

## 2. normal → vsc rename

- `yate/keymaps/normal.py` → rename to **`yate/keymaps/vsc.py`**; `NormalKeymap`→`VscKeymap`; `name="vsc"`; `label="VS Code"`.

- `yate/app.py`: L31 import; L99 parameter default `"vsc"`; L113-114 dict and fallback; L273 error message `(vsc|vim)`; L280 `toggle_keymap` check; L299 `mode_label()` non-branch returns `("VSC", MODE_NORMAL_BG)`; L541/549 `:set` usage text; L551 `:normal` kept as alias → `set_keymap("vsc")`, also register `:vsc`; L650-654 idle text.

- `yate/actions.py` L190 description text.

- `yate/services/extensions.py`: L23 docstring example, L79 default `keymap="vsc"`, L89 `"both"→["vsc","vim"]`, legacy `"normal"` silently mapped to `"vsc"`.

- `yate/cli.py` L37-38: choices `["vsc","vim"]`, default `"vsc"`.

- `yate/editor_view/modals.py` L59 help text; `yate/keymaps/__init__.py`, `yate/__init__.py` docstrings; `extensions/example_ext.py` comments.

- tests: `test_editor_core.py` L14/204-218; `test_app_textual.py` add default assertions.

- vsc key binding: add `_k(":", "command_prompt", "Ex command prompt", FILE)` (currently `:` inserts a character in vsc, which contradicts the documented promise).

## 3. VSCode Dark Modern UI

**theme.py** (keep constant names, change values; add `SIDEBAR_BG #181818`, `TAB_ACTIVE_BG #1F1F1F`, `TAB_INACTIVE_BG #181818`, `BORDER #2B2B2B`, `STATUSBAR_BG #181818`, `BREADCRUMB_FG`): `BG #1F1F1F`, `LINE_BG #282828`, `ACCENT #0078D4`, `ACCENT2 #4FC1FF`, `SELECTION_BG #264F78`, `MATCH_BG #623315`, `MATCH_ACTIVE_BG #9E6A03`, `GRAY_DIM #8B8B8B`, `GRAY #9D9D9D`, `GRAY_LIGHT #CCCCCC`, `RED #F14C4C`, `GREEN #89D185`, `YELLOW #CCA700`, `ORANGE`, `MODE_*_BG` use VSCode badge colors.

**app.py layout** (compose L626 / CSS L72):

- `#body` → `Vertical#sidebar` (width changed from a CSS constant to being set via `styles.width` in on_mount based on `settings.explorer_width`) [ `Static#explorer-header` (h1, "EXPLORER") + `ExplorerTree#explorer` (1fr, remove border-right and use `BORDER` color) ] + `Vertical#editor-col` [ `Static#breadcrumbs` (h1) + `EditorView` ].

- Wrap the header in a Vertical: don't touch the Tree's focus/keys. `on_mount` additionally queries header/breadcrumbs/sidebar; change `_sync_explorer_visibility()` (L561) to act on the entire `#sidebar`; move `#explorer`'s original CSS width to `#sidebar`.

- `render_tabbar()` (L597) rewrite: each tab ` {name} {icons.TIMES} `, modified uses `●` (ORANGE) instead of ✕; active: `bold GRAY_LIGHT on TAB_ACTIVE_BG`, inactive: `GRAY_DIM on TAB_INACTIVE_BG` (can't draw an underline on a single line, so use a brighter foreground color instead).

- Add `update_breadcrumbs()`: the directory chain of `doc.path` relative to `workspace.root` joined with `›`; if no root, show only the file name; refreshed together with the tabbar in `ui_refresh()` (L328).

**statusbar.py**: remove the powerline triangles, rewrite flat: left ` {mode} ` black-text colored-background chip (vsc shows "VSC") + ` PENCIL name ` (#2B2B2B background) + modified DOT + `Ln X, Col Y`; right `spaces:{tab_width}  {encoding}  {filetype}  {PLUG} n`.

**Command palette / quick open** (new `yate/editor_view/palette.py`):

- `PaletteScreen(ModalScreen)`: `Input#palette-input` + `OptionList#palette-list` (OptionList has built-in keyboard navigation/highlighting, built into 8.2.8); constructor parameter `mode: "commands" | "files"`. `on_input_changed` does subsequence fuzzy filtering; Enter: command → `app.run_command(name)`, file → `app.open_path(path)` then dismiss; BINDINGS only `escape`/`ctrl+c` (don't inherit `_OverlayScreen`'s q, to avoid hijacking the Input); focus the Input after on_mount, forward up/down keys to the OptionList (degraded approach: only support filtering + Enter to select the first item).

- `yate/services/workspace.py` add `walk_files(limit=2000)`: recursively iterdir, skip `IGNORED_NAMES` + filter by `is_text_file`, return a list of Paths relative to root.

- `actions.py`: `command_palette` (currently L184 mistakenly points to `command_prompt`) changed to open the palette; add `quick_open`.

**Key routing** (verified 2026-09-28: the original `yate/editor_view/keys.py` **no longer exists**; the key-name ↔ raw-byte translation now lives in the L0 leaf package **`yate/keyproto/legacy.py`** — `event_to_raw` :52 / `textual_key_to_raw` :87): raw strings are entirely generated by keyproto, so using synthetic raw is cleanest:

- `"ctrl+shift+p"` → `"\x1b\x10"` (= alt+ctrl+p sequence; no conflict within yate's binding universe), `KEY_ALIASES["\x1b\x10"]="ctrl-shift-p"` (for correct help display).

- `"ctrl+underscore"` and `"ctrl+slash"` (Textual key names; verify one with pilot at implementation time) → `"\x1f"`, `KEY_ALIASES["\x1f"]="ctrl-slash"`.

- vsc key bindings: `<ctrl-p>` → `quick_open`; add `_raw("\x1b\x10", "command_palette", ...)`, `_raw("\x1f", "toggle_keymap", ...)` (implements the ctrl+/ toggle promised in the help text); `_k(":", ...)`.

- Also fix the stale call at app.py L359: `textual_key_to_raw(event.key)` → `event_to_raw(event.key, event.character)` (otherwise the app-level fallback won't receive synthetic/punctuation keys).

**Welcome page** (`yate/editor_view/editor.py`): `render_line`, when `doc.path is None` and the buffer is empty, draws centered dim text on the first 6 lines (version, F1 help, ctrl+p quick open, : command), the rest blank; `_update_virtual_size` (L51) raises the height in welcome state to `max(1, line_count, 6)`, otherwise a virtual height of 1 only renders the first line.

## 4. pyright (strict mode + a few type exemptions)

`pyproject.toml`:

```toml

[project.optional-dependencies]

dev = ["pyright>=1.1", "pylance>=1.1"]



[tool.pyright]

pythonVersion = "3.13"

typeCheckingMode = "basic"

include = ["yate", "tests"]

exclude = [".venv"]



    [tool.pyright.overrides]

    # UI 无关核心层：strict

    yate/keymaps = [

      { typeCheckingMode = "strict" },

    ]

    yate/editor_core = [

      { typeCheckingMode = "strict" },

    ]

    yate/services = [

      { typeCheckingMode = "strict" },

    ]

    # UI 层：basic（Textual 类型桩偶尔不完整）

    yate/editor_view = [

      { typeCheckingMode = "basic" },

    ]

    tests = [

      { typeCheckingMode = "basic" },

    ]



[tool.pyright.basic]

reportMissingTypeStubs = false

reportUnknownVariableType = false

reportUnknownMemberType = false

reportUnknownArgumentType = false

reportUnknownParameterType = false

```

Inline exemptions (with reason comments): lazy loading in `cli.py` uses `# pyright: ignore[reportMissingImports]`; accessing private attributes in `vim.py` (e.g. `buf.anchor`) uses `# pyright: ignore[reportAttributeAccessIssue]`; on the extension isolation execution path `# pyright: ignore[reportMissingTypeStubs]`.

Clear type issues file by file (iterate based on actual output): `reportUnusedVariable` (change lambda params to `_args` or named functions), `reportMissingReturnStatement`, `reportPossiblyUnboundVariable`, `reportOptionalMemberAccess`, `reportArgumentType`, etc. Goal: `pyright yate tests` 0 errors / 0 warnings.

## 5. Tests

- Add `tests/test_config.py`: option setting, `yate.map` takes effect, unknown-option warning, syntax-error warning, user-level + project-level layering, `-u` specified and `NONE`.

- `test_editor_core.py`: `NormalKeymap`→`VscKeymap`; vsc key bindings include `:`/`\x1f`/`\x1b\x10`.

- `test_app_textual.py`: default `keymap_name=="vsc"`; `pilot.press("ctrl+shift+p")` opens the palette + filters; ctrl+p quick open (use TemporaryDirectory to create files and verify `walk_files`); `:normal` alias; `render_tabbar` contains ✕/file name; breadcrumbs contain the file name; statusbar/welcome rendering smoke test.

- Run: `$env:PYTHONDONTWRITEBYTECODE=1; .\.venv\Scripts\python.exe -m pytest tests -v`

## 6. Implementation order (keep tests green at each step)

1. **Rename to vsc**: mechanical changes + tests + `:normal` alias + `:`/toggle bindings landed.

2. **pyright integration**: install pyright+pylance, write config, clear all type issues across the codebase (also fix app.py L359).

3. **config.py + CLI `-u` + TextBuffer propagation + test_config.py**.

4. **Pure rendering revamp**: theme color tuning → statusbar flattening → render_tabbar → sidebar header → breadcrumbs.

5. **Interaction**: `walk_files` → palette.py → `keyproto/legacy.py` synthetic keys (verified 2026-09-28: originally keys.py) → ctrl+p/ctrl+shift+p rebinding → welcome rendering + pilot tests.

6. **Wrap-up**: `yaterc.example`, re-verify pyright 0 errors, full test run, `yate --version` dual entry point, real TUI startup smoke test.

## Risks

- **OptionList + ModalScreen focus/up-down key forwarding**: degraded approach is "input filtering + Enter to execute the first item".

- **ctrl+shift+p differences across real terminals**: Windows Terminal can send it normally; if a terminal swallows the key, the `:` command and the `:commands` list registered in the palette remain usable.

- **ctrl+/ sending differences across terminals**: follow the Textual key-name mapping, verify with pilot; if it fails, rebind to another key.

- **welcome and virtual_size**: without raising the height, only 1 line is rendered (already covered in the plan).

- **External impact of the keymap rename**: cover old configs/old extension scripts with "silently alias `normal` → vsc".
