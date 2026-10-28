# Hex Enhancement - Overview

> **Branch rename record**: The task branch feat/hex-enh is based on feat/hex-feat @ 25eca92 (renamed and migrated from feat/hex-view-enh on 2026-10-24); the plan directory was renamed from hex-view-enh-plans/ to hex-enh-plans/, and the plan-a file was renamed from hex-view-enh-fix-plan-a.md to hex-enh-fix-plan-a.md.

## Goals

On top of the read-only browsing (IKQ2D5) of feat/hex-view, enhance according to the 4 issues specified in the issue:

1. **Scrollbar style inconsistent with theme (visual defect, IKINF3)**: The HexView scrollbar uses Textual's default bright purple, and is expected to be visually identical to the explorer scrollbar (slim thumb + theme palette);

2. **Hex content lacks categorized coloring (readability)**: Referring to rust hexyl byte categorization coloring—offset address one color; null(0x00) dim gray, ASCII printable(0x21-0x7E) blue, ASCII whitespace(0x09-0x0D,0x20) green, ASCII other(0x01-0x08,0x0E-0x1F,0x7F) purple, non-ASCII(0x80-0xFF) olive yellow; map to existing theme tokens, do not hardcode RGB; **Hard constraint**: The view format layout remains unchanged (xxd layout, column width, text content, and existing test assertions preserved as-is);

3. **Jump to specified address (interaction)**: Provide a "jump to specified offset" operation, supporting 0x-prefixed hexadecimal and decimal; after jumping, the viewport/cursor is positioned at the target line;

4. **Edit/replace hex values (feature extension)**: After locating a byte, edit/replace its value (hex keystroke input, ASCII column reflects synchronously), persist and write back to file; need to clarify the relationship with the EditorSession text session, file concurrency protection, and undo path.

**Additional deliverable**: Add architecture rule R15—all scrollable components (including scroll containers inside modal/overlay Screens) must be consistent with the theme, with an architecture guard test.

## Non-goals

- **Do not change the view format layout**: The xxd layout (`{offset:08x}:` + 2 groups of 8-byte hex (no space within group, 2 spaces between groups) + 2 spaces + 16-character ASCII column) remains unchanged;

- **Do not add new theme tokens**: Reuse the existing `Theme` dataclass's `fg_muted` / `fg_dim` / `accent` / `green` / `accent2` / `yellow`;

- **Do not change `hex-view.tcss`**: Background / foreground go through the Textual theme variable bridge (`$surface` / `$foreground`), automatically following the theme;

- **Do not change the textual assertions of existing tests**: The exact text assertions such as `_FULL_LINE_TEXT` in `test_hex_view.py` must be preserved as-is (the coloring change only affects `Segment` style, not `.text`);

- **Do not add documentation**: The hex view has not yet been included in `yate/resources/manual.*.md` / `yate/docs/*.md` (actual grep only hit `manual.en.md:703`'s mention of "Binary and large (> 2 MB) files are skipped", with no standalone section); per the bilingual synchronization hard constraint in doc-conventions §3, if this task adds a manual section it must be bilingual-synchronized, but the issue does not require documentation enhancement, so it is registered as "not included, not added in this task", left for a later documentation effort;

- **Large file segmented loading**: Left for a later feature; this task maintains the 100MB one-time read limit.

## Sub-plan Index

| Sub-plan | Topic | Wave |

|---|---|---|

| [hex-enh-fix-plan-a.md](hex-enh-fix-plan-a.md) | Scrollbar wiring + hexyl categorized coloring + R15 rule and guard + tests | wave-1 |

| [hex-enh-goto-plan-b.md](hex-enh-goto-plan-b.md) | Jump-to-address feature + tests + smoke scenario expansion | wave-2 |

| [hex-enh-edit-plan-c.md](hex-enh-edit-plan-c.md) | hex edit/replace + write-back + undo + conflict protection + tests + smoke scenario expansion | wave-3 |

## Execution Wave Table

```

wave-1: plan_a  (滚动条接线 + hexyl 分类着色 + R15 规则与守卫 + 测试)

   |

   v

wave-2: plan_b  (跳转地址功能 + 测试 + 冒烟场景扩展)

   |

   v

wave-3: plan_c  (hex 编辑/替换 + 写回 + 撤销 + 冲突保护 + 测试 + 冒烟场景扩展)

   |

   v

收尾波次: 全量门禁（pyright / pytest -n auto / 架构测试 / 覆盖率 --cov-fail-under=75 / 冒烟 tools.smoke_test run --jobs 4）

```

Serial between waves: Only after all sub-plans of the previous wave pass acceptance (acceptance command exit code 0) is the next wave allowed to proceed.

## Dependency Graph

```mermaid

flowchart TD

    A[plan_a: 滚动条接线 + 分类着色 + R15] --> B[plan_b: 跳转地址]

    A --> C[plan_c: hex 编辑/替换]

    B --> C

    C --> D[收尾波次: 全量门禁]

```

## Key Facts Checklist (Investigation Evidence)

### Issues 1-2 (fix scope, investigation completed)

- **Root cause**: `yate/editor_view/hexview.py`'s `on_mount` (L78-82) only calls `theme.attach(self, self._on_theme_changed)`, and `_on_theme_changed` (L88-90) only calls `self.refresh()`; it does **not call** `apply_slim_scrollbars` / `apply_scrollbar_theme`. The other 7 scrollable components under editor_view are all wired (editor.py:193/204, explorer.py:247/279, diff_pane.py:254/266, manual.py:232/242, modals.py:36/46, find_replace.py:89/99, palette.py:128/138).

- **The two functions are in** `yate/editor_view/scrollbars.py`: `apply_slim_scrollbars` (L94) / `apply_scrollbar_theme` (L114, track transparent, thumb=t.border, hover=fg_dim, active=accent).

- **render_line** (L92-106) returns a single `Segment(line)` with the default foreground color for the whole line; `_format_hex` (L108-116) / `_format_ascii` (L118-121) produce plain text. After the coloring change, `Strip.text` can still be asserted exactly (existing test assertions such as `_FULL_LINE_TEXT` in test_hex_view.py must pass as-is).

- **hexyl categorization** (rust hexyl src/color.rs default): offset=Fixed(242) gray, null=Fixed(240) dark gray, printable=blue #5F87D7, whitespace=green #00AF5F, ascii_other=purple #AF5F87, non_ascii=olive yellow #AF8700. Recommended mapping (the old plan-f has argued and adopted): offset→`fg_muted`, null→`fg_dim`, printable→`accent`, whitespace→`green`, ascii_other→`accent2`, non_ascii→`yellow` (existing Theme dataclass tokens, yate/editor_view/themes.py L66-121). The ASCII column `.` follows the original byte category color. Inter-group separators / end-of-line padding spaces use the default foreground.

- **hexyl categorization boundaries** (verified in old plan-f): whitespace=0x09-0x0D+0x20, printable=0x21-0x7E, other=0x01-0x08+0x0E-0x1F+0x7F.

- **R15 guard test design** (the old plan has argued and adopted AST dynamic scanning): `tests/test_architecture.py` adds `test_scrollable_widgets_apply_theme_scrollbar_pair`—AST scans `yate/editor_view/*.py`; if a module defines a class whose base class hits `SCROLLABLE_BASES` (ScrollView/VerticalScroll/HorizontalScroll/ScrollableContainer/Tree/RichLog/ListView), that module must contain both `apply_slim_scrollbars(` and `apply_scrollbar_theme(` calls (AST Call scanning); the exemption set `SCROLLBAR_EXEMPT` is initially empty. Sync `.trae/rules/architecture-boundaries.md` (add R15 after R14, §2 L2 line, §5 self-check list, §6 36→37 count and add a table row).

### Issues 3-4 (new features, investigation conclusions)

- **HexView is** `ScrollView` + `HexScreen(ModalScreen[None])` (hexview.py L47/L123); the module docstring declares "presentation-only: never touches the filesystem"—**editing and disk writing must go through L3 flow-layer callback injection, and HexView itself must not touch the filesystem** (R3).

- **yate/flows/overlay_flows.py** holds `open_hex_view` / `toggle_hex_view` (R11 has registered the `yate.editor_view.hexview` import); OverlayFlows injects `push_screen` / `pop_screen` / `current_screen` / `message` / `mounted`.

- **HexScreen is a modal**—the main screen command line is unreachable; the address input for issue 3 must be implemented inside HexScreen/HexView (Textual Input or custom key capture, referring to existing input precedents in yate such as the prompt bar / Input usage in modals.py—find_replace.py:180-181 / manual.py:402 / palette.py:552 all have Input usage).

- **File write-back**: Same-length overwrite `open(path, "r+b")` + seek + write; record mtime/size via stat at load time, re-check before writing to prevent overwriting external modifications (TOCTOU protection); conflict strategy with EditorSession: `session.is_open(path)` (session.py:85-91) can check "same path already open"—conservative rejection + message prompt is the default candidate (if the same path is already open in the text editor and the buffer is dirty, reject hex editing to prevent data races).

- **Undo**: Edit overlay (in-memory byte mapping) + undo stack; keybinding design refers to mainstream hex editors—move hjkl/arrow keys, Enter or e to enter edit, hex digit keystroke for nibble, u to undo, w to write to disk.

- **Smoke scenarios**: `tools/smoke_test/scenarios/hexview.py` already exists (108 lines), new features need to expand scenarios.

- **Manual**: The hex view has not yet been independently included in `yate/resources/manual.*.md` / `yate/docs/*.md` (only `manual.en.md:703` mentions "Binary and large (> 2 MB) files are skipped"); per the bilingual synchronization hard constraint in doc-conventions §3, this task does not add documentation (registered reason: the issue does not require documentation enhancement, left for a later documentation effort).

### Architecture Boundary Annotations

- **R3**: `hexview.py` does not import `yate.editor` / `yate.app` (maintain status quo);

- **R10**: After consuming a key, `event.stop()`; unrecognized keys fall-through (maintain status quo; in edit mode, consuming keys like digits/hjkl is expected, and the consumption scope must be documented);

- **R11**: `flows/overlay_flows.py` has registered `yate.editor_view.hexview` (`test_architecture.py:239`); the new edit/jump features do not introduce new editor_view import-surface changes;

- **R13**: The `HexView` component manages its own theme—subscribes to `theme.subscribe` to color itself (`_apply_theme` calls `apply_scrollbar_theme` + `refresh`), L3/L4 do not paint on its behalf;

- **R15 (new)**: All scrollable components must call `apply_slim_scrollbars` + `apply_scrollbar_theme`;

- **R12**: Logging goes through `tracing.get_logger(__name__)` (maintain status quo);

- **R14**: Extension parts sub-packaging (not involved in this task);

- **File size threshold**: `hexview.py` is currently only 140 lines; after adding features (jump + edit), if it exceeds 800 lines it must be split or an exemption registered (written into the plan).

## [Execution][Review] Iteration Log Section

- 2026-10-24 main agent investigation: verified the root cause of issues 1-2 (hexview.py L78-90 does not call scrollbar wiring functions), and the wiring facts of issues 3-4 (OverlayFlows holds full-screen capability, session.is_open can check same-path open); verified that the investigation conclusions of the old plan-f (scrollbar wiring + categorized coloring + R15 guard) are reusable; confirmed that the hex view has not yet been independently included in the manual (registered reason for not adding documentation).

- 2026-10-24 plan-b design completed: jump-to-address feature (Input box + address parsing + view positioning), plan written to disk as hex-enh-goto-plan-b.md.

- 2026-10-24 plan-c design completed: hex edit / replace + write-back + undo + conflict protection, plan written to disk as hex-enh-edit-plan-c.md.

- 2026-10-24 plan_a execution completed: scrollbar wiring + byte categorized coloring + R15 rule and guard, 37 test cases all green.

- 2026-10-24 plan_b execution completed: jump-to-address feature (parse_hex_address pure function + goto embedded Input + scroll_to_line + OverlayFlows message callback injection), test_hex_view.py 17 test cases all green, pyright zero diagnostics, smoke hex_view_goto_address 8/8 checks passed.

- 2026-10-24 plan_c execution completed: hex editing (e to enter edit mode / escape to exit, in edit mode e to keystroke nibble 0xE + two-stroke nibble writes one byte + cursor movement) + undo (limit 1000) + write-back callback injection (HexScreen.write_bytes, conflict / TOCTOU gate resides in OverlayFlows._write_hex_bytes, same-length r+b overwrite) + read-only boundary (os.access → write_bytes=None), test_hex_view.py 26 test cases all green, pyright zero diagnostics, smoke hex_view_edit_and_save 9/9 checks passed.

- 2026-10-24 review iteration: fixed W-1 save fingerprint backfill / W-2 keybinding documentation alignment / W-3 supplemented write-disk and edit routing unit tests (+13 cases: hexview.py coverage 81%→96%, overlay_flows.py 83%→89%); S-1/S-2/S-4 registered as todos.

- 2026-10-24 re-review passed: W-1/W-2/W-3 determined item-by-item as resolved with effective regression locks, fixes introduced no new CRITICAL/WARNING; N-1 (stat fallback after write) registered as a non-blocking suggestion.

- 2026-10-24 final gate (main agent actual test, worktree venv, CI parallel scope): pyright yate/ tests/ tools/ pack/ zero diagnostics; pytest tests/ -q -n auto 2991 passed / 9 skipped; pytest tests/test_architecture.py -q 37 passed (including R15 guard); branch coverage 92.03% (threshold 75); tools.smoke_test run --jobs 4 116/116 scenarios, 1396/1396 checks all passed. Registered todos (for later iterations): S-1 delete _format_hex/_format_ascii/cursor_col dead code, S-2 SCROLLABLE_BASES add DataTable/DirectoryTree/OptionList/SelectionList derived base classes, S-4 when :hex opens an active text document, do not inject a writer that would inevitably be rejected, N-1 include post-write stat in a try fallback.
