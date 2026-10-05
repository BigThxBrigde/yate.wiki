# Plan A — Leaf Models: Session / Registries / Keymap Mapping

> **Implementation status**: ✅ Implemented — full verification on 2026-10-05: documentation description is consistent with code artifacts.

> Artifacts: `yate/session.py`, `yate/registries.py`, `yate/keymaps/registry.py`, `KeyUi` (refactored)

> Gates: `python -c "import yate.session, yate.registries"` with no error; `python -m pyright yate/` 0 diagnostics

---

## A.1 Background (Before Refactoring)

1. The document model (`docs` / `doc` / `buffer` / `doc_index` / `search` / `welcome_visible`) was attached directly to `YateApp`;

   every downstream consumer (keymap, widget, extension, diagnostics) had to define a narrow Protocol **in its own module** to obtain it,

   and then `YateApp` satisfied it structurally — the number of protocols grew linearly with the number of consumers.

2. The keymap set was passed between layers as two bare values, `dict[str, Keymap]` + `keymap_name: str`, with switching/querying logic scattered everywhere.

3. The action/command registry was coupled with its "table contents"; the registry was placed at a high layer, preventing lower layers from holding the same object.

## A.2 Deliverables

| File | Form | Contents |
|---|---|---|
| `yate/session.py` | `class EditorSession` (+ `ClosedHook` type alias) | `docs: list[Document]`, `index`, `search: SearchEngine`, `welcome_visible`; read-only properties `doc` / `buffer`; methods `make_buffer` / `apply_buffer_options` / `is_open` / `activate` / `open` / `open_async` / `new_buffer` / `reset_search` / `cycle` / `close_active` / `close_under` / `retarget` |
| `yate/registries.py` | `Action` (dataclass), `ActionRegistry`, `CommandRegistry`, `CommandFunc` | Pure containers: `register` / `get` / `names` / `describe` (`ActionRegistry.execute(name, ctx)`) |
| `yate/keymaps/registry.py` | `class KeymapSet` | `get` / `__getitem__` / `__iter__` / `names` / `name` / `active` / `select` / `toggle` |
| `yate/keymaps/base.py` | `KeyUi`, `ActionContext` | `KeyUi` is a **concrete record** (callback collection); `ActionContext(session, ui)` exposes `buffer` / `doc` via properties |

## A.3 Design Highlights (Why It Was Cut This Way)

1. **One concrete object beats N protocols**: `EditorSession` has no UI, no Textual, no LSP; all layers share **the same instance**,

   so the "one protocol per consumer" pattern of `DocHost` / `UiHost` / `ExplorerOps` all disappears.

2. **Side effects are left to the caller**: the session only reports "which documents were closed" (`on_closed` callback, injected by `Editor`

   as `_lsp_documents_closed`); it does not perform LSP notifications or redraws itself.

3. **Registries sink to leaves**: `registries.py` depends only on `keymaps.base`, so any layer can hold the same `ActionRegistry` /

   `CommandRegistry`; the **table contents** remain in `actions.py` / `commands.py` (Plan C).

4. **`KeymapSet` replaces the bare dict + name**: `select()` / `toggle()` become the model's own behavior, avoiding each layer writing its own switching logic.

5. **Use functions/records instead of inventing classes where possible**: `KeyUi` is a dataclass-style record rather than a protocol; `ClosedHook` is a function alias rather than a callback protocol.

## A.4 Old → New Mapping

| Old (on `YateApp`) | New |
|---|---|
| `app.docs` / `app.doc_index` / `app.doc` / `app.buffer` | `session.docs` / `session.index` / `session.doc` / `session.buffer` |
| `app.search` | `session.search` |
| `app.welcome_visible` | `session.welcome_visible` |
| `app.close_documents_under(path)` | `session.close_under(path)` |
| Manually notify LSP after closing documents | `EditorSession(on_closed=...)` callback |
| `app.keymaps` (dict) + `app.keymap_name` | `KeymapSet`: `.get(name)` / `.name` / `.active` / `.select()` / `.toggle()` |
| One narrow Protocol per consumer | `EditorSession` + `KeyUi` + `ActionContext` (concrete objects) |

## A.5 Acceptance Evidence

- In-project imports of `yate/session.py` are only `config` / `editor_core` (incl. `editor_core.buffer`) / `services.workspace`

  (no `textual`, no `editor_lsp`, no `editor_view`). **2026-09-28 verification addendum**: after R12 landed, `logs` (`tracing.get_logger`) was additionally added, still no `textual` / `editor_lsp` / `editor_view`; R4 guard passed.

- `yate/registries.py` only imports `keymaps.base` (2026-09-28 verification: similarly added `logs`).

- Single construction point: `yate/editor.py:106` `EditorSession(config, on_closed=self._lsp_documents_closed)`;

  `yate/editor.py:119` `KeymapSet(...)`. (The `ActionContext(cast(Any, app))` in old tests belongs to the Plan E migration scope.)

  **2026-09-28 verification correction**: the two line numbers have drifted to `yate/editor.py:113` (`EditorSession`) and

  `yate/editor.py:126` (`KeymapSet`); the construction form and uniqueness are unchanged.

- `python -m pyright yate/` → 0 diagnostics.

- **2026-09-23 audit review**: the above three items still precisely match the two line numbers at that time (line count is in terms of non-empty lines, see master plan §1);

  2026-09-28 verification showed the line numbers had drifted, see the correction above.
