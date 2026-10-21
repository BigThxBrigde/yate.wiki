# plan-d: Wiring (wave-3)

> See [overview.md](overview.md) for the master plan. Wave: wave-3; depends on plan-c's

> `FindReplaceScreen` constructor signature (plan-b's confirmation loop has no file overlap with this wave).

## I. Input

- Master plan D5, F8-F13, F20-F22;

- The finalized `FindReplaceScreen(workspace, session, *, open_path,

  reveal, message, readonly_notice, refresh)` signature from plan-c.

## II. Exclusive file change list

| File | Action |
|---|---|
| `yate/flows/overlay_flows.py` | Modify (`__init__` add `session`; `open_project_replace()` new method; 2 import lines) |
| `yate/editor.py` | Modify (add 2 args at `_build_pane_stack` construction; add `reveal_match` method, ≤25 lines) |
| `yate/actions.py` | Modify (search group +1 reg) |
| `yate/commands.py` | Modify (+1 reg) |
| `yate/keymaps/vsc.py` | Modify (search group +1 line) |
| `yate/keymaps/vim.py` | Modify (CMD group +1 line) |
| `tests/test_architecture.py` | Modify (append `"yate.editor_view.find_replace"` to `UI_FROZEN_FILES["flows/overlay_flows.py"]` set — F13 exact set) |

> editor.py is already a member of the §III.7 exemption list (983 lines); this wave adds ~25 lines, exemption

> status unchanged (list line count re-checked against the `SIZE_EXEMPT_FILES` guard口径).

## III. Specific changes

### 3.1 `yate/flows/overlay_flows.py`

1. Append to the import section (L19-32):

```python

from yate.editor_view.find_replace import FindReplaceScreen

from yate.session import EditorSession

```

1. Insert `session: EditorSession,` before `workspace: Workspace,` (L47) in the `__init__` (L38-74) parameter list; add `self.session = session` next to `self.workspace = workspace` in the body.

2. Add a new method (placed between `open_diff` and `_palette`, aligning verb methods with the existing shape):

```python

def open_project_replace(self) -> None:

    """Open the project-wide find & replace overlay (ctrl+h)."""

    if not self._mounted():

        return

    if self.workspace.root is None:

        self._message("no workspace folder open", "warn")

        return

    self.push(FindReplaceScreen(

        workspace=self.workspace,

        session=self.session,

        open_path=self._open_path,

        reveal=self._reveal_match,

        message=self._message,

        readonly_notice=self._readonly_notice,

        refresh=self._refresh,

    ))

```

   `_reveal_match` / `_readonly_notice` are two callbacks newly injected by the constructor

   (see 3.2); `self.push` automatically acquires stale message cleanup semantics (F12 L76-89).

### 3.2 `yate/editor.py`

1. At the `OverlayFlows(...)` construction in `_build_pane_stack` (L239-256), before `workspace=ed.workspace,` (L247) add:

```python

session=ed.session,

reveal_match=ed.reveal_match,

readonly_notice=ed.readonly_notice,

```

1. Add a method to the `Editor` class (near `readonly_notice` L750, composition point at L3):

```python

def reveal_match(self, path: Path, row: int, col: int) -> None:

    """Open *path* if needed and put the cursor on a project-search hit.



    ``open_path_later`` loads asynchronously; the cursor is applied to the

    active document when it is already the right one, and otherwise the

    deferred open lands on the file with the cursor clamped to the match

    start by the regular view pipeline.

    """

    doc = self.session.is_open(path)

    if doc is not self.session.doc:

        self.document_flows.open_path_later(path)

        doc = self.session.is_open(path)

    if doc is not None:

        buf = doc.buffer

        buf.anchor = None

        buf.set_cursor((row, min(col, len(buf.lines[row]))))

        view = self.panes.view_for(doc)

        if view is not None:

            view.reveal_cursor()

    self.refresh_ui()

```

   Implementation note: `view_for` / `reveal_cursor` follow the existing

   API in editor.py / panes.py (prompt_flows.goto_line L140-143's

   `panes.active_view` + `view.reveal_cursor()` is the most recent reference; if panes has no

   per-doc query then use `active_view` — after open_path_later activates that document,

   active_view is the target view). The implementer should fine-tune against the actual API; behavioral contract:

   after entering, the target document is focused, the cursor lands at the match start, and the view scrolls it into view.

### 3.3 `yate/actions.py`

Append to the search group (after L203-204 `reg("replace", ...)`):

```python

reg("project_replace",

    lambda ctx: editor.overlays.open_project_replace(),

    "Find & replace in project (ctrl+h)")

```

### 3.4 `yate/commands.py`

Append `reg("project-replace", ...)` at the existing reg location, delegating to

`editor.overlays.open_project_replace()` (reachable via command palette / `:project-replace`).

### 3.5 `yate/keymaps/vsc.py`

Append to the search group (after L100 `_k("<f4>", "replace", ...)`):

```python

_k("<ctrl-h>", "project_replace", "Find & replace in project (ctrl+h)", SRCH),

```

### 3.6 `yate/keymaps/vim.py`

Append to the CMD group (after L186 `KeyBinding(parse_key("<f4>"), "replace", ...)`):

```python

KeyBinding(parse_key("<ctrl-h>"), "project_replace",

    "Find & replace in project (ctrl+h)", CMD),

```

**Effective path (F11 static argument)**: `"\x08"` does not belong to the `\x1f` branch nor

`_FUNCTION_KEYS` (L71, only F1-F12) → `_handle_normal` (L452) → built-in

normal branches all miss → falls to `_extension_binding` (L693) → queries the full `_index`

and only excludes literal `category != "general"` (L231-244) → `CMD = "Vim: command"`

hits dispatch. The pilot case is a regression anchor, not a validation bet.

### 3.7 `tests/test_architecture.py`

Append `"yate.editor_view.find_replace",` to the module set in `UI_FROZEN_FILES["flows/overlay_flows.py"]`

(F13: exact set; architecture test goes red if not appended).

## IV. Output

- ctrl+h opens FindReplaceScreen in all vsc modes and vim normal mode;

- `:project-replace` command is reachable; the frozen surface is fully registered.

## V. Test cases (append `tests/test_app_find_replace.py`; wiring-class, land first in this wave, full regression in plan-e)

| Case | Precondition & action | Assertion |
|---|---|---|
| `test_ctrl_h_opens_project_replace_vsc` | tmp_path workspace; `YateApp()`; `press ctrl+h` | `type(app.screen).__name__ == "FindReplaceScreen"` |
| `test_ctrl_h_opens_project_replace_vim` | `YateApp(keymap="vim")`; same as above | same as above (F11 runtime anchor) |
| `test_ctrl_h_without_workspace_warns` | start without target; `ctrl+h` | screen still editor; message contains `no workspace` |
| `test_project_replace_action_registered` | construct app | `app.editor.actions.get("project_replace") is not None` (F22: API is `get` not `lookup`) |
| `test_overlay_push_clears_stale_message` | create stale message first then `ctrl+h` | message line reset by `prompt.idle()` when overlay opens (F12 push semantics) |

## VI. Acceptance commands (should be all green at wave end)

```powershell

.venv\Scripts\python.exe -m pytest tests/test_app_find_replace.py tests/test_app_find.py -q

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q

.venv\Scripts\python.exe -m pyright yate/ tests/

.venv\Scripts\python.exe -m pytest tests/ -q

```

Pass criterion: all four exit code 0 (full regression with no new reds).

## VII. Risks and rollback

- R1 terminal ambiguity: consistent on both sides of F10 + `test_ctrl_h_opens_project_replace_*` anchors;

- R7 missing registration: explicit step 3.7, architecture test as backstop;

- Construction-order risk: `session` is ready at `_build_pane_stack` time (Editor

  assembly order: session before pane stack), pyright strict infers at the wiring point;

- Rollback: two keymap lines + one independent action revert; `open_project_replace` stays behind

  without affecting existing overlay behavior.
