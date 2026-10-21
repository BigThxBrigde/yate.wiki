# statusbar-facade-clean Plan: Removing L2→L3 Legacy Whitelist Exceptions

> Task: Fix the direct dependency of `editor_view/statusbar.py` on the extension machinery, remove the
> `EXTENSION_SUBMODULE_FROZEN` and `UPWARD_EDGES_FROZEN` whitelists so that the L2→L3
> upward edges are **reduced to zero**. The user has approved the callback-injection approach in conversation ("continue fixing statusbar.py
> constraints, remove the whitelist").
> Execution environment: worktree `../yate-statusbar-facade-clean` (branch
> `ref/statusbar-facade-clean`, based on master `d84bef5`, sandbox venv rebuilt for self-verification).

## I. Current-State Evidence

| # | Fact | Evidence |
|---|---|---|
| 1 | statusbar uses the bridge only via a single method `self.ui.segments(align)` | `yate/editor_view/statusbar.py:211` |
| 2 | statusbar also holds `ExtensionLoader`, using only `len(loader.loaded)` to draw the hint segment | `statusbar.py:29, 92, 138` |
| 3 | editor injects `ui=ed.extension_api.ui` | `yate/editor.py:156-159` |
| 4 | Two guard whitelists: `UPWARD_EDGES_FROZEN` (statusbar 2 upward edges), `EXTENSION_SUBMODULE_FROZEN` (statusbar 1 direct reference) | `tests/test_architecture.py:163-166, 270-272` |
| 5 | Test references to `status_bar.ui` / bare `StatusBar` construction are concentrated in test_ui_contributions | `tests/test_ui_contributions.py:222-231` |
| 6 | `StatusSegment` is a facade public name (within the 14 names), `SegmentAlign` is not | `yate/services/extensions/__init__.py:65` |
| 7 | The rules text registers this exception in multiple places (R14 entry, §I mermaid dashed line, §VI #30/#32 descriptions) | `.trae/rules/architecture-boundaries.md` |

## II. Plan (the "clean-cut" approach approved in conversation)

`StatusBar` no longer holds any L3 object, and instead uses two callback injections:

1. `extension_segments: Callable[[Literal["left", "right"]], list[StatusSegment]] | None = None`

   — editor injects the bound method `ed.extension_api.ui.segments` (semantic capability injection, issue IKJB0Q pattern; `StatusSegment` goes through the facade public name);

2. `loaded_extensions: Callable[[], int] | None = None`

   — editor injects `lambda: len(ed.extension_loader.loaded)`; when `None`, treat as 0 (keeping the bare-construction path usable).

Items to delete:

- The `ExtensionLoader` / `UiExtensionBridge` imports in `statusbar.py`;

- The `EXTENSION_SUBMODULE_FROZEN` mechanism in `tests/test_architecture.py` (the direct-reference guard becomes a zero-exception assertion) and the contents of `UPWARD_EDGES_FROZEN` (set to empty; the mechanism is retained as a regression guard);

- The rules text entries for R14's "registered L2→L3 exception", the §I mermaid dashed-line exception edge, and the §VI #30/#32 whitelist descriptions — **clearing exceptions tightens the boundary, so the rules text must reflect reality**.

## III. Alternatives and Rejections

| Route | Conclusion |
|---|---|
| A (adopted): inject two capabilities via callbacks, statusbar has zero L3 imports | exceptions cleared, facade 14 names untouched |
| B (rejected): facade re-exports `UiExtensionBridge` / `SegmentAlign` | would require changing the 14-name freeze test + rules text; user explicitly does not want it |
| C (rejected): only remove bridges direct reference, keep ExtensionLoader | whitelist only shrinks by one entry, not cleared; fails to meet the "remove whitelist" goal |

## IV. Implementation Steps and Acceptance

### Step 1: statusbar + editor wiring

- `yate/editor_view/statusbar.py`: constructor parameters, `_extension_texts`, hints segment, module docstring;

- `yate/editor.py:156-159`: pass the two callbacks instead.

- Acceptance: `.venv\Scripts\python.exe -m pyright yate/`; `.venv\Scripts\python.exe -m pytest tests/test_ui_contributions.py tests/test_app_lsp.py -q`

### Step 2: Guard tests clear the whitelist

- `tests/test_architecture.py`: set `UPWARD_EDGES_FROZEN` to an empty set (update comment), remove `EXTENSION_SUBMODULE_FROZEN` and rewrite the direct-reference assertion in `test_extension_machinery_hides_behind_facade` to zero exceptions; update related docstrings.

- `tests/test_ui_contributions.py`: adapt `status_bar.ui` references to the new constructor signature.

- Acceptance: `.venv\Scripts\python.exe -m pytest tests/test_architecture.py tests/test_ui_contributions.py -q`

### Step 3: Sync rules text (tighten)

- `.trae/rules/architecture-boundaries.md`: §I connection diagram intro and mermaid dashed line, R14 exception section, §VI #30/#32 descriptions.

- Acceptance: pure documentation (misc-rules §III exempts from testing), but any code in the same batch goes through the full gate.

### Step 4: Wrap-up

- Full gate (run by the main agent in person): pyright yate/ tests/; full pytest --cov-fail-under=75; test_architecture run alone.

- Commit split by step (refactor / test / docs(rules) / docs(plan)).

## V. Risks and Rollback

- `StatusBar` constructor signature change affects all construction sites (editor + bare test construction) — already located via full-repo grep;

- Rollback path: branch-level revert, no data/config migration.

## VI. Execution Log (backfill area)

- [x] Step 1 (commit `3ca1a21`): statusbar changed to inject the `extension_segments` / `loaded_extensions` two callbacks; **one deviation from plan (better)**: the original design annotation used the facade public name `StatusSegment`, but in practice this import itself was still an L2→L3 upward edge (intercepted by the layer-rank guard) — changed so that the editor side adapts the bridge object into a pure-data row `(id, provider)` (PEP 695 `type SegmentRow`), giving statusbar **zero L3 imports**.

- [x] Step 2 (commit `3f99d9b`): `UPWARD_EDGES_FROZEN` set to empty, `EXTENSION_SUBMODULE_FROZEN` removed (direct-reference assertion changed to zero exceptions); measured pyright 0 errors, architecture + contributions + LSP tests 56 passed.

- [x] Step 3 (commit `27570f7`): rules text synced — §I connection diagram removes the R14 dashed exception edge; R14 entry and §VI #30/#32 changed to exception-cleared wording (boundary tightened).

- [x] Full gate (run by the main agent in person, all exit 0): pyright yate/ + tests/ → 0 errors; full pytest --cov-fail-under=75 → all green, coverage **92.00%**; test_architecture → 35 passed.
