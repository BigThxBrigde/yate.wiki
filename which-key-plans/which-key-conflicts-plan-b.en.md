# which-key sub-plan b: L1 conflict scan (keymaps/conflicts.py)

wave-1 (parallel with plan-a, plan-c; files do not overlap). Self-contained task brief: inputs, exclusive files, concrete changes, tests, acceptance, risks.

## Inputs (investigation facts)

- `Keymap` in [keymaps/base.py](../../../yate/keymaps/base.py): `bindings` list (table order is registration order) and `_index` (raw key → `KeyBinding`, where a later entry shadows an earlier one); `add_binding` replaces in place (same raw keeps only one entry; normal registration produces no duplicates).

- Raw keys pre-empted by vim's hard-coded branches (the `reserved` fact source for scanning; the constant itself is registered in plan-a's `vim.py`. This plan only consumes it as a `reserved: frozenset[str]` parameter and does not import `vim.RESERVED_KEYS`): `\x1b`, `\x1bc`, `\x07`, `\x04`, `\x15`, `\x06`, `\x02`, `\x12` and `1`-`9` (line numbers see plan-a's Inputs section).

- Raw keys' human-readable form via `key_name` in [keymaps/keys.py](../../../yate/keymaps/keys.py) (e.g. `\x1b` → `<esc>`, `\x04` → `<ctrl-d>`).

- Report consumer: L3 `:check-keys` command (wired in plan-e), form referencing the `format_report` text report in [diagnostics.py](../../../yate/diagnostics.py) (pure function, zero UI).

- Constraint: R4 — `keymaps/*` must not import `editor_view`; this module is pure logic and naturally satisfies it.

## Goal

Add a pure-logic module `yate/keymaps/conflicts.py` (~110 lines expected): perform two kinds of conflict scans (duplicate / reserved) over a `Keymap`'s binding table and format the report; L1 has zero UI imports.

plan-d in wave-2 will assemble the `:check-keys` report body using `find_key_conflicts` + `format_conflicts`.

## Non-goals

- Do not import `yate.keymaps.vim` (`reserved` is injected by the caller per keymap name, keeping the module decoupled from specific keymaps and ensuring it can run in parallel with plan-a within wave-1).

- Do not detect "bindings pointing to unregistered actions" (see main plan Non-goals).

- Do not implement observation hooks / F9 binding (goes to plan-a), and do not wire up report output (goes to plan-d / plan-e).

## Exclusive file list

| File | Action |
|---|---|
| `yate/keymaps/conflicts.py` | New |
| `tests/test_keymaps_conflicts.py` | New |

## Concrete changes

### [conflicts.py](../../../yate/keymaps/conflicts.py) — New

Single responsibility: scan a `Keymap`'s binding table and format the report; import only `yate.keymaps.base` (same-package absolute import, `test_no_relative_imports`), `yate.keymaps.keys.key_name`, and stdlib `collections.Counter`.

Signature and semantics are authoritative; write the docstring in full per python-coding-style §二:

```python

@dataclass(frozen=True)

class KeyConflict:

    """One detected keymap conflict and the bindings that collide."""

    raw: str                     # the colliding raw key

    reason: Literal["duplicate", "reserved"]

    bindings: tuple[KeyBinding, ...]   # every table entry involved



def find_key_conflicts(

    keymap: Keymap, reserved: frozenset[str] = frozenset(),

) -> list[KeyConflict]:

    """Scan *keymap*'s binding table; sorted by ``key_name(raw)``.



    ``duplicate``: the same raw key appears twice in ``bindings`` -- the

    later entry shadows the earlier one in ``_index``.  ``reserved``: the

    raw key is consumed before the table is consulted (e.g. vim's

    RESERVED_KEYS), so the binding can never dispatch.  Bindings

    registered through ``add_binding`` replace in place and are reported

    only if the table still holds a stale twin.



    """



def format_conflicts(

    keymap_name: str, conflicts: list[KeyConflict],

) -> str:

    """The ``:check-keys`` report body (human text, no UI imports)."""

```

Judgment and format details:

- `duplicate` is judged using `Counter(b.key for b in keymap.bindings)`; `reserved` is judged by `b.key in reserved`; when the same raw hits both categories, output two conflicts;

- Sort by `key_name(raw)` ascending (a duplicate entry for the same raw is placed before reserved);

- Report line format: `<key>  <reason>  action1 -> action2`, with a header `keymap: <name> -- N conflict(s)`; when there are no conflicts, output `keymap: <name> -- no conflicts`.

## New tests

### tests/test_keymaps_conflicts.py (New, pure logic, no Textual; the reserved set is always built from literals and does not import `vim.RESERVED_KEYS` — ensuring this test is independently green while running in parallel with plan-a within wave-1)

| Case | Setup | Action | Assertion |
|---|---|---|---|
| `test_duplicate_raw_key_is_reported` | Manually construct a `Keymap` subclass whose `build_bindings` returns two `KeyBinding("x", "a1", ...)` and `KeyBinding("x", "a2", ...)` with the same raw | `find_key_conflicts(km)` | Exactly 1 conflict, `reason == "duplicate"`, both `bindings` present and in table order |
| `test_reserved_key_binding_is_reported` | The above table, plus an extra `KeyBinding("1", "x")` | `find_key_conflicts(km, reserved=frozenset({"1"}))` | Contains a `reserved` conflict with raw `"1"`, whose `bindings` includes that table entry |
| `test_clean_table_reports_nothing` | `VscKeymap()` (no duplicates in table, no reserved passed) | `find_key_conflicts(vsc)` | Returns `[]` |
| `test_conflicts_sorted_by_key_label` | Construct two reserved conflicts with raw `"\x1b"` and `"zz"` | `find_key_conflicts` | The first label `<esc>` comes before `z` |
| `test_format_conflicts_lists_actions` | The duplicate conflict above | `format_conflicts("vim", conflicts)` | Text contains `keymap: vim`, `x`, `a1`, `a2`; empty-table input contains `no conflicts` |

## Acceptance commands (worktree venv)

```text

.venv\Scripts\python.exe -m pytest tests/test_keymaps_conflicts.py -q --cov-fail-under=0

.venv\Scripts\python.exe -m pyright yate/keymaps/

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q --cov-fail-under=0

```

Pass criterion: all three commands exit with code 0; `test_clean_table_reports_nothing` proves zero false positives against the live `VscKeymap` table; the architecture test confirms R4 (`keymaps/` UI-free) still green.

## Risks and rollback

- The `reserved` parameterization may cause the caller to omit it (vim omitting it → missing reserved-class reports): the integration check is captured in plan-d's `test_conflicts_report_uses_reserved_keys_only_for_vim` (wave-2, depends on plan-a's constants landing first).

- `duplicate` false-positive on `add_binding`'s normal replacement: `add_binding` replaces in place and leaves no twin, verified inversely by `test_clean_table_reports_nothing`.

- Rollback: deleting `conflicts.py` takes it fully offline (no consumers before plan-d is wired), with no migration state.
