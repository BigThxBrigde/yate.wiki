# lua-extensions-plan: Extend the system to support Lua scripts (issue IKKS1D)


Source: <https://gitee.com/jermaine/yate/issues/IKKS1D> (milestone: extension system enhancement).

Branch `feat/lua-extensions`, worktree `../yate-lua-extensions`.

**Approval record**: The user declared "unattended, bypass all questions" (2026-10-11); the closed-loop step 3 【Approval】 is released accordingly.


## I. Original requirements and mapping


1. Support lua as an extension script → `ExtensionLoader` loads `.lua` scripts

2. Recommend prioritizing lupa → the Python-Lua bridge uses lupa

3. Open the extensions API, generate a built-in lua API library file for users to import and call → `yate/extensions/_yate.lua`, imported via `require("yate")`

4. Write a simple lua extension script saved as `lua.example` with detailed comments → `yate/extensions/lua.example`


## II. Goals and non-goals


**Goals**


- G1 `ExtensionLoader` supports `.lua`: shares the discovery (directory scanning, sorting, `_` prefix skip,

  `disabled_extensions` exclusion, dedup, trust gate) and loading (A13 scope rollback, error summary, teardown) pipeline with `.py`.

- G2 lupa as the bridge: add optional extra `lua = ["lupa>=2.0"]` (also included in `dev`); when lupa is missing,

  loading `.lua` produces an actionable error message (`pip install yate[lua]`) without affecting `.py` extensions.

- G3 Built-in Lua API library `yate/extensions/_yate.lua`: exposed in dual form as `package.preload["yate"]` + global `yate` in each `.lua` extension's independent `LuaRuntime`

  (the `_` prefix ensures it is not auto-loaded).

- G4 `yate/extensions/lua.example`: a well-commented example (registering `:` commands, key bindings, buffer reading,

  `require("yate")` usage).

- G5 `--setup-defaults` installs `lua.example` (the user_setup template glob aligns with the `*.example` wording in its docstring).

- G6 Bilingual docs: `yate/docs/extensions.en.md` / `extensions.zh.md` add a Lua section;

  `yate/resources/manual.en.md` / `manual.zh.md` add a brief paragraph; `yate/extensions/__init__.py`

  docstring updated.

- G7 Tests: `tests/test_lua_extensions.py` covers loading / rollback / teardown / dedup / lupa-missing degradation.


**Non-goals**


- Do not change the existing semantics or API shape of any Python extension (bind_key only does a non-breaking signature relaxation, see §IV.3).

- Do not build a Lua REPL / debugger / syntax-highlight registration (tree-sitter-lua already provides `.lua` highlighting via the `ts` extra).

- Do not add dependencies other than lupa; do not change the CHANGELOG (handled via release-specific commits).

- Do not support new script suffixes beyond `.lua`.


## III. Key facts (investigation evidence)


- `yate/services/extensions.py` is currently **753 lines** (A11 threshold 800) → Lua logic must live in an independent module,

  otherwise the threshold will inevitably be exceeded (A11 hard rule).

- `ExtensionLoader.load_directory` only does `glob("*.py")`; `load_file` requires a `setup(api)`

  callable (`yate/services/extensions.py:568`, `:610-612`).

- A13 scope rollback is driven by the loader (`start_scope` / `rollback_scope` / `end_scope`),

  `api.register_command` / `register_action` / `bind_key` all auto-record undo thunks.

- `ExtensionAPI.bind_key`'s `keymap` / `description` / `category` are **keyword-only**

  (params after `*`, `extensions.py:434-442`) — Lua→Python cannot pass kwargs, so they must be relaxed to positional args

  (non-breaking: historically the 3rd+ argument could not be passed positionally, so no existing call would have its behavior changed).

  The other registrars (`register_command` / `register_action`) and service methods

  (`message` / `shell` / `open_path` / `save`) all take positional args, callable directly from Lua.

- The PyInstaller spec collects `yate/extensions` wholesale via `Tree` (`pack/_common.py:165-167`) →

  `_yate.lua` and `lua.example` are bundled automatically, no spec change needed.

- `yate/services/user_setup.py:104` only globs `*.py.example`, but its docstring (`:123`)

  says "every bundled ``*.example`` template" — implementation and doc wording disagree; this round aligns them.

- Dependency status: core deps are only textual + pyperclip; tree-sitter follows the optional `ts` extra precedent;

  lupa is not installed (neither the main repo nor the worktree venv), CPython 3.13 + Windows has an official wheel

  (lupa 2.x; install probe see step 0).

- Architecture red lines: `services/*` are L0 (do not import editor_view); do not add Protocol / TYPE_CHECKING;

  use absolute imports within the package; names of open APIs (`ExtensionAPI` and bridge public members) follow

  `python-coding-style.md` §1.2 (no underscore on public members).


## IV. Alternatives and rejection reasons


| # | Decision point | Chosen | Rejected and why |
|---|---|---|---|
| 1 | Where Lua code lives | New module `yate/services/lua_extensions.py`, depends only on lupa + paths; `ExtensionAPI` is passed in as a **concrete object** (does not import extensions.py, avoiding a cycle; extensions.py imports it one-way) | B: write everything into extensions.py → would exceed the 800-line threshold (A11); C: bidirectional top-level mutual imports → circular import |
| 2 | lupa dependency form | Optional extra `lua`; dev includes it too; when missing, `.lua` loading reports an actionable error | Hard dependency → adds a C extension to core install; violates the established `ts` extra precedent |
| 3 | Lua script shape | **Top-level chunk is setup** (Lua idiom): the chunk executes directly under scope protection, optional global `teardown(api)` captured on success | Forcing a `setup(api)` function → un-Lua-idiomatic, adds boilerplate |
| 4 | API library location | `yate/extensions/_yate.lua` (`_` prefix = not auto-loaded; spec Tree bundles it automatically) | B: `yate/resources/lua/` → detached from the extension-system concept and needs a new paths helper; C: top-level `yate.lua` with no prefix → would be mistaken for an extension by the `*.lua` scan |
| 5 | Lua argument-passing style | `bind_key` relaxes keyword-only → positional args; all other APIs take positional args and are directly callable; lupa kwargs mechanism is only a probe note, not a dependency | B: new `LuaApiFacade` thin delegation layer → nested delegation (explicitly rejected by user); C: fully rely on lupa `python.args`/kwargs mechanism → behavior varies across lupa versions, unstable |
| 6 | Discovery pipeline | `load_directory` merges glob `*.py` + `*.lua` then sorts uniformly; `load_file` dispatches by suffix to the Lua branch; `LoadedExtension` / dedup / teardown_all are reused | B: separate `LuaExtensionLoader` class → two loaded lists break dedup and teardown semantics |


## V. Step-by-step implementation plan


> Commit separately after each step per `git-commit-message.md` (commit discipline); execute within the worktree.


### Step 0: lupa probe (temporary script, delete after verification)


- **Input**: worktree venv (lupa installed)

- **Action**: write a temporary file outside `tools/probes/` (delete after verification) to verify:

  1. whether `import lupa` carries type information (can pyright strict reference `LuaRuntime` with zero diagnostics);

  2. Python object attribute access / method calls under `LuaRuntime(unpack_returned_tuples=True)`;

  3. Lua function calling back into Python (including arg passing) and the `LuaError` exception shape;

  4. LuaTable ↔ Python (`list(lua_table)` / iteration semantics);

  5. availability of lupa's `python.args` / kwargs mechanism (only record conclusions, no implementation dependency).

- **Output**: probe conclusions (whether pyright needs extra handling; recommended table-conversion style) backfilled into §VII of this plan.

- **Acceptance**: `.venv\Scripts\python.exe <probe>.py` exits 0, conclusions persisted.

- **Files changed**: none (temporary script not committed).


### Step 1: Dependency declaration


- **Input**: step 0 conclusions (lupa version lower bound).

- **Change**: `pyproject.toml` — add `[project.optional-dependencies] lua = ["lupa>=2.0"]`;

  add `"lupa>=2.0"` to the `dev` list (so the pyright / pytest sandbox is usable).

- **Output**: `pip install -e ".[dev,lua]"` succeeds.

- **Acceptance**: `.venv\Scripts\python.exe -c "import lupa; print(lupa.__version__)"`.

- **Commit**: `chore(deps): add optional lua extra with lupa`


### Step 2: Lua runtime module `yate/services/lua_extensions.py`


- **Input**: step 0 probe conclusions.

- **Change** (new file, expected <200 lines, observe all hard rules of python-coding-style):

  - Module-level lazy lupa import probe: `is_lua_available() -> bool` (`importlib.util.find_spec`

    checks existence; returns False on import failure, does not raise). lupa symbol retrieval goes through

    `importlib.import_module("lupa")` (landing of probe conclusion 1: **dynamic import naturally bypasses

    reportMissingTypeStubs**, paired with an explicit `Any` annotation at the boundary + `# noqa: Any - lupa

    ships no stubs` reason comment — same precedent as `pack/_common.py` — **zero pyright ignore

    across the whole file**). The module must not statically import lupa at top level — guaranteeing that an

    install without lupa still has zero overhead when doing `import yate.services.extensions`.

  - `create_runtime(api: object, library_source: str) -> LuaRuntime`: one `LuaRuntime` per extension

    (isolation between scripts), `unpack_returned_tuples=True`; sets the global `api`

    (concrete `ExtensionAPI` object, lupa-wrapped), compiles and executes the `_yate.lua` library source

    via Lua-native `assert(load(src, chunkname))`, and registers the returned module table as `package.preload["yate"]`

    and the global `yate` (probe conclusions 6/7).

  - `run_extension(runtime: LuaRuntime, source: str) -> Callable[[object], None] | None`:

    executes the user chunk (top-level is setup), extracts callable `teardown` from the chunk globals (None if absent).

    `LuaError` propagates upward directly (unified into record.error by extensions.py).

  - `lua_api_library_source() -> str`: reads `_yate.lua` via `yate.paths.bundled_extensions_dir()`

    (read once; failure raises RuntimeError, fail-fast in the style of `load_tcss`).

  - The meaning of `api: object`: this module does **not call** any of its methods (consumed on the Lua side),

    `object` is the precise expression of "opaque handoff", not an Any cover-up; explained in the file header comment.

- **Output**: an independently testable lupa bridge module.

- **Acceptance**: `python -m pyright yate/services/lua_extensions.py` with zero diagnostics.

- **Commit**: `feat(services): add lupa-backed lua runtime bridge`


### Step 3: Loading pipeline wiring `yate/services/extensions.py`


- **Input**: the step 2 module.

- **Change**:

  1. `load_directory`: `sorted([*directory.glob("*.py"), *directory.glob("*.lua")])`

     (uniform sort by path; `.py`/`.lua` interleaving order is deterministic); `_` prefix and exclude logic unchanged

     (`path.name.startswith("_")` works the same for both file types).

  2. `load_file`: after dedup check, dispatch by suffix — `.lua` goes to new private method `_load_lua(path)`;

     `.py` follows the original path unchanged.

  3. `_load_lua(path) -> LoadedExtension`: mirror the Python branch semantics —

     lupa missing → `record.error = "lua extensions require the lupa package; install with: pip install yate[lua]"`;

     success path: `start_scope()` → `create_runtime` + `run_extension` (chunk execution is setup,

     `rollback_scope()` on failure) → capture `teardown`; errors unified as

     `record.error = f"{type(exc).__name__}: {exc}"` + `log.exception`.

  4. `bind_key` signature relaxed: `def bind_key(self, key_spec, callback=None, keymap="vsc",

     description="extension binding", category="extension")` (remove `*`;

     docstring notes the positional-arg form for Lua FFI use; zero impact on Python callers).

  5. Module docstring adds a Lua extension section (including `require("yate")` guidance).

- **Output**: `.lua` extensions can be discovered, loaded, rolled back, and torn down.

- **Acceptance**: `python -m pyright yate/services/extensions.py` with zero diagnostics;

  existing `pytest tests/test_extensions.py -q` all green (semantics unchanged).

- **Commit**: `feat(extensions): discover and load .lua extension scripts`


### Step 4: Built-in Lua API library and example


- **Input**: step 2/3.

- **Change**:

  1. `yate/extensions/_yate.lua` (new file, Lua source, detailed comments):

     - read the global `api` (Python `ExtensionAPI`);

     - return (and have the loader assign as global) the module `yate`:

       `message` / `register_command(name, fn, desc?)` /

       `register_action(name, fn, desc?)` / `bind_key(spec, fn, keymap?)` /

       `shell(cmd)` / `open_path(p)` / `save()` / `buffer()` / `doc()` / `workspace()` /

       raw bridge passthrough `api` / `highlight` / `sprites` / `lsp` / `syntax`;

     - header comment explains: each script has an independent LuaRuntime, `require("yate")`,

       Python object 0-based indexing and other lupa semantic notes.

  2. `yate/extensions/lua.example` (new file, named per issue; header notes

     "copy as `<name>.lua` into the extensions directory to activate", with a fully commented example:

     `:lua-hello` command + `<alt-h>` binding (vsc+vim dual key map) + buffer line-count report +

     `require("yate")` usage demo).

  3. `yate/extensions/__init__.py` docstring: add `lua.example` and `_yate.lua` entries.

- **Output**: bundled Lua API library + a reference example.

- **Acceptance**: `.venv\Scripts\python.exe -c` smoke test: construct a minimal `ExtensionAPI` (same

  `tests/test_extensions.py::_extension_api` pattern) + load a temp copy of `lua.example` renamed

  `hello.lua` → registration succeeds, command callback is executable.

- **Commit**: `feat(extensions): ship lua api library and lua.example template`


### Step 5: `--setup-defaults` installs the Lua example


- **Input**: `yate/services/user_setup.py:92-106`.

- **Change**: in `_template_sources()`, the extension template glob changes from `*.py.example` to

  `*.example` (aligns with the existing wording in that function's docstring and the `setup_defaults` docstring,

  so `lua.example` gets installed too).

- **Output**: `--setup-defaults` places `lua.example` into `~/.yate/extensions/`.

- **Acceptance**: `pytest tests/test_user_setup.py -q` (if that file exists; follow the actual test file)

  + manual `--setup-defaults --base-dir <tmp>` smoke test confirming lua.example is in the list.

- **Commit**: `fix(user_setup): install all bundled *.example templates`


### Step 6: Tests `tests/test_lua_extensions.py`


- **Input**: step 1-5 outputs; the fixture pattern of `tests/test_extensions.py`

  (`_extension_api()` minimal-context construction, MagicMock session/keymaps, etc.).

- **Change** (new test file, test naming `test_<behavior>_<condition>_<expected>`):

  1. lupa present: load a valid `.lua` → command registered into `CommandRegistry` (use real

     `CommandRegistry`/`ActionRegistry` instead of MagicMock to assert the registration result),

     Lua callback invoked by Python (including `args` string argument), `api.message` receives Lua text.

  2. Top-level chunk throws (`error("boom")`) → `record.error` contains `LuaError`,

     scope rolled back (registered command is undone).

  3. `teardown` global → `teardown_all()` calls it.

  4. Same-path dedup (`load_file` twice → same record).

  5. `load_directory` mixed `.py`/`.lua` → all loaded; `_`-prefixed `.lua` skipped;

     `disabled_extensions` applies to `.lua` stem.

  6. lupa-missing degradation: monkeypatch `lua_extensions.is_lua_available` (or equivalent injection point)

     → `record.error` contains `pip install yate[lua]`, no exception propagates.

  7. `_yate.lua` and `lua.example` resource existence + library source can be compiled by `load`.

  8. `bind_key` positional-arg form regression (Python positional call equivalent after relaxation).

- **Output**: new tests all green; lupa-missing environment tests can be skipped (`pytest.importorskip` or

  equivalent guard, marking which group is the live-lua group).

- **Acceptance**: `python -m pytest tests/test_lua_extensions.py -q` all green.

- **Commit**: `test(extensions): cover lua extension loading`


### Step 7: Bilingual documentation


- **Input**: final API surface.

- **Change**:

  1. `yate/docs/extensions.en.md` / `extensions.zh.md`: add a "Lua extensions" /

     "Lua 扩展" section (bilingual sync is a hard constraint): loading pipeline, `require("yate")` API table,

     lupa semantic notes (0-based indexing, Python attribute access, independent runtime per script),

     `lua.example` install method, `yate[lua]` extra.

  2. `yate/resources/manual.en.md` / `manual.zh.md`: add a short Lua paragraph to the extensions section +

     a pointer to the extensions manual; mention lua.example in the `--setup-defaults` row (if that table row exists).

  3. `yaterc.example`: if `disabled_extensions` comment lists examples, add a lua hint (optional, minimal change).

- **Output**: bilingual manual covers Lua extensions.

- **Acceptance**: manual bilingual sync check; pure-doc step exempt from tests per misc-rules §III.

- **Commit**: `docs(extensions): document lua extension support (bilingual)`


### Step 8: Review and wrap-up (closed loop 5-7)


- Dispatch `code-review-expert`: pyright full-repo zero diagnostics / `pytest tests/ -q` all green /

  `tests/test_architecture.py` 28 cases / coverage `--cov-fail-under=75` /

  smoke test (reuse the temp smoke script from step 4).

- blocker/major → back to plan iteration; minor → register a todo.

- Main agent re-runs the full gate → backfill §VII of this plan (real results, probe conclusions, deviation log) →

  `docs(plan): backfill lua-extensions execution results`.


## VI. Risk list and rollback


| Risk | Impact | Mitigation | Rollback |
|---|---|---|---|
| lupa has no type info → pyright strict reports missing stub | Step 2 blocked | Probe first in step 0; if missing: wrap lupa types in a minimal wrapper function inside lua_extensions (import surface in one place), and if necessary apply a narrow ignore approved via review per §4.2 with a reason | independent commit revert |
| LuaTable ↔ Python container conversion semantic deviation (e.g. sprites palette) | Step 4 API library correctness | Probe first; the API library's first batch only exposes positional-arg-directly-callable surface; container conversion written as explicit Lua loops | library file is independent, easy to converge |
| lupa cp313 Windows wheel unavailable | Step 1 blocked | Install probe already launched; if unavailable → plan iteration (evaluate lupa version ceiling or source build, backfill plan) | — |
| `.lua` added to glob affects `--diag` / trust prompt text | User-visible behavior change | `.lua` and `.py` share directory and strategy; prompt text does not distinguish suffix; existing tests protect the `.py` path | single commit revert |
| bind_key relaxing keyword-only gets misused | Very low | Positional-arg semantics correspond 1:1 to the original kwargs, behavior equivalent; test 8 protects it | single commit revert |
| Lua extension performance (one LuaRuntime per script) | Startup latency | Only created when there are `.lua` extensions; small magnitude (single-digit user scripts) | — |


## VII. Execution record (backfilled at wrap-up)


### Step 0 probe conclusions (lupa 2.8 / Lua 5.5 / cp313 Windows wheel, measured 2026-10-11)


1. **lupa 2.8 has no `py.typed`, no `.pyi` stubs** → pyright strict reports missing-stubs / unknown

   diagnostics at import and use sites. Handling: lupa import and the type boundary are **confined to the

   `lua_extensions.py` single file**, boundary lines use a reason-commented narrow

   `# pyright: ignore[...]` (§4.2 extreme scenario: upstream does not publish stubs; repo already has the

   `pack/_common.py` precedent of `# noqa: Any - no type stubs` for PyInstaller),

   explicitly approved by the closed-loop 【Review】 step; other modules only see precise types like

   `Callable[[object], None] | None` and never touch lupa symbols.

2. The default runtime is **Lua 5.5** (not 5.4); `LuaRuntime(unpack_returned_tuples=True)` works normally.

3. Python objects from Lua: attribute read/write, method calls, list element mutation (`buf.lines[1] = ...`) all work;

   Lua→Python strings are `str`, Chinese/symbols lossless both ways.

4. **Python iteration of LuaTable yields keys** (`pairs` semantics, `list({10,20,30})` → `[1,2,3]`);

   container conversion must explicitly go through `.values()` / `.items()` (`dict(tbl.items())` works);

   nested tables `[list(row.values()) for row in tbl.values()]`.

5. `python.args` exists, **`python.kwargs` does not** (lupa 2.8) → kwargs from Lua infeasible,

   confirming choice 5: `bind_key` relaxed to positional args; all API library functions designed for positional passing.

6. `LuaRuntime.load()` method does not exist (removed in 2.8) → library source compiled via Lua-native

   `assert(load(src, chunkname))` then called (verified working), returns a `_LuaTable` module.

7. `package.preload["yate"]` + global `yate` dual exposure works; **per-LuaRuntime global isolation** confirmed.

8. chunk global `teardown` extracted as `_LuaFunction` (callable), Python-side parameterized call works normally.

9. `lupa.LuaError` importable and catchable at top level (`str(exc)` contains message + stack traceback,

   acceptable as the `record.error` summary).

10. Python function default args support Lua positional subset calls (`reg('n', fn)` → 3rd arg takes default).

11. cp313 Windows wheel installs smoothly (lupa 2.8), the "wheel unavailable" risk is cleared.


### Measured gate results (2026-10-11, worktree `D:\Programming\yate-lua-extensions` venv)


- `python -m pyright yate/ tests/ tools/` → `0 errors, 0 warnings, 0 informations`,

  exit code 0;

- `python -m pytest tests/ -q` → all green, exit code 0 (skips are all existing platform / optional-dependency markers);

- `python -m pytest tests/test_architecture.py -q` → **29 passed**, exit code 0

  (the rule doc's "28 passed" is a 2026-10-09 snapshot; this branch did not change

  `tests/test_architecture.py`, the 29th case comes from baseline evolution).


Each step's independent acceptance (pyright zero diagnostics for the corresponding file + corresponding test file all green) was passed before commit,

commit chain: `43c5578` → `7e19678` → `50244e1` → `929e743` → `8ebe7ee` →

`92dd3e1` → `ef38198` (docs) → `bd59115` (test guard alignment).


### Deviation log


1. **Runtime Lua 5.5 / lupa 2.8 semantics** (step 4 measured, implementation adjusted per measurement):

   - `package.preload` entry must be a **callable loader** (putting the module table directly makes require report "attempt to call a table value") → `create_runtime` registers the compiled

     library chunk itself as preload, then `require("yate")` once;

   - Lua 5.5 `require` returns two values (module + stop), via

     `unpack_returned_tuples=True` to Python is a tuple → truncate assignment with Lua parens

     `yate = (require("yate"))`;

   - stale `teardown` global on the same runtime leaks → `run_extension` sets `teardown = nil` before executing the chunk;

   - Lua length operator `#` does not support Python objects ("attempt to get length of a

     POBJECT value") → example and docs switch to `python.builtins.len(list)`.

   - Probe conclusion 1's old wording was `# pyright: ignore[...]`; the final task spec settled on

     `# noqa: Any - lupa ships no stubs` + importlib dynamic import

     (dynamic import naturally bypasses reportMissingTypeStubs, zero pyright ignore across the file),

     implementation follows the task spec.

2. **`tests/test_user_setup.py`** (unplanned in step 5, committed with `8ebe7ee`):

   `TEMPLATE_RELS` appends `"extensions/lua.example"` (the real-resource test

   `test_creates_layout_from_scratch_with_real_resources` would otherwise fail);

   `format_setup_report` activation hint adds "(or *.lua)".

3. **`tests/test_pack_spec.py`** (exposed by the full gate in step 8, unplanned, `bd59115`):

   - `_yate_sources()` originally collected via `*.example` glob and Python `ast.parse`, its premise

     "all `.example` templates are Python sources" is broken by `lua.example` (SyntaxError)

     → collection changed to a Python-semantic whitelist (`*.py.example` + `yaterc.example` +

     `theme_examples/*.example`), docstring explains `lua.example` is a Lua chunk,

     never Python-compiled/executed, Python import scan does not apply;

   - `_REVIEWED_DYNAMIC_IMPORTS` registers

     `services/lua_extensions.py:importlib.import_module('lupa')` (the guard's

     proper review flow; reason: lupa-less install has zero import overhead + pyright zero-stub dependency).

4. **Minimal documentation consistency fix** (step 7, `ef38198`, beyond the literal plan list):

   manual.en/zh's `--ext` / `--ext-dir` CLI table rows and 10.4 example comments originally said

   Python-only / `*.py`, inconsistent with the loader's actual behavior (single file and directory both accept `.lua`),

   changed in sync to `*.py`/`*.lua`, avoiding self-contradiction in docs.


### Review and iteration (closed loop steps 5-6, 2026-10-11)


- code-review-expert review (range `135747a..bd59115` + uncommitted backfill): **1 blocker +

  2 minor + 2 nit**; all five gates measured passing (pyright 0 diagnostics / pytest all green /

  coverage 91.58% ≥ 75 / targeted 85 passed / smoke test).

- **blocker F1** (fixed in `090eaea`): `_yate.lua`'s `bind_key` wrapper forwarded a missing keymap as Lua `nil` → Python `None` verbatim, `keymaps.get(None)` silently bound nothing (same class as S34). Fixed to `keymap or "vsc"` + regression test

  `test_lua_bind_key_two_args_defaults_to_vsc`; `register_command` /

  `register_action` are empirically safe because the Python side has `description or ...` fallback.

- **minor**: test_pack_spec whitelist adds completeness assertion (`b0f4791`, new `.example` template

  fails if not in scan); `LoadedExtension` docstring net-zero line adds `.lua` shape

  (`85cb918`, extensions.py finally **798 lines** < 800).

- **nit registered (unchanged)**: two defensive error paths in lua_extensions.py are uncovered

  (coverage 91%: `find_spec` exception branch / `_yate.lua` unreadable fail-fast branch);

  extensions.py is only 2 lines from the A11 threshold, a low-cost split is advisable before the next feature change

  (e.g. move `load_startup_extensions` into a sibling module).

- **Re-test (run by main agent, 2026-10-11)**: pyright `0 errors, 0 warnings,

  0 informations` (exit code 0); `pytest tests/ -q` all green (exit code 0);

  `pytest tests/test_architecture.py -q` all green (29 cases). After review iteration

  no blocker / major, meeting the wrap-up standard.


---


## X. 2026-10-11 additional round: Lua comment Anglicization + review fixes (issue follow-up, user instruction)


**Task**: ① Anglicize the comments and example text in `_yate.lua` / `lua.example`; ② add a rule

"code comments and in-code annotation docs must be in English" (misc-rules.md §IV); ③ have code-review-expert

review structure / potential bugs / documentation completeness.


**Commits**: `eeb6134` docs(rules) → `3966fed` docs(extensions) translation →

fix commits for this round (see below).


**Review conclusions (first round)**: 0 blocker / 2 major / 1 minor, gates all green.


- **major-1**: lua.example's claim "any error will not crash the editor" only holds during load —

  runtime command/key/action callback exceptions are dispatched bare via `editor.py:891` / `commandline.py:369` /

  `keymaps/base.py:316`, and LuaError piercing through Textual would crash the whole app.

  **Fix** (take option a from review, confined to the ExtensionAPI registration surface rather than changing the dispatch layer):

  `extension_api.py` adds `_guarded_callback(what, func)`, the four registration points

  (`register_action` / `command` decorator / `register_command` / `bind_key`)

  uniformly wrapped — runtime exceptions follow the loader's format `extension <what>: <Exc>: <msg>`

  to the message bar and `log.exception` keeps the full stack; built-in commands don't go through ExtensionAPI, zero impact.

  Add 3 guard tests (one each for action / command / binding).

- **major-2**: `buf.lines[0] or ""` empty-value guard is ineffective — lupa 2.8 measured that an empty Python

  list index throws `IndexError` rather than returning nil. **Fix**: example adds `if total > 0 then`

  guard and writes this semantics into the comment.

- **minor**: `extension_api.py` bind_key docstring says the Lua library calls with five args, actually

  `_yate.lua` uses three — changed to `bind_key(spec, fn, keymap)`.

- **Docs sync**: `extensions.en.md` / `extensions.zh.md` error-contract section adds one line on the runtime

  callback guard (bilingual mirror); `_yate.lua` header note adds the same statement.


**Re-test (run by main agent, 2026-10-11)**: pyright `0 errors` (exit code 0);

`pytest tests -q` all green **2129 passed, 9 skipped** (exit code 0);

coverage **91.59%** ≥ 75 (exit code 0).


**Leftover register**: nothing left beyond the review minor; the `ref/extensions-split` round already digested early

the "extensions.py near threshold" nit (see extensions-split-plan.md).


**Re-review (code-review-expert, same day)**: PASS (0 blocker / 0 major / 0 minor) —

major-1/2 and minor all confirmed resolved, no new issues; re-test gates all green (coverage 91.62%).

This round adds 4 commits: `eeb6134` / `3966fed` / `9c10332` / `43d8b15`, not pushed.
