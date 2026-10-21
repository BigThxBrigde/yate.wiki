# Sub-plan plan-f: keyproto Layer Convergence (A2)

> Belongs to wave: **wave-2** (no file overlap with reexports-plan-b, can run in parallel; executed by the main agent).

> Executor: **main agent** (modifies product source under `yate/keyproto/`).

> Source: review A2.

## I. Input

- `keyproto/__init__.py:16-17` declares "must not import any other yate module except `yate.keymaps.base`", but in reality:

  - `keyproto/driver_windows.py:55` `from yate.logs import tracing` (violates the declaration, but **complies with R12** — runtime logs use unified tracing; reverting to stdlib logging would instead create a second logging channel);

  - `keyproto/driver_windows.py:33-36` imports textual's private modules `textual._xterm_parser`, `textual.drivers._writer_thread` (no stability guarantee, breaks on any Textual upgrade) along with the public `constants` / `drivers.win32` / `drivers.windows_driver` / `events.Key` / `message.Message`;

- Decision (master plan §III A2): `yate.logs` takes the **exemption-noted** route; textual private APIs converge into a thin adapter module + centralized Textual minimum-version record; pin-version import smoke test folds into CI (the Windows leg of wave-5 plan-e).

## II. Exclusive File List

1. `yate/keyproto/__init__.py` (docstring exemption note)

2. `yate/keyproto/textual_internals.py` (new thin adapter module)

3. `yate/keyproto/driver_windows.py` (private imports rerouted through the adapter module)

4. `tests/test_keyproto.py` (add 2 new cases)

5. `.trae/rules/architecture-boundaries.md` (keyproto description sync, one line)

## III. Specific Changes

### 3.1 textual_internals.py (new)

A private module (the underscore semantics are carried by the convention "consumed only by driver_windows"; it does not start with `_` so pyright's include coverage applies). Contents:

- Module docstring: explain that this module is yate's single convergence point for Textual's **private internal API**; list the minimum Textual version commitment it depends on (`textual>=8.0`, pyproject:13) and the version verified to work in practice (8.2.8, based on the empirical record of the architecture-boundaries R12 devtools bridge); when upgrading Textual, check this file first.

- Named re-exports (no Any):

```python

  from textual._xterm_parser import XTermParser

  from textual.drivers._writer_thread import WriterThread

  ```

- `__all__ = ["XTermParser", "WriterThread"]`.

- `driver_windows.py:33,35` change the two lines to `from yate.keyproto.textual_internals import WriterThread, XTermParser`; leave the remaining textual public imports (`constants` / `win32` / `windows_driver` / `Key` / `Message`) unchanged (public API, no stability-commitment issue).

### 3.2 keyproto/__init__.py docstring

`:16-17` declaration revised into three accurate statements:

1. Except for the Windows driver, modules within the package depend only on stdlib;

2. `driver_windows.py` has exempted dependencies: `yate.logs` (R12 unified tracing, logger has no side effects) and `yate.keyproto.textual_internals` (the convergence point for Textual private APIs, includes the minimum-version commitment);

3. Does not depend on `yate.keymaps.base` (the original declaration was wrong — in practice no such dependency exists within the package; the `SPECIAL_KEYS` comment is a historical description, corrected accordingly).

### 3.3 Rule sync

`architecture-boundaries.md` §I L0 list, keyproto entry (around `:24-27`, 2026-09-28 verification note) append one line: "`keyproto/driver_windows.py` converges Textual private APIs through `keyproto/textual_internals.py` (A2 final); `yate.logs` is an R12-exempted dependency."

## IV. New Tests and Verification Plan

`tests/test_keyproto.py` adds:

1. `test_textual_internals_is_the_only_private_api_consumer`

   - Precondition: none (AST static scan);

   - act: scan all imports in `yate/keyproto/*.py`;

   - assert: `textual._xterm_parser` / `textual.drivers._writer_thread` (and any module with a `_` prefix under `textual`) appears only in `textual_internals.py` — the private-API convergence guard.

2. `test_driver_windows_import_smoke` (`skipif` non-win32)

   - Precondition: Windows + textual installed;

   - act: `import yate.keyproto.driver_windows`;

   - assert: import succeeds and `sys.modules` also contains `yate.keyproto.textual_internals` — surfaces immediately when a Textual upgrade breaks the private API (the local equivalent of the CI pin-version smoke test; wave-5 plan-e folds this into the Windows leg's routine steps).

Verification commands (exit code 0):

```powershell

.venv\Scripts\python.exe -m pytest tests/test_keyproto.py -q

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

```

Negative drill: temporarily re-add `from textual._xterm_parser import XTermParser` in `driver_windows.py`, confirm case 1 intercepts it, then revert.

## V. Risks and Rollback

- Risk: the adapter module merely relocates imports; runtime behavior is unchanged; the Textual private-API breakage risk is on par with before this round (and easier to spot after convergence).

- Rollback: single-commit revert.
