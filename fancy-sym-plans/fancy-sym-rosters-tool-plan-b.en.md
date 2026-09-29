# plan_B: `python -m tools.pack rosters` Preview Generator + Temporary Preview Retirement

- **Status: Completed (2026-09-27, commit `c019f22`)**
- Parent: [README](overview.md) / master plan §2.3
- Effort: **small** | Dependencies: plan_A (reads product bitmaps)

## Goals

1. Add a `rosters` subcommand to `tools/pack`: regenerate the enlarged pixel-grid full-roster image in one shot from the **product bitmaps** (`yate/
   editor_sprites`) + the product renderer
   (single source of truth; the planning-phase design draft is retired).
2. Delete the temporary preview directory `.trae/documents/fancy_sym_preview/` entirely.

## Changed File List (Change Only These)

| File | Action | Content |
|---|---|---|
| `tools/pack/rosters.py` | New | `render_roster_svg(output: Path) -> None`: iterate `character_names()`, generate an enlarged pixel-rectangle SVG (1 pixel = a square) + title/frame-count annotations; default output `<repo>/roster.svg`, overridable via `--output` |
| `tools/pack/cli.py` | Modify | Register the `rosters` subcommand (`--output`, default `DEFAULT_OUTPUT`); add one row to the docstring command table |

## Implementation Steps

1. `rosters.py`: port the SVG assembly logic from the design draft `make_roster_preview.py`'s
   `sprite_rects`/`label`, switching the data source to `yate.editor_sprites`
   (`get_character()` → `FRAMES`/`PALETTE`).
2. Register in `cli.py` (aligned with the existing `icon` subcommand style).
3. Run it and visually compare against the design draft's `roster.svg` (styling/colors consistent).
4. **Delete the temporary directory** `.trae/documents/fancy_sym_preview/` (including
   make_roster_preview.py, the roster.svg baseline, and __pycache__; the bitmap data has already
   entered the product via plan_A, and the baseline can be regenerated at any time by this command).

## Acceptance Commands

```powershell
.venv\Scripts\python.exe -m tools.pack rosters          # exit 0, regenerates roster.svg
.venv\Scripts\python.exe -m pyright tools/pack/
Test-Path .trae\documents\fancy_sym_preview             # expected False
```

## Rollback

One new command + one cli registration; a revert removes them. The deleted temporary directory does not need to be restored.
