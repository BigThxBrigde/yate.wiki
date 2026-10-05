# plan_B: `python -m tools.pack rosters` Preview Generator + Temporary Preview Retirement

> **Implementation Status**: ✅ Implemented — 2026-10-05 full verification: document self-description is consistent with code artifacts.

- Parent: [README](overview.md) / Main Plan §2.3

- Effort: **Small** | Depends on: plan_A (read product bitmap)

## Goal

1. `tools/pack` gains a new `rosters` subcommand: regenerate the upscaled pixel-grid full-roster image from the **product bitmap** (`yate/editor_sprites`) + the product renderer in one step (single source of truth; planning-stage design draft retired).

2. Delete the temporary preview directory `.trae/documents/fancy_sym_preview/` wholesale.

## Changed File List (only these)

| File | Action | Content |
|---|---|---|
| `tools/pack/rosters.py` | New | `render_roster_svg(output: Path) -> None`: iterate `character_names()`, upscale pixel rectangle SVG (1 pixel = block) + title/frame-count annotations; default output `<repo>/roster.svg`, overridable via `--output` |
| `tools/pack/cli.py` | Modify | Register `rosters` subcommand (`--output`, default `DEFAULT_OUTPUT`); add one line to the docstring command table |

## Implementation Steps

1. `rosters.py`: Port the SVG assembly logic from the design draft `make_roster_preview.py`'s `sprite_rects`/`label`, swapping the data source to `yate.editor_sprites` (`get_character()` → `FRAMES`/`PALETTE`).

2. Register in `cli.py` (align with the existing `icon` subcommand style).

3. Run it and visually compare against the design draft's `roster.svg` (shape/color consistency).

4. **Delete the temporary directory** `.trae/documents/fancy_sym_preview/` (including `make_roster_preview.py`, the `roster.svg` baseline, and `__pycache__`; bitmap data already entered the product in plan_A, baseline regenerated anytime by this command).

## Acceptance Commands

```powershell
.venv\Scripts\python.exe -m tools.pack rosters          # exit 0, regenerate roster.svg
.venv\Scripts\python.exe -m pyright tools/pack/
Test-Path .trae\documents\fancy_sym_preview             # expect False
```

## Rollback

New command + one registration in cli; a revert removes it; the deleted temporary directory need not be restored.
