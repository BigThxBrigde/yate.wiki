# plan-c — UI Contributions: Status Bar Segments (wave-2, parallel with plan-b)

Parent plan: [../extension-system-enhance-plan.md](../extension-system-enhance-plan.md)

## Goal

Extend via `api.ui.add_status_segment(id, provider, align="right", priority=0)`

To contribute text segments to the status bar; StatusBar (L2) renders them itself; A13 rollback coverage.

## Changed Files (exclusive list)

| File | Action |

|---|---|

| `yate/services/extension_bridges.py` | New `StatusSegment` dataclass + `UiExtensionBridge` (registry + sorted snapshot) |

| `yate/services/extension_api.py` | `ExtensionAPI` constructs `UiExtensionBridge` and exposes `ui` attribute; registration recorded in rollback scope |

| `yate/editor_view/statusbar.py` | `refresh_status` pulls and renders extension segments (left/right alignment zones, descending priority, None/empty hidden) |

| `yate/editor.py` | `_build_widgets` injects `ed.extension_api.ui` into `StatusBar` |

| `tests/test_ui_contributions.py` | New |

## Design

```python

@dataclass(frozen=True)

class StatusSegment:

    id: str

    provider: Callable[[], str | None]

    align: str = "right"      # "left" | "right"

    priority: int = 0



class UiExtensionBridge:

    def add_status_segment(self, segment: StatusSegment) -> None  # duplicate id → ValueError

    def remove_status_segment(self, segment_id: str) -> None

    def segments(self, align: str) -> list[StatusSegment]         # (-priority, registration order) snapshot

```

- provider returns `None` or empty string → that segment is hidden for this round (pull model, refreshes at the cadence of `refresh_status`, consistent with the existing F7 refresh points);

- provider invocation is wrapped by a guard on the StatusBar side (reusing the `_guarded_callback` shape: a single segment's exception displays a `!` placeholder and emits a message, without affecting other segments) — implemented as try/except at the StatusBar pull site, avoiding bridge dependency on message;

- theme coloring: extension segments inherit StatusBar's existing segment styles and `theme.active()` variables (R13, component self-contained; extensions must not directly modify styles);

- injection chain: `Editor._build_models` builds `ExtensionAPI` (wave-1 already carries events) → `_build_widgets` passes `ed.extension_api.ui` into `StatusBar(...)` —

  StatusBar constructor gains parameter `ui: UiExtensionBridge | None = None` (default None = no contribution segments, compatible with existing test construction).

## Steps

1. `extension_bridges.py`: `StatusSegment` + `UiExtensionBridge`

   (docstring explaining the pull model and align/priority semantics).

2. `extension_api.py`: construct and expose `ui`; `add/remove` recorded in A13 scope undo.

3. `statusbar.py`: constructor parameter + `refresh_status` rendering left/right extension segments

   (left segments appended after existing left content, right segments appended before existing right content; implementation fine-tunes per the file's actual layout, deviations recorded).

4. `editor.py`: inject.

5. `tests/test_ui_contributions.py`: registration/dedup/removal, sorted snapshot, rollback,

   StatusBar rendering (including provider exception placeholder and None hiding).

## Acceptance Commands

```text

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

.venv\Scripts\python.exe -m pytest tests/test_ui_contributions.py tests/test_architecture.py -q

.venv\Scripts\python.exe -m pytest tests/ -q

.venv\Scripts\python.exe -m tools.smoke_test run

```

## New Test List

- `test_segment_registration_dedup_and_removal`

- `test_segments_snapshot_sorted_by_priority`

- `test_segment_registration_rolls_back`

- `test_statusbar_renders_extension_segments`

- `test_failing_provider_shows_placeholder_and_hides`

- `test_none_provider_hides_segment`

## Rollback

revert `statusbar.py` + `editor.py` injection lines; delete the bridge and test files.
