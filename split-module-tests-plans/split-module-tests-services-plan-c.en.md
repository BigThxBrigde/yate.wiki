# plan-c: Splitting Unit Tests for services/extension Submodules (wave-1)



## Input



- `yate/services/extension_api.py` (336 lines: `ExtensionContext` / `ExtensionAPI`)

- `yate/services/extension_bridges.py` (221 lines: 4 `*ExtensionBridge`)

- Existing coverage reference: `tests/test_extensions.py` (22 cases, via the
  `services.extensions` facade — its fixture construction is the fixture template for this plan);
  `tests/test_ts_backend.py` (SyntaxExtensionBridge tree-sitter path);
  `tests/test_highlight.py:194` (precedent for the register_language cleanup pattern).



## Exclusive File List (Only These 2 Are New)



- `tests/test_extension_api.py`

- `tests/test_extension_bridges.py`



Gap statement (the parts not duplicated with test_extensions.py): bind_key decorator form /
`both` / `normal` aliases / positional arguments (Lua bridge), `command` decorator vs
`register_command`, accessors forwarding, second `start_scope` warning, `rollback_scope`
idempotence when there is no scope; direct testing of the 4 bridge classes other than the Syntax
bridge. The loader main path (ordering/trust/dedup/teardown isolation) is already covered by
test_extensions.py — **do not rebuild it**.



## I. tests/test_extension_api.py



Fixture template: follow the top of `test_extensions.py` to construct `ExtensionContext`
(`EditorSession(YateConfig())` + `Workspace` + `LspManager` +
`ActionRegistry`/`CommandRegistry` + collecting lambdas). Assert messages using a
`messages: list[str]` collector.



| Case | Behavior Point | Assertion |

|---|---|---|

| `test_bind_key_decorator_form_registers_binding` | `callback=None` returns a decorator | Decorate fn with `@api.bind_key("ctrl+shift+t", keymap="vsc")` → `keymaps.get("vsc").lookup("ctrl+shift+t")` is not None and invoking it hits fn |

| `test_bind_key_both_targets_two_keymaps` | `both` dual registration | keymap="both" → both vsc and vim lookups hit the same callback |

| `test_bind_key_normal_alias_binds_vsc_only` | `normal`→vsc alias | keymap="normal" → vsc hits, while vim's lookup for the same key keeps its original value |

| `test_bind_key_positional_keymap_argument_binds` | Lua bridge positional argument | `api.bind_key("g", fn, "vim")` → vim hits |

| `test_command_decorator_registers_raw_args_command` | `command` decorator | Decorate fn(args) with `@api.command("ext_cmd")` → `commands.get("ext_cmd")` is not None, and after execution the argument string `"with args"` is received |

| `test_register_command_default_description_applies` | Default description | `register_command("ext_cmd2", fn)` → description == `"extension command"` |

| `test_register_action_default_description_applies` | Default description | `register_action("ext_act", fn)` → description == `"extension action"` |

| `test_accessors_forward_to_context` | accessors forwarding | `api.buffer is ctx.session.buffer`, `api.doc is ctx.session.doc`, `api.workspace is ctx.workspace`, `api.keymaps is ctx.keymaps`, `api.app is ctx`, and `api.lsp`/`api.highlight`/`api.syntax`/`api.sprites` are the 4 bridge instances |

| `test_start_scope_second_call_drops_stale_pending_with_warning` | Stale scope defense | start_scope → register_action("x") → start_scope again → no `pytest.raises`, `caplog` contains `"extension scope restarted"` (logging.WARNNING level, logger `yate.services.extension_api`), old undo discarded (a later rollback does not revert x) |

| `test_rollback_scope_without_active_scope_is_noop` | Idempotence | Calling `rollback_scope()` directly without start_scope does not raise, and registrations are unchanged |



Regression scope:



```text

.venv\Scripts\python.exe -m pytest tests/test_extensions.py -q

```



## II. tests/test_extension_bridges.py



Fixture:

- `api` / `ctx`: same construction as in file one of plan-c;

- `restore_langdefs` (autouse): save/restore the langdefs global — follow the cleanup style of
  `test_highlight.py:194` `test_register_language_tokenizes_and_resolves_by_name`
  (the implementer reads that case and uses the same approach);

- `restore_sprites` (autouse): `register_character` writes to a process global — the fixture uses
  `SpriteExtensionBridge.unregister` (or editor_sprites' unregister) around the case to clear names
  prefixed with `test_sprite_`, with a fallback in teardown.

- `LspManager` construction for the LSP bridge: follow the existing LspManager instantiation in
  `tests/test_lsp.py` / `test_app_lsp.py` (the implementer reads them first; if there is no
  standalone-construction precedent, use `app.editor.lsp` — taken from `new_app()`/`YateApp`).



| Case | Behavior Point | Assertion |

|---|---|---|

| `test_lsp_bridge_register_server_maps_fields_to_config` | Argument→ServerConfig mapping | `register_server("probe", command="tss", filetypes=["ts"], args=["-x"], language_ids={"ts":"typescript"})` → the `command/args/filetypes/language_ids` of that server in the manager's config table are field-by-field equal; default fields `args == []`, `root_markers == DEFAULT_ROOT_MARKERS` |

| `test_lsp_bridge_statuses_reports_state_names` | statuses shape | After registration, `statuses()` is a `dict[str, str]` containing the `"probe"` key, whose value is the `.value` string of the state enum |

| `test_lsp_bridge_has_state_unknown_server_is_false` | Unknown server | `has_state("nope", "running") is False` |

| `test_highlight_bridge_register_resolves_and_pins_regex` | register→langdefs | `register(spec, "zzz")` → `lang_for("zzz") is spec`, `"zzz" in available_filetypes()`, resolution by name hits; prefer_regex pinning takes effect (assertion shape follows `test_highlight.py::test_register_language_tokenizes_and_resolves_by_name`: after registration, tokenizing sample text yields results from the regex backend vocabulary) |

| `test_highlight_bridge_spec_builds_langspec` | spec factory | `HighlightExtensionBridge.spec(name="x", ...)` returns a `LangSpec` instance with `name == "x"` |

| `test_highlight_bridge_available_lists_builtin_filetypes` | available passthrough | `HighlightExtensionBridge.available()` equals `available_filetypes()` and contains `"python"` |

| `test_sprite_bridge_register_and_unregister_roundtrip` | Sprite registration roundtrip | `register("test_sprite_rt", frames2x2, {"#": "#ffffff", ".": a valid color other than None})` → `"test_sprite_rt" in bridge.names()`; absent after `unregister`; bad frames (1 frame) → `ValueError` (same validation as the built-in roster) |

| `test_sprite_bridge_unregister_unknown_raises_key_error` | Unknown name | `unregister("no_such_sprite")` → `pytest.raises(KeyError)` |

| `test_syntax_bridge_register_rejects_unresolvable_grammar` | Optional-dependency failure surface | Per the ts availability check in `test_ts_backend.py`: not installed → `pytest.raises(RuntimeError)`; installed → `register_tree_sitter("nope_lang", grammar="no_such_pack", extensions=["npx"], query="(comment) @comment")` → `pytest.raises(ValueError)` and `available_filetypes()` does not contain `"npx"` (all-or-nothing) |



Regression scope:



```text

.venv\Scripts\python.exe -m pytest tests/test_extensions.py tests/test_ts_backend.py tests/test_highlight.py -q

```



## Acceptance Commands



```text

.venv\Scripts\python.exe -m pytest tests/test_extension_api.py tests/test_extension_bridges.py -q

.venv\Scripts\python.exe -m pyright tests/test_extension_api.py tests/test_extension_bridges.py

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q

```



## Risks and Rollback



- **Global pollution**: the langdefs / sprites registries are process globals — the two autouse
  fixtures force restoration; if restoration is missed, other cases are affected
  (symptom: intermittent failures in `test_highlight.py` /
  `test_editor_sprites.py`) → check the fixture first.

- If the LSP bridge test cannot construct `LspManager` independently of App → switch to taking
  `app.editor.lsp` via `new_app()` (inside pilot), with the deviation recorded in the execution log.

- Rollback = delete the 2 test files, zero product impact.



## Execution Log



(2026-10-12, backfilled by plan-executor.)



- New files and case counts: `tests/test_extension_api.py` (10 cases),
  `tests/test_extension_bridges.py` (9 cases), 19 total; zero changes to `yate/` and `tools/`
  (git status shows no modified files, only new test files).

- Actual commands and exit codes:

  - `pytest tests/test_extension_api.py tests/test_extension_bridges.py -q`
    → 19 passed, exit 0;

  - `pytest tests/test_extensions.py -q` → 22 passed, exit 0 (step one regression);

  - `pytest tests/test_extensions.py tests/test_ts_backend.py
    tests/test_highlight.py -q` → 157 passed, exit 0 (step two regression);

  - `pyright tests/test_extension_api.py tests/test_extension_bridges.py`
    → 0 errors, 0 warnings, 0 informations, exit 0;

  - `pytest tests/test_architecture.py -q` → 29 passed, exit 0
    (29 architecture cases measured; the 28 recorded in the rules doc §VI is the 2026-10-09 figure).

- Implementation details and deviations (all evidence-backed by actual runs):

  1. **Warning capture uses `_LogCapture` instead of `caplog`**: the `yate` root logger has
     `propagate = False` (`yate/logs.py:516`), so caplog cannot see child logger records
     (same precedent at `tests/test_extensions.py:30-35`); the assertion substance is unchanged
     (message contains "extension scope restarted", levelno == WARNING,
     logger name `yate.services.extension_api`, and exactly 1 record).

  2. **`LspManager.configs` is a method, not a property** (`manager.py:167`):
     the assertion retrieves the config table by calling `api.app.lsp.configs()`.

  3. **`type_def_words` semantics**: the word itself is colored as keyword, and makes the
     following identifier colored as type (precedent semantics from `test_highlight.py:194`);
     the sample line and assertions were adjusted accordingly
     (`zzk`→keyword, `zzt`→keyword, `ZzType`→type).

  4. **The LSP bridge needs no App**: `LspManager()` can be constructed standalone
     (precedent at `test_lsp.py:627`), so the fallback path in the risk clause
     ("take `app.editor.lsp` via `new_app()`") was not triggered.

  5. **`restore_langdefs` also restores `engine._REGEX_PINNED`**: the bridge's
     `register` writes to the regex-pinned set (a process global), so it is snapshotted/restored
     together in the fixture; access to that private name follows the file-level
     `# pyright: reportPrivateUsage=false` convention in `test_ts_backend.py`.

  6. The `root_markers` assertion is written as `list(DEFAULT_ROOT_MARKERS)`:
     `ServerConfig.root_markers` is a `list[str]`, and a direct `==` against the tuple constant is
     always false, so element-wise equality matches the plan's intent.
