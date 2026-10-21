# find-replace-ui-polish (ctrl+h popup beautification + scrollbar alignment with explorer) plan

## I. Goals and Non-goals

**Goals**

1. `ctrl+h` in-project find & replace popup (`FindReplaceScreen`) should visually match the existing popups:

   Same border and background language as `PaletteScreen` / `MarkdownDocScreen` / `_OverlayScreen`

   (`border: tall $primary` + `$surface`), instead of a single top-attached full-width color band.

2. The result area scrollbar should share the **same origin** as the explorer:

   - Same renderer — `editor_view.scrollbars.apply_slim_scrollbars` (`▐` thin slider);

   - Same theming — `editor_view.scrollbars.apply_scrollbar_theme` (transparent track,

     slider `theme.border`, hover `fg_dim`, drag `accent`);

   - Same thickness — the global `Widget { scrollbar-size-vertical: 1 }` in `app.tcss` is already in effect,

     so no new override is added this time.

3. Minor readability tweaks to the result area: file group headers carry a file icon (reusing the `editor_view.icons` Seti palette),

   whitespace between groups, and de-emphasized counts; add one line of key hints at the bottom (all of `enter/r/a/alt+c/w/r` already exist,

   only discoverability is added), aligned with the footer convention of `MarkdownDocScreen`.

**Non-goals**

- Do not change search / replace semantics, worker, debounce, or cursor model (the data contract of `_flat` / `_cursor` / `_render_results` is unchanged).

- Do not touch the L3 wiring (`flows/overlay_flows.py`), do not touch the keybinding table, do not change the id contract (R9 does not mention screen-local ids).

- Do not introduce new Protocol / new L3 type layer; no architecture boundary changes.

- Do not add new documentation: the manual `resources/manual.{en,zh}.md` §7.1 describes behavior and keybindings.

  This change only adds a "key hint line"; behavior and keybindings are unchanged, so the bilingual manual needs no modification.

## II. Investigation Findings (file:line)

| Fact | Evidence |
|---|---|
| The popup currently only subscribes to theme broadcasts to repaint option chips and result rows, and does not take over the scrollbar | `yate/editor_view/find_replace.py:144-160` |
| The result area is a plain `VerticalScroll`, with no renderer injected / no theming applied | `yate/editor_view/find_replace.py:138-142` |
| Popup style: full-width `width: 100%`, no border, only a background color | `yate/resources/find-replace-screen.tcss:7-13` |
| Input is compressed to `border: none` + `padding: 0`, fields have no visible outline | `yate/resources/find-replace-screen.tcss:17-23` |
| The explorer's scrollbar is self-held by the component: `apply_slim_scrollbars` + `apply_scrollbar_theme` + `theme.attach` | `yate/editor_view/explorer.py:243-249`、`279` |
| The same pattern is already reused in palette / manual / diff / editor view (a precedent to copy) | `yate/editor_view/palette.py:121-138`、`yate/editor_view/manual.py:154-172` |
| `VerticalScroll`'s MRO has no chainable `on_mount` (noted in manual's `DocScroll`) | `yate/editor_view/manual.py:157-164` |
| Scrollbar theme color semantics (transparent track / slider border / hover fg_dim / drag accent) | `yate/editor_view/scrollbars.py:114-131` |
| File icons and Seti palette are ready to use | `yate/editor_view/icons.py:92-96`、`170-179` |
| Global scrollbar thickness is already unified to 1 | `yate/resources/app.tcss:43-48` |
| Input defaults to `height: 3` + `border: tall`; after `border: none` it is still 3 lines tall but has no outline | Textual 8.2.8 `Input.DEFAULT_CSS` measured |

## III. Alternative Options and Rejection Reasons

| Option | Conclusion |
|---|---|
| A. Only change colors in tcss, leave the scrollbar alone | **Rejected**: Textual's `scrollbar-color` variable comes from the Textual theme (`$scrollbar`), which is not the same origin as yate's theme `theme.border`; and the default renderer is still a full-cell inverted slider, inconsistent with explorer's `▐` thin slider — exactly the part the user named for alignment. |
| B. Class-level `ScrollBar.renderer = SlimScrollBarRender` process-wide patch | **Rejected**: violates R13 and the architecture test `test_no_class_level_scrollbar_renderer_patch` (T1). |
| C. Inject into the result area via `query_one` inside `FindReplaceScreen.on_mount` | **Rejected**: the screen's `on_mount` couples with child component mount timing (throws NoMatches when the child is not yet ready); and it would elevate the R13 responsibility of "scrollbars are self-held by the component" up to the screen layer. |
| D. Follow `manual.DocScroll`: make the result area a `VerticalScroll` subclass that self-holds the scrollbar and theme | **Adopted**: a completely isomorphic existing precedent with palette / manual / diff, zero new concepts, R13 restored. |
| E. Keep popup width as `width: 100%` top-attached | **Rejected**: conflicts with the visual language of three popups — palette (70%/max 90), manual (90%/90%), overlay (90%/85%); change to centered fixed-width + `border: tall $primary`. |
| F. Full-row highlight of result rows (background color block) | **Rejected**: full-row background in a single `Text` render requires per-row style concatenation and manual width calculation, and is not exactly equivalent to explorer's `$foreground 6%` cursor semantics; keep the `>` marker + `match_bg` on matched fragments, only beautify group headers and spacing. |

## IV. Step-by-step Implementation Plan

### Step 1: Make the result area scrollbar share the same origin (self-held by component)

- File: `yate/editor_view/find_replace.py`

- Change: add `class _ResultsScroll(VerticalScroll)` (following `manual.DocScroll`):

  `on_mount` → `apply_slim_scrollbars(self)` + `_apply_theme()` + `theme.attach(self, self._apply_theme)`;

  `on_unmount` → `theme.detach(self)`; `_apply_theme` → `apply_scrollbar_theme(self)`.

  In `compose()`, replace `VerticalScroll(id="fr-results-scroll")` with `_ResultsScroll(...)` (id unchanged).

- Output: scrollbar renderer and theming are completely the same origin as the explorer.

- Acceptance:

  ```powershell

  .venv\Scripts\python.exe -m pytest tests/test_app_find_replace.py -q






```

  

  Probe (discovery-style, not persisted): after pushing the screen, assert

  `scroller.vertical_scrollbar.renderer is SlimScrollBarRender` and

`scroller.styles.scrollbar_color.hex == theme.active().border`.



### Step 2: Popup layout and input row outline



- File: `yate/resources/find-replace-screen.tcss`

- Change:

  - `#find-replace`: `width: 90%` / `max-width: 120` / `margin-top: 2` /

    `max-height: 90%` / `border: tall $primary` / `padding: 0 1` (same language as palette).

  - `#fr-inputs`: `height: 4`, `border-bottom: solid $foreground 12%` (1-line divider,

    color value same origin as explorer's right border).

  - `#fr-find` / `#fr-replace`: `height: 3`, `border: tall $foreground 15%`,

    `padding: 0 1`; `:focus` → `border: tall $primary`.

  - `#fr-options`: `height: 3`, `content-align: center middle`, `padding-left: 1`.

- Output: popup centered with fixed-width border, two input fields have visible field outlines, focus state uses the primary color.

- Acceptance:

  

  ```powershell

  .venv\Scripts\python.exe -m pytest tests/test_app_find_replace.py -q

```

  Geometry probe: under a 100x30 viewport, `#find-replace`'s `region.width < 100`,

`#fr-find.region.height == 3`, the panel's right edge does not overflow.

### Step 3: Result row visuals (group header + counts)

- File: `yate/editor_view/find_replace.py` (only `_render_results`)

- Change: group header `icon_for_path(path.name, False)` + icon color (`icon_color`, directory color taken from

  `theme.accent`) + path; counts changed to `· N` de-emphasized in `fg_dim`; one blank line before each non-first file group.

- Output: result area grouped by file is easier to scan, consistent with explorer's file icon language.

- Acceptance:

  ```powershell

  .venv\Scripts\python.exe -m pytest tests/test_app_find_replace.py -q

.venv\Scripts\python.exe -m pyright yate/editor_view/find_replace.py tests/test_app_find_replace.py

  ```

  

Existing assertions (`"alpha.txt" in plain`, `"1: "`, `"> 3: "`) must still hold.



### Step 4: Footer key hint



- File: `yate/editor_view/find_replace.py` (compose adds `Static(id="fr-footer")` with constant text),

  `yate/resources/find-replace-screen.tcss` (`#fr-footer { height: 1; margin-top: 1; color: $text-muted; text-align: center; }`)

- Output: one line at the bottom `enter jump · r replace file · a replace all · alt+c case · alt+w word · alt+r regex · esc close`.

- Acceptance: full pytest + the line visible in pilot text dump, and the panel total height does not exceed the viewport.



### Step 5: Gate and backfill



- Add 1 test case (`tests/test_app_find_replace.py`):

  `test_results_scroll_aligns_with_explorer_scrollbar` — renderer type + theming same-origin assertion.

- Full gate (run by the main agent in person):

  

```powershell

  .venv\Scripts\python.exe -m pyright yate/ tests/ tools/

  .venv\Scripts\python.exe -m pytest tests/test_architecture.py -q

  .venv\Scripts\python.exe -m pytest tests/ -q --cov=yate --cov-fail-under=75

  ```

- Backfill this file's measured before/after numbers and deviation records, commit per `git-commit-message.md`

  (`feat(editor_view): polish the project find & replace overlay`), commit only, do not push.

## V. Risks and Rollback

| Risk | Response |
|---|---|
| `height: auto` panel + `height: 1fr` scroll area height settlement changes under `max-height: 90%`, may affect `test_results_pane_scrolls_to_keep_cursor_visible` | After Step 2, use a geometry probe with 45 matches to measure `scroll_offset.y > 0` and panel not overflowing; if abnormal, roll back to `max-height: 100%` |
| After adding icons to group headers, existing `_results_plain` substring assertions are falsely broken | Assertions only depend on `alpha.txt` / `1:` / `> 3:` substrings; icons are a prefix and do not affect them; run the full suite once to confirm |
| Scrollbar does not repaint on theme switch | Step 1 already attaches `theme.attach`, verify with a theme-switch probe that `scrollbar_color` changes with `theme.border` |
| Rollback path | `git checkout -- yate/editor_view/find_replace.py yate/resources/find-replace-screen.tcss tests/test_app_find_replace.py` single-point revert, no data/interface migration |

## VI. Architecture Self-check

- R3: `editor_view/*` does not import `yate.editor` / `yate.app` — this change only imports

  `yate.editor_view.{icons,scrollbars,theme}`, same-layer references.

- R13: scrollbar per-widget injection (`apply_slim_scrollbars`), no class-level patch; component self-holds theme coloring.

- R9: new id (`fr-footer`) is screen-local, the outer shell `app.tcss` does not reference it, no sync needed.

- R2 / R6 / §III.6: no new Protocol / TYPE_CHECKING / class, only add one `VerticalScroll` subclass

  (a render container isomorphic to `manual.DocScroll`, a UI component, not within the scope of "can it be a function").

## VII. Execution Record

Execution date: 2026-10-17. Branch `feat/find-replace-ui-polish` (worktree

`../yate-find-replace-ui-polish`, sandbox self-proves `import yate` points to this worktree).

The implementation was initially done in the master working tree; the user later asked to move the whole thing into a new branch worktree,

master has been reset back to origin/master (local docs commits are retained with this branch).

### Measured before/after numbers

| Item | Before (master working tree) | After |
|---|---|---|
| Result area scrollbar renderer | `ScrollBarRender` (full-cell inverted) | `SlimScrollBarRender` (`▐` thin slider, same class as explorer) |
| Scrollbar slider color | `#594A74` (Textual derived from app theme) | `#45475A` = `theme.active().border` (same `apply_scrollbar_theme`) |
| Popup region (104x30) | `Region(0,0,104,30)` fills entire screen | `Region(5,2,93,25)` fixed-width centered + border |
| Non-cursor-row match fragment | foreground falls to terminal default color, unreadable on bright yellow background | `on_accent if dark else fg`, readable |
| Result area scroll anchoring | every repaint pushes the cursor row to the first row (group header squeezed out) | scrolls only when the cursor row leaves the visible window |

Gate (main agent tested in person inside the worktree sandbox):

`pyright yate/ tests/ tools/` → 0 errors (exit code 0);

`pytest tests/ -q --cov=yate --cov-fail-under=75` → 2489 collected all green,

coverage 91.94% (exit code 0); `pytest tests/test_architecture.py -q` → 31 passed;

`tools.smoke_test run` → 110/112 scenarios, 1347/1354 checks.

Geometry probe (13 viewports: 104x30 … 50x16): panel always `bottom <= viewport height`,

result area always `>= 2` rows, new search `offset == 0` (group header visible), footer hidden (`FOOTER_MIN_HEIGHT`) on viewports `< 20` rows,

auto-grows without truncation on narrow terminals.

### Plan deviations (all with measured basis)

1. Step 3 expanded into "result area readability": when producing the preview image, found non-cursor-row matches unreadable (foreground falls to

   terminal default color), fragments kept original indentation raggedness, every repaint pushes the cursor row to the first row squeezing out the group header,

   fixed all together (foreground branch, `lead` strips common indentation, `_ensure_cursor_visible` conditional scroll).

2. Match foreground uses `t.on_accent if t.dark else t.fg`: measured WCAG vs `match_bg`

   — dark 8.10-14.76 (on_accent), light latte 3.05 / onelight 3.55 /

   gruvbox-light 3.07 (fg). gruvbox-light is the exception (on_accent 3.33 is better),

   that theme has no candidate reaching 4.5 (match_bg is a mid-brightness amber), re-color and register as a theme-layer TODO.

3. Textual 8.2.8 does not support `@media` (tokenizer reports

   `Expected selector or end of file`): hiding the footer on short viewports changed to component-self-held

   `FOOTER_MIN_HEIGHT = 20` + `on_resize -> _sync_footer` (R13 restored,

   does not touch the outer shell CSS).

4. `_ensure_cursor_visible` scroll-up target is the cursor row itself rather than `cursor_line - 1`:

   the latter, on "first match within a group", targets itself, and subsequent render judgement treats it as already visible and stops scrolling back,

   leaving the group header permanently one row short (measured offset stops at 1); changed to standard list behavior (scroll up aligns cursor row to top edge), added a cross-group scroll-up test to guard.

### Review iterations

- Round 1 (code-review-expert): REQUEST_CHANGES — 3 `[WARNING]`

  (footer wrapped/truncated on narrow terminals / viewport ≤16 rows collapses result area to 1 row with group header invisible /

   light theme match contrast insufficient) + 3 `[SUGGESTION]` (repeated `asyncio.run` /

   scroll-up branch uncovered / cursor row line number has no visual difference), fixed one by one.

- Re-review: mergeable. N1 (comment inconsistent with measurement: on gruvbox-light fg is actually worse) comment corrected;

  N2 (convergence premise of no scroll on first frame) written into comment; N3 (expand scroll-up test to cross-group) and

  N4 (footer visibility test) added.

- Registered TODO (out of scope for this round): light theme `match_bg` brightness re-tuned (to bring match foreground to

  WCAG AA); unify foreground selection in `editor.py:615` and this module to `Theme`-derived slots.

### Known environmental noise (not introduced this time)

- During the full run, `test_shell.py::test_run_shell_timeout_kills_the_grandchild_process`

  occasionally fails (process reaping timing); both the single test and re-run pass — per subagent-workflow §III.3

  re-run first to confirm, do not change the assertion.

- Smoke failure set (`replace_single_all` / `replace_all_clamp`, 7 checks total) reproduces identically on the

  master baseline via `git stash` comparison; these are pre-existing failures: they go through the F4 buffer

  replace loop (`prompt_flows`), not through `FindReplaceScreen`.
