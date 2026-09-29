# plan_F: Full Gates + Master Plan Backfill + Commits

- **Status: Completed (2026-09-27; measured gate results and backfill see the master plan §8)**
- Parent: [README](overview.md)
- Effort: **small** | Dependencies: plan_A–E all completed

## Steps

### 1. Full Gates

```powershell
.venv\Scripts\python.exe -m pyright yate/ tests/ tools/   # zero diagnostics
.venv\Scripts\python.exe -m pytest tests/ -q              # all green, including 20 architecture cases
.venv\Scripts\python.exe -m tools.pack rosters            # exit 0
Test-Path .trae\documents\fancy_sym_preview               # False (temp directory cleaned)
```

Fix and rerun on failure; no waivers, no `# type: ignore`.

### 2. Master Plan Backfill

Change the status line of [../fancy-sym-plan.md](../fancy-sym-plan.md) to "implemented", and backfill:
real test counts (baseline → final state), pyright diagnostic count (0), and deviations from the plan with measured
evidence (e.g., character styling tweaks, size changes); mark the completion date in each sub-plan file header.

### 3. Commits (English conventional; write each to disk before committing the next)

```
feat(sprites): add pixel sprite pack and shuffle registry
feat(config): add screen_saver dict option (enable/interval/switch/characters)
feat(tools): add pack rosters subcommand rendering roster preview
feat(screensaver): add full-terminal screensaver screen with idle trigger
feat(actions): add toggle_screensaver action (alt+shift+s)
docs: document screensaver options
chore: drop temporary preview scaffolding
```

Corresponding file grouping: sprites→`yate/editor_sprites/**`+`tests/test_editor_sprites.py`
+`tests/test_architecture.py` (UI_FREE_PACKAGES registration);
config→`yate/config.py`+`tests/test_config.py`; tools→`tools/pack/**`;
screensaver→`editor_view/screensaver.py`+`services/idle_tracker.py`+`app.py`
+`tests/test_screensaver.py`+`tests/test_idle_tracker.py`; actions→
`actions.py`+`keymaps/*`; docs→README×2+yaterc×2+resources changelog×2
+root CHANGELOG×2; chore→the deleted temporary preview directory.

### 4. Completion Criteria

- [ ] All three gates pass;
- [ ] Master plan and all sub-plans backfilled;
- [ ] Temporary directory does not exist;
- [ ] Commit sequence written to disk, working tree clean.
