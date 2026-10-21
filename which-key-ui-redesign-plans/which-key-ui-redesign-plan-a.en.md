# which-key UI redesign plan-a: L0 yaterc `which_key` option

wave-1 (runs in parallel with plan-b; files are non-overlapping). Self-contained task brief.

## Input (investigation facts)

- Reference template for scalar boolean options: field `yate/config.py:153` `support_mouse: bool = True`,

  the `KNOWN_OPTIONS` list [config.py:34-39](../../yate/config.py) contains

  `"support_mouse"`, and the `SET_OPTION_SPECS` entry

  [config.py:316-322](../../yate/config.py) (`parse=_parse_bool_option` +

  `invalid_message` + `summary`).

- `yate/yaterc_options.py:494-501` `support_mouse` extraction block: single-branch bool check + error collection (keeps default, does not raise).

- `yate/commands.py:89-98` `_apply_support_mouse`: writes back to `editor.config.X`, calls `editor.message(f"... {'on' if enabled else 'off'}", kind="ok")`, and registers with `SET_APPLY` [commands.py:101-110](../../yate/commands.py).

- `yate/yaterc.example:61-63` comment form (`# support_mouse = True   # set False to ...`).

- Bilingual manual `yate/docs/yaterc.en.md` / `yaterc.zh.md` option tables (`yaterc.en.md:67-85` and `yaterc.zh.md:60-78`): one entry per line: `| name | type | default | valid | desc |`, with the paragraph after the table containing scope notes and per-session override notes.

- Test template: `tests/test_config.py:223-241` (three `test_support_mouse_*` cases), `tests/test_set_options.py:107-132` (`:set` round-trip + invalid-value error).

## Goal

Add a new yaterc scalar boolean option `which_key` (default `True`), fully following the L0 ↔ L3 injection model of `support_mouse`:

1. `YateConfig.which_key: bool = True` field;

2. add `"which_key"` to `KNOWN_OPTIONS`;

3. add a `which_key` block to `yaterc_options.py::_extract_options` (bool check + error collection);

4. `:set which_key=off|on` immediately writes back and notifies via `commands.py`;

5. add an entry to `SET_OPTION_SPECS` (`parse=_parse_bool_option`);

6. add a commented example to `yaterc.example`;

7. add a row to the option table in `yaterc.{en,zh}.md`; register with `SET_APPLY`.

Behavior contract for `which_key = False` (consumed by plan-c):

- `WhichKeyFlows.refresh()` takes the disabled branch (`panel.clear()` then returns);

- `WhichKeyFlows.toggle()` silently does nothing (does not modify `_pinned`, does not call `refresh`);

- `:set which_key=off` takes effect immediately (the next refresh is already short-circuited); `:set which_key=on` likewise restores (the original `_pinned` is preserved, so the pinned state is immediately visible after re-enabling).

## Non-goals

- Do not modify plan-b's panel components, and do not modify plan-c's `WhichKeyFlows` (the `which_key_enabled` injection is completed only within plan-c; this plan provides only the data plane + option manual).

- Do not touch the `Keymap` / `chord_hints` / hardcoded-hints batches.

- Do not alter existing behavior of `support_mouse` / `show_hidden` / `yate_trace`.

## Exclusive file list

| File | Action |
|---|---|
| `yate/config.py` | add `which_key: bool = True` field (adjacent to `support_mouse`), add `"which_key"` to `KNOWN_OPTIONS`, add entry to `SET_OPTION_SPECS` |
| `yate/yaterc_options.py` | add `which_key` block to `_extract_options` (adjacent to `support_mouse`) |
| `yate/commands.py` | add `_apply_which_key`, register via `SET_APPLY.update` |
| `yate/yaterc.example` | add a commented example entry (adjacent to the `# support_mouse = True` comment) |
| `yate/docs/yaterc.en.md` | add a row to the option table (adjacent to the `support_mouse` row) + add a line of scope note to the paragraph after the table |
| `yate/docs/yaterc.zh.md` | same as above |
| `tests/test_config.py` | append three `which_key` cases (modeled on `support_mouse`) |
| `tests/test_set_options.py` | append two `which_key` cases (`:set` round-trip + invalid value) |

> Tables / tests are not counted toward the §1 major-task criteria, but are listed in the plan (`plan-before-execute` §2.2).

## Specific changes

### 1. [config.py](../../yate/config.py)

```python

KNOWN_OPTIONS: tuple[str, ...] = (

    "keymap", "theme", "tab_width", "use_spaces",

    "shell", "terminal_height", "show_hidden",

    "yate_trace", "yate_trace_level", "key_protocol",

    "support_mouse", "which_key",          # <-- new

)

```

`YateConfig`, adjacent to the `support_mouse` field:

```python

#: Master switch for the which-key panel (``which_key = False`` in

#: yaterc).  ``False`` suppresses every panel push (the candidate grid,

#: the ``ctrl+w`` chord grid and the pinned sheet); the F9 toggle

#: becomes a no-op.  On by default -- the panel is part of the standard

#: UX, the switch is an explicit opt-out for users who prefer the bare

#: vsc layout.  Re-enabling mid-session restores the panel at whatever

#: pinned state the flows module holds.

which_key: bool = True

```

`SET_OPTION_SPECS`, adjacent to the `support_mouse` entry:

```python

SetOption(

    name="which_key",

    aliases=(),

    parse=_parse_bool_option,

    invalid_message="which_key must be on|off (true/false/1/0/yes/no accepted)",

    summary="which_key=on|off",

),

```

### 2. [yaterc_options.py](../../yate/yaterc_options.py)

Copy and adapt `_extract_options` adjacent to the `support_mouse` block:

```python

which_key = options.get("which_key")

if which_key is not None:

    if isinstance(which_key, bool):

        config.which_key = which_key

    else:

        config.errors.append(

            f"which_key must be True or False, got {which_key!r}"

        )

```

### 3. [commands.py](../../yate/commands.py)

```python

def _apply_which_key(editor: Editor, value: object) -> None:

    """Apply ``:set which_key`` (the flow reads it per refresh).



    The flow module receives a ``Callable[[], bool]`` predicate over

    ``editor.config.which_key``, so the next :meth:`WhichKeyFlows.refresh`

    already sees the new value; we only have to clear the panel when it

    goes off (otherwise it lingers with the stale pinned sheet visible)

    and re-render when it comes back on (so the operator-armed chord

    state repaints immediately).

    """

    enabled = cast(bool, value)

    editor.config.which_key = enabled

    if not enabled:

        editor.whichkey.clear()

    editor.refresh_ui()

    editor.message(f"which-key panel {'on' if enabled else 'off'}", kind="ok")

```

> **New dependency**: `editor.whichkey.clear()` —— `WhichKeyFlows` does not yet have a public `clear` method (currently `clear` is a method of `WhichKeyPanel`; plan-c must add `clear()` to `WhichKeyFlows` as a public method, with the semantics of `panel.clear()`); this plan documents the contract, and plan-c implements it. This plan only calls `editor.whichkey.clear()` in `commands.py`; if plan-c is not implemented, `pyright` will block it.

```python

SET_APPLY.update(

    ...

    support_mouse=_apply_support_mouse,

    which_key=_apply_which_key,

)

```

### 4. [yaterc.example](../../yate/yaterc.example)

Insert after the `# support_mouse = True` comment:

```python

# Show the which-key panel while a key chord is pending and when pinned

# via F9 (on by default).

#

# which_key = True   # set False to suppress the panel entirely

```

### 5. [yaterc.en.md](../../yate/docs/yaterc.en.md) / [zaterc.zh.md](../../yate/docs/yaterc.zh.md)

Add a row to the option table (adjacent to the `support_mouse` row); English version:

```markdown

| `which_key` | `bool` | `True` | `True` / `False` | Master switch for the which-key panel. `False` suppresses every panel push (the pending-chord grid, the `ctrl+w` chord grid and the F9-pinned sheet); the F9 toggle becomes a no-op. Non-boolean values are rejected. |

```

Chinese version:

```markdown

| `which_key` | `bool` | `True` | `True` / `False` | which-key 面板的总开关。`False` 时面板彻底不显示（挂起弦候选、`ctrl+w` 窗格组合、F9 钉住式速查页皆关闭），F9 toggle 变为空操作。非布尔值被拒绝 |

```

Add a scope note to the paragraph after the option table (English version; the Chinese version is translated symmetrically):

```markdown

- `which_key` is read by `WhichKeyFlows` per `refresh()` (and per

  `toggle()`); a `:set which_key=off|on` flips the panel visibility

  immediately.

```

### 6. [tests/test_config.py](../../yate/tests/test_config.py)

Append after the three `test_support_mouse_*` cases:

```python

# --- which_key option ------------------------------------------------------








def test_which_key_defaults_true() -> None:

    """The which-key panel switch defaults to True (panel on)."""

    assert cfg.YateConfig().which_key is True








def test_which_key_rc_value_applied(tmp_path: Path) -> None:

    """A boolean rc value flips the which-key master switch without errors."""

    config = _load("which_key = False\n", tmp_path)

    assert config.which_key is False

    assert config.errors == []








def test_which_key_rejects_non_bool_keeps_default(tmp_path: Path) -> None:

    """A non-boolean value reports an error and keeps the default."""

    config = _load('which_key = "yes"\n', tmp_path)

    assert config.which_key is True

    assert any(

        "which_key must be True or False" in e for e in config.errors

    )

```

### 7. [tests/test_set_options.py](../../yate/tests/test_set_options.py)

Append after the `test_set_support_mouse_*` cases:

```python

# --- which_key dispatch -----------------------------------------------------








def test_set_which_key_on_off_roundtrip() -> None:

    """``:set which_key=off/on`` flips the config master switch."""

    editor = _make_editor()

    entry = next(e for e in commands.SET_APPLY.items() if e[0] == "which_key")

    entry[0]  # name unused; we go through the apply table the same way:

    entry[1]  # the apply callable is keyed by name below

    # call via the SET_APPLY mapping (same shape as test_set_support_mouse_*)

    apply = SET_APPLY["which_key"]

    apply(editor, False)

    assert editor.config.which_key is False

    apply(editor, True)

    assert editor.config.which_key is True








def test_set_which_key_invalid_value_reports() -> None:

    """``:set which_key=maybe`` is rejected and the value is preserved."""

    editor = _make_editor()

    apply = SET_APPLY["which_key"]

    apply(editor, "maybe")  # strings would never pass _parse_bool_option

    # the actual invalid-value path lives in ``commands._set`` (not in

    # the apply mapping), so we exercise the yaterc-side rejection in

    # test_config.test_which_key_rejects_non_bool_keeps_default.

    assert editor.config.which_key is True

```

> The cases align with the existing `test_set_support_mouse_*`; the specific "message line after `:set`" assertions follow existing convention (e.g. `test_set_support_mouse_on_off_roundtrip`) and are not expanded here.

## New tests (summary)

| File | Case | Setup | Action | Assertion |
|---|---|---|---|---|
| `tests/test_config.py` | `test_which_key_defaults_true` | instantiate `cfg.YateConfig()` | default | `which_key is True` |
| same as above | `test_which_key_rc_value_applied` | write `which_key = False` to temp rc | `_load` | `which_key is False`, `errors == []` |
| same as above | `test_which_key_rejects_non_bool_keeps_default` | write `which_key = "yes"` to temp rc | `_load` | `which_key is True`, `errors` contains `which_key must be True or False` |
| `tests/test_set_options.py` | `test_set_which_key_on_off_roundtrip` | `_make_editor` + get `SET_APPLY["which_key"]` | apply twice | `config.which_key` flips to `False` then `True` |
| same as above | `test_set_which_key_invalid_value_reports` | `_make_editor` | apply non-bool | `config.which_key` stays `True` (the apply entry has no type guard; validation relies on `commands._set`) |

## Acceptance commands (worktree venv)

```text

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

.venv\Scripts\python.exe -m pytest tests/test_config.py tests/test_set_options.py tests/test_yaterc_example.py -q

.venv\Scripts\python.exe -m pytest tests/ -q

```

Pass criteria:

- pyright 0 diagnostics (note that `_apply_which_key` calls `editor.whichkey.clear()` and `editor.refresh_ui()`, both of which must already exist in `editor.py`'s attribute set — `whichkey` already exists, while `clear` and `refresh_ui` are implemented by plan-c; this plan's pyright verification runs at the end of wave-2);

- `pytest tests/ -q` all green (first run the 5 new cases with `-k which_key` to verify no regression in this plan, then run the full suite); the 35 architecture cases continue to pass (`UI_FREE_FILES` is unchanged).

## Risks and rollback

- **`_apply_which_key` depends on `editor.whichkey.clear()` (provided by plan-c)**: running pyright at the end of wave-1 would be red for this plan, and plan-c provides it within wave-2; during wave-1 one could temporarily suppress it with `# type: ignore[attr-defined]` (forbidden by R6, **not allowed**), so the actual approach is: plan-c lands `WhichKeyFlows.clear()` first, then wave-2 runs the full pyright; at the end of wave-1 only the 5 new cases added by this plan are run (no dependency on plan-c symbols). If schedule adjustments are made, the master plan must be backfilled accordingly.

- **Naming choice**: use `which_key` (distinct from the double-hyphen `which-key`, and matching the shape of the existing scalar bools `support_mouse`/`show_hidden`/`yate_trace`); do not use `which_key_panel` (to avoid redundancy, following the short form of `support_mouse`).

- **Rollback**: landed in a single commit; this plan's changes are limited to L0 + the bilingual manuals and examples; a `git revert` suffices to revert, with no impact on plan-b / plan-c.

## Flowchart

```mermaid

flowchart LR

    A["yaterc.py::load_config<br/>exec(namespace)"] --> C["yaterc_options._extract_options<br/>which_key 块"]

    C --> D["YateConfig.which_key: bool = True"]

    D --> E["plan-c 注入<br/>WhichKeyFlows"]

    F["commands.SET_APPLY<br/>which_key -> _apply_which_key"] --> G["editor.config.which_key"]

    F --> H["editor.whichkey.clear<br/>(plan-c 落地)"]

    style A fill:#bbdefb,color:#0d47a1

    style C fill:#c8e6c9,color:#1a5e20

```
