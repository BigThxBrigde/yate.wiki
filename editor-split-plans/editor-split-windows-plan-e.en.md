# plan-e: Extract WindowFlows (window_flows.py)

> Prerequisite: plan-b (naming unification), plan-c (removing thin delegates), and plan-d (DocumentFlows) have been merged;

> Line-number anchors: after wave-2, editor.py had 1196 lines; re-verified via grep on 2026-09-29 and updated

> (member set and dependency evidence unchanged, only line-number offsets).

## I. Responsibilities and Migration Checklist

`window_flows.py::WindowFlows` takes over editor.py's pane/window command cluster and the vim `ctrl+w` chord state machine.

Members to migrate (9 methods + 1 property + 1 module constant):

| Member | editor.py line | Dependency evidence |
|---|---|---|
| `split_with_path` | :880 | `session.doc` (relative path base), `open_path` (`document_flows.open_path` after plan-d), `app.run_worker` |
| `_split_pane` | :905 | `app.run_worker` |
| `_split_pane_worker` | :911 | `panes.split_active`, `open_path_async` (→ `document_flows`), `after_pane_focus` |
| `only_pane` | :921 | `panes.only_active` |
| `close_pane` | :930 | `panes.leaf_count`, `message`, `panes.close_active` |
| `resize_pane` | :940 | `panes.resize` / `panes.equalize`, `message` |
| `window_pending` (property) | :957 | `_window_pending` state |
| `try_window_prefix` | :961 | `has_modal_screen`, `prompt_bar.active_mode`, `keymaps` + `VimKeymap`/`VimMode`, `message` |
| `_WINDOW_KEYS` (constant) | :70-79 | pure data |

State ownership: `_window_pending` (initialized at editor.py:311) moves into `WindowFlows.__init__`.

`has_modal_screen` (editor.py:419-421) **stays in Editor** (it reads `app.screen_stack` and is also used by `handle_key`), injected as `Callable[[], bool]`.

## II. Constructor Signature and Wiring

```python

WindowFlows(

    ed.app, ed.session, ed.panes, ed.keymaps, ed.document_flows,

    ed.explorer_tree, ed.prompt_bar, ed.message,

    has_modal_screen=ed.has_modal_screen,

    focus_editor=ed.focus_editor,

    focus_explorer=ed.focus_explorer,

    after_pane_focus=ed.after_pane_focus,

)

```

- Wiring point: end of `_build_pane_stack` (after document_flows); all dependencies are ready by then.

- R8: `document_flows` is injected as a concrete object (two call sites in split_with_path, :898/:916), no callback.

### ExplorerTree `window_prefix` Late Binding (the only L2 touchpoint in this wave)

Construction-order conflict: `_build_widgets` (from :117) creates the explorer first and injects

`window_prefix=ed.try_window_prefix` (:143), while WindowFlows depends on panes (created later).

Approach (adopted, zero lambda, direct binding):

1. `editor_view/explorer.py:114` parameter becomes

   `window_prefix: Callable[[Key], bool] | None = None`; add a None guard at the :369 call site:

   `if self.window_prefix is not None and self.window_prefix(event):`

2. Delete the argument at editor.py:143; bind directly after creating window_flows in `_build_pane_stack`:

   `ed.explorer_tree.window_prefix = ed.window_flows.try_window_prefix`.

3. Safety: `__init__` is fully synchronous (no await between `_build_widgets` → `_build_pane_stack`),

   so no Key event can arrive; the first event-loop heartbeat happens after `on_mount`.

Rejected alternative: a forwarding lambda `window_prefix=lambda e: ed.window_flows.try_window_prefix(e)`

— the same kind of thin delegate this round removes, and it hides "when it becomes usable" inside a closure; late binding makes the wiring fact explicit.

### Documentation Fix

The `try_window_prefix` docstring (def from :961) says "Called from the editor view" — grep evidence shows

only two call sites repo-wide: the ExplorerTree callback (explorer.py:369) and `handle_key` (:789);

EditorView never calls it; the wording should be corrected along with the migration.

## III. Convert Callers to Direct Calls (grep-driven, assert semantics unchanged)

| Location | Change |
|---|---|
| editor.py:789 (handle_key) | `self.try_window_prefix(event)` → `self.window_flows.try_window_prefix(event)` |
| editor.py:70-79 / :311 | delete `_WINDOW_KEYS` and `self._window_pending = False` (moved along) |
| editor.py imports | remove `Axis` (:63, used only by the split cluster); remove `VimMode` from :47 (`VimKeymap` stays, still used by the :106 construction); keep `Key` (:27)/`event_to_raw` (:48) (still used by key routing) |
| yate/commands.py:76/79/82/85 | `editor.split_with_path(...)` / `editor.only_pane()` / `editor.close_pane()` → `editor.window_flows.*` (`:sp`/`:vs`/`:only`/ctrl+w q) |
| tests/test_app_textual.py (window_pending related) | `app.editor.window_pending` → `app.editor.window_flows.window_pending` |
| tools/smoke_test/scenarios/panes.py | follow the same change |

## IV. Rule Sync (Master Spec §VI Matrix)

- `architecture-boundaries.md` §I L3 flow-module enumeration: add `window_flows.py` (plan-b already completed existing flow modules to hyphenated full names).

- `tests/test_architecture.py` `UI_FROZEN_FILES`: add an entry (window_flows genuinely imports panes/explorer/commandline from editor_view):

```python

"window_flows.py": {

    "yate.editor_view",

    "yate.editor_view.commandline",

    "yate.editor_view.explorer",

    "yate.editor_view.panes",

},

```

## V. Acceptance Commands (all exit code 0; probe exit code 1 = pass)

```powershell

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

.venv\Scripts\python.exe -m pytest tests/ -q

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q

# Probe: target members have left editor.py (exit code 1 = no match)

Select-String -Path yate/editor.py -Pattern "def split_with_path|def try_window_prefix|_WINDOW_KEYS" ; echo "exit=$LASTEXITCODE"

# Smoke: textual-pilot-smoke pane scenarios (ctrl+w h/j/k/l, :sp/:vs/:only, explorer focus round trip)

```

## VI. Commit

`refactor(editor): extract window pane flows`

## VII. Risks and Rollback

- Late-binding window (construction period) has no reachable keystroke — guaranteed by synchronous construction; in the extreme case (someone later adds a

  yield between the two factories) the guard makes the ctrl+w chord silently not fire, an acceptable degradation, and an explorer with `window_prefix` None

  behaves the same as "vim keymap disabled".

- Stubs/tests accessing `editor.window_flows` before window_flows is wired will raise AttributeError —

  all existing tests construct through the full pilot flow, no half-constructed access (verified by grep).

- Rollback: single commit, `git revert`.

## VIII. Execution Log (filled in from wave-4 run, 2026-09-29)

**Result: all gates green, committed per §VI.**

| Gate | Command | Measured result |
|---|---|---|
| pyright strict | `python -m pyright yate/ tests/ tools/` | **0 errors** (first run 1 error: `window_flows.py:176` ctrl+w hint single-arg call mismatched `Callable[[str, str], None]` → added `"info"` kind, re-run 0) |
| pytest full | `python -m pytest tests/ -q --cov=yate --cov-fail-under=75` | all green, **coverage 90.70%**; `window_flows.py` at 89% |
| architecture guard | `python -m pytest tests/test_architecture.py -q` | **20 passed** |
| smoke | `python -m tools.smoke_test run` | **932/932 checks, 89/89 scenarios, exit 0** (86.5s) |
| probe | `Select-String -Path yate/editor.py -Pattern "def split_with_path|def try_window_prefix|_WINDOW_KEYS"` | no match (members have left editor.py) |

**editor.py line count**: 1089 → **958** (net -131; numstat +28/-159: moving out the pane cluster of 9 methods + property +

`_WINDOW_KEYS` 8 lines + `_window_pending` initialization = 159 lines removed, plus 19 lines of new WindowFlows wiring and

28 lines of imports/annotations, etc.).

(Measurement correction: the "989" recorded in the earlier summary was a wrong value from PowerShell's `Measure-Object -Line` non-empty-line count;

this log uniformly uses Python's `splitlines()` total line count; the true wave-3 closing value is 1089.)

**Deviations and implementation notes** (relative to the §II/§III plan text):

1. **Wiring point**: per §II, construct `WindowFlows` at the end of `_build_pane_stack` (after `attach_pane_stack`) and set

   `ed.explorer_tree.window_prefix = ed.window_flows.try_window_prefix`

   — isomorphic to plan-d's two-stage injection (explorer is constructed in `_build_widgets`; later than the wiring point is impossible, earlier than

   the pane stack is inevitable, hence late binding).

2. **explorer.py late-binding window guard**: the `window_prefix` parameter becomes `Callable[[Key], bool] | None = None`,

   and the `on_key` call site gets an `is not None` guard (same pattern as wave-3's `open_path`).

3. **try_window_prefix docstring fix**: the original said "Called from the editor view"; the actual two callers are

   `ExplorerTree.on_key` (before keymap dispatch; the vim keymap swallows unmapped keys) and `Editor.handle_key`;

   it has been rewritten in window_flows.py to match the facts.

4. **`_message` single-arg call: add kind**: the ctrl+w hint call got a second argument `"info"` (driven by the pyright error,

   consistent with the wave-3 convention).

5. **handle_key docstring**: the `try_window_prefix` cross-reference changed to

   `window_flows.try_window_prefix` (the original `:meth:` pointed at the now-deleted editor method).

6. **Caller rewrite checklist** (grep-driven repo-wide, nothing missed): 4 sites in `commands.py` →

   `editor.window_flows.*`; 2 sites in smoke `panes.py` and 5 sites in `test_app_textual.py`

   `app.editor.window_pending` → `app.editor.window_flows.window_pending`;

   `test_architecture.py` `UI_FROZEN_FILES` gains `window_flows.py`

   (commandline/explorer/panes, same group surface as document_flows); the rule text §I L3 enumeration synced with R11.
