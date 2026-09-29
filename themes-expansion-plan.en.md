# Theme Expansion Plan: One / Gruvbox Built-ins + Dracula / Ayu Theme Templates

> **Implementation status (verified 2026-09-22): ✅ Implemented (the version
> numbers in §5 are partly outdated).**
>
> - Built-ins expanded from 4 to **8**: Catppuccin 4 + `onedark` /
>   `onelight` / `gruvbox-dark` / `gruvbox-light`
>   (`yate/editor_view/theme.py`, factories `_catppuccin` /
>   `_one_family` / `_gruvbox`).
> - Templates shipped with the package:
>   `yate/resources/theme_examples/dracula_theme.example`,
>   `ayu_theme.example` (not auto-loaded; after renaming to `*.py`
>   they are registered by the default directory scan);
>   `tests/test_theme_palettes.py` covers built-in color values and
>   template exec validation.
> - **The §5 version numbers 0.1.1 (dual-write) are outdated**:
>   `pyproject.toml` now uses `dynamic = ["version"]`; the single
>   source of the version is `yate/__init__.py` (currently **0.2.4**);
>   releases no longer dual-write.
> - Follow-up evolution: themes are further bridged into Textual
>   themes so that all overlay screens follow the current yate theme
>   (see `overlay-theme-consistency-plan.md`).

## Differences from the Current Implementation (write-back, 2026-09-22)

- **§1 "Current state" is a pre-implementation snapshot**: the current
  built-in themes are **8** (`mocha` / `frappe` / `macchiato` /
  `latte` / `onedark` / `onelight` / `gruvbox-dark` /
  `gruvbox-light`), plus two templates
  `yate/resources/theme_examples/dracula_theme.example` and
  `ayu_theme.example`.
- **§5 version numbers are void**: `pyproject.toml` is now
  `dynamic = ["version"]` (hatchling regex reads `yate/__init__.py`),
  **no more dual-write**; current version **0.2.4**. Releases only
  touch `yate/__init__.py` (see `changelog-plan.md` /
  `release-tool-plan.md`).
- **§4.2 packaging**: templates are automatically included in the
  wheel by hatchling — the wheel comment in `pyproject.toml`
  explicitly lists `resources/theme_examples/*.example`.
- **§4.1 template installation**: manual copying still works, but
  `yate --setup-defaults` one-shot installation is recommended (see
  `setup-defaults-plan.md`).
- **Themes further bridged into Textual themes**: `theme.py` adds
  `TEXTUAL_THEME_PREFIX` / `textual_theme_name` / `validate_theme` /
  `to_textual_theme`; `register_theme` rejects invalid colors (see
  `overlay-theme-consistency-plan.md`).

> Themes are delivered in two categories:
>
> - **Built-ins** (`THEMES` in `editor_view/theme.py`, registered on
>   import): `onedark`, `onelight`, `gruvbox-dark`, `gruvbox-light`;
> - **Theme templates** (shipped as `*.theme.example`): 
>   `dracula_theme.example` (Dracula) and `ayu_theme.example`
>   (ayu-dark / ayu-mirage / ayu-light). Templates are **not
>   auto-registered**; after the user copies them to `~/.yate/themes/`
>   and renames them to `*.py`, yate's existing default theme
>   directory scan automatically loads and registers them — no new
>   loading logic needed.
>
> Meanwhile the version goes `0.1.0 → 0.1.1`. The default theme
> remains `mocha`; this plan does not change the default.

---

## 1. Current State (based on code facts)

| Fact | Evidence |
|------|------|
| A theme = a frozen dataclass of chrome colors + syntax palette | [theme.py:29](yate/editor_view/theme.py#L29) `Theme` (33 color fields + `extra`) |
| 4 built-in Catppuccin sets, mocha default | [theme.py:202-209](yate/editor_view/theme.py#L202-L209) `THEMES` / `DEFAULT_THEME` |
| Built-in construction pattern | `_catppuccin(name, label, dark, palette_dict)` factory + raw palette dict |
| External theme loading mechanism already complete | `load_theme_file()` execs a single file; `load_theme_paths()` globs only **`*.py`** in directories (skips underscore-prefixed); injects `Theme`/`register_theme()` into the namespace; file errors are logged, not fatal |
| Default scan directories (no config needed) | [cli.py:175-178](yate/cli.py#L175-L178): `./themes`, `~/.yate/themes` |
| Load priority (unchanged by this plan) | built-ins < default directories < yaterc `theme_dirs` < `--theme-dir` |
| yaterc namespace also injects register_theme | [config.py:163](yate/config.py#L163) |
| Established location for bundled non-code resources | `yate/resources/` (manual md, font config); both PyInstaller specs package resources as whole directories, wheel includes them automatically |
| No standalone theme test file | theme assertions are scattered across test_config.py / test_cli.py |
| Version dual-write | both `yate/__init__.py` and `pyproject.toml` are `0.1.0` |

---

## 2. Decision Points (please flag any disagreement during review)

1. **Gruvbox ships dark + light** (`gruvbox-dark` / `gruvbox-light`),
   pairing with One Dark/Light; dark-only would simply drop one set.
2. **Dracula/Ayu do not enter the built-in registry, and no loading
   code is added**. They ship as `*.theme.example` templates in
   `yate/resources/theme_examples/`, distributed with the wheel /
   PyInstaller builds; after the user copies and renames them to
   `*.py`, the existing default directory scan loads them
   automatically. This guarantees: ① without copying, zero side
   effects and no appearance in the `:theme` list; ② the templates
   are the official teaching examples demonstrating "custom themes
   via the pure public API".
3. **Two template files**: `dracula_theme.example` (registers 1
   theme), `ayu_theme.example` (one file registers 3 themes,
   demonstrating multi-registration from a single file).
4. Ayu series = `ayu-dark` / `ayu-mirage` / `ayu-light`; Dracula ships
   the classic palette only; Soft and other variants deferred.
5. Default theme unchanged (`mocha`).

---

## 3. Built-in Theme Design (theme.py)

### 3.1 Construction Approach

Keep the "raw palette dict + family factory" pattern, one factory per
family, preserving upstream color names, with the palette provenance
in comments:

```python
def _one_family(name, label, dark, p)   # onedark / onelight share semantic slots
def _gruvbox(name, label, dark, p)      # gruvbox dark/light share semantic slots
```

The palette dicts hold only the upstream raw colors; the factories
map them onto the 33 `Theme` fields; slots with no upstream
counterpart (mode chip, match, on_accent, etc.) are derived by family
semantics, with the rules written into the docstring.

### 3.2 Palettes (do the final check against the upstream links at implementation time)

**One Dark** (Atom One Dark): bg `#282c34`, panel `#21252b`, surface
`#2c313a`, border `#3a3f4b`, selection `#3e4451`, fg `#abb2bf`,
fg_dim `#5c6370`, fg_muted `#636d83`, fg_bright `#c8ccd4`, accent
`#61afef`, accent2 `#c678dd`, green `#98c379`, yellow `#e5c07b`, red
`#e06c75`, orange `#d19a66`, cyan `#56b6c2`, on_accent `#282c34`.

Syntax mapping: keyword `#c678dd`, string `#98c379`, number
`#d19a66`, comment `#5c6370` (italics handled uniformly by
`syntax_style`), function `#61afef`, type `#e5c07b`, constant
`#d19a66`, builtin `#e06c75`, decorator/operator `#56b6c2`, property
`#e06c75`.
Mode chips: normal blue / insert green / visual purple / command
orange.

**One Light** (Atom One Light): bg `#fafafa`, panel/surface
`#f0f0f1`, border `#d4d4d4`, selection `#e5e5e6`, fg `#383a42`,
fg_dim `#a0a1a7`, fg_muted `#696c77`, fg_bright `#23252b`, accent
`#4078f2`, accent2 `#a626a4`, green `#50a14f`, yellow `#c18401`, red
`#e45649`, orange `#986801`, cyan `#0184bc`, on_accent `#ffffff`;
syntax slots mirror the dark variant.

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

Syntax mapping: keyword red, string green, number purple, function
green, type yellow, constant orange, builtin orange,
decorator/property aqua, operator orange; mode chips =
blue/green/purple/orange.

### 3.3 Registration and Docstrings

```python
THEMES: dict[str, Theme] = {
    # existing Catppuccin four ...
    "onedark": ...,
    "onelight": ...,
    "gruvbox-dark": ...,
    "gruvbox-light": ...,
}
```

Labels: `One Dark` / `One Light` / `Gruvbox Dark` / `Gruvbox Light`;
update the module docstring (no longer Catppuccin-only).

---

## 4. Theme Templates: `yate/resources/theme_examples/`

### 4.1 Files and Loading Rationale

```
yate/resources/theme_examples/
  dracula_theme.example     # register_theme(Theme(...))  → dracula
  ayu_theme.example         # register_theme(...) × 3     → ayu-dark/mirage/light
```

- The file contents are **ordinary Python theme files**, isomorphic to
  what users put in `~/.yate/themes/`; they rely only on the
  loader-injected `Theme` / `register_theme()` (the conventions
  already explained in [themes.zh.md](yate/docs/themes.zh.md#L63))
  and import no yate internal modules;
- The `.example` suffix makes the directory scan's `glob("*.py")`
  **naturally ignore** them: sitting in resources they are never
  auto-registered, never appear in the `:theme` list, and do not
  affect `--diag`;
- How the user uses them (copy and rename; from then on fully
  automatic):

```powershell
# Windows (PowerShell)
New-Item -ItemType Directory -Force "$HOME\.yate\themes" | Out-Null
Copy-Item <yate资源目录>\theme_examples\dracula_theme.example `
          "$HOME\.yate\themes\dracula.py"
Copy-Item <yate资源目录>\theme_examples\ayu_theme.example `
          "$HOME\.yate\themes\ayu.py"
yate
::theme dracula
```

```bash
# Linux / macOS
mkdir -p ~/.yate/themes
cp <yate资源目录>/theme_examples/dracula_theme.example ~/.yate/themes/dracula.py
cp <yate资源目录>/theme_examples/ayu_theme.example     ~/.yate/themes/ayu.py
```

On the next launch the default directory scan at
[cli.py:175](yate/cli.py#L175) loads them automatically; to uninstall,
just delete the `*.py`. The top comments of the templates state the
install location and renaming requirement.

> Locating the resources directory: for source/wheel installs it is
> `<site-packages>/yate/resources/theme_examples/`; for PyInstaller
> onedir it is `<install dir>/yate/resources/theme_examples/`, and
> onefile is inside the unpack temp directory. The manual notes that
> the paths section of `yate --diag` shows the resources location
> (diag already has a resources path line).

### 4.2 Packaging

- Both PyInstaller specs already package `yate/resources` as a whole
  directory, **zero spec changes**;
- The wheel collects bundled non-code files automatically via
  hatchling (the verification step must actually build to confirm
  `.example` files are collected; if filtered, add
  `artifacts`/force-include config in pyproject);
- No new Python modules, no changes to cli.py / config.py / load
  priority.

### 4.3 Dracula Palette (dracula_theme.example)

bg `#282a36`, panel `#21222c`, surface `#44475a`, border/selection
`#44475a`, fg `#f8f8f2`, fg_dim `#6272a4`, fg_muted `#7b88a8`,
fg_bright `#ffffff`, accent cyan `#8be9fd`, accent2 purple
`#bd93f9`, green `#50fa7b`, yellow `#f1fa8c`, red `#ff5555`, orange
`#ffb86c`, pink `#ff79c6`, on_accent `#282a36`.
Syntax: keyword/operator/decorator pink, string yellow,
number/constant purple, comment `#6272a4`, function green,
type/property cyan, builtin red.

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

Implementation requirement: verify slot by slot against the current
[ayu-colors](https://github.com/ayu-theme/ayu-colors) values; the
table above fixes the semantic mapping direction and must not rely on
memory; the three themes share identical syntax slot mappings and
differ only in color values; the `dark` flag is True for
dark/mirage, False for light.

### 4.5 Template File Example Skeleton

```python
# Dracula theme for yate -- copy this file to:
#   ~/.yate/themes/dracula.py                  (Linux/macOS)
#   %USERPROFILE%\.yate\themes\dracula.py      (Windows)
# After copying it must have the .py suffix to be auto-loaded by the default directory scan
# Palette: https://draculatheme.com/contribute#color-palette

register_theme(Theme(
    name="dracula",
    label="Dracula",
    dark=True,
    bg="#282a36",
    # ... all 33 fields filled in
))
```

---

## 5. Version 0.1.1

| File | Change |
|------|------|
| [yate/__init__.py](yate/__init__.py#L11) | `__version__ = "0.1.1"` |
| [pyproject.toml](pyproject.toml#L7) | `version = "0.1.1"` |

Change both (the dynamic-version rework is not yet in place). Verify
with `yate --version`.

---

## 6. Documentation Updates

| File | Content |
|------|------|
| `yate/docs/themes.zh.md` / `themes.en.md` | Change the opening to "8 built-ins (Catppuccin 4 + One/Gruvbox 4) + official theme templates (Dracula/Ayu)"; add "Method E: install from bundled templates" to section 2 with copy/rename commands and the "`.example` is not loaded, `.py` is" note; section 4 references the template sources as a complete customization example |
| `yate/resources/manual.zh.md` / `manual.en.md` | Sync the theme lists in sections 10.3 / 11, add template install steps |
| `README.md` / `README.zh.md` | Update the theme description line to 8 built-ins + template extensions |
| `yate/yaterc.example` | Complete the theme-name enumeration in comments |
| `yate/editor_view/theme.py` | Update the module docstring |
| `.trae/documents/themes-expansion-plan.md` | This document |

`--diag` needs no change: all 8 built-ins always appear in the themes
section; templates appear only after the user copies them — the
diagnostics show exactly what is loaded.

---

## 7. Implementation Steps

1. Change the version to 0.1.1 in both places.
2. theme.py: One/Gruvbox palette dicts + two factories, register the
   4 built-in themes, update the docstring.
3. Create `yate/resources/theme_examples/dracula_theme.example`,
   `ayu_theme.example` (with install comments, complete 33 fields;
   verify Ayu colors upstream).
4. Add tests (section 8), full pytest + pyright strict.
5. Sync bilingual docs, manual, README, yaterc.example.
6. Manual TUI check: `:theme <name>` each of the 8 built-ins; after
   copying the templates as `.py`, the 4 dracula/ayu themes appear in
   the list and can be switched; they disappear after deleting the
   files.
7. Packaging check: build the wheel and onedir/onefile, confirm
   `.example` files are in the package; copying a template from the
   package path to `~/.yate/themes` auto-loads it.

---

## 8. Test Plan (new `tests/test_theme_palettes.py`)

**Built-in themes**:

- Iterate all 8 built-ins: every `Theme` field non-empty, colors match
  `^#[0-9a-f]{6}$`, `name` equals the registry key, `dark` is a bool;
- For each theme, call `syntax_color()`/`syntax_style("comment")`
  across all `SYNTAX_KINDS`, asserting valid colors and italic
  comments;
- `set_theme("onedark")` takes effect; the unknown-theme KeyError
  message contains all 8 built-in names;
  restore `mocha` at the end of tests (following the test_config.py
  global-state restore discipline).

**Theme templates** (read directly from resources, not copied into
any load directory):

- The two `.example` files exist, are UTF-8 text, and contain
  `register_theme(Theme(`;
- `exec` the template source with the same injected namespace as
  `load_theme_file` (collecting into a test registry, or using the
  real `register_theme` and cleaning up keys in tearDown), assert
  `dracula` and `ayu-dark/mirage/light` are registered, and each
  passes the same color-format/field-completeness checks;
- **Laziness validation**: when `load_theme_paths` scans the
  templates' own directory, nothing is registered (glob `*.py` does
  not match `.example`);
- **End to end**: in a TemporaryDirectory, **copy the templates as
  `*.py`**, call `load_theme_paths([dir], errors)`, assert all 4
  themes register and errors is empty; copying with a non-`.py`
  suffix registers nothing;
- **Isolation discipline**: template sources must not contain
  `from yate` / `import yate` (injected names only), guaranteeing an
  environment identical to user theme files.

**Version**: `yate.__version__ == "0.1.1"` and pyproject.toml
contains `version = "0.1.1"`.

```powershell
python -m pytest tests/test_theme_palettes.py tests/test_config.py tests/test_cli.py -v
python -m pytest tests/ -v
```

---

## 9. File Change List

| File | Operation | Notes |
|------|------|------|
| `yate/editor_view/theme.py` | modify | One/Gruvbox palettes and factories, register 4 themes, docstring |
| `yate/resources/theme_examples/dracula_theme.example` | add | Dracula template (with install comments), auto-loaded after copying as `.py` |
| `yate/resources/theme_examples/ayu_theme.example` | add | ayu-dark/mirage/light three-theme template |
| `yate/__init__.py` | modify | version 0.1.1 |
| `pyproject.toml` | modify | version 0.1.1 (if the wheel misses `.example`, add force-include here) |
| `tests/test_theme_palettes.py` | add | built-in palettes, template exec validation, lazy/end-to-end loading, version test |
| `yate/docs/themes.zh.md`, `themes.en.md` | modify | 8 built-ins + template install Method E |
| `yate/resources/manual.zh.md`, `manual.en.md` | modify | theme list and template install steps |
| `README.md`, `README.zh.md`, `yate/yaterc.example` | modify | theme wording/name lists |
| `.trae/documents/themes-expansion-plan.md` | modify | this document (changed to the template approach) |

Explicitly **no additions/modifications**: any theme loader code
(the load_* parts of cli.py, config.py, theme.py), PyInstaller specs,
or the Python package structure.

---

## 10. Future Extension Directions

- Add `solarized_theme.example`, Dracula Soft, and more templates;
- `yate --install-theme <name>` to copy bundled templates to
  `~/.yate/themes` in one command (a new CLI feature, not done in
  this plan);
- A theme preview command `:theme-preview` (sample code rendering
  snapshots per theme);
- Once templates and built-ins mature they can swap places (built-in
  ↔ template differ only in delivery location).
