# UI Aesthetics Refinement Design (issue IKINF3)



- Branch: `enh/ui-refine` (worktree: `../yate-ui-refine-wt/`, based on `master@479f192`)

- Issue: gitee `jermaine/yate#IKINF3` "ENH - Aesthetics Refinement"

- Date: 2026-09-27

- Status: ✅ Implemented (delivered on 2026-09-27, branch `enh/ui-refine`; review and fix records see [2026-09-27-ui-refine.md](../reviews/2026-09-27-ui-refine.md); status header backfilled per reality on 2026-10-01)



## 1. Requirements and Goals



Three points from the original issue:



1. The explorer folder expand/collapse is currently indicated by arrows (`▶`/`▼`); expected to be changed to the nerd icons shown in the screenshot;

2. The scrollbar is too thick and ugly;

3. Adjust some appearance to make the whole look more modern.



Target effect (issue screenshot): each row of the file tree is presented as "nerd folder/file-type icon + name", **no arrow column**, and the folder open/close state is expressed by the icon itself (`` closed ↔ `` open);

Indentation relies on whitespace/guide lines; overall thin lines, low saturation.



## 2. Confirmed Visual Decisions



| Decision point | Conclusion |
|---|---|
| Expand indicator | **Folder icon only**: hide the Textual Tree toggle arrow, dynamically switch ``/`` |
| Scrollbar | **1-cell thin bar**: global `scrollbar-size-vertical: 1` + existing theme-muted color |
| modern scope | **Conservative tweaks**: dividers/borders desaturated and thinned, tree guides dimmed; layout structure unchanged |



Interaction safety basis (verified against Textual source `_tree.py::_on_click`): after the toggle glyph is hidden, a single click on the directory label row still triggers `NodeSelected`, and `ExplorerTree.on_tree_node_selected` calls `toggle()` on the directory — the mouse single-click expand capability is preserved; the keyboard `l`/Enter/space paths are unchanged.



## 3. Current State and Gaps



| # | Current state | Gap | Change location |
|---|---|---|---|
| S1 | `Tree` uses class attributes `ICON_NODE="▶ "`/`ICON_NODE_EXPANDED="▼ "` to draw arrows; `_label()` only renders once when the node is built, so the folder icon stays in the collapsed state after expansion | Arrows are not nerd icons; the open/close state icon does not switch | `yate/editor_view/explorer.py` |
| S2 | Textual `Widget` DEFAULT_CSS hardcodes `scrollbar-size-vertical: 2`; the editor/explorer scrollbar colors have already been theme-muted (`apply_scrollbar_theme`, `Editor._apply_theme`), but the width is still 2 cells | Too thick | `yate/app.py` (App CSS) |
| S3a | explorer right border `tall $primary 20%` (mauve tone) | Colored border is not neutral/understated enough | `yate/editor_view/explorer.py` |
| S3b | split-pane divider `heavy $primary 60%` (`█` solid block character) | Blocky thick line | `yate/editor_view/panes.py` |
| S3c | tree indentation guide uses Textual default `$surface-lighten-2` | Too bright, inconsistent with the low-saturation goal | `yate/editor_view/explorer.py` |



## 4. Architecture Compliance



All changes fall within **L2 `editor_view/*` (component self-contained behavior and default styles) + L4 `app.py` (App-level CSS)**, with no new cross-layer dependencies, no added Protocol/`TYPE_CHECKING`, no touching of the key-dispatch path (R10 unaffected), and no changes to `Editor` (no new cross-collaborator operations needed).



```

L4 app.py            ── S2: App CSS 一条规则（全局滚动条宽度）

L2 editor_view/

  explorer.py        ── S1: 图标开关 + 动态 relabel；S3a/S3c: DEFAULT_CSS 微调

  panes.py           ── S3b: 分割线 DEFAULT_CSS 微调

  icons.py           ── 不改（FOLDER/FOLDER_OPEN 已存在）

```



Dependency direction unchanged; `icons.py` is already an L2-cohesive glyph registry (extensibility: adding a new file type only requires editing one table).



## 5. Design Details



### S1 Change expand indicator to "folder icon only" (explorer.py)



Leveraging the fact that `Tree.render_label` reads the `self.ICON_NODE / ICON_NODE_EXPANDED` class attributes, overriding them as empty strings on `ExplorerTree` hides the arrow column (`Text.assemble(("", style), label)` is valid; width calculation goes through `get_label_width` → `render_label`, so the zero-width prefix has no side effects):



```python

class ExplorerTree(Tree[NodeData]):

    #: icon-only 展开/折叠指示：状态由文件夹开/闭图标表达（issue IKINF3）

    ICON_NODE = ""

    ICON_NODE_EXPANDED = ""

```



Dynamic icons: labels are uniformly produced by `_label(path, is_dir, expanded)` (single source of truth), kept in sync at three call sites:



```python

def _relabel(self, node: TreeNode[NodeData]) -> None:

    """Rebuild a node's label so the folder icon matches its expansion state."""

    path = node.data

    if isinstance(path, Path):

        node.set_label(self._label(path, node.allow_expand, node.is_expanded))

```



| Call site | Change |
|---|---|
| `refresh_tree()` | Root label keeps `_label(root_path, True, True)`; when `_load_children(..., expanded)` builds child labels, pass the real open/close state based on `entry.path in expanded` (eliminating the brief collapsed icon flash after rebuild) |
| `on_tree_node_expanded` | After lazy loading, append `self._relabel(event.node)` |
| `on_tree_node_collapsed` | Append `self._relabel(event.node)` |



Robustness: `_relabel` is safe for placeholder nodes (`data is None`) and file nodes (`allow_expand=False`, no toggle prefix); `set_label` does not change `cell_len` (``/`` are both 1 cell), so no layout jitter is introduced. The mouse/keyboard toggle path (meta `toggle`, `NodeSelected` → `toggle()`) is unaffected by the zero-width prefix.



Label lifecycle:



```mermaid

sequenceDiagram

    participant U as 用户 (l/Enter/单击/空格)

    participant T as ExplorerTree (Tree)

    participant E as 事件处理 (on_tree_node_*)

    participant L as _label/_relabel

    U->>T: 展开或折叠目录节点

    T->>T: toggle() → is_expanded 翻转

    T->>E: NodeExpanded / NodeCollapsed

    E->>E: 惰性加载子项（仅首次展开）

    E->>L: _relabel(node)

    L->>L: _label(path, allow_expand, is_expanded)

    L->>T: node.set_label(...)  闭合 ↔ 打开

    T->>U: 重绘该行（宽度不变，无布局抖动）

```



### S2 Global 1-cell scrollbar (app.py CSS)



Textual CSS specificity rule: App CSS and the `Widget{...}` rule in `Widget` DEFAULT_CSS have the same specificity (type selector 0,0,1); App CSS comes later in source order → wins; the other derived classes' DEFAULT_CSS do not set `scrollbar-size-*` (verified against `_tree.py`, etc.). App CSS appends:



```css

Widget {

    scrollbar-size-vertical: 1;

}

```



Coverage: editor view, explorer, terminal dock, manual/palette/modal — all scrollable objects. Colors unchanged (editor and explorer already theme-muted via `apply_scrollbar_theme` / `Editor._apply_theme`; overlay uses the `$scrollbar-*` generated by the Textual theme bridge).



### S3 Conservative tweaks



| Location | Current | New |
|---|---|---|
| `explorer.py` DEFAULT_CSS | `border-right: tall $primary 20%` | `border-right: tall $foreground 12%` (neutral, theme-following) |
| `panes.py` `.pane-sep-h/-v` | `heavy $primary 60%` (blocky) | `tall $foreground 25%` (thin line) |
| `explorer.py` DEFAULT_CSS | No guides override | Add `& > .tree--guides { color: $foreground 15%; }` (including focus-state dimming sync; see risk R-2) |



`$foreground` comes from the theme bridge (`to_textual_theme` already maps `foreground=t.fg`); all 8 built-in themes + custom themes adapt automatically, valid in both light and dark modes.



## 6. Implementation Steps



Unified interpreter: `.venv/Scripts/python.exe` (main repo venv; worktree has no separate venv; commands are run in the worktree root directory).



| Step | Input | Output | Acceptance criteria | Size |
|---|---|---|---|---|
| P1 | This document §S1 | `explorer.py`: `ICON_NODE*` override, `_relabel`, three call-site wiring | `pyright` zero diagnostics; no arrow glyphs in the tree; open/close icons correct after expand/collapse/`refresh_tree` | S |
| P2 | P1 | `tests/test_explorer_ui.py` (pilot-driven: expand → assert label contains `FOLDER_OPEN` codepoint; collapse → `FOLDER`; assert `ExplorerTree` rendered row does not contain `\uf054`/`\uf078`) | `pytest tests/test_explorer_ui.py -q` green | S |
| P3 | This document §S2 | `app.py` CSS appends `Widget { scrollbar-size-vertical: 1; }` | pilot asserts `EditorView`/`ExplorerTree`'s `styles.scrollbar_size_vertical == 1` | XS |
| P4 | This document §S3 | `explorer.py` / `panes.py` DEFAULT_CSS three tweaks | `pyright` zero diagnostics; screenshot smoke: divider is a thin line, border is low-saturation | XS |
| P5 | P1–P4 | Full gate + visual smoke | `python -m pyright yate/ tests/ tools/` zero diagnostics; `python -m pytest tests/ -q` all green; `textual-pilot-smoke` produces images to verify the three effects | M |
| P6 | P5 | Append a Changed entry to `yate/resources/changelog.en.md` (if no Unreleased section exists, follow current convention); commit per `git-commit-message.md` with `feat(ui): ...` | Commit message compliant | XS |



Note: For P2, if `tests/` already has an explorer pilot test file, merge into it rather than creating a duplicate; P6's changelog follows the actual file structure.



## 7. Testing and Overall Flow



```mermaid

flowchart LR

    A[P1 explorer 图标化] --> B[P2 pilot 单测]

    C[P3 全局细滚动条] --> D[P4 样式微调]

    A --> D

    B --> E[P5 全量门禁 pyright + pytest + 视觉冒烟]

    D --> E

    E --> F[P6 changelog + 提交]

```



Acceptance baseline (closing each of the three issue points):



1. No `▶`/`▼` at the start of explorer rows; expanded directories show ``, collapsed show ``, file rows still carry a type nerd icon;

2. All scrollbars are 1 cell wide and their color is theme-muted;

3. Dividers/borders are neutral thin lines, harmonious under both light and dark themes.



## 8. Risks and Rollback



| # | Risk | Mitigation | Rollback |
|---|---|---|---|
| R-1 | App CSS `Widget` rule overridden by some derived class DEFAULT_CSS | Verified core widgets have no `scrollbar-size` declaration; P3 uses a pilot assertion as a safety net | Deleting the single CSS rule rolls back |
| R-2 | `tree--guides` component class override in subclass DEFAULT_CSS may not take effect (component style specificity) | P5 screenshot check; if ineffective, delete the entry (purely decorative, non-blocking) | Delete entry |
| R-3 | After hiding arrows, users lose the "expandable" visual hint | The directory icon ``/`` itself is the state hint (consistent with the issue screenshot); single click/`l`/Enter/space all expand | Restore `ICON_NODE*` to chevron glyphs (2 lines) |
| R-4 | `_relabel` and lazy-loading timing | relabel is called after `NodeExpanded` (loading complete); `set_label` only affects a single row | git revert single commit |



## 9. Self-check Checklist (before commit)



- [ ] Dependency direction is downward, no new cross-layer imports (R1–R5)

- [ ] No new `Protocol` / `TYPE_CHECKING` / `Any` / `# type: ignore` (R2/R6)

- [ ] Component behavior is self-contained within `ExplorerTree`/widget DEFAULT_CSS, not flowing back into `Editor`/shell

- [ ] No key-dispatch changes (R10 unaffected); explorer `on_key` fall-through behavior unchanged

- [ ] New styles do not depend on newly added shell widget ids (R9 unaffected)

- [ ] `python -m pyright yate/ tests/ tools/` zero diagnostics

- [ ] `python -m pytest tests/ -q` all green
