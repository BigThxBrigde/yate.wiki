# yate Code Review — Test Mock Target Verification — 2026-09-23

## Test Mock Target Verification — 2026-09-23

> Source: the large-scale mechanical path change after the layered refactoring (`app.doc` → `app.editor.session.doc`) may have left mock targets un-updated, causing them to **silently stop working**
> (the patch target still resolves, but the code under test no longer looks it up there). The verification criterion is therefore not "does the target exist", but "**does the usage point look it up through that module**".

- [x] **All 22 mock targets (15 distinct targets) verified, no silent breakage** — `tests/`
  - `yate.app.YateApp` / `yate.config.load_config` / `yate.editor_view.manual.load_changelog_markdown`:
    the consumer `yate/cli.py` uses only **lazy imports inside functions** ([`cli.py:155`](../../yate/cli.py) / `:178` / `:229` / `:279`),
    so binding happens while the patch is in effect ✓;
  - `yate.logs.crash.install` / `.uninstall`: what is patched is the `CrashService` **instance attribute**, and cli calls through the same instance
    ([`cli.py:157`](../../yate/cli.py) / `:216`) ✓;
  - `yate.editor.run_shell`: `editor.py` calls it as a module global ([`editor.py:1081`](../../yate/editor.py) / `:1112`) ✓
    — this is the correct form of the `yate.app.run_shell` → `yate.editor.run_shell` migration suggested by this review, already in place;
  - `yate.diagnostics._section_fonts` / `format_report`: the `sections` list is a **function-local variable** of `format_report`
    ([`diagnostics.py:84-97`](../../yate/diagnostics.py)), resolved as a module global at runtime; same for `print_report` (`:126`) ✓;
  - `yate.editor_syntax.ts_backend.ts_available` / `yate.editor_syntax.resolve_filetype` / `available_filetypes`:
    the code under test [`diagnostics.py:313-316`](../../yate/diagnostics.py) uses **imports inside functions** ✓;
  - `yate.editor_lsp.manager.CHANGE_DEBOUNCE_S`: used as a module global within the same module ([`manager.py:330`](../../yate/editor_lsp/manager.py)) ✓;
  - `yate.editor_view.manual.files`: module-global `files(...)` inside `manual.py` ✓;
  - `yate.editor_term.shells.shutil.which` / `yate.extensions.python_lsp.sys.executable`:
    these are "patches applied to real module objects" (`shutil` / `sys`); they work but the blast radius is **global**, relying on mock's automatic restore as the safety net ✓;
  - Another 12 cases of `patch.object(<runtime object>, ...)` (`ts_langs._LANGS`, `app.editor.lsp`, `Workspace.walk_files`, etc.)
    do not depend on string paths and are naturally immune to refactoring drift ✓.
  - Evidence: `pytest tests/test_cli.py tests/test_diagnostics.py tests/test_shell.py tests/test_changelog_view.py
    tests/test_lsp.py tests/test_python_lsp_ext.py tests/test_ts_backend.py -q` → **exit 0, all green**.
  - Conclusion: `tests/` **requires no changes**; the verification script was a temporary file and has been deleted.
