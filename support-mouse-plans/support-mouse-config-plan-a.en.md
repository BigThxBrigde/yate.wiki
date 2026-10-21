# support-mouse plan-a: `support_mouse` configuration pipeline (wave-1)

Input: overview.md research findings §Configuration Pipeline; issue IKJRFK requirement 2

(yaterc adds a new `support_mouse` boolean option to enable/disable mouse support.)

This plan only implements the configuration path and documentation; it does not touch any mouse behavior (behavior is consumed in plan-c/e from this field).

## I. Exclusive File List

| File | Action |

|---|---|

| `yate/config.py` | Modify |

| `yate/yaterc.py` | Modify |

| `yate/cli.py` | Modify (1 line of logging) |

| `yate/docs/yaterc.en.md` | Modify |

| `yate/docs/yaterc.zh.md` | Modify |

| `yate/yaterc.example` | Modify (add a comment line if it exists; skip and backfill a note in this document if it does not exist) |

| `tests/test_config.py` | Add test cases |

| `tests/test_set_options.py` | Add test cases |

## II. Specific Changes

### 1. `yate/config.py`

1. `KNOWN_OPTIONS` (lines 34-38): append `"support_mouse"`:

   ```python

   KNOWN_OPTIONS: tuple[str, ...] = (

       "keymap", "theme", "tab_width", "use_spaces",

       "shell", "terminal_height", "show_hidden",

       "yate_trace", "yate_trace_level", "key_protocol",

       "support_mouse",

   )

   ```

2. `YateConfig` (lines 122-173): add after the `show_hidden` field (line 146):

```python

   #: Master switch for all mouse interaction (``support_mouse = False``

   #: in yaterc).  ``False`` makes the app drop every mouse event before

   #: it reaches any widget (gate lives in ``YateApp.on_event``).  On by

   #: default: mouse support is additive, the switch is an explicit

   #: opt-out (issue IKJRFK).

   support_mouse: bool = True

```

1. `SET_OPTION_SPECS` (lines 259-309): append a `SetOption` (reuse the existing
   `_parse_bool_option`, config.py:250-252):

   ```python

SetOption(

```
   name="support_mouse",

   aliases=(),

   parse=_parse_bool_option,

   invalid_message="support_mouse must be on|off (true/false/1/0/yes/no accepted)",

   summary="support_mouse=on|off",
```

   ),

```

### 2. `yate/yaterc.py`

`_extract_options` (starting at line 552), after the `show_hidden` branch (lines 619-626), add a new entry following the same boolean pattern:

```python

support_mouse = options.get("support_mouse")

if support_mouse is not None:

    if isinstance(support_mouse, bool):

        config.support_mouse = support_mouse

    else:

        config.errors.append(

            f"support_mouse must be True or False, got {support_mouse!r}"

        )

```

### 3. `yate/cli.py`

The format string and arguments of the resolved startup log (lines 344-349) each gain one item
`support_mouse=%s` / `config.support_mouse`, so that the startup log can answer
"what is the effective value of the mouse switch".

### 4. Bilingual manual (same edits, same verification, hard constraint)

- `yate/docs/yaterc.en.md`: options table (lines 65-87), after the `show_hidden` row (line 79)
  insert:

  `|`support_mouse` | `bool` | `True` | `True` / `False` | Master switch for mouse interaction. `False`ignores every mouse event (text area, tab bar, explorer, terminal, scrollbars, separator drag); keyboard input is unaffected. Non-boolean values are rejected. |`

- `yate/docs/yaterc.zh.md`: insert a semantically consistent Chinese row at the corresponding position.

- If `yate/yaterc.example` exists: append a comment line in the boolean example section
  `# support_mouse = True   # set False to ignore all mouse input`.

## III. New Tests (detailed cases)

### `tests/test_config.py`

1. `test_support_mouse_defaults_true`

   - Precondition: none (pure model).

   - Action: `YateConfig()`.

   - Assertion: `config.support_mouse is True`.

2. `test_support_mouse_rc_value_applied`

   - Precondition: temp rc file content `support_mouse = False` (fixture follows the existing rc-loading test's tmp_path style in this file).

   - Action: `load_config([rc])`.

   - Assertion: `config.support_mouse is False` and `config.errors == []`.

3. `test_support_mouse_rejects_non_bool_keeps_default`

   - Precondition: rc content `support_mouse = "yes"` (string, intentional).

   - Action: `load_config([rc])`.

   - Assertion: `config.support_mouse is True` (default retained) and
     `config.errors == ["<rc>: support_mouse must be True or False, got 'yes'"]`
     form (substring match in errors is sufficient; assert `any("support_mouse must be True or False" in e for e in config.errors)`).

### `tests/test_set_options.py`

1. `test_set_support_mouse_on_off_roundtrip`

   - Precondition: construct the commands/editor fixtures following the existing `:set` driving style in this file.

   - Action: in sequence `:set support_mouse=off`, `=on`.

   - Assertion: after off `config.support_mouse is False`; after on `is True`.

2. `test_set_support_mouse_invalid_value_reports`

   - Action: `:set support_mouse=maybe`.

   - Assertion: the message line shows `support_mouse must be on|off`, value unchanged.

## IV. Verification Plan

| Item | Command / Step | Pass Criterion |

|---|---|---|

| Unit test | `.venv\Scripts\python.exe -m pytest tests/test_config.py tests/test_set_options.py -q` | Exit code 0, includes the 5 new cases above |

| Regression | `.venv\Scripts\python.exe -m pytest tests/test_config.py tests/test_cli.py tests/test_prompt_completion.py -q` | Exit code 0 (`prompt_completion` derives `:set` candidates from SET_OPTION_SPECS; must confirm no side effects from the new option) |

| Type | `.venv\Scripts\python.exe -m pyright yate/ tests/ tools/` | Zero diagnostics |

| Manual | Line-by-line comparison of the bilingual tables | en/zh rows appear in pairs, default value is `True` for both |

## V. Risks and Rollback

- Risk: `SET_OPTION_SPECS` is the derivation source for `prompt_completion` (config.py docstring explicitly states A8 single source); adding an option changes the `:set` completion candidates — regression command already listed.

- Risk: once `KNOWN_OPTIONS` allows it, a wrong-typed value in rc only records an error and does not stop loading (yaterc convention), no destructiveness.

- Rollback: all changes in this plan are additive (no behavior wiring); a single `git revert` fully restores them; when the field is consumed by no one, `support_mouse=True` default is the current state.
