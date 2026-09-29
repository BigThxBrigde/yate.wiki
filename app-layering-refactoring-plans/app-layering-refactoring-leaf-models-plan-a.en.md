# Plan A — Leaf Models: Session / Registries / Keymap Set

> Status: ✅ **Completed** (working tree) · Predecessor: none · Successor: [Plan B](app-layering-refactoring-widget-selfhold-plan-b.md)
> Output: `yate/session.py`, `yate/registries.py`, `yate/keymaps/registry.py`, `KeyUi` (refactored)
> Gate: `python -c "import yate.session, yate.registries"` no errors; `python -m pyright yate/` 0 diagnostics

---

## A.1 Background (Before Refactoring)

1. The document model (`docs` / `doc` / `buffer` / `doc_index` / `search` / `welcome_visible`) hung directly on `YateApp`;
   every lower-layer consumer (keymap, widget, extension, diagnostics) had to define a narrow Protocol in
   **its own module** to obtain it, which `YateApp` then satisfied structurally — the number of protocols
   grew linearly with the number of consumers.
2. The keymap collection was passed between layers as two bare values, `dict[str, Keymap]` + `keymap_name: str`, with switching/query logic scattered everywhere.
3. The action/command registries were coupled to "table content"; the registries were placed in a high layer, leaving lower layers unable to hold the same object.

## A.2 Deliverables

| File | Form | Content |
|---|---|---|
| `yate/session.py` | `class EditorSession` (+ `ClosedHook` type alias) | `docs: list[Document]`, `index`, `search: SearchEngine`, `welcome_visible`; read-only properties `doc` / `buffer`; methods `make_buffer` / `apply_buffer_options` / `is_open` / `activate` / `open` / `open_async` / `new_buffer` / `reset_search` / `cycle` / `close_active` / `close_under` / `retarget` |
| `yate/registries.py` | `Action` (dataclass), `ActionRegistry`, `CommandRegistry`, `CommandFunc` | Pure containers: `register` / `get` / `names` / `describe` (`ActionRegistry.execute(name, ctx)`) |
| `yate/keymaps/registry.py` | `class KeymapSet` | `get` / `__getitem__` / `__iter__` / `names` / `name` / `active` / `select` / `toggle` |
| `yate/keymaps/base.py` | `KeyUi`, `ActionContext` | `KeyUi` is a **concrete record** (a collection of callbacks); `ActionContext(session, ui)` exposes `buffer` / `doc` via properties |

## A.3 Design Highlights (Why Cut This Way)

1. **One concrete object beats N protocols**: `EditorSession` has no UI, no Textual, no LSP; all layers share
   **the same instance**, so the "one protocol per consumer" style of `DocHost` / `UiHost` / `ExplorerOps` all disappeared.
2. **Side effects left to the caller**: session only reports "which documents were closed" (the `on_closed` callback, injected by `Editor`
   as `_lsp_documents_closed`); it does not do LSP notifications or redraw itself.
3. **Registries sink into leaves**: `registries.py` depends only on `keymaps.base`; any layer can hold the same `ActionRegistry` /
   `CommandRegistry`; **table content** stays in `actions.py` / `commands.py` (Plan C).
4. **`KeymapSet` replaces the bare dict + name**: `select()` / `toggle()` become behavior of the model itself, avoiding each layer
   writing its own copy of the switching logic.
5. **Don't invent classes where functions/records suffice**: `KeyUi` is a dataclass-style record, not a protocol; `ClosedHook` is a function alias, not a callback protocol.

## A.4 Old → New Mapping

| Old (on `YateApp`) | New |
|---|---|
| `app.docs` / `app.doc_index` / `app.doc` / `app.buffer` | `session.docs` / `session.index` / `session.doc` / `session.buffer` |
| `app.search` | `session.search` |
| `app.welcome_visible` | `session.welcome_visible` |
| `app.close_documents_under(path)` | `session.close_under(path)` |
| Manually notifying LSP after closing documents | `EditorSession(on_closed=...)` callback |
| `app.keymaps` (dict) + `app.keymap_name` | `KeymapSet`: `.get(name)` / `.name` / `.active` / `.select()` / `.toggle()` |
| One narrow Protocol per consumer | `EditorSession` + `KeyUi` + `ActionContext` (concrete objects) |

## A.5 Acceptance Evidence

- In-project imports of `yate/session.py` are only `config` / `editor_core` (including `editor_core.buffer`) / `services.workspace`
  (no `textual`, no `editor_lsp`, no `editor_view`). **2026-09-28 verification addendum**: after R12 landed,
  `logs` (`tracing.get_logger`) was added; still no `textual` / `editor_lsp` / `editor_view`; the R4 guard passes.
- `yate/registries.py` imports only `keymaps.base` (2026-09-28 verification: likewise `logs` was added).
- Unique construction point: `yate/editor.py:106` `EditorSession(config, on_closed=self._lsp_documents_closed)`;
  `yate/editor.py:119` `KeymapSet(...)`. (The old tests' `ActionContext(cast(Any, app))` falls under Plan E's migration scope.)
  **2026-09-28 verification correction**: the two line numbers have drifted to `yate/editor.py:113` (`EditorSession`) and
  `yate/editor.py:126` (`KeymapSet`); the construction form and uniqueness are unchanged.
- `python -m pyright yate/` → 0 diagnostics.
- **2026-09-23 audit recheck**: the three items above and the two line numbers at that time still hit exactly (line-count convention
  is non-empty lines, see master plan §1); during the 2026-09-28 verification the line numbers had drifted, see the correction above.
