# plan-e: Extract WindowFlows (window_flows.py)



> **Implementation status**: ✅ Implemented — 2026-10-05 full audit: documentation self-description and code artifacts are consistent.

> Line-number anchors: editor.py 1196 lines after wave-2, 2026-09-29 measured via grep and updated

> (member set and dependency evidence unchanged, only line-number offsets).



## I. Responsibilities and Migration Inventory



`window_flows.py::WindowFlows` takes over editor.py's pane/window command cluster and the vim `ctrl+w` key-chord state machine.



Migrated members (9 methods + 1 property + 1 module constant):



| Member | editor.py line | Dependency evidence |

|---|---|---|

| `split_with_path` | :880 | `session.doc` (relative-path base), `open_path` (after plan-d `document_flows.open_path`), `app.run_worker` |

| `_split_pane` | :905 | `app.run_worker` |

| `_split_pane_worker` | :911 | `panes.split_active`, `open_path_async` (→ `document_flows`), `after_pane_focus` |

| `only_pane` | :921 | `panes.only_active` |

| `close_pane` | :930 | `panes.leaf_count`, `message`, `panes.close_active` |

| `resize_pane` | :940 | `panes.resize` / `panes.equalize`, `message` |

| `window_pending` (property) | :957 | `_window_pending` state |

| `try_window_prefix` | :961 | `has_modal_screen`, `prompt_bar.active_mode`, `keymaps` + `VimKeymap`/`VimMode`, `message` |

| `_window_command` | :989 | `app.focused`, `explorer_tree`, `panes.cycle_focus`/`focus_direction`, `focus_editor`/`focus_explorer` |

| `_WINDOW_KEYS` (constant) | :70-79 | pure data |



State ownership: `_window_pending` (initialized at editor.py:311) moves into `WindowFlows.__init__`.



`has_modal_screen` (editor.py:419-421) **stays in Editor** (reads `app.screen_stack`, also used by `handle_key`), injected as `Callable[[], bool]`.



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



- Wiring point: tail of `_build_pane_stack` (after document_flows); all dependencies are ready by then.

- R8: `document_flows` injected as a concrete object (split_with_path two calls :898/:916), no callback set.



### ExplorerTree `window_prefix` late binding (the only L2 touchpoint in this wave)



Construction-order conflict: `_build_widgets` (from :117) builds explorer first and injects

`window_prefix=ed.try_window_prefix` (:143), while WindowFlows depends on panes (built later).



Approach (adopted, zero-lambda direct binding):



1. `editor_view/explorer.py:114` parameter changed to

   `window_prefix: Callable[[Key], bool] | None = None`; :369 call site adds None guard:

   `if self.window_prefix is not None and self.window_prefix(event):`

2. editor.py:143 removes the argument; after `_build_pane_stack` builds window_flows, bind directly:

   `ed.explorer_tree.window_prefix = ed.window_flows.try_window_prefix`.

3. Safety: `__init__` is fully synchronous (no await between `_build_widgets` → `_build_pane_stack`),

   so no Key event can arrive; the first event-loop heartbeat is after `on_mount`.



Rejected alternative: forwarding lambda `window_prefix=lambda e: ed.window_flows.try_window_prefix(e)`

— same kind of thin delegation we deleted this round, and it hides "when it becomes available" inside a closure; late binding makes the wiring fact explicit.



### Documentation fix



`try_window_prefix` docstring (def :961 onward) says "Called from the editor view" — grep evidence shows

only two call sites across the repo: ExplorerTree callback (explorer.py:369) and `handle_key` (:789),

EditorView never calls it; fixed the wording along with the migration.



## III. Callers changed to direct calls (grep-driven, assertion semantics unchanged)



| Location | Change |

|---|---|

| editor.py:789 (handle_key) | `self.try_window_prefix(event)` → `self.window_flows.try_window_prefix(event)` |

| editor.py:70-79 / :311 | `_WINDOW_KEYS`, `self._window_pending = False` deleted (migrated along) |

| editor.py imports | delete `Axis` (:63, only used by split cluster); delete `VimMode` from :47 (`VimKeymap` retained, still used at :106 constructor); keep `Key` (:27) / `event_to_raw` (:48) (key routing still uses them) |

| yate/commands.py:76/79/82/85 | `editor.split_with_path(...)` / `editor.only_pane()` / `editor.close_pane()` → `editor.window_flows.*` (:sp/:vs/:only/ctrl+w q) |

| tests/test_app_textual.py (window_pending related) | `app.editor.window_pending` → `app.editor.window_flows.window_pending` |

| tools/smoke_test/scenarios/panes.py | follow the same change |



## IV. Rule synchronization (master doc §six matrix)



- `architecture-boundaries.md` §one L3 process module enumeration add `window_flows.py` (plan-b already completed existing process modules to hyphenated full names).

- `tests/test_architecture.py` `UI_FROZEN_FILES` add entry (window_flows genuinely imports editor_view's panes/explorer/commandline):



```python

"window_flows.py": {

    "yate.editor_view",

    "yate.editor_view.commandline",

    "yate.editor_view.explorer",

    "yate.editor_view.panes",

},

```



## V. Acceptance commands (all exit code 0; probe exit code 1 = pass)



```powershell

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

.venv\Scripts\python.exe -m pytest tests/ -q

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q

# probe: target members have left editor.py (exit code 1 = no match)

Select-String -Path yate/editor.py -Pattern "def split_with_path|def try_window_prefix|_WINDOW_KEYS" ; echo "exit=$LASTEXITCODE"

# smoke: textual-pilot-smoke pane scenarios (ctrl+w h/j/k/l, :sp/:vs/:only, explorer focus round-trip)

```



## VI. Commit



`refactor(editor): extract window pane flows`



## VII. Risks and Rollback



- No key can reach during the late-binding window (construction phase) — guaranteed by synchronous construction; in the extreme case (if someone in the future yields between the two factories) the guard makes the ctrl+w chord silently not trigger, an acceptable degradation, and explorer with `window_prefix` = None behaves the same as "vim keymap not enabled".

- Stubs/tests that access `editor.window_flows` before window_flows is wired will raise AttributeError —

  all existing tests go through the full pilot construction flow, with no half-constructed access (grep verified).

- Rollback: single commit `git revert`.



## VIII. Execution Log (wave-4 measured backfill, 2026-09-29)



**Result: all gates green, committed per §VI.**



| Gate | Command | Measured result |

|---|---|---|

| pyright strict | `python -m pyright yate/ tests/ tools/` | **0 errors** (first run 1 error: `window_flows.py:176` ctrl+w prompt string single-arg call didn't match `Callable[[str, str], None]` → added `"info"` kind, rerun 0) |

| pytest full | `python -m pytest tests/ -q --cov=yate --cov-fail-under=75` | all green, **coverage 90.70%**; `window_flows.py` covered 89% |

| architecture guard | `python -m pytest tests/test_architecture.py -q` | **20 passed** |

| smoke | `python -m tools.smoke_test run` | **932/932 checks, 89/89 scenarios, exit 0** (86.5s) |

| probe | `Select-String -Path yate/editor.py -Pattern "def split_with_path|def try_window_prefix|_WINDOW_KEYS"` | no match (members have left editor.py) |



**editor.py lines**: 1089 → **958** (net -131; numstat +28/-159: 159 lines moved out — pane cluster 9 methods + property +

`_WINDOW_KEYS` 8 lines + `_window_pending` init — and 19 lines of new WindowFlows wiring plus 28 lines of

imports/annotations etc. added).

(Caliber correction: the previously summarized "989" was a mistaken value from PowerShell `Measure-Object -Line` non-empty-line counting;

this log uniformly uses Python `splitlines()` total line count, the true wave-3 closing value being 1089.)



**Deviations and implementation notes** (relative to §II/§III plan text):



1. **Wiring point**: per §II finalized as constructing `WindowFlows` at the tail of `_build_pane_stack` (after `attach_pane_stack`) and binding

   `ed.explorer_tree.window_prefix = ed.window_flows.try_window_prefix`

   — isomorphic to plan-d's two-stage injection (explorer is constructed in `_build_widgets`, impossible to be later than the wiring point, necessarily earlier than the pane stack, hence late binding).

2. **explorer.py late-binding window guard**: `window_prefix` parameter changed to `Callable[[Key], bool] | None = None`,

   `on_key` call site adds `is not None` guard (same pattern as wave-3 `open_path`).

3. **try_window_prefix docstring fix**: original said "Called from the editor view"; the actual two callers are

   `ExplorerTree.on_key` (before keymap dispatch, vim keymap swallows unmapped keys) and `Editor.handle_key`;

   rewritten in window_flows.py per the facts.

4. **`_message` single-arg call add kind**: ctrl+w prompt string call added second arg `"info"` (pyright-error driven,

   consistent with wave-3 convention).

5. **handle_key docstring**: `try_window_prefix` cross-reference changed to

   `window_flows.try_window_prefix` (original `:meth:` pointed to the deleted editor method).

6. **Caller rewrite list** (grep full-repo driven, no omissions): `commands.py` 4 sites →

   `editor.window_flows.*`; smoke `panes.py` 2 sites and `test_app_textual.py` 5 sites

   `app.editor.window_pending` → `app.editor.window_flows.window_pending`;

   `test_architecture.py` `UI_FROZEN_FILES` adds `window_flows.py`

   (commandline/explorer/panes, same face group as document_flows); rule text §one L3 enumeration and R11 synchronized.
