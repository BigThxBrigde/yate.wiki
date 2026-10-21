# Extension System Enhancement — plan-e: Lua Module-Table Entry Form (plan-e Addendum Wave)

Main plan: [../extension-system-enhance-plan.md](../extension-system-enhance-plan.md)

Branch: `enh/extension-system-enhance`　worktree: `../yate-extension-system-enhance` (sandbox reuse, self-proven)

Source: User review feedback — the common extension authoring style in the general Vim/Neovim Lua ecosystem is

`local mod = {}; mod.setup = ...; return mod` module-table form, which yate currently ignores

the chunk return value (`runtime.py:120`); this form would "load successfully, register nothing, silently produce nothing".

## I. Goals and Non-Goals

### Goals

1. Support the **module-table entry form**: when a chunk returns a Lua table, treat it as a module contract —

   `mod.setup(api)` is called (within the A13 rollback scope), `mod.teardown(api)`

   serves as the unload hook;

2. Pin and document the priority chain: **module table > global setup/teardown > top-level-as-setup**;

3. **Fail loudly**: returning a table but with no callable `setup` → error (intent is clear yet the entry is missing,

   most likely a typo), rather than silently falling back to top-level semantics;

4. Reorder the docs into three forms: module table as the recommended form, global setup as the Python counterpart form,

   top-level as the quick-script form (bilingual sync + `_yate.lua` header comments + `lua.example`).

### Non-Goals

- Lua multi-file packaging (require path resolution, listed as a later STEP in the main plan);

- New declarations in `_yate.d.lua` (this plan does not change the export surface; lockstep tests are unaffected);

- Any changes on the Python side.

## II. Investigation Findings (file:line)

| # | Finding | Location |

|---|---|---|

| F1 | `chunk()` return value is discarded; only global setup/teardown are recycled | `yate/services/extensions/lua/runtime.py:118-128` |

| F2 | Stale global pre-clearing already exists (`teardown = nil; setup = nil`) | `runtime.py:118` |

| F3 | setup call is within the loader rollback scope (`_load_lua` wraps run_extension) | `yate/services/extensions/loader.py:162-183` |

| F4 | lupa has no stubs; bridge values are uniformly `Any` + rationale comments; `create_runtime` dynamically imports lupa as precedent | `runtime.py:72-97` |

| F5 | live-lua test group `@requires_lupa` + real registry `_ApiBundle` baseline is mature | `tests/test_lua_extensions.py:30-127` |

| F6 | Manual §6 is currently "two writing styles" (top-level / explicit), bilingual | `yate/docs/extensions.zh.md:728-753` (en counterpart section) |

| F7 | `_yate.lua` header comment "Setup styles" has two forms | `yate/extensions/_yate.lua:15-23` |

| F8 | `lua.example` header comment and trailing example block both have two forms | `yate/extensions/lua.example:9-17, 66-103` |

## III. Alternatives and Rejection Rationale

| Decision Point | Adopted | Rejected Routes and Rationale |

|---|---|---|

| Returning table lacks setup | Error (fail loudly) | Silently falling back to top-level semantics would revive the worst failure mode of "silent zero output"; returning a table signals module intent, and a missing setup is most likely a typo |

| Table detection method | Inject `type(v)=='table'` predicate via `runtime.eval` | `lupa.lua_type` would require dynamically importing lupa again inside `run_extension`; the eval predicate is self-contained in runtime and the bridge semantics are consistent (nil / non-table both evaluate to false) |

| teardown priority | `mod.teardown > global teardown` | Symmetric with setup; global hooks under the module-table form are a misuse of mixed modes, so the module contract takes precedence |

| Entry form trade-off | Three forms coexist + priority chain | Keeping only the module table breaks existing scripts; keeping only top-level abandons the value of the explicit contract |

| Document structure | Module table recommended → global counterpart → top-level quick | Keeping the "two forms" narrative would drift from the implementation |

## IV. Step-by-Step Implementation

### step-1 runtime.py priority chain

- Input: F1-F4;

- Files changed: `yate/services/extensions/lua/runtime.py` (rewrite `run_extension` +

  sync module docstring and `loader.py:163` docstring wording);

- Output: priority chain implemented; contract error is `RuntimeError` (loader logs it as

  `RuntimeError: extension module table has no setup(api) function ...`);

- Acceptance: `.venv\Scripts\python.exe -m pytest tests/test_lua_extensions.py -q` all green.

### step-2 tests

- Files changed: `tests/test_lua_extensions.py` (new group "--- module-table entry ---");

- Cases: full module-table setup/teardown chain; table-without-setup fails loudly with zero registrations;

  module setup failure rolls back; module table overrides global setup; mod.teardown overrides global teardown;

  non-table return value falls back to global/top-level semantics;

- Acceptance: `pytest tests/test_lua_extensions.py -q` all green.

### step-3 docs and templates

- Files changed: `yate/extensions/_yate.lua` (header comment "Setup styles" three forms),

  `yate/extensions/lua.example` (header comment + module-table example block),

  `yate/docs/extensions.zh.md` / `extensions.en.md` (§6 three-form reorder, module table recommended),

  intro paragraph (`.zh.md:8-9` / en counterpart lines) add module-table form;

- Acceptance: `test_lua_defs.py` unaffected (export surface unchanged); bilingual files committed together.

## V. Risks and Rollback

| Risk | Mitigation | Rollback |

|---|---|---|

| lupa semantics for `chunk()` return value / table field access differ from expectations | Run a temporary probe script to verify before implementation (delete after verifying) | git restore single file |

| Table-without-setup error harms "top-level registration + returning a helper table" unconventional scripts | Error message states two correction paths; manual documents the contract | Clarify in docs; downgrade to warning if necessary (requires re-review) |

| pyright strict on Any boundaries | Follow F4 precedent (`Any` + noqa rationale comment) | — |

## VI. Acceptance Gates (run by main agent, shared across the whole wave)

```text

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/        # 0 diagnostics

.venv\Scripts\python.exe -m pytest tests/ -q                    # all green

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q

.venv\Scripts\python.exe -m pytest tests/ -q --cov=yate --cov-branch --cov-report=term-missing --cov-fail-under=75

.venv\Scripts\python.exe -m tools.smoke_test run                # no UI change, regression confirmation

```

## VII. Commit Splitting (each step committed separately, not pushed; push unified at wrap-up)

1. `docs(plans): add plan-e for the lua module-table entry form`

2. `feat(lua): support the module-table entry form for extensions`

3. `docs(extensions): document the module-table entry style`

pr-review fixes and CHANGELOG are committed separately; wrap-up pushes `enh/extension-system-enhance`

to origin, **without pushing the wiki repo**.

## VIII. pr-review Record (2026-10-14)

Scope: `be6e4a0..HEAD` (plan-e three commits, 7 files +329/-58; two rounds of lupa

semantic probes before implementation, deleted after verification).

**Overall: APPROVE**

Hard gates measured (run by main agent, real exit codes):

| Gate | Result |

|---|---|

| `pyright yate/ tests/ tools/` | 0 errors, 0 warnings, exit 0 |

| `pytest tests/ -q` | exit 0 (all green, 6 new cases) |

| `pytest tests/test_architecture.py -q` | exit 0 |

| `pytest --cov --cov-fail-under=75` | 91.95%, exit 0 |

| `tools.smoke_test run` | 112/112 scenarios passed, exit 0 |

Six-dimension conclusions:

1. **Functionality and correctness**: priority chain is consistent with two rounds of lupa probe evidence (Lua table / nil /

   number / string / Python object / multi-return tuple / missing field returns None);

   module setup full chain, failure rollback, and priority override over global setup and teardown

   are all locked by test cases; non-table return fallback semantics are locked by test cases.

2. **Security**: no new attack surface; error message is a fixed string, `eval` only injects a fixed helper.

3. **Performance**: one helper eval per extension load, negligible.

4. **Maintainability**: three-form docstrings complete; `Any` boundary follows existing

   `# noqa: Any - lupa ships no stubs` precedent.

5. **Architecture boundaries**: `services/extensions/lua/` has no upward dependencies; no new

   Protocol / TYPE_CHECKING / global bus; `test_lua_defs.py` lockstep unaffected

   (only `_yate.lua` header comment changed).

6. **Hard gates**: all green (see table above).

MINOR (2 items, registered but non-blocking):

1. **Behavior boundary**: before plan-e, a script that does "top-level registration + `return` a table (no setup)"

   could load successfully and silently; now per the fail-loud decision in §III/§V it errors and rolls back

   the top-level registration. Mitigation basis: the return value previously had no semantics, authors have no reason to return a table, so the harm surface

   is near zero; the contract is documented in the bilingual manual and `_yate.lua` header comment.

   → Action: record this boundary in CHANGELOG (executed at wrap-up).

2. **Multi-value return**: `return mod, x` becomes a Python tuple via `unpack_returned_tuples`, non-table → falls back to global/top-level semantics. The contract is "return a table", no special-case handling.

   → Action: keep as-is, just archive the note.
