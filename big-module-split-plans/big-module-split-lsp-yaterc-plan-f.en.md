# Wave f: manager → parsing; yaterc → yaterc_options (issue IKK5F7)



## Goal 1: `editor_lsp/manager.py` (833) → `parsing.py`



- New `yate/editor_lsp/parsing.py` (~230 lines) — pure functions for "line format → buffer coordinates":

  - `_to_utf16`, `_from_utf16` (55–76);

  - `_unwrap_completion`, `_range_from`, `_range_to_buffer_cols`,
    `_parse_completion_item` (530–647, staticmethod → module function, signature unchanged);

  - `_parse_diagnostics` (679–743).

  imports: `Document` + `.client` (Completion/Diagnostic/DiagnosticSeverity);

  client does not import parsing, so no cycle; editor_lsp still does not import upper layers.

- `manager.py` (~630 lines): retain all state orchestration (registration/client/lifecycle/debounce/
  shutdown — `register_server`/`ensure_client`/four hooks/`shutdown_all` share
  `_configs`/`_clients`/`_starting`/`_open`/`_change_timers`/`_bg_tasks`
  six containers, which are a reasonable component of the A11 exemption); `request_completion` stays in manager,
  parsing calls changed to `parsing.*`; manager keeps `from .parsing import _to_utf16,
  _from_utf16` re-export import (`test_lsp.py:646` two references unchanged).

- Package root `__init__.py` unchanged (parsing not added to re-export, §三.5 guard not triggered).

- Note: `tests/test_lsp.py:771` monkeypatch
  `yate.editor_lsp.manager.CHANGE_DEBOUNCE_S` — constant stays in manager, no change needed.



## Goal 2: `yaterc.py` (803) → `yaterc_options.py`



- New `yate/yaterc_options.py` (~630 lines): extract L193–803 entirely
  `_extract_*` / `_parse_*` / `_require_*` (path string extraction, extensions,
  disabled_extensions, theme_dirs, journey scores, screen_saver, file_preview,
  `_extract_options` main table, language_servers, `_parse_language_server`,
  two generic validators). Depends only on stdlib + `yate.config` (does not need `yate.logs`,
  as there are no log calls in that range).

- `yaterc.py` (~200 lines): retain docstring (trimmed to loader responsibility),
  `RC_FILENAME` (74), `log` (76), `user_config_path` (79),
  `find_project_config` (84), `default_rc_paths` (100), two PEP 695
  callback **type aliases** `ThemeRegistrar` / `ThemeDirLoader` (119–124, N30 injection
  callback vocabulary, not classes), **`load_config` (127, public API in place —
  `yate/cli.py:299` and `tests/test_cli.py:203/248/440`
  `patch("yate.yaterc.load_config")` unchanged)**; its
  calls to `_extract_*` changed to import via `yaterc_options`
  (verified no `log.*` calls in 193–803 range, `yaterc_options.py` does not need
  `yate.logs`).

- import direction: `yaterc.py → yaterc_options.py → (yate.config, stdlib)`, one-way.

- Architecture guard: append `"yaterc_options.py"` to the `UI_FREE_FILES` tuple in
  `tests/test_architecture.py` (keep UI-free: do not import editor_view/textual.app).



## Rules-side sync



- Line-count guard exemption set (`tests/test_architecture.py`) remove `yaterc.py` and
  `editor_lsp/manager.py`;

- `.trae/rules/architecture-boundaries.md` §三.7 exemption list remove
  `manager.py`, `yaterc.py` entries synchronously;

- Same rule doc §六 "R4" entry text: guard surface `UI_FREE_FILES` add mention of
  `yaterc_options.py` (consistent with the test-side addition).



## Acceptance commands



```powershell

.venv\Scripts\python.exe -m pyright yate/editor_lsp/ yate/

.venv\Scripts\python.exe -m pytest tests/test_lsp.py tests/test_config.py tests/test_cli.py tests/test_diagnostics.py tests/test_app_lsp.py tests/test_architecture.py -q

```



## Estimate



`parsing.py` ~230; `manager.py` ~630; `yaterc_options.py` ~630;
`yaterc.py` ~200.



## Full gate (wave f complete = all waves complete)



```powershell

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

.venv\Scripts\python.exe -m pytest tests/ -q --cov=yate --cov-fail-under=75

```
