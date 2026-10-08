# Sub-plan plan-f: keyproto Layer Convergence (A2)


> Wave: **wave-2** (no file overlap with reexports-plan-b, can run in parallel; executed by the main agent).

> Executor: **main agent** (modifies `yate/keyproto/` product source code).

> Source: Review A2.


## I. Input


- `keyproto/__init__.py:16-17` declares "must not import any other yate module except `yate.keymaps.base`", but in reality:

  - `keyproto/driver_windows.py:55` `from yate.logs import tracing` (violates the declaration, but **compliant with R12** — runtime logging uses unified tracing; switching back to stdlib logging would instead create a second logging channel);

  - `keyproto/driver_windows.py:33-36` imports Textual private modules `textual._xterm_parser`, `textual.drivers._writer_thread` (no stability guarantee, breaks on any Textual upgrade) along with public `constants` / `drivers.win32` / `drivers.windows_driver` / `events.Key` / `message.Message`;

- Decision (main plan §III A2): `yate.logs` takes the **exemption-noted** route; Textual private API is converged into a thin adapter module + a centrally recorded Textual minimum version; the pinned-version import smoke test is folded into CI (the Windows leg of wave-5 plan-e).


## II. Exclusive File List


1. `yate/keyproto/__init__.py` (docstring exemption notation)

2. `yate/keyproto/textual_internals.py` (new thin adapter module)

3. `yate/keyproto/driver_windows.py` (private imports routed through the adapter module)

4. `tests/test_keyproto.py` (2 new test cases added)

5. `.trae/rules/architecture-boundaries.md` (keyproto description synced, one sentence)


## III. Specific Changes


### 3.1 textual_internals.py (new)


Private module (the underscore semantics are carried by the convention "consumed only by driver_windows"; not prefixed with `_` to facilitate pyright include coverage). Contents:

- Module docstring: states that this module is yate's sole convergence point for Textual **private internal APIs**; lists the relied-upon Textual minimum version commitment (`textual>=8.0`, pyproject:13) and the actually-tested working version (8.2.8, based on the architecture-boundaries R12 devtools bridge empirical record); check this file first when upgrading Textual.

- Named re-exports (no `Any`):

  ```python

  from textual._xterm_parser import XTermParser

  from textual.drivers._writer_thread import WriterThread

  ```

- `__all__ = ["XTermParser", "WriterThread"]`.

- `driver_windows.py:33,35` the two lines change to `from yate.keyproto.textual_internals import WriterThread, XTermParser`; the remaining Textual public imports (`constants` / `win32` / `windows_driver` / `Key` / `Message`) are left unchanged (public APIs, no stability-commitment issue).


### 3.2 keyproto/__init__.py docstring


The declaration at `:16-17` is revised into three faithful statements:

1. Except for the Windows driver, modules within the package depend only on the stdlib;

2. `driver_windows.py` has exempted dependencies: `yate.logs` (R12 unified tracing, logger has no side effects) and `yate.keyproto.textual_internals` (Textual private API convergence point, includes minimum version commitment);

3. Does not depend on `yate.keymaps.base` (the original declaration was wrong — actual inspection shows no such dependency in the package; the `SPECIAL_KEYS` comment is a historical description and is faithfully corrected).


### 3.3 Rule Sync


`architecture-boundaries.md` §I L0 list keyproto entry (`:24-27` nearby 2026-09-28 verification note) appends one sentence: "`keyproto/driver_windows.py` converges Textual private APIs via `keyproto/textual_internals.py` (A2 finalized); `yate.logs` is an R12 exempted dependency."


## IV. New Tests and Verification Plan


`tests/test_keyproto.py` adds:


1. `test_textual_internals_is_the_only_private_api_consumer`

   - Setup: none (AST static scan);

   - act: scan all imports of `yate/keyproto/*.py`;

   - assert: `textual._xterm_parser` / `textual.drivers._writer_thread` (and any `textual` submodule prefixed with `_`) appear only in `textual_internals.py` — private API convergence guard.

2. `test_driver_windows_import_smoke` (`skipif` non-win32)

   - Setup: Windows + textual installed;

   - act: `import yate.keyproto.driver_windows`;

   - assert: import succeeds and `sys.modules` also contains `yate.keyproto.textual_internals` — surfaces Textual upgrade breakage of private APIs at the earliest moment (local equivalent of the CI pinned-version smoke test; wave-5 plan-e folds it into the regular Windows-leg steps).


Verification commands (exit code 0):


```powershell

.venv\Scripts\python.exe -m pytest tests/test_keyproto.py -q

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

```


Negative drill: temporarily re-add `from textual._xterm_parser import XTermParser` in `driver_windows.py`, confirm test case 1 intercepts it, then revert.


## V. Risks and Rollback


- Risk: the adapter module only relocates imports; runtime behavior is unchanged; the Textual private API breakage risk is level with pre-round (and is easier to detect after convergence).

- Rollback: single-commit revert.
