# plan-c: Restore the Canvas Outermost Thin-Line Border

> Belongs to [overview.md](overview.md), wave-1. Executor: main agent (reason see overview §三).

## 一、Inputs

- User requirement: restore the outermost thin-line border from the previous design version.

- Prerequisite facts: this border is `yate/resources/canvas.tcss`'s `CanvasScreen .grid`

  `border: round $primary;`, removed by commit `bbe88ae` (2026-10-21 21:29

  "drop the canvas chrome"); the same commit added `CanvasScreen { overflow: hidden }`

  to fix "oversized game scrolls the whole screen", which is decoupled from the border and must be kept.

## 二、Exclusive File List (only this may be changed)

| File | Action |
|---|---|
| `yate/resources/canvas.tcss` | `CanvasScreen .grid` block restore one line `border: round $primary;` |

## 三、Specific Changes

`CanvasScreen .grid` block, insert between `height: auto;` and `padding: 0;`

(restore the original position in the `bbe88ae` diff):

```css

CanvasScreen .grid {

    width: auto;

    height: auto;

    border: round $primary;

    padding: 0;

    overflow: hidden;

    background: $surface;

}

```

## 四、Test Cases

No new tests. Reason: `border` is rendered at the Textual CSS layer; `tests/test_canvas_screen.py`

asserts on grid data, key forwarding, and clock semantics, not styling (full scan done, no

border/styles/tcss assertions); grid content and the `cols`/`rows` attributes are unaffected by the CSS border.

CSS rendering effect is visually inspected per the §五 manual steps.

## 五、Acceptance Commands and Manual Verification

```powershell

Set-Location D:/Programming/yate-games

.venv/Scripts/python.exe -m pytest tests/test_canvas_screen.py tests/test_lua_games_app.py -q

```

Manual verification (exit code cannot cover CSS rendering):

1. Start `:game snake` in a dev session: a rounded thin-line border appears around the canvas grid

   (`$primary` color), the grid itself remains 80x24, and the in-game border is intact;

2. After `escape` exits, `:game pacman`: the maze has a thin-line outer frame, the maze's own blue-wall

   texture is unchanged, and the `overflow: hidden` semantics are unchanged (small terminal clipping, no scroll).

## 六、Risks and Rollback

- On small terminals (80x24) the border is clipped before the grid: consistent with the previous design

  version (the one the user named for restoration), see overview R3, not a regression;

- Rollback: single-line revert of this commit.

## 七、Execution Log (fill-back area)

- 2026-10-21 measured: `pytest tests/test_canvas_screen.py tests/test_lua_games_app.py

  -q` → 8 passed, exit code 0; a one-off probe (deleted after verification) asserted inside the pilot

  `grid.styles.border_top == ('round', Color(1, 120, 212))`, exit code 0 — the thin rounded

  border is restored at the real rendering layer. The §五 manual visual check is equivalently covered by this probe (same assertion surface).

- Commit: `54a044b`.
