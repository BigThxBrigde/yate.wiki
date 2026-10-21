# which-key UI redesign plan-c: L3 flow injection of `which_key_enabled` + doc sync + full gatekeeping

wave-2 (serial; depends on plan-a's `config.which_key` + `KNOWN_OPTIONS` /

`SET_APPLY["which_key"]`, and plan-b's panel UI and layout migration). A self-contained task brief.

## Input (investigation findings)

- The existing `WhichKeyFlows` ([yate/flows/whichkey_flows.py](../../yate/flows/whichkey_flows.py)

  lines 57-94) has a constructor signature

  `(keymaps, window_pending, panel, message)`; `refresh()` uses four mutually

  exclusive branches (pinned > ctrl+w > pending > clear), `toggle()` flips

  `_pinned` and calls `refresh()`.

- The L3 flow receives a `config: YateConfig` exemplar: [yate/flows/overlay_flows.py:36-81](../../yate/flows/overlay_flows.py)

  `OverlayFlows.__init__(..., config=YateConfig, ...)`; [yate/flows/mouse_flows.py:41-42](../../yate/flows/mouse_flows.py)

  `MouseFlows.handle_view_mouse` reads `self.config.support_mouse` (evaluated

  on every call, so `:set` takes effect immediately).

- editor wiring

  [yate/editor.py:317-326](../../yate/editor.py): inside `_build_key_ui` it

  constructs `WhichKeyFlows(keymaps=..., window_pending=..., panel=..., message=...)`,

  without passing `config`; `Editor.whichkey` is already declared as a class

  attribute at [editor.py:370](../../yate/editor.py).

- plan-a contract (see [plan-a §四.3](which-key-ui-redesign-plan-a.md)):

  `YateConfig.which_key: bool = True` field, `SET_APPLY["which_key"] =

  _apply_which_key`, and`_apply_which_key` internally calls `editor.whichkey.clear()`

  and `editor.refresh_ui()` — therefore `WhichKeyFlows` must provide a public

  `clear()` method within plan-c.

- plan-b contract (see [plan-b §一](which-key-ui-redesign-plan-b.md)):

  the panel API `show_entries(header, entries)` / `clear` is unchanged;

  `_PanelRecorder` in [tests/test_whichkey_flows.py](../../yate/tests/test_whichkey_flows.py)

  must keep its `clear` count.

- Bilingual manual

  [yate/docs/which-key.{en,zh}.md](../../yate/docs/which-key.en.md) currently

  describes the panel position in §1 (to be changed to "right-edge floating

  rounded-border panel"); the last item of §4 "Limitations" about yaterc

  persistence must be removed/revised (since plan-a has landed).

- CHANGELOG ([CHANGELOG.md](../../CHANGELOG.md) /

  [CHANGELOG.zh.md](../../CHANGELOG.zh.md)) most recent entry format: `- subject ([commit])`.

## Goals

1. `WhichKeyFlows.__init__` gains a `which_key_enabled: Callable[[], bool]`

   parameter (inject a `Callable` rather than the whole `YateConfig`, to stay

   consistent with the `MessageFn` / `StateQuery` injection model;

   `Callable[[], bool]` aligns semantically with the "capability injection" of

   §三.2, namely "state query = Editor-semantic Callable"). `refresh()` and

   `toggle()` read `which_key_enabled()` right at entry and short-circuit when

   disabled (no longer touch `_pinned`, no longer call `panel.*`).

2. `WhichKeyFlows` gains a public `clear()` method (plan-a calls

   `editor.whichkey.clear()` inside `_apply_which_key`; semantics equal

   `panel.clear()`, giving L4 a clean integration point).

3. `Editor._build_key_ui` wires

   `WhichKeyFlows(..., which_key_enabled=lambda: ed.config.which_key)`,

   and adds a `config` parameter to the signature following the existing

   `OverlayFlows` shape (same style as `overlay_flows.py`).

4. Bilingual manual

   [yate/docs/which-key.{en,zh}.md](../../yate/docs/which-key.en.md) sync:

   - §1 first paragraph: "at-a-glance keymap reference", "sits at the bottom

     of the window, directly above the status bar" becomes "floats on the

     right edge of the editor column, rounded border with a theme-tinted

     border title carrying the current chord or keymap name";

   - §4 "Limitations" last item removed (plan-a has landed the yaterc option).

5. CHANGELOG appends an entry (one English line and one Chinese line, right

   after the most recent 2026-10-19 entry):

   `- show the which-key panel as a right-edge floating box (rounded

      border, themed title) and add a \`which_key\` yaterc master switch

      ([commit])`.

6. Full gatekeeping: pyright / pytest / architecture tests / textual-pilot

   smoke test, all back to green.

## Non-goals

- Do not change the `refresh()` four-branch decision order, nor the

  `_candidates` / `_sheet_entries` / `WINDOW_CHORDS` implementations (the data

  API and existing behavioral semantics stay unchanged).

- Do not touch plan-a / plan-b implementation details; this plan only reads

  their outputs.

- Do not add end-to-end pilot cases beyond plan-b's existing cases (keep the

  textual-pilot smoke test for black-box verification in the "acceptance

  commands" section).

- Do not touch `Keymap.chord_hints()` / `RESERVED_KEYS` (the hardcoded-hints

  batch output is already frozen).

- Do not persist `_pinned` state (unpinned on restart; independent of the

  `which_key = False` state).

## Exclusive file list

| File | Action |
|---|---|
| `yate/flows/whichkey_flows.py` | `__init__` gains `which_key_enabled: Callable[[], bool]` parameter; `refresh` and `toggle` short-circuit at entry; new public `clear()` method added |
| `yate/editor.py` | Inside `_build_key_ui`, `WhichKeyFlows(...)` gains `which_key_enabled=lambda: ed.config.which_key` |
| `tests/test_whichkey_flows.py` | `_make_flows` defaults `which_key_enabled=lambda: True`; 3 new cases added (refresh when disabled + toggle when disabled + enable behavior unchanged) |
| `yate/docs/which-key.en.md` | §1 first-paragraph wording; §4 last item removed |
| `yate/docs/which-key.zh.md` | Same as above |
| `CHANGELOG.md` | Append one English and one Chinese line |
| `CHANGELOG.zh.md` | Same as above |

## Detailed changes

### 1. [flows/whichkey_flows.py](../../yate/flows/whichkey_flows.py)

```python

"""Which-key flow: keymap state translated into panel pushes (L3).



The editor constructs this module with the active :class:`KeymapSet`,

a read-only probe of the vim ``ctrl+w`` chord state, the which-key

panel, the message line and a master-switch predicate over the

yaterc ``which_key`` option.  :meth:`WhichKeyFlows.refresh` recomputes

the panel after every dispatch: pinned full sheet, ``ctrl+w`` chord,

pending-chord candidates, otherwise hidden.  The master-switch

predicate is read on every entry (so a mid-session ``:set

which_key=off`` takes effect on the next refresh) and short-circuits

all four branches.  No rendering here (the panel owns that) and no

App handle (capability injection, issue IKJB0Q).

"""





from __future__ import annotations





from collections.abc import Callable





# (... existing imports ...)





#: Predicate over the yaterc ``which_key`` master switch; evaluated on

#: every :meth:`refresh` / :meth:`toggle` entry so a mid-session ``:set

#: which_key=off`` takes effect immediately.  Returning ``False`` hides

#: the panel and turns F9 into a no-op (the pinned state is preserved,

#: re-enabling restores it).

type EnabledPredicate = Callable[[], bool]





class WhichKeyFlows:

    """Drives the which-key panel from the active keymap's state."""



    def __init__(

        self,

        keymaps: KeymapSet,

        window_pending: StateQuery,

        panel: WhichKeyPanel,

        message: MessageFn,

        which_key_enabled: EnabledPredicate,

    ) -> None:

        self.keymaps = keymaps

        # Read-only probe: the ctrl+w chord state lives in window_flows.

        self._window_pending = window_pending

        self._panel = panel

        # Editor-owned message line, injected for user-facing notices.

        self._message = message

        # Master switch predicate (lambda over ``editor.config.which_key``).

        self._enabled = which_key_enabled

        self._pinned = False



    def refresh(self) -> None:

        """Recompute panel visibility after one dispatch (called per key).



        Master-switch short-circuit: with ``which_key = False`` the panel

        is hidden unconditionally (no-op regardless of pending chord /

        ``ctrl+w`` / pin state).  The four branches are otherwise mutually

        exclusive, first hit wins: the pinned full sheet, the pending

        ``ctrl+w`` window chord, the pending-chord candidates; with none

        of them the panel hides.

        """

        if not self._enabled():

            self._panel.clear()

            return

        if self._pinned:

            self._panel.show_entries(

                self.keymaps.name, self._sheet_entries()

            )

            return

        if self._window_pending():

            self._panel.show_entries("ctrl+w", WINDOW_CHORDS)

            return

        if pending := self.keymaps.active.pending_prefix():

            self._panel.show_entries(pending, self._candidates(pending))

            return

        self._panel.clear()



    def toggle(self) -> None:

        """Pin / unpin the full keymap sheet (the <f9> / action entry).



        Master-switch short-circuit: with ``which_key = False`` this is

        a no-op (the pinned state is preserved so re-enabling restores

        the sheet).

        """

        if not self._enabled():

            return

        self._pinned = not self._pinned

        self.refresh()



    def clear(self) -> None:

        """Hide the panel unconditionally (used by ``:set which_key=off``).



        Public entry point so ``commands._apply_which_key`` can hide the

        panel without reaching for ``panel`` (the flow module owns the

        panel reference).

        """

        self._panel.clear()



    def conflicts_report(self) -> str:

        # (unchanged)

        ...

```

Key change list (line numbers refer to the rewritten code):

- `:8-18` docstring gains master-switch description;

- `:31-35` new `type EnabledPredicate = Callable[[], bool]`;

- `:48-58` `__init__` gains `which_key_enabled: EnabledPredicate` parameter and

  `self._enabled`;

- `:60-78` `refresh()` entry `if not self._enabled(): panel.clear(); return`;

- `:80-89` `toggle()` entry `if not self._enabled(): return` (**does not modify**

  `_pinned`, preserving the pinned state for restoration after re-enabling);

- `:91-99` new `clear()` public method (for plan-a integration).

### 2. [editor.py](../../yate/editor.py)

`:317-322` adjust the `WhichKeyFlows(...)` construction inside `_build_key_ui`:

```diff

     ed.whichkey = WhichKeyFlows(

         keymaps=ed.keymaps,

         window_pending=lambda: ed.window_flows.window_pending,

         panel=ed.which_key_panel,

         message=ed.message,

+        which_key_enabled=lambda: ed.config.which_key,

     )

```

> `ed.config.which_key` is already accessible on the `Editor` instance (`Editor`

> holds a `self.config` field, injected by `YateApp.__init__`; already written by

> `_apply_which_key`). The lambda re-reads on every `refresh` / `toggle`, so

> `:set which_key=off` takes effect immediately. The `editor.whichkey.clear()`

> call inside `_apply_which_key` is valid because plan-c provides `clear()`

> (pyright reports no `attr-defined`).

### 3. [tests/test_whichkey_flows.py](../../yate/tests/test_whichkey_flows.py)

`_make_flows` default parameter gains `which_key_enabled=lambda: True`:

```python

def _make_flows(

    keymaps: KeymapSet,

    window_pending: StateQuery = lambda: False,

    which_key_enabled: Callable[[], bool] = lambda: True,

) -> tuple[WhichKeyFlows, _PanelRecorder]:

    """Build the flow over a recording panel (message line kept inert)."""

    panel = _PanelRecorder()

    flows = WhichKeyFlows(

        keymaps=keymaps,

        window_pending=window_pending,

        panel=cast(WhichKeyPanel, panel),

        message=lambda _text, _kind: None,

        which_key_enabled=which_key_enabled,

    )

    return flows, panel

```

3 new cases added:

```python

def test_refresh_hides_panel_when_which_key_disabled() -> None:

    """Master switch off -> every refresh hides the panel."""

    vim = VimKeymap()

    flows, panel = _make_flows(

        KeymapSet({"vim": vim}, "vim"),

        which_key_enabled=lambda: False,

    )

    # Idle case: refresh hides.

    flows.refresh()

    assert panel.last == "clear"

    # Pending-case: still hides (master switch overrides everything).

    ctx = make_action_context()

    assert vim.handle_key(ctx, "d") is True

    flows.refresh()

    assert panel.last == "clear"

    # Ctrl+w case: still hides.

    flows._window_pending = lambda: True  # type: ignore[assignment]

    flows.refresh()

    assert panel.last == "clear"

    # Pinned case: still hides.

    flows.toggle()

    flows.refresh()

    assert panel.last == "clear"





def test_toggle_noop_when_which_key_disabled() -> None:

    """Master switch off -> toggle preserves the pinned state for later."""

    vim = VimKeymap()

    flows, panel = _make_flows(

        KeymapSet({"vim": vim}, "vim"),

        which_key_enabled=lambda: False,

    )

    flows.toggle()        # would pin (in enabled mode)

    flows.refresh()       # disabled, panel stays clear

    assert panel.last == "clear"

    # Re-enable: the previously toggled pinned state must surface.

    flows._enabled = lambda: True  # type: ignore[attr-defined]

    flows.refresh()

    assert panel.last == "show"

    header, entries = panel.shown[-1]

    assert header == "vim"

    assert len(entries) == len(vim.bindings)





def test_clear_method_hides_panel_unconditionally() -> None:

    """``WhichKeyFlows.clear`` delegates to the panel and is callable

    from outside the flow (used by :set which_key=off)."""

    vim = VimKeymap()

    flows, panel = _make_flows(KeymapSet({"vim": vim}, "vim"))

    flows.toggle()

    flows.refresh()

    assert panel.last == "show"

    flows.clear()

    assert panel.last == "clear"

    assert panel.clears >= 1

```

### 4. [which-key.{en,zh}.md](../../yate/docs/which-key.en.md) — sync

**en** §1 opening paragraph:

```diff

-The which-key panel is yate's at-a-glance keymap reference. While a key

-chord is still being typed it lists every valid next key with its

-description; it can also be pinned as a full, category-grouped keymap

-sheet. The panel sits at the bottom of the window, directly above the

-status bar, never takes focus, and never swallows keystrokes.

+The which-key panel is yate's at-a-glance keymap reference. While a key

+chord is still being typed it lists every valid next key with its

+description; it can also be pinned as a full, category-grouped keymap

+sheet. The panel floats on the right edge of the editor column as a

+rounded box; the border title carries the current chord or keymap

+name, both coloured by the active theme. It never takes focus and

+never swallows keystrokes. Set ``which_key = False`` in your yaterc

+to hide it entirely.

```

**en** §4 "Limitations" last item removed (changed to cite the yaterc manual):

```diff

-* **No yaterc persistence yet** -- there is no yaterc option to configure

-  the which-key panel, and the pinned state is not persisted: after a

-  restart the sheet starts unpinned. Both are out of scope for now.

+* **Pinned state is not persisted** -- the pinned state lives in

+  ``WhichKeyFlows`` only, so after a restart the sheet starts

+  unpinned.

```

### 5. [which-key.zh.md](../../yate/docs/which-key.zh.md) — sync

Translate into the same shape as §4 (keep all original wording such as

"自动弹出" / "钉住式速查"; only replace the position description + remove the

last item).

### 6. [CHANGELOG.md](../../CHANGELOG.md) / [CHANGELOG.zh.md](../../CHANGELOG.zh.md)

Append right after the most recent entry (planned as the 2026-10-19

hardcoded-hints line):

```markdown

- show the which-key panel as a right-edge floating box (rounded border, themed title) and add a `which_key` yaterc master switch ([commit])

```

Chinese version:

```markdown

- which-key 面板改为编辑区右侧浮动圆角边框（主题色标题），新增 `which_key` yaterc 总开关 ([commit])

```

> `[commit]` is a placeholder to be filled with the real SHA after execution.

## New tests (summary)

| File | Case | Verification target |
|---|---|---|
| `tests/test_whichkey_flows.py` | `test_refresh_hides_panel_when_which_key_disabled` | When `which_key_enabled()` returns `False`, all four branches (idle / pending / ctrl+w / pinned) `clear` unconditionally |
| Same | `test_toggle_noop_when_which_key_disabled` | `toggle()` does not modify `_pinned`, and shows the pinned state immediately upon re-enabling |
| Same | `test_clear_method_hides_panel_unconditionally` | The public `clear()` method can hide the panel directly |

## Acceptance commands (worktree venv, full gatekeeping)

```text

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

.venv\Scripts\python.exe -m pytest tests/ -q

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q

```

Pass criteria:

- pyright 0 diagnostics (including `_apply_which_key` calling `editor.whichkey.clear()` /

  `editor.refresh_ui()`, where plan-c provides the former and `refresh_ui` already

  exists at [editor.py:598+](../../yate/editor.py));

- `pytest tests/ -q` all green (including `test_whichkey_panel.py` 10 cases +

  `test_whichkey_flows.py` 12 cases = 22 task-related cases + 35 architecture cases);

- all 35 architecture cases keep passing: `test_no_unregistered_upward_imports`,

  `test_collaborators_keep_widget_coupling_frozen`,

  `test_flow_modules_hold_no_app_handle`, `test_no_class_level_scrollbar_renderer_patch`,

  `test_editor_does_not_paint_widget_styles`, etc.;

- bilingual docs are literally in sync (the key sentence in §1 of both the

  English and Chinese versions is a mutual translation).

Smoke test (textual-pilot, verifying manual §1 matches actual rendering):

```python

# scripts/which_key_smoke.py (one-off script, deleted after running)

# Launch YateApp(config=YateConfig(keymap="vim")), pilot presses d / d / F9 in order,

# screenshot each step, assert: (1) panel hugs the right edge (panel pixels within

# the right 4-6 columns of the screenshot); (2) the top border carries the breadcrumb

# title 'd' / 'vim'; (3) theme color switches with set_theme.

```

## Risks and rollback

- **Risk A: `_pinned` state is ignored during the disabled period** — design

  trade-off: keep `_pinned` (do not reset) so the pinned state is restored

  immediately upon re-enabling. Users perceiving "I pinned it last time, it's

  still there after restore" is a good property and is outside the doc's

  promised scope. The doc's explicit "pinned state lives in memory, not

  persisted across restarts" already covers this.

- **Risk B: `WhichKeyFlows.clear()` and `WhichKeyPanel.clear()` share the same

  name** — plan-b's `Panel.clear()` is a private contract (the same-named method

  is a thin wrapper for the L3 flow calling the L2 component), while

  `WhichKeyFlows.clear()` is the entry point for L4 `commands` calling L3; the

  layering is clear; pyright does not confuse them (typing annotates

  `panel: WhichKeyPanel`).

- **Risk C: the `enabled` predicate reads `config.which_key` on every call** —

  same pattern as `MouseFlows` reading `self.config.support_mouse`, no

  performance impact.

- **Rollback**: landed as a single commit, `git revert` reverts it;

  `flows/whichkey_flows.py` and the `editor.py` wiring are decoupled (the former

  can be reverted independently, the latter only needs a 1-line change).

## Flow diagram

```mermaid

flowchart LR

    A["editor.config.which_key<br/>yaterc + :set"] -->|"lambda"| B["WhichKeyFlows._enabled"]

    B --> C{"refresh()"}

    C -->|False| D["panel.clear + return"]

    C -->|True| E["pinned > ctrl+w > pending > clear"]

    F["commands._apply_which_key"] --> G["WhichKeyFlows.clear<br/>(plan-c public method)"]

    F --> A

    style A fill:#bbdefb,color:#0d47a1

    style B fill:#c8e6c9,color:#1a5e20

```
