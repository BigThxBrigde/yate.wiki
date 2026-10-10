# support-mouse plan-e: `support_mouse` global gate + architecture guard + wrap-up (wave-3)


Input: overview.md §三 disabled-semantics final decision; plan-a's `config.support_mouse`; all mouse behaviors from plan-b/c/d. issue IKJRFK requirement 2's disabled-side semantics + full wrap-up gate.


## I. Gate Selection (Final Decision)


**Single entry point: `YateApp.on_event` drops all MouseEvents before Textual forwards them.**

Empirical basis (overview §Textual runtime facts): in Textual 8.2.8, unforwarded mouse events are forwarded to the screen in exactly one place — `App.on_event` (`textual/app.py:4060-4082` `self.screen._forward_event(event)`), and Click's chain synthesis also happens there (4086-4117) — intercepting here means built-in widgets (ScrollBar/Tree/Input), screens (screensaver), and Textual's synthesized Clicks all become inert, achieving the semantics "does not respond to any mouse interaction" in one step. A per-component gate was rejected (it cannot cover built-in widgets; rationale in overview §三).


`YateApp.on_event` (`yate/app.py:223-235`) already overrides this hook and performs idle detection before `super().on_event` — the gate is inserted at the same location, keeping the idle probe intact (mouse movement still counts as user activity, which does not conflict with "no response to interaction": interaction = changing editor state).


## II. Exclusive File List


| File | Action |
|---|---|
| `yate/app.py` | Modify (one place in on_event) |
| `tests/test_architecture.py` | Add guard case |
| `tests/test_support_mouse.py` | New file |


## III. Specific Changes


### 1. `yate/app.py`: `on_event` (lines 223-235)


```python

@override

async def on_event(self, event: events.Event) -> None:

    """Poke the idle tracker on every input event, then dispatch normally.



    ``App.on_event`` sees every Key / Mouse record before the focused

    widget does -- including records a widget then consumes -- which

    makes it the only reliable "user is active" probe.  Only

    ``InputEvent`` subclasses count as activity; every event continues

    through the normal dispatch either way.



    ``support_mouse = False`` drops every mouse record right here,

    before Textual forwards it to the screen: this is the single gate

    for the whole app (built-in widgets included), and it also

    suppresses Textual's Click synthesis, which runs inside

    ``App.on_event`` (issue IKJRFK).

    """

    if self._idle is not None and isinstance(event, events.InputEvent):

        self._idle.poke()

    if not self.config.support_mouse and isinstance(event, events.MouseEvent):

        event.stop()

        event.prevent_default()

        return

    await super().on_event(event)

```


No `is_forwarded` extra condition is needed: a dropped event is never forwarded, so there is no bubbled re-entry; even if re-entry occurs, it is dropped again by the same condition.


### 2. `tests/test_architecture.py`: gate guard (text assertion, same style as T2 `test_editor_does_not_paint_widget_styles`)


```python

def test_support_mouse_gate_lives_in_app_on_event() -> None:

    """``support_mouse = false`` drops mouse events in ``YateApp.on_event``

    before ``super().on_event`` forwards them (issue IKJRFK): the gate

    must appear before the forward call in the source."""

    source = (YATE / "app.py").read_text(encoding="utf-8")

    assert "support_mouse" in source

    gate = source.index("support_mouse")

    forward = source.index("await super().on_event(event)")

    assert gate < forward

```


(The `YATE` constant is the existing repo-root handle in this test file; if the in-file constant name differs at execution time, adapt to the current state of this file.)


### 3. `tests/test_support_mouse.py` (new file; harness follows the run_test pattern of `tests/test_app_textual.py`; construct the disabled-state App with `YateApp(config=YateConfig(support_mouse=False))`, config shape per `yate/app.py:85-100`)


Case 1 `test_support_mouse_disabled_click_does_not_move_cursor`
- Setup: disabled-state App, tmp target file containing known text; `pilot.pause()`.
- Action: `pilot.click(EditorView, offset=(8, 0))`.
- Assertion: `buf.cursor == (0, 0)` (value unchanged before and after the click).


Case 2 `test_support_mouse_disabled_click_does_not_switch_tab`
- Setup: disabled-state App with two documents open (session.index == 0).
- Action: click the cell region of the second tab per the TabBar layout
  (offset within `app.editor.tabbar` region, computed at execution time using `build`'s
  region convention, chrome.py:52-87).
- Assertion: `app.editor.session.index == 0` unchanged.


Case 3 `test_support_mouse_disabled_click_does_not_open_explorer_file`
- Setup: disabled-state App with a directory as target (containing `a.txt`).
- Action: `pilot.click(...)` on the explorer file row.
- Assertion: `len(session.docs)` unchanged, `session.doc.path` unchanged.


Case 4 `test_support_mouse_enabled_click_moves_cursor` (positive control)
- Setup: default-config App (`support_mouse=True`), same tmp text.
- Action: same click as Case 1.
- Assertion: `buf.cursor == (0, 5)` (same convention as plan-c Case 8; here verifying
  the default gate lets it through).


Case 5 `test_support_mouse_disabled_wheel_does_not_scroll_terminal`
- Setup: disabled-state App, terminal opened and some simulated output produced (refer to
  the readiness/injection means in `tests/test_app_terminal.py`).
- Action: `pilot.hover` + wheel — inject via `pilot._post_mouse_events(
  [MouseScrollUp], widget=TerminalView)`.
- Assertion: terminal view's `_scroll` stays 0.


## IV. Verification Plan (wrap-up gate = full)


| Item | Command | Pass criterion |
|---|---|---|
| Gate cases | `.venv\Scripts\python.exe -m pytest tests/test_support_mouse.py -q` | Exit code 0, all 5 cases green |
| Architecture | `.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q` | All green (26 cases = 25 existing + this plan's guard) |
| Full regression | `.venv\Scripts\python.exe -m pytest tests/ -q` | Exit code 0 |
| Types | `.venv\Scripts\python.exe -m pyright yate/ tests/ tools/` | Zero diagnostics |
| Manual | rc writes `support_mouse = False` then launches: click/drag/wheel/double-click all no-op, keyboard editing unaffected; remove the line and restart to recover | Behavior matches §I semantics final decision |


## V. Risks and Rollback


- Risk: the gate also blocks the idle probe → avoided (poke is before the gate, order fixed).
- Risk: screensaver MouseMove becomes inert in disabled state → included in the semantics final decision (overview §三),
  full regression via `tests/test_screensaver.py` confirms no regression in non-disabled state.
- Risk: the text guard `gate < forward` is fragile if on_event is refactored in the future → same style as existing T2
  practice; failure prompts manual review, acceptable.
- Rollback: restore `yate/app.py`'s on_event and the two test files; the config field
  may remain harmlessly (plan-a rollback convention).


## VI. Wrap-up Backfill (for overview and this document)


1. Backfill the "Verification Plan" table with real results item by item (exit code, case count).
2. If any design deviation occurs during execution (e.g. the `_on_move` fallback is adopted,
   or the `MouseFlows` signature is shrunk), append a "Deviation Record" section after the
   "Risks and Rollback" section of the corresponding sub-plan document: deviation point + empirical evidence,
   and sync the wave table note in overview §四.
3. Commit-split suggestion: one commit group per wave (`feat(config): add support_mouse
   option` / `feat(panes): drag-resize via separator borders` /
   `feat(editor): mouse cursor & selection in the text area` /
   `feat(terminal): click to focus` / `feat(app): support_mouse gate`),
   following `git-commit-message.md` (English, `type(scope): subject`) and
   `misc-rules.md` §一 (PowerShell here-string multi-line commit body).
