# scrollbar-style-unify-plan

> Status: Approved and fully implemented ｜ Branch: `fix/scrollbar-style-unify` ｜ worktree: `../yate-scrollbar-style-unify`

> Execution note: `plan-architect-designer` sub-agent spawn failed (agent model `Qwen3.7-Plus` is not registered in the current runtime, `Model "Qwen3.7-Plus" not found`). Per the fallback in `task-orchestration.md` §3, the main agent designed it personally and flags this faithfully. The plan was approved by the user (instruction: "execute with the model specified in §1.3").

## I. Goals and Non-Goals

**Goals**

1. F1 help overlay (`HelpScreen`) scrollbar changed to the same slim style as the explorer (thin-slit thumb + transparent track + theme color);

2. Audit all scrollbar style definition points across the project, and wire up any that have not yet connected to the unified style.

**Non-Goals**

- Do not modify the slim renderer itself (`SlimScrollBarRender`'s glyphs / geometry / mouse behavior);

- Do not modify the palette semantics of `apply_scrollbar_theme`;

- Do not modify any `.tcss` (the global size rule `Widget { scrollbar-size-vertical: 1 }` in `app.tcss` already covers the overlay).

## II. Investigation and Evidence (file:line-level facts)

### The explorer's "standard style" consists of two parts

1. **Renderer injection**: `apply_slim_scrollbars(widget)` (`yate/editor_view/scrollbars.py:94-111`) — per-widget instance injection of `SlimScrollBarRender`, drawing the thumb as a partial block character (vertical `▐`, horizontal `▂`), the only injection method sanctioned by R13;

2. **Theme coloring**: `apply_scrollbar_theme(widget)` (`scrollbars.py:114-130`) — fully transparent track, slight tint on hover, thumb uses `t.border` / hover `t.fg_dim` / drag `t.accent`.

### Full project scrollable-surface inventory (verified surface by surface)

| # | Scrollable surface | Implementation location | slim injection | Theme coloring | Conclusion |

|---|---|---|---|---|---|

| 1 | Editor view `EditorView` | `editor_view/editor.py:184-201` | ✓ `on_mount` | ✓ | Compliant |

| 2 | File tree `ExplorerTree` | `editor_view/explorer.py:243-281` | ✓ | ✓ | Compliant (baseline style) |

| 3 | Diff pane `DiffPane` | `editor_view/diff_pane.py:250-267` | ✓ | ✓ | Compliant |

| 4 | Command palette preview `PreviewLog` | `editor_view/palette.py:121-138` | ✓ | ✓ | Compliant |

| 5 | Manual/changelog `DocScroll` | `editor_view/manual.py:154-172` | ✓ | ✓ | Compliant |

| 6 | Find/replace results `_ResultsScroll` | `editor_view/find_replace.py:84-99` | ✓ | ✓ | Compliant |

| 7 | **Overlay scroll container `#overlay`** (F1 `HelpScreen` + command output `OutputScreen` share the base class `_OverlayScreen`) | `editor_view/modals.py:22-41` | **✗ none** | **✗ none** | **The only miss — the root cause this time** |

### Root cause analysis

`_OverlayScreen.compose` (`modals.py:33-38`) uses a bare `VerticalScroll(id="overlay")`, without slim injection or theme coloring, so the scrollbar falls back to Textual's default rendering: opaque track + full-cell solid thumb (`ScrollBarRender.render_bar` default `bar_color="bright_magenta"`, exactly the purple thick thumb in the screenshot).

### Existing guard surfaces

- `tests/test_architecture.py::test_no_class_level_scrollbar_renderer_patch` (T1): forbids class-level patching — this plan still uses per-widget injection, so it does not touch it;

- `tests/test_scrollbars.py`: unit tests for renderer glyphs and injection behavior, unaffected.

## III. Alternative Options and Reasons for Rejection

**Option A (adopted): Add a self-contained subclass `_OverlayScroll(VerticalScroll)`**

Following the existing convention of `_ResultsScroll` (`find_replace.py:74-99`) and `DocScroll` (`manual.py:154-172`): the component self-contains `on_mount` wiring + `theme.attach` subscription + `on_unmount` unsubscribe. This is fully isomorphic to R13's "theme coloring belongs to the component itself" and reuses the project's unified pattern.

**Option B (rejected): Inject after `query_one("#overlay")` inside `_OverlayScreen.on_mount`**

The screen layer colors on behalf of the component; the theme subscription hangs on the screen (requiring the screen's `on_unmount` to unsubscribe), which contradicts the "component self-contained" convention; precedents like `ManualDocScreen` all chose a component subclass to be self-contained. Rejected.

**Option C (rejected): Modify `app.tcss` to use CSS variables for `scrollbar-*` colors**

Textual's `scrollbar_background` / `scrollbar_color` support CSS, but the "partial block" glyph of the thumb can only be implemented by the renderer — pure CSS cannot achieve the explorer's thin-slit visual. Moreover, `theme.active()` coloring already has a unified entry point; going through CSS would create two sources of palette. Rejected.

## IV. Step-by-Step Implementation

### Step 1: Connect the `_OverlayScreen` scroll container to the unified style

- **Input**: `yate/editor_view/modals.py`

- **Changes**:

  1. Import `from yate.editor_view.scrollbars import apply_scrollbar_theme, apply_slim_scrollbars` (near `modals.py:18`, keeping alphabetical ordering within the group);

  2. Add a component subclass before `_OverlayScreen` (comments in English, PEP 257 docstring):

```python

     class _OverlayScroll(VerticalScroll):

         """Scrollable overlay body owning its slim scrollbar painting.



         Same self-painting contract as the explorer tree and the manual's

         DocScroll: the renderer sliver plus the theme palette (issue IKINF3

         pattern); a bare VerticalScroll would fall back to Textual's opaque

         default track and full-cell thumb.

         """



         def on_mount(self) -> None:

             """Own the slim-scrollbar wiring and the theme painting."""

             # no super()/@override here: VerticalScroll's MRO has no on_mount

             # to chain (manual.DocScroll precedent).

             apply_slim_scrollbars(self)

             self._apply_theme()

             theme.attach(self, self._apply_theme)



         def on_unmount(self) -> None:

             """Detach from the theme broadcast."""

             theme.detach(self)



         def _apply_theme(self) -> None:

             """Paint the scrollbar palette from the active theme."""

             apply_scrollbar_theme(self)

     ```

  3. In `compose`, change `with VerticalScroll(id="overlay")` to `with _OverlayScroll(id="overlay")` (`modals.py:36`);

- **Output**: F1 / command-output overlay scrollbar matches the explorer;

- **Acceptance command**:

  ```powershell

  d:\Programming\yate-scrollbar-style-unify\.venv\Scripts\python.exe -m pytest tests/test_scrollbars.py tests/test_architecture.py -q

```

### Step 2: Add guard tests

- **Input**: new file `tests/test_modals.py`

- **Changes** (named per `test_<behavior>_<condition>_<expected>`):

  - `test_help_screen_overlay_scrollbar_uses_slim_renderer`: within `YateApp().run_test`, push `HelpScreen`, `query_one("#overlay")` asserts `vertical_scrollbar.renderer is SlimScrollBarRender`, `scrollbar_color == theme.active().border`, `scrollbar_background` alpha is 0 (transparent track, same palette as the explorer);

  - `test_output_screen_overlay_scrollbar_matches_explorer_palette`: same assertions for `OutputScreen` (covering the shared base-class path);

  - Prerequisite fixture: app run_test context; assertions cover all three essentials (concrete value assertions, not "should work");

- **Output**: regression guard, preventing the overlay scroll surface from being missed again;

- **Acceptance command**:

  ```powershell

  d:\Programming\yate-scrollbar-style-unify\.venv\Scripts\python.exe -m pytest tests/test_modals.py -q --cov-fail-under=0


```

### Step 3: Closing gate (run by the main agent personally)

```powershell

d:\Programming\yate-scrollbar-style-unify\.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

d:\Programming\yate-scrollbar-style-unify\.venv\Scripts\python.exe -m pytest tests/ -q --cov-fail-under=75

```

- **Output**: both commands exit code 0; after backfilling this document, commit step by step per `git-commit-message.md` (`fix(editor_view): ...` + `test(modals): ...`).

## V. Risk List and Rollback

| Risk | Probability | Mitigation |

|---|---|---|

| CSS selector mismatch after swapping `VerticalScroll` for a subclass | Low | CSS only uses `#overlay` / `_OverlayScreen` / `.hint` selectors, not type-based selection; `overlay-screen.tcss` unchanged |

| Overlay theme unsubscribe omission | Low | Reuses the exact same attach/detach lifecycle as `DocScroll` (pattern validated at `manual.py:157-169`) |

| Textual upgrade adds `on_mount` to `VerticalScroll` | Low | Comment already marks the revisit condition following the `DocScroll` precedent |

**Rollback path**: a single-commit revert of steps 1/2 suffices; no data/config migration.

## VI. Mermaid (change location illustration)

```mermaid

flowchart LR

    subgraph modals["editor_view/modals.py"]

        HS["HelpScreen (F1)"] --> OS["_OverlayScreen"]

        OU["OutputScreen"] --> OS

        OS -->|"compose()"| NS["_OverlayScroll (new, self-contained slim + theme)"]

        NS --> SB["apply_slim_scrollbars / apply_scrollbar_theme (scrollbars.py)"]

    end

```

## VII. Execution Log (backfilled)

- [x] Step 1: Implement + accept — `yate/editor_view/modals.py` adds `_OverlayScroll(VerticalScroll)` (`modals.py:22-48`: `on_mount` injects slim + coloring + `theme.attach`, `on_unmount` unsubscribes, `_apply_theme` goes through `apply_scrollbar_theme`), `compose` switches to `_OverlayScroll(id="overlay")` (`modals.py:63`). Acceptance `pytest tests/test_scrollbars.py tests/test_architecture.py -q` → **39 passed, exit 0**.

- [x] Step 2: Guard tests + accept — new `tests/test_modals.py` (shared assertion `_assert_slim_scrollbar_overlay`: renderer is `SlimScrollBarRender`, `scrollbar_color.hex == theme.active().border`, `scrollbar_background.a == 0`; two cases go through `YateApp().run_test` + F1 into `HelpScreen`, and `push_screen(OutputScreen(...))` respectively). Acceptance `pytest tests/test_modals.py -q --cov-fail-under=0` → **2 passed, exit 0**.

- [x] Step 3: Full gate (pyright / pytest exit code, coverage number) — `pyright yate/ tests/ tools/` → **0 errors, 0 warnings, 0 informations, exit 0**; `pytest tests/ -q --cov-fail-under=75` → **EXIT=0** (all green, no F/E; 8 skips are pre-existing environment-related skips; `--cov-fail-under=75` gate passed, the absence of printed coverage details is the coverage config behavior of this worktree).

- [ ] Commit log — per task requirements, do not run `git commit`; the main agent handles unified commit at close (`fix(editor_view): ...` + `test(modals): ...`, plus this plan document).

- [x] 【Review】`code-review-expert` review — **PASS (no blocker / major; 1 minor suggestion)**. Review ran itself: pyright zero diagnostics exit 0; `pytest tests/ -q --cov=yate --cov-branch --cov-fail-under=75` exit 0, TOTAL coverage **92.01%** (`modals.py` 100%); smoke test `python -m tools.smoke_test run` **112/112 passed, exit 0**. The review skill (python-code-review / TRAE-code-review) is not registered in this runtime; completed per the framework自带 by the role definition, flagged faithfully. Minor suggestion (registered as a TODO, non-blocking): `tests/test_modals.py:22` assertion helper parameter can be narrowed from `Widget` to `Screen[None]`.

- [x] 【Closeout】Main agent independent re-review — re-ran the three key test files + pyright exit 0; the first full `pytest tests/ -q --cov-fail-under=75` run had 2 timing-related flaky failures (`test_manual` debounce timing / `test_shell` process-tree kill, neither on the changed surface), both cases re-ran twice individually exit 0, full re-run **exit 0** (8 skips are pre-existing environment skips) — judged flaky per `subagent-workflow.md` §3.3, assertions not modified.

- [x] Commit log — main agent commits in three per `git-commit-message.md`: `fix(editor_view)` / `test(modals)` / `docs(plans)` (commit only, no push).
