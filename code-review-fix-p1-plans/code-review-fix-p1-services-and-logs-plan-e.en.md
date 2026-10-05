# SP5 — Service and Log Robustness (S5 + S11 + S33 + S34 + S36 + S39 Decision Gate)



> **Implementation Status**: ✅ Implemented — Full verification on 2026-10-05: documentation claims are consistent with code artifacts.

> ](../code-review-fix-plans/code-review-fix-suggestions-plan-b.md). Unified gate see [README §5](overview.md).



## Items



| Item | Evidence Anchor | Content | Scale |
|---|---|---|---|
| S5 | [logs.py:278-280](../../../yate/logs.py) | `_original_excepthook` captured at import time, uninstall overwrites hooks installed later by others | S |
| S36 | [logs.py:396-401、:522-523](../../../yate/logs.py) | Crash report / trace file name second-level collision (`"w"` mode mutual destruction) | S |
| S11 | [workspace.py:244-272](../../../yate/services/workspace.py) | `walk_files` recursion depth unbounded (`limit` only limits file count); `visible_tree` recursive with no symlink loop protection | M |
| S33 | [extensions.py:389-423](../../../yate/services/extensions.py) | Failed extension module lingers in `sys.modules` | S |
| S34 | [extensions.py:290-301](../../../yate/services/extensions.py) | `bind_key` silently binds nothing when keymap name is misspelled | S |
| S39 | [trust.py](../../../yate/services/trust.py) | A symlink redirect can change the trusted target | L (**decide plan first**) |



## Exclusive File List (only these may be changed)



- `yate/logs.py`

- `yate/services/workspace.py`

- `yate/services/extensions.py`

- `yate/services/trust.py`

- `tests/test_crash.py`, `tests/test_tracing.py`, `tests/test_workspace_filter.py`,

  `tests/test_extensions.py`, `tests/test_trust.py` (new test cases)



## Implementation Steps



1. **Step 0 Review**: Verify each of the six anchors one by one (focus on S11: current state of the `limit` parameter, whether `visible_tree` still lacks symlink protection; S39: current state of store matching logic).

2. **S5**: Defer `sys.excepthook` capture to the first call of `install()`; `uninstall()` restores the value captured at install time; the constructor no longer touches `sys.excepthook`.
   Acceptance: forge a custom hook before install → install → uninstall → restored to the forged hook.

3. **S36**: Append pid to `build_err_path` and trace file name (`crash-YYYYMMDD-HHMMSS-<pid>.err`), or switch to microsecond precision (choose one, note in report).
   Acceptance: monkeypatch the clock to a fixed moment, two calls produce different paths.

4. **S11**: Change `walk_files` and `visible_tree` to explicit stack iteration; **per-level sorting behavior must remain consistent with the existing test baseline** (directories first, `name.lower()`); add to `visible_tree` the same symlink loop protection as in `walk_files`. Acceptance: existing `test_workspace_filter` order assertions all pass; a newly added 1500-level deep chained directory does not blow up; a symlink pointing to an ancestor does not cause stack overflow.

5. **S33**: In the `exec_module` exception branch, first `sys.modules.pop(module_name, None)` then log the error.
   Acceptance: an extension that throws on import → module name not in `sys.modules`.

6. **S34**: When a keymap name is not found, `log.warning` (or `api.message` prompt) listing available names.
   Acceptance: calling with a non-existent keymap name → warning appears and no exception is raised.

7. **S39 Decision Gate (decided by the main agent before Wave 3 starts)**:
   - A complete fix requires changing the storage strategy (persist the real path / inode verification / `:trust` rejects writing symlink paths), which is a large change and **requires synchronized adjustment** of the existing normalization behavior guard
     `test_startup_treats_a_literal_symlink_entry_as_its_resolved_root`;
   - **By default this round only does minimal hardening**: `:trust` resolves before writing and rejects symlink entries;
   - Regardless of the tier chosen, write the plan in the report before acting.

8. **Subagent Gate**:
   ```Shell
   .venv\Scripts\python.exe -m pyright yate/logs.py yate/services tests/test_crash.py tests/test_tracing.py tests/test_workspace_filter.py tests/test_extensions.py tests/test_trust.py
   .venv\Scripts\python.exe -m pytest tests/test_crash.py tests/test_tracing.py tests/test_workspace_filter.py tests/test_extensions.py tests/test_trust.py -q
   ```



## Notes



- S11's iteration change is the only risk point touching sorting semantics in this subplan: first run `test_workspace_filter.py` to solidify the baseline, then proceed.

- logs.py has two spots in the same file (S5/S36): do S5 first then S36, to avoid cross-contamination between uninstall semantics and naming changes.
