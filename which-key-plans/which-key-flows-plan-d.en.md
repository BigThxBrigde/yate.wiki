# which-key Sub-plan d: L3 Flow Module (WhichKeyFlows)

wave-2 (serial, depends on wave-1's plan-a `pending_prefix()`, plan-b
`find_key_conflicts`, plan-c `WhichKeyPanel` all passing acceptance). Self-contained task brief.

## Inputs (investigation facts)

- vim suspended-state reading: `Keymap.pending_prefix()` delivered by plan-a (vim override, vsc always empty);
  ctrl+w suspended state: [window_flows.py](../../../yate/flows/window_flows.py)
  `window_pending` property (:155-158) and `_WINDOW_KEYS` (:32-37), second-key text at
  :183-186.

- Data shape for candidate computation of the binding table: `KeyBinding.key` is a vim-style spec string
  (`"dd"` / `"d{motion}"` / `"f{char}"` / `'"(a-z}'` / raw bytes);
  the human-readable form of a raw key goes through `keymaps.keys.key_name` (e.g. `\x04` → `<ctrl-d>`).

- Flow module onboarding checklist (§三.8, six steps; this plan takes step 1 naming; steps 2-5 wiring on the
  editor side belongs to plan-e) and naming discipline: `*Flows`; shared callback vocabulary `MessageFn` /
  `StateQuery` in [flows/__init__.py](../../../yate/flows/__init__.py).

- Description fallback strategy template: HelpScreen falls back to `str(binding.action)` when description is missing
  ([modals.py:77](../../../yate/editor_view/modals.py)).

- Conflict report data source: plan-b's `find_key_conflicts` / `format_conflicts` and
  plan-a's `VimKeymap.RESERVED_KEYS`.

- Panel push interface: plan-c's `WhichKeyPanel.show_entries(header, entries)` /
  `clear()` and `ChordEntry`.

- Architecture guard fact: R11 requires flows to register in `UI_FROZEN_FILES` before adding an
  `editor_view` import; that registration file `tests/test_architecture.py` is owned exclusively by plan-e
  (wave-3), so this plan's acceptance does **not run** the R11 coupling case (see notes in the acceptance section).

## Goal

Create a new L3 flow module `WhichKeyFlows` (~190 lines expected): translate the "active keymap's binding table +
suspended chord state" into panel entries and drive the panel — candidate-set computation + panel driving +
toggle pin state + conflict-report export; no rendering, does not hold an App handle.

## Non-goals

- Do not modify `Editor` (assembly / refresh hooks belong to plan-e), do not register built-in tables or the
  architecture allowlist (belongs to plan-e);
- No rendering (belongs to plan-c component); no yaterc config item;
- No prefix auto-popup in vsc mode (vsc has no prefix state, only pin mode, see main plan).

## Exclusive file list

| File | Action |
|---|---|
| `yate/flows/whichkey_flows.py` | Create |
| `tests/test_whichkey_flows.py` | Create |

## Specific changes

### [whichkey_flows.py](../../../yate/flows/whichkey_flows.py) — Create

Dependencies (all downward): `yate.flows` (MessageFn/StateQuery),
`yate.keymaps.conflicts`, `yate.keymaps.registry.KeymapSet`,
`yate.keymaps.keys.key_name`, `yate.editor_view.whichkey` (R11 freeze registration,
landed with plan-e), stdlib `tracing`.

```python

type PendingQuery = StateQuery          # window_flows.window_pending read-only probe



class WhichKeyFlows:

    """Drives the which-key panel from the active keymap's state."""



    def __init__(
        self,
        keymaps: KeymapSet,
        window_pending: StateQuery,
        panel: WhichKeyPanel,
        message: MessageFn,
    ) -> None: ...



    def refresh(self) -> None:
        """Recompute panel visibility after one dispatch (called per key)."""



    def toggle(self) -> None:
        """Pin / unpin the full keymap sheet (the <f9> / action entry)."""



    def conflicts_report(self) -> str:
        """The :check-keys report body for the active keymap."""

```

`refresh()` decision order (mutually exclusive, show the first hit):

1. `self._pinned` → full-table pin mode: `_sheet_entries()` renders in full grouped by binding-table
   `category` (fall back to `str(binding.action)` when description missing,
   same strategy as HelpScreen [modals.py:77](../../../yate/editor_view/modals.py)).

2. `self._window_pending()` → ctrl+w chord: render module-level constant
   `WINDOW_CHORDS: tuple[ChordEntry, ...]` (h/j/k/l/s/v/q/o/ctrl+w/+/-/</>/=
   fourteen entries, text consistent with [window_flows.py:183-186](../../../yate/flows/window_flows.py)
   prompt strings), header = `ctrl+w`.

3. `pending := self.keymaps.active.pending_prefix()` non-empty → candidate mode:
   `_candidates(pending)`, header = pending.

4. Otherwise → `panel.clear()`.

`_candidates(pending: str) -> list[ChordEntry]` matching rules (write into docstring):

- spec is raw bytes (non-printable first char) → expand to single step `key_name(raw)`;
- spec has printable first char → take first char as first step;
- an entry is selected iff `pending` is a **literal prefix** of the spec and the spec is strictly longer than
  pending (`spec.startswith(pending) and len(spec) > len(pending)`) —
  placeholder `{...}` only appears after the first char, so literal-prefix judgment is safe;
- dedupe by same key (keep the first occurrence); on empty result the entry list is empty (panel shows header only).

`toggle()`: flip the `self._pinned` boolean and immediately `refresh()`.

`conflicts_report()`: `find_key_conflicts(self.keymaps.active,
reserved=RESERVED_KEYS if self.keymaps.name == "vim" else frozenset())` →
`format_conflicts(self.keymaps.name, conflicts)`.

pyright strict full-signature annotations; module-level `log = tracing.get_logger(__name__)` (R12);
**does not hold an App handle** (guarded by `test_flow_modules_hold_no_app_handle`).

## New tests

### tests/test_whichkey_flows.py (create; reuse test_vim_keymap.py's
ActionContext/KeyUi double technique to construct keymaps, double panel records show_entries/clear calls)

| Case | Precondition | Action | Assertion |
|---|---|---|---|
| `test_refresh_shows_candidates_while_vim_chord_pending` | `VimKeymap` `KeymapSet` after receiving `"d"` | `flows.refresh()` | panel receives `show_entries("d", ...)`, entries include `dd` and `d{motion}` key labels |
| `test_refresh_clears_panel_when_idle` | no suspended state | `refresh()` | panel `clear` is called (double panel records the call) |
| `test_refresh_shows_window_chords_while_ctrlw_pending` | `window_pending` double returns `True` | `refresh()` | entry key set includes `q`, `s`, `v`, `ctrl+w`, header is `ctrl+w` |
| `test_candidates_exclude_completed_and_unrelated_specs` | pending `"d"` | `_candidates("d")` | includes `dd` / `d{motion}`; excludes `"doc start"` (spec `G`), excludes `y{motion}` |
| `test_refresh_prefers_pinned_sheet_over_pending` | pinned=True and pending `"d"` | `refresh()` | rendered as grouped full table (with category headers), not candidate mode |
| `test_toggle_flips_pin_and_clears_on_unpin` | initially unpinned | `toggle()` then `refresh()`; `toggle()` again then `refresh()` | first shows full table, second `clear` is called |
| `test_vsc_never_autoshows_without_pin` | `KeymapSet` active is vsc, unpinned | feed `d`, `"`, `2` key by key then `refresh()` | panel always receives `clear` (vsc has no suspended state) |
| `test_conflicts_report_uses_reserved_keys_only_for_vim` | construct two sets, vsc / vim, each containing a raw `"1"` binding | call `conflicts_report()` respectively | vsc report `no conflicts`; vim report includes `reserved` |
| `test_flow_holds_no_app_handle` | source static | AST assert module has no `self.app` attribute chain | assert passes (same semantics as guard 22, this module's regression) |

## Acceptance commands (worktree venv)

```text

.venv\Scripts\python.exe -m pytest tests/test_whichkey_flows.py -q --cov-fail-under=0

.venv\Scripts\python.exe -m pyright yate/flows/whichkey_flows.py

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q --cov-fail-under=0 -k "not test_collaborators_keep_widget_coupling_frozen"

```

Pass criterion: all three commands exit code 0. **Known timing**: this module imports
`yate.editor_view.whichkey`, while the R11 allowlist key is registered in wave-3 by plan-e in
`tests/test_architecture.py` (wave-1 confirmed `test_architecture.py` is not exclusive to this plan,
so exclude that coupling case with `-k`), hence plan-d acceptance does not include it; after plan-e registers,
re-green with the **full** architecture test (no `-k`) including negative drill.

## Risks and rollback

- R11 allowlist timing window (after this plan merges until before plan-e, full architecture test run will be red):
  explicitly declared in the acceptance section; wave discipline guarantees wave-3 follows immediately; if
  interrupted, roll back this file to restore the green gate.

- `refresh()` calls `_candidates` to scan the binding table every key: table ~60 entries O(n),
  no caching needed (no premature optimization); if hot-path degradation is measured in practice, revisit (recorded in backfill).

- Decision-order misalignment (e.g. pinned not prioritized): `test_refresh_prefers_pinned_sheet_over_pending`
  pins the order semantics.

- Rollback: deleting `whichkey_flows.py` takes it fully offline (no consumers before plan-e wiring),
  no migration state.
