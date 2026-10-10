# 2026-10-10 scrollbar-theme Merge Branch Review

- Review subject: `enh/preview-scrollbar-slim` merging `enh/manual-scrollbar-theme`

  followed by all subsequent branch changes (`master..HEAD`, merge commit `62e0324`, branch head at review time `2345100`).

- Review scope: preview fixes (`8c23a58`/`f4ec992`/`dd6ae92`, PreviewLog self-contained scrollbar) + manual fixes (`4d1622e`, new DocScroll component) + the merged state of both.

- Review execution: code-review-expert subagent (one round), main agent re-review.

## I. Verification Results (Actual Review Run)

| Command | Result |
|---|---|
| `python -m pyright yate/ tests/ tools/` | 0 errors, 0 warnings (exit 0) |
| Target test set (palette_preview / app_render / app_manual / changelog_view / scrollbars / theme_subscribe / architecture) | 93 passed (including 28 architecture tests, exit 0) |

- Architecture boundary check: R13 (component self-contained theme coloring, no class-level `ScrollBar.renderer` patch, no L3 coloring) compliant; R9/R10 unaffected; no new `Protocol` / `TYPE_CHECKING` / `Any`; file size guard passed.

- Lifecycle forensics (against Textual 8.2.8 runtime probe):

  `VerticalScroll → ScrollableContainer → Widget` MRO has no `on_mount`; `DocScroll` not writing `super().on_mount()`/`@override` is correct and necessary; `PreviewLog` (`RichLog → ScrollView`) retaining `super().on_mount()` is consistent with the existing explorer/editor convention. `Widget._on_mount` (scrollbar visibility refresh) is dispatched independently via the Textual message mechanism, so neither implementation omits it.

- No attach/detach leaks: both components have a single construction point, paired modal lifecycle, and idempotent `detach`; both tests cover the negative assertion that broadcasts no longer reach after unmount.

## II. Findings and Disposition

| # | Severity | Location | Finding | Disposition |
|---|---|---|---|---|
| 1 | suggestion | `../../yate/editor_view/manual.py` (DocScroll.on_mount) | The asymmetry with PreviewLog (no `super()`/`@override`) is only recorded in the plan doc and commit message, with no in-code explanation; later readers diffing the two implementations will be puzzled, and it is a coupling hint point for Textual upgrades | Fixed: commit `2345100` added three lines of comments (MRO basis + upgrade re-check hint); pyright 0 diagnostics, related tests 49 passed re-verified |
| 2 | nit | `../../yate/editor_view/palette.py` (PreviewLog.on_mount) | Under the 8.2.8 dispatch mechanism, `super().on_mount()` causes `ScrollView.on_mount` to execute twice (proven by probe; idempotent, no side effects) | No change: verbatim consistent with existing explorer/editor convention, consistency takes priority; recorded |
| 3 | nit | `../../tests/test_palette_preview.py` / `../../tests/test_app_render.py` (unmount assertion) | The post-unmount negative assertion is an empty assertion when "default theme happens to be latte"; actually unreachable (DEFAULT_THEME is mocha, and all theme-changing tests restore in finally) | No change: unreachable path, note in review for awareness; recorded |

## III. Conclusion

- No blocker / major; 1 suggestion fixed and re-verified, 2 nits confirmed as no action needed.

- Iteration round 1 converged: no pending issues, review closed.

## IV. Round 2: TRAE-code-review (2026-10-10, same day)

- Review execution: TRAE-code-review skill (intent inference + main agent scan + 2 parallel verification subagents cross-confirming, both findings 2/2 high confidence; same scope, branch head `7783c14`).

| # | Severity | Location | Finding | Disposition |
|---|---|---|---|---|
| 1 | nit | `../../tests/test_palette_preview.py` (132-162) / `../../tests/test_app_render.py` (340-388) (unmount negative assertion) | Refinement of the same-source issue from §II#3: `theme.set_theme` has no same-name short-circuit and broadcasts every time — a latte-starting branch switches to `"mocha"` then restores with `"mocha"`, broadcasting a palette identical to what the pane already drew, so the negative assertion is vacuously true even if listening isn't released; moreover finally hardcoding `"mocha"` does not restore the global theme on a latte start | Fixed (user chose "fix all issues", flipping the previous "no change" registration): tests now capture `original = theme.active().name` at start, with both switch target and restore value derived from it (`original` and `other` are necessarily distinct by construction, so the negative assertion regains discriminative power under any branch recovery, and finally restores the true original value); re-verified pyright full-repo 0 diagnostics + 24 passed in both files |
| 2 | nit | `../../tests/test_app_render.py` (8-23) (import block) | Imports lack grouping blank lines (stdlib / third-party / yate / local run together), inconsistent with the grouped style in `test_palette_preview.py` | Fixed (same as above): added three blank lines to align with the existing grouping style |

- Iteration round 2 converged: both nits fixed and re-verified, no pending issues.
