# UI Visual Polish Design Plan (issue IKINF3)

- Branch: `enh/ui-refine` (worktree: `../yate-ui-refine-wt/`, based on `master@479f192`)
- Issue: gitee `jermaine/yate#IKINF3` "ENH - visual polish"
- Date: 2026-09-27
- Status: 3 visual decisions confirmed (see §2), pending implementation

## 1. Requirements and Goals

The three points from the issue text:

1. Explorer folder expand/collapse is currently indicated by arrows (`▶`/`▼`); the expectation is to switch to the nerd icons shown in the screenshot;
2. The scrollbar is too thick and ugly;
3. Adjust some appearance details to make the whole thing more modern.

Target effect (issue screenshot): each file-tree row rendered as "nerd folder/file-type icon + name",
**no arrow column**, with the folder open/closed state expressed by the icon itself (`` closed ↔ `` open);
indentation via whitespace/guides; overall thin lines, low saturation.

## 2. Confirmed Visual Decisions

| Decision point | Conclusion |
|---|---|
| Expand indicator | **Folder icon only**: hide the Textual Tree toggle arrows, dynamically switch ``/`` |
| Scrollbar | **1-cell thin bar**: global `scrollbar-size-vertical: 1` + existing theme's muted colors |
| Modern scope | **Conservative tweaks**: desaturate and thin the separators/borders, dim tree guides; no layout changes |

Interaction-safety basis (checked against Textual source `_tree.py::_on_click`): after the toggle
glyphs are hidden, a single click on a directory label row still triggers `NodeSelected`, and
`ExplorerTree.on_tree_node_selected` performs `toggle()` on directories —
mouse-click expand capability is preserved; the keyboard `l`/Enter/space paths are unchanged.

## 3. Current State and Gaps

| # | Current state | Gap | Change location |
|---|---|---|---|
| S1 | `Tree` draws arrows using class attributes `ICON_NODE="▶ "`/`ICON_NODE_EXPANDED="▼ "`; `_label()` renders only once at node creation, so after expansion the folder icon stays in the closed state | Arrows are not nerd icons; open/closed icons do not switch | `yate/editor_view/explorer.py` |
| S2 | Textual `Widget` DEFAULT_CSS fixes `scrollbar-size-vertical: 2`; editor/explorer scrollbar colors are already theme-muted (`apply_scrollbar_theme`, `Editor._apply_theme`), but the width is still 2 cells | Too thick | `yate/app.py` (App CSS) |
| S3a | Explorer right border `tall $primary 20%` (mauve tone) | Colored border is not neutral/subtle enough | `yate/editor_view/explorer.py` |
| S3b | Split-pane separators `heavy $primary 60%` (`█` full-block characters) | Chunky thick lines | `yate/editor_view/panes.py` |
| S3c | Tree indent guides use the Textual default `$surface-lighten-2` | Too bright, inconsistent with the low-saturation goal | `yate/editor_view/explorer.py` |

## 4. Architecture Compliance

All changes land in **L2 `editor_view/*` (component self-contained behavior and default styles) + L4 `app.py` (App-level CSS)**,
with no new cross-layer dependencies, no new Protocol/`TYPE_CHECKING`, no touching the key-dispatch path (R10 unaffected),
and no changes to `Editor` (no new cross-collaborator operations needed).

```
L4 app.py            ── S2: one App CSS rule (global scrollbar width)
L2 editor_view/
  explorer.py        ── S1: icon toggle + dynamic relabel; S3a/S3c: DEFAULT_CSS tweaks
  panes.py           ── S3b: separator DEFAULT_CSS tweaks
  icons.py           ── unchanged (FOLDER/FOLDER_OPEN already exist)
```

Dependency direction unchanged; `icons.py` is already an L2-cohesive glyph registry
(extensibility: adding a file type only changes one table).

## 5. Design Details

### S1 Expand indicator becomes "folder icon only" (explorer.py)

Exploiting the fact that `Tree.render_label` reads the `self.ICON_NODE / ICON_NODE_EXPANDED`
class attributes, overriding them with empty strings on `ExplorerTree` hides the arrow column
(`Text.assemble(("", style), label)` is legal; width computation goes through
`get_label_width` → `render_label`, and a zero-width prefix has no side effects):

```python
class ExplorerTree(Tree[NodeData]):
    #: icon-only expand/collapse indicator: state is expressed by the folder open/closed icons (issue IKINF3)
    ICON_NODE = ""
    ICON_NODE_EXPANDED = ""
```

Dynamic icons: labels are uniformly produced by `_label(path, is_dir, expanded)` (single source
of truth), with three call sites kept in sync:

```python
def _relabel(self, node: TreeNode[NodeData]) -> None:
    """Rebuild a node's label so the folder icon matches its expansion state."""
    path = node.data
    if isinstance(path, Path):
        node.set_label(self._label(path, node.allow_expand, node.is_expanded))
```

| Call site | Change |
|---|---|
| `refresh_tree()` | Root label keeps `_label(root_path, True, True)`; when `_load_children(..., expanded)` builds child labels, pass the real open/closed state based on `entry.path in expanded` (eliminates the closed icon flashing after rebuilds) |
| `on_tree_node_expanded` | Append `self._relabel(event.node)` after lazy loading |
| `on_tree_node_collapsed` | Append `self._relabel(event.node)` |

Robustness: `_relabel` is safe for placeholder nodes (`data is None`) and file nodes
(`allow_expand=False`, no toggle prefix); `set_label` does not change `cell_len`
(both ``/`` are 1 cell), so no layout jitter is introduced. Mouse/keyboard toggle paths
(meta `toggle`, `NodeSelected` → `toggle()`) are unaffected by the zero-width prefix.

Label lifecycle:

```mermaid
sequenceDiagram
    participant U as User (l/Enter/click/space)
    participant T as ExplorerTree (Tree)
    participant E as Event handlers (on_tree_node_*)
    participant L as _label/_relabel
    U->>T: expand or collapse a directory node
    T->>T: toggle() → is_expanded flips
    T->>E: NodeExpanded / NodeCollapsed
    E->>E: lazily load children (only on first expand)
    E->>L: _relabel(node)
    L->>L: _label(path, allow_expand, is_expanded)
    L->>T: node.set_label(...)  closed ↔ open
    T->>U: redraw that row (width unchanged, no layout jitter)
```

### S2 Global 1-cell scrollbar (app.py CSS)

Textual CSS specificity rules: the App CSS `Widget{...}` rule has the same specificity as the
`Widget` DEFAULT_CSS (type selector 0,0,1), and App CSS comes later in source order → it wins;
no other derived-class DEFAULT_CSS sets `scrollbar-size-*` (verified against `_tree.py` etc.).
Append to App CSS:

```css
Widget {
    scrollbar-size-vertical: 1;
}
```

Coverage: all scrollable widgets — editor view, explorer, terminal dock, manual/palette/modals, etc.
Colors unchanged (editor and explorer are already theme-muted by `apply_scrollbar_theme` /
`Editor._apply_theme`; overlays use `$scrollbar-*` generated by the Textual theme bridge).

### S3 Conservative tweaks

| Location | Current value | New value |
|---|---|---|
| `explorer.py` DEFAULT_CSS | `border-right: tall $primary 20%` | `border-right: tall $foreground 12%` (neutral, theme-following) |
| `panes.py` `.pane-sep-h/-v` | `heavy $primary 60%` (blocky) | `tall $foreground 25%` (thin line) |
| `explorer.py` DEFAULT_CSS | No guides override | Add `& > .tree--guides { color: $foreground 15%; }` (dims the focus state in sync too, see risk R-2) |

`$foreground` comes from the theme bridge (`to_textual_theme` already maps `foreground=t.fg`);
all 8 built-in themes plus custom themes adapt automatically, in both light and dark modes.

## 6. Implementation Steps

Unified interpreter: `.venv/Scripts/python.exe` (main repo venv; the worktree has no separate
venv; commands run from the worktree root).

| Step | Input | Output | Acceptance criteria | Size |
|---|---|---|---|---|
| P1 | This doc §S1 | `explorer.py`: `ICON_NODE*` overrides, `_relabel`, wiring of the three call sites | `pyright` zero diagnostics; no arrow glyphs in the tree; open/closed icons correct after expand/collapse/`refresh_tree` | S |
| P2 | P1 | `tests/test_explorer_ui.py` (pilot-driven: expand → assert label contains the `FOLDER_OPEN` codepoint; collapse → `FOLDER`; assert `ExplorerTree` rendered rows do not contain `\uf054`/`\uf078`) | `pytest tests/test_explorer_ui.py -q` green | S |
| P3 | This doc §S2 | Append `Widget { scrollbar-size-vertical: 1; }` to `app.py` CSS | pilot asserts `EditorView`/`ExplorerTree` `styles.scrollbar_size_vertical == 1` | XS |
| P4 | This doc §S3 | Three DEFAULT_CSS tweaks in `explorer.py` / `panes.py` | `pyright` zero diagnostics; screenshot smoke: separators are thin lines, borders low-saturation | XS |
| P5 | P1–P4 | Full gate + visual smoke | `python -m pyright yate/ tests/ tools/` zero diagnostics; `python -m pytest tests/ -q` all green; `textual-pilot-smoke` screenshot verifies the three effects | M |
| P6 | P5 | Append a Changed entry to `yate/resources/changelog.en.md` (if there is no Unreleased section, handle per current convention); commit as `feat(ui): ...` per `git-commit-message.md` | Commit message compliant | XS |

Note: for P2, if `tests/` already contains an explorer pilot test file, merge into it rather
than creating a duplicate; P6's changelog follows the actual file layout.

## 7. Tests and Overall Flow

```mermaid
flowchart LR
    A[P1 explorer iconization] --> B[P2 pilot unit tests]
    C[P3 global thin scrollbar] --> D[P4 style tweaks]
    A --> D
    B --> E[P5 full gate pyright + pytest + visual smoke]
    D --> E
    E --> F[P6 changelog + commit]
```

Acceptance baseline (closing each of the issue's three points item by item):

1. No `▶`/`▼` at the start of explorer rows; expanded directories show `` and collapsed show ``, file rows still carry type nerd icons;
2. All scrollbars 1 cell wide with theme-muted colors;
3. Separators/borders are neutral thin lines, harmonious in both light and dark themes.

## 8. Risks and Rollback

| # | Risk | Mitigation | Rollback |
|---|---|---|---|
| R-1 | The App CSS `Widget` rule gets out-specified by some derived class's DEFAULT_CSS | Verified core widgets declare no `scrollbar-size`; P3 pilot assertions as a backstop | Delete the single CSS rule to roll back |
| R-2 | The `tree--guides` component-class override in a subclass's DEFAULT_CSS may not take effect (component style specificity) | P5 screenshot check; if ineffective, delete the entry (purely decorative, non-blocking) | Delete the entry |
| R-3 | After hiding arrows, users lose the "expandable" visual affordance | The directory icons ``/`` themselves convey state (consistent with the issue screenshot); click/`l`/Enter/space all expand | Restore `ICON_NODE*` to chevron glyphs (2 lines) |
| R-4 | `_relabel` vs lazy-load timing | relabel is called after `NodeExpanded` (loading complete); `set_label` affects only a single row | git revert single commit |

## 9. Self-Check Checklist (before commit)

- [ ] Dependency direction downward, no new cross-layer imports (R1–R5)
- [ ] No new `Protocol` / `TYPE_CHECKING` / `Any` / `# type: ignore` (R2/R6)
- [ ] Component behavior self-contained within `ExplorerTree`/widget DEFAULT_CSS, not leaked back into `Editor`/shell
- [ ] No key-dispatch changes (R10 unaffected); explorer `on_key` fall-through behavior unchanged
- [ ] New styles do not depend on shell-added widget ids (R9 unaffected)
- [ ] `python -m pyright yate/ tests/ tools/` zero diagnostics
- [ ] `python -m pytest tests/ -q` all green
