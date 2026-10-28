# Hex View Enhancement - Plan A (Wave 1)

## Goal

1. **Scrollbar theme consistency**: The scrollbars of `HexView` (including the `HexScreen` overlay) must be visually consistent with components such as the explorer / diff pane — slim scrollbar renderer (`SlimScrollBarRender`) + theme palette (transparent track, thumb following `theme.active()`);

2. **Byte classification coloring**: Hex content is colored by byte category (offset / null / printable / whitespace / ascii_other / non_ascii), with colors mapped to existing theme tokens (`fg_muted` / `fg_dim` / `accent` / `green` / `accent2` / `yellow`), automatically following theme switches;

3. **New architecture rule R15**: All scrollable components (including popups) must call `apply_slim_scrollbars` + `apply_scrollbar_theme`, added to `architecture-boundaries.md` with a corresponding architecture guard test.

## Non-goals

- **No change to view format layout**: The xxd layout (`{offset:08x}:` + 2 groups of 8 bytes hex (no space within groups, 2 spaces between groups) + 2 spaces + 16-character ASCII column) remains unchanged;

- **No new theme tokens**: Reuse the existing `Theme` dataclass's `fg_muted` / `fg_dim` / `accent` / `green` / `accent2` / `yellow`;

- **No change to `hex-view.tcss`**: Background / foreground go through the Textual theme variable bridge (`$surface` / `$foreground`), automatically following the theme;

- **No change to existing test text assertions**: The exact text assertions in `test_hex_view.py` such as `_FULL_LINE_TEXT` must be preserved as-is (the coloring changes only affect `Segment` styles, not `.text`).

## Alternatives and Rejection Rationale

### Option A: Hardcode hexyl RGB colors (rejected)

- **Approach**: Directly hardcode hexyl's RGB values such as `TrueColor(0x5F,0x87,0xD7)`;

- **Rejection rationale**: Violates R13 (component owns its theme) — colors won't follow theme switches; theme consistency with components such as explorer / diff pane is broken; the user explicitly required "keep consistent with the theme."

### Option B: Map to existing theme tokens (adopted)

- **Approach**: offset → `fg_muted`, null → `fg_dim`, printable → `accent`, whitespace → `green`, ascii_other → `accent2`, non_ascii → `yellow`;

- **Adoption rationale**:

  - Complies with R13 (subscribe to `theme.subscribe`, auto-redraw on theme switch);

  - Guarantees theme consistency with components such as explorer / diff pane;

  - Hue maps almost one-to-one with hexyl (gray / blue / green / purple / olive yellow);

  - Reuses the existing `Theme` dataclass, zero new fields.

### Option C: AST dynamic scan guard (adopted)

- **Approach**: `test_architecture.py` adds an AST guard case that scans `yate/editor_view/*.py`: if a module defines a class whose base class hits `SCROLLABLE_BASES`, that module's source must simultaneously contain calls to `apply_slim_scrollbars(` and `apply_scrollbar_theme(`;

- **Adoption rationale**:

  - Dynamic scanning is easier to maintain than a frozen list — newly added scrollable components are automatically intercepted without manual registration;

  - Consistent with the existing guard pattern (referring to the exemption set pattern of `NON_ASCII_COMMENT_EXEMPT` / `PRINT_EXEMPT_SITES`; this rule's exemption set is initially empty);

  - All 8 currently compliant modules pass, only `hexview.py` needs fixing — after the fix, 37/37 green.

### Option D: Frozen list guard (rejected)

- **Approach**: Hardcode `SCROLLABLE_MODULES: frozenset[str] = frozenset({...})`, registering each one;

- **Rejection rationale**:

  - New components are easily missed in registration, causing the guard to fail;

  - Inconsistent with the existing AST scanning pattern (R12 / callback aliases / naming guards);

  - Higher maintenance cost than AST dynamic scanning.

## Step-by-step Implementation

### Step 1: Fix HexView scrollbar wiring

**Input**: Current state of `yate/editor_view/hexview.py` (L78-90 only calls `theme.attach`, not `apply_slim_scrollbars` / `apply_scrollbar_theme`).

**Files to change**:

1. `yate/editor_view/hexview.py`:

   - L14-31: Add import `from yate.editor_view.scrollbars import apply_slim_scrollbars, apply_scrollbar_theme`;

   - L78-82: Inside `on_mount`, first call `apply_slim_scrollbars(self)`, then call `self._apply_theme()` (new method), then `theme.attach(self, self._apply_theme)`;

   - L88-90: Rename `_on_theme_changed` to `_apply_theme`, internally call `apply_scrollbar_theme(self)` + `self.refresh()` (precedent at diff_pane.py:263-267).

**Output**: `HexView` scrollbars are visually consistent with explorer / diff pane.

**Acceptance commands**:

```bash

.venv\Scripts\python.exe -m pytest tests/test_hex_view.py -q

.venv\Scripts\python.exe -m pyright yate/editor_view/hexview.py

```

Pass criterion: exit code 0, all 6 existing cases green, pyright strict zero diagnostics.

### Step 2: Implement byte classification coloring

**Input**: Current state of `yate/editor_view/hexview.py` (L92-121 only produces plain-text `Segment(line)`).

**Files to change**:

1. `yate/editor_view/hexview.py`:

   - L92-106: Change `render_line` to return multiple `Segment`s — the offset segment uses `fg_muted`, the hex segment is colored by byte classification (calling new method `_hex_segments`), the ASCII segment is colored by byte classification (calling new method `_ascii_segments`), separator spaces use the default foreground;

   - Add `_classify_byte(b: int) -> str`: returns the category name (`"null"` / `"printable"` / `"whitespace"` / `"ascii_other"` / `"non_ascii"`);

   - Add `_theme_style(category: str) -> Style`: fetches the corresponding token from `theme.active()`, returns `Style(color=...)`;

   - Add `_hex_segments(chunk: bytes) -> list[Segment]`: produces hex character pairs byte by byte, each pair carrying a classification style;

   - Add `_ascii_segments(chunk: bytes) -> list[Segment]`: produces ASCII characters byte by byte (printable original char, non-printable `.`), each char carrying a classification style;

   - L108-116 / L118-121: `_format_hex` / `_format_ascii` are kept as plain-text versions (for test assertions on `.text`), internally calling the new methods.

**Output**: Hex content is colored by byte category, automatically following theme switches.

**Acceptance commands**:

```bash

.venv\Scripts\python.exe -m pytest tests/test_hex_view.py -q

.venv\Scripts\python.exe -m pyright yate/editor_view/hexview.py

```

Pass criterion: exit code 0, all 6 existing cases green (text assertions unchanged), pyright strict zero diagnostics.

### Step 3: Add test cases

**Input**: Current state of `tests/test_hex_view.py` (6 cases).

**Files to change**:

1. `tests/test_hex_view.py`: Add 3 cases —

   - `test_hex_view_scrollbar_uses_slim_renderer`:

     - arrange: `_ViewHost(_FULL_LINE_DATA)`, `app.run_test(size=(100, 30))`;

     - act: `view = app.query_one(HexView)`;

     - assert: `view.vertical_scrollbar.renderer is SlimScrollBarRender`, `view.horizontal_scrollbar.renderer is SlimScrollBarRender`;

   - `test_hex_view_scrollbar_theme_follows_active`:

     - arrange: same as above, `theme.set_theme("latte")` (reset in try/finally);

     - act: `view = app.query_one(HexView)`;

     - assert: `view.styles.scrollbar_color == TextualColor.parse(theme.active().border)`;

   - `test_hex_view_render_line_segments_are_classified`:

     - arrange: `_ViewHost(bytes([0x00, 0x20, 0x41, 0x7F, 0x80]))`, `app.run_test(size=(100, 30))`;

     - act: `strip = view.render_line(0)`, `segments = list(strip)`;

     - assert: offset segment `segments[0].style.color` == `theme.active().fg_muted`; hex segment `0x00` corresponds to `fg_dim`, `0x20` corresponds to `green` (whitespace), `0x41` corresponds to `accent` (printable), `0x7F` corresponds to `accent2` (ascii_other), `0x80` corresponds to `yellow` (non_ascii).

**Output**: Scrollbar wiring + classification coloring + theme following all have assertion coverage.

**Acceptance commands**:

```bash

.venv\Scripts\python.exe -m pytest tests/test_hex_view.py -q

.venv\Scripts\python.exe -m pyright tests/test_hex_view.py

```

Pass criterion: exit code 0, all 9 cases green (6 existing + 3 new), pyright strict zero diagnostics.

### Step 4: Add architecture rule R15 and guard test

**Input**: Current state of `.trae/rules/architecture-boundaries.md` (R1-R14, 36 cases); current state of `tests/test_architecture.py` (36 cases).

**Files to change**:

1. `.trae/rules/architecture-boundaries.md`:

   - After §一 R14, add **R15 — Scrollbar and popup theme consistency**: All scrollable components (`ScrollView` / `VerticalScroll` / `HorizontalScroll` / `ScrollableContainer` / `Tree` / `RichLog` / `ListView` subclasses, including scroll containers inside popup `Screen`s) must call `apply_slim_scrollbars` on mount and `apply_scrollbar_theme` in the theme drawing path (both from `editor_view/scrollbars.py`), staying visually consistent with the explorer scrollbar (IKINF3 slim thumb + theme palette);

   - §二 Layering responsibility table L2 row adds "owns its scrollbar theme (R15)";

   - §五 New feature self-check list adds a line "Has the new scrollable component called `apply_slim_scrollbars` + `apply_scrollbar_theme` (R15)?";

   - §六 Beginning "36 cases" changed to "37 cases", table adds row #37 `test_scrollable_widgets_apply_theme_scrollbar_pair` guard item R15.

2. `tests/test_architecture.py`:

   - Add `SCROLLABLE_BASES: frozenset[str] = frozenset({"ScrollView", "VerticalScroll", "HorizontalScroll", "ScrollableContainer", "Tree", "RichLog", "ListView"})`;

   - Add `SCROLLBAR_EXEMPT: frozenset[str] = frozenset()` (exemption set, initially empty);

   - Add `def test_scrollable_widgets_apply_theme_scrollbar_pair() -> None:` — AST scan `yate/editor_view/*.py`: if a module defines a class whose base class hits `SCROLLABLE_BASES`, that module's source must simultaneously contain calls to `apply_slim_scrollbars(` and `apply_scrollbar_theme(` (AST `Call` scan, function name hits `ast.Name(id="apply_slim_scrollbars")` / `ast.Name(id="apply_scrollbar_theme")`); exemption set `SCROLLBAR_EXEMPT` registered by module relative path.

**Output**: R15 rule written to disk, all 37 cases green.

**Acceptance commands**:

```bash

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q

.venv\Scripts\python.exe -m pytest tests/test_hex_view.py -q

.venv\Scripts\python.exe -m pyright yate/ tests/

```

Pass criterion: exit code 0, `test_architecture.py` all 37 cases green (including the new R15 guard), `test_hex_view.py` all 9 cases green, pyright strict zero diagnostics.

### Step 5: Sync overview.md

**Input**: Current state of `.trae/documents/hex-enh-plans/overview.md` (wave-1 to wave-3).

**Files to change**:

1. `.trae/documents/hex-enh-plans/overview.md`:

   - Iteration record section appended: `- 2026-10-24 plan_a executed: scrollbar wiring + byte classification coloring + R15 rule and guard, 37 cases all green.`

**Output**: overview.md reflects the wave-1 execution result.

**Acceptance commands**:

```bash

# Pure documentation change, exempt from tests per misc-rules §三

```

Pass criterion: document format complies with `doc-conventions.md` (relative path references, no drive-letter paths).

## Risk List and Rollback Paths

| Risk | Impact | Rollback Path |
|---|---|---|
| `apply_slim_scrollbars` called early in `on_mount` before Textual has created the scrollbar widget | Calling `widget.vertical_scrollbar` triggers lazy creation and won't fail (precedent at diff_pane.py:254) | If it fails, switch to `call_after_refresh(apply_slim_scrollbars, self)` |
| After classification coloring the number of `Segment`s increases, `render_line` performance drops | 16 bytes/line, each byte 2 hex chars + 1 ASCII char = 48 `Segment`s, Textual `Strip` can handle it | If performance bottleneck, merge `Segment`s by consecutive same-category bytes |
| Existing test assertions on `.text` fail | Coloring changes only affect `Segment.style`, not `.text`; `_format_hex` / `_format_ascii` keep plain-text versions for assertions | If it fails, check whether `Strip.text` correctly concatenates |
| AST guard falsely hits a non-scrollable base class | `SCROLLABLE_BASES` explicitly enumerates 7 Textual base classes, won't falsely hit | If falsely hit, adjust `SCROLLABLE_BASES` or add to `SCROLLBAR_EXEMPT` |

## Mermaid Diagrams

### Coloring Data Flow

```mermaid

flowchart TD

    A[render_line y] --> B[chunk = data offset:offset+16]

    B --> C[offset segment: fg_muted]

    B --> D[hex segments: per-byte classify]

    B --> E[ASCII segments: per-byte classify]

    D --> F{classify byte}

    F -->|0x00| G[fg_dim]

    F -->|0x21-0x7E| H[accent]

    F -->|0x09-0x0D, 0x20| I[green]

    F -->|0x01-0x08, 0x0E-0x1F, 0x7F| J[accent2]

    F -->|0x80-0xFF| K[yellow]

    E --> F

    C --> L[Strip segments]

    G --> L

    H --> L

    I --> L

    J --> L

    K --> L

    L --> M[return Strip]

```

### Guard Scan Surface

```mermaid

flowchart LR

    A[yate/editor_view/*.py] --> B{AST scan}

    B --> C{defines class inheriting SCROLLABLE_BASES?}

    C -->|yes| D{module calls apply_slim_scrollbars + apply_scrollbar_theme?}

    C -->|no| E[skip]

    D -->|yes| F[pass]

    D -->|no| G{module in SCROLLBAR_EXEMPT?}

    G -->|yes| F

    G -->|no| H[fail: R15 violation]

```

## Architecture Boundary Annotations

- **R3**: `hexview.py` does not import `yate.editor` / `yate.app` (maintain current state);

- **R13**: `HexView` component owns its theme — subscribes to `theme.subscribe` to color itself (`_apply_theme` calls `apply_scrollbar_theme` + `refresh`), L3/L4 do not paint on its behalf;

- **R15 (new)**: All scrollable components must call `apply_slim_scrollbars` + `apply_scrollbar_theme`;

- **R12**: Logging goes through `tracing.get_logger(__name__)` (maintain current state);

- **R10**: After consuming a key, `event.stop()`; unrecognized keys fall through (maintain current state).

## Constraints (Hard)

- Comments and docstrings must be in English (misc-rules §四);

- Lazy `%s` formatting for logs (python-coding-style 4.6);

- pyright strict zero diagnostics;

- Do not add `Protocol` / `TYPE_CHECKING` / `Any`;

- Document naming: this file `hex-enh-fix-plan-a.md` (wave-1, alphabetical order a);

- Relative path references, no drive-letter paths in document body.
