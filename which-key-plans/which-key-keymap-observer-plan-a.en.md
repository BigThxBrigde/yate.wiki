# which-key sub-plan a: L1 key-state observation (pending_prefix + RESERVED_KEYS + F9 binding)

wave-1 (parallel with plan-b, plan-c; files are non-overlapping). Self-contained task brief: inputs, exclusive files, concrete changes, tests, acceptance, risks.

## Inputs (investigation facts)

- [keymaps/base.py](../../../yate/keymaps/base.py) — `Keymap` (:89-105) holds the `bindings` list and `_index` (raw key → `KeyBinding`); `handle_key` (:174-179) dispatches single keys; vsc is a stateless single-key map with no pending state.

- [keymaps/vim.py](../../../yate/keymaps/vim.py) — all pending-chord fields are instance fields (:96-111): `mode` / `op` / `prefix` / `count_str` / `pending_register` / `op_count` / `op_register`; `_clear_pending` (:249-254) clears them all. Typing-order convention: `"`register → count → operator → prefix (e.g. `"a2df`).

- [keymaps/vim.py](../../../yate/keymaps/vim.py) hardcodes consumption of keys before the binding-table lookup (bindings for these keys never take effect): `\x1b` (:459), `\x1bc` (:464), `\x07` (:469), `\x04` / `\x15` / `\x06` / `\x02` (:598-617), `\x12` (:588); digits `1`-`9` are always swallowed by count (:484-489), `0` only when count is non-empty. `<f1>`-`<f12>` still go through `lookup` via the `_FUNCTION_KEYS` branch (:218-227) and are not pre-empted.

  —— This constant is consumed by plan-b's conflict scan (`reserved` parameter), registered in this plan (same-file exclusive).

- [keymaps/vsc.py](../../../yate/keymaps/vsc.py) — the binding table uses the `_k` / `_raw` factories (:21-27); `<f1>`-`<f5>`, `<f8>` are taken, `<f6>`/`<f7>`/`<f9>`-`<f12>` are free.

- [keymaps/registry.py](../../../yate/keymaps/registry.py) — `KeymapSet.active` is the sole dispatcher (:55-58).

## Goals

1. `Keymap` gains a read-only observation hook `pending_prefix()`; vsc inherits the base class and always returns an empty string; vim overrides it to return the human-readable sequence of the current pending chord — the data source for which-key's live updates (consumed by wave-2's plan-d flow module).

2. The vim module exports `RESERVED_KEYS` (the set of raw keys hardcoded-consumed before the binding-table lookup), serving as the pre-emption fact source for plan-b's conflict scan.

3. Both keymaps register an `<f9>` → `toggle_whichkey` action-name binding (the action body is registered in plan-e; L1 holds only the name string, no new dependency edge).

## Non-goals

- No UI / callback notification in L1 (R4; the panel reads via L3 polling, see main plan alternative D, rejected).

- No conflict-scan module `conflicts.py` (belongs to plan-b, file-mutually-exclusive).

- No detection of "binding points to an unregistered action" (vim's binding table heavily uses pseudo-action names with spaces; static detection would necessarily false-positive, see main plan non-goals).

## Exclusive file list

| File | Action |
|---|---|
| `yate/keymaps/base.py` | modify |
| `yate/keymaps/vim.py` | modify |
| `yate/keymaps/vsc.py` | modify |
| `tests/test_vim_keymap.py` | append |
| `tests/test_vsc_keymap.py` | append |

## Concrete changes

### 1. [base.py](../../../yate/keymaps/base.py) — `Keymap` tail (after :204) add

```python

def pending_prefix(self) -> str:

    """The chord typed so far in human form (empty when nothing pends).



    Which-key surfaces read this after every dispatch to decide whether

    the pending-chord panel is visible.  The modeless base keymap never

    holds chord state, so it answers empty; stateful subclasses override.

    """

    return ""

```

### 2. [vim.py](../../../yate/keymaps/vim.py) — three places

2a. Module-level constants area (near `_FUNCTION_KEYS` definition :71) export:

```python

#: Raw keys consumed by _handle_normal before the binding table is

#: consulted, so a table entry on any of them would never dispatch.

#: ``0`` is only swallowed mid-count and stays bindable.

RESERVED_KEYS: frozenset[str] = frozenset(

    {"\x1b", "\x1bc", "\x07", "\x04", "\x15", "\x06", "\x02", "\x12",

     "1", "2", "3", "4", "5", "6", "7", "8", "9"}

)

```

2b. Inside `VimKeymap` (after `_clear_pending` :249) override the observation hook:

```python

@Override

def pending_prefix(self) -> str:

    """The vim chord typed so far, in binding-spec order (empty if none).



    Follows the typing order the dispatch accepts: register, count,

    operator, prefix (``"a2df``).  INSERT / VISUAL never hold chord state.

    """

    if self.mode is not VimMode.NORMAL:

        return ""



    parts: list[str] = []

    if self.pending_register == "":

        parts.append('"')

    if self.count_str:

        parts.append(self.count_str)

    if self.op is not None:

        parts.append(self.op)

    if self.prefix is not None:

        parts.append(self.prefix)



    return "".join(parts)

```

2c. `build_bindings` table tail (beside the `toggle_keymap` entry :198) add:

```python

KeyBinding(parse_key("<f9>"), "toggle_whichkey",

           "Toggle the which-key panel", HLP),

```

### 3. [vsc.py](../../../yate/keymaps/vsc.py) — `build_bindings` table tail (beside :119) add

```python

_k("<f9>", "toggle_whichkey", "Toggle the which-key panel", VIEW),

```

## New tests

### tests/test_vim_keymap.py append

| Case | Setup | Action | Assertion |
|---|---|---|---|
| `test_pending_prefix_empty_when_idle` | `VimKeymap()`, `ActionContext` + `KeyUi` (reuse existing fixture in this file) | call `pending_prefix()` initially | returns `""` |
| `test_pending_prefix_tracks_operator_then_prefix` | same as above | sequentially `handle_key(ctx, "2")`, `"d"`, `"f"` | assert `"2"`, `"2d"`, `"2df"` in order |
| `test_pending_prefix_tracks_register_wait` | same as above | after `handle_key(ctx, '"')` | returns `'"'`; after feeding `"a"`, back to `""` |
| `test_pending_prefix_empty_in_insert_mode` | enter insert (`handle_key(ctx, "i")`) | `pending_prefix()` | `""` |
| `test_f9_binding_toggles_whichkey_action` | same as above | `handle_key(ctx, parse_key("<f9>"))` | via `KeyUi.execute_action` record that `"toggle_whichkey"` was received (assert call args with test-double runner), returns `True` |
| `test_reserved_keys_match_hardcoded_consumers` | `VimKeymap()` has imported `RESERVED_KEYS` | assert the constant's contents | exactly contains `\x1b` / `\x04` and `1`-`9`, not `"0"`, not `<f1>` |

### tests/test_vsc_keymap.py append

| Case | Setup | Action | Assertion |
|---|---|---|---|
| `test_f9_binding_dispatches_toggle_action` | `VscKeymap()` + double runner | `handle_key(ctx, parse_key("<f9>"))` | runner receives `"toggle_whichkey"`, returns `True` |
| `test_pending_prefix_always_empty` | before/after any key | `pending_prefix()` | always `""` (inherited from base class, vsc does not override) |

## Acceptance commands (worktree venv)

```text

.venv\Scripts\python.exe -m pytest tests/test_vim_keymap.py tests/test_vsc_keymap.py tests/test_keymap_set.py -q --cov-fail-under=0

.venv\Scripts\python.exe -m pyright yate/keymaps/

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q --cov-fail-under=0

```

Pass criterion: all three commands exit 0; the architecture test confirms L1 imports zero UI (R4 guard `test_keymaps_services_and_models_stay_ui_free` still green).

## Risks and rollback

- `pending_prefix()` misses newly added chord shapes in the future: tests pin each shape; when a new chord is added, override it in sync (already written into the method docstring contract).

- `RESERVED_KEYS` collected too broadly causing false positives (`0` not included, `<f*>` not included both have line-number basis): the constant's contents are pinned by the case `test_reserved_keys_match_hardcoded_consumers`, and plan-b's `test_clean_table_reports_nothing` reverse-verifies no false hits.

- `<f9>` conflicts with an existing binding: vsc table `<f9>`-`<f12>` are free (input fact), vim goes through the `_FUNCTION_KEYS` lookup branch — both are empirically evidenced.

- Rollback: all changes in this sub-plan can be independently restored per file via `git checkout -- yate/keymaps/ tests/`, no migration state.
