# remove-inline-default-css plan-b: Externalize 12 component CSS files as bundled tcss (wave-1)

> **Implementation status**: ✅ Implemented — 2026-10-05 full audit: document self-description is consistent with code artifacts.

> 10 `yate/editor_view/*.py` files, `.trae/rules/architecture-boundaries.md`.

> Does not overlap with plan-a files; can run in parallel.

## I. Goals

issue points 1 and 2: zero inline CSS literals in py files; each widget class's `DEFAULT_CSS`

changed to `load_tcss("<class>.tcss")`, isomorphic to the `screensaver.py` precedent

(`yate/editor_view/screensaver.py:101`).

## II. Migration mapping table (12 items)

| # | Class | Source (inline block start) | New resource file | Load site |
|---|---|---|---|---|
| 1 | `CommandInput` | `yate/editor_view/commandline.py:74` | `command-input.tcss` | same file `DEFAULT_CSS` |
| 2 | `PromptBar` | `yate/editor_view/commandline.py:207` | `prompt-bar.tcss` | same file |
| 3 | `CompletionPopup` | `yate/editor_view/completion.py:80` | `completion-popup.tcss` | same file |
| 4 | `EditorView` | `yate/editor_view/editor.py:142` | `editor-view.tcss` | same file |
| 5 | `ExplorerTree` | `yate/editor_view/explorer.py:64` | `explorer-tree.tcss` | same file |
| 6 | `MarkdownDocScreen` | `yate/editor_view/manual.py:179` | `markdown-doc-screen.tcss` | same file |
| 7 | `_OverlayScreen` | `yate/editor_view/modals.py:30` | `overlay-screen.tcss` | same file |
| 8 | `PaletteScreen` | `yate/editor_view/palette.py:81` | `palette-screen.tcss` | same file |
| 9 | `PaneHost` | `yate/editor_view/panes.py:424` | `pane-host.tcss` | same file |
| 10 | `StatusBar` | `yate/editor_view/statusbar.py:57` | `status-bar.tcss` | same file |
| 11 | `TerminalView` | `yate/editor_view/terminal.py:77` | `terminal-view.tcss` | same file |
| 12 | `TerminalPanel` | `yate/editor_view/terminal.py:389` | `terminal-panel.tcss` | same file |

## III. Migration rules (mechanical, block-by-block execution)

For each inline block:

1. **tcss file content** = the original string literal with the **4-space class-body indentation removed**,

   add a comment line at the file head (to track ownership, following the `app.tcss` header comment convention):

   ```css

   /* <ClassName> widget stylesheet (class-scoped DEFAULT_CSS) --

      loaded by editor_view/<module>.py via yate.paths.load_tcss. */

   ```

   Otherwise **byte-for-byte equivalent**: no rule changes, no reordering, no extra blank lines.

2. **py-side replacement**: literal → `DEFAULT_CSS = load_tcss("<name>.tcss")`;

   add `from yate.paths import load_tcss` to the import section group (alphabetical order);

   if the class originally had a `#:` explanatory comment (e.g. screensaver.py:98-101 form), keep it and rewrite it to

   point to the resource file; if not, do not add one.

3. Importing `yate.paths` is an L0 downward dependency; R3/R4 are unaffected.

## IV. Documentation sync (R9 line-number references)

In the R9 entry of `.trae/rules/architecture-boundaries.md`,

the `DEFAULT_CSS` at `editor_view/statusbar.py:57` using the class selector `StatusBar`"

changed to point to the new resource and summarize the convention:

> where `#statusbar` is just a widget id (its style is self-contained by the component:

> `yate/resources/status-bar.tcss` — component `DEFAULT_CSS` are all bundled tcss resources,

> loaded via `yate.paths.load_tcss`, issue IKJHPH; the class selector `StatusBar` remains unchanged),

> the remaining ids are all directly referenced by the shell CSS

(keep the rest of the entry text unchanged; line-number references no longer drift from this plan onward.)

## V. New tests

None (plan-c lands the AST guard; the existing `tests/test_explorer.py:370-379` substring assertion

must still be fully green after this plan completes — it is the equivalence regression for this migration).

## VI. Acceptance commands (run at worktree root)

```powershell

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

.venv\Scripts\python.exe -m pytest tests/ -q

.venv\Scripts\python.exe -c "from yate.editor_view.panes import PaneHost; from yate.editor_view.statusbar import StatusBar; from yate.editor_view.commandline import PromptBar; print(all(t in s for t in ('PaneHost',)) or PaneHost.DEFAULT_CSS.index('PaneHost'), StatusBar.DEFAULT_CSS.index('StatusBar') >= 0, PromptBar.DEFAULT_CSS.index('CommandInput') >= 0)"

```

- pyright zero diagnostics, pytest all green (exit 0);
- probe verifies that the style text loaded by the three heaviest dependency-scope classes still contains their own rules;
- full-repo check shows no leftovers: `DEFAULT_CSS = """` literals under `yate/editor_view/` should be 0

  (plan-c's guard case solidifies this into a permanent assertion).

## VII. Commit

`refactor(view): externalize widget DEFAULT_CSS to bundled tcss resources`
