# Wave d: theme → themes + cells + theme_files (issue IKK5F7)



## Goal



Split `yate/editor_view/theme.py` (805 lines) into a "broadcast hub + facade" and three independent modules:



- New `yate/editor_view/themes.py` (~500 lines): `Theme` class (53–126);

  all Catppuccin/One/Gruvbox factories and color tables (129–383); `THEMES` /

  `DEFAULT_THEME` (374–385); `available()` (484–486); `register_theme()`

  (489–503); `TEXTUAL_THEME_PREFIX` / `textual_theme_name` /

  `_MAPPED_COLOR_FIELDS` / `_OPAQUE_FIELDS` / `_DOC_HIT_RE` /

  `validate_theme` / `to_textual_theme` (506–657).

- New `yate/editor_view/cells.py` (~80 lines): all 6 character-geometry

  functions from `cell_width`…`expand_char` (732–805); depends only on

  `unicodedata`, zero in-project dependencies.

- New `yate/editor_view/theme_files.py` (~75 lines):

  `_loaded_theme_files` / `_theme_namespace` / `load_theme_file` /

  `load_theme_paths` (660–729); depends on `from .themes import Theme,

  register_theme`.

- Slim down `theme.py` (~140 lines): keep the broadcast mechanism `_active` /

  `active()` / `set_theme()` / `ThemeListener` / `Unsubscribe` / `_listeners` /

  `subscribe()` / `_notify()` / `attach()` / `detach()` (387–481);

  re-export all public symbols of `themes` / `cells` / `theme_files` from the

  header as the facade.



## Key Invariants



1. **Facade strategy**: 40+ sites of `from . import theme` / `from yate.editor_view import

   theme` / doc examples `from yate.editor_view.theme import THEMES` stay

   unchanged, one line unmodified.

2. The `_active` global and `set_theme` stay in theme.py — single source of

   truth for the "current theme"; `register_theme` (themes.py) does not touch

   `_active`.

3. Import direction (acyclic): `cells` (zero deps) ←; `themes →

   editor_syntax.tokens` (existing); `theme_files → themes`;

   `theme → themes, cells, theme_files`; external → theme (facade).



## Architecture Guards



- Do not add new external `editor_view` import surface; leave `UI_FROZEN_FILES`

  untouched (`flows/prompt_completion.py` / `flows/completion_flows.py`'s

  existing freeze entries for `yate.editor_view.theme` remain satisfied via the

  facade);

- Remove `editor_view/theme.py` from the line-count guard exemption set.



## Rule-side Sync



- Remove `editor_view/theme.py` from the line-count guard exemption set

  (`tests/test_architecture.py`);

- Synchronously remove the `editor_view/theme.py` entry from the exemption list

  in `.trae/rules/architecture-boundaries.md` §三.7 (a temporary registration

  from wave a being dismantled).



## Acceptance Commands



```powershell

.venv\Scripts\python.exe -m pyright yate/editor_view/

.venv\Scripts\python.exe -m pytest tests/test_theme_palettes.py tests/test_config.py -q

.venv\Scripts\python.exe -c "from yate.editor_view.theme import THEMES, active, set_theme, cell_len; print(len(THEMES))"

```



## Estimate



`themes.py` ~500; `cells.py` ~80; `theme_files.py` ~75; `theme.py` ~140.
