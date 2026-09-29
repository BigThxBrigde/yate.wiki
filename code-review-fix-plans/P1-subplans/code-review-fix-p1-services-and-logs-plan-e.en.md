# SP5 — Services and logs robustness (S5 + S11 + S33 + S34 + S36 + S39 decision gate)

> Sources: [P1 batch 2 (S5)](../code-review-fix-suggestions-plan-b.md), [batch 5 (S11)](../code-review-fix-suggestions-plan-b.md),
> [batch 6 (S33/S34/S36/S39)](../code-review-fix-suggestions-plan-b.md). For the unified gates see
> [README §5](overview.md).

## Items

| Item | Evidence anchor | Content | Scale |
|---|---|---|---|
| S5 | [logs.py:278-280](../../../../yate/logs.py) | `_original_excepthook` is captured at import time; uninstall would overwrite a hook installed later by someone else | S |
| S36 | [logs.py:396-401, :522-523](../../../../yate/logs.py) | Crash report / trace file names collide at second granularity (`"w"` mode destroys each other) | S |
| S11 | [workspace.py:244-272](../../../../yate/services/workspace.py) | `walk_files` has no recursion depth limit (`limit` only bounds file count); `visible_tree` recurses with no symlink-cycle guard | M |
| S33 | [extensions.py:389-423](../../../../yate/services/extensions.py) | Failed extension modules remain in `sys.modules` | S |
| S34 | [extensions.py:290-301](../../../../yate/services/extensions.py) | A mistyped keymap name in `bind_key` silently results in no binding | S |
| S39 | [trust.py](../../../../yate/services/trust.py) | A symlink redirect alone can change the trust target | L (**decide the approach first**) |

## Exclusive file list (only these may be changed)

- `yate/logs.py`
- `yate/services/workspace.py`
- `yate/services/extensions.py`
- `yate/services/trust.py`
- `tests/test_crash.py`, `tests/test_tracing.py`, `tests/test_workspace_filter.py`,
  `tests/test_extensions.py`, `tests/test_trust.py` (new cases)

## Implementation steps

1. **Step 0 re-verification**: confirm the six anchors one by one (focus on S11: the current state of the `limit`
   parameter and whether `visible_tree` still lacks symlink protection; S39: the current store matching logic).
2. **S5**: defer capturing `sys.excepthook` to the first `install()` call; `uninstall()` restores the value as of
   install time; the constructor no longer touches `sys.excepthook`.
   Acceptance: forge a custom hook before install → install → uninstall → the forged hook is restored.
3. **S36**: append the pid to `build_err_path` and trace file names (`crash-YYYYMMDD-HHMMSS-<pid>.err`) or switch to
   microsecond precision (pick one; note the choice in the report).
   Acceptance: monkeypatch the clock to a fixed instant; two calls produce different paths.
4. **S11**: change `walk_files` and `visible_tree` to explicit-stack iteration; **the per-level ordering behavior must
   stay consistent with the existing test baseline** (directories first, `name.lower()`); give `visible_tree` the same
   symlink-cycle guard as `walk_files`. Acceptance: all existing ordering assertions in `test_workspace_filter` stay
   green; a 1500-level-deep chain directory does not blow up and a symlink pointing to an ancestor does not cause a
   stack overflow.
5. **S33**: in the `exec_module` exception branch, `sys.modules.pop(module_name, None)` first, then log the error.
   Acceptance: an extension that raises on import → the module name is not in `sys.modules`.
6. **S34**: when the keymap name is not found, `log.warning` (or an `api.message` notice) listing the available names.
   Acceptance: calling with a nonexistent keymap name → a warning appears and no exception is raised.
7. **S39 decision gate (ruled by the main agent before wave 3 starts)**:
   - A thorough fix requires changing the storage policy (persist the real path / inode verification / `:trust`
     refuses to write symlink paths), a large change surface that **also requires adjusting** the existing
     normalization-behavior guard
     `test_startup_treats_a_literal_symlink_entry_as_its_resolved_root`;
   - **By default this round does only minimal hardening**: `:trust` resolves before writing and rejects symlink
     entries;
   - Whichever tier is chosen, write the approach in the report before touching code.
8. **Subagent gates**:
   ```Shell
   .venv\Scripts\python.exe -m pyright yate/logs.py yate/services tests/test_crash.py tests/test_tracing.py tests/test_workspace_filter.py tests/test_extensions.py tests/test_trust.py
   .venv\Scripts\python.exe -m pytest tests/test_crash.py tests/test_tracing.py tests/test_workspace_filter.py tests/test_extensions.py tests/test_trust.py -q
   ```

## Notes

- S11's switch to iteration is this subplan's only risk point touching ordering semantics: first run
  `test_workspace_filter.py` to lock the baseline, then start.
- For the two items in the same file logs.py (S5/S36), do S5 first then S36, to avoid crossing the uninstall semantics
  with the naming change.
