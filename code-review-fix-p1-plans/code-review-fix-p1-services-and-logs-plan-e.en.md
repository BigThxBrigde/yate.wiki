# SP5 — Service and Log Robustness (S5 + S11 + S33 + S34 + S36 + S39 Decision Gate)

> **Implementation Status**: ✅ Implemented — 2026-10-05 full verification: document self-description is consistent with code artifacts.

> ](../code-review-fix-plans/code-review-fix-suggestions-plan-b.md). Unified gate see [README §5](overview.md).

## Items

| Item | Evidence Anchor | Content | Scale |
|---|---|---|---|
| S5 | [logs.py:278-280](../../../yate/logs.py) | `_original_excepthook` captured at import time; uninstall overwrites hooks installed by others afterward | S |
| S36 | [logs.py:396-401、:522-523](../../../yate/logs.py) | Crash report / trace filename second-level collision (`"w"` mode mutual destruction) | S |
| S11 | [workspace.py:244-272](../../../yate/services/workspace.py) | `walk_files` recursion depth has no upper bound (`limit` only limits file count); `visible_tree` recursion with no symlink loop protection | M |
| S33 | [extensions.py:389-423](../../../yate/services/extensions.py) | Failed extension modules remain in `sys.modules` | S |
| S34 | [extensions.py:290-301](../../../yate/services/extensions.py) | `bind_key` silently binds nothing on mistyped keymap name | S |
| S39 | [trust.py](../../../yate/services/trust.py) | symlink redirection can change the trust target | L (**decide approach first**) |

## Exclusive File List (only these may be modified)

- `yate/logs.py`

- `yate/services/workspace.py`

- `yate/services/extensions.py`

- `yate/services/trust.py`

- `tests/test_crash.py`, `tests/test_tracing.py`, `tests/test_workspace_filter.py`,
  `tests/test_extensions.py`, `tests/test_trust.py` (new test cases)

## Implementation Steps

1. **Step 0 Review**: Confirm each of the six anchors one by one (focus on S11: current state of the `limit` parameter, whether `visible_tree` still lacks symlink protection; S39: current state of the store matching logic).

2. **S5**: Delay capturing `sys.excepthook` until the first call to `install()`; `uninstall()` restores the value at the moment of install; the constructor no longer touches `sys.excepthook`.

   Acceptance: forge a custom hook before install → install → uninstall → restored to the forged hook.

3. **S36**: Append pid to `build_err_path` and trace filenames (`crash-YYYYMMDD-HHMMSS-<pid>.err`) or switch to microsecond precision (choose one, note in the report).

   Acceptance: monkeypatch the clock to fix the same moment; two calls produce different paths.

4. **S11**: Change `walk_files` and `visible_tree` to explicit stack iteration; **the per-level sorting behavior must remain consistent with the existing test baseline** (directories first, `name.lower()`); add the same symlink loop protection to `visible_tree` as `walk_files`. Acceptance: existing `test_workspace_filter` ordering assertions all pass; a newly added 1500-level deep chain directory does not blow up, and a symlink pointing to an ancestor does not stack-overflow.

5. **S33**: In the `exec_module` exception branch, call `sys.modules.pop(module_name, None)` before recording the error.

   Acceptance: an extension that throws on import → module name is not in `sys.modules`.

6. **S34**: On a keymap name miss, `log.warning` (or `api.message` prompt), listing the available names.

   Acceptance: calling with a non-existent keymap name → warning appears and no exception is raised.

7. **S39 Decision Gate (ruled by the main agent before wave three starts)**:

   - A full fix requires changing the storage strategy (persist real paths / inode verification / `:trust` rejects writing symlink paths), which is a large change with **required synchronous adjustments** to the existing normalization behavior guard
     `test_startup_treats_a_literal_symlink_entry_as_its_resolved_root`;

   - **By default, this round only does minimal hardening**: `:trust` resolves before writing and rejects symlink entries;

   - Regardless of which tier is chosen, write down the approach in the report before acting.

8. **Subagent Gate**:

   ```Shell

   .venv\Scripts\python.exe -m pyright yate/logs.py yate/services tests/test_crash.py tests/test_tracing.py tests/test_workspace_filter.py tests/test_extensions.py tests/test_trust.py

   .venv\Scripts\python.exe -m pytest tests/test_crash.py tests/test_tracing.py tests/test_workspace_filter.py tests/test_extensions.py tests/test_trust.py -q




```

## Notes

- S11 changing to iteration is the only risk point in this sub-plan touching sorting semantics: first run `test_workspace_filter.py` to solidify the baseline, then proceed.

- logs.py has two spots in the same file (S5/S36); do S5 first then S36, to avoid cross-contamination between uninstall semantics and naming changes.
