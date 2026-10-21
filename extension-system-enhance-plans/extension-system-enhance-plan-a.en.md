# plan-a — Event Subscription System (wave-1)

Parent plan: [../extension-system-enhance-plan.md](../extension-system-enhance-plan.md)

## Goal

Extend the ability to subscribe to editor events via `api.events.subscribe(EditorEvent.X, cb)`; return an unsubscribe function;

subscriptions made during setup enter the A13 rollback scope; seven emission points are wired into the L3 flows and Editor.

## Changed Files (exclusive list)

| File | Action |

|---|---|

| `yate/services/events.py` | New: `EditorEvent` enum, event payload dataclasses, `EventHub` |

| `yate/services/extension_api.py` | `EventExtensionBridge` + `ExtensionAPI.events` property; constructor argument adds `events: EventHub`; subscribe recorded into rollback scope |

| `yate/editor.py` | `_build_models` constructs `EventHub` and passes it to `ExtensionAPI`; emission: `select_keymap`/`set_theme`/`on_closed` forward lambda; `extension_context` unchanged |

| `yate/flows/document_flows.py` | Constructor argument adds `events: EventHub`; emit DOCUMENT_SAVED / DOCUMENT_OPENED / DOCUMENT_ACTIVATED |

| `yate/flows/lsp_sync.py` | Constructor argument adds `events: EventHub`; `on_event("diagnostics")` branch emits DIAGNOSTICS_UPDATED |

| `tests/test_events.py` | New: hub unit + bridge + rollback + emission-point integration |

## Design

```python

class EditorEvent(Enum):

    DOCUMENT_SAVED / DOCUMENT_OPENED / DOCUMENT_CLOSED /

    DOCUMENT_ACTIVATED / DIAGNOSTICS_UPDATED / KEYMAP_CHANGED / THEME_CHANGED

```

- Payloads: `@dataclass(frozen=True)`, one class per event (`DocumentSaved(doc)`,

  `DocumentClosed(docs: list[Document])`, `KeymapChanged(name)`,

  `ThemeChanged(name)`, `DiagnosticsUpdated(doc)`).

- `EventHub(message: Callable[[str], None] | None)`:

  - `subscribe(event, callback) -> Callable[[], None]` (duplicate subscriptions are not deduplicated,

    the unsubscribe function takes effect per call);

  - `emit(event, payload)`: synchronous on the same thread, invoking subscribers one by one in subscription order; a single callback exception

    is caught → log.exception + message (guardrail), subsequent callbacks continue;

  - `listener_count(event) -> int` (for diagnostics/testing).

- Callback type: `type EventCallback = Callable[..., object]` (PEP 695 statement;

  user-code boundary, open shape, annotated with rationale following the `AnyCallback` precedent).

- `EventExtensionBridge(hub)`: `subscribe` records the undo (calls the unsubscribe function) before attaching;

  belongs to `ExtensionAPI.events`.

- Emission points (all low-frequency, not on the keypress hot path):

  1. `document_flows.save_document` after success → DOCUMENT_SAVED;

  2. `_open_document` after successful activation → DOCUMENT_OPENED;

  3. `activate_doc` at the end → DOCUMENT_ACTIVATED;

  4. `EditorSession on_closed` forwards lambda (editor.py:83) → DOCUMENT_CLOSED;

  5. `lsp_sync.on_event` `event == "diagnostics"` → DIAGNOSTICS_UPDATED;

  6. `Editor.select_keymap` after success → KEYMAP_CHANGED;

  7. `Editor.set_theme` after success → THEME_CHANGED.

## Steps

1. New `services/events.py` (enum/payloads/EventHub, module docstring stating

   "instances are held by Editor, not a global bus; event identity is an enum member, not a string").

2. `extension_api.py`: add bridge and property; `ExtensionAPI.__init__(ctx, events)`;

   subscribe enters scope.

3. `editor.py`: `_build_models` constructs hub (`message=ed.message` injected) →

   pass to ExtensionAPI and DocumentFlows/LspSync constructors; three emission points.

4. `document_flows.py` / `lsp_sync.py`: constructor injection + emission.

5. `tests/test_events.py`: hub behavior (subscribe/unsubscribe/order/guardrail/exception isolation),

   bridge and A13 rollback (setup failure reverts subscription), emission-point integration (reuse

   the Editor construction pattern from tests/test_app_textual.py, self-contained new file).

6. Architecture self-check: no Protocol/TYPE_CHECKING/Any masking; lazy log `%`; no forbidden name suffixes.

## Acceptance Commands

```text

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

.venv\Scripts\python.exe -m pytest tests/test_events.py tests/test_architecture.py -q

.venv\Scripts\python.exe -m pytest tests/ -q

```

## New Test List

- `test_hub_subscribes_and_unsubscribes`

- `test_hub_emits_in_insertion_order`

- `test_hub_guards_failing_listener` (subsequent listeners continue, message receives error)

- `test_bridge_subscription_rolls_back_on_setup_failure`

- `test_document_saved_event_fires` (Editor integration, fires after save)

- `test_keymap_and_theme_events_fire`

## Rollback

Single-file revert: delete `services/events.py` + revert the imports in the other four files,

events have no persistent side effects.
