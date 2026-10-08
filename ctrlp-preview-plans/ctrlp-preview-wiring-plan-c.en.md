# plan-c: Wiring (L3)

> See `overview.md` for the master plan. Prerequisite: the new constructor parameters from plan-b.

> This wave is a single-point change; its value lies in formally connecting the L0 configuration with the L2 component and running the architecture guards.

## I. Goal

`OverlayFlows._palette()` passes `YateConfig.file_preview` into `PaletteScreen`,

so that Ctrl+P takes effect across the full call chain.

## II. Exclusive File List

- `yate/overlays.py` (modify)

## III. Per-File Change Details

The `_palette()` method in `yate/overlays.py` (currently lines 170–182) passes one additional keyword argument when constructing `PaletteScreen`:

```python

return PaletteScreen(

    mode,

    workspace=self.workspace,

    commands=self.commands,

    actions=self.actions,

    open_path=self._open_path,

    focus_editor=self._focus_editor,

    execute_action=self._execute_action,

    run_command=self._run_command,

    refresh=self._refresh,

    preview=self.config.file_preview,

)

```

- `OverlayFlows.__init__` already holds `self.config: YateConfig` (overlays.py:41,60),

  **zero new injection, zero new import, zero whitelist change**.

- `open_command_palette()` (commands mode) goes through the same construction; `PaletteScreen`

  internally ignores the preview (handled in plan-b), so this wave makes no mode distinction.

## IV. Architecture Boundary Self-Check

- R11: The flow module importing `editor_view` is a frozen legacy state; no new imports added this time ✓
- Capability injection: does not hold an App handle; `config` is a concrete object injected at construction time ✓
- R8: `file_preview` is a frozen dataclass concrete instance ✓
- R5/R7/R1/R2/R6: the change does not touch these surfaces; `tests/test_architecture.py` with 22 cases

  serves as a guard verified in the acceptance command ✓

## V. Acceptance Commands (within worktree)

```powershell

.venv\Scripts\python.exe -m pytest tests/test_architecture.py tests/test_dispatch_guards.py -q

.venv\Scripts\python.exe -m pyright yate/overlays.py

```

Expected: all green + zero pyright diagnostics.

## VI. Rollback

Single-parameter revert; committed in the same change as plan-b, with no independent rollback surface.
