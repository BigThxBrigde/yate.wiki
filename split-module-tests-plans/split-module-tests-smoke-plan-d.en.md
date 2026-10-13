# plan-d: Add smoke scenarios (wave-2, serial)



## Inputs



- Harness: `tools/smoke_test/harness.py` (`new_app` / `Scenario` / `Check` /

  `snapshot_svg`; no new TAGS, use `"integration"`)

- Helpers: `tools/smoke_test/scenarios/_base.py` (`run_command` / `type_text` /

  `wait_until` / `message_text`)

- Wiring point: `yate/editor.py:108-109` — `ed.extension_api = ExtensionAPI(...)`

  and `ed.extension_loader = ExtensionLoader(ed.extension_api)`; `Editor` also

  exposes the `extension_loader` attribute (editor.py:330 class annotation).

- Loading entry point: `yate/services/extension_loader.py:205`

  `load_startup_extensions(loader, config, *, ext_dirs=(), ext_files=())`

  returns a list of user-facing messages.

- Theme template: `yate/resources/theme_examples/ayu_theme.example` (a valid theme file

  shape, containing a `register_theme(Theme(...))` call).

- Scenario shape reference: `tools/smoke_test/scenarios/view.py` (how run_command /

  message_text / snapshot_svg are combined).



## Exclusive file list



**New**:



- `tools/smoke_test/scenarios/modules.py` (2 scenarios)

- `tools/smoke_test/smoke_baselines/integration_extension_roundtrip.json`

- `tools/smoke_test/smoke_baselines/integration_custom_theme_file.json`



**Modified (the only product-side change, 3 lines total)**:



- `tools/smoke_test/scenarios/__init__.py`: add

  `from tools.smoke_test.scenarios.modules import SCENARIOS as _MODULES`

  (import block inserted in alphabetical order) + append `*_MODULES` to the

  `SCENARIOS` list after `*_INTEGRATION`.



## Scenario 1: `integration_extension_roundtrip`



Covers the end-to-end chain: `load_startup_extensions` (loader.py) → `ExtensionAPI`

(extension_api.py rollback scope) → registry → `:command` / action dispatch →

`teardown_all`. This is the main smoke path for the collaboration of the newly split

modules in issue IKKS9X (the existing scenario group has no extension-loading scenario).



```python

async def _extension_roundtrip(tmp: Path) -> ScenarioResult:

    """A temp extension registers action+command, they dispatch, teardown runs."""

    ext = tmp / "ext_roundtrip.py"

    ext.write_text(

        "MARK = {'torn_down': False}\n"

        "def setup(api):\n"

        "    api.message('EXT-SETUP')\n"

        "    api.register_action('ext_rt_action',\n"

        "                        lambda: api.message('RT-ACTION-OK'))\n"

        "    def cmd(args):\n"

        "        api.message('RT-CMD-OK:' + args)\n"

        "    api.command('ext_rt_cmd')(cmd)\n"

        "def teardown(api):\n"

        "    MARK['torn_down'] = True\n",

        encoding="utf-8",

    )

    app = new_app(target=tmp / "a.txt")

    checks: list[Check] = []

    async with app.run_test(size=(100, 30)) as pilot:

        await pilot.pause()

        messages = load_startup_extensions(

            app.editor.extension_loader, app.editor.config,

            ext_files=[ext],

        )

        checks.append(Check("setup_message", True,

                            any("EXT-SETUP" in m for m in messages) or "EXT-SETUP" in message_text(app)))

        checks.append(Check("no_load_errors", True,

                            not any("error" in m.lower() for m in messages)))

        await run_command(pilot, "ext_rt_cmd with args")

        checks.append(Check("command_dispatched", True,

                            "RT-CMD-OK:with args" in message_text(app)))

        app.editor.execute_action("ext_rt_action")

        await pilot.pause()

        checks.append(Check("action_dispatched", True,

                            "RT-ACTION-OK" in message_text(app)))

        app.editor.extension_loader.teardown_all()

        await pilot.pause()

        rows = snapshot_svg(app, tmp)

    return ScenarioResult("integration_extension_roundtrip", checks, rows)

```



**Note for the executor**: the `teardown` MARK assertion spans in-process module state

(the loader loads that file via importlib) — re-importing the same module instance inside

the scenario is not easy; converge the assertion on `teardown_all()` raising no exception

+ `loader.loaded` recording `error is None`; MARK flip verification is already covered by

`tests/test_extensions.py::test_teardown_hook_is_captured_and_called` (existing) and is

not duplicated. If `EXT-SETUP` does not reach the message line (load_startup_extensions

only returns error messages), drop the messages branch of that check and assert only

`not any("extension ext_roundtrip:" in m for m in messages)` (no error means success).



## Scenario 2: `integration_custom_theme_file`



Covers the chain: `theme_files.load_theme_paths` (newly split) → `themes.register_theme`

→ `:theme <name>` command → `theme.active()`. The existing scenario group has no custom

theme file scenario.



```python

async def _custom_theme_file(tmp: Path) -> ScenarioResult:

    """A user theme file registers a theme that :theme can switch to."""

    template = Path(yate.__file__).parent / "resources/theme_examples/ayu_theme.example"

    body = template.read_text(encoding="utf-8").replace("ayu", "rt_custom")

    (tmp / "themes").mkdir()

    (tmp / "themes" / "rt_custom_theme.py").write_text(body, encoding="utf-8")

    app = new_app(target=tmp / "a.txt")

    checks: list[Check] = []

    async with app.run_test(size=(100, 30)) as pilot:

        await pilot.pause()

        load_theme_paths([tmp / "themes"], [])

        checks.append(Check("theme_registered", True, "rt_custom" in available()))

        await run_command(pilot, "theme rt_custom")

        checks.append(Check("switched", "rt_custom", theme.active().name))

        await run_command(pilot, "theme mocha")

        checks.append(Check("restored", "mocha", theme.active().name))

        rows = snapshot_svg(app, tmp)

    return ScenarioResult("integration_custom_theme_file", checks, rows)

```



**Note for the executor**:

1. Read the actual contents of `ayu_theme.example` first; if its internal registered name

   is not the literal `ayu` (e.g. mixed-case `Ayu`), base the replace target on the

   `Theme(name=...)` argument inside the template; if the template structure is not

   suitable for replace, instead append a line at the end of the file of the form

   `register_theme(Theme(**{**t.__dict__, "name": "rt_custom"}))`

   (`t` takes the already-registered object in the template or the closest match inside

   `THEMES`) — pick one of the two, and record it in the execution log once decided.

2. The second `errors` list argument of `load_theme_paths` should also be asserted empty

   inside the scenario (can be folded into the `theme_registered` check as a precondition).

3. Process-global `THEMES` pollution: the theme has been switched back to mocha by the end

   of the scenario; the `rt_custom` registration entry remains in-process — the smoke tool

   is a one-shot process (CLI run), which is acceptable; if `run_scenarios` runs multiple

   scenarios in the same process, the residual `rt_custom` does not affect other assertions

   (the name is unique). Note this in the docstring.



## Registry wiring (`__init__.py` change point)



`tools/smoke_test/scenarios/__init__.py`:



1. In the import block, insert alphabetically between `integration` and `multi_cursor`:

   `from tools.smoke_test.scenarios.modules import SCENARIOS as _MODULES`

2. In the `SCENARIOS` list, insert `*_MODULES,` after `*_INTEGRATION,`.



## Acceptance commands (run in order, all exit code 0)



```text

.venv\Scripts\python.exe -m pytest tests/test_smoke_harness.py -q

.venv\Scripts\python.exe -m pyright tools/smoke_test/scenarios/modules.py tools/smoke_test/scenarios/__init__.py

.venv\Scripts\python.exe -m tools.smoke_test run --scenario integration_extension_roundtrip --scenario integration_custom_theme_file --quiet --no-color

.venv\Scripts\python.exe -m tools.smoke_test snapshot --scenario integration_extension_roundtrip --scenario integration_custom_theme_file

.venv\Scripts\python.exe -m tools.smoke_test compare --quiet --no-color

```



Notes:

1. The first verifies that the existing registry guards (unique name / declared tag /

   coroutine / docstring / primary_tag) accept the new scenario;

2. `run` directly executes the two new scenarios (the scenario bodies are not executed in

   the full pytest run; they are executed by the smoke tool and the release gate — consistent

   with the current state of the repo, see the `test_smoke_harness.py` module docstring);

3. `snapshot` generates 2 baseline json files (committed together with the scenario);

4. `compare` verifies zero drift (guards against SVG extraction format regressions).



## Risks and rollback



- `ayu` template replace mismatch → settle on the alternative form in "Note for the

  executor 1"; rollback =

  `git checkout -- tools/smoke_test/scenarios/__init__.py` + delete

  `modules.py` and the 2 baseline json files.

- The scenario's message assertion depends on command-line feedback timing → use

  `_base.wait_until` polling instead of a direct assertion (precedent:

  `_font_command_stub` in view.py).

- Baselines are sensitive to the Textual 8.2.8 SVG format anchoring → `compare` is both

  acceptance and regression protection; when Textual is upgraded, re-shoot all baselines

  uniformly (existing mechanism, out of scope for this plan).

- Risk of naming conflict with existing scenarios: the `integration_` prefix is

  unoccupied in the existing baseline directory (verified against the smoke_baselines

  file list).



## Execution log



2026-10-12 wave-2 execution completed (executor: plan-executor subagent; re-verified by

the main agent).



- Actual artifacts: `scenarios/modules.py` (138 lines, 2 scenarios / 18 checks) +

  2 lines of wiring in `__init__.py` + 2 baselines

  (`integration_extension_roundtrip.json` 1248 B /

  `integration_custom_theme_file.json` 1027 B).

- Acceptance: `run` for the two new scenarios 18/18 checks (exit 0); full `compare`

  111/111 scenarios, 1341/1341 checks all MATCH (exit 0);

  `run --tag integration` 8/8 (exit 0); `test_smoke_harness.py`

  25 passed (registry guards checked automatically); `pyright` 2 files, 0 diagnostics.

  The main agent re-ran run/compare/harness with the same results.

- Deviations (all backed by measured evidence, see the execution report for details):

  1. The extension action callback signature carries `ctx` (`ActionRegistry.execute` in

     `registries.py` calls `action.func(ctx)`, and a zero-arg lambda is swallowed into an

     error by the guarded callback);

  2. `no_load_errors` narrowed to this extension's prefix (when the loader re-runs startup

     loading it re-reports historical errors from other user extensions loaded at app

     startup, making a full assertion environment-fragile); a new

     `loaded_record_clean` check implements "loader.loaded records error is None";

  3. The assumption in note 3 was disproved by measurement: the residual `rt_custom` caused

     the first full `compare` run to report `regress_theme_expansion: DRIFT` (that scenario

     enumerates `theme.available()` producing a check per name, and the modules group runs

     before the regression group);

     fix = `THEMES.pop` cleanup of `rt_custom-*` before the scenario returns (following the

     precedent in `test_theme_palettes.py:387`), after which drift is zero;

  4. Theme registered names settled as `rt_custom-dark/-mirage/-light` (full-word

     replacement of the template's `Theme(name=)` argument, with `_ayu`→`_rt_custom`

     renamed along with it);

  5. The template path uses `yate.paths.package_root()` (the repo-mandated single entry

     point for resource directories, as opposed to scattered `Path(yate.__file__)`

     computations).

- Baselines were snapshotted before the fixes for deviations 1/3, and the full compare

  MATCH after the fixes proves that the current code reproduces the baselines, so no

  re-shoot is needed.

- Commit: commit `0bc0434` (test(smoke): add extension and custom theme

  scenarios).
