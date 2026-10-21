# Extension System Enhancement STEP 1 — Sub-plan Overview (issue #IKK4K6)

Main plan: [../extension-system-enhance-plan.md](../extension-system-enhance-plan.md)

## Sub-plan Index

| Sub-plan | Topic | Wave | Exclusive Files |
|---|---|---|---|
| [plan-a](extension-system-enhance-plan-a.md) | Event subscription system (L0 EventHub + api.events + emit points) | wave-1 | events.py (new), extension_api.py, editor.py, document_flows.py, lsp_sync.py, session.py |
| [plan-b](extension-system-enhance-plan-b.md) | Lua bridge subpackaging + setup/teardown mirroring + annotations | wave-2 | services/lua/ (new), lua_extensions.py (delete), extension_loader.py, _yate.lua |
| [plan-c](extension-system-enhance-plan-c.md) | UI contribution points: status bar segments | wave-2 | statusbar.py, extension_bridges.py |
| [plan-d](extension-system-enhance-plan-d.md) | Docs / examples / smoke / CHANGELOG | wave-3 | docs/extensions.*.md, example templates, tools/smoke_test.py, CHANGELOG* |
| [plan-e](extension-system-enhance-plan-e.md) | Lua module table entry shape (appended wave) | wave-4 | services/extensions/lua/runtime.py, tests/test_lua_extensions.py, _yate.lua, lua.example, docs/extensions.*.md |

Note: plan-a and plan-c both require `extension_api.py` / `editor.py`; exclusivity is ensured via serial waves.

plan-b's files have zero overlap with the other two, so it can run in parallel with plan-c in the same wave.

## Dependency Graph

```mermaid
flowchart LR
    A[plan-a 事件系统] --> C[plan-c 状态栏段]
    A --> B[plan-b Lua 分层]
    A --> D[plan-d 文档与冒烟]
    C --> D
    B --> D
```

## Acceptance Criteria

At the end of each wave, run the main plan §6 gate commands; only proceed to the next wave when all exit 0. New tests are executed per sub-plan under their respective "New Tests" section. Maintain coverage ≥75% (current baseline 91.62%).
