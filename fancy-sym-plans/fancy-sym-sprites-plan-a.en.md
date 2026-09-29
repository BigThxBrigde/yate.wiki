# plan_A: L0 Sprite Pack (Rendering + Registry + 27 Character Bitmaps)

- **Status: Completed (2026-09-27, commit `cb94b48`)**
- Parent: [README](overview.md) / master plan §2.3 §4.4
- Effort: **Large** (mainly bitmap drawing) | Dependencies: none
- Deliverables: `yate/editor_sprites/` package + `tests/test_editor_sprites.py`

## Goals

1. L0 pure-logic sprite package: half-cell block per-pixel rendering (no Textual dependency),
   a character registry, shuffle carousel, and walking x-coordinate computation.
2. 27 character bitmaps landed as data modules per the master plan §4.4 spec
   (all characters ≥2 frames, frames of identical size, complete palette keys).

## Non-Goals

- Do not touch Textual / Screen (plan_D); no PNG import (a later enhancement);
  no config parsing (plan_C).

## Changed File List (only these)

| File | Action | Content |
|---|---|---|
| `yate/editor_sprites/__init__.py` | New | Lazy package docstring, no re-exports (§III.5) |
| `yate/editor_sprites/render.py` | New | Types `Frame`/`Palette`/`Glyph`; `walk_x(tick, width, sprite_w, span_px)`; `render_cells(frame, palette, tick)` → pure function returning `(glyph, color)` per column |
| `yate/editor_sprites/characters.py` | New | Registry `CHARACTERS: dict[str, Sprite]`; `character_names()`; `get_character(name)`; `shuffle_order(names, rng)` with no consecutive repeats |
| `yate/editor_sprites/chars/` | New | 27 data modules (mario.py, goomba.py, …, slime.py), each with `FRAMES + PALETTE` constants |
| `tests/test_editor_sprites.py` | New | See acceptance |
| `tests/test_architecture.py` | Modified | `UI_FREE_PACKAGES` (:84) gains `"editor_sprites"` — the new L0 package is included in the R12 UI-free guard (added in the v6.1 recheck) |

## Implementation Steps

1. **Types and rendering functions**: `render.py` — the four half-cell block forms
   (same-color `█` / different-color `▀ fg on bg` / single-half `▀` or `▄` / space), and `walk_x` overflow wraparound.
   The algorithm matches the design draft `make_roster_preview.py::halfblock_lines`.
2. **Data modules**: migrate the 27 bitmap sets from the design draft `.trae/documents/fancy_sym_preview/
   make_roster_preview.py` (ASCII rows → `tuple[str, ...]`,
   palette keys → hex colors), with import-time assertions per module that frames are of identical size and keys are complete.
   ghost×4 share the `_ghost.py` template with color swaps.
3. **Registry**: `characters.py` aggregates + shuffles (`random.shuffle` full permutation,
   reshuffle on exhaustion, no adjacent repeats).
4. **Tests**.

## Acceptance Commands (worktree root)

```powershell
.venv\Scripts\python.exe -m pytest tests/test_editor_sprites.py -q
.venv\Scripts\python.exe -m pyright yate/editor_sprites/
```

Test assertion checklist: 1 case for each of the four half-cell block forms; `walk_x` wraparound;
per-character frames of identical size; complete palette keys; **all characters ≥2 frames**;
`character_names() == 27`; `shuffle_order` with no adjacent repeats across 500 runs.

## Rollback

A purely additive package; a revert removes it entirely.
