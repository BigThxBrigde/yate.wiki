# chunked-loading-plans Overview

Main plan: [../chunked-loading-plan.md](../chunked-loading-plan.md) (goals / non-goals / design decisions / risks / acceptance — the main plan is the single source of truth).

## Sub-plan Index

| Sub-plan | Wave | Topic |
|---|---|---|
| [chunked-loading-core-plan-a.md](chunked-loading-core-plan-a.md) | wave-1 | L0 chunking components: `ChunkedTextFile` / `ChunkedBinaryFile` / LRU + unit tests |
| [chunked-loading-text-plan-b.md](chunked-loading-text-plan-b.md) | wave-2 | Text integration: Document/session/config/flows/EditorView |
| [chunked-loading-hex-plan-c.md](chunked-loading-hex-plan-c.md) | wave-2 | Hex integration: overlay_flows / hexview data source injection |
| [chunked-loading-integration-plan-d.md](chunked-loading-integration-plan-d.md) | wave-3 | Integration: smoke scenarios / yaterc bilingual manual / performance baseline / gate backfill |

## Execution Wave Table

| Wave | Sub-plan | Parallelism | Entry Condition |
|---|---|---|---|
| wave-1 | plan-a | Single | None |
| wave-2 | plan-b ∥ plan-c | Batch of 2 in parallel, zero file overlap | wave-1 acceptance all green (`pytest tests/test_chunked.py -q` exit code 0) |
| wave-3 | plan-d | Single | All wave-2 sub-plan acceptance commands exit code 0 |

Once a wave is approved, mid-execution reordering is prohibited; if adjustment is truly needed, backfill the main plan with empirical evidence.

## Dependency Graph

```mermaid
flowchart TD
    A["plan-a<br/>editor_core/chunked.py"] --> B["plan-b<br/>文本接入"]
    A --> C["plan-c<br/>hex 接入"]
    B --> D["plan-d<br/>集成收尾"]
    C --> D
```

## Scheduling Discipline

- Sub-agents are dispatched per subagent-workflow discipline: the task brief uses the sub-plans in this directory as the **single source of truth**, declares an exclusive file list (only modify files under its name), verification commands (`.venv\Scripts\python.exe -m pytest ...`, worktree `D:\Programming\yate-chunked-loading`), and report format (change list + commands actually executed with results + unresolved items).

- wave-2 parallel batch = plan-b + plan-c (2, within the hard cap).

- Data reported by members is independently re-verified by the main agent; a member claiming done but with no file changes = zero output.
