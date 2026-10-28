# Hex View - Plan B: HexView Widget + HexScreen

## Goal

Implement the presentation layer for hex view:

1. `HexView` widget (L2): an `xxd`-style read-only hexadecimal view; each line = offset + hex bytes + ASCII echo;

2. `HexScreen` (L2): a full-screen overlay hosting HexView, following the ModalScreen pattern of `OverlayScreen` (`yate/editor_view/modals.py:58`).

## Non-Goals

- Segmented loading for large files (deferred as a later feature);

- Editing functionality within hex view (read-only view).

## Input

- `yate/editor_view/diffview.py` + `yate/editor_view/diff_pane.py` (precedent: the split pattern of DiffScreen + DiffPane);

- `yate/editor_view/modals.py:58` (OverlayScreen precedent: ModalScreen shape);

- `yate/editor_view/theme.py:120-133` (`ThemeListener = Callable[[], None]`, `Unsubscribe = Callable[[], None]`, `subscribe(listener: ThemeListener) -> Unsubscribe`);

- `yate/editor_view/diff_pane.py:294` / `yate/editor_view/manual.py:270` / `yate/editor_view/completion.py:192` (`render_line(self, y: int) -> Strip` precedent);

- `yate/editor_view/commandline.py:79` / `yate/editor_view/diffview.py:74` (`DEFAULT_CSS = load_tcss("...")` precedent).

## Exclusive File List

- `yate/editor_view/hexview.py` (new: HexView widget + HexScreen + `MAX_HEX_VIEW_SIZE` constant);

- `yate/resources/hex-view.tcss` (new: HexView styles);

- `tests/test_hex_view.py` (new: HexView unit tests).

## Detailed Changes

### 1. Add `yate/editor_view/hexview.py`

**Module responsibility**: HexView widget (pure rendering + scrolling) + HexScreen (ModalScreen overlay) + `MAX_HEX_VIEW_SIZE` constant.

**Key design**:

- `HexView` extends `ScrollView`, rendering the hex dump line by line (16 bytes per line);

- Constructor injects `path: Path` + `data: bytes` (read in one shot, capped at 100MB);

- **Must set `virtual_size`**: ScrollView requires `virtual_size.height = len(data) // 16 + 1` to enable scrolling;

- Theme self-management (R13): subscribe to `theme.subscribe`, apply colors on mount, repaint on broadcast;

- Key consumption (R10): `q` / `Esc` closes the screen, all other keys fall through;

- Logging goes through tracing (R12): `log = tracing.get_logger(__name__)`;

- Do not import `yate.editor` / `yate.app` (R3).

**Core class signatures**:

```python

from __future__ import annotations



from pathlib import Path

from textual.strip import Strip

from textual.widget import ScrollView

from textual.screen import ModalScreen

from textual.compose import ComposeResult



from yate import tracing

from yate.editor_view.theme import ThemeListener, Unsubscribe, subscribe

from yate.paths import load_tcss



log = tracing.get_logger(__name__)



MAX_HEX_VIEW_SIZE: int = 100 * 1024 * 1024  # 100 MB



class HexView(ScrollView, can_focus=True):

    """Read-only hex dump viewer (xxd-style layout).



    Each line renders 16 bytes: offset (8 hex digits + ':') + hex groups

    (2 groups of 8 bytes, no intra-byte spaces, 2 spaces between groups) +

    ASCII column (printable 0x20-0x7e as-is, else '.').

    """



    DEFAULT_CSS = load_tcss("hex-view.tcss")



    def __init__(

        self,

        path: Path,

        data: bytes,

        *,

        id: str | None = None,

    ) -> None:

        super().__init__(id=id)

        self._path = path

        self._data = data

        # ScrollView requires virtual_size to enable scrolling.

        self.virtual_size.height = (len(data) + 15) // 16



    def on_mount(self) -> None:

        """Subscribe to theme broadcasts (R13)."""

        self._unsub: Unsubscribe = subscribe(self._on_theme_changed)



    def on_unmount(self) -> None:

        """Unsubscribe on exit."""

        self._unsub()



    def _on_theme_changed(self) -> None:

        """Repaint on theme broadcast (ThemeListener = Callable[[], None])."""

        self.refresh()



    def render_line(self, y: int) -> Strip:

        """Render one line of hex dump (offset + hex + ASCII)."""

        offset = y * 16

        chunk = self._data[offset : offset + 16]

        if not chunk:

            return Strip.blank(self.size.width)

        # Format: 00000000: 4d5a 9000 0300 0000 0400 0000 ffff 0000  MZ..............

        hex_part = self._format_hex(chunk)

        ascii_part = self._format_ascii(chunk)

        line = f"{offset:08x}: {hex_part}  {ascii_part}"

        return Strip.from_text(line.ljust(self.size.width))



    def _format_hex(self, chunk: bytes) -> str:

        """Format 16 bytes as 2 groups of 8 bytes (xxd-style)."""

        groups = []

        for i in range(0, len(chunk), 8):

            group = chunk[i : i + 8]

            hex_str = "".join(f"{b:02x}" for b in group)

            # Pad to 16 chars if last group is short.

            groups.append(hex_str.ljust(16))

        return "  ".join(groups)



    def _format_ascii(self, chunk: bytes) -> str:

        """Format 16 bytes as ASCII (printable 0x20-0x7e, else '.')."""

        return "".join(chr(b) if 0x20 <= b <= 0x7E else "." for b in chunk)



class HexScreen(ModalScreen[None]):

    """Full-screen overlay hosting a HexView.



    ModalScreen[None] is the precise annotation (guard test_screen_annotations_are_precise).

    """



    def __init__(self, path: Path, data: bytes) -> None:

        super().__init__()

        self._path = path

        self._data = data



    def compose(self) -> ComposeResult:

        yield HexView(self._path, self._data, id="hex-view")



    def on_key(self, event: Key) -> None:

        if event.key in ("q", "escape"):

            self.dismiss(None)

            event.stop()

```

**hex dump format** (16 bytes per line, aligned with `xxd`):

```

00000000: 4d5a 9000 0300 0000 0400 0000 ffff 0000  MZ..............

```

- Offset: 8 hex digits + `:`;

- Hexadecimal: 16 bytes split into 2 groups (8 bytes each), no intra-byte spaces within a group, 2 spaces between groups;

- ASCII column: printable characters (0x20-0x7e) shown as-is, everything else shown as `.`.

### 2. Add `yate/resources/hex-view.tcss`

**Styles**:

```tcss

HexView {

    width: 1fr;

    height: 1fr;

    background: $surface;

    color: $foreground;

}

```

### 3. Add `tests/test_hex_view.py`

**Test cases**:

| Test name | Behavior verified |
|---|---|
| `test_hex_view_renders_offset_hex_ascii` | Given 16 bytes of data, `render_line(0)` outputs the correct format (offset + hex + ASCII) |
| `test_hex_view_handles_partial_last_line` | When data length is not a multiple of 16, the last line is correctly padded with spaces |
| `test_hex_view_ascii_column_replaces_nonprintable` | Non-printable characters (0x00-0x1f, 0x7f-0xff) are shown as `.` |
| `test_hex_view_theme_subscription` | Subscribes to theme on mount, triggers refresh on broadcast |
| `test_hex_screen_dismisses_on_q` | Pressing `q` / `Esc` closes the screen |
| `test_hex_view_virtual_size_matches_line_count` | `virtual_size.height == (len(data) + 15) // 16` |

**Test file exclusivity**: `tests/test_hex_view.py`.

## Output

- `HexView` widget can render the hex dump of arbitrary bytes data;

- `HexScreen` can be pushed as a ModalScreen;

- `MAX_HEX_VIEW_SIZE` constant is defined in this module (OverlayFlows imports it);

- Tests cover both positive and negative paths.

## Acceptance Commands

```powershell

cd D:\Programming\yate-hex-view

.venv\Scripts\python.exe -m pytest tests/test_hex_view.py -q -n auto

.venv\Scripts\python.exe -m pyright yate/editor_view/hexview.py tests/test_hex_view.py

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q

```

Pass criteria:

- pytest exit code 0, all cases pass;

- pyright zero diagnostics;

- No new architecture violations (R3/R13 guards pass).

## Risk List

| Risk | Mitigation |
|---|---|
| HexView rendering performance on large files (100MB ~ 6.25M lines) | Capped at 100MB; ScrollView renders lines lazily, actual visible lines limited by terminal height |
| Theme broadcasts causing frequent repaints | `_on_theme_changed` only calls `self.refresh()`, Textual coalesces same-frame repaints |
| HexScreen swallows unrecognized keys | `on_key` only consumes `q` / `Esc`, everything else falls through (R10) |
| ScrollView not setting virtual_size prevents scrolling | Explicitly set `virtual_size.height` in the constructor |

## Rollback Path

Delete `yate/editor_view/hexview.py` + `yate/resources/hex-view.tcss` + `tests/test_hex_view.py` to roll back.

## Architecture Boundaries Touched

- **R3**: `editor_view/hexview.py` must not import `yate.editor` / `yate.app` (guard: `test_editor_view_does_not_import_upward`);

- **R13**: HexView manages its own theme, subscribes to `theme.subscribe` (guard: `test_no_class_level_scrollbar_renderer_patch` + T2);

- **R9**: HexView's id `#hex-view` is a widget id, not referenced by shell CSS (same precedent as `#statusbar`); styles are self-managed via the component's `DEFAULT_CSS`.

## 【Execute】【Review】Iteration Log Section

- 2026-10-24 Lead agent review revision: added `virtual_size` setting requirement (mandatory for ScrollView);

  `ModalScreen[None]` precise shape (guard `test_screen_annotations_are_precise`);

  `ThemeListener = Callable[[], None]` signature alignment (`theme.py:120`);

  `MAX_HEX_VIEW_SIZE` defined only once in this module (OverlayFlows imports it).
