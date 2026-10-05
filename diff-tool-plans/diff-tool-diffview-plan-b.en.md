# diff-tool-diffview-plan-b（wave-2：L2 DiffScreen / DiffPane）

> **Implementation status**: ✅ Implemented — verified in full on 2026-10-05: documented claims are consistent with code artifacts.

Prerequisite: wave-1 (plan-a) fully accepted — this plan imports data types from `yate.editor_core.diff`.

## Input

- Design decisions D2/D3/D4/D5/D6 (shape, navigation, copy, 3way, save guard).

- Facts F3 (`_OverlayScreen` pattern: esc/q base class), F5 (EditorView's self-held theme / scrollbar injection / on_key stop pattern, editor_view/editor.py:252-311), F8 (alt chord notation).

- `DiffScreen` is a **standalone ModalScreen**, not inheriting from `_OverlayScreen` (the latter binds overlay body/hint shape; this screen reuses its key-binding spirit but differs in structure), directly inheriting `ModalScreen[None]`.

## Exclusive file list

| File | Action |
|---|---|
| `yate/editor_view/diffview.py` | Added |
| `yate/resources/diff-view.tcss` | Added |
| `tests/test_diffview.py` | Added |

## Specific changes

### `yate/editor_view/diffview.py` (added, ~400 lines)

Dependencies: `rich.segment/rich.style`, `textual.*` (ScrollView/ModalScreen/Strip, etc.),
`yate.editor_core.buffer` (TextBuffer/Pos), `yate.editor_core.document.Document`,
`yate.editor_core.diff` (all public symbols of plan-a), `yate.keymaps.registry.KeymapSet`,
`yate.paths.load_tcss`, `yate.editor_view.theme`, `yate.editor_view.scrollbars.apply_slim_scrollbars`,
`yate.logs.tracing` (module-level `log = tracing.get_logger(__name__)`, lazy %, R12).

**Forbidden** to import `yate.editor` / `yate.app` (R3); no new Protocol (R2); no TYPE_CHECKING (R6).

#### Data record (frozen dataclass, not protocol)

```python

@dataclass(frozen=True)

class PaneDiffState:

    """一侧文件的渲染状态，由 DiffScreen 从 L0 结果派生后整体下发。"""

    line_states: tuple[str, ...]      # 每行: "same" | "changed" | "added" | "removed" | "conflict"

    inline: dict[int, tuple[tuple[int, int], ...]]   # 行号 -> 字符高亮区间（仅 replace 型行）

    current_rows: frozenset[int]      # 当前 hunk/region 覆盖的行（加亮）

```

#### `class DiffPane(ScrollView)` (single-pane renderer)

- `can_focus = True`; constructor params: `doc: Document`, `role: str` ("base"/"left"/"right"/"local"/"remote"), `title: str`, `read_only: bool`, `**kwargs` passed through (id assigned by screen).

- Self-held theme (R13, copying F5 pattern): `on_mount` → `apply_slim_scrollbars(self)` (instance injection, no class-level patch) + `self._apply_theme()` + `self._theme_unsubscribe = theme.subscribe(self._apply_theme)`; `on_unmount` unsubscribes. `_apply_theme` only changes own `styles.background/scrollbar_*`.

- Rendering: `@override render_line(y)` — gutter (line number + `+`/`-`/`!` badge) + body; select theme-color background by `PaneDiffState.line_states[y]` (added = green bg / removed = red bg / changed = yellow bg / conflict = highlighted red, same = no bg); characters within `inline[y]` ranges get deepened with `Style(background=...)`; current hunk lines get border color. Font expansion reuses `theme.expand_char` / `theme.char_to_cell`.

- `set_state(state: PaneDiffState)`: replace rendering state wholesale + `refresh()`.

- Keyboard (the enforcement point of R10):

  - **nav mode**: do not define `on_key` to consume — arrow keys go to ScrollView default scrolling, other keys bubble up to screen BINDINGS (single dispatch: the only bubble target is the screen; during modal, `Editor.handle_key` directly returns False, F4).

  - **edit mode** (after screen sets `pane.editing = True`): `on_key` first checks the module-level key table; on hit, executes and `event.stop()` + `event.prevent_default()`; **on miss (including unrecognized key combinations) must fall-through without stop** (self-check list: the historical defect "completion popup swallowing all key presses" is the negative example to avoid); esc exits edit mode and stops.

- Edit key table (module-level function table; prefer functions over classes): `_vsc_edit_keys()` and `_vim_edit_keys()` each return `dict[str, Callable[[DiffPane], None]]`:

  - vsc: `up/down/left/right/home/end/backspace/delete/enter` → `buffer.move_*`/`delete_backward`/`delete_forward`/`insert_newline`; single printable char keys → `buffer.insert_text(ch)`; `ctrl+z` → `buffer.undo()`.

  - vim: normal sub-table `h j k l 0 $ x i a o dd` (`i/a` switch to insert sub-mode, `o` inserts on next line, `dd` uses `delete_lines`); insert sub-table = printable/enter/backspace + `escape` back to normal. Sub-mode state stored in pane instance attribute.

  - Key table selection: `"vim" if keymaps.name == "vim" else "vsc"` (decided by screen when entering edit mode; runtime keymap switching is not hot-swapped — the page header shows the currently active key table).

#### `class DiffScreen(ModalScreen[None])`

- Constructor params: `docs: list[Document]` (2 or 3), `mode: Literal["2way", "3way"]`, `keymaps: KeymapSet`, `labels: list[str]`.

- `DEFAULT_CSS = load_tcss("diff-view.tcss")` (R9: screen's own resource; internal ids `#diff-header` / `#diff-body` / `#diff-hint` are screen-local ids, precedent `#overlay`, **do not modify app.tcss**).

- `compose()`: `Vertical(#diff-screen)` = `Static(#diff-header)` (path + role + modified badge + key hint) + `Horizontal(#diff-body)` (2-3 `DiffPane`s, ids `#diff-pane-0..2`) + `Static(#diff-hint)`.

- State: `self._current: int` (current diff index, -1 = none), `self._regions: list[...]` (2way stores `DiffHunk`, 3way stores `MergeRegion`), `self._dirty: bool` (unsaved-close guard), `self._editing: bool`.

- `_recompute()`: read each side's `doc.buffer.lines` → `diff_lines` / `diff3_regions` → derive each `PaneDiffState` → `pane.set_state` → `_update_header()`. A single side with > `_MAX_LINES = 20000` lines is rejected by the caller before construction (this module exports a constant for plan-c to validate); no secondary defense inside the screen.

- BINDINGS (screen-level, non-priority — only invoked when the focused pane does not consume):

| Key | action | Behavior |
|---|---|---|
| `alt+up` / `ctrl+up` | `diff_prev` | `_current` steps -1 (clamp 0, bottom hint "no previous change"), each pane `scroll_to(y=anchor row)`, re-issue state (current_rows changed) |
| `alt+down` / `ctrl+down` | `diff_next` | step +1 (clamp to end) |
| `alt+right` | `copy_right` | 2way: left→right; 3way: local→remote. Call `hunk_replacement` → target side `buffer.replace_range(...)` (free undo) → `_recompute()`; target `read_only` → catch `BufferReadOnlyError` → hint "side is read-only" |
| `alt+left` | `copy_left` | symmetric (right→left / remote→local) |
| `tab` / `shift+tab` | `focus_next` / `focus_prev` | rotate focus among panes |
| `ctrl+1/2/3` | `focus_pane` | 3way direct to base/local/remote (2way only 1/2) |
| `enter` / `e` | `toggle_edit` | enter/exit focused pane edit mode (header shows `EDIT` and active key table name) |
| `ctrl+s` | `save_pane` | focused side `doc.save()`; on success clear that side's modified, hint "saved"; `read_only` or IO error → hint error without raising |
| `ctrl+z` | `undo_pane` | focused side `buffer.undo()` → `_recompute()` (usable outside edit mode too) |
| `escape` / `q` | `dismiss_guarded` | has unsaved changes (any side `doc.modified`) and not second time → only set hint "unsaved changes — press esc again to close"; second time (`self._confirm_close` flag, reset by any edit/copy) → `self.app.pop_screen()` |

- Layout detail: in nav mode `alt+up/down` does not conflict with pane-internal ScrollView default scrolling (alt chord is not a ScrollView-consumed key); plain `up/down` scrolling is per-side only (not targeting D3: free-scroll persistent alignment is not done, navigation jumps use `align` alignment).

### `yate/resources/diff-view.tcss` (added)

- `#diff-screen` fills, `#diff-body { height: 1fr; }` each pane `width: 1fr` + divider border, `#diff-header/#diff-hint` single-line dock; color values uniformly reference Textual theme variables (`$background`/`$panel`/`$border`, etc.) — precise coloring is done by DiffPane code via `yate.editor_view.theme` palette; tcss only manages the layout skeleton.

### Unmodified files

`app.tcss` (R9 rationale above), `editor_view/__init__.py` (keep lazy), `overlays.py`/`commands.py` (plan-c scope).

## New tests (`tests/test_diffview.py`)

harness: existing repo pattern = `textual pilot` (refer to `tests/test_app_textual.py` / textual-pilot-smoke skill's temporary-script form). Tests build a minimal in-repo host:

```python

class _Host(App[None]):

    def __init__(self, docs, mode, keymaps): ...

    def on_mount(self) -> None:

        self.push_screen(DiffScreen(self._docs, self._mode, self._keymaps, labels))

```

fixture `make_docs(tmp_path, contents)`: writes each content to a temp file → `Document.open`. keymap uses `KeymapSet({"vsc": VscKeymap(), "vim": VimKeymap()}, "vsc")`.

| Case | arrange / act | assert |
|---|---|---|
| `test_diff_screen_two_way_composes_two_panes` | push screen with two differing files | `app.screen` is `DiffScreen`; `len(screen.query(DiffPane)) == 2`; `screen._regions` length == number of line-level diffs (constructed data has exactly 1 → == 1) |
| `test_diff_screen_three_way_composes_three_panes` | push screen with three files mode="3way" | `len(screen.query(DiffPane)) == 3`; regions contain `conflict` kind (both sides changed same line to different content) |
| `test_alt_down_steps_hunk_and_scrolls_panes` | 3 diffs, initial `_current == -1`; `pilot.press("alt+down")` | `screen._current == 0`; both panes `scroll_offset.y == 0` (first diff at line 0); press twice more → `_current == 2`; press again → clamp stays 2 and hint shows tail |
| `test_alt_right_copies_hunk_and_diff_recomputes` | single hunk diff; `pilot.press("alt+right")` | right doc line content == corresponding left line; after recompute `screen._regions == []`; right `doc.modified is True` |
| `test_alt_left_copy_into_readonly_side_refused` | left doc `buffer.read_only = True`; `press("alt+left")` | left line content unchanged; hint text contains "read-only" (screen can inspect `_hint_text()` or hint Static's renderable) |
| `test_edit_mode_types_into_focused_buffer` | in nav `press("enter")` to enter edit → `press("x")` | focused pane's corresponding doc cursor row contains `"x"`; after `_recompute` regions reflect new text |
| `test_edit_mode_esc_returns_to_nav_and_unmapped_key_falls_through` | in edit mode `press("escape")` then `press("q")` | screen still open (`app.screen is screen`, q did not trigger close — edit mode does not swallow nav keys); then `press("escape")` goes through close-guard path |
| `test_unsaved_close_requires_second_escape` | after typing 1 char `press("escape")` ×1 | `app.screen is screen` (not closed); `press("escape")` again → screen popped (`app.screen is not screen`) |
| `test_ctrl_s_saves_focused_pane_document` | after copy produces modified, `press("ctrl+s")`, read temp file content back | disk file contains copied lines; `doc.modified is False` |
| `test_vim_keymap_edit_table_moves_with_hjkl` | `KeymapSet(..., "vim")` construct screen; after `press("enter")` `press("j")` | focused doc buffer cursor row number +1 (evidence vim key table active) |
| `test_oversized_file_rejected_constant` | before `DiffScreen` construction call module-level `_check_sizes([lines]*2)` (>20000 lines) | returns error message string / raises `ValueError` (assert against exported API) |

## Verification plan

```powershell

.venv\Scripts\python.exe -m pytest tests/test_diffview.py -q

python -m pyright yate/editor_view/diffview.py tests/test_diffview.py

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q   # R3/R13/R10 static-side regression

```

- Pass criteria: exit code 0; architecture guard's 22 cases do not go red due to new file (`editor_view/*` not importing upper layer auto-covered for new file by `test_editor_view_does_not_import_upward`).

- Manual verification (non-automatable part): `python -m yate` to open editor, but this wave has no entry point yet (plan-c wires `:diff`) — this wave uses a temporary script via `_Host` for visual inspection: diff background color, current hunk highlight, CJK wide-char column alignment (`theme.expand_char` path), switch light/dark theme once each (`:theme` does not apply to this screen — temporarily `theme.set_theme` inside the temp script then observe redraw).

## Risks and rollback

- R-2 large file blocking: `_MAX_LINES` constant rejection (test-locked); can switch to worker later.

- R-10 key-surface regression: edit key table miss must fall-through; negative case `test_edit_mode_esc_returns_to_nav_and_unmapped_key_falls_through` locks it.

- Rollback: pure new-file revert; `diff-view.tcss` is standalone resource with no cross-references.

## Execution record (2026-10-02, plan-executor)

### Acceptance results (measured, in worktree `<worktree>`, branch `feat/diff-tool`)

| Command | Result | Exit code |
|---|---|---|
| `.venv\Scripts\python.exe -m pytest tests/test_diffview.py -q` | `11 passed` | 0 |
| `python -m pyright yate/editor_view/diffview.py tests/test_diffview.py` | `0 errors, 0 warnings` | 0 |
| `.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q` | `22 passed` | 0 |

### Actual changes

- `yate/editor_view/diffview.py` added (~1010 lines): `MAX_DIFF_LINES`, `check_sizes`, `_replacement_triple`,
  `_undo`, edit key-table three functions, `PaneDiffState`, `DiffPane` (`PaneChanged` message / `render_line` / nav-edit dual-mode `on_key`),
  `DiffScreen` (BINDINGS 17 entries / `_recompute` / 2way+3way copy / edit / save / undo / two-stage close guard).
- `yate/resources/diff-view.tcss` added: layout skeleton, all `DiffScreen`-prefixed selectors (precedent `overlay-screen.tcss`),
  colors all via theme variables; did not modify `app.tcss`.
- `tests/test_diffview.py` added: 11 cases (pilot `_Host` host), all passing.

### Deviation record (with measured evidence)

1. **Execution location**: session started in master main repo dir; actual worktree is `<worktree>`
   (confirmed by `git worktree list`); all work done in that worktree.
2. **`_MAX_LINES` → `MAX_DIFF_LINES`**: sub-plan line 62 wrote `_MAX_LINES`; per task book's "export for plan-c validation" realized as public constant.
3. **`_check_sizes` → `check_sizes` (public name)**: pyright strict `reportUnusedFunction` blocks "private name with zero in-module calls"
   (measured diagnostic verbatim: `无法存取函数"_check_sizes" (reportUnusedFunction)`); this function is plan-c's external interface anyway, so switch to public name,
   not `# pyright: ignore` (style rule §4.2 forbids).
4. **Copy chain adds `_replacement_triple` wrapper** (important; suggest main agent decide whether to backport to wave-1):
   `hunk_replacement`'s middle triple (`t_end < line_count`) text has no trailing `\n`, while
   `TextBuffer._delete_range` on `(t_start,0)-(t_end,0)` consumes the trailing newline of the replaced segment — direct replay merges the next line into the replaced text
   (measured: applying `((1,0),(2,0),"two")` to `["one","TWO","three"]` yields `["one","twothree"]`);
   pure-insertion sub-segment (`t_start==t_end` and middle) also lacks trailing `\n`. The two EOF branches measured correct (`_delete_range` endpoint takes line end,
   last line content serves as the join carrier). wave-1's locked test only asserts triple shape, not replay, so it was not exposed.
   Fix landed in this wave's exclusive file: `_replacement_triple` calls L0 then, if `t_end < len(target)` and text non-empty, appends trailing `\n`;
   **did not modify** `yate/editor_core/diff.py` (not this wave's exclusive file).
5. **`dismiss_guarded` unconditional two-stage**: first esc/q always sets `_confirm_close` + hint (dirty → "unsaved changes — ...",
   non-dirty → "press esc again to close"), second time pops. Sub-plan line 76 only specified the dirty branch, not the no-dirty behavior explicitly;
   literal implementation (non-dirty pops directly) would contradict case 7's "screen still open after q" assertion; this implementation makes cases 7/8 assertions all pass literally.
6. **Case 4 act adds arrange key `alt+down`**: `_copy` at `_current == -1` hints "no change selected"
   (D4 semantics "current diff" requires selection first); deviates from case act literally; plan text only wrote `press("alt+right")`.
7. **Case 6 assertion fix**: plan only required "regions reflect new text"; originally wrote `len(_regions) == 2` which is unreachable on two-line docs
   ("xone" vs "one" and "two" vs "TWO" adjacent diffs merge into single `(0,2,0,2)` replace hunk, measured). Changed to assert
   hunk boundary changed from `(1,2)` to `(0,2)`, i.e. recompute truly reflects the typing.
8. **Case 9 adds `tab` focus move**: plan BINDINGS table's alt+right has no focus-move semantics, focus still on pane 0, ctrl+s saves "focused side"
   → test presses tab after copy to focus target side then ctrl+s; did not arbitrarily add focus-move behavior to copy.
9. **3way copy**: pack `MergeRegion`'s source/target ranges into a temporary `DiffHunk` reusing `hunk_replacement` (including the above
   `_replacement_triple` fix), EOF boundary handling gained for free.
10. **Added `DiffPane.PaneChanged(Message)`**: pane → screen edit/content-change notification (Textual standard message mechanism),
    screen `_recompute` on receipt; only sent when `content_version` or `editing` changes, cursor-move keys do not trigger O(N) recompute.
    Sub-plan specified no recompute trigger mechanism; this is the minimal implementation for "`_recompute` reflects edits".
11. **`check_sizes` returns `str | None`**: plan line 113 "return error message string / raise ValueError (assert against exported API)"
    is either-or; chose the return-value form.
12. **Render detail**: line background uses `Color.blend` (status color blended into bg by `_TINTS` intensity, conflict 0.45 strongest); changed badge uses
    `~` (plan line 46 listed only `+`/`-`/`!` three symbols, but `line_states` has 5 states, replace-type needs a fourth symbol).
13. **Naming and annotations (pyright strict measured-driven)**: `enter_edit_mode`/`exit_edit_mode`/`vim_insert`/`pending_d`
    use public names (`reportPrivateUsage` confirmed cross-object access is public surface); `**kwargs: Any` (repo precedent editor.py:154 etc. 8 places);
    DiffScreen.on_mount not annotated with `@override` (Screen has no such base method, precedent screensaver.py:140; DiffPane.on_mount kept,
    ScrollView has base method); closing goes through `self.dismiss(None)` not `self.app.pop_screen()`
    (ModalScreen's own API, avoids L2 holding App handle).
14. **vsc key table `ctrl+z`**: `buffer.undo()` returns bool, key-table value type `-> None`, add `_undo` adapter function.

### Leftover and handoff

- Deviation 4's L0 semantic gap (`hunk_replacement` middle triple direct replay would merge lines) suggests main agent decide: either backport-fix
  `yate/editor_core/diff.py` (plan-a scope, its locked test needs a "replay assertion" added too), or keep status quo
  (caller wraps); this wave already fixed on the consumer side with a test lock (case 4).
- Manual verification items (plan "Verification plan" section): CJK wide-char column alignment, light/dark theme switch redraw — this wave has no entry point (plan-c wires `:diff`),
  visual verification via temp script is the main agent's closing item; the automation side is already covered by 11 cases.
- Did not run `git commit` (per task book, main agent commits uniformly).

### Adjudication result (main agent, before wave-2 close)

- Backported L0: `hunk_replacement` middle branch appends trailing `\n` (when text non-empty), see plan-a
  「执行记录·裁定回修」; this module's `_replacement_triple` wrapper deleted, 3 call sites now call directly
  `hunk_replacement` (diffview.py:869/874/906 vicinity).
- After backport retest: `pytest tests/test_editor_core_diff.py tests/test_diffview.py -q`
  → 25 passed (L0 14 + L2 11); pyright three files 0 errors; architecture test 22 passed.
