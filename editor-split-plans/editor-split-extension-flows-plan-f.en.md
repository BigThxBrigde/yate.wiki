# plan-f: Extract ExtensionFlows (extension_flows.py)

> Prerequisite: plan-b/c/d/e have been merged; line-number anchors: after wave-2, editor.py has 1196 lines, 2026-09-29

> Verified and updated by actual grep (member set and dependency evidence unchanged, only line-number offsets).

## I. Responsibilities and Migration Checklist

`extension_flows.py::ExtensionFlows` takes over the extension startup flow from editor.py (around :1243-1316; actual `def` start points :1243/:1260/:1296).

Members to migrate (3):

| Member | editor.py line | Dependency evidence |
|---|---|---|
| `load_startup_services` | :1243-1258 | `load_startup_extensions` (loader, config, ext_dirs, ext_files), `_register_configured_servers` |
| `trust_cwd_extensions` | :1260-1294 | `Path.cwd()`, `trust_workspace`, `extension_loader.load_directory`, `message` |
| `_register_configured_servers` | :1296-1316 | `extension_api.lsp` bridge, `config.language_servers` |

### Buffer Ownership Ruling: `_ext_messages` Stays in Editor

It is not extension-private state, but rather **Editor's pre-mount message buffer**:

- The seed is yaterc errors rather than extension messages (:315-317 `[f"yaterc: {err}" for err in self.config.errors]`);
- `_report` (:423-428) buffers pre-mount warnings for the document-open path; after plan-d these calls live inside DocumentFlows and fall back into this buffer through the injected `report` callback;
- `on_mount` performs a unified flush (:387-388, joined with `"; "` then kind="warn").

Therefore `load_startup_services` now **returns** the warning list from `load_startup_extensions`, and the caller extends it into the buffer — Editor retains buffer ownership, and ExtensionFlows does not write back to Editor's private state.

headless semantics unchanged: `--diag` only requires that load has occurred. Evidence: `diagnostics.format_report` reads `editor.config / ext_dirs / ext_files / extension_loader.loaded / lsp` (diagnostics.py:243-375, grep evidence) and does **not** read `_ext_messages`; under headless the buffer is never flushed anyway, so discarding the return value is equivalent to the current behavior.

## II. Constructor Signature and Wiring

```python

ExtensionFlows(

    ed.extension_loader, ed.extension_api, ed.config,

    ed.ext_dirs, ed.ext_files, message=ed.message,

)

```

- Wiring point: end of `_build_models` (after `extension_loader` :114); all six dependencies are ready at that point.
- `message` injection for `trust_cwd_extensions` is retained (`:trust` is a command, reachable only after mount).
- `on_unmount` :404 `self.extension_loader.teardown_all()` is **left untouched** — it is a 1:1 direct call to a concrete collaborator (§IV interaction table, row 1); wrapping it in `extension_flows.teardown_all()` would only be a thin delegation.

## III. Callers Changed to Direct Calls (grep-driven, asserting unchanged semantics)

| Location | Change |
|---|---|
| editor.py on_mount :379 | `self.load_startup_services()` → `self._ext_messages.extend(self.extension_flows.load_startup_services())` |
| yate/cli.py:329 | `app.editor.load_startup_services()` → `app.editor.extension_flows.load_startup_services()` |
| yate/commands.py:128 | `editor.trust_cwd_extensions()` → `editor.extension_flows.trust_cwd_extensions()` |
| tests/test_diagnostics.py:36/258 | Same shape as cli: `app.editor.extension_flows.load_startup_services()` |
| tests/test_cli.py:41-44/239 | Stub object gains an `extension_flows` shape (`load_startup_services_called` counter moves into the stub flows; the cli access path is `editor.extension_flows.load_startup_services`) |
| tests/test_app_textual.py:2859 | → `app.editor.extension_flows.trust_cwd_extensions()` |
| tests/test_app_textual.py:2854/2887/2918/2941 | Reading `app.editor._ext_messages` **unchanged** (buffer stays in Editor) |
| editor.py | Delete the extensions section :1347-1422; clean up imports: `load_startup_extensions` (:62), `trust_workspace` (:65) move into the new module (`ExtensionAPI`/`ExtensionContext`/`ExtensionLoader` :58-63 stay — still used by `_build_models` and `extension_context`) |

## IV. Rule Synchronization (Master Outline §VI Matrix)

- `architecture-boundaries.md` §I L3 flow module enumeration gains `extension_flows.py`.
- `tests/test_architecture.py` `UI_FROZEN_FILES` gets **no new entry** — evidence shows extension_flows imports only `services.extensions` / `services.trust` / `config` / `pathlib`, with zero editor_view dependency (unlike plan-d/e, no R11 whitelist needed).

## V. Acceptance Commands (all exit code 0; probe exit code 1 = pass)

```powershell

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

.venv\Scripts\python.exe -m pytest tests/ -q

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q

# Actual --diag run (headless path regression, [extensions] section normal, exit code 0)

.venv\Scripts\python.exe -m yate --diag | Select-Object -First 20

# Probe: target members have left editor.py (exit code 1 = no match)

Select-String -Path yate/editor.py -Pattern "def load_startup_services|def trust_cwd_extensions" ; echo "exit=$LASTEXITCODE"

```

## VI. Commit

`refactor(editor): extract extension startup flows`

## VII. Risks and Rollback

- The only non-mechanical change in this wave is the test_cli stub shape — the stub is rebuilt according to the path cli actually accesses, without changing assertion semantics (it suffices that the `--diag` path is exercised).
- The `load_startup_services` return-value semantics change (None → list[str]) affects only the in-editor.py `extend` call site; cli/tests discard the return value, which is behaviorally equivalent to the current state (see §I evidence).
- Rollback: single-commit `git revert`.

## VIII. Execution Log (wave-5 actual backfill, 2026-09-29)

**Result: all gates green, committed per §VI.**

| Gate | Command | Actual result |
|---|---|---|
| pyright strict | `python -m pyright yate/ tests/ tools/` | **0 errors** (0 on first run) |
| full pytest | `python -m pytest tests/ -q --cov=yate --cov-fail-under=75` | all green, **coverage 90.72%** |
| architecture guard | `python -m pytest tests/test_architecture.py -q` | **20 passed** |
| `--diag` actual run | `python -m yate --diag` | exit code 0, `[extensions]` section renders normally |
| smoke | `python -m tools.smoke_test run` | **932/932 checks, 89/89 scenarios, exit 0** (82.3s) |
| probe | `Select-String -Path yate/editor.py -Pattern "def load_startup_services|def trust_cwd_extensions|_register_configured_servers"` | no match (members have left editor.py) |

**Line count**: editor.py 958 → **882** (numstat +12/-88); new `extension_flows.py` at **125** lines.

**Deviations and implementation notes** (relative to the plan text):

1. **Line-number anchors**: drifted again after wave-4; actual `def` start points are `load_startup_services` :882 / `trust_cwd_extensions` :899 / `_register_configured_servers` :935, on_mount call site :414, cli.py :329, commands.py :128 (member set and dependency evidence consistent with the plan).
2. **The extensions section is the end of the file**: deleting that section also cleaned up 3 historical blank lines at the file tail, so editor.py now ends with `sync_explorer_visibility` (single newline, PEP 8).
3. **`load_startup_services` returns `list[str]`**: implemented per the §I ruling — loader warnings are returned to the caller, `on_mount` does `self._ext_messages.extend(...)`, buffer ownership stays in Editor; headless `--diag` discards the return value, behavior equivalent to before the migration (verified passing).
4. **test_cli stub**: per plan, added `_FakeFlows` (`load_startup_services` returns `[]` and counts calls), held by `_FakeEditor.extension_flows`; assertion changed to `editor_arg.extension_flows.load_startup_services_called`, assertion semantics unchanged.
5. **`message` injected as `Callable[[str, str], None]`**: the 4 message calls inside `trust_cwd_extensions` changed to the 2-argument positional form (`"error"` / `"info"`), consistent with the window_flows/document_flows convention.
6. **Rule synchronization**: §I L3 enumeration gains `extension_flows.py`; R11's editor_view frozen list does **not** include it (zero editor_view dependency; plan §IV explicitly says not to register it under R11); `UI_FROZEN_FILES` gets no new entry.
