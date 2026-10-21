# lua-extensions-plan: Extension system supports Lua scripting (issue IKKS1D)

Source: <https://gitee.com/jermaine/yate/issues/IKKS1D> (milestone: extension system enhancement).

Branch `feat/lua-extensions`, worktree `../yate-lua-extensions`.

**Approval record**: The user declared "unattended, bypass all questions" (2026-10-11); closed-loop step 3 [Approval] was released accordingly.

## I. Original requirements and mapping

1. Support lua as extension script → `ExtensionLoader` loads `.lua` scripts

2. Recommend prioritizing lupa → Python-Lua bridge uses lupa

3. Open extensions api, generate a built-in lua api library file for users to import and call → `yate/extensions/_yate.lua`, imported via `require("yate")`

4. Write a simple lua extension script saved as `lua.example` with detailed comments → `yate/extensions/lua.example`

## II. Goals and non-goals

**Goals**

- G1 `ExtensionLoader` supports `.lua`: shares discovery (directory scanning, sorting, `_` prefix skip, `disabled_extensions` exclusion, dedup, trust gate) and loading (A13 scope rollback, error summary, teardown) pipeline with `.py`.

- G2 lupa as bridge: new optional extra `lua = ["lupa>=2.0"]` (also included in `dev`); when lupa is missing, loading `.lua` produces an actionable error message (`pip install yate[lua]`), without affecting `.py` extensions.

- G3 built-in Lua API library `yate/extensions/_yate.lua`: exposed as both `package.preload["yate"]` and global `yate` in the independent `LuaRuntime` of each `.lua` extension (`_` prefix ensures it is not auto-loaded).

- G4 `yate/extensions/lua.example`: a well-commented example (register `:` commands, key bindings, buffer reading, `require("yate")` usage).

- G5 `--setup-defaults` installs `lua.example` (user_setup template glob aligned with the `*.example` scope in its docstring).

- G6 bilingual documentation: new Lua section in `yate/docs/extensions.en.md` / `extensions.zh.md`; brief paragraph in `yate/resources/manual.en.md` / `manual.zh.md`; update docstring in `yate/extensions/__init__.py`.

- G7 tests: `tests/test_lua_extensions.py` covers loading/rollback/teardown/dedup/missing-lupa degradation.

**Non-goals**

- Do not change the existing semantics and API shape of any Python extension (bind_key only relaxes the signature non-destructively, see §IV.3).

- Do not implement Lua REPL / debugger / syntax highlighting registration (tree-sitter-lua already provides `.lua` highlighting via the `ts` extra).

- Do not add dependencies beyond lupa; do not change CHANGELOG (handled by release-specific commits).

- Do not support new script suffixes beyond `.lua`.

## III. Key facts (investigation evidence)

- `yate/services/extensions.py` is currently **753 lines** (A11 threshold 800) → Lua logic must be a separate module, otherwise it will exceed the threshold (hard A11 rule).

- `ExtensionLoader.load_directory` only `glob("*.py")`; `load_file` requires a `setup(api)` callable (`yate/services/extensions.py:568`, `:610-612`).

- A13 scope rollback is driven by the loader (`start_scope` / `rollback_scope` / `end_scope`); `api.register_command` / `register_action` / `bind_key` all automatically record undo thunks.

- `ExtensionAPI.bind_key`'s `keymap` / `description` / `category` are **keyword-only** (`*` after params, `extensions.py:434-442`) — Lua→Python cannot pass kwargs, needs to be relaxed to positional arguments (non-breaking: historically the 3rd+ params could not be passed positionally, no existing calls would have their behavior changed).

  The other registrars (`register_command` / `register_action`) and service methods (`message` / `shell` / `open_path` / `save`) are all positional args, callable directly from Lua.

- PyInstaller spec collects `yate/extensions` wholesale via `Tree` (`pack/_common.py:165-167`) → `_yate.lua` and `lua.example` are automatically bundled, no spec changes needed.

- `yate/services/user_setup.py:104` only globs `*.py.example`, but its docstring (`:123`) says "every bundled ``*.example`` template" — implementation and documentation scope are inconsistent, aligned in this pass.

- Dependency status: core deps are only textual + pyperclip; tree-sitter follows the precedent of the optional `ts` extra; lupa is not installed (neither main repo nor worktree venv), CPython 3.13 + Windows has official wheel (lupa 2.x, install probe see step 0).

- Architecture red lines: `services/*` is L0 (does not import editor_view); no new Protocol / TYPE_CHECKING; absolute imports within package; open API (`ExtensionAPI` and bridge public members) naming per `python-coding-style.md` §1.2 (public members no underscore).

## IV. Alternatives and rejection rationale

| # | Decision point | Selected | Rejected and rationale |
|---|---|---|---|
| 1 | Lua code location | New module `yate/services/lua_extensions.py`, only depends on lupa + paths; `ExtensionAPI` passed as a **concrete object** (does not import extensions.py, avoids cycle; extensions.py imports it one-way) | B: write everything in extensions.py → will exceed 800-line threshold (A11); C: bidirectional top-level cross-import → circular import |
| 2 | lupa dependency form | Optional extra `lua`; dev includes it too; when missing, loading `.lua` reports actionable error | Hard dependency → core install gains a C extension; violates the `ts` extra precedent |
| 3 | Lua script form | **Top-level chunk is setup** (Lua idiom): chunk executes directly under scope protection, optional global `teardown(api)` captured on success | Forcing `setup(api)` function → against Lua habits, adds boilerplate |
| 4 | API library location | `yate/extensions/_yate.lua` (`_` prefix = not auto-loaded; spec Tree bundles automatically) | B: `yate/resources/lua/` → disconnected from extension system concept and needs new paths helper; C: top-level `yate.lua` no prefix → would be misloaded as extension by `*.lua` scan |
| 5 | Lua parameter passing | `bind_key` relaxes keyword-only → positional args; all other APIs are positional and directly callable; lupa kwargs mechanism only noted as probe, not a dependency | B: new `LuaApiFacade` thin delegate layer → nested delegation (user explicitly rejected); C: fully rely on lupa `python.args`/kwargs mechanism → behavior varies with lupa version, unstable |
| 6 | Discovery pipeline | `load_directory` merges glob `*.py` + `*.lua` then sorts uniformly; `load_file` dispatches to Lua branch by suffix; `LoadedExtension` / dedup / teardown_all reused | B: separate `LuaExtensionLoader` class → dual loaded lists break dedup and teardown semantics |

## V. Step-by-step implementation plan

> Commit separately after each step per `git-commit-message.md` (commit discipline); execute within worktree.

### Step 0: lupa probe (temporary script, delete after verification)

- **Input**: worktree venv (lupa installed)

- **Action**: write a temporary file outside `tools/probes/` (delete after verification) to verify:

  1. whether `import lupa` carries type info (can pyright strict reference `LuaRuntime` with zero diagnostics);

  2. Python object attribute access / method calls under `LuaRuntime(unpack_returned_tuples=True)`;

  3. Lua function callbacks to Python (including parameter passing) and `LuaError` exception shape;

  4. LuaTable ↔ Python (`list(lua_table)` / iteration semantics);

  5. availability of lupa `python.args` / kwargs mechanism (only record conclusions, not as implementation dependency).

- **Output**: probe conclusions (whether pyright needs extra handling; recommended table conversion style) backfilled into §VII of this plan.

- **Acceptance**: `.venv\Scripts\python.exe <probe>.py` exits 0, conclusions persisted.

- **Changed files**: none (temporary script not committed).

### Step 1: Dependency declaration

- **Input**: step 0 conclusions (lupa version lower bound).

- **Changes**: `pyproject.toml` — add `[project.optional-dependencies] lua = ["lupa>=2.0"]`; add `"lupa>=2.0"` to `dev` list (ensure pyright / pytest sandbox usable).

- **Output**: `pip install -e ".[dev,lua]"` succeeds.

- **Acceptance**: `.venv\Scripts\python.exe -c "import lupa; print(lupa.__version__)"`.

- **Commit**: `chore(deps): add optional lua extra with lupa`

### Step 2: Lua runtime module `yate/services/lua_extensions.py`

- **Input**: step 0 probe conclusions.

- **Changes** (new file, expected <200 lines, obey all hard rules of python-coding-style):

  - Module-level lazy lupa import probe: `is_lua_available() -> bool` (`importlib.util.find_spec` judges existence; import failure returns False, does not raise). lupa symbol retrieval uses `importlib.import_module("lupa")` (landing of probe conclusion 1: **dynamic import naturally bypasses reportMissingTypeStubs**, combined with explicit `Any` annotation at boundary + `# noqa: Any - lupa ships no stubs` reason comment — same precedent as `pack/_common.py` — **zero pyright ignore for entire file**). Module top-level does not statically import lupa — ensures an installation without lupa still has zero overhead on `import yate.services.extensions`.

  - `create_runtime(api: object, library_source: str) -> LuaRuntime`: one `LuaRuntime` per extension (isolation between scripts), `unpack_returned_tuples=True`; set global `api` (concrete `ExtensionAPI` object, lupa-wrapped), compile and execute the `_yate.lua` library source via Lua-native `assert(load(src, chunkname))`, register the returned module table as `package.preload["yate"]` and global `yate` (probe conclusions 6/7).

  - `run_extension(runtime: LuaRuntime, source: str) -> Callable[[object], None] | None`: execute user chunk (top-level is setup), extract callable `teardown` from chunk globals (None if absent). `LuaError` propagates directly (uniformly recorded into record.error by extensions.py).

  - `lua_api_library_source() -> str`: read `_yate.lua` via `yate.paths.bundled_extensions_dir()` (read once; read failure raises RuntimeError, fail-fast same style as `load_tcss`).

  - Parameter `api: object` semantics: this module **does not call** any of its methods (consumed on Lua side), `object` is the precise expression of "opaque handoff", not Any masking; explain in file header comment.

- **Output**: independently testable lupa bridge module.

- **Acceptance**: `python -m pyright yate/services/lua_extensions.py` zero diagnostics.

- **Commit**: `feat(services): add lupa-backed lua runtime bridge`

### Step 3: Loading pipeline wiring `yate/services/extensions.py`

- **Input**: step 2 module.

- **Changes**:

  1. `load_directory`: `sorted([*directory.glob("*.py"), *directory.glob("*.lua")])` (uniform sort by path, `.py`/`.lua` interleaved order determined); `_` prefix and exclude logic unchanged (`path.name.startswith("_")` works for both file types).

  2. `load_file`: after dedup check, dispatch by suffix — `.lua` goes to new private method `_load_lua(path)`; `.py` goes unchanged to original path.

  3. `_load_lua(path) -> LoadedExtension`: mirror Python branch semantics —

     lupa missing → `record.error = "lua extensions require the lupa package; install with: pip install yate[lua]"`;

     success path: `start_scope()` → `create_runtime` + `run_extension` (chunk execution is setup, `rollback_scope()` on failure) → capture `teardown`; errors uniformly `record.error = f"{type(exc).__name__}: {exc}"` + `log.exception`.

  4. `bind_key` signature relaxed: `def bind_key(self, key_spec, callback=None, keymap="vsc", description="extension binding", category="extension")` (remove `*`; docstring notes positional passing form for Lua FFI use; zero impact on Python callers).

  5. Module docstring adds a Lua extension section (including `require("yate")` guidance).

- **Output**: `.lua` extensions can be discovered, loaded, rolled back, teardown.

- **Acceptance**: `python -m pyright yate/services/extensions.py` zero diagnostics; existing `pytest tests/test_extensions.py -q` all green (semantics unchanged).

- **Commit**: `feat(extensions): discover and load .lua extension scripts`

### Step 4: Built-in Lua API library and example

- **Input**: step 2/3.

- **Changes**:

  1. `yate/extensions/_yate.lua` (new file, Lua source, detailed comments):

     - read global `api` (Python `ExtensionAPI`);

     - return (and assigned to global by loader) module `yate`:

       `message` / `register_command(name, fn, desc?)` / `register_action(name, fn, desc?)` / `bind_key(spec, fn, keymap?)` / `shell(cmd)` / `open_path(p)` / `save()` / `buffer()` / `doc()` / `workspace()` / raw bridge passthrough `api` / `highlight` / `sprites` / `lsp` / `syntax`;

     - header comment notes: independent LuaRuntime per script, `require("yate")`, Python object 0-based indexing and other lupa semantics points.

  2. `yate/extensions/lua.example` (new file, named per issue; header notes "copy as `<name>.lua` into extension directory to activate", with fully-commented example: `:lua-hello` command + `<alt-h>` binding (vsc+vim dual keymap) + buffer line count report + `require("yate")` usage demo).

  3. `yate/extensions/__init__.py` docstring: add `lua.example` and `_yate.lua` entries.

- **Output**: bundled Lua API library + referenceable example.

- **Acceptance**: `.venv\Scripts\python.exe -c` smoke: construct minimal `ExtensionAPI` (same as `tests/test_extensions.py::_extension_api` pattern) + load a temp copy of `lua.example` renamed `hello.lua` → registration succeeds, command callback executable.

- **Commit**: `feat(extensions): ship lua api library and lua.example template`

### Step 5: `--setup-defaults` installs Lua example

- **Input**: `yate/services/user_setup.py:92-106`.

- **Changes**: in `_template_sources()`, extension template glob changed from `*.py.example` to `*.example` (aligns with the existing scope of that function's docstring and `setup_defaults` docstring, `lua.example` gets installed accordingly).

- **Output**: `--setup-defaults` puts `lua.example` into `~/.yate/extensions/`.

- **Acceptance**: `pytest tests/test_user_setup.py -q` (if that file exists; follow actual test file) — manual `--setup-defaults --base-dir <tmp>` smoke confirms lua.example is in the list.

- **Commit**: `fix(user_setup): install all bundled *.example templates`

### Step 6: Tests `tests/test_lua_extensions.py`

- **Input**: step 1-5 outputs; fixture pattern of `tests/test_extensions.py` (`_extension_api()` minimal context construction, MagicMock session/keymaps, etc.).

- **Changes** (new test file, test naming `test_<behavior>_<condition>_<expected>`):

  1. lupa present: load valid `.lua` → command registered into `CommandRegistry` (use real `CommandRegistry`/`ActionRegistry` instead of MagicMock to assert registration result), Lua callback called by Python (including `args` string param), `api.message` receives Lua text.

  2. top-level chunk throws (`error("boom")`) → `record.error` contains `LuaError`, scope rolled back (registered command revoked).

  3. `teardown` global → `teardown_all()` calls it.

  4. same path dedup (`load_file` twice → same record).

  5. `load_directory` mixes `.py`/`.lua` → all loaded; `_` prefix `.lua` skipped; `disabled_extensions` applies to `.lua` stem.

  6. lupa missing degradation: monkeypatch `lua_extensions.is_lua_available` (or equivalent injection point) → `record.error` contains `pip install yate[lua]`, no exception raised.

  7. `_yate.lua` and `lua.example` resource existence + library source can be compiled by `load`.

  8. `bind_key` positional passing form regression (Python positional call equivalent after relaxation).

- **Output**: new tests all green; tests in lupa-missing env can be skipped (`pytest.importorskip` or equivalent guard, mark which group is live-lua).

- **Acceptance**: `python -m pytest tests/test_lua_extensions.py -q` all green.

- **Commit**: `test(extensions): cover lua extension loading`

### Step 7: Bilingual documentation

- **Input**: final API surface.

- **Changes**:

  1. `yate/docs/extensions.en.md` / `extensions.zh.md`: add "Lua extensions" / "Lua 扩展" section (bilingual sync is hard constraint): loading pipeline, `require("yate")` API table, lupa semantics notes (0-based indexing, Python attribute access, independent runtime per script), `lua.example` install method, `yate[lua]` extra.

  2. `yate/resources/manual.en.md` / `manual.zh.md`: extension section adds Lua brief paragraph + pointer to extensions manual; `--setup-defaults` line mentions lua.example (if that table row exists).

  3. `yaterc.example`: if `disabled_extensions` comment lists examples, add lua hint (optional, minimal change).

- **Output**: bilingual manual covers Lua extensions.

- **Acceptance**: manual bilingual sync check; pure doc step exempt from tests per misc-rules §III.

- **Commit**: `docs(extensions): document lua extension support (bilingual)`

### Step 8: Review and wrap-up (closed-loop 5-7)

- Dispatch `code-review-expert`: pyright whole-repo zero diagnostics / `pytest tests/ -q` all green / `tests/test_architecture.py` 28 cases / coverage `--cov-fail-under=75` / smoke (reuse step 4 temp smoke script).

- blocker/major → back to plan iteration; minor → register todo.

- Main agent reruns full gate → backfill §VII of this plan (real results, probe conclusions, deviation records) → `docs(plan): backfill lua-extensions execution results`.

## VI. Risk list and rollback

| Risk | Impact | Mitigation | Rollback |
|---|---|---|---|
| lupa no type info → pyright strict reports missing stub | Step 2 blocked | Probe first in step 0; if missing: wrap lupa types in minimal wrapper function inside lua_extensions (import surface only in one place), if necessary apply narrow ignore per §4.2 extreme-scenario review-approved with rationale | independent commit revert |
| LuaTable ↔ Python container conversion semantics deviation (e.g. sprites palette) | Step 4 API library correctness | Probe first; API library first batch only exposes positional-arg directly-callable surface, container conversion written as explicit Lua loops | library file independent, easy to converge |
| lupa cp313 Windows wheel unavailable | Step 1 blocked | Install probe already launched; if unavailable → plan iteration (evaluate lupa version upper bound or source build, backfill plan) | — |
| `.lua` joining glob affects `--diag` / trust prompt text | User-visible behavior change | `.lua` and `.py` same directory same strategy, prompt text not suffix-differentiated; existing tests protect `.py` path | single commit revert |
| bind_key relaxing keyword-only misused | Very low | positional arg semantics correspond one-to-one with original kwargs, behavior equivalent; test 8 protects | single commit revert |
| Lua extension performance (one LuaRuntime per script) | Startup latency | Only created when `.lua` extensions exist; small magnitude (single-digit user scripts) | — |

## VII. Execution records (wrap-up backfill)

### Step 0 probe conclusions (lupa 2.8 / Lua 5.5 / cp313 Windows wheel, measured 2026-10-11)

1. **lupa 2.8 has no `py.typed`, no `.pyi` stubs** → pyright strict reports missing-stubs / unknown diagnostics at import and use sites. Handling: lupa import and type boundary **confined to the single file `lua_extensions.py`**, boundary lines use narrow `# pyright: ignore[...]` with rationale comment (§4.2 extreme scenario: upstream doesn't publish stubs; repo already has `pack/_common.py` precedent `# noqa: Any - no type stubs` for PyInstaller), explicitly approved by the closed-loop [Review] step; other modules only see precise types like `Callable[[object], None] | None`, never touch lupa symbols.

2. Default runtime is **Lua 5.5** (not 5.4); `LuaRuntime(unpack_returned_tuples=True)` works normally.

3. Python objects from Lua: attribute read/write, method calls, list element mutation (`buf.lines[1] = ...`) all work; Lua→Python strings are `str`, Chinese/symbols lossless both ways.

4. **LuaTable Python iteration yields keys** (`pairs` semantics, `list({10,20,30})` → `[1,2,3]`); container conversion must explicitly go through `.values()` / `.items()` (`dict(tbl.items())` usable); nested tables `[list(row.values()) for row in tbl.values()]`.

5. `python.args` exists, **`python.kwargs` does not exist** (lupa 2.8) → kwargs from Lua infeasible, confirms choice 5: `bind_key` relaxed to positional args; API library all functions designed for positional passing.

6. `LuaRuntime.load()` method does not exist (removed in 2.8) → library source compiled via Lua-native `assert(load(src, chunkname))` then call (verified usable), returns `_LuaTable` module.

7. `package.preload["yate"]` + global `yate` dual exposure works; **per-LuaRuntime global isolation** confirmed.

8. chunk global `teardown` extracted as `_LuaFunction` (callable), Python-side parameterized call works normally.

9. `lupa.LuaError` importable at top level, catchable (`str(exc)` contains message + stack traceback, acceptable as `record.error` summary).

10. Python function default params support Lua positional subset call (`reg('n', fn)` → 3rd param takes default).

11. cp313 Windows wheel installs smoothly (lupa 2.8), risk table "wheel unavailable" lifted.

### Measured gate results (2026-10-11, worktree `D:\Programming\yate-lua-extensions` venv)

- `python -m pyright yate/ tests/ tools/` → `0 errors, 0 warnings, 0 informations`, exit 0;

- `python -m pytest tests/ -q` → all green, exit 0 (skips are all existing platform/optional-dependency markers);

- `python -m pytest tests/test_architecture.py -q` → **29 passed**, exit 0 (rule doc "28 passed" is 2026-10-09 snapshot; this branch did not change `tests/test_architecture.py`, the 29th case comes from baseline evolution).

Each step's independent acceptance (zero diagnostics for corresponding pyright file + all green for corresponding test file) passed before commit. Commit chain: `43c5578` → `7e19678` → `50244e1` → `929e743` → `8ebe7ee` → `92dd3e1` → `ef38198` (docs) → `bd59115` (test guard alignment).

### Deviation records

1. **Runtime Lua 5.5 / lupa 2.8 semantics** (step 4 measured, implementation adjusted per measurement):

   - `package.preload` entry must be a **callable loader** (directly placing module table, require reports "attempt to call a table value") → `create_runtime` registers the compiled library chunk itself as preload, then `require("yate")` once more;

   - Lua 5.5 `require` returns two values (module + stop), via `unpack_returned_tuples=True` to Python is a tuple → truncate-assign in Lua with parentheses `yate = (require("yate"))`;

   - stale `teardown` global on same runtime leaks → `run_extension` sets `teardown = nil` before executing chunk;

   - Lua length operator `#` doesn't support Python objects ("attempt to get length of a POBJECT value") → example and docs switch to `python.builtins.len(list)`.

   - Probe conclusion 1 old wording was `# pyright: ignore[...]`; task book finalized as `# noqa: Any - lupa ships no stubs` + importlib dynamic import (dynamic import naturally bypasses reportMissingTypeStubs, zero pyright ignore for whole file), implementation follows the task book.

2. **`tests/test_user_setup.py`** (step 5 unplanned, committed with `8ebe7ee`): `TEMPLATE_RELS` appends `"extensions/lua.example"` (real-resource test `test_creates_layout_from_scratch_with_real_resources` otherwise fails); `format_setup_report` activation hint adds "(or *.lua)".

3. **`tests/test_pack_spec.py`** (step 8 full gate exposed, unplanned, `bd59115`):

   - `_yate_sources()` originally glob-collected `*.example` and Python `ast.parse`, its premise "all `.example` templates are Python source" broken by `lua.example` (SyntaxError) → collection changed to Python-semantics whitelist (`*.py.example` + `yaterc.example` + `theme_examples/*.example`), docstring notes `lua.example` is a Lua chunk, never Python-compiled/executed, Python import scan doesn't apply;

   - `_REVIEWED_DYNAMIC_IMPORTS` registers `services/lua_extensions.py:importlib.import_module('lupa')` (that guard's proper review process; rationale: lupa-less install has zero import overhead + pyright zero stub dependency).

4. **Minimal documentation consistency fix** (step 7, `ef38198`, beyond literal plan list): manual.en/zh `--ext` / `--ext-dir` command-line table rows and 10.4 example comments originally wrote Python-only / `*.py`, inconsistent with loader's actual behavior (both single file and directory accept `.lua`), synchronized to `*.py`/`*.lua` to avoid self-contradiction in docs.

### Review and iteration (closed-loop step 5-6, 2026-10-11)

- code-review-expert review (scope `135747a..bd59115` + uncommitted backfill): **1 blocker + 2 minor + 2 nit**; all five gate measurements passed (pyright 0 diagnostics / pytest all green / coverage 91.58% ≥ 75 / targeted 85 passed / smoke).

- **blocker F1** (`090eaea` fix): `_yate.lua`'s `bind_key` wrapper forwarded default keymap as Lua `nil` → Python `None` as-is, `keymaps.get(None)` silently doesn't bind (same as S34). Fixed to `keymap or "vsc"` + regression case `test_lua_bind_key_two_args_defaults_to_vsc`; `register_command` / `register_action` empirically safe because Python-side `description or ...` fallback.

- **minor**: test_pack_spec whitelist adds completeness assertion (`b0f4791`, new `.example` template not in scan fails); `LoadedExtension` docstring net-zero line adds `.lua` form (`85cb918`, extensions.py final **798 lines** < 800).

- **nit registered (unchanged)**: lua_extensions.py two defensive error paths uncovered (coverage 91%: `find_spec` exception branch / `_yate.lua` unreadable fail-fast branch); extensions.py only 2 lines of margin from A11 threshold, should do low-cost split before next feature change (e.g. move `load_startup_extensions` to sibling module).

- **Retest (main agent personally ran, 2026-10-11)**: pyright `0 errors, 0 warnings, 0 informations` (exit 0); `pytest tests/ -q` all green (exit 0); `pytest tests/test_architecture.py -q` all green (29 cases). After review iteration no blocker / major, meets wrap-up standard.

---

## X. 2026-10-11 additional round: Lua comment anglicization + review fixes (issue follow-up, user instruction)

**Task**: ① anglicize comments and example text in `_yate.lua` / `lua.example`; ② add rule "code comments and in-code annotation docs must be in English" (misc-rules.md §IV); ③ code-review-expert reviews structure / potential bugs / doc completeness.

**Commits**: `eeb6134` docs(rules) → `3966fed` docs(extensions) translation → this round's fix commits (see below).

**Review conclusion (first round)**: 0 blocker / 2 major / 1 minor, all gates green.

- **major-1**: lua.example's claim "any error won't crash the editor" only holds during loading — runtime command/key/action callback exceptions are dispatched bare via `editor.py:891` / `commandline.py:369` / `keymaps/base.py:316`, LuaError straight through Textual would crash the whole app. **Fix** (takes review's option a, confined to ExtensionAPI registration surface rather than changing dispatch layer): `extension_api.py` adds `_guarded_callback(what, func)`, four registration points (`register_action` / `command` decorator / `register_command` / `bind_key`) uniformly wrapped — runtime exceptions formatted in loader's same style `extension <what>: <Exc>: <msg>` to message bar and `log.exception` keeps full stack; built-in commands don't go through ExtensionAPI, zero impact. Added 3 guard cases (action / command / binding one each).

- **major-2**: `buf.lines[0] or ""` empty-value guard ineffective — lupa 2.8 measured empty Python list index raises `IndexError` instead of returning nil. **Fix**: example adds `if total > 0 then` guard and writes that semantics into comments.

- **minor**: `extension_api.py` bind_key docstring says Lua library five-param call, actually `_yate.lua` three-param — changed to `bind_key(spec, fn, keymap)`.

- **Doc sync**: `extensions.en.md` / `extensions.zh.md` error-contract section adds one line about runtime callback guard (bilingual mirror); `_yate.lua` header note adds same declaration.

**Retest (main agent personally ran, 2026-10-11)**: pyright `0 errors` (exit 0); `pytest tests -q` all green **2129 passed, 9 skipped** (exit 0); coverage **91.59%** ≥ 75 (exit 0).

**Leftover registration**: beyond review minor, nothing left; `ref/extensions-split` round already digested the "extensions.py near threshold" nit early (see extensions-split-plan.md).

**Re-review (code-review-expert, same day)**: PASS (0 blocker / 0 major / 0 minor) — major-1/2 and minor all confirmed eliminated, no new issues; retest gates all green (coverage 91.62%).

This round adds 4 commits: `eeb6134` / `3966fed` / `9c10332` / `43d8b15`, not pushed.
