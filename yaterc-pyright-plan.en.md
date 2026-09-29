# yate: yaterc Config System + Strict pyright Type Checking + VSCode-Style UI Overhaul + keymap Rename to vsc

> **Implementation status (verified 2026-09-22): ✅ Implemented.**
>
> - **yaterc**: `yate/config.py` already delivers user-level + project-level overlay,
>   `-u/--rc` (including `NONE`), `yate.map/unmap/alias_command`, and unknown-option warnings.
> - **keymap rename**: `yate/keymaps/vsc.py` is the current module (`keymaps/normal.py`
>   no longer exists); `normal` is kept as a silent alias.
> - **UI**: VSCode-style sidebar/breadcrumbs/flat status bar, command palette and quick open
>   (`yate/editor_view/palette.py`), and the welcome page are all in place.
> - **pyright**: `pyproject.toml` uses `typeCheckingMode = "strict"` with
>   `include = ["yate", "tools", "tests"]` (stricter than the basic/override scheme in §4
>   of this document); currently 0 diagnostics.
> - **Outdated content**: the "single VSCode Dark Modern theme constant" described in §3 has
>   been superseded by the later theme system (8 built-in themes + templates + Textual theme
>   bridge, see `themes-expansion-plan.md` / `overlay-theme-consistency-plan.md`).

## Divergences from the current implementation (written back, 2026-09-22)

- **§4 pyright**: upgraded from "basic + directory-level `overrides`" to global
  `typeCheckingMode = "strict"` with `include = ["yate", "tools", "tests"]`,
  targeting zero diagnostics; the `[tool.pyright.basic]` section and directory overrides no longer exist.
- **§3's VSCode Dark Modern constants** have been superseded by the theme system:
  `yate/editor_view/theme.py` now has 8 built-in themes (Catppuccin 4 + One/Gruvbox 4)
  and `resources/theme_examples/*.example` templates, bridged into `yate-<name>` Textual
  themes (`textual_theme_name` / `to_textual_theme` / `validate_theme`);
  all overlay screens follow the current theme (see `themes-expansion-plan.md` /
  `overlay-theme-consistency-plan.md`).
- **§2 rename**: `yate/keymaps/vsc.py` exists, `keymaps/normal.py` does not;
  `render_tabbar` is now `build_tabbar(width)` (with `TabBar` click hit-testing,
  see `scrollbar-tab-click-plan.md`).
- **§5 / §6 tests**: migrated to pytest; `tests/conftest.py::isolated_home` provides global
  isolation; the `unittest` descriptions in the body and the old assertions in
  `tests/test_editor_core.py` are outdated.
- **§1 yaterc**: `yate/config.py` + `yaterc.example` implement user-level/project-level
  overlay and `-u/--rc` (including `NONE`); for options added later see `yate/docs/yaterc.*.md`.

## Background

User requirements: ① all code must strictly pass pyright type checking; ② all settings
centralized in a Python config file named `yaterc` (priority similar to vimrc/init.vim,
all options configurable, e.g. keymap); ③ rename the `normal` keymap to `vsc`;
④ modernize the TUI with a layout referencing VSCode.

Confirmed decisions: yaterc loads via **user-level + project-level overlay**; the UI gets a
**full VSCode style** (command palette / quick open / welcome page); pyright uses
**strict mode + a few type exemptions**; provide `yaterc.example`.

Architecture constraints unchanged: `editor_core`/`keymaps`/`services` are UI-independent
layers and receive only minimal necessary changes; `editor_view` is the UI layer. venv
execution uniformly uses `.\.venv\Scripts\python.exe`; set `$env:PYTHONDONTWRITEBYTECODE=1`
before running tests (sandbox artifact warnings can be ignored).

---

## 1. yaterc config system (new `yate/config.py`)

**Settings** (dataclass, fields = current hardcoded defaults): `keymap="vsc"`,
`tab_width=4`, `use_spaces=True`, `explorer_width=34`.

**Loading `load_config(rc_file: Path | str | None) -> ConfigResult`** (`ConfigResult`
contains `settings`, `ops`, `warnings: list[str]`):
- `rc_file` explicitly given → load only that file (vim `-u` semantics; a value of `"NONE"`
  → skip entirely).
- Otherwise: execute `~/.yate/yaterc` first (user-level), then `./yaterc` (project-level
  overlay wins); silently skip when absent.
- Each rc runs in its own namespace via `exec(compile(src, path, "exec"))`: pre-seed
  `yate = _ConfigAPI(ops)` and a sentinel `_UNSET` for each known option name. After
  execution: changed values → written into settings; unknown global names appear
  (not `_`-prefixed, not `yate`, not a module/callable) → warning; the whole exec is wrapped
  in try/except → exceptions become warnings (`yaterc: {name}: {exc}`), never crash startup.

**`_ConfigAPI`** (visible inside rc files as `yate`):
- `map(key_spec, action, keymap="vsc", description="")` — action is an action name or a
  `Callable[[ActionContext], None]`; only records the op.
- `unmap(key_spec, keymap=None)` — None means all keymaps.
- `alias_command(name, target)` — `:` command alias.

**YateApp integration** (`yate/app.py`):
1. Call `load_config(rc_file)` at the very front of `__init__` (new parameter `rc_file=None`,
   placed before `keymap`); the `keymap` parameter becomes `Optional[str]`: `None` uses
   `settings.keymap`, an explicit CLI value overrides config.
2. After building `self.keymaps = {"vsc": VscKeymap(), "vim": VimKeymap()}`, apply ops:
   map→`km.add_binding(..., category="user")`, unmap→remove from `bindings`/`_index`,
   alias applied after `_register_commands()`. Order (vim semantics): yaterc bindings →
   extensions (loaded on_mount, may override user bindings).
3. Merge `_config_warnings` into the existing `_ext_messages` startup notices.
4. `tab_width/use_spaces` propagation: private helper `_apply_buffer_settings(buf)`
   (assigns `buf.tab_width/use_spaces`; runtime attribute reads make post-construction
   assignment effective), called in `_open_document_path` (after `Document.open` at L179)
   and `new_buffer` (L205). The `document.py` default `TextBuffer()` (test path) unchanged.

**CLI** (`yate/cli.py`): add `-u FILE` / `--rc FILE` (`NONE` supported); `--keymap`'s
`"normal"` is normalized to `"vsc"` in `main()`.

**`yate/keymaps/vim.py` L104**: relax `_extension_binding`'s `category == "extension"` to
`in ("extension", "user")`, otherwise keys mapped to vim via yaterc won't take effect in
NORMAL mode.

**Repo root**: add new `yaterc.example`: fully commented options + `yate.map` examples.

## 2. normal → vsc rename

- `yate/keymaps/normal.py` → rename to **`yate/keymaps/vsc.py`**; `NormalKeymap`→`VscKeymap`;
  `name="vsc"`; `label="VS Code"`.
- `yate/app.py`: L31 import; L99 parameter default `"vsc"`; L113-114 dict and fallback;
  L273 error message `(vsc|vim)`; L280 `toggle_keymap` check; L299 `mode_label()`
  non-branch return `("VSC", MODE_NORMAL_BG)`; L541/549 `:set` usage text; L551 keep
  `:normal` as alias→`set_keymap("vsc")`, also register `:vsc`; L650-654 idle text.
- `yate/actions.py` L190 description text.
- `yate/services/extensions.py`: L23 docstring example, L79 default `keymap="vsc"`,
  L89 `"both"→["vsc","vim"]`; legacy `"normal"` silently mapped to `"vsc"`.
- `yate/cli.py` L37-38: choices `["vsc","vim"]`, default `"vsc"`.
- `yate/editor_view/modals.py` L59 help text; `yate/keymaps/__init__.py`,
  `yate/__init__.py` docstrings; `extensions/example_ext.py` comments.
- tests: `test_editor_core.py` L14/204-218; `test_app_textual.py` add default assertions.
- New vsc key binding `_k(":", "command_prompt", "Ex command prompt", FILE)` (currently
  `:` under vsc inserts a character, which contradicts the documented promise).

## 3. VSCode Dark Modern UI

**theme.py** (keep constant names, change values; add `SIDEBAR_BG #181818`,
`TAB_ACTIVE_BG #1F1F1F`, `TAB_INACTIVE_BG #181818`, `BORDER #2B2B2B`,
`STATUSBAR_BG #181818`, `BREADCRUMB_FG`): `BG #1F1F1F`, `LINE_BG #282828`,
`ACCENT #0078D4`, `ACCENT2 #4FC1FF`, `SELECTION_BG #264F78`, `MATCH_BG #623315`,
`MATCH_ACTIVE_BG #9E6A03`, `GRAY_DIM #8B8B8B`, `GRAY #9D9D9D`, `GRAY_LIGHT #CCCCCC`,
`RED #F14C4C`, `GREEN #89D185`, `YELLOW #CCA700`, `ORANGE`, `MODE_*_BG` take VSCode badge colors.

**app.py layout** (compose L626 / CSS L72):
- `#body` → `Vertical#sidebar` (width moves from a CSS constant to on_mount setting
  `styles.width` per `settings.explorer_width`) [ `Static#explorer-header` (h1, "EXPLORER")
  + `ExplorerTree#explorer` (1fr, drop border-right in favor of `BORDER` color) ] +
  `Vertical#editor-col`[ `Static#breadcrumbs` (h1) + `EditorView` ].
- Wrap the header with Vertical so the Tree's focus/keys stay untouched. `on_mount` adds
  queries for header/breadcrumbs/sidebar; `_sync_explorer_visibility()` (L561) now targets
  the whole `#sidebar`; the old `#explorer` CSS width moves to `#sidebar`.
- `render_tabbar()` (L597) rewritten: each tab ` {name} {icons.TIMES} `, modified shown as
  `●` (ORANGE) instead of ✕; active: `bold GRAY_LIGHT on TAB_ACTIVE_BG`, inactive:
  `GRAY_DIM on TAB_INACTIVE_BG` (can't draw an underline in one line, use a bright
  foreground instead).
- Add `update_breadcrumbs()`: the directory chain of `doc.path` relative to `workspace.root`
  joined with `›`; without a root show only the file name; refreshed in `ui_refresh()`
  (L328) along with the tabbar.

**statusbar.py**: drop powerline triangles, flat rewrite: left ` {mode} ` black-on-color
chip (vsc shows "VSC") + ` PENCIL name ` (#2B2B2B background) + modified DOT +
`Ln X, Col Y`; right `spaces:{tab_width}  {encoding}  {filetype}  {PLUG} n`.

**Command palette / quick open** (new `yate/editor_view/palette.py`):
- `PaletteScreen(ModalScreen)`: `Input#palette-input` + `OptionList#palette-list`
  (OptionList ships with keyboard navigation/highlight, built into 8.2.8); constructor
  param `mode: "commands" | "files"`. `on_input_changed` subsequence fuzzy filtering;
  Enter: command→`app.run_command(name)`, file→`app.open_path(path)` then dismiss;
  BINDINGS only `escape`/`ctrl+c` (not inheriting `_OverlayScreen`'s q, to avoid hijacking
  the Input); focus the Input after on_mount, forward up/down keys to the OptionList
  (fallback: filter + Enter picks the first item only).
- `yate/services/workspace.py` adds `walk_files(limit=2000)`: recursive iterdir, skip
  `IGNORED_NAMES` + `is_text_file` filter, return a list of Paths relative to root.
- `actions.py`: `command_palette` (currently at L184 it mistakenly points to
  `command_prompt`) changed to open the panel; add `quick_open`.

**Key routing** (verified 2026-09-28: the original `yate/editor_view/keys.py` **no longer
exists**; key-name↔raw-byte translation now lives in the L0 leaf package
**`yate/keyproto/legacy.py`** — `event_to_raw` :52 / `textual_key_to_raw` :87):
raw strings come entirely from keyproto, so synthesizing raw is cleanest:
- `"ctrl+shift+p"` → `"\x1b\x10"` (= alt+ctrl+p sequence; no conflict within yate's binding
  universe), `KEY_ALIASES["\x1b\x10"]="ctrl-shift-p"` (so help displays correctly).
- `"ctrl+underscore"` and `"ctrl+slash"` (Textual key names; verify with pilot at
  implementation which one applies) → `"\x1f"`, `KEY_ALIASES["\x1f"]="ctrl-slash"`.
- vsc bindings: `<ctrl-p>` → `quick_open`; add `_raw("\x1b\x10", "command_palette", ...)`,
  `_raw("\x1f", "toggle_keymap", ...)` (landing the promised ctrl+/ toggle in the help
  text); `_k(":", ...)`.
- Along the way fix the stale call at app.py L359: `textual_key_to_raw(event.key)` →
  `event_to_raw(event.key, event.character)` (otherwise the app-level fallback never
  receives synthetic keys/punctuation keys).

**Welcome page** (`yate/editor_view/editor.py`): when "`doc.path is None` and the buffer is
empty", `render_line` draws 6 centered dim lines (version, F1 help, ctrl+p quick open,
`:` commands); the rest blank; `_update_virtual_size` (L51) raises the welcome state to
`max(1, line_count, 6)`, otherwise a virtual height of 1 renders only the first line.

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
Inline exemptions (with reason comments): `cli.py` lazy loading uses
`# pyright: ignore[reportMissingImports]`; `vim.py` accessing private attributes
(e.g. `buf.anchor`) uses `# pyright: ignore[reportAttributeAccessIssue]`;
the extension isolation execution path uses `# pyright: ignore[reportMissingTypeStubs]`.
Clear type issues file by file (iterate based on actual output):
`reportUnusedVariable` (rename lambda params to `_args` or use named functions),
`reportMissingReturnStatement`, `reportPossiblyUnboundVariable`,
`reportOptionalMemberAccess`, `reportArgumentType`, etc. Goal: `pyright yate tests`
0 errors / 0 warnings.

## 5. Tests

- New `tests/test_config.py`: option setting, `yate.map` taking effect, unknown-option
  warning, syntax-error warning, user-level + project-level overlay, `-u` specified and `NONE`.
- `test_editor_core.py`: `NormalKeymap`→`VscKeymap`; vsc bindings include
  `:`/`\x1f`/`\x1b\x10`.
- `test_app_textual.py`: default `keymap_name=="vsc"`; `pilot.press("ctrl+shift+p")` opens
  panel + filters; ctrl+p quick open (create files in a TemporaryDirectory to verify
  `walk_files`); `:normal` alias; `render_tabbar` contains ✕/file name; breadcrumbs contain
  file name; statusbar/welcome render smoke.
- Run: `$env:PYTHONDONTWRITEBYTECODE=1; .\.venv\Scripts\python.exe -m pytest tests -v`

## 6. Implementation order (keep tests green at every step)

1. **Rename to vsc**: mechanical changes + tests + `:normal` alias + `:`/toggle bindings.
2. **pyright onboarding**: install pyright+pylance, write config, clear type issues across
   the repo (also fix app.py L359).
3. **config.py + CLI `-u` + TextBuffer propagation + test_config.py**.
4. **Pure rendering overhaul**: theme recolor → statusbar flattening → render_tabbar →
   sidebar header → breadcrumbs.
5. **Interactivity**: `walk_files` → palette.py → `keyproto/legacy.py` synthetic keys
   (verified 2026-09-28: originally keys.py)
   → ctrl+p/ctrl+shift+p rebind → welcome rendering + pilot tests.
6. **Wrap-up**: `yaterc.example`, pyright 0 errors re-verification, full test run,
   `yate --version` dual entry points, real TUI launch smoke.

## Risks

- **OptionList + ModalScreen focus/up-down key forwarding**: fallback is "input filter +
  Enter executes the first item".
- **ctrl+shift+p real-terminal differences**: Windows Terminal sends it fine; if a terminal
  swallows the key, the `:` command and the `:commands` list registered in the panel still work.
- **ctrl+/ sending differences across terminals**: rely on Textual key-name mapping, verify
  with pilot; if it fails, rebind to another key.
- **welcome and virtual_size**: without raising the height only 1 line renders
  (already covered in the plan).
- **keymap rename external impact**: "silent `normal` alias→vsc" backs up old configs/old
  extension scripts.
