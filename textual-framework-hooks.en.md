# Textual Framework Hooks: Where the "Zero-Reference" Members of `YateApp` Come From

> Corresponding source: `yate/app.py`
>
> `YateApp` contains several members that have **no call sites** within the file (or even anywhere in the yate codebase),
> such as `get_theme_variable_defaults`, `action_quit`, `ENABLE_COMMAND_PALETTE`,
> `get_driver_class`, `on_event`.
> They are not dead code; they are the Textual framework's **built-in extension points (template method pattern)**:
> the subclass overrides them, and the framework calls back. So finding no callers in this file via grep is expected.
>
> Line numbers re-verified on 2026-09-28 against the current `yate/app.py` (the file has grown; all old line numbers are stale).

## 1. `get_theme_variable_defaults()` (app.py:305)

### What it is

A built-in method of Textual's `App`; the base-class default implementation returns `{}`. While building the stylesheet, the framework
calls it via `App.get_css_variables()`, merging the returned custom variables with theme variables and passing the result to
the `Stylesheet` for CSS variable resolution.

### Why yate overrides it

The CSS of `yate/editor_view/manual.py` references two custom variables:

```css
background: $doc-hit-background;          /* manual.py:228 */
background: $doc-hit-current-background;  /* manual.py:231 */
```

Normally, the bridged themes (`yate/editor_view/theme.py:618-619`) define these two variables.
But if a theme's bridging fails, or it falls back to a theme that does not define these variables, Textual's
CSS parser fails **outright at startup** due to the missing variables. This override provides fallback
defaults taken from the current yate theme's yellow highlight:

```python
{
    "doc-hit-background": f"{t.yellow} 12%",
    "doc-hit-current-background": f"{t.yellow} 40%",
}
```

### Related constraints

`tests/test_theme_palettes.py:321-322` asserts that the values of these two variables in the bridged themes stay
consistent with the fallback values in `app.py`. If one is adjusted, the other must be updated in sync.

**Consequence of deletion**: startup crashes with missing CSS variables under specific theme states.

## 2. `action_quit()` (app.py:321)

### What it is

Textual's `App` has a built-in `ctrl+q` priority binding (see the `BINDINGS` in `textual/app.py`):

```python
Binding(
    "ctrl+q",
    "quit",
    "Quit",
    tooltip="Quit the app and return to the command prompt.",
    show=False,
    priority=True,
)
```

When triggered, the framework invokes `action_quit` through the action mechanism.

### Why yate overrides it

To redirect Textual's built-in `ctrl+q` quit path back through the registry: the implementation is
`self.editor.execute_action("quit")` (app.py:329, the same dispatch path as the palette / extensions),
rather than calling `Editor.quit()` directly, so it still goes through yate's own quit guard
(e.g., the confirmation flow when there are unsaved changes). Nowhere in the yate codebase is
`ctrl+q` bound — it relies precisely on this built-in Textual binding.

**Consequence of deletion**: `ctrl+q` would bypass the quit guard and force-quit directly.

## 3. `ENABLE_COMMAND_PALETTE = False` (app.py:83)

### What it is

A class attribute of Textual's `App`, read by the framework at startup. Setting it to `False` disables Textual's built-in
`ctrl+p` command palette.

### Why yate sets it

`ctrl+p` is yate's own command prompt, which needs to take precedence and avoid a key conflict.

## 4. `get_driver_class()` (app.py:101, added 2026-09-28)

### What it is

A built-in method of Textual's `App`; the framework calls it at startup to decide which input driver class to use.

### Why yate overrides it

On Windows, the original driver's key records degrade to characters: virtual key codes and modifier bits are lost, and things like `ctrl+digit`
or `ctrl+\`` never reach the keymap layer. The override returns `yate/keyproto/driver_windows.py::YateWindowsDriver`
when `sys.platform == "win32"` and the yaterc `key_protocol != "legacy"` (it synthesizes canonical key names from console records);
headless / pilot runs explicitly request `HeadlessDriver` and are unaffected.

**Consequence of deletion**: key chords break on Windows; bindings such as `ctrl+digit` become unreachable.

## 5. `on_event()` (app.py:247, added 2026-09-28)

### What it is

Textual's `App` event main entry point; `App.on_event` sees every Key / Mouse record before the focused widget.

### Why yate overrides it

It is the only reliable "user is still active" probe: the screensaver idle tracking (`IdleTracker.poke()`) is hooked here;
regardless of whether an event is consumed by a widget, execution continues via `super().on_event(event)` for normal dispatch.

**Consequence of deletion**: keys consumed by widgets no longer reset the idle timer, and the screensaver would pop up while the user is typing.

## Summary: Recognition Pattern

| Member | Type | Caller | Consequence of deletion |
| --- | --- | --- | --- |
| `get_theme_variable_defaults` | Method override | Textual, when building the stylesheet | Startup crash under specific themes |
| `action_quit` | Method override | Textual's built-in `ctrl+q` binding | `ctrl+q` bypasses the quit guard |
| `ENABLE_COMMAND_PALETTE` | Class attribute override | Textual startup / key routing | `ctrl+p` conflict |
| `get_driver_class` | Method override | Textual, picking a driver at startup | Windows key chords break |
| `on_event` | Method override | Textual's event main entry point | Idle timer corrupted, screensaver false-triggers |

> Note: yate's overrides of base-class members uniformly carry `@override` (`typing.override`),
> which serves as a searchable marker for "this is a framework hook, not an app-owned method".

How to determine whether a "zero-reference" member is a framework hook:

1. Search the framework source (e.g., `site-packages/textual`) for the member name and confirm whether the base class has
   a same-named definition and call sites;
2. If the base class defines it, it is a template method — the subclass overrides it and the framework calls back; having no references within the project is normal;
3. Note that such overrides are strongly coupled to framework behavior; when upgrading the Textual version, check whether the base-class signature and call
   timing have changed.
