# Plan: Opening Screensaver Sprite Registration to Extensions (`api.sprites`)

> Source: item 1 of the long-term suggestions from the feat/fancy-sym review, per the user instruction "expose it for external mounting; a detailed documentation is required".
> Along the way, the three long-term suggestions are also registered into the main plan (§9).

## 1. Goals and Non-Goals

**Goals**:
1. Add public `register_character` / `unregister_character` to the L0 registry (with validation identical to the import-time rules);
2. Add an `api.sprites` bridge (`register` / `unregister` / `names`) to the L3 `ExtensionAPI`,
   so extensions can mount custom screensaver characters inside `setup(api)`, mixing them into the parade roster and the rc whitelist;
3. Add a detailed new section to the bilingual `extensions.en/zh.md` (frame format, half-block rendering rules, constraints, a complete example,
   error behavior, whitelist timing caveats, teardown cleanup);
4. Register the three long-term suggestions into the main plan (§9), with item 1 marked as completed this round;
5. Keep the gates at pyright 0 diagnostics + pytest fully green.

**Non-goals**:
- No new built-in example extension files (the auto-load surface of `yate/extensions/` stays unchanged; a complete example is given in the documentation);
- No change to `tools.pack rosters` (it only renders the built-in roster; extension characters do not go into the SVG);
- No bilingual changes to changelog / yaterc (following the convention that "update the docs" is a separate instruction; this round only delivers the extension documentation and the main-plan backfill);
- No advanced behaviors beyond "replacing built-in characters" (duplicate-name registration is always rejected; see the alternatives table).

## 2. Key Facts (Evidence)

- `ExtensionAPI` bridge precedents: `LspExtensionBridge` / `HighlightExtensionBridge` /
  `SyntaxExtensionBridge` ([extensions.py:86-221](../yate/services/extensions.py));
  the syntax bridge relies on raising exceptions that the loader catches into an `extension <name>: <error>` message — sprites follow the same pattern.
- Extension loading point [editor.py:1533](../yate/editor.py) (after the Editor is constructed);
  the whitelist startup validation happens in `YateApp.__init__` (earlier) → **timing gap**: an rc whitelist referencing extension characters
  will inevitably receive one startup warning first (at that moment the banner only knows the 27 built-in names).
  Resolution: `toggle_screensaver` already filters live against the current registry (extension names are available and take effect),
  so the startup warning degrades into known noise, which the documentation states explicitly.
- The L0 validation logic lives in `characters.py::_validate` (frame count ≥ 2, consistent geometry, palette coverage);
  extract `_validate_one(name, sprite)` for reuse by registration.
- `ScreensaverScreen.__init__` gets the roster via `character_names()`; `_next_name` draws names from a shuffled bag —
  registration happens during extension loading (before any screensaver is produced), so the bag and the roster naturally include extension characters.

## 3. Alternatives and Reasons for Rejection

| Decision point | Chosen | Rejected |
|---|---|---|
| Duplicate-name registration | `ValueError` (rejected, to avoid silently shadowing built-in characters) | Overwriting replacement — a built-in name being silently swapped by an extension would be unobservable; unregister-then-register can express explicit replacement |
| Validation location | Inside L0 `register_character` (sharing `_validate_one` with `_validate`) | Duplicating the rules at the bridge layer — the two copies of the rules would inevitably drift |
| Bridge shape | `SpriteExtensionBridge` (aligned with the highlight/syntax precedents, `api.sprites.register`) | Top-level `api.register_character` — flattens the API surface, inconsistent with the existing grouping style |
| Whitelist false positives | Keep the startup validation + state the caveat in the docs | Moving validation to after extension loading — the banner snapshot is already taken during Editor construction and errors would be lost entirely; retracting already-reported errors — the snapshot is immutable, ineffective |
| Teardown cleanup | Provide `unregister_character`; the docs recommend calling it at teardown | Not providing it — extension hot reloads would accumulate ghost names |
| Example delivery | Complete example code inside the docs | Bundling a built-in example extension — would enlarge the default load surface, unnecessary |

## 4. Registration Sequence (Mermaid)

```mermaid
sequenceDiagram
    participant RC as yaterc (screen_saver.characters)
    participant App as YateApp.__init__ (L4)
    participant Ed as Editor (L3)
    participant API as ExtensionAPI (L3)
    participant Reg as characters.CHARACTERS (L0)
    participant SS as ScreensaverScreen (L2)

    App->>App: _report_unknown_screen_saver_characters()<br/>(only knows the 27 built-in names; extension names are false-positived here, stated in docs)
    App->>Ed: Editor(...) snapshots config.errors
    Ed->>API: load_startup_extensions()
    API->>Reg: setup(api): api.sprites.register(name, frames, palette)
    Reg-->>API: validation failure → ValueError → "extension x: ..." message
    Note over Reg: roster = 27 built-in + extension characters
    Ed->>SS: toggle_screensaver() → character_names() reads the full roster live
    SS->>SS: rc whitelist filtered against the current roster (extension names take effect)
```

## 5. Step-by-Step Implementation Plan

### Step 1 — L0 Registration API
- **Files**: `yate/editor_sprites/characters.py`
  - Extract `_validate_one(name: str, sprite: Sprite) -> None` (the body of the `_validate` loop);
  - `register_character(name: str, frames: Frame, palette: Palette) -> None`:
    name must be a non-empty str; build the `Sprite` then run `_validate_one`; duplicate name → `ValueError`;
  - `unregister_character(name: str) -> None`: missing name → `KeyError`;
  - The docstring states the frame format and constraints (consistent with the documentation).
- **File**: `tests/test_editor_sprites.py`: successful registration (retrievable via `get_character`),
  duplicate-name rejection, missing frames / uneven geometry / palette key missing each rejected, and re-registration after unregister is possible.
- **Acceptance**: `pyright` (both files) 0 diagnostics; `pytest tests/test_editor_sprites.py -q` fully green.
- **Commit**: `feat(sprites): public register/unregister character API`

### Step 2 — L3 bridge
- **File**: `yate/services/extensions.py`
  - `SpriteExtensionBridge`: `register(name, frames, palette)` / `unregister(name)` /
    `names() -> list[str]`, docstring includes a frame-format quick reference and constraints;
  - `ExtensionAPI.sprites` property.
- **File**: `tests/test_extensions.py` (existing extension API test style): after `api.sprites.register`,
  `api.sprites.names()` contains the new name; invalid frames become `extension x: ValueError...` via the loader;
  `unregister` round-trip.
- **Acceptance**: pyright (both files) 0 diagnostics; `pytest tests/test_extensions.py -q` fully green.
- **Commit**: `feat(extensions): expose screensaver sprite registration via api.sprites`

### Step 3 — Detailed documentation + main-plan backfill
- **Files**: `yate/docs/extensions.en.md` / `.zh.md` new section "Screensaver characters":
  - Frame format (equal-length string lines, single-character palette keys, `.` for transparent) and palette (`"#rrggbb"`);
  - Half-block rendering rules: 2 pixel rows/text rows, `▀`/`▄`/`█` combinations, text line count = `ceil(pixel rows/2)`,
    width = pixel column count (1 pixel = 1 column), size recommendations (fit a 24-line terminal);
  - Constraints (≥ 2 frames, consistent geometry, palette coverage) and `ValueError` → extension load failure message;
  - A complete example extension (registration + unregister at teardown);
  - Whitelist timing caveat (startup warning is harmless, takes effect at toggle time) and the `api.sprites.names()` self-check.
- **File**: `.trae/documents/fancy-sym-plan.md` new §9: register the three long-term suggestions,
  with item 1 marked as landed this round (commit hash backfilled).
- **Acceptance**: full `pyright yate/ tests/ tools/` 0 diagnostics + `pytest tests/ -q` fully green.
- **Commit**: `docs(extensions): document the screensaver sprite registration API`

## 6. Risks and Rollback

- **Globally mutable registry**: the registry changes from frozen at import time to mutable at runtime —
  `_validate()` still guards the built-in data at import time; extension registration goes through the same validation;
  yate is single-process with a single screensaver, no concurrent writes.
- **Whitelist false positives**: pre-existing behavior, only stated in the docs; does not affect functionality (toggle filters live).
- **Rollback**: the three commits are independent; `git revert` them one by one; no data migration.

## 7. Self-Check

- [x] Steps include inputs/files/outputs/acceptance commands; no vague steps
- [x] Architecture compliance: the L0 registration API is pure logic with no UI; the L3 bridge depends only on L0; no new Protocol /
      TYPE_CHECKING; R4 unaffected (extensions.py already allows importing L0 leaves)
- [x] Four qualities: robustness (reused validation + error isolation into the loader), maintainability (single set of rules + detailed docs),
      performance (registration happens only once, no hot path), extensibility (this round is itself the extension point)
- [x] The Mermaid sequence diagram covers the full registration → production chain
