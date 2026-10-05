# Theme Expansion Plan: One / Gruvbox Built-in + Dracula / Ayu Theme Templates


> **Implementation status**: ✅ Implemented — 2026-10-05 full audit: documentation self-description is consistent with code artifacts.

>

> - Built-in themes expanded from 4 to **8**: Catppuccin 4 + `onedark` / `onelight` /
>
>   `gruvbox-dark` / `gruvbox-light` (`yate/editor_view/theme.py`, factories
>
>   `_catppuccin` / `_one_family` / `_gruvbox`).
>
> - Templates shipped with the package: `yate/resources/theme_examples/dracula_theme.example`,
>
>   `ayu_theme.example` (not auto-loaded; renamed to `*.py` then auto-registered
>
>   by default directory scanning); `tests/test_theme_palettes.py` covers built-in
>
>   color values and template exec validation.
>
> - **Version number 0.1.1 in §5 (dual-written) is outdated**: `pyproject.toml` now
>
>   uses `dynamic = ["version"]`; the single source of truth is `yate/__init__.py`
>
>   (currently **0.2.4**), so releases no longer dual-write.
>
> - Further evolution: themes are further integrated into the Textual theme bridge,
>
>   making all overlay screens follow the current yate theme
>
>   (see `overlay-theme-consistency-plan.md`).



## Differences from Current Implementation (write-back, 2026-09-22)



- **§1 "Current State" is a pre-implementation snapshot**: current built-in themes are **8**
  (`mocha` / `frappe` / `macchiato` / `latte` / `onedark` / `onelight` / `gruvbox-dark` /
  `gruvbox-light`), plus two templates `yate/resources/theme_examples/dracula_theme.example`
  and `ayu_theme.example`.

- **§5 version number is void**: `pyproject.toml` is now `dynamic = ["version"]`
  (hatchling regex reads `yate/__init__.py`), **no longer dual-written**; current version **0.2.4**.
  Releases only change `yate/__init__.py` (see `changelog-plan.md` / `release-tool-plan.md`).

- **§4.2 packaging**: templates are automatically bundled into the wheel by hatchling — the
  wheel comment in `pyproject.toml` explicitly lists `resources/theme_examples/*.example`.

- **§4.1 template installation**: manual copy is still valid, but `yate --setup-defaults`
  one-click install is preferred (see `setup-defaults-plan.md`).

- **Themes further integrated into the Textual theme bridge**: `theme.py` adds
  `TEXTUAL_THEME_PREFIX` / `textual_theme_name` / `validate_theme` / `to_textual_theme`,
  and `register_theme` rejects illegal colors (see `overlay-theme-consistency-plan.md`).



> Themes are delivered in two categories:
>
>
>
> - **Built-in** (registered on import via `THEMES` in `editor_view/theme.py`):
>
>   `onedark`, `onelight`, `gruvbox-dark`, `gruvbox-light`;
>
> - **Theme templates** (`*.theme.example` shipped with the package):
>
>   `dracula_theme.example` (Dracula) and `ayu_theme.example`
>
>   (ayu-dark / ayu-mirage / ayu-light). Templates are **not auto-registered**;
>
>   after the user copies them to `~/.yate/themes/` and renames to `*.py`, yate's
>
>   existing default theme-directory scan auto-loads and registers them — no new
>
>   loading logic required.
>
>
>
> Version number also `0.1.0 → 0.1.1`. Default theme remains `mocha`; this plan
> does not change the default.



---

## 1. Current State (based on code facts)



| Fact | Evidence |
|------|------|
| A theme = a frozen dataclass of chrome colors + syntax palette | ](../../yate/editor_view/theme.py#L29) `Theme` (33 color fields + `extra`) |
| 4 built-in Catppuccin themes, mocha default | ](../../yate/editor_view/theme.py#L202-L209) `THEMES` / `DEFAULT_THEME` |
| Built-in construction paradigm | `_catppuccin(name, label, dark, palette_dict)` factory + raw palette dict |
| External theme loading mechanism already complete | `load_theme_file()` execs a single file; `load_theme_paths()` globs only **`*.py`** for a directory (skips underscore-prefixed); injects `Theme`/`register_theme()` into namespace; file errors are only logged, not fatal |
| Default scan directories (no config needed) | ](../../yate/cli.py#L175-L178): `./themes`, `~/.yate/themes` |
| Load priority (unchanged by this plan) | built-in < default dir < yaterc `theme_dirs` < `--theme-dir` |
| yaterc namespace also injects register_theme | ](../../yate/config.py#L163) |
| Established location for non-code package resources | `yate/resources/` (manual md, font config); two PyInstaller specs bundle resources as whole directories; wheel auto-includes |
| No standalone theme test file | theme assertions scattered in test_config.py / test_cli.py |
| Version dual-written | both `yate/__init__.py` and `pyproject.toml` are `0.1.0` |



---

## 2. Decision Points (please flag during review if not agreed)



1. **Gruvbox ships both dark + light** (`gruvbox-dark` / `gruvbox-light`),
   mirroring the One Dark/Light pair; if only dark is wanted, one can be dropped.

2. **Dracula/Ayu are not added to the built-in registry, nor is any loading code
   added**. They are placed as `*.theme.example` templates in
   `yate/resources/theme_examples/`, shipped via wheel / PyInstaller; after the user
   copies and renames to `*.py`, they are auto-loaded by the existing default directory
   scan. This guarantees: ① zero side effects if not copied, and they won't appear in
   the `:theme` list; ② the templates serve as official teaching examples demonstrating
   "custom themes via public-only API".

3. **Two template files**: `dracula_theme.example` (registers 1 theme),
   `ayu_theme.example` (one file registers 3 themes, demonstrating multi-registration
   in a single file).

4. Ayu series = `ayu-dark` / `ayu-mirage` / `ayu-light`; Dracula ships only the
   classic colors, variants like Soft are left for later.

5. Default theme unchanged (`mocha`).



---

## 3. Built-in Theme Design (theme.py)



### 3.1 Construction Method



Follow the "raw palette dict + family factory" paradigm — one factory function per
family, preserving upstream color names and annotating palette sources in comments:



```python

def _one_family(name, label, dark, p)   # onedark / onelight share semantic slots

def _gruvbox(name, label, dark, p)      # gruvbox dark/light share semantic slots

```



The palette dict holds only upstream raw colors; the factory maps them to the 33
fields of `Theme`; slots with no upstream counterpart (mode chip, match, on_accent,
etc.) are derived by family semantics, with rules written into the docstring.



### 3.2 Palette (perform final verification against upstream links at implementation time)



**One Dark** (Atom One Dark): bg `#282c34`, panel `#21252b`, surface
`#2c313a`, border `#3a3f4b`, selection `#3e4451`, fg `#abb2bf`,
fg_dim `#5c6370`, fg_muted `#636d83`, fg_bright `#c8ccd4`, accent
`#61afef`, accent2 `#c678dd`, green `#98c379`, yellow `#e5c07b`, red
`#e06c75`, orange `#d19a66`, cyan `#56b6c2`, on_accent `#282c34`.



Syntax mapping: keyword `#c678dd`, string `#98c379`, number `#d19a66`,
comment `#5c6370` (italics handled uniformly by `syntax_style`), function
`#61afef`, type `#e5c07b`, constant `#d19a66`, builtin `#e06c75`,
decorator/operator `#56b6c2`, property `#e06c75`.
Mode chips: normal blue / insert green / visual purple / command orange.



**One Light** (Atom One Light): bg `#fafafa`, panel/surface `#f0f0f1`,
border `#d4d4d4`, selection `#e5e5e6`, fg `#383a42`, fg_dim `#a0a1a7`,
fg_muted `#696c77`, fg_bright `#23252b`, accent `#4078f2`, accent2
`#a626a4`, green `#50a14f`, yellow `#c18401`, red `#e45649`, orange
`#986801`, cyan `#0184bc`, on_accent `#ffffff`; syntax slots symmetric to dark.



**Gruvbox Dark Medium / Light Medium**
(<https://github.com/morhetz/gruvbox#palette>):



| Role | dark | light |
|---|---|---|
| bg | `#282828` | `#fbf1c7` |
| panel / surface | `#3c3836` | `#ebdbb2` |
| border / selection | `#504945` | `#d5c4a1` |
| fg | `#ebdbb2` | `#3c3836` |
| fg_dim (comment gray) | `#928374` | `#7c6f64` |
| fg_muted | `#a89984` | `#665c54` |
| fg_bright | `#fbf1c7` | `#282828` |
| blue | `#83a598` | `#076678` |
| purple | `#d3869b` | `#8f3f71` |
| green / aqua | `#b8bb26` / `#8ec07c` | `#79740e` / `#427b58` |
| yellow | `#fabd2f` | `#b57614` |
| red / orange | `#fb4934` / `#fe8019` | `#9d0006` / `#af3a03` |
| on_accent | `#282828` | `#fbf1c7` |



Syntax mapping: keyword red, string green, number purple, function green,
type yellow, constant orange, builtin orange, decorator/property aqua,
operator orange; mode chips = blue/green/purple/orange.



### 3.3 Registration and Docstrings



```python

THEMES: dict[str, Theme] = {

    # existing four Catppuccin themes ...

    "onedark": ...,

    "onelight": ...,

    "gruvbox-dark": ...,

    "gruvbox-light": ...,

}

```



label: `One Dark` / `One Light` / `Gruvbox Dark` / `Gruvbox Light`;
update the module docstring (no longer describes only Catppuccin).



---

## 4. Theme Templates: `yate/resources/theme_examples/`



### 4.1 Files and Loading Principle



```

yate/resources/theme_examples/

  dracula_theme.example     # register_theme(Theme(...))  → dracula

  ayu_theme.example         # register_theme(...) × 3     → ayu-dark/mirage/light

```



- The file content is a **normal Python theme file**, structurally identical to what
  a user places in `~/.yate/themes/`; it depends only on the `Theme` / `register_theme()`
  injected by the loader (see the convention documented at
  ](../../yate/docs/themes.zh.md#L63)), and imports no internal yate module;

- The `.example` suffix makes the directory scan's `glob("*.py")` **naturally ignore**
  them: placed in resources they are never auto-registered, won't appear in the
  `:theme` list, and don't affect `--diag`;

- User usage (copy and rename; afterwards fully automatic):



```powershell

# Windows (PowerShell)

New-Item -ItemType Directory -Force "$HOME\.yate\themes" | Out-Null

Copy-Item <yate资源目录>\theme_examples\dracula_theme.example `

          "$HOME\.yate\themes\dracula.py"

Copy-Item <yate资源目录>\theme_examples\ayu_theme.example `

          "$HOME\.yate\themes\ayu.py"

yate

:theme dracula

```



```bash

# Linux / macOS

mkdir -p ~/.yate/themes

cp <yate资源目录>/theme_examples/dracula_theme.example ~/.yate/themes/dracula.py

cp <yate资源目录>/theme_examples/ayu_theme.example     ~/.yate/themes/ayu.py

```



On next startup the default directory scan at ](../../yate/cli.py#L175)
auto-loads them; to uninstall simply delete that `*.py`. The template top comment
states the install location and rename requirement.



> Resource directory location: for source / wheel install it is
> `<site-packages>/yate/resources/theme_examples/`; for PyInstaller onedir it is
> `<install dir>/yate/resources/theme_examples/`, and onefile is inside the unpacked
> temp directory. The manual notes that `yate --diag`'s paths section shows the
> resources location (diag already has a resources path line).



### 4.2 Packaging



- Both PyInstaller specs already bundle the entire `yate/resources` directory — **zero
  spec changes**;

- The wheel auto-includes non-code files via hatchling (verify by actually building
  in the validation step that `.example` suffixes are also collected; if filtered out,
  add `artifacts`/force-include config in pyproject);

- No new Python module, no changes to cli.py / config.py / load priority.



### 4.3 Dracula Palette (dracula_theme.example)



bg `#282a36`, panel `#21222c`, surface `#44475a`, border/selection
`#44475a`, fg `#f8f8f2`, fg_dim `#6272a4`, fg_muted `#7b88a8`,
fg_bright `#ffffff`, accent cyan `#8be9fd`, accent2 purple `#bd93f9`,
green `#50fa7b`, yellow `#f1fa8c`, red `#ff5555`, orange `#ffb86c`,
pink `#ff79c6`, on_accent `#282a36`.
Syntax: keyword/operator/decorator pink, string yellow, number/constant
purple, comment `#6272a4`, function green, type/property cyan, builtin
red.



### 4.4 Ayu Palette (ayu_theme.example, registers 3 themes)



| Role | ayu-dark | ayu-mirage | ayu-light |
|---|---|---|---|
| bg | `#0f1419` | `#1f2430` | `#fafafa` |
| panel | `#0b0e13` | `#191e2a` | `#f3f4f5` |
| surface | `#1a1f29` | `#232834` | `#f0f0f0` (verify upstream) |
| fg | `#bfbdb6` | `#cbccc6` | `#5c6166` |
| fg_dim | `#626a73` | `#5c6773` | `#a0a4ab` |
| blue | `#59c2ff` | `#73d0ff` | `#399ee6` |
| purple | `#dfbfff` | `#d4bfff` | `#a37acc` |
| green/teal | `#95e6cb` | `#7fd962` | `#86b300`/`#4cbf99` |
| yellow | `#ffb454` | `#ffcc66` | `#ff9940` |
| red/orange | `#ff3333`/`#ff8f40` | `#f28779`/`#ffad66` | `#f07178`/`#fa8d3e` |



Implementation requirement: verify each slot against the current colors from
[ayu-colors](https://github.com/ayu-theme/ayu-colors); the table above fixes the
semantic mapping direction, not from memory values; the three themes share identical
syntax slot mappings, only colors differ; `dark` flag is True for dark/mirage and
False for light.



### 4.5 Template File Skeleton Example



```python

# Dracula theme for yate -- copy this file to:

#   ~/.yate/themes/dracula.py                  (Linux/macOS)

#   %USERPROFILE%\.yate\themes\dracula.py      (Windows)

# Must have a .py suffix after copying to be auto-loaded by default directory scan

# Palette: https://draculatheme.com/contribute#color-palette



register_theme(Theme(

    name="dracula",

    label="Dracula",

    dark=True,

    bg="#282a36",

    # ... all 33 fields filled in completely

))

```



---

## 5. Version 0.1.1



| File | Change |
|------|------|
| ](../../yate/__init__.py#L11) | `__version__ = "0.1.1"` |
| ](../../pyproject.toml#L7) | `version = "0.1.1"` |



Change both (the dynamic-version refactor is not yet landed). Verify `yate --version`.



---

## 6. Documentation Updates



| File | Content |
|------|------|
| `yate/docs/themes.zh.md` / `themes.en.md` | Intro changed to "8 built-in (Catppuccin 4 + One/Gruvbox 4) + official theme templates (Dracula/Ayu)"; §2 adds "Method E: install from shipped templates", giving copy/rename commands and the note that "`.example` is not loaded, only `.py` is loaded"; §4 references the template source as a complete customization example |
| `yate/resources/manual.zh.md` / `manual.en.md` | 10.3 / 11 theme list synced, template install steps added |
| `README.md` / `README.zh.md` | theme description line updated to 8 built-in + template extension |
| `yate/yaterc.example` | theme name list in comments completed |
| `yate/editor_view/theme.py` | module docstring updated |
| `.trae/documents/themes-expansion-plan.md` | this document |



`--diag` needs no change: the 8 built-in themes always appear in the themes section;
templates only appear after the user copies them, so diagnostics reflect actual loading.



---

## 7. Implementation Steps



1. Change version to 0.1.1 in both places.

2. theme.py: One/Gruvbox palette dicts + two factories, register 4 built-in themes,
   update docstring.

3. Create `yate/resources/theme_examples/dracula_theme.example`,
   `ayu_theme.example` (with install comments, complete 33 fields; Ayu colors
   verified against upstream).

4. Add tests (§8), full pytest + pyright strict.

5. Sync bilingual docs, manual, README, yaterc.example.

6. Manual TUI check: iterate over all 8 built-in via `:theme <name>`; after copying
   templates to `.py`, the 4 dracula/ayu themes appear in the list and are switchable;
   disappear after deletion.

7. Packaging check: build wheel and onedir/onefile, confirm `.example` is inside the
   package; after copying the template from the in-package path to `~/.yate/themes` it
   auto-loads.



---

## 8. Test Plan (new `tests/test_theme_palettes.py`)



**Built-in themes**:



- Iterate over all 8 built-in: every `Theme` field non-empty, colors match
  `^#[0-9a-f]{6}$`, `name` equals the registry key, `dark` is bool;

- For each theme, call `syntax_color()` / `syntax_style("comment")` against all
  `SYNTAX_KINDS`, returning valid colors and comment is italic;

- `set_theme("onedark")` takes effect; unknown theme KeyError message contains all 8
  built-in names; restore `mocha` at test end (following the global-state restoration
  discipline in test_config.py).



**Theme templates** (read directly from resources, not copied into any load dir):



- Both `.example` files exist, are UTF-8 text, contain `register_theme(Theme(`;

- `exec` the template source with the same injected namespace as `load_theme_file`
  (collect into a test registry, or use the real `register_theme` and clean up keys in
  tearDown), assert that `dracula` and `ayu-dark/mirage/light` are registered, and
  each passes the same color-format / field-completeness checks;

- **Lazy verification**: `load_theme_paths` scanning the template directory directly
  registers nothing (glob `*.py` does not match `.example`);

- **End-to-end**: in a TemporaryDirectory, copy the template **to `*.py`**,
  after `load_theme_paths([dir], errors)` the 4 themes register successfully and errors
  is empty; copying to a non-`.py` suffix registers nothing;

- **Isolation discipline**: template source contains no `from yate` / `import yate`
  (relies only on injected names), guaranteeing an environment identical to user theme
  files.



**Version**: `yate.__version__ == "0.1.1"` and pyproject.toml contains
`version = "0.1.1"`.



```powershell

python -m pytest tests/test_theme_palettes.py tests/test_config.py tests/test_cli.py -v

python -m pytest tests/ -v

```



---

## 9. File Change List



| File | Action | Description |
|------|------|------|
| `yate/editor_view/theme.py` | Modify | One/Gruvbox palette and factories, register 4 themes, docstring |
| `yate/resources/theme_examples/dracula_theme.example` | Add | Dracula template (with install comments), auto-loads after copying to `.py` |
| `yate/resources/theme_examples/ayu_theme.example` | Add | ayu-dark/mirage/light three-theme template |
| `yate/__init__.py` | Modify | version 0.1.1 |
| `pyproject.toml` | Modify | version 0.1.1 (if wheel misses `.example`, add force-include here) |
| `tests/test_theme_palettes.py` | Add | built-in palette, template exec validation, lazy/end-to-end load, version test |
| `yate/docs/themes.zh.md`, `themes.en.md` | Modify | 8 built-in + template install Method E |
| `yate/resources/manual.zh.md`, `manual.en.md` | Modify | theme list and template install steps |
| `README.md`, `README.zh.md`, `yate/yaterc.example` | Modify | theme wording/names |
| `.trae/documents/themes-expansion-plan.md` | Modify | this document (changed to template approach) |



Explicitly **not added / not modified**: any theme loader code (cli.py, config.py,
the load_* part of theme.py), PyInstaller spec, Python package structure.



---

## 10. Future Extensible Directions



- Add more templates such as `solarized_theme.example`, Dracula Soft, etc.;

- `yate --install-theme <name>` to copy shipped templates to `~/.yate/themes` in one
  step (a new CLI feature, not done in this plan);

- Theme preview command `:theme-preview` (sample code rendering theme snapshots);

- Once templates and built-ins mature, they can be moved between each other (built-in
  ↔ template only changes delivery location).
