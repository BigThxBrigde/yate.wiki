# Callable Aliasing Plan (issue IKJUWP)

> Source issue: <https://gitee.com/jermaine/yate/issues/IKJUWP> —

> "ENHANCE - use TYPE to define appropriate CALLABLE aliases", with three demands: better readability, easier-to-understand semantics, and compliance with PEP conventions.

>

> Branch `ref/callable-aliases`, worktree `../yate-callable-aliases` (independent `.venv` rebuilt and self-verified to point to this worktree).

## I. Goals and Non-Goals

### Goals

1. Converge semantically clear callback shapes in `yate/` into **named `type` aliases** (PEP 695), eliminating the noise of bare

   `Callable[...]` writes, focusing on the two categories of **cross-module reuse** and **positions that are not self-explanatory**;

2. Convert the existing 8 plain-assignment aliases (`ClosedHook` / `CommandFunc` / `ActionFunc` / `PromptCompleter` /

   `OutputFn` / `ExitFn` / `ConnectFn` / `NotificationFn`) uniformly to `type` statements

   (`python-coding-style.md` §3.5 already mandates "use `type` statements for type aliases");

3. Add a new architecture guard case: module-level / class-level `Callable[...]` assignment aliases are forbidden (must use `type`),

   and `typing.TypeAlias` / `TypeAliasType` are forbidden, to prevent regression;

4. pyright strict with zero diagnostics + full pytest all green, coverage not lower than the current level.

### Non-Goals

- **Do not** introduce `Protocol`, **do not** build a central interface / public type layer (`architecture-boundaries.md` R2, §三.1);

- **Do not** alter any runtime behavior (this plan is a pure type-annotation refactor; bytecode semantics are unchanged);

- **Do not** unify "all" callback shapes: one-off shapes whose parameter names are already self-explanatory (`open_path: Callable[[Path], None]`)

  stay inline, rationale in §三;

- **Do not** change generic local callable annotations in tests (`_wait_for(predicate: Callable[[], bool])`, stub objects

  `Callable[..., None]`), replacing them only where a product alias can be directly reused.

## II. Investigation Findings (each with `file:line`)

| # | Finding | Evidence |
|---|---|---|
| F1 | Across the repo, `Callable[...]` appears in **166 lines / 47 files** (`yate/` 33, `tests/` 12, `tools/` 2); the list is in `_callable_inventory.txt` (temporary artifact, deleted at wrap-up) | Probe `rglob("*.py")` scanning `yate/ tests/ tools/` |
| F2 | 11 aliases already exist, of which 8 are **plain assignments** (violating §3.5), and 3 already use `type` (`yaterc.py`'s `ThemeRegistrar` / `ThemeDirLoader`, `editor_term/emulator.py`'s `RGB`, `editor_sprites/render.py`'s `Frame` / `Palette`) | `yate/session.py:37`, `yate/registries.py:25`, `yate/keymaps/base.py:182`, `yate/editor_view/commandline.py:31`, `yate/editor_term/pty_proc.py:26-27`, `yate/editor_lsp/client.py:36-37`, `yate/yaterc.py:119,124` |
| F3 | `ActionFunc = Callable[["ActionContext"], None]` uses a forward-quoted string (because it is defined before `ActionContext`); the `type` statement is lazily evaluated so the quotes can be removed | `yate/keymaps/base.py:182` vs `:217` |
| F4 | The shape `Callable[[], None] | None` (theme unsubscribe hook) spans **7** `editor_view` modules | `chrome.py:102,219,240`, `commandline.py:234`, `diffview.py:251`, `editor.py:137`, `explorer.py:42`, `statusbar.py:79`, `terminal.py:417` |
| F5 | These 7 modules **already** `from . import theme`, so taking the alias from `theme` adds no new dependency edge | grep `^(from\|import).*theme`: `terminal/statusbar/scrollbars/explorer/palette/modals/editor/diffview/commandline/chrome/completion` |
| F6 | The shape `Callable[[str, str], None]` (`message(severity, text)`) spans **7** flows modules | `flows/window_flows.py:51`, `shell_flows.py:38`, `prompt_flows.py:27`, `overlay_flows.py:47`, `lsp_sync.py:40`, `document_flows.py:56`, `extension_flows.py:40` |
| F7 | The shape `Callable[..., Worker[object]]` (injected `App.run_worker`) spans 5 flows modules; `Callable[[Screen[Any]], None]` (`push_overlay`) spans 3 | `flows/*.py:45/34/50/34/45`, `flows/shell_flows.py:42`, `lsp_sync.py:42`, `overlay_flows.py:38-40` |
| F8 | `yate/flows/__init__.py` currently has only a docstring, no imports, no re-exports, and explicitly declares "stay lazy" | `yate/flows/__init__.py:1-9` |
| F9 | `flows/*` imports of `editor_view` are frozen in `UI_FROZEN_FILES` (keyed `flows/<name>.py`); **new** `editor_view` imports must be registered first | `tests/test_architecture.py:115-166` |
| F10 | `yate/editor_view/terminal.py` already depends on the `yate.editor_term` package root (may further import `pty_proc`), direction is legal | `yate/editor_view/terminal.py:24-31` |
| F11 | Naming guard forbids suffixes `Feature/Host/Ops/Delegate/Controller`, whitelist `PaneHost`; `*Manager` allowed | `tests/test_architecture.py:178-179` |
| F12 | `flows/*` and `services/*` may import `keymaps.base` downward (`overlay_flows.py` already imports `yate.keymaps.registry.KeymapSet`; `keymaps/base.py` does not import `editor_view`) | `flows/window_flows.py:24`, `architecture-boundaries.md` R4 guard surface |
| F13 | `editor_term/pty_proc.py` also has a plain-assignment alias `ExitState = int \| Literal[...]` (also §3.5 violation, migrate together) | `yate/editor_term/pty_proc.py:32` |
| F14 | The coverage gate is in the CI command line (`--cov-fail-under=75`), `addopts` does not include `--cov`; local runs must reproduce explicitly | `pyproject.toml:114-153` |

## III. Decision Rules: When to Introduce an Alias

| Rule | Content |
|---|---|
| **R-A** | **Cross-module reuse** (same shape appears in ≥2 modules) → must be named; alias lives in the module that **owns the concept**, consumers import along the legal dependency direction |
| **R-B** | **Position not self-explanatory** (multiple parameters whose meaning relies on docs rather than names, e.g. `Callable[[str, str], None]` for severity/text, `Callable[..., Worker[object]]`) → must be named |
| **R-C** | One-off and parameter names already self-explanatory (`open_path: Callable[[Path], None]`, `make_view: Callable[[int], EditorView]`, `save: Callable[[], None]`) → stay inline. **Rationale**: sharing these shapes across layers needs an L0 "public type layer", which is exactly the `interfaces.py` / `app_features/*` pattern explicitly abolished by `architecture-boundaries.md` §三.1 |
| **R-D** | Same shape but **different semantics** (e.g. theme listener vs unsubscribe hook are both `Callable[[], None]`) → name and define each separately, do not force a merge |
| **R-E** | All aliases use PEP 695 `type` statement + `#:` comment describing the contract (`python-coding-style.md` §2.5, §3.5) |
| **R-F** | Naming must not trip the naming guard (F11): forbid `*Feature/*Host/*Ops/*Delegate/*Controller/AppProtocol`; callback aliases uniformly use `*Fn` (verb-like capability) or `*Query` (state query) |

## IV. Alias Master Table (sole normative source)

> This table has been revised to the **final landed state** per the deviation record in §9.3: three aliases `SetApplyHook`, `DiffKeyHandler`,

> and `Clock` were reverted to inline per R-C, and one invalid line in `editor_view/terminal.py` was removed.

### 4.1 flows domain: `yate/flows/__init__.py` (in-domain shared vocabulary, no new types module)

| Alias | Definition | Consumers |
|---|---|---|
| `MessageFn` | `Callable[[str, str], None]` | `message` / `report` of 7 flows modules |
| `SpawnFn` | `Callable[..., Worker[object]]` | `spawn` of 5 flows modules |
| `OverlayPusher` | `Callable[[Screen[Any]], None]` | `push_overlay` of `shell_flows` / `lsp_sync` / `overlay_flows` |
| `StateQuery` | `Callable[[], bool]` | `mounted` / `has_modal_screen` / `explorer_focused` (13 sites) |

Also update the `yate/flows/__init__.py` docstring: the aliases are a vocabulary of this package's injected capabilities, still no submodule re-export

(§三.5① stays valid because this module imports no submodule).

`execute_action: Callable[[str], bool]` reuses `keymaps.base`'s `ActionRunner` (F12), no separate same-name in flows.

### 4.2 L1 / L0 Owners

| Alias | Definition (`type` statement) | Owner module | Current state |
|---|---|---|---|
| `ActionFunc` | `Callable[[ActionContext], None]` | `keymaps/base.py` | plain assignment + forward-quoted string (F3) |
| `ActionRunner` | `Callable[[str], bool]` | `keymaps/base.py` | new (`KeyUi.execute_action`) |
| `CommandFunc` | `Callable[[str], object]` | `registries.py` | plain assignment (F2) |
| `ClosedHook` | `Callable[[list[Document]], None]` | `session.py` | plain assignment (F2) |
| `OutputFn` / `ExitFn` | `Callable[[bytes], None]` / `Callable[[int \| None], None]` | `editor_term/pty_proc.py` | plain assignment (F2) |
| `ExitState` | `int \| Literal["running", "failed"]` | `editor_term/pty_proc.py` | plain assignment (F13) |
| `ResponseFn` | `Callable[[bytes], None]` | `editor_term/emulator.py` | new (`on_response`, PTY response bytes) |
| `ConnectFn` / `NotificationFn` | see `editor_lsp/client.py:36-37` | `editor_lsp/client.py` | plain assignment (F2) |
| `ClientFactory` | `Callable[[ServerConfig, Path], LspClient]` | `editor_lsp/manager.py` | new (2 sites, R-B) |
| `RootQuery` | `Callable[[], Path \| None]` | `editor_lsp/manager.py` | new (workspace root query) |
| `EventHook` | `Callable[[str], None]` | `editor_lsp/manager.py` | new (`on_event`) |
| `OptionParser` | `Callable[[str], object \| None]` | `config.py` | new (`:215` `SetOptionSpec.parse`) |
| `Clock` | `Callable[[], float]` | `services/idle_tracker.py` | new (injectable clock) → **reverted to inline** (R-C, see §9.3) |
| `RollbackHook` | `Callable[[], None]` | `services/extensions.py` | new (`ExtensionLoader._scope`) |
| `CommandDecorator` | `Callable[[CommandFunc], CommandFunc]` | `services/extensions.py` | new (returned by `ExtensionAPI.command`) |
| `AnyCallback` | `Callable[..., Any]` | `services/extensions.py` | new (`register_action` / `bind_key`) |
| `TeardownHook` | `Callable[[ExtensionAPI], None]` | `services/extensions.py` | new (2 sites) |
| `ExcepthookFn` | `Callable[..., Any]` | `logs.py` | new (3 sites) |
| `EventDeliverer` | `Callable[[Message], None]` | `keyproto/driver_windows.py` | new (`cast` target) |
| ~~`SetApplyHook`~~ | ~~`Callable[[Editor, object], None]`~~ | ~~`commands.py`~~ | **reverted to inline** (table element type, R-C, see §9.3) |
| `SectionFn` | `Callable[[], list[str]]` | `diagnostics.py` | new (`sections` table entry) |

### 4.3 L2 `editor_view`

| Alias | Definition | Owner | Consumers |
|---|---|---|---|
| `ThemeListener` | `Callable[[], None]` | `editor_view/theme.py` | `_listeners` / `subscribe` / `attach` |
| `Unsubscribe` | `Callable[[], None]` | `editor_view/theme.py` | `_theme_unsubscribe` of 7 components (F4, R-D: same shape, different meaning from `ThemeListener`) |
| `PromptCompleter` | `Callable[[str, str], list[str]]` | `editor_view/commandline.py` | change plain assignment to `type` (F2) |
| ~~`DiffKeyHandler`~~ | ~~`Callable[[DiffPane], None]`~~ | ~~`editor_view/diffview.py`~~ | **reverted to inline** (key-table element type, R-C, see §9.3) |
| `OutputFn` / `ExitFn` | reuse `editor_term.pty_proc` (F10 direction legal) | — | consumer side: `tests/test_terminal.py`, `tests/test_app_terminal.py`, `tools/smoke_test/scenarios/integration.py` (`editor_view/terminal.py` has no aliasable annotation, see §9.3 deviation 4) |

### 4.4 Tests / Tools (reuse only, no new alias definitions)

- `tests/test_set_options.py:40` → reuse `config.OptionParser` (fake spec same shape as real spec);

- `tests/test_key_notation.py:433` → reuse `keymaps.base.ActionFunc`;

- `tests/test_terminal.py:430-446`, `tests/test_app_terminal.py:84-90,158-159`,

  `tools/smoke_test/scenarios/integration.py:40-47` → reuse `pty_proc.OutputFn` / `ExitFn`.

### 4.5 New Architecture Guard Case

`tests/test_architecture.py::test_callable_aliases_use_type_statements` (AST):

1. Scan `yate/**/*.py`; a module-level or class-level `Assign` / `AnnAssign` whose **value** contains a `Callable[...]`

   subscript → violation (must be written as `type X = ...`, i.e. an `ast.TypeAlias` node);

2. Scan `yate/` for `from typing import ... TypeAlias / TypeAliasType` → violation;

3. Negative drill: temporarily reintroduce a plain-assignment alias to confirm interception, then revert.

Also update: `tests/test_architecture.py` module docstring + `architecture-boundaries.md` §六

(24 → **25** cases, with a new row in the reference table), `python-coding-style.md` §3.5 (add "Callable aliases use `type`").

## V. Alternatives and Rejection Rationale

| Option | Conclusion | Rationale |
|---|---|---|
| **A. New global alias module like `yate/callbacks.py`** | **Rejected** | Directly replicates the "public type layer / `interfaces.py`" abolished by `architecture-boundaries.md` §三.1; lifting the cross-layer `Callable[[], None]` to L0 would make L0 carry UI semantics in reverse (`focus_editor` / `refresh` / `readonly_notice`). Violates R-C |
| **B. Name all 166 inline `Callable` sites (including tests)** | **Rejected** | One-off, self-explanatory parameter shapes gain no information when aliased (`save: Save`), and amplify test diffs into behavior-irrelevant noise |
| **C. Each flows module defines its own `MessageFn`** | **Rejected** | 7 identical same-meaning definitions; readers cannot tell if they are the same contract; change one, miss six |
| **D. New `yate/flows/callbacks.py`** | **Rejected** | Equivalent to rebuilding a types module in-domain; the in-domain vocabulary in the package-root `__init__.py` suffices (and it imports no submodule, laziness unaffected, F8) |
| **E. Only migrate the 8 existing aliases, add no new aliases, add no guard** | **Rejected** | Migrating only existing aliases completes 1/3 of the issue; the cross-module high-frequency shapes (F4-F7) are the main readability payoff, and without a guard regression is inevitable |
| **F. Replace with `Callable` `Protocol`-ization** | **Rejected** | R2 freezes the `Protocol` whitelist, and callbacks are inherently structural types, `Callable` is sufficient |

## VI. Implementation Waves (files non-overlapping; run pyright once per wave end)

> **Execution note**: `subagent-workflow.md` §一.3 explicitly states "subagents must not modify product source (`yate/`)";

> 95% of this plan's changes fall in `yate/`, so **code implementation is executed by the main agent in person**; subagents are used only for read-only exploration and

> the independent review in §六.4 (`code-review-expert`). This is an explicit trade-off when rules conflict, not skipping parallel discipline.

### Wave 0 — Definitions (purely new aliases, no call-site changes; 12 files)

`yate/flows/__init__.py` (4 aliases + docstring), `yate/editor_view/theme.py` (2),

`yate/keymaps/base.py` (2), `yate/registries.py`, `yate/session.py`,

`yate/editor_term/pty_proc.py` (3), `yate/editor_lsp/client.py` (2),

`yate/editor_lsp/manager.py` (3), `yate/config.py`, `yate/commands.py`, `yate/diagnostics.py`,

`yate/logs.py`, `yate/services/idle_tracker.py`, `yate/services/extensions.py` (4),

`yate/keyproto/driver_windows.py`, `yate/editor_term/emulator.py`

- Input: §四 alias master table; Output: all aliases importable.

- Acceptance: `.venv\Scripts\python.exe -m pyright yate/` zero diagnostics;

  `.venv\Scripts\python.exe -m pytest tests/test_architecture.py tests/test_keymaps.py -q` passes.

### Wave 1 — `yate/` call-site rewrites (20 files)

- flows 7 submodules: `Callable[[str, str], None]`→`MessageFn`, `Callable[..., Worker[object]]`→`SpawnFn`,

  `Callable[[Screen[Any]], None]`→`OverlayPusher`, `Callable[[], bool]`→`StateQuery`,

  `Callable[[str], bool]`→`ActionRunner` (imported from `keymaps.base`);

- `editor_view` 7 components: `_theme_unsubscribe: Unsubscribe | None` (imported from `theme`);

- `editor_view/terminal.py`: `on_output: OutputFn` / `on_exit: ExitFn`;

- `editor_view/diffview.py`: 3 key tables → `DiffKeyHandler`;

- `editor_view/commandline.py`: `PromptCompleter` consumer sites stay (definition already changed);

- `pty_proc.py` / `emulator.py` / `manager.py` / `extensions.py` / `commands.py` /

  `diagnostics.py` / `logs.py` / `idle_tracker.py` / `driver_windows.py` internal consumer sites.

- Acceptance: `.venv\Scripts\python.exe -m pyright yate/ tests/ tools/` zero diagnostics;

  `.venv\Scripts\python.exe -m pytest tests/ -q` all green.

### Wave 2 — Tests / Tools reuse + new guard (6 files)

`tests/test_architecture.py` (new case + docstring), `tests/test_set_options.py`,

`tests/test_key_notation.py`, `tests/test_terminal.py`, `tests/test_app_terminal.py`,

`tools/smoke_test/scenarios/integration.py`

- Acceptance: `.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q` →

  **25 passed**; full `pytest tests/ -q` all green.

### Wave 3 — Review / Gates / Doc backfill

- `code-review-expert` subagent independent review (conclusions only accept measured results);

- Main agent runs in person: pyright zero diagnostics, `pytest tests --cov=yate --cov-branch --cov-report=term-missing --cov-fail-under=75`,

  `tests/test_architecture.py` 25 passed, smoke test `tools/smoke_test`;

- Backfill this document's §6 measured numbers and deviation record, delete temporary artifacts `_probe_callable.py` / `_callable_inventory.txt`;

- Sync `.trae/rules/architecture-boundaries.md` (§六 25 cases + reference table) and

  `.trae/rules/python-coding-style.md` (§3.5 add Callable alias clause).

## VII. Risks and Rollback

| Risk | Probability | Mitigation | Rollback |
|---|---|---|---|
| `type` alias not resolved in `cast("X", ...)` string position | Low | `keyproto/driver_windows.py` keep string form and verify with pyright | single-file `git checkout` |
| New alias at package root breaks §三.5① "package root laziness" | Medium (manual review point) | `flows/__init__.py` imports no submodule; docstring explicitly declares this boundary | revert Wave 0 that file |
| Change surface too large, missed one site | Medium | New guard case + full pytest + pyright triple safety net | whole-branch `git reset --hard 8724bd5` |
| flows new `keymaps.base` import forms a cycle | Low | `keymaps/base.py` depends only on `session`, no reverse edge; pyright/pytest expose immediately | revert that import |
| Coverage drops lines due to refactor (impossible, pure annotations) | None | — | — |

Rollback path: branch not pushed, `git reset --hard 8724bd5` or per-wave `git checkout -- <files>`.

## VIII. Architecture Impact Self-Check (`architecture-boundaries.md` §五)

- No new `Protocol` / `TYPE_CHECKING` / `Any` (`AnyCallback` / `ExcepthookFn` reuse the existing

  `Any` at `Callable[..., Any]` sites, semantics unchanged, and original `noqa` semantic-comment sites are preserved);

- Dependency directions all downward or same-level: flows→keymaps (L3→L1), editor_view→editor_term (L2→L0),

  editor_view→editor_view same-level; **no new** `editor_view` import into flows, so `UI_FROZEN_FILES`

  needs no change (F9);

- `Editor` / flows hold no new App handle, capability-injection shape unchanged (`spawn=app.run_worker` etc. as-is);

- R9/R10/R12/R13 not involved; R2 adds no protocol.

## IX. Execution Results and Deviation Record (backfilled 2026-10-07)

### 9.1 Gate Measurements (main agent in person, `.venv` in worktree)

| Command | Exit code | Result |
|---|---|---|
| `python -m pyright yate/ tests/ tools/` | 0 | `0 errors, 0 warnings, 0 informations` |
| `python -m pytest tests --cov=yate --cov-branch --cov-report=term-missing --cov-fail-under=75` | 0 | coverage **91.44%** (13441 stmts / 929 miss, 4438 branch / 429 miss), gate 75 passed |
| `python -m pytest tests/test_architecture.py -q` | 0 | **25 passed** |
| `python -m tools.smoke_test run --tag integration --no-color` | 0 | **6/6 scenarios, 57/57 checks**, 3.14s |

Changed-file coverage: `yate/flows/__init__.py` 100%, `yate/config.py` 97%, `yate/logs.py` 94%,

`yate/services/extensions.py` 91%, `yate/editor_lsp/manager.py` 85%, `yate/editor_view/theme.py` 84%.

### 9.2 Review and Fixes (`code-review-expert` subagent, read-only review + measured)

Review conclusion "not mergeable as-is", 6 MAJOR / 6 MINOR / 2 NIT, handled one by one below:

| ID | Issue | Handling |
|---|---|---|
| MAJOR-1 | `MessageFn` comment writes params reversed (actually `message(text, kind)`, kind is `info/error/warn/ok`) | Corrected per `yate/editor.py:498` and `commandline.py:53` `MESSAGE_COLORS` |
| MAJOR-2 | `PromptCompleter` old+new comment stacked and second param written as `prefix` | Deleted old line, changed back to `mode` per `self.bar.completer(current, mode)` |
| MAJOR-3 | `ConnectFn` comment writes process as `protocol` (`protocol` is an unrelated sibling module in same file) | Corrected to `(reader, writer, process)` |
| MAJOR-4 | `EventHook` fabricates `started/stopped/failed` events | Changed per `_fire()` measurement to `state` / `diagnostics` |
| MAJOR-5 | Guard judgment scope exceeded its own doc (false-positive data table), and forced out two aliases that shouldn't exist | Narrowed judgment to "top level is `Callable[...]`"; reverted `SetApplyHook`, `DiffKeyHandler` (see 9.3 deviation 2) |
| MAJOR-6 | `architecture-boundaries.md` §六 still says 24 cases | Changed to 25 + added 25th row to reference table + new "callback alias" entry in §六 |
| MINOR-1 | Plan didn't backfill measurements and deviations | This section |
| MINOR-2 | Rule changes not committed with code | Merged into this commit |
| MINOR-3 | After deleting `# noqa: Any`, no reason added at `Screen[Any]`'s new home | `OverlayPusher` line adds `# noqa: Any - any Textual Screen` |
| MINOR-4 | `OptionParser` comment says "spelling invalid" (spelling already parsed at `SET_OPTION_INDEX`) | Changed to "value invalid" |
| MINOR-5 | Guard missed: binding inside `if`/`try`, forward-quoted string, `typing.Callable` | Recurse into `if`/`while`/`try`, add qualified-name and string-annotation judgments |
| MINOR-6 | `flows/__init__.py` adds two textual imports at package root | docstring explicitly declares this fact and rationale |
| NIT-1 | `Clock` only 1 consumer, param name already self-explanatory | Reverted to inline per R-C |
| NIT-2 | `ClientFactory` comment "injectable" wording | Changed to factual description pointing to `set_client_factory` |

Guard case negative drill (temporary probe file, deleted): **all 6 violation classes intercepted** (plain assignment, annotated assignment,

`typing.Callable`, forward-quoted string, inside module-level `if`, class body), **3 allowed shapes zero false positives**

(data table `dict[str, Callable[...]]`, bare declaration `Field: Callable[...]`, instance attribute inside function body).

### 9.3 Deviation Record

1. **Waves merged in execution**: Wave 0/1 merged by file (same file's "alias definition + consumer sites" changed at once),

   wave gates (pyright per wave) unchanged; rationale: splitting same file across waves would leave it in a

   "defined-but-unused" intermediate state between waves, and double the edit rounds.

2. **Three aliases reverted to inline per R-C**: `commands.SetApplyHook` (1 consumer in repo),

   `editor_view.diffview.DiffKeyHandler` (key-table element type, table name already self-explanatory),

   `services.idle_tracker.Clock` (param name is `clock`). Final: **19** new aliases,

   migrated **9** existing plain-assignment aliases (`ClosedHook` / `CommandFunc` / `ActionFunc` /

   `PromptCompleter` / `OutputFn` / `ExitFn` / `ConnectFn` / `NotificationFn` /

   `ExitState`), `type X =` in `yate/` totals **33** sites (5 before change).

3. **Unplanned consumer site**: `yate/editor_view/palette.py` added

   `from yate.keymaps.base import ActionRunner` (not listed in §四), same as

   `flows/overlay_flows.py` as an `execute_action` reuse site.

4. **One line in §4.3 invalid**: the original plan "`editor_view/terminal.py` reuses `OutputFn`/`ExitFn`"

   has no aliasable annotation — there `on_output` / `on_exit` are concrete methods

   (`terminal.py:166,177`), removed from the table; instead reused by the three consumer sides

   `tests/test_terminal.py`, `tests/test_app_terminal.py`, `tools/smoke_test/scenarios/integration.py`.

5. **theme aliases use qualified form**: 7 components already `from . import theme`, so write

   `theme.Unsubscribe` rather than inserting another line `from .theme import Unsubscribe`,

   avoiding two imports in the same module both pointing to `theme`.

### 9.4 Execution Mode Note (aligned with `subagent-workflow.md`)

All 38 changed files of this task fall in `yate/` (product source), while `subagent-workflow.md` §一.3

states subagents must not modify product source, so **code implementation is executed by the main agent in person**; subagents used only for

Wave 3's read-only independent review (`code-review-expert`, 1 member, 139 tool calls total,

produced measured gate data and raised 14 issues, all handled per 9.2). This is an explicit trade-off when rules conflict,

not skipping the review step.

## X. Existing Smoke Failure Fix (added 2026-10-07)

The only full-smoke failure exposed during review has been located and fixed. Full root cause, evidence chain, and lessons learned are in the review record

[reviews/2026-10-07-smoke-set-options-matrix.md](../reviews/2026-10-07-smoke-set-options-matrix.md).

- **Symptom**: `set_options_matrix / keymap_warned` always fails — full smoke 101/102 scenarios,

  1235/1236 checks; single-scenario rerun also fails (excluding timing flakiness).

- **Root cause**: the assertion pins the literal `"unknown keymap"`, while `8b529d4` (table-driven `:set`, A8/A9) already moved that prompt into the option table `SET_OPTION_SPECS["keymap"].invalid_message` (`"keymap must be vsc or vim"`).

  `yate/editor.py:750`'s `unknown keymap: <name> (vsc|vim)` belongs to the `:keymap <name>` command path,

  and is inherently two different paths and two different texts from `:set`. The baseline JSON (`smoke_baselines/set_options_matrix.json`)

  is only for comparison, not for judgment, and its historical `ok: true` record long masked this failure.

- **Fix**: the assertion in `tools/smoke_test/scenarios/view.py` now reads the text from

  `SET_OPTION_INDEX["keymap"].invalid_message`, i.e. **follow the option table** rather than pinning a string;

  **zero product-source changes** (`yate/` untouched a single byte). Baseline file needs no change: label and expected unchanged.

- **Measured (main agent in person)**: single scenario `--scenario set_options_matrix` **16/16 checks**;

  full smoke `--skip-slow` **102/102 scenarios, 1236/1236 checks**, exit 0 (101/102 before fix);

  `pyright yate/ tests/ tools/` 0 errors; full pytest + coverage gate see §十一.

- **Logged**: review record added to `.trae/reviews/README.md` quick-view #37 and the round summary table.

## XI. Gate Summary and PR !62 Review Handling (added 2026-10-07)

### 11.1 Final Gate (main agent in person, all exit code 0)

| Command | Result |
|---|---|
| `python -m pyright yate/ tests/ tools/` | `0 errors, 0 warnings, 0 informations` |
| `python -m pytest tests --cov=yate --cov-branch --cov-report=term-missing --cov-fail-under=75` | **1996 passed / 9 skipped**, coverage **91.44%** |
| `python -m pytest tests/test_architecture.py -q` | **25 passed** |
| `python -m tools.smoke_test run --skip-slow --no-color` | **102/102 scenarios, 1236/1236 checks** |

### 11.2 Gitee PR !62 AI Teammate Review (note 51465923)

⚠️ **0 blocking + 2 improvements** (both maintainability), self-rated risk low, positively confirmed "pure type-annotation refactor, no runtime behavior change".

Both verified true one by one by the main agent, all fixed; full record in

[reviews/2026-10-07-pr62-alias-types-ai-review.md](../reviews/2026-10-07-pr62-alias-types-ai-review.md).

| # | Issue | Handling |
|---|---|---|
| M1 | `_assigns_callable_alias` does substring matching on `ast.Assign` values, will false-positive module-level string constants (doc / message templates containing `Callable[`) | Limit the string heuristic **to the annotation branch**: under deferred annotations only an annotation can be a quoted forward reference, while a string at assignment position is always plain text, and pyright won't treat it as an alias |
| M2 | Tuple-unpacking alias `X, Y = Callable[...], Callable[...]` missed (`ast.Tuple` directly returns `False`) | `_is_callable_annotation` adds `ast.Tuple` / `ast.List` element recursion; **chose not to register an exemption** — an exemption would leave the hole in the only regression-guard case long-term, and the recursion only recognizes "element itself is top-level `Callable[...]`", consistent with the "top-level only" principle, won't misjudge `dict[str, Callable[...]]` data tables |

Negative drill (probe file created and deleted with the command, not committed): **all 7 violation classes intercepted** (plain assignment, annotated assignment,

`typing.Callable` qualified name, forward-quoted-string annotation, inside module-level `if`, **tuple unpacking**, class body),

**4 allowed shapes zero false positives** (data table, bare declaration, string constant containing `Callable[`, constant tuple, instance attribute inside function body).
