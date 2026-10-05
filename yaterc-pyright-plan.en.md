# yate: yaterc Configuration System + Strict pyright Type Checking + VSCode-Style Revamp + keymap Rename to vsc



> **Implementation Status**: ✅ Implemented — 2026-10-05 full audit: documentation description is consistent with code artifacts.

>

> - **yaterc**: `yate/config.py` has landed user-level + project-level overlay, `-u/--rc` (including `NONE`), `yate.map/unmap/alias_command`, unknown-option warning.

> - **keymap rename**: `yate/keymaps/vsc.py` is the current module (`keymaps/normal.py` no longer exists), `normal` is retained as a silent alias.

> - **UI**: VSCode-style sidebar/breadcrumbs/flat status bar, command palette and quick open (`yate/editor_view/palette.py`), and welcome page have all landed.

> - **pyright**: `pyproject.toml` uses `typeCheckingMode = "strict"`, `include = ["yate", "tools", "tests"]` (stricter than the basic/override scheme in §4 of this document), currently 0 diagnostics.

> - **Outdated content**: The "single VSCode Dark Modern theme constant" described in §3 has been superseded by the later theme system (8 built-in + templates + Textual theme bridge, see `themes-expansion-plan.md` / `overlay-theme-consistency-plan.md`).



## Divergences from Current Implementation (write-back, 2026-09-22)



- **§4 pyright**: upgraded from "basic + directory-level `overrides`" to global `typeCheckingMode = "strict"`, `include = ["yate", "tools", "tests"]`, targeting zero diagnostics; the `[tool.pyright.basic]` section and directory overrides are gone.

- **§3 VSCode Dark Modern constants** have been replaced by the theme system: `yate/editor_view/theme.py` now has 8 built-in themes (Catppuccin 4 + One/Gruvbox 4) and `resources/theme_examples/*.example` templates, bridged as `yate-<name>` Textual themes (`textual_theme_name` / `to_textual_theme` / `validate_theme`); all overlays follow the current theme (see `themes-expansion-plan.md` / `overlay-theme-consistency-plan.md`).

- **§2 rename**: `yate/keymaps/vsc.py` exists, `keymaps/normal.py` does not; `render_tabbar` is now `build_tabbar(width)` (with `TabBar` click hit-testing, see `scrollbar-tab-click-plan.md`).

- **§5 / §6 tests**: migrated to pytest, `tests/conftest.py::isolated_home` provides global isolation; the `unittest`-related descriptions in the body and the old assertions in `tests/test_editor_core.py` are outdated.

- **§1 yaterc**: `yate/config.py` + `yaterc.example` have implemented user-level/project-level overlay and `-u/--rc` (including `NONE`); later added options see `yate/docs/yaterc.*.md`.



## Background



User requirements: ① all code must strictly pass pyright type checking; ② all settings centralized into a Python config file named `yaterc` (priority similar to vimrc/init.vim, all options configurable, e.g. keymap); ③ rename `normal` keymap to `vsc`; ④ modernize the TUI, layout referencing VSCode.



Confirmed decisions: yaterc adopts **user-level + project-level overlay** loading; UI gets a **full VSCode-style** treatment (including command palette / quick open / welcome page); pyright **strict mode + a few type exemptions**; provide `yaterc.example`.



Architecture constraints unchanged: `editor_core`/`keymaps`/`services` are UI-independent layers, only minimal necessary changes; `editor_view` is the UI layer. venv execution uniformly uses `.\.venv\Scripts\python.exe`, and before running tests set `$env:PYTHONDONTWRITEBYTECODE=1` (sandbox artifact warnings can be ignored).



---



## 1. yaterc Configuration System (new `yate/config.py`)



**Settings** (dataclass, fields = current hardcoded defaults): `keymap="vsc"`, `tab_width=4`, `use_spaces=True`, `explorer_width=34`.



**Load `load_config(rc_file: Path | str | None) -> ConfigResult`** (`ConfigResult` contains `settings`, `ops`, `warnings: list[str]`):

- `rc_file` explicitly given → load only that file (vim `-u` semantics; value `"NONE"` → skip entirely).

- Otherwise: first execute `~/.yate/yaterc` (user-level), then execute `./yaterc` (project-level overlay, overrides); silently skip if not present.

- Each rc runs in an isolated namespace `exec(compile(src, path, "exec"))`: preset `yate = _ConfigAPI(ops)` and a sentinel `_UNSET` for each known option name. After execution: value changed → write to settings; unknown global name appears (not `_`-prefixed, not `yate`, not module/callable) → warning; entire exec wrapped in try/except → exception converted to warning (`yaterc: {name}: {exc}`), never crash on startup.



**`_ConfigAPI`** (visible name `yate` inside rc files):

- `map(key_spec, action, keymap="vsc", description="")` — action is an action name or `Callable[[ActionContext], None]`, only records the op.

- `unmap(key_spec, keymap=None)` — None means all keymaps.

- `alias_command(name, target)` — `:` command alias.



**YateApp integration** (`yate/app.py`):

1. At the very start of `__init__` call `load_config(rc_file)` (add parameter `rc_file=None`, placed before `keymap`); change `keymap` parameter to `Optional[str]`: `None` uses `settings.keymap`, explicit CLI value overrides config.

2. After building `self.keymaps = {"vsc": VscKeymap(), "vim": VimKeymap()}`, apply ops: map→`km.add_binding(..., category="user")`, unmap→remove from `bindings/_index`, alias applied after `_register_commands()`. Order (vim semantics): yaterc bindings → extensions (loaded on_mount, may override user bindings).

3. Merge `_config_warnings` into the existing `_ext_messages` startup notice.

4. `tab_width/use_spaces` propagation: private helper `_apply_buffer_settings(buf)` (assigns `buf.tab_width/use_spaces`; runtime attribute reads so post-assignment is effective), called in `_open_document_path` (after L179 `Document.open`) and `new_buffer` (L205). `document.py` default `TextBuffer()` (test path) unchanged.



**CLI** (`yate/cli.py`): add `-u FILE` / `--rc FILE` (`NONE` supported); normalize `"normal"` for `--keymap` to `"vsc"` in `main()`.



**`yate/keymaps/vim.py` L104**: relax `_extension_binding`'s `category == "extension"` to `in ("extension", "user")`, otherwise keys mapped by yaterc to vim won't take effect in NORMAL mode.



**Repo root** new `yaterc.example`: well-commented options + `yate.map` examples.



## 2. normal → vsc Rename



- `yate/keymaps/normal.py` → rename to **`yate/keymaps/vsc.py`**; `NormalKeymap`→`VscKeymap`; `name="vsc"`; `label="VS Code"`.

- `yate/app.py`: L31 import; L99 parameter default `"vsc"`; L113-114 dict and fallback; L273 error message `(vsc|vim)`; L280 `toggle_keymap` judgment; L299 `mode_label()` non-branch returns `("VSC", MODE_NORMAL_BG)`; L541/549 `:set` usage text; L551 `:normal` retained as alias→`set_keymap("vsc")`, also register `:vsc`; L650-654 idle text.

- `yate/actions.py` L190 description text.

- `yate/services/extensions.py`: L23 docstring example, L79 default `keymap="vsc"`, L89 `"both"→["vsc","vim"]`, legacy `"normal"` silently mapped to `"vsc"`.

- `yate/cli.py` L37-38: choices `["vsc","vim"]`, default `"vsc"`.

- `yate/editor_view/modals.py` L59 help text; `yate/keymaps/__init__.py`, `yate/__init__.py` docstring; `extensions/example_ext.py` comments.

- tests: `test_editor_core.py` L14/204-218; `test_app_textual.py` add default assertion.

- vsc key binding add `_k(":", "command_prompt", "Ex command prompt", FILE)` (currently `:` in vsc inserts a character, inconsistent with documented promise).



## 3. VSCode Dark Modern UI



**theme.py** (keep constant names, change values; add `SIDEBAR_BG #181818`, `TAB_ACTIVE_BG #1F1F1F`, `TAB_INACTIVE_BG #181818`, `BORDER #2B2B2B`, `STATUSBAR_BG #181818`, `BREADCRUMB_FG`): `BG #1F1F1F`, `LINE_BG #282828`, `ACCENT #0078D4`, `ACCENT2 #4FC1FF`, `SELECTION_BG #264F78`, `MATCH_BG #623315`, `MATCH_ACTIVE_BG #9E6A03`, `GRAY_DIM #8B8B8B`, `GRAY #9D9D9D`, `GRAY_LIGHT #CCCCCC`, `RED #F14C4C`, `GREEN #89D185`, `YELLOW #CCA700`, `ORANGE`, `MODE_*_BG` take VSCode badge colors.



**app.py layout** (compose L626 / CSS L72):

- `#body` → `Vertical#sidebar` (width changed from CSS constant to on_mount setting `styles.width` per `settings.explorer_width`) [ `Static#explorer-header` (h1, "EXPLORER") + `ExplorerTree#explorer` (1fr, drop border-right, use `BORDER` color) ] + `Vertical#editor-col`[ `Static#breadcrumbs` (h1) + `EditorView` ].

- Use Vertical wrapper for header: don't touch Tree's focus/keys. `on_mount` adds lookup of header/breadcrumbs/sidebar; change `_sync_explorer_visibility()` (L561) to act on entire `#sidebar`; move `#explorer`'s original CSS width to `#sidebar`.

- `render_tabbar()` (L597) rewrite: each tab ` {name} {icons.TIMES} `, modified uses `●` (ORANGE) instead of ✕; active: `bold GRAY_LIGHT on TAB_ACTIVE_BG`, inactive: `GRAY_DIM on TAB_INACTIVE_BG` (can't draw underline in one line, use bright foreground instead).

- Add `update_breadcrumbs()`: the directory chain of `doc.path` relative to `workspace.root` joined with `›`, show only filename if no root; refresh together with tabbar in `ui_refresh()` (L328).



**statusbar.py**: drop powerline triangles, flat rewrite: left ` {mode} ` black-text colored-bg chip (vsc shows "VSC") + ` PENCIL name ` (#2B2B2B bg) + modified DOT + `Ln X, Col Y`; right `spaces:{tab_width}  {encoding}  {filetype}  {PLUG} n`.



**Command palette / quick open** (new `yate/editor_view/palette.py`):

- `PaletteScreen(ModalScreen)`: `Input#palette-input` + `OptionList#palette-list` (OptionList has built-in keyboard navigation/highlight, built in 8.2.8); constructor parameter `mode: "commands" | "files"`. `on_input_changed` subsequence fuzzy filter; Enter: command→`app.run_command(name)`, file→`app.open_path(path)` then dismiss; BINDINGS only `escape`/`ctrl+c` (don't inherit `_OverlayScreen`'s q, to avoid hijacking Input); Input focuses on mount, up/down keys forwarded to OptionList (degraded solution: only support filter + Enter to select first item).

- `yate/services/workspace.py` add `walk_files(limit=2000)`: recursive iterdir, skip `IGNORED_NAMES` + `is_text_file` filter, return list of Paths relative to root.

- `actions.py`: `command_palette` (currently L184 wrongly points to `command_prompt`) changed to open the palette; add `quick_open`.



**Key routing** (2026-09-28 audit: original `yate/editor_view/keys.py` **no longer exists**; key-name↔raw-byte translation now lives in L0 leaf package **`yate/keyproto/legacy.py`** — `event_to_raw` :52 / `textual_key_to_raw` :87): raw strings are entirely generated by keyproto, so using synthetic raw is cleanest:

- `"ctrl+shift+p"` → `"\x1b\x10"` (= alt+ctrl+p sequence; no conflict within yate's binding universe), `KEY_ALIASES["\x1b\x10"]="ctrl-shift-p"` (display correctly in help).

- `"ctrl+underscore"` and `"ctrl+slash"` (Textual key names, verify one with pilot at implementation time) → `"\x1f"`, `KEY_ALIASES["\x1f"]="ctrl-slash"`.

- vsc key bindings: `<ctrl-p>` → `quick_open`; add `_raw("\x1b\x10", "command_palette", ...)`, `_raw("\x1f", "toggle_keymap", ...)` (lands the ctrl+/ toggle promised in help text); `_k(":", ...)`.

- Also fix stale call at app.py L359: `textual_key_to_raw(event.key)` → `event_to_raw(event.key, event.character)` (otherwise app-level fallback won't receive synthetic/punctuation keys).



**Welcome page** (`yate/editor_view/editor.py`): `render_line` when 「`doc.path is None` and buffer is empty」 draws centered dim text (version, F1 help, ctrl+p quick open, : command) on the first 6 lines, rest blank; `_update_virtual_size` (L51) raises to `max(1, line_count, 6)` in welcome state, otherwise virtual height 1 renders only the first line.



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

    # UI-independent core layers: strict

    yate/keymaps = [

      { typeCheckingMode = "strict" },

    ]

    yate/editor_core = [

      { typeCheckingMode = "strict" },

    ]

    yate/services = [

      { typeCheckingMode = "strict" },

    ]

    # UI layer: basic (Textual type stubs occasionally incomplete)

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

Inline exemptions (with rationale comments): `cli.py` lazy loading uses `# pyright: ignore[reportMissingImports]`; `vim.py` accessing private attributes (e.g. `buf.anchor`) uses `# pyright: ignore[reportAttributeAccessIssue]`; extension isolation execution path uses `# pyright: ignore[reportMissingTypeStubs]`.

Clear type issues file by file (iterate against actual output): `reportUnusedVariable` (lambda params renamed to `_args` or named functions), `reportMissingReturnStatement`, `reportPossiblyUnboundVariable`, `reportOptionalMemberAccess`, `reportArgumentType`, etc. Goal: `pyright yate tests` 0 errors / 0 warnings.



## 5. Testing



- Add `tests/test_config.py`: option setting, `yate.map` takes effect, unknown-option warning, syntax-error warning, user-level + project-level overlay, `-u` specified and `NONE`.

- `test_editor_core.py`: `NormalKeymap`→`VscKeymap`; vsc key bindings include `:`/`\x1f`/`\x1b\x10`.

- `test_app_textual.py`: default `keymap_name=="vsc"`; `pilot.press("ctrl+shift+p")` palette opens + filter; ctrl+p quick open (use TemporaryDirectory to create files and verify `walk_files`); `:normal` alias; `render_tabbar` includes ✕/filename; breadcrumbs includes filename; statusbar/welcome render smoke.

- Run: `$env:PYTHONDONTWRITEBYTECODE=1; .\.venv\Scripts\python.exe -m pytest tests -v`



## 6. Implementation Order (keep tests green at each step)



1. **Rename vsc**: mechanical changes + tests + `:normal` alias + `:`/toggle bindings land.

2. **pyright integration**: install pyright+pylance, write config, clear library-wide type issues (also fix app.py L359).

3. **config.py + CLI `-u` + TextBuffer propagation + test_config.py**.

4. **Pure rendering revamp**: theme palette → statusbar flatten → render_tabbar → sidebar header → breadcrumbs.

5. **Interaction**: `walk_files` → palette.py → `keyproto/legacy.py` synthetic keys (2026-09-28 audit: original keys.py) → ctrl+p/ctrl+shift+p rebinding → welcome rendering + pilot tests.

6. **Wrap-up**: `yaterc.example`, pyright 0 errors re-verify, full test suite, `yate --version` dual entry points, real TUI startup smoke.



## Risks



- **OptionList + ModalScreen focus/up-down key forwarding**: degraded solution is "input filter + Enter executes first item".

- **ctrl+shift+p real-terminal differences**: Windows Terminal sends normally; if terminal swallows keys, `:` command and the `:commands` list registered in the palette remain usable.

- **ctrl+/ differs across terminals**: follow Textual key-name mapping, verify with pilot; if it fails, rebind to another key.

- **welcome and virtual_size**: without raising the height only 1 line renders (already covered in the plan).

- **keymap rename external impact**: fall back to "`normal` silent alias→vsc" for old configs / old extension scripts.
