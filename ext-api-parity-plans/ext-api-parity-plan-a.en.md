# plan_a — Python API surface expansion (wave-1)

## Goal

The Python side of NEXT STEPS point 1 + point 2: the four bridges theme / clipboard / docs / actions, the `api.ui.add_segment` factory, the `api.events.EditorEvent` re-export, and the `bind_action` / `unbind_key` rebinding primitives.

## Exclusive file list (exclusive; do not touch other files)

- `yate/services/extension_bridges.py`

- `yate/services/extension_api.py`

- `yate/editor.py`

- `tests/test_extension_bridges.py`

- `tests/test_extension_api.py`

## Precise changes

### 1. yate/services/extension_bridges.py

1. `EventExtensionBridge` adds a class-attribute re-export (precedent: `HighlightExtensionBridge.LangSpec`, L129):

   ```python

   #: Re-exported so extensions subscribe without importing yate internals.

   EditorEvent = EditorEvent

   ```

2. Add new `ThemeExtensionBridge` (does not import yate.editor_view, holds only callbacks — R4):

```python

   class ThemeExtensionBridge:

       """``api.theme`` -- switch/read the color theme from an extension."""

       def __init__(self, set_theme: Callable[[str], None], active_name: Callable[[], str]) -> None: ...

       def set(self, name: str) -> None:  # 转发 set_theme 回调；未知主题的异常原样上抛（setup 期由 loader 记录、回调期由 guard 兜底）

       def active(self) -> str: ...       # 返回当前主题名

   ```

1. Add new `ClipboardExtensionBridge` (directly imports the module-level functions of `yate.services.clipboard`, same-layer L3 is permitted):

   ```python

def set(self, text: str) -> bool:   # copy_text(text)

   def get(self) -> str | None:        # paste_text()

   ```

   

4. Add new `DocsExtensionBridge` (read-only wrapper around `EditorSession`; must not expose mutable members such as session.open/activate/close_active that would bypass UI flows):

   

```python

   def __init__(self, session: EditorSession) -> None: ...

def all(self) -> list[Document]:    # list(self._session.docs) 新列表

   def is_open(self, path: str | Path) -> bool:  # self._session.is_open(Path(path)) is not None

   ```

1. Add new `ActionExtensionBridge`:

   ```python

def __init__(self, registry: ActionRegistry, run_action: Callable[[str], bool]) -> None: ...

   def run(self, name: str) -> bool:   # 经 run_action（即 KeyUi.execute_action，走编辑器统一派发）

def names(self) -> list[str]:       # registry.names()

   def has(self, name: str) -> bool:   # registry.get(name) is not None

   ```

   

6. `UiExtensionBridge` adds a factory (Lua cannot construct a frozen dataclass; this factory is the enabler aligned with point 3; `add_status_segment` remains the existing public API):

   

   ```python

   def add_segment(self, id: str, provider: Callable[[], str | None],

                align: SegmentAlign = "right", priority: int = 0) -> None:

       self.add_status_segment(StatusSegment(id=id, provider=provider, align=align, priority=priority))

```

### 2. yate/services/extension_api.py

1. `ExtensionContext` adds three callback fields (docstring notes they are injected by the editor and resolved lazily, same shape as message/run_shell):

   ```python

   #: ``run_action(name)`` -- run a named action through the editor's key UI

   #: dispatch; the bool result says whether the action was known.

   run_action: Callable[[str], bool]

   #: ``set_theme(name)`` -- switch the color theme (R13: L3 只触发，不自改样式).

   set_theme: Callable[[str], None]

   #: ``active_theme_name()`` -- the active theme's name.

   active_theme_name: Callable[[], str]

   ```

2. `ExtensionAPI.__init__` builds the four new bridges; add properties `theme` / `clipboard` / `docs` / `actions` (one-line docstring, style aligned with existing accessors).

3. Add `bind_action` (structure mirrors the `_do` inline of `bind_key` and the A13 snapshot):

   ```python

def bind_action(self, key_spec: str, action_name: str, keymap: str = "vsc",

```
           description: str = "", category: str = "extension") -> None:
```

   ```

   - keymap resolution reuses bind_key semantics: `"both"` → ["vsc","vim"]; `"normal"` alias → ["vsc"]; unknown keymap name → `log.warning` lists available names and skips (precedent bind_key S34).

   - Validate `self._ctx.actions.get(action_name)`: unknown action → `log.warning("bind_action: unknown action %r (available: %s)")` and do not bind (mirrors the loud failure of an unknown keymap; docs note "register before binding").

   - A13: `previous = km.lookup(raw)` records an undo thunk (restore previous or remove_binding), isomorphic to bind_key L272-285.

   - The binding itself: `km.add_binding(key_spec, action_name, description or f"action {action_name}", category)` (add_binding's action parameter natively accepts str, see keymaps/base.py:273).

   - No decorator form (returns None).

4. Add `unbind_key`:

   

```python

   def unbind_key(self, key_spec: str, keymap: str = "vsc") -> bool:

```

- Same keymap resolution; `raw = km.normalize_key(key_spec)`; when an A13 scope is active, record a restore thunk (previous = km.lookup(raw)).

- `removed = km.remove_binding(raw)`; if any target is removed successfully, return True; unknown keymap → warning + False.

1. Update the module docstring to mention the four bridges and rebinding primitives (one or two sentences suffice).

### 3. yate/editor.py (only the `extension_context()` assembly site)

- `editor.py:402-417`'s `ExtensionContext(...)` adds three real arguments (lazy lambdas, same shape as open_path/save):

  ```python

  run_action=lambda name: self.key_ui.execute_action(name),

  set_theme=lambda name: set_theme(name),

  active_theme_name=lambda: theme.active().name,

  ```

  - Import source: editor.py already has theme-related assembly (THEME_CHANGED emission); reuse its existing import (the `set_theme` / `active` of `yate.editor_view.theme`; if it uses the `from yate.editor_view import theme` style, then use `theme.set_theme(...)`).

  - Do not modify other areas of editor.py.

### 4. tests/test_extension_bridges.py (add cases)

- ThemeBridge: set forwards the callback argument; active returns the injected value.

- ClipboardBridge: monkeypatch `yate.services.clipboard.copy_text/paste_text` (session-scoped module functions, use pytest monkeypatch), assert get/set forwarding and return values.

- DocsBridge: construct a fake session (`SimpleNamespace(docs=[...])` or a minimal stub class), all() returns a new list (mutating the returned list must not affect session.docs), is_open hit/miss.

- ActionsBridge: run goes through the injected callback, names/has come from a real ActionRegistry (register a temporary action, clean up within the test).

- UiBridge.add_segment: after registration `segments("right")` is visible and priority ordering takes effect; duplicate id raises ValueError; under an A13 scope the rollback makes it disappear.

### 5. tests/test_extension_api.py (add cases)

- `api.events.EditorEvent is EditorEvent`.

- The four new properties return the corresponding bridge instances.

- bind_action:

  - After binding, `km.lookup(raw)`.action == action_name (one example each for the vsc/vim/both branches; the vim branch asserts vsc is unchanged).

  - Unknown action: no binding produced + caplog has warning.

  - Unknown keymap: no binding + warning.

  - Override rebind: first bind_key then bind_action on the same key, lookup yields the action name.

  - Within a rollback scope, after bind_action the rollback restores previous (first occupy with a built-in binding then roll back to restore).

- unbind_key: removing a bound key returns True and lookup is None; an unbound key returns False; "both" removes from both maps; rollback restores the original binding.

- api.actions.run returns False for an unknown name and True for a known name (inject a recording callback).

## Hard-rule self-check

- R4: extension_bridges does not import yate.editor_view (theme goes through a callback).

- R6: 0 newly added Any / TYPE_CHECKING / ignore.

- R13: theme is triggered only through set_theme (internal 1:N subscribe broadcast), the bridge does not modify widget styles itself.

- A13: all registration paths record an undo thunk.

- Naming: bridge class names `*ExtensionBridge`, consistent with the existing five bridges.

## Acceptance commands

```

python -m pyright yate/services/extension_bridges.py yate/services/extension_api.py yate/editor.py

python -m pytest tests/test_extension_bridges.py tests/test_extension_api.py -q

```

Both exit 0. The full gate is executed uniformly by the main controller in wave-3.

## Rollback

A single commit `feat(extensions): widen the python api surface`; simply revert, no data migration.
