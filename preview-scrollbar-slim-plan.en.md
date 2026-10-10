# preview-scrollbar-slim Plan

Source issue: gitee IKJUU2 "Make the scrollbar appearance of the file preview pane consistent with the explorer".

Branch: `enh/preview-scrollbar-slim` (worktree `../yate-preview-scrollbar-slim`).

## 一、Goals and Non-Goals

**Goals**

1. The scrollbar visuals of the Ctrl+P file preview pane (`PreviewLog`) are made fully consistent with the explorer:

   transparent track + theme-colored slim thumb (the horizontal direction is no longer a solid full-row thick bar).

2. Per R13, make `PreviewLog` a self-contained, theme-aware component: on mount it injects the slim renderer and the theme palette by itself, and subscribes to the theme broadcast.

**Non-Goals**

- Do not change the scrollbar of the `manual.py` documentation viewer (it also lacks theme coloring, but is out of scope for this issue; listed as a future candidate).

- Do not change the `SlimScrollBarRender` rendering algorithm itself (the thick/thin glyphs `▂`/`▐` are kept).

- Do not change the preview pane geometry (width percentage, border, and padding are all left untouched).

## 二、Investigation Findings

1. The slim renderer only changes the thumb glyph, not the geometry: `yate/editor_view/scrollbars.py:29-91`

   (the horizontal thumb `▂` is a 1/4-line-height glyph); `apply_slim_scrollbars` injects per widget

   (same file, lines 94-111).

2. `apply_scrollbar_theme` sets the track to fully transparent and colors the thumb using `theme.active()`'s

   `border`/`fg_dim`/`accent` (scrollbars.py:114-130) — the explorer's "thin" look

   comes from this layer of coloring; without it, the entire 1-line-height track is opaque and visible, which is the source of the "too thick" appearance.

3. The explorer's complete approach (reference group): `yate/editor_view/explorer.py:242-253`

   — `apply_slim_scrollbars(self)` + `self._apply_theme()` (which internally calls

   `apply_scrollbar_theme`) + `theme.attach(self, self._apply_theme)`,

   and `theme.detach(self)` on `on_unmount`.

4. Preview pane current state (defect side): `yate/editor_view/palette.py:518-530` —

   `PaletteScreen.on_mount` only calls `apply_slim_scrollbars` on `#palette-preview`,

   with **no** `apply_scrollbar_theme`, and no theme subscription.

5. `palette-screen.tcss`'s `#palette-preview` has no scrollbar styling

   (`yate/resources/palette-screen.tcss:36-40`), so Textual's default palette applies:

   opaque track + default thumb color.

6. `PreviewLog` is a `RichLog` subclass with currently no method body (palette.py:102-109);

   Textual's `RichLog` does not define `on_mount`/`on_unmount`, so a subclass override is safe.

7. R13 (architecture rule §一): components are self-contained for theming — a component reads

   `theme.active()` and colors itself on mount or upon receiving a theme broadcast; direct `.styles.*` modification at L3 is forbidden. New theme-aware components should subscribe to `theme.subscribe`.

8. `theme.attach`/`detach` are widget wrappers around `theme.subscribe`

   (`yate/editor_view/theme.py:163-182`); `ThemeListener = Callable[[], None]`

   (theme.py:113). `palette.py` already has `from . import theme` (palette.py:40).

9. Existing test surface: `tests/test_palette_preview.py` (pilot-driven, with `_Host` host +

   `_palette()` factory), `tests/test_scrollbars.py:77-92` (renderer injection assertion style for reference).

## 三、Alternative Options and Rejection Rationale

| Option | Contents | Decision |
|---|---|---|
| A (Adopted) | `PreviewLog` is self-contained: its own `on_mount` injects the slim renderer + `apply_scrollbar_theme` and subscribes to the theme broadcast; remove the screen-level call | Isomorphic to the explorer, R13 compliant, theme switching takes effect in real time |
| B | Screen-level one-line patch: add `apply_scrollbar_theme` next to the existing call in `PaletteScreen.on_mount` | Rejected — perpetuates the anti-pattern of "the screen coloring child components for them", the theme broadcast does not take effect, which is exactly the cause of this defect |
| C | Pure CSS: write `scrollbar-background: transparent` etc. for `#palette-preview` in `palette-screen.tcss` | Rejected — the colors from `apply_scrollbar_theme` come from the yate theme system (`t.border`/`t.accent`); CSS design tokens have no 1:1 mapping, and hover/drag semantics are split across two mechanisms, so it cannot truly be "consistent with the explorer" |

## 四、Step-by-Step Implementation Plan

### Step 1: Make `PreviewLog` Self-Contained for Scrollbars

- Input: Investigation findings §二 3/4/6/7/8.

- File changed: `yate/editor_view/palette.py`

  - Import `apply_scrollbar_theme` (extend the import at line 42);

  - Add to `PreviewLog`:

    - `on_mount`: `apply_slim_scrollbars(self)` + `self._apply_theme()` +

      `theme.attach(self, self._apply_theme)`;

    - `on_unmount`: `theme.detach(self)`;

    - `_apply_theme`: `apply_scrollbar_theme(self)` (docstring notes alignment with

      issue IKJUU2 and the explorer/IKEINF3 pattern);

  - `PaletteScreen.on_mount`: remove the screen-level

    `apply_slim_scrollbars(self.query_one("#palette-preview", PreviewLog))`

    (the component is now self-contained; keep `self._update_preview()`).

- Output: the preview pane scrollbar = slim glyph + transparent track + theme color, and refreshes on the theme broadcast.

- Acceptance commands: `python -m pyright yate/editor_view/palette.py`; after writing the Step 2 test, merge and accept with `python -m pytest tests/test_palette_preview.py tests/test_scrollbars.py -q`.

### Step 2: Runtime Regression Test

- Input: Step 1 deliverable; existing `_Host`/`_palette` facilities in `tests/test_palette_preview.py`;

  assertion style from `tests/test_scrollbars.py:77-92`.

- File changed: `tests/test_palette_preview.py`

  - Add 1 pilot case (files mode with preview enabled) asserting:

    1. the horizontal/vertical scrollbar of `#palette-preview` has `renderer is SlimScrollBarRender`;

    2. `pane.styles.scrollbar_background` is fully transparent (`Color(0, 0, 0, 0)`);

    3. `pane.styles.scrollbar_color == theme.active().border`.

- Output: regression guard (prevents falling back to "inject renderer only, no coloring").

- Acceptance command: `python -m pytest tests/test_palette_preview.py -q`.

### Step 3: Full Gate + Smoke Test

- Input: Steps 1 and 2 complete.

- Files changed: none (verification step).

- Acceptance commands (within the worktree, `.venv\Scripts\python.exe`):

  1. `python -m pyright yate/ tests/ tools/` → 0 diagnostics;

  2. `python -m pytest tests/ -q` → all green;

  3. `python -m pytest tests/test_architecture.py -q` → 28 passed;

  4. `python -m pytest tests/ -q --cov=yate --cov-fail-under=75` → coverage threshold;

  5. Smoke (optional, visual confirmation): pilot opens the Ctrl+P files mode, export an SVG screenshot,

     and verify the preview pane's horizontal scrollbar is a slim glyph (`▂`) with no solid track background.

- Output: write the measured gate numbers back into §六 of this plan.

## 五、Risk List and Rollback Path

| Risk | Assessment | Mitigation |
|---|---|---|
| `PreviewLog.on_mount` runs before the theme is ready | Low — `theme.active()` has a default value at app startup, and the explorer takes the same path and is already verified | Test assertions read the actual value of `theme.active()` for comparison |
| attach/detach on every palette open | Low — modal screen lifecycle is paired, and `attach` deduplicates repeated listeners (theme.py:126-131) | `on_unmount` performs idempotent detach |
| Removing the screen-level call breaks old tests | Low — existing cases do not assert renderer/coloring | Step 3 full pytest as backstop |
| `RichLog`'s upstream may add `on_mount` in the future and get overridden | Low — Textual message handlers already allow subclass overrides | No upstream handler needed in the mount chain (investigation §二 6) |

Rollback: changes are concentrated in 2 files + 1 commit sequence; a single `git revert` fully rolls back;

no data/config migration.

## 六、Execution Log (filled in at closing)

- Step 1: palette.py changes complete (PreviewLog self-contained + removed screen-level call);

  full `pyright yate/ tests/ tools/` reported 0 diagnostics (exit 0).

- Step 2: added 2 cases `test_preview_pane_scrollbar_palette` /

  `test_preview_pane_scrollbar_follows_theme_change` (after review strengthening);

  `pytest tests/test_palette_preview.py -q` → 17 passed.

- Step 3: full `pytest tests/ -q --cov=yate --cov-fail-under=75` → all green

  (9 skipped, rest all passed), TOTAL coverage 91.44% (≥75 meets threshold, exit 0);

  architecture tests 28 passed; smoke `python -m tools.smoke_test run` →

  107/107 scenarios, 1286/1286 checks passed (including directly related scenarios such as `palette_preview_renders`).

- Review (code-review-expert): conclusion is mergeable, no blocker / major; 2 SUGGESTIONs

  (theme broadcast path not pinned, only two of five fields pinned) and 1 nit (test name) were strengthened inline

  (commit `dd6ae92`), and 1 nit (placeholder in this log) is eliminated by this fill-in.

- Deviation record: `PreviewLog.on_mount` added `super().on_mount()` beyond the plan checklist —

  Textual's `ScrollView.on_mount` calls `_refresh_scrollbars()`, which cannot be silently dropped;

  this is the correct response to risk row 4 in §五, and the review confirmed it as a refinement rather than a deviation.
