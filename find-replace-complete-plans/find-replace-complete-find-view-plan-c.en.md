# plan-c: Find & Replace View (wave-2, parallel with plan-b)

> See [overview.md](overview.md) for the master plan. Wave: wave-2; depends on plan-a's

> `search_files` / `replace_lines` API.

## 1. Input

- Master plan D3/D6/D7, F14/F15/F16;

- The finalized `project_search.search_files(paths, query, *, case_sensitive, use_regex, whole_word, max_file_bytes, max_matches, progress) -> list[FileMatch]` and `replace_lines(lines, pattern, replacement) -> tuple[list[str], int]` from plan-a;

- Reference pattern from [palette.py](../../yate/editor_view/palette.py): `DEFAULT_CSS = load_tcss(...)`, self-managed `theme.attach` (R13), `run_worker(partial(...), group, exclusive=True, exit_on_error=False)` (L404-409 / L578-583), and `asyncio.to_thread` inside the worker.

## 2. Exclusive Files Changed

| File | Action |
|---|---|
| `yate/editor_view/find_replace.py` | Create (≤500 lines) |
| `yate/resources/find-replace-screen.tcss` | Create (≤80 lines) |
| `tests/test_app_find_replace.py` | Create (test file; exclusive to this wave—plan-b's cases are in `test_app_find.py`) |

Unchanged: `tests/test_architecture.py` (new files are automatically guarded; no new frozen surface—this wave does not modify flows).

## 3. Interaction Design (sequence overview; details in §4)

```mermaid

sequenceDiagram

    participant U as 用户 (ctrl+h)

    participant OF as OverlayFlows (L3, plan-d)

    participant S as FindReplaceScreen (L2)

    participant W as Worker thread

    participant PS as project_search (L0)

    participant Se as EditorSession (L1)

    participant D as 磁盘文件



    U->>OF: ctrl+h → actions.project_replace

    OF->>S: open_project_replace() 构造并 push

    S->>W: run_worker: walk_files + search_files

    W->>PS: search_files(paths, query, options)

    PS-->>S: list[FileMatch]

    S->>S: 按文件分组渲染 (theme.active() 自绘)

    U->>S: enter → dismiss + open_path(path) + reveal(path,row,col)

    U->>S: r / a → _replace_scope

    S->>Se: is_open(path)?

    alt 已打开

        S->>Se: 临时 SearchEngine update+replace_all (dirty, 可 undo)

    else 未打开

        S->>D: read_bytes → utf-8 → replace_lines → 变化才写回

    end

    S->>W: 替换后重跑搜索刷新结果

```

## 4. Detailed Design

### 4.1 `yate/resources/find-replace-screen.tcss` (Create)

Selectors and heights (all screen-local ids, not in the shell app.tcss, R9 not triggered):

- `#find-replace`: full-screen Vertical, `background: $surface; padding: 1 2;`

- `#fr-inputs`: Horizontal, height 3—containing `#fr-find` / `#fr-replace` (`Input`, each 1fr) and `#fr-options` (Static, width auto)

- `#fr-results`: results area, `height: 1fr`

Colors use Textual design tokens (`$surface` / `$primary` / `$accent`) throughout, switching automatically with Textual dark/light variables (same approach as palette-screen.tcss).

### 4.2 `yate/editor_view/find_replace.py` (Create, ≤500 lines)

```python

"""Project-wide find & replace overlay screen (ctrl+h).





Pure L2: collaborators and callbacks are constructor-injected; searching

runs in a worker thread over ``editor_core.project_search`` primitives.

"""





from __future__ import annotations

...



#: Reveal callback: focus (path, row, col) after the document opens.

type RevealFn = Callable[[Path, int, int], None]

```

**Class**: `class FindReplaceScreen(ModalScreen[None])`.

**Constructor injection** (concrete objects / Callable, R2/R3):

```python

def __init__(

    self,



    workspace: Workspace,



    session: EditorSession,



    *,



    open_path: Callable[[Path], None],



    reveal: RevealFn | None = None,



    message: MessageFn,



    readonly_notice: Callable[[], None],



    refresh: Callable[[], None],



) -> None: ...



```

**Members and behavior**:

1. `BINDINGS`: `("<alt-c>", "toggle_case", "match case")`, `("<alt-w>", "toggle_word", "whole word")`, `("<alt-r>", "toggle_regex", "regex")` (VS Code convention), `("escape", "dismiss_screen", "Close")`.

2. `DEFAULT_CSS = load_tcss("find-replace-screen.tcss")`.

3. State fields: `self._case = self._word = self._regex = False`; `self._results: list[FileMatch] = []`; `self._flat: list[tuple[Path, LineMatch]] = []` (flat cursor table); `self._cursor = 0`; `self._debounce: asyncio.TimerHandle | None`.

4. `compose()`: inside `with Vertical(id="find-replace")`, yield `#fr-inputs` (`Input(placeholder="find", id="fr-find")` + `Input(placeholder="replace with", id="fr-replace")` + `Static(id="fr-options")`) and `Static(id="fr-results")`.

5. `on_mount()`: `theme.attach(self, self._apply_theme)` (R13) + `query_one("#fr-find", Input).focus()` + `_render_options()`. `on_unmount()`: `theme.detach(self)` + cancel the debounce handle.

6. `_apply_theme()`: foreground of options/results and the active option state use `theme.active()` (aligns with palette's Rich style usage).

7. `on_input_changed` (`#fr-find`): 0.3s debounce—`asyncio.get_running_loop().call_later(0.3, self._start_search)` (§4 debounce convention); cancel `self._debounce.cancel()` before new typing.

8. `_start_search()`:

   ```python

   self.run_worker(

       partial(self._search_worker, self._query()),

       group="fr-search", exclusive=True, exit_on_error=False,

   )

   ```

   `_search_worker(query)` is an async method: `paths = self.workspace.walk_files()` → `await asyncio.to_thread(project_search.search_files, paths, query, case_sensitive=..., use_regex=..., whole_word=...)` → after the callback guard `if not self.is_mounted: return`, store `_results` / rebuild `_flat` / `_cursor = 0` / `_render_results()`. Empty query → clear results area directly.

9. `_render_results()` (longest function; cut here first if over budget): grouped by file—file name line (path relative to `workspace.root` + match count); one line per match `{row + 1}: {prefix}[highlighted match]{suffix}` (snippet truncated ±40 cols, cursor line marked). Results written to `#fr-results`' Rich Text (styled with `_apply_theme`'s theme color).

10. `on_key` (processed only when focus is on `#fr-results`, `isinstance(event, Key)` and `self.focused is results`; on consume `event.stop() + event.prevent_default()`, R10):

    - `up` / `down`: `_cursor` ±1 (clamp), re-render;

    - `enter`: `_open_current()`;

    - `r`: `_replace_scope([current cursor file])`;

    - `a`: `_replace_scope([all result files deduplicated])`;

    - others fall through.

    When focus is in Input: `#fr-find`'s `Input.Submitted` → `_open_current()`; `#fr-replace`'s `Input.Submitted` → move focus to results area (so r/a/enter are reachable).

11. `_open_current()`: at cursor `(path, match)` → `self.dismiss()` → `self._open_path(path)` → `self._reveal and self._reveal(path, match.row, match.start)` (reveal is provided by plan-d's `editor.reveal_match`; when default None, only open_path).

12. `_replace_scope(paths: list[Path])` (shared by r/a):

    - guard that find and replace inputs are non-empty; if empty, `self._message(..., "warn")`;

    - `pattern = project_search.compile_query(find, ...)`; None → warn;

    - for each path:

      - `doc = self._session.is_open(path)` hit → construct a temporary `SearchEngine` (options synced), `update + replace_all(doc.buffer, replacement)`; `BufferReadOnlyError` → `self._readonly_notice()` and skip that file (engine guard semantics of F1/F2);

      - miss → read bytes, decode utf-8, `splitlines(keepends=False)`, `replace_lines`, **if the returned object `is` the original list, skip disk write** (plan-a's no-write contract); write back `"\n".join(new_lines) + ("\n" if original ends with newline else "")`; `OSError` → count without interruption;

    - `self._message(f"replaced {n} occurrence(s) in {k} file(s)", "ok")`

      - `self._refresh()` + `_start_search()` (rerun search to refresh results).

    - disk read/write in worker thread (`asyncio.to_thread`) to avoid UI stalls on large files.

13. Action methods `action_toggle_case/word/regex`: flip flag → `_render_options()` → `_start_search()`; `action_dismiss_screen()`: `self.dismiss()`.

14. Line budget ≤500: result rendering and `_replace_scope` ~120 lines each, the rest ~260.

### 4.3 Test Cases (Create `tests/test_app_find_replace.py`, pattern F23)

Construct Screen directly (without plan-d wiring): `YateApp()` + `app.editor.workspace` points to tmp_path (via app-exposed startup args or directly replacing `editor.workspace.root`, following conftest's existing tmp_path workspace cases) → `app.push_screen(FindReplaceScreen(workspace=..., session=app.editor.session, open_path=lambda p: app.editor.document_flows.open_path_later(p), ...))`.

| Use Case | Setup & Action | Assertion |
|---|---|---|
| `test_screen_compose_focuses_find_input` | after push `pilot.pause()` | `app.focused.id == "fr-find"` |
| `test_live_search_renders_grouped_results` | two files in tmp_path each contain needle; input needle; `wait_until` | results area contains two file names and `row+1` line numbers; matched snippet style segment exists |
| `test_option_toggles_rerun_search` | after inputting needle, `alt+w` | substrings in `needles` no longer match (results shrink) |
| `test_enter_opens_and_reveals_match` | single file single match; focus in results area `enter` | screen is dismissed; document opened and `buffer.cursor` == match end |
| `test_replace_all_writes_unopened_files` | two files contain needle, neither opened; input find/replace; `a` in results area | both files' `read_text()` contain replaced text; message contains replaced |
| `test_replace_updates_open_buffer_and_keeps_dirty` | file already open (session.is_open hit); `a` | buffer text replaced, `doc.modified is True`, disk unchanged |
| `test_replace_skips_read_only_buffer` | read-only document + normal document; `a` | read-only unchanged, normal document replaced, readonly notice appears |
| `test_replace_no_change_skips_disk_write` | file has no match (or content identical after replace) | mtime/content unchanged (no-write contract) |
| `test_escape_closes_screen` | any focus `escape` | screen popped |
| `test_binary_and_oversize_absent_from_results` | binary/oversize file | results area does not contain the corresponding file name |
| `test_results_up_down_move_cursor` | multiple matches; `down` in results area | cursor marker moves to second item |
| `test_replace_r_current_file_only` | two files have matches; cursor on file 1; `r` | only file 1 is replaced |

## 5. Output

- Component can be verified standalone via pilot (without wiring); no entry point (plan-d wiring);

- `tests/test_app_find_replace.py` established (plan-e appends wiring cases on top).

## 6. Acceptance Commands (should be all green by end of wave)

```powershell

.venv\Scripts\python.exe -m pytest tests/test_app_find_replace.py -q

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q

.venv\Scripts\python.exe -m pyright yate/

```

Pass criterion: all three exit codes 0.

## 7. Risks and Rollback

- R4 UI freeze: worker + exclusive group + cap + debounce;

- R5 over line count: budget ≤500, cut `_render_results` first if exceeded;

- Focus reachability risk (r/a require results area focus): after `#fr-replace` submit, focus moves into results area + test anchoring; rollback: single-commit revert (purely new files).
