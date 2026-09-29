# fancy_sym Plan: Terminal Screensaver Mode (bisqwit mario.cc Style Sprite Parade)

- Branch: `feat/fancy-sym` (standalone worktree; baseline after the
  2026-09-27 master merge = `19a5c1c`; master is 3 commits ahead (R13
  rule / v0.2.6 release), no code conflicts)
- Status: **implemented** (2026-09-27, landed in sub-plan order after
  the v6.1 review; measured gate results and deviations are recorded in §8)
- **The implementation plan has been split into sub-plans**:
  [fancy-sym-plans/](fancy-sym-plans/overview.md)
  (plan_A sprite pack → plan_B tools.pack rosters → plan_C config →
  plan_D Screen+wiring → plan_E docs → plan_F gate & commit; A/C can
  run in parallel). This document keeps the feasibility/architecture/
  copyright/risk analysis; for execution details, the sub-plans below
  take precedence.
- Date: 2026-09-27

## 0. Review Record (2026-09-27, after the master merge)

Item-by-item check of the plan's target files against the post-merge
code (all evidence line numbers measured):

1. **R13 component-owned theming (new in master 9216480, affects
   plan_D)**: `ScreensaverScreen`, as an L2 component, must own its
   coloring — reference Textual theme variables via `DEFAULT_CSS`
   (`background: $background;`; yate themes are bridged into Textual
   themes at L4, so the variables take effect automatically), **not**
   inject colors from L3/L4, and do not mutate widget `.styles.*` in
   L3. Architecture guards T1/T2 are already at HEAD (20 test cases).
2. **Architecture tests 18→20**: plan_D/plan_F acceptance numbers
   updated; the new package `editor_sprites` must be registered in
   `UI_FREE_PACKAGES` at `tests/test_architecture.py:84` (belongs to
   plan_A).
3. **app.py idle wiring correction**: the originally planned
   `message_hook` does not exist (0 hits repo-wide). Measured:
   Textual 8.2.8 `App.on_event` (textual/app.py:4060) receives **all**
   InputEvents (Key + Mouse, including ones already consumed by
   widgets) before dispatch — it is the only reliable idle probe
   point. YateApp overrides `on_event`: poke, then
   `await super().on_event()`.
4. **Push path aligned with existing patterns**: L3 already has
   `Editor.push_overlay` (editor.py:1390, which resets the message
   line); the toggle action uses `editor.push_overlay(...)` plus
   `isinstance(self.app.screen, ScreensaverScreen)` to decide the pop;
   idle auto-trigger reuses
   `self.editor.execute_action("toggle_screensaver")` (the same
   registry dispatch pattern as `action_quit` at app.py:244, which
   naturally prevents re-entry).
5. **All other target points verified unchanged**: the `alt-shift-s`
   keybinding is idle (0 hits for keymaps repo-wide); config.py's
   `_KNOWN_OPTIONS` + `_extract_*` shape unchanged (plan_C valid
   as-is); tools/pack cli.py+icon.py structure unchanged (plan_B valid
   as-is); actions.py importing editor_view faces no architecture
   guard obstruction (R5 only forbids the editor.py→actions reverse
   direction).
6. **The worktree has no .venv yet**: create it via the preparation
   steps in the [sub-plan README](fancy-sym-plans/overview.md) before
   executing (the master v0.2.6 release does not change the dependency
   list).

## 1. Goals and Non-Goals

### Goals (mapped to the user's 4 requirements)

1. **Triggering**:
   - Manual: `Alt+Shift+S` toggles the screensaver (`Alt+Shift+P` is
     already taken by the command palette; `alt+shift+s` is verified
     unused repo-wide, see §2.2);
   - Automatic: after N seconds without mouse/keyboard input
     (default 120s, configurable in yaterc, 0 = disabled), enter
     automatically.
2. **Behavior**: sprites enter from off-screen on the left and walk
   horizontally across the full terminal width (spawn row random,
   covering top to bottom); each sprite is shown for a fixed duration
   (default 10s, configurable) or until it walks off-screen, then the
   next one starts.
3. **Roster**: 27 built-in classic pixel characters in a shuffled
   rotation (no consecutive repeats), covering FC/NES classics
   (mario/pacman/galaga/megaman/bomberman/samus/link/ice
   climber/dig dug etc.) + the five from *The Amazing Digital Circus*
   (pomni/jax/ragatha/caine/gangle) + the original group;
   **all characters have ≥2 frames** (see §4.4).
4. **Coverage**: covers the whole terminal (Textual `Screen` fullscreen
   stack); any subsequent keypress/mouse movement exits the
   screensaver and restores the editing session.

### Non-Goals

- No in-status-bar sprites (that earlier route has been superseded by
  the screensaver plan).
- No multi-sprite-on-screen, sound effects, encrypted clock, or other
  classic screensaver extras (deferred as future enhancements).
- v1 does not do user PNG directory import (future enhancement; the
  render pipeline is already compatible).
- No replication of 60Hz dither flicker (TTY has no per-pixel redraw
  budget).

## 2. Feasibility Analysis (Evidence-Based Conclusions)

### 2.1 Textual capabilities (evidence: textual 8.x source in this repo's venv)

| Requirement | Mechanism | Evidence |
|---|---|---|
| Full-terminal coverage + restore | `App.push_screen` / `pop_screen` (Screen stack; after push the main screen freezes, pop repaints automatically) | `textual/app.py:2895,3096` |
| Idle detection (global input hook) | `App(message_hook=...)`: **every** message reaching the App (Key/Mouse…) passes through this callback first | `textual/app.py:2140,2187-2188` |
| Fullscreen animation | `set_interval(1/fps)` inside the Screen rebuilds the whole-screen Rich `Text` (100x30 ≈ 3k chars, microseconds) | — |
| Exit consumes the key | Screen overrides `on_key` → `pop` + `event.stop()` (no leakage into the editor, in the spirit of R10) | — |

### 2.2 Current state on the yate side (evidence: `file:line`)

- `Editor` holds `self.app` (`yate/editor.py:98`) → L3 actions can
  directly `push_screen`/`pop_screen`.
- `alt+shift+p` is the command palette default key
  (`yate/keymaps/vsc.py:101`, `editor.py:674`); no
  `alt+shift+s` / `ctrl+alt+*` binding exists repo-wide →
  **`Alt+Shift+S` is available**.
- Action registration goes through `actions.py`'s
  `reg(name, fn, desc)` (`actions.py:142`); key bindings live in
  `keymaps/vsc.py` + `vim.py` (key → action name).
- Config whitelist `_KNOWN_OPTIONS` (`yate/config.py:53`); new options
  follow the existing `_extract_*` pattern.
- Architecture guards, 18 test cases (`tests/test_architecture.py`),
  keep intercepting regressions.

### 2.3 Rendering spec (half-block per-pixel coloring, same mechanism as the original bisqwit version)

- **Half-blocks (▀/▄/█) per pixel**: each half-row = 1 pixel, each
  pixel has its own color (top half = foreground / bottom half =
  background); row r covers pixel rows 2r/2r+1. In fullscreen, vertical
  space is ample and color fidelity far exceeds braille (one color per
  cell) — braille is only needed for the single-line inline approach
  and has been dropped.
- Sprite spec: **12~25 px wide x 8~17 px tall** (= 6~9 text rows; about
  1/3 of a 30-row terminal), detail scale aligned with the bisqwit
  originals 16x16/34x32.
- Bitmaps are designed at native resolution (no lossy scaling);
  transparent pixels show the screensaver background; the data modules
  assert frames share the same size and that palette keys are complete.
- Visual baseline (verified): `fancy_sym_preview/roster.svg` — the
  full 27-character roster rendered per-pixel plus an actual-size
  full-terminal snapshot (after landing, regenerated from the product
  bitmaps in one command via `python -m tools.pack rosters`).

### 2.4 Copyright and attribution (evidence: full upstream LICENSE, GPL-3.0)

Conclusion same as v3; key points retained:

1. **Regarding that_editor**: zero copying of its code/bitmaps
   (GPL-3.0 strong copyleft is viral); only ideas and format are
   borrowed → no infringement; `editor_sprites` docstrings, README,
   and CHANGELOG carry the `Inspired by Joel Yliluoma's "that_editor"`
   attribution.
2. **Regarding character IP**: the roster includes imagery from
   Nintendo (mario/goomba/mushroom/star/link/ice climber/samus),
   Bandai Namco (pac-man/ghost/dig dug/galaga), Capcom (megaman),
   Konami (bomberman), and Glitch Productions (*The Amazing Digital
   Circus* pomni/jax/ragatha/caine/gangle) → low but non-zero risk.
   Mitigations: opt-in screensaver off by default, original
   approximations drawn by hand, non-commercial, no official art
   assets used; `screen_saver["characters"]` supports enabling only
   the fully original characters (duck/snake/frog/slime are original
   or generic designs).
3. No claim of affiliation with or endorsement by any rights holder.

## 3. Alternatives and Rejection Reasons

| Alternative | Description | Rejection reason |
|---|---|---|
| A. **Fullscreen Screen screensaver** (**adopted, user decision**) | Screen stack covers the whole terminal, sprite parade | Fully satisfies the 4 requirements; maximum sprite detail; exit restores the session with zero residue |
| B. Textual layers overlay (no screen push) | Layer stacked above the main screen | The main screen still receives layout/focus events, so "frozen session" semantics are not clean; it occludes the edit area but keys still reach the editor |
| C. Status-bar inline/stripe (v2/v3 route) | Tiny single-row sprites | The user already decided on the screensaver; a single row's 2~4px physical ceiling cannot fit "a complete character" |
| D. True images (sixel/kitty protocols) | Terminal graphics | conhost unsupported, Textual core unsupported |
| E. IdleTracker with a background thread timer | Thread + callback | Textual UI objects are not thread-safe; replaced by an App-side 1s polling pure-data Tracker, zero threads |

## 4. Architecture Design

### 4.1 Modules and Layering

```mermaid
flowchart TD
    subgraph L4["L4 shell app.py"]
        HOOK["message_hook → idle.poke()"]
        POLL["set_interval(1s) → idle check"]
    end
    subgraph L3["L3 dispatch"]
        ACT["actions.py reg(toggle_screensaver)<br/>keymaps vsc/vim: alt-shift-s"]
    end
    subgraph L2["L2 component"]
        SS["editor_view/screensaver.py<br/>ScreensaverScreen(Screen)<br/>walking state machine + 10fps render"]
    end
    subgraph L0["L0 leaves"]
        CFG["config.py<br/>screensaver_* three options"]
        SPR["editor_sprites/<br/>render.py braille render pure functions<br/>characters.py registry+shuffle<br/>chars/*.py 17 character bitmaps"]
        IDLE["services/idle_tracker.py<br/>IdleTracker pure data (no timer/no UI)"]
    end
    HOOK --> IDLE
    POLL -->|"due→push"| ACT
    ACT -->|"push/pop"| SS
    SS -->|"get_character/render_frame/shuffle"| SPR
    SS --> IDLE
    CFG --> ACT
```

Dependencies all point downward; no new Protocol/`TYPE_CHECKING`/`Any`;
concrete objects passed via constructors.

### 4.2 State Machine and Timing

```mermaid
sequenceDiagram
    participant U as User input
    participant A as YateApp (L4)
    participant I as IdleTracker (L0)
    participant S as ScreensaverScreen (L2)
    participant R as editor_sprites (L0)

    U->>A: any Key/Mouse message
    A->>I: message_hook → poke()
    Note over I: 1s poll: now-last > idle seconds?
    I-->>A: due → push ScreensaverScreen
    loop every 1/fps (10fps)
        S->>R: walk_x / frames / per-cell (glyph,color)
        S->>S: rebuild whole-screen Text → update
    end
    alt sprite off-screen or switch seconds elapsed
        S->>R: shuffle_next() (no consecutive repeats)
        S->>S: switch character / switch random row
    end
    U->>A: any input
    A->>S: on_key/on_mouse → pop_screen + stop
```

- Walking: `x = advance px_per_tick each tick after spawn`; spawn row
  random (clamped within sprite height); off-screen (x > width) means
  switch to the next sprite (minimum display of `switch` seconds:
  if not yet elapsed, the sprite pauses at the right edge until the
  time is up, then exits).
- Shuffle: queue-based, no consecutive repeats (simple implementation:
  `random.shuffle` over the full permutation, reshuffle when
  exhausted, avoiding consecutive same names).
- Exit: `on_key` / `on_mouse_move` (first movement within threshold
  exits) → `app.pop_screen()` + `event.stop()`.
- Toggle: while active, `Alt+Shift+S` = exit; while inactive = enter
  (the same action decides based on the current screen type).

### 4.3 Configuration (L0 `config.py`, yaterc dict style)

yaterc is a Python file; `screen_saver` is a plain dict literal
(colon-separated key-value pairs):

```python
screen_saver = {
    "enable": True,       # master switch (default True; False = fully off, including the shortcut)
    "interval": 120,      # seconds of no input before auto-trigger; 0 = manual Alt+Shift+S only
    "switch": 10,         # minimum display seconds per sprite
    "characters": [],     # enabled subset (character-name whitelist); empty = all 27
}
```

- Parsing: `config.py` adds `_extract_screen_saver` — the value must
  be a dict (otherwise "screen_saver must be a dict"); the key set is
  frozen to `{enable, interval, switch, characters}`, unknown keys are
  reported one by one; missing keys take defaults; type validation is
  bool/int/int/list[str] (int range 0–3600).
- Character-name membership validation happens at the L3 assembly
  point (`app.py` compares against `character_names()` and reports
  unknown names on the message line) — config keeps zero character
  knowledge (leaf-package decoupling).
- `YateConfig` gains the field `screen_saver: ScreenSaverConfig`
  (frozen dataclass, defaults enable=True, interval=120, switch=10,
  characters=()).
- The docstring option table is updated in sync.

### 4.4 Character Roster (27 in v1, all original bitmaps, per-pixel coloring, all characters ≥2 frames)

| Group | Character | Size(px) | Frames | Notes |
|---|---|---|---|---|
| mario group | mario | 14x17 | 3 | Walk A/legs together/C |
| | goomba | 16x11 | 2 | Feet swap |
| | mushroom | 14x11 | 2 | Cap pattern red/white swap |
| | star | 14x12 | 2 | Blink |
| | coin | 10x8 | 4 | Coin spin (wide/narrow/line/narrow) |
| | fire flower | 12x10 | 2 | Corolla red↔orange |
| pac-man group | pacman | 14x11 | 2 | Mouth open/closed |
| | ghost ×4 (blinky/pinky/inky/clyde) | 16x10 | 2 | **Same template, recolored** (red/pink/cyan/orange), pupils switch left/right |
| shooter group | galaga ship | 15x10 | 2 | Engine spark / wingtip recolor |
| FC heroes group | megaman | 14x14 | 2 | Running leg swing |
| | bomberman | 14x14 | 2 | Arm-swing walk |
| | samus | 14x12 | 2 | Stride |
| | link | 12x12 | 2 | Stride |
| | ice climber | 12x12 | 2 | Leg kick |
| | dig dug | 12x12 | 2 | Stride |
| TADC group | pomni | 15x16 | 2 | Red/blue jester hat + bells, red/blue heterochromia, blink |
| | jax | 16x22 | 2 | Purple rabbit, long ears with pink inside, yellow eyes with vertical pupils, big front teeth, blink |
| | ragatha | 14x17 | 2 | Orange yarn hair, button eyes, blush, blue dress with white dots, blink |
| | caine | 16x16 | 2 | Teeth head + floating eyeballs + pink gums + top hat, red tailcoat with white gloves, pupil drift |
| | gangle | 14x13 | 2 | White mask (comedy smile ↔ tragedy cry switch) + red ribbon body |
| original group | duck / snake / frog / slime | 12~25 wide | 2 each | Waddle / slither / crouch-hop / bounce |

v6a adjustments (user decision): remove the 5 overly simplistic old
sprites (invader squid/crab/octopus, ufo, battle city tank); add the
*The Amazing Digital Circus* five to replace them, total stays 27.
Shuffle queue has no consecutive repeats; `screen_saver["characters"]`
empty = all 27, non-empty = whitelist subset (the 4 original-group
characters can be enabled alone, for IP-concern scenarios).

### 4.5 ScreensaverScreen (L2 `editor_view/screensaver.py`)

- `class ScreensaverScreen(Screen)`, fullscreen default layout;
  constructor injects `characters: tuple[str, ...]` (already filtered
  by rc) and `switch_seconds: int`.
- `on_mount`: `set_interval(1/10)` animation; `Static` renders the
  whole screen: background `theme.bg`, sprites composited per
  (row, x) as half-blocks/braille; a dimmed hint in the bottom-left
  corner "any key exits · alt+shift+s toggles" (fades after 5s).
- The render core reuses L0 pure functions (same algorithm as the
  preview script); style strings are assembled in L2.
- Exit is `pop_screen`; `on_unmount` removes the timer (Textual cleans
  it up automatically with the Screen lifecycle).

## 5. Step-by-Step Implementation Plan (summary; detailed steps in [fancy-sym-plans/](fancy-sym-plans/overview.md))

> Interpreter uniformly `.venv\Scripts\python.exe`, run from the
> worktree root. The following is the original step overview;
> **for step-by-step inputs/files/acceptance, the corresponding
> sub-plan takes precedence**:
> Step 1 → [plan_A](fancy-sym-plans/fancy-sym-sprites-plan-a.md);
> tools.pack rosters → [plan_B](fancy-sym-plans/fancy-sym-rosters-tool-plan-b.md);
> Step 2 → [plan_C](fancy-sym-plans/fancy-sym-config-plan-c.md);
> Step 3 → [plan_D](fancy-sym-plans/fancy-sym-screen-plan-d.md);
> Step 4 → [plan_E](fancy-sym-plans/fancy-sym-docs-plan-e.md);
> Step 5 → [plan_F](fancy-sym-plans/fancy-sym-final-plan-f.md).

### Step 0: worktree environment

- **Action**: `py -3.12 -m venv .venv`; `pip install -e ".[dev,ts]"`.
- **Acceptance**: `pytest tests/ -q` baseline all green;
  `pyright yate/ tests/ tools/` zero diagnostics.
- **Effort**: small.

### Step 1: L0 sprite pack expansion + render/registry + roster generator

- **Files changed**: `yate/editor_sprites/` (`render.py` types +
  `walk_x` + half-block render pure functions + assertions;
  `characters.py` registry + `character_names` + `shuffle_order`;
  `chars/` 27 data modules); `tools/pack/rosters.py` (new) +
  `tools/pack/cli.py` (register the `rosters` subcommand);
  `tests/test_editor_sprites.py`.
- **tools command**: `python -m tools.pack rosters [--output FILE]` —
  regenerates the roster preview SVG from the product bitmaps + the
  renderer (an enlarged pixel-grid full-roster image, single source of
  truth, one command to re-review after bitmap changes).
- **Tests**: half-block rendering in four forms (█/▀/▄/empty),
  `walk_x` wrap-around, frames-same-size assertion, palette-keys-
  complete assertion, all-characters ≥2 frames assertion,
  `shuffle_order` no consecutive repeats, `character_names() == 27`.
- **Acceptance**: the new test file all green + pyright zero
  diagnostics; `python -m tools.pack rosters` exits 0 and regenerates
  roster.svg.
- **Effort**: large (mostly bitmap drawing, 27 characters × 2~4 frames).

### Step 2: L0 `screen_saver` dict config

- **Files changed**: `yate/config.py` (`ScreenSaverConfig` frozen
  dataclass + `YateConfig.screen_saver` field + `_KNOWN_OPTIONS` gains
  `screen_saver` + `_extract_screen_saver` validation + docstring);
  `tests/test_config.py` (five cases: defaults / valid dict / unknown
  key rejected / invalid type rejected / non-dict rejected).
- **Acceptance**: `pytest tests/test_config.py -q` all green.
- **Effort**: small. **Can run in parallel with Step 1**.

### Step 3: L2 Screen + L3 action/keybinding + L4 wiring

- **Files changed**:
  - `yate/editor_view/screensaver.py` (new, §4.5);
  - `yate/actions.py`: `reg("toggle_screensaver", ...)` (reads the
    current screen type to decide push/pop);
  - `yate/keymaps/vsc.py` / `vim.py`: `alt-shift-s` →
    `toggle_screensaver`;
  - `yate/app.py`: when `screen_saver["enable"]` is true, install
    `message_hook=self._poke_idle` + a 1s `set_interval` checking
    whether `interval` elapsed → push; pass the filtered roster and
    `switch` seconds when constructing the Screen;
  - `tests/test_screensaver.py` (pilot: after push there is a
    fullscreen widget; any key pops and calls `event.stop()`; a second
    toggle returns to the editor screen; narrow terminals raise no
    exception).
- **Acceptance**: `pytest tests/test_screensaver.py -q` all green;
  textual-pilot-smoke (enter → animation advances → after exit the
  editor text is intact); `pytest tests/test_architecture.py -q`
  18 passed.
- **Effort**: medium.

### Step 4: docs

- `yate/docs/yaterc.en.md`/`.zh.md` `screen_saver` dict example;
  `README.md`/`README.zh.md` highlight + example + Inspired by
  attribution; `CHANGELOG.zh.md` Unreleased entry (with attribution).
- **Effort**: small.

### Step 5: final gate + backfill + commit

- `pyright yate/ tests/ tools/` zero diagnostics; `pytest tests/ -q`
  all green (including the 18 architecture cases); backfill this
  document with actual results; commits:
  - `feat(sprites): add pixel sprite pack and shuffle registry`
  - `feat(config): add screen_saver dict option (enable/interval/switch/characters)`
  - `feat(tools): add pack rosters subcommand rendering roster preview`
  - `feat(screensaver): add full-terminal screensaver screen with idle trigger`
  - `feat(actions): add toggle_screensaver action (alt+shift+s)`
  - `docs: document screensaver options`

### Dependency graph

```mermaid
flowchart LR
    S0["Step 0 environment"] --> S1["Step 1 sprite pack (large)"]
    S0 --> S2["Step 2 config (small)"]
    S1 --> S3["Step 3 Screen+wiring"]
    S2 --> S3
    S3 --> S4["Step 4 docs"]
    S4 --> S5["Step 5 gate+commit"]
```

## 6. Risk List and Rollback

| Risk | Likelihood | Mitigation |
|---|---|---|
| 27 bitmaps to draw is a large, concentrated workload | certain | Recolor/template reuse (ghost×4, slime phase frames); advance group by group; first get 10 sprites to usable quality, then fill in (the registry naturally supports incremental) |
| `message_hook` high-frequency call overhead | low | poke() only updates one monotonic timestamp, nanosecond-scale |
| Terminal panel PTY keeps outputting during the screensaver | low | Output goes into the existing buffer, visible after pop repaint; the screensaver does not touch the PTY |
| Half-block glyph compatibility | low | ▀/▄/█ are old CP437 glyphs, far wider coverage than the braille block; no Sextants used |
| Keys leaking into the editor on exit | medium | Screen `on_key` pops first, then `event.stop()`; the pilot case asserts editor text unchanged |
| Character trademarks/IP | low | §2.4 mitigations + optional all-original subset |
| Screen generics/style strings under pyright strict | low | Render pure functions output structured tuples, no Any; Screen generic uses the default `Screen[None]` |

**Rollback path**: the feature consists entirely of new modules plus
three assembly points (actions/keymaps/app); rollback = revert the
branch commits.

## 7. Pre-Delivery Self-Check (passed)

- [x] The user's 4 requirements are mapped one by one to Goals §1;
- [x] Steps are complete (inputs/files/outputs/acceptance
  commands/effort); Step 1/2 can run in parallel;
- [x] Architecture compliant: L0 pure logic (idle_tracker has no UI,
  sprites have no Textual), L2 owns its Screen, L3 action registry,
  L4 hook wiring; no new Protocol/`TYPE_CHECKING`/`Any`; neither
  R10 (screensaver consumes keys) nor R12 (no direct devtools access)
  is triggered;
- [x] Diagrams: layered flowchart, timing sequence, step dependency
  flowchart;
- [x] Copyright compliant (§2.4): zero copying of upstream
  expression, attribution in docstring/README/CHANGELOG, roster
  grouped by rights holder with an all-original subset available;
- [x] Four qualities: robustness (narrow-terminal clamp, invalid rc
  values rejected, no key leakage on exit), maintainability
  (data/render/state machine/wiring layered), performance (10fps,
  nanosecond-scale poke, zero overhead when off by default),
  extensibility (a character = a data module + one registry line;
  PNG directory left for a future enhancement).

## 8. Implementation Backfill (2026-09-27)

### Commit sequence (feat/fancy-sym, none pushed)

| Commit | Content |
|---|---|
| `1ba5c53` | docs(plans): fancy-sym screensaver plan + sub-plan set |
| `cb94b48` | feat(sprites): L0 sprite pack editor_sprites (27 characters, render + shuffle registry) |
| `c019f22` | feat(tools): `python -m tools.pack rosters` preview generator |
| `5937ce4` | feat(config): yaterc `screen_saver` dict option |
| `6766bed` | feat(screensaver): ScreensaverScreen + toggle_screensaver action/keybinding + idle wiring |
| `43a5c88` | docs(screensaver): yaterc guide / README bilingual attribution / bilingual changelog |
| (this backfill) | docs(plans): main plan backfill + sub-plan completion marks |

### Final gate state (measured)

- pyright (strict): `yate/ tests/ tools/` → **0 errors, 0 warnings,
  0 informations**;
- pytest: **1326 passed, 7 skipped** (baseline 1318 passed / 7 skipped
  + 8 new cases on this branch: `test_idle_tracker.py` 3 +
  `test_screensaver.py` 5; `test_action_table.py` iterates a
  runtime registry and adds no parameterized cases);
- Architecture guards: `tests/test_architecture.py` → **20 passed**
  (baseline also 20; plan_A already registered `editor_sprites` in
  `UI_FREE_PACKAGES`);
- `python -m tools.pack rosters` → exit 0 (generates a 633 KB
  `roster.svg`; by convention an untracked repo-root artifact, not
  included in commits);
- Temporary preview directory `.trae/documents/fancy_sym_preview` →
  does not exist.

### Deviations from the plan (all with measured evidence)

1. **alt+shift+s dispatch path** (deviates from plan_D's keymap-table
   approach): for dual-modifier alt combos `textual_key_to_raw`
   returns None (keyproto/legacy.py:118-124 only maps single-modifier
   alt combos), so both raw-byte dispatch and keymap-table binding are
   dead ends. Following the `alt+shift+p` precedent, a global
   special-case by key name in `Editor.handle_key` routes to
   `toggle_screensaver`; the vim/vsc keymap entries are for help
   display only.
2. **Toggle logic location** (deviates from plan_D's actions.py
   approach): the existing `tests/test_action_table.py` contract
   requires the action table to be all thin forwarding (the stub's
   `__getattr__` only supports single-layer hook recording); writing
   the logic in actions.py would crash the stub
   (`'function' object has no attribute 'screen'`). Moved into
   `Editor.toggle_screensaver()` (aligned with the "Editor owns
   cross-collaborator operations" convention), with actions.py kept as
   a one-line forward registered in `FORWARDED_HOOKS`.
3. **plan_C**: `screen_saver` was not added to `_KNOWN_OPTIONS` as
   originally written; instead it follows the same dedicated
   extraction path as `language_servers` (`_extract_screen_saver`
   called directly at the end of `_extract_options`, config.py:572).
   Functionally equivalent: all validation and error reporting live in
   the dedicated extractor; `_KNOWN_OPTIONS` only serves scalar option
   collection.
4. **plan_D internal refinements** (found during implementation, fixed
   within the design):
   - `_check_idle` gained an "already active → skip" guard: otherwise
     the idle poll's due condition is always true, causing
     push/pop ringing every second, and a manually opened screensaver
     would be killed by the idle timer; the check uses `self.screen`
     rather than `self.app.screen` (under pyright strict, `Screen.app`
     returns `App[Unknown]`, triggering reportUnknownMemberType);
   - `ScreensaverScreen` exits via `self.dismiss()` self-pop (textual
     screen.py:2048, fully typed, no App handle needed);
   - `IdleTracker` supports injecting a clock (tests avoid real
     sleeps).

### Roster final state

27 characters as in §4.4 (FC classics + the *The Amazing Digital
Circus* five + originals, all ≥2 frames); jax's design was made one
size taller per feedback; old sprites with too few frames (cherry/
heart etc.) were replaced per the v6.1 review. Final preview:
`python -m tools.pack rosters` → `roster.svg`.

### Second iteration (2026-09-28, feedback fixes, commit `5353c9b`)

Three user acceptance feedback items, all landed, rewriting §4.2/§4.5's
single-sprite model into a parade:

1. **Scrollbar flash**: Textual `Screen` defaults to
   `overflow-y: auto`; the first unstable layout frame is transiently
   too tall, showing a scrollbar; the screensaver Screen and canvas
   changed to `overflow: hidden` + `width/height: 1fr`, eradicating it.
2. **Single sprite monotony → parade**: a list of `Walker` dataclasses
   — when the newest walker reaches a 25%–50% (random) point of its
   journey it spawns one successor; the successor's name must differ
   from all running walkers (shuffle bag excludes running names), and
   its row band must not intersect any running walker's; no spawn when
   rows are full; if the field empties, a walker is spawned
   immediately. `switch` semantics changed to "minimum interval in
   seconds between spawns" (default 0); increasing it slows the pace.
3. **Fixed step width → follow the terminal**: the original `switch`
   second timer fired before the walk completed (≈ a fixed 100-column
   cutoff); changed so walkers exit at the right edge based only on
   "current terminal width + sprite width"; step width now follows
   window resizes automatically.

Accompanying: `shuffle_order` fixed an existing infinite loop
(single-name whitelist + avoid colliding with itself); tests +5
(names/row bands mutually distinct, 25–50% bound, switch lower bound,
single name ≤1 walker, no spawn on full rows); `test_screensaver.py`
switched to the public surface (`Walker` / `walkers` /
`advance_tick`) to satisfy pyright reportPrivateUsage. Gates: pyright
0 diagnostics, 1331 passed / 7 skipped, architecture guards 20 passed.

### Third iteration (2026-09-28, configurable spawn window, commit `30e4d4a`)

1. **Default window retuned**: the successor spawn point changed from
   25%–50% to **1/8–1/3** (random) of the journey;
   `ScreensaverScreen._spawn` and tests updated in sync.
2. **New keys `dist_lower_bound` / `dist_upper_bound`**: explicitly
   fix the spawn window; accepts floats within `(0, 1)` or
   `"p/q"` fraction strings (mixable). Setting both fully replaces
   `switch`; setting only one, `lower >= upper`, or out-of-range
   values reject the pair into `config.errors` (the
   `ScreenSaverConfig.dist_bounds` property aggregates the decision;
   unset or rejected both yield `None`, and the screensaver falls
   back to the built-in window + switch lower bound). The parser
   `_parse_journey_fraction` rejects bool (an int subclass), division
   by zero, and non-numeric strings.
3. Docs: bilingual yaterc (example + key table + parade paragraph,
   also fixing a leftover 25%–50% stale wording).

Gates: pyright repo-wide 0 diagnostics; 1343 passed / 7 skipped
(6 new cases: fraction/float/mixed parsing, one-key-missing, reversed
order, 5 kinds of invalid values, and behavior verification of bounds
overriding switch=10).

### Fourth iteration (2026-09-28, same-band distance rule, commit `af6dbf4`; master merge `fbb8bf5`)

User directive: two sprites on the same row band may spawn when their
spacing exceeds `dist_upper_bound`, but **overlap is absolutely
forbidden** (including the tiniest cases). Landed as four points:

1. **Row-band reuse rule** (new method `_row_is_available`): a row
   band is either free of walkers (the original idle rule), or every
   walker intersecting it has already walked far — the gap between the
   walker's tail (`elapsed − sprite_w`) and the spawn column (right
   edge 0) must be **strictly greater than**
   `dist_upper_bound × journey`; without `dist_bounds` configured, the
   built-in upper bound 1/3 is used.
2. **Trigger timing unchanged** (one-shot handover): it is provable
   mathematically that the triggering walker's own row band is never
   available (`gap = spawn_at − w_trigger ≤ upper×(W+w_trigger) −
   w_trigger < upper×(W+w_new) = floor`); same-band reuse only happens
   on the row bands of earlier-born walkers that have walked far — no
   per-tick retry is introduced, and the shuffle-bag semantics are
   unaffected.
3. **Overlap structurally excluded**: `gap > floor > 0` guarantees no
   contact at the spawn instant; all sprites share the same speed (one
   column per tick), so the spawn spacing lasts for life → no overlap
   at birth means never overlapping, no runtime collision detection
   needed.
4. **`_paint` same-band compositing**: the original "one sprite per
   row" (`setdefault`) swallowed a second sprite on the same text row;
   rewritten as x-sorted composition with cursor-filled gaps,
   preserving edge clipping on both sides.

Tests: the parade cases were rewritten as the invariant "same-band
spacing > `dist_upper_bound`×journey" (asserted over 600 full ticks);
added a deterministic same-band spawn case with an 80×3 single-row
band + `switch=8`; fixed two pyright type issues (attribute narrowing
via inheritance causing `Never`, changed to capture a snapshot before
asserting).

Gates: pyright repo-wide 0 diagnostics; **1344 passed / 7 skipped**
(baseline 1343 + 1 new). master (e048938, only touching
`tests/test_app_textual.py`) merged cleanly; full gates re-run passed
after the merge.

Doc backfill: the bilingual yaterc parade paragraph reworded to the
same-band distance rule; one entry added to each of the four
changelog files (`af6dbf4`).

### PR #33 AI review handling (2026-09-28, after commit `1bd6975`)

Gitee PR #33 "PR observer" review conclusion: no blocking items, 1
improvement suggestion (do it before merging), 2 minor remarks.
Registered and handled item by item:

| Reviewer finding | Level | Disposition | Basis |
|---|---|---|---|
| `shuffle_order` rejection sampling has no iteration cap — the pigeonhole guard only guarantees a solution **exists**; a barely satisfiable multiset (e.g. `[a,a,a,b,b,c,c]` + `avoid="b"`) may have an extremely low hit rate, and repeated retries could stall in theory | 🟡 medium | **Fixed**: `while True` → `for _ in range(1000)`, gracefully degrading to the original order on cap; docstring updated; 2 new tests (stub rng forced to fail 1000 times to verify the cap path; barely satisfiable multiset + avoid terminates deterministically) | bot suggested doing it before merge; complements the local P1 pigeonhole guard — the guard covers "no solution", the cap covers "solvable but hard to hit" |
| `_paint` rebuilds the whole canvas every tick, O(walkers × terminal height) | 🟢 minor | **Registered, no change**: ~10Hz with 2–4 walkers is fully acceptable; the bot explicitly said "no change needed"; consider incremental drawing with many concurrent sprites | The same judgment was already on file as long-term suggestion 2 |
| `alt+shift+s` exists both as a keymap binding (vsc/vim) and as an editor global interception | 🟢 minor | **Registered, no change**: the global interception runs first and cannot double-trigger (ordering correct after the P6 fix); if a future extension binds the same key, declare the priority in the extension docs | Behavior consistent with the P6 fix |

Gates: pyright repo-wide 0 diagnostics; pytest 1347 passed /
7 skipped (+2 cap tests).

### Local branch review P1-P7 handling (2026-09-28, commits `00763fb`..`6380ae6`)

The local full-branch review (robustness 92/100) found 1 severe
potential issue + 6 suggestions/registrations, handled item by item:

| # | Finding | Disposition | Commit |
|---|---|---|---|
| P1 | `shuffle_order` multiset pigeonhole infinite loop: when the most frequent name > others+1, `while True` has no legal permutation and freezes forever on the 10Hz tick | **Fixed**: pigeonhole guard (most frequent > `(n+1)//2` → unsolvable, return as-is) + screensaver dedupes the rc whitelist via `dict.fromkeys` + unsolvable-multiset test; later `673da84` added the 1000-iteration cap per PR #33 | `00763fb` |
| P2 | `IdleTracker.due(now, threshold)` has dual clock sources; the poke/due window can silently skew | **Fixed**: `due(threshold)` single clock (the poke-injected clock is authoritative); `app.py` dropped `import time` accordingly | `eccf33f` |
| P3 | `on_mouse_move` only calls `stop()`, not `prevent_default()`, asymmetric with `on_key` | **Fixed**: added `prevent_default()` | `eccf33f` |
| P4 | In `_row_is_available`, the variable `behind` actually means "the distance the walker's tail leads the spawn column" — the name is counterintuitive | **Fixed**: renamed `tail_gap` | `eccf33f` |
| P5 | `_spawn` pops a name before checking the row band; on early return the name was already burned from the shuffle bag | **Fixed**: on rejected spawn the name returns to the bag's front | `eccf33f` |
| P6 | The `alt+shift+s` interception runs before the command-line early-return; typing a `:` command accidentally triggers the screensaver | **Fixed**: the interception block moved after the command-line early-return (the existing `alt+shift+p` same-pattern behavior untouched, out of scope) | `1862386` |
| P7 | L4 `YateApp.__init__` directly `config.errors.append`s unknown whitelist names (a compromise: the roster lives inside the sprite package while config deliberately knows nothing of sprites) | **Fixed** (structure): extracted `_report_unknown_screen_saver_characters()`, compromise rationale in the docstring; behavior unchanged | `1862386` |

Three long-term suggestions registered in sync:

1. **Open sprite registration to extensions** → the plan is written
   (`.trae/documents/screensaver-extension-api-plan.md`, commit
   `1bd6975`), pending implementation;
2. **`_paint` incremental repaint** → registered, no change (~10Hz,
   2-4 walker scale acceptable, same judgment as the PR #33 bot);
3. **Externalize roster data (TOML/JSON)** → registered, keep the
   status quo (one file per character + import-time validation wins
   on maintainability).

Fix-plan document: `.trae/documents/screensaver_review_fixes_plan.md`
(`6380ae6`). Gates: pyright repo-wide 0 diagnostics; pytest 1345
passed / 7 skipped (after P1-P7, +1 unsolvable-multiset test), 1347
passed / 7 skipped (after the cap).
