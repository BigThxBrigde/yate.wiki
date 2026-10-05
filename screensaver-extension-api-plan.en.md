# Plan for Opening Screensaver Sprite Registration to Extensions (`api.sprites`)


> **Implementation status**: ✅ Implemented — 2026-10-05 full audit: document self-description matches code artifacts.

> Also back-registered three long-standing recommendations into the main plan (§Nine).



## I. Goals and Non-Goals



**Goals**:

1. L0 registry adds public `register_character` / `unregister_character` (with the same validation rules as at import time);

2. L3 `ExtensionAPI` adds an `api.sprites` bridge (`register` / `unregister` / `names`),

   so extensions can mount custom screensaver characters in `setup(api)`, mixing into the parade roster and the rc whitelist;

3. Bilingual `extensions.en/zh.md` adds a detailed section (frame format, half-block rendering rules, constraints, complete example,

   error behavior, whitelist timing caveats, teardown cleanup);

4. Main plan back-registers three long-standing recommendations (§Nine), with the 1st marked as completed this round;

5. Gate remains pyright 0 diagnostics + pytest all green.



**Non-goals**:

- No new built-in example extension files (the `yate/extensions/` auto-load surface stays unchanged; the document gives a complete example);

- No change to `tools.pack rosters` (it only renders the built-in roster; extension characters do not enter the SVG);

- No changelog / bilingual yaterc changes (following the "update docs" separate-instruction convention; this round only delivers the extension doc and the main-plan回填);

- No advanced behavior beyond "replacing built-in characters" (duplicate-name registration is always rejected; see the alternatives table).



## II. Key Facts (Evidence)



- `ExtensionAPI` bridge precedents: `LspExtensionBridge` / `HighlightExtensionBridge` /

  `SyntaxExtensionBridge` (](../../yate/services/extensions.py));

  the syntax bridge throws exceptions so the loader catches them into an `extension <name>: <error>` message — sprites follow the same pattern.

- Extension load point ](../../yate/editor.py) (after Editor construction);

  the whitelist startup validation is in `YateApp.__init__` (earlier) → **timing gap**: the rc whitelist referencing an extension character

  will necessarily receive a startup warning first (the banner at this moment only knows the built-in 27 names).

  Resolution: `toggle_screensaver` already filters live against the current registry (extension names are usable and take effect),

  the startup warning is downgraded to known noise, as stated explicitly in the docs.

- L0 validation logic in `characters.py::_validate` (frame count ≥2, consistent geometry, palette coverage),

  extract `_validate_one(name, sprite)` for reuse by registration.

- `ScreensaverScreen.__init__` takes the roster via `character_names()`; `_next_name` draws from a shuffled bag

  — registration happens during the extension load phase (before any screensaver is produced), so the bag and roster naturally include extension characters.



## III. Alternatives and Rejection Rationale



| Decision point | Chosen | Rejected |
|---|---|---|
| Duplicate-name registration | `ValueError` (reject, to avoid silently supplanting built-in characters) | Overwrite-style replacement — a built-in name swapped by an extension is unobservable; unregister then register can express an explicit replacement |
| Validation location | Inside L0 `register_character` (shares `_validate_one` with `_validate`) | Replicate rules at the bridge layer — two places for rules will inevitably drift |
| Bridge shape | `SpriteExtensionBridge` (aligns with the highlight/syntax precedent, `api.sprites.register`) | Top-level `api.register_character` — flattens the API surface, inconsistent with the existing grouped style |
| Whitelist false positive | Keep startup validation + document the caveat | Move validation after extension loading — the banner snapshot is already taken during Editor construction, so errors would be lost entirely; retract already-reported errors — snapshot is immutable, invalid |
| Teardown cleanup | Provide `unregister_character`, docs recommend calling it in teardown | Do not provide — extension hot-reload would accumulate ghost names |
| Example delivery | Complete example code inside the docs | Bundle a built-in example extension — expands the default load surface, unnecessary |



## IV. Registration Timing (Mermaid)



```mermaid

sequenceDiagram

    participant RC as yaterc (screen_saver.characters)

    participant App as YateApp.__init__ (L4)

    participant Ed as Editor (L3)

    participant API as ExtensionAPI (L3)

    participant Reg as characters.CHARACTERS (L0)

    participant SS as ScreensaverScreen (L2)



    App->>App: _report_unknown_screen_saver_characters()<br/>（仅知内置 27 名；扩展名此处误报，文档声明）

    App->>Ed: Editor(...) 快照 config.errors

    Ed->>API: load_startup_extensions()

    API->>Reg: setup(api): api.sprites.register(name, frames, palette)

    Reg-->>API: 校验失败 → ValueError → "extension x: ..." 消息

    Note over Reg: 名册 = 内置 27 + 扩展角色

    Ed->>SS: toggle_screensaver() → character_names() 实时取全名册

    SS->>SS: rc 白名单按当前名册过滤（扩展名生效）

```



## V. Step-by-Step Implementation Plan



### Step 1 — L0 Registration API

- **File**: `yate/editor_sprites/characters.py`

  - Extract `_validate_one(name: str, sprite: Sprite) -> None` (the body of the `_validate` loop);

  - `register_character(name: str, frames: Frame, palette: Palette) -> None`:

    name is a non-empty str; build a `Sprite` then `_validate_one`; duplicate name raises `ValueError`;

  - `unregister_character(name: str) -> None`: missing name raises `KeyError`;

  - docstring declares the frame format and constraints (consistent with the docs).

- **File**: `tests/test_editor_sprites.py`: successful registration (retrievable via `get_character`),

  duplicate-name rejection, missing-frame / ragged-geometry / missing-palette-key each rejected, re-register after unregister works.

- **Acceptance**: `pyright` (both files) 0 diagnostics; `pytest tests/test_editor_sprites.py -q` all green.

- **Commit**: `feat(sprites): public register/unregister character API`



### Step 2 — L3 Bridge

- **File**: `yate/services/extensions.py`

  - `SpriteExtensionBridge`: `register(name, frames, palette)` / `unregister(name)` /

    `names() -> list[str]`, docstring with a frame-format quick reference and constraints;

  - `ExtensionAPI.sprites` property.

- **File**: `tests/test_extensions.py` (existing extension-API test style): after `api.sprites.register`,

  `api.sprites.names()` contains the new name, illegal frames become `extension x: ValueError...` via the loader,

  `unregister` loop.

- **Acceptance**: pyright (both files) 0 diagnostics; `pytest tests/test_extensions.py -q` all green.

- **Commit**: `feat(extensions): expose screensaver sprite registration via api.sprites`



### Step 3 — Detailed Docs + Main-Plan Backfill

- **File**: `yate/docs/extensions.en.md` / `.zh.md` new section "Screensaver characters":

  - Frame format (equal-length string rows, single-char palette keys, `.` for transparent) and palette (`"#rrggbb"`);

  - Half-block rendering rules: 2-pixel rows / text rows, `▀`/`▄`/`█` combinations, text-row count = `ceil(pixel rows / 2)`,

    width = pixel column count (1 pixel = 1 column), size suggestions (fit a 24-row terminal);

  - Constraints (≥2 frames, consistent geometry, palette coverage) and `ValueError` → extension load-failure message;

  - Complete example extension (register + teardown unregister);

  - Whitelist timing caveats (harmless startup warning, takes effect at toggle) and `api.sprites.names()` self-check.

- **File**: `.trae/documents/fancy-sym-plan.md` new §Nine: register three long-standing recommendations,

  mark the 1st as landed this round (commit hash backfilled).

- **Acceptance**: full `pyright yate/ tests/ tools/` 0 diagnostics + `pytest tests/ -q` all green.

- **Commit**: `docs(extensions): document the screensaver sprite registration API`



## VI. Risks and Rollback



- **Globally mutable registry**: the registry goes from frozen-at-import to mutable-at-runtime — `_validate()` still guards the built-in data at

  import time; extension registration goes through the same validation; yate runs a single process with a single screensaver, no concurrent writes.

- **Whitelist false positive**: existing behavior, documented only; does not affect functionality (live toggle filtering).

- **Rollback**: the three commits are independent, `git revert` each one; no data migration.



## VII. Self-Check



- [x] Steps include input / file / output / acceptance commands; no vague steps

- [x] Architecture compliance: L0 registration API is pure logic with no UI; L3 bridge depends only on L0; no new Protocol /

      TYPE_CHECKING; R4 unaffected (extensions.py is already allowed to import L0 leaves)

- [x] Four traits: robustness (validation reuse + error isolation into loader), maintainability (single source of rules + detailed docs),

      performance (registration happens only once, no hot path), extensibility (this round is the extension point itself)

- [x] Mermaid sequence diagram covers the full registration → production chain
