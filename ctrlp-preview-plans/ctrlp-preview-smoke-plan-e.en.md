# plan-e: Smoke scenarios (tools/smoke_test)



> Overview in `overview.md`. Prerequisites: plan-b (preview UI) and plan-c (wiring).

> The official form of project smoke testing is the `tools/smoke_test` scenario registry (`python -m tools.smoke_test` to run), not a temporary script — this wave registers the preview end-to-end behavior as a permanent scenario.



## I. Goals



Drive the full chain of real `YateApp` + pilot for Ctrl+P → preview rendering → confirm open, covering the three paths "preview rendering / large-file truncation / enable=False disabled", and pass the registry guards of `tests/test_smoke_harness.py` (unique name, valid tags, docstring present).



## II. Exclusive file list



- `tools/smoke_test/scenarios/palette_preview.py` (new)

- `tools/smoke_test/scenarios/__init__.py` (edit: register new module)



## III. Per-file change details



### `tools/smoke_test/scenarios/palette_preview.py` (new)



Mirror the shape of `scenarios/core.py::_file_palette` (lines 45-62) and `scenarios/files.py`: `from ..harness import Check, Scenario, ScenarioResult, new_app, snapshot_svg`, `from ._base import type_text, wait_until`, `__all__ = ["SCENARIOS"]`, each scenario an async def signature `(tmp: Path) -> ScenarioResult` + docstring.



Scenario 1: `palette_preview_renders` (tags `("files",)`)



- Fixture: `tmp / "alpha.py"` (content includes `def greet():\n    return "hi"\n`), `tmp / "notes.txt"`;

- `app = new_app(target=tmp)`; `run_test(size=(110, 32))` (same as file_palette);

- `ctrl+p` → `Check("palette_open", 2, len(app.screen_stack))`;

- `type_text(pilot, "alpha")` to filter;

- `wait_until(pilot, <preview-ready predicate>)` — predicate from PaletteScreen probe: `screen = app.screen`; `screen.query("#palette-preview")` is non-empty and `screen._preview_cache` contains the Path of `alpha.py` (a reliable signal that the worker completed; scenario modules are allowed to probe internals, as the test_smoke_harness precedent shows);

- checks: preview widget exists, cache entry `note is None` and first line of `lines` contains `def greet`, `tokens` is non-empty (syntax highlighting takes effect);

- `enter` to open → `Check("doc.name", "alpha.py", ...)` + `Check("palette_closed", 1, len(app.screen_stack))`;

- `rows = snapshot_svg(app, tmp)` to archive.



Scenario 2: `palette_preview_truncates` (tags `("files",)`)



- Fixture: `tmp / "big.py"` written with 3000 lines (loop of `"x = 1"`);

- ctrl+p → filter "big" → wait_until cache ready;

- checks: cache entry `truncated is True`, `len(lines) == 2000` (default max_lines), widget rendered text contains "truncated" (from RichLog's renderable/internal lines probe, subject to the actually assertable form at implementation time).



Scenario 3: `palette_preview_disabled` (tags `("files",)`)



- Fixture: `tmp / "project"` subdirectory + `yaterc` (`file_preview = {"enable": False}\n`) + `plain.txt`; `os.chdir(project)` + `finally` restore cwd (`files.py::_workspace_trust` precedent);

- `new_app(target=...)` to start (project yaterc takes effect via `find_project_config`);

- ctrl+p → checks: `query("#palette-preview")` is empty, PaletteScreen has no `with-preview` class, result area still renders (`filtered_count >= 1`), `enter` opens `plain.txt` normally (regression protection: disabled state matches the old behavior).



### `tools/smoke_test/scenarios/__init__.py`



- Add to the import section: `from .palette_preview import SCENARIOS as _PALETTE_PREVIEW`;

- Place it in the `SCENARIOS` concatenation list after `*_FILES` (group by feature proximity);

- `__all__` and re-export helpers unchanged.



## IV. Registry guard self-check (verified by test_smoke_harness)



- Scenario names are unique (no conflict with `palette_preview_*` prefix);

- tags ∈ `harness.TAGS` — all reuse `("files",)` (same as the entire files.py group), do not change TAGS;

- Each scenario coroutine has a docstring;

- Scenarios do not write to the repository or change global state (chdir scenarios restore in finally).



## V. Acceptance commands (within worktree)



```powershell

.venv\Scripts\python.exe -m pytest tests/test_smoke_harness.py -q

.venv\Scripts\python.exe -m tools.smoke_test

```



Expected: harness guards all green; smoke runs all 3 new scenarios passing and existing scenarios with no regression.

(If the smoke CLI supports filtering by name, run the 3 new scenarios individually first then the full run; at implementation time confirm parameters via `python -m tools.smoke_test --help`. Baseline files are not required — the diff mechanism compares against existing baselines, and new scenarios without a baseline do not block; if the process requires them, use the smoke CLI's write-baseline entry to generate and commit together.)



## VI. Rollback



Scenario file + two lines of registration in `__init__.py`, clean revert; does not affect existing scenarios and baselines.
