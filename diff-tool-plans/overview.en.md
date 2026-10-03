# diff-tool-plans Overview (issue IKJC88)

Main plan: [`../diff-tool-plan.md`](../diff-tool-plan.md) (goals/non-goals, design decisions D1-D8, alternatives and rejections, risks and rollback). This directory only holds the executable sub-plans split by wave.

## Sub-plan Index

| Sub-plan | Wave | Exclusive Files (no overlap with others) |
|---|---|---|
| [diff-tool-diff-engine-plan-a.md](diff-tool-diff-engine-plan-a.md) | wave-1 | `yate/editor_core/diff.py`, `tests/test_editor_core_diff.py` |
| [diff-tool-diffview-plan-b.md](diff-tool-diffview-plan-b.md) | wave-2 | `yate/editor_view/diffview.py`, `yate/resources/diff-view.tcss`, `tests/test_diffview.py` |
| [diff-tool-integration-plan-c.md](diff-tool-integration-plan-c.md) | wave-3 | `yate/overlays.py`, `yate/commands.py`, `yate/cli.py`, `yate/app.py`, `tests/test_architecture.py`, `tests/test_cli.py`, `tests/test_diff_integration.py` |

## Execution Wave Schedule

```mermaid
flowchart LR
    A["wave-1<br/>plan-a: L0 diff engine<br/>pure functions + unit tests"] --> B["wave-2<br/>plan-b: L2 DiffScreen/DiffPane<br/>rendering + keyboard + pilot smoke"]
    B --> C["wave-3<br/>plan-c: L3/L4 integration<br/>:diff / --diff / architecture guard registration"]
    C --> G["full gate<br/>pyright + pytest"]
    style A fill:#fff3e0
    style B fill:#bbdefb
    style C fill:#c8e6c9
    style G fill:#e1bee7
```

- wave-1 → wave-2 → wave-3 **strictly serial**: the next wave begins only after all acceptance commands of the previous wave exit with code 0.

- Once a wave is approved, it must not be reordered mid-execution; if adjustment is truly needed, it must be backfilled into this document with measured evidence attached.

## Unified Acceptance Gate

```powershell
python -m pyright yate/ tests/ tools/
.venv\Scripts\python.exe -m pytest tests/ -q
```

## Boundary Clause Trigger Summary (see each sub-plan for details)

- plan-a: R4 guard surface (`editor_core` included in UI-free scan, registered by plan-c), R2/R6/R12 (no Protocol / no TYPE_CHECKING / lazy tracing %).

- plan-b: R3 (do not import upper layers), R13 (theme.subscribe self-draw + `apply_slim_scrollbars`), R10 (edit mode stop / nav bubble), R9 (screen-internal id, do not modify app.tcss).

- plan-c: R11 (`UI_FROZEN_FILES["overlays.py"]` registers `yate.editor_view.diffview`), R5/R7 (commands→editor single direction, table installation still belongs to app.py), R1 (CLI changes do not introduce a new app importer).
