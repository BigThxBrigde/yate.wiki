# Sub-plan plan-j: Institutionalize the setup half-registration mechanism (A13)



> Belongs to wave: **wave-4** (no file overlap with config-options-plan-d, can run in parallel; executed by the main agent).

> Executor: **main agent**.

> Source: review A13; research fact F4 (`55e1055` is a ConPTY fix unrelated to this item; the status quo is not yet institutionalized; registries have no `unregister`, Keymap has no `remove_binding`).



## I. Input



- `yate/services/extensions.py:6-9` docstring: when setup raises, "registered content is not guaranteed to be reclaimed", requiring extensions to front-load their own validation — a documentation convention, not a mechanism;

- registration entry points of `ExtensionAPI` (:282-418): `register_action` (:341), `register_command` (:398), `command` decorator (:384), `bind_key` (:345, can write to both vsc+vim keymaps);

- `load_file` (:466-529) except branch only does `sys.modules.pop` (:523);

- override semantics (key constraint for rollback design): `ActionRegistry.register` / `CommandRegistry.register` **replace** on same name (`registries.py:47-49, 80-82`); `Keymap.add_binding` **replaces** on same key (`keymaps/base.py:264-272`, stale entries removed from the `bindings` list) — a simple delete rollback would leave a gap in the "extension overrides builtin" scenario, so snapshot-restore is mandatory.



## II. Exclusive file list



1. `yate/registries.py` (`ActionRegistry` / `CommandRegistry` each add `unregister(name) -> bool`)

2. `yate/keymaps/base.py` (`Keymap` adds `remove_binding(key_spec) -> bool`, with the same raw normalization as `add_binding`)

3. `yate/services/extensions.py` (recording scope + `load_file` rollback + docstring update)

4. `tests/test_registries.py` (unregister cases)

5. `tests/test_keymap_set.py` (remove_binding cases)

6. `tests/test_extensions.py` (rollback three-state cases)

7. `.trae/rules/architecture-boundaries.md` §IV "plugin registration" row, add a sentence (institutionalized registration)



## III. Specific changes



### 3.1 registries.py



- `ActionRegistry.unregister(name) -> bool`: pop from `_actions`, return True if it existed;

- `CommandRegistry.unregister(name) -> bool`: same shape.



### 3.2 keymaps/base.py



- `Keymap.remove_binding(key_spec) -> bool`: normalize key_spec by the same rules as `add_binding` (`:268`), remove from `bindings` and `_index`; return False if no such key exists.



### 3.3 services/extensions.py



- `ExtensionAPI` adds a registration scope record (module-private implementation, no new protocol/type layer added):

  - `self._scope: list[tuple[str, ...]] | None = None`; before each registration action executes, snapshot the value being overridden:

    - action: `(kind="action", name, previous_get_result)`;

    - command: `(kind="command", name, previous_get_result)`;

    - binding: for each actually-written target keymap, record `(kind="binding", keymap_name, raw_key, previous_lookup_result)` (`Keymap.lookup` public method fetches the previous value, None means originally absent);

  - methods: `start_scope() -> None` / `_rollback_scope() -> None` (called by `load_file` in the same module, underscore-private is compliant);

- `load_file`: `self.api.start_scope()` before the `setup(self.api)` call; in the except branch (:519-525), after `sys.modules.pop`, call `self.api._rollback_scope()` — rollback semantics: previous value is None → unregister/remove_binding; previous value is not None → re-register/add_binding from the snapshot to restore; on the normal successful load path `end_scope()` (clear the record, no rollback);

- docstring `:6-9` rewritten as a mechanism declaration: "If `setup` raises partway through, every registration

  made through the API is rolled back automatically (previous values restored), so

  callers no longer need to front-load validation." — invariant moves from documentation into the mechanism;

- nested scope protection: `start_scope()` clears the old scope and logs log.warning when an active scope already exists (load_file is non-reentrant, defensive).



### 3.4 Rule §IV



"plugin registration" row (`ActionRegistry` / `CommandRegistry` / `Keymap.add_binding` exposed via `ExtensionContext`) append: `setup` failure is uniformly rolled back by the loader (A13 final decision).



## IV. New tests and verification plan



`tests/test_registries.py` additions:



1. `test_action_registry_unregister_removes_and_reports_unknown` — arrange: register("a"); act: `unregister("a") is True`, then `unregister("a") is False`; assert: `get("a") is None`, `names() == []` (happy path + unknown key boundary).



`tests/test_keymap_set.py` additions:



2. `test_keymap_remove_binding_roundtrip_and_missing_key` — arrange: `Keymap()` subclass instance `add_binding("<ctrl-j>", "some.action")`; act: `remove_binding("<ctrl-j>")`; assert: `lookup(...)` normalized key is None, returns True; a second remove returns False (an unnormalized alias key passed in still matches by raw).



`tests/test_extensions.py` additions (rollback three states):



3. `test_failed_setup_rolls_back_new_registrations` — arrange: write a temp extension file, setup first does `api.register_action("x", ...)`, `api.command("y")(fn)`, `api.bind_key("<ctrl-u>", ...)`, then `raise RuntimeError`; act: `loader.load_file(path)`; assert: `record.error` is not None; `actions.get("x") is None`, `commands.get("y") is None`, both keymaps' `lookup` are None; `teardown_all()` does not call this extension (teardown not captured).

4. `test_failed_setup_restores_overridden_builtin_registration` — arrange: first register action "dup" via the same API (acting as "builtin"), then load a second extension whose setup re-`register_action("dup", ...)` then raises; act: load_file; assert: `actions.get("dup").func` is restored to the first function object (snapshot-restore semantics, no gap left in the override scenario).

5. `test_successful_setup_keeps_registrations` — arrange: setup returns normally after registering; act: load_file; assert: all registrations survive and record.error is None (normal flow, prevent rollback from causing collateral damage).



Verification commands (exit code 0):



```powershell

.venv\Scripts\python.exe -m pytest tests/test_extensions.py tests/test_registries.py tests/test_keymap_set.py tests/test_extension_examples.py -q

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

.venv\Scripts\python.exe -m pytest tests/ -q

```



Manual verification: `yate/extensions/uppercase.py.example` semantics unchanged (bundled extension setup all-success normal path has zero behavioral difference).



## V. Risks and rollback



- Risk R3 (master plan): wrong override-restore semantics → case 4 nails down snapshot-restore; nested scope defensive branch; recording is only active during the `load_file` call window, zero impact on `teardown_all` / runtime registration.

- Rollback: after revert, the docstring restores the "documentation convention" declaration (rollback returns to the status quo, no intermediate state).
