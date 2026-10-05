# plan_A: L0 Sprite Pack (Rendering + Registry + 27 Character Bitmaps)

> **Implementation status**: ✅ Implemented — 2026-10-05 full audit: document self-description is consistent with code artifacts.

- Parent: [README](overview.md) / Main Plan §2.3 §4.4
- Effort: **Large** (bitmap drawing primarily) | Dependencies: none
- Artifacts: `yate/editor_sprites/` package + `tests/test_editor_sprites.py`

## Goal

1. L0 pure-logic sprite pack: half-block per-pixel rendering (no Textual dependency), character registry, shuffle carousel, walk x-coordinate calculation.
2. 27 character bitmaps landed as data modules per the Main Plan §4.4 spec (all characters ≥2 frames, frames same size, palette keys complete).

## Non-Goals

- No touching Textual / Screen (plan_D); no PNG import (later enhancement); no config parsing (plan_C).

## Changed File List (only these)

| File | Action | Content |
|---|---|---|
| `yate/editor_sprites/__init__.py` | new | lazy package docstring, no re-export (§三.5) |
| `yate/editor_sprites/render.py` | new | types `Frame`/`Palette`/`Glyph`; `walk_x(tick, width, sprite_w, span_px)`; `render_cells(frame, palette, tick)` → pure function returning per-column `(glyph, color)` |
| `yate/editor_sprites/characters.py` | new | registry `CHARACTERS: dict[str, Sprite]`; `character_names()`; `get_character(name)`; `shuffle_order(names, rng)` with no consecutive repeats |
| `yate/editor_sprites/chars/` | new | 27 data modules (mario.py, goomba.py, …, slime.py), each module with `FRAMES + PALETTE` constants |
| `tests/test_editor_sprites.py` | new | see acceptance |
| `tests/test_architecture.py` | modify | `UI_FREE_PACKAGES` (:84) add `"editor_sprites"` — new L0 package included in R12 UI-free guard (v6.1 review addition) |

## Implementation Steps

1. **Types and rendering functions**: `render.py` — the four half-block forms (same-color `█` / different-color `▀ fg on bg` / single-edge `▀` or `▄` / space), `walk_x` overflow wraparound. Algorithm consistent with the design draft `make_roster_preview.py::halfblock_lines`.
2. **Data modules**: migrate the 27 bitmap groups from the design draft `.trae/documents/fancy_sym_preview/make_roster_preview.py` (ASCII lines → `tuple[str, ...]`, palette keys → hex colors); assert on import that frames are same size and keys are complete. ghost×4 share the `_ghost.py` template with recoloring.
3. **Registry**: `characters.py` aggregation + shuffle (`random.shuffle` for full permutation, reshuffle on exhaustion, no adjacent repeats).
4. **Tests**.

## Acceptance Commands (worktree root)

```powershell
.venv\Scripts\python.exe -m pytest tests/test_editor_sprites.py -q
.venv\Scripts\python.exe -m pyright yate/editor_sprites/
```

Test assertion checklist: one example each of the four half-block forms; `walk_x` wraparound; each character's frames same size; palette keys complete; **all characters ≥2 frames**; `character_names() == 27`; `shuffle_order` no adjacent repeats over 500 runs.

## Rollback

Pure new package; revert removes it.
