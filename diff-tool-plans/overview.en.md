# diff-tool-plans Overview (issue IKJC88)


> **Implementation status**: ✅ Implemented — full verification on 2026-10-05: the document's self-description matches the code artifacts.

(Alternatives and vetoes, risks and rollback). This directory carries only the executable sub-plans split by waves.


## Sub-plan Index


| Sub-plan | Wave | Exclusive files (no overlap with others) |
|---|---|---|
| [diff-tool-diff-engine-plan-a.md](diff-tool-diff-engine-plan-a.md) | wave-1 | `yate/editor_core/diff.py`, `tests/test_editor_core_diff.py` |
| [diff-tool-diffview-plan-b.md](diff-tool-diffview-plan-b.md) | wave-2 | `yate/editor_view/diffview.py`, `yate/resources/diff-view.tcss`, `tests/test_diffview.py` |
| [diff-tool-integration-plan-c.md](diff-tool-integration-plan-c.md) | wave-3 | `yate/overlays.py`, `yate/commands.py`, `yate/cli.py`, `yate/app.py`, `tests/test_architecture.py`, `tests/test_cli.py`, `tests/test_diff_integration.py` |


## Execution Wave Table


```mermaid
flowchart LR
    A["wave-1<br/>plan-a: L0 diff 引擎<br/>纯函数 + 单测"] --> B["wave-2<br/>plan-b: L2 DiffScreen/DiffPane<br/>渲染 + 键盘 + pilot 冒烟"]
    B --> C["wave-3<br/>plan-c: L3/L4 集成<br/>:diff / --diff / 架构守卫登记"]
    C --> G["全量门禁<br/>pyright + pytest"]
    style A fill:#fff3e0
    style B fill:#bbdefb
    style C fill:#c8e6c9
    style G fill:#e1bee7
```


- wave-1 → wave-2 → wave-3 **strictly serial**: the next wave begins only after all acceptance commands of the previous wave exit with code 0.

- Waves may not be reordered mid-execution once approved; if adjustment is truly needed, update this document and attach empirical evidence.


## Unified Acceptance Gate


```powershell
python -m pyright yate/ tests/ tools/
.venv\Scripts\python.exe -m pytest tests/ -q
```


## Boundary Clause Trigger Summary (see each sub-plan for details)


- plan-a: R4 guard surface (`editor_core` included in UI-free scanning, registered in tables by plan-c), R2/R6/R12 (no Protocol / no TYPE_CHECKING / lazy tracing %).

- plan-b: R3 (do not import upper layers), R13 (theme.subscribe self-draw + `apply_slim_scrollbars`), R10 (edit mode stop / nav bubble), R9 (screen-internal id, no change to app.tcss).

- plan-c: R11 (`UI_FROZEN_FILES["overlays.py"]` registers `yate.editor_view.diffview`), R5/R7 (commands→editor one-way, table population still belongs to app.py), R1 (CLI changes do not introduce new app importers).
