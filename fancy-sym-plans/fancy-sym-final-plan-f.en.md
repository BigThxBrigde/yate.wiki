# plan_F: Full Gate Checks + Main Plan Backfill + Commit

> **Implementation status**: ✅ Implemented — 2026-10-05 full verification: documentation statements are consistent with code artifacts.

- Parent: [README](overview.md)

- Effort: **Small** | Dependencies: plan_A–E all completed

## Steps

### 1. Full Gate Checks

```powershell

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/   # 零诊断

.venv\Scripts\python.exe -m pytest tests/ -q              # 全绿，含 20 架构用例

.venv\Scripts\python.exe -m tools.pack rosters            # 退出 0

Test-Path .trae\documents\fancy_sym_preview               # False（临时目录已清）

```

Re-run after fixing any failures; no exemptions, no `# type: ignore`.

### 2. Main Plan Backfill

[../fancy-sym-plan.md](../fancy-sym-plan.md) status line changed to "Implemented", backfill:

actual test counts (baseline → final state), pyright diagnostic count (0), deviations from plan and their empirical

basis (e.g., minor adjustments to character styling, size changes); mark completion date in sub-plan file headers.

### 3. Commit (English conventional, commit each after it is written before moving to the next)

```
feat(sprites): add pixel sprite pack and shuffle registry

feat(config): add screen_saver dict option (enable/interval/switch/characters)

feat(tools): add pack rosters subcommand rendering roster preview

feat(screensaver): add full-terminal screensaver screen with idle trigger

feat(actions): add toggle_screensaver action (alt+shift+s)

docs: document screensaver options

chore: drop temporary preview scaffolding

```

Corresponding file groups: sprites→`yate/editor_sprites/**`+`tests/test_editor_sprites.py`

+`tests/test_architecture.py` (UI_FREE_PACKAGES registration);

config→`yate/config.py`+`tests/test_config.py`; tools→`tools/pack/**`;

screensaver→`editor_view/screensaver.py`+`services/idle_tracker.py`+`app.py`

+`tests/test_screensaver.py`+`tests/test_idle_tracker.py`; actions→

`actions.py`+`keymaps/*`; docs→README×2+yaterc×2+resources changelog×2

+root CHANGELOG×2; chore→deleted temporary preview directory.

### 4. Completion Criteria

- [ ] All three gate checks pass;

- [ ] Main plan and all sub-plans backfilled;

- [ ] Temporary directory does not exist;

- [ ] Commit sequence written, working tree clean.
