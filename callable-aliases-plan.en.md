# Callable Aliasing Plan (issue IKJUWP)



> Source issue: <https://gitee.com/jermaine/yate/issues/IKJUWP> —

> "ENHANCE - use TYPE to define appropriate CALLABLE aliases", with three requests: better readability, easier-to-understand semantics, and compliance with PEP conventions.

>

> Branch `ref/callable-aliases`, worktree `../yate-callable-aliases` (independent `.venv` rebuilt and verified to point to this worktree).



## I. Goals and Non-Goals



### Goals



1. Consolidate semantically clear callback shapes in `yate/` into **named `type` aliases** (PEP 695), eliminating the noise of writing bare

   `Callable[...]`, with emphasis on the two categories of **cross-module reuse** and **positions that are not self-explanatory**;

2. Convert the existing 8 plain-assignment aliases (`ClosedHook` / `CommandFunc` / `ActionFunc` / `PromptCompleter` /

   `OutputFn` / `ExitFn` / `ConnectFn` / `NotificationFn`) uniformly to `type` statements

   (`python-coding-style.md` §3.5 already mandates "use `type` statements for type aliases");

3. Add a new architecture-guard test case: module-level / class-level `Callable[...]` assignment aliases are forbidden (must use `type`),

   and `typing.TypeAlias` / `TypeAliasType` is also forbidden, to prevent regression;

4. pyright strict with zero diagnostics + full pytest suite green, coverage no lower than current level.



### Non-Goals



- Do **not** introduce `Protocol`, do **not** build a central interface / common type layer (`architecture-boundaries.md` R2, §3.1);

- Do **not** change any runtime behavior (this plan is a pure type-annotation refactor; bytecode semantics are unchanged);

- Do **not** unify "all" callback shapes: one-off shapes whose parameter names are already self-explanatory (`open_path: Callable[[Path], None]`)

   stay inline, rationale in §3;

- Do **not** change the generic local callable annotations in tests (`_wait_for(predicate: Callable[[], bool])`, stub objects

   `Callable[..., None]`); only replace when a product alias can be directly reused.



## II. Investigation Findings (each with `file:line`)



| # | Finding | Evidence |
|---|---|---|
| F1 | Across the repo, `Callable[...]` totals **166 lines / 47 files** (`yate/` 33, `tests/` 12, `tools/` 2); the list is in `_callable_inventory.txt` (temporary artifact, deleted at closeout) | Probe `rglob("*.py")` scanning `yate/ tests/ tools/` |
| F2 | There are already 11 aliases, of which 8 are **plain assignments** (violating §3.5) and 3 already use `type` (`yaterc.py`'s `ThemeRegistrar` / `ThemeDirLoader`, `editor_term/emulator.py`'s `RGB`, `editor_sprites/render.py`'s `Frame` / `Palette`) | `yate/session.py:37`, `yate/registries.py:25`, `yate/keymaps/base.py:182`, `yate/editor_view/commandline.py:31`, `yate/editor_term/pty_proc.py:26-27`, `yate/editor_lsp/client.py:36-37`, `yate/yaterc.py:119,124` |
| F3 | `ActionFunc = Callable[["ActionContext"], None]` uses a string forward-reference (because it is defined before `ActionContext`); after the lazy evaluation of `type` statements the quotes can be dropped | `yate/keymaps/base.py:182` vs `:217` |
| F4 | The shape `Callable[[], None] | None` (theme unsubscribe hook) spans **7** `editor_view` modules | `chrome.py:102,219,240`, `commandline.py:234`, `diffview.py:251`, `editor.py:137`, `explorer.py:42`, `statusbar.py:79`, `terminal.py:417` |
| F5 | These 7 modules **already** do `from . import theme`, so taking the alias from `theme` adds no new dependency edge | grep `^(from\|import).*theme`: `terminal/statusbar/scrollbars/explorer/palette/modals/editor/diffview/commandline/chrome/completion` |
| F6 | The shape `Callable[[str, str], None]` (`message(severity, text)`) spans **7** flows modules | `flows/window_flows.py:51`, `shell_flows.py:38`, `prompt_flows.py:27`, `overlay_flows.py:47`, `lsp_sync.py:40`, `document_flows.py:56`, `extension_flows.py:40` |
| F7 | The shape `Callable[..., Worker[object]]` (injected `App.run_worker`) spans 5 flows modules; `Callable[[Screen[Any]], None]` (`push_overlay`) spans 3 | `flows/*.py:45/34/50/34/45`, `flows/shell_flows.py:42`, `lsp_sync.py:42`, `overlay_flows.py:38-40` |
| F8 | `yate/flows/__init__.py` currently has only a docstring, no imports, no re-exports, and explicitly declares "stay lazy" | `yate/flows/__init__.py:1-9` |
| F9 | The `editor_view` imports of `flows/*` are frozen in `UI_FROZEN_FILES` (keyed by `flows/<name>.py`); **adding** an `editor_view` import requires prior registration | `tests/test_architecture.py:115-166` |
| F10 | `yate/editor_view/terminal.py` already depends on the `yate.editor_term` package root (may import down into `pty_proc`), direction is legal | `yate/editor_view/terminal.py:24-31` |
| F11 | The naming guard forbids the suffixes `Feature/Host/Ops/Delegate/Controller`, whitelists `PaneHost`; `*Manager` is allowed | `tests/test_architecture.py:178-179` |
| F12 | `flows/*` and `services/*` may import down into `keymaps.base` (`overlay_flows.py` already imports `yate.keymaps.registry.KeymapSet`; `keymaps/base.py` does not import `editor_view`) | `flows/window_flows.py:24`, `architecture-boundaries.md` R4 guard surface |
| F13 | `editor_term/pty_proc.py` also has a plain-assignment alias `ExitState = int \| Literal[...]` (also a §3.5 violation, migrate together) | `yate/editor_term/pty_proc.py:32` |
| F14 | The coverage gate is in the CI command line (`--cov-fail-under=75`), `addopts` does not include `--cov`, must be reproduced locally explicitly | `pyproject.toml:114-153` |



## III. Decision Rules: When to Introduce an Alias



| Rule | Content |
|---|---|
| **R-A** | **Cross-module reuse** (same shape appears in ≥2 modules) → must be named; alias lives in the module **that owns the concept**, consumers import along the legal dependency direction |
| **R-B** | **Position not self-explanatory** (multiple parameters whose meaning relies on docs rather than names, e.g. `Callable[[str, str], None]`'s severity/text, `Callable[..., Worker[object]]`) → must be named |
| **R-C** | One-off and parameter names already self-explanatory (`open_path: Callable[[Path], None]`, `make_view: Callable[[int], EditorView]`, `save: Callable[[], None]`) → stay inline. **Rationale**: sharing these shapes across layers requires an L0 "common type layer", which is exactly the `interfaces.py` / `app_features/*` pattern explicitly abolished by `architecture-boundaries.md` §3.1 |
| **R-D** | Same shape but **different semantics** (e.g. theme listener vs. unsubscribe hook are both `Callable[[], None]`) → name separately, define separately, do not forcibly merge |
| **R-E** | Aliases uniformly use PEP 695 `type` statements + `#:` comments documenting the contract (`python-coding-style.md` §2.5, §3.5) |
| **R-F** | Naming must not trip the naming guard (F11): forbid `*Feature/*Host/*Ops/*Delegate/*Controller/AppProtocol`; callback aliases uniformly `*Fn` (verb-like capability) or `*Query` (state query) |



## IV. Alias Master Table (single source of truth)



> This table has been revised to its **final landed state** per the deviation log in §9.3: `SetApplyHook`, `DiffKeyHandler`,

> and `Clock` were reverted to inline per R-C, and the one line for `editor_view/terminal.py` that did not hold was removed.



### 4.1 flows domain: `yate/flows/__init__.py` (in-domain shared vocabulary, no new types module)



| Alias | Definition | Consumers |
|---|---|---|
| `MessageFn` | `Callable[[str, str], None]` | `message` / `report` in 7 flows modules |
| `SpawnFn` | `Callable[..., Worker[object]]` | `spawn` in 5 flows modules |
| `OverlayPusher` | `Callable[[Screen[Any]], None]` | `push_overlay` in `shell_flows` / `lsp_sync` / `overlay_flows` |
| `StateQuery` | `Callable[[], bool]` | `mounted` / `has_modal_screen` / `explorer_focused` (13 sites) |



Also update the `yate/flows/__init__.py` docstring: aliases are the vocabulary of this package's injected capabilities, still no submodule re-exports

(§3.5① remains valid, because this module does not import any submodule).



`execute_action: Callable[[str], bool]` reuses `keymaps.base`'s `ActionRunner` (F12), no separate same-name definition in flows.



### 4.2 L1 / L0 owners



| Alias | Definition (`type` statement) | Owner module | Status |
|---|---|---|---|
| `ActionFunc` | `Callable[[ActionContext], None]` | `keymaps/base.py` | plain assignment + string forward-reference (F3) |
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
| `CommandDecorator` | `Callable[[CommandFunc], CommandFunc]` | `services/extensions.py` | new (`ExtensionAPI.command` return) |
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
| `Unsubscribe` | `Callable[[], None]` | `editor_view/theme.py` | `_theme_unsubscribe` in 7 components (F4, R-D: same shape, different meaning from `ThemeListener`) |
| `PromptCompleter` | `Callable[[str, str], list[str]]` | `editor_view/commandline.py` | plain assignment changed to `type` (F2) |
| ~~`DiffKeyHandler`~~ | ~~`Callable[[DiffPane], None]`~~ | ~~`editor_view/diffview.py`~~ | **reverted to inline** (key-table element type, R-C, see §9.3) |
| `OutputFn` / `ExitFn` | reuse `editor_term.pty_proc` (F10 direction legal) | — | consumers: `tests/test_terminal.py`, `tests/test_app_terminal.py`, `tools/smoke_test/scenarios/integration.py` (`editor_view/terminal.py` has no aliasable annotation, see §9.3 deviation 4) |



### 4.4 Tests / Tools (reuse only, no new alias definitions)



- `tests/test_set_options.py:40` → reuse `config.OptionParser` (fake spec and real spec are same-shaped);

- `tests/test_key_notation.py:433` → reuse `keymaps.base.ActionFunc`;

- `tests/test_terminal.py:430-446`, `tests/test_app_terminal.py:84-90,158-159`,

  `tools/smoke_test/scenarios/integration.py:40-47` → reuse `pty_proc.OutputFn` / `ExitFn`.



### 4.5 New Architecture-Guard Test Case



`tests/test_architecture.py::test_callable_aliases_use_type_statements` (AST):



1. Scan `yate/**/*.py`; module-level and class-level `Assign` / `AnnAssign` whose **value** contains a `Callable[...]`

   subscript → violation (must be written as `type X = ...`, i.e. an `ast.TypeAlias` node);

2. Scan within `yate/` for `from typing import ... TypeAlias / TypeAliasType` → violation;

3. Negative drill: temporarily re-add one plain-assignment alias to confirm it is caught, then revert.



Also update: `tests/test_architecture.py` module docstring + `architecture-boundaries.md` §6

(24 → **25** cases, including one new row in the comparison table), `python-coding-style.md` §3.5 (add "Callable aliases use `type`").



## V. Alternatives and Rejection Rationale



| Option | Conclusion | Rationale |
|---|---|---|
| **A. New global alias module like `yate/callbacks.py`** | **Rejected** | Directly replicates the "common type layer / `interfaces.py`" abolished by `architecture-boundaries.md` §3.1; lifting cross-layer `Callable[[], None]` to L0 would make L0 carry UI semantics in reverse (`focus_editor` / `refresh` / `readonly_notice`). Violates R-C |
| **B. Name all 166 inline `Callable` sites (including tests)** | **Rejected** | One-off, self-explanatory-parameter shapes lose rather than gain information when aliased (`save: Save`), and bloat test diffs with behavior-irrelevant noise |
| **C. Each flows module defines its own `MessageFn`** | **Rejected** | 7 identical same-meaning definitions; readers cannot tell whether it is the same contract, change one and miss six |
| **D. New `yate/flows/callbacks.py`** | **Rejected** | Equivalent to rebuilding a types module within the domain; the in-domain vocabulary at the package root `__init__.py` is sufficient (and it imports no submodule, laziness unaffected, F8) |
| **E. Only migrate the 8 existing aliases, no new aliases, no guard** | **Rejected** | Migrating only existing aliases completes 1/3 of the issue; the cross-module high-frequency shapes (F4-F7) are the main readability payoff, and without a guard regression is inevitable |
| **F. Replace `Callable` with `Protocol`** | **Rejected** | R2 freezes the `Protocol` whitelist, and callbacks are already structural types; `Callable` suffices |



## VI. Implementation Waves (files mutually non-overlapping; run pyright once per wave end)



> **Execution note**: `subagent-workflow.md` §1.3 explicitly states "subagents must not modify product source (`yate/`)";

> 95% of this plan's changes land in `yate/`, so **code implementation is done by the main agent personally**; subagents are used only for read-only exploration and

> the independent review in §6.4 (`code-review-expert`). This is an explicit tradeoff when rules conflict, not skipping parallel discipline.



### Wave 0 — Definitions (purely new aliases, no call-site changes; 12 files)



`yate/flows/__init__.py` (4 aliases + docstring), `yate/editor_view/theme.py` (2),

`yate/keymaps/base.py` (2), `yate/registries.py`, `yate/session.py`,

`yate/editor_term/pty_proc.py` (3), `yate/editor_lsp/client.py` (2),

`yate/editor_lsp/manager.py` (3), `yate/config.py`, `yate/commands.py`, `yate/diagnostics.py`,

`yate/logs.py`, `yate/services/idle_tracker.py`, `yate/services/extensions.py` (4),

`yate/keyproto/driver_windows.py`, `yate/editor_term/emulator.py`



- Input: §IV alias master table; Output: all aliases importable.

- Acceptance: `.venv\Scripts\python.exe -m pyright yate/` zero diagnostics;

  `.venv\Scripts\python.exe -m pytest tests/test_architecture.py tests/test_keymaps.py -q` passes.



### Wave 1 — `yate/` call-site rewrites (20 files)



- 7 flows submodules: `Callable[[str, str], None]`→`MessageFn`, `Callable[..., Worker[object]]`→`SpawnFn`,

  `Callable[[Screen[Any]], None]`→`OverlayPusher`, `Callable[[], bool]`→`StateQuery`,

  `Callable[[str], bool]`→`ActionRunner` (imported from `keymaps.base`);

- `editor_view` 7 components: `_theme_unsubscribe: Unsubscribe | None` (imported from `theme`);

- `editor_view/terminal.py`: `on_output: OutputFn` / `on_exit: ExitFn`;

- `editor_view/diffview.py`: 3 key tables → `DiffKeyHandler`;

- `editor_view/commandline.py`: `PromptCompleter` consumer sites unchanged (definition already changed);

- `pty_proc.py` / `emulator.py` / `manager.py` / `extensions.py` / `commands.py` /

  `diagnostics.py` / `logs.py` / `idle_tracker.py` / `driver_windows.py` internal consumer sites.



- Acceptance: `.venv\Scripts\python.exe -m pyright yate/ tests/ tools/` zero diagnostics;

  `.venv\Scripts\python.exe -m pytest tests/ -q` all green.



### Wave 2 — Test / Tool reuse + new guard (6 files)



`tests/test_architecture.py` (new case + docstring), `tests/test_set_options.py`,

`tests/test_key_notation.py`, `tests/test_terminal.py`, `tests/test_app_terminal.py`,

`tools/smoke_test/scenarios/integration.py`



- Acceptance: `.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q` →

  **25 passed**; full `pytest tests/ -q` all green.



### Wave 3 — Review / gates / doc backfill



- `code-review-expert` subagent independent review (only trust measured results);

- Main agent personally runs: pyright zero diagnostics, `pytest tests --cov=yate --cov-branch --cov-report=term-missing --cov-fail-under=75`,

  `tests/test_architecture.py` 25 passed, smoke `tools/smoke_test`;

- Backfill this document's §6 measured numbers and deviation log, delete temporary artifacts `_probe_callable.py` / `_callable_inventory.txt`;

- Sync `.trae/rules/architecture-boundaries.md` (§6 25 cases + comparison table) and

  `.trae/rules/python-coding-style.md` (§3.5 add Callable alias clause).



## VII. Risks and Rollback



| Risk | Probability | Mitigation | Rollback |
|---|---|---|---|
| `type` alias not resolved in string position of `cast("X", ...)` | Low | `keyproto/driver_windows.py` keeps string form and verified by pyright | single-file `git checkout` |
| New alias at package root breaks §3.5① "package root laziness" | Medium (manual review point) | `flows/__init__.py` imports no submodule; docstring explicitly declares this boundary | revert Wave 0 for that file |
| Too large a change surface, missed some site | Medium | New guard case + full pytest + pyright triple safety net | whole-branch `git reset --hard 8724bd5` |
| flows adding `keymaps.base` import creates a cycle | Low | `keymaps/base.py` depends only on `session`, no reverse edge; pyright/pytest expose immediately | revert that import |
| Coverage drops lines due to refactor (impossible, pure annotations) | None | — | — |



Rollback path: branch not pushed, `git reset --hard 8724bd5` or per-wave `git checkout -- <files>`.



## VIII. Architecture Impact Self-Check (`architecture-boundaries.md` §5)



- No new `Protocol` / `TYPE_CHECKING` / `Any` (`AnyCallback` / `ExcepthookFn` reuse the existing

  `Any` at `Callable[..., Any]` sites, semantics unchanged, and original `noqa` semantic-annotation sites are preserved);

- Dependency directions are all downward or same-level: flows→keymaps (L3→L1), editor_view→editor_term (L2→L0),

  editor_view→editor_view same-level; **no new** `editor_view` import into flows, so `UI_FROZEN_FILES`

  needs no change (F9);

- `Editor` / flows hold no new App handle; capability injection shape unchanged (`spawn=app.run_worker` etc. as-is);

- R9/R10/R12/R13 not involved; R2 adds no protocol.



## IX. Execution Results and Deviation Log (backfilled 2026-10-07)



### 9.1 Measured Gates (run personally by main agent, worktree `.venv`)



| Command | Exit code | Result |
|---|---|---|
| `python -m pyright yate/ tests/ tools/` | 0 | `0 errors, 0 warnings, 0 informations` |
| `python -m pytest tests --cov=yate --cov-branch --cov-report=term-missing --cov-fail-under=75` | 0 | coverage **91.44%** (13441 stmts / 929 miss, 4438 branch / 429 miss), gate 75 passed |
| `python -m pytest tests/test_architecture.py -q` | 0 | **25 passed** |
| `python -m tools.smoke_test run --tag integration --no-color` | 0 | **6/6 scenarios, 57/57 checks**, 3.14s |



Per-file coverage of changed files: `yate/flows/__init__.py` 100%, `yate/config.py` 97%, `yate/logs.py` 94%,

`yate/services/extensions.py` 91%, `yate/editor_lsp/manager.py` 85%, `yate/editor_view/theme.py` 84%.



### 9.2 Review and Fixes (`code-review-expert` subagent, read-only review + measured)



Review conclusion "must not merge as-is", 6 MAJOR / 6 MINOR / 2 NIT, handled item by item as follows:



| # | Issue | Handling |
|---|---|---|
| MAJOR-1 | `MessageFn` comment wrote parameters reversed (actually `message(text, kind)`, kind is `info/error/warn/ok`) | Corrected per `yate/editor.py:498` and `commandline.py:53` `MESSAGE_COLORS` |
| MAJOR-2 | `PromptCompleter` old and new comments stacked and second param written as `prefix` | Deleted old line, changed back to `mode` per `self.bar.completer(current, mode)` |
| MAJOR-3 | `ConnectFn` comment wrote process as `protocol` (`protocol` is an unrelated sibling module in same file) | Corrected to `(reader, writer, process)` |
| MAJOR-4 | `EventHook` fabricated `started/stopped/failed` events | Changed to `state` / `diagnostics` per `_fire()` measured behavior |
| MAJOR-5 | Guard judgment scope exceeded its own docs (false-positive on data table), and forced out two aliases that should not exist | Narrowed judgment to "top level is `Callable[...]`"; reverted `SetApplyHook`, `DiffKeyHandler` (see 9.3 deviation 2) |
| MAJOR-6 | `architecture-boundaries.md` §6 still said 24 cases | Changed to 25 + added 25th row to comparison table + added "callback alias" entry to §6 |
| MINOR-1 | Plan did not backfill measured results and deviations | This section |
| MINOR-2 | Rule changes not committed with code | Included in this commit |
| MINOR-3 | After deleting `# noqa: Any`, did not add rationale at the new home of `Screen[Any]` | Added `# noqa: Any - any Textual Screen` to `OverlayPusher` line |
| MINOR-4 | `OptionParser` comment said "spelling invalid" (spelling already parsed at `SET_OPTION_INDEX`) | Changed to "value invalid" |
| MINOR-5 | Guard missed: bindings inside `if`/`try`, string forward-reference, `typing.Callable` | Recurse into `if`/`while`/`try`, added qualified-name and string-annotation judgments |
| MINOR-6 | `flows/__init__.py` package root added two textual imports | Docstring explicitly declares this fact and rationale |
| NIT-1 | `Clock` only 1 consumer, parameter name already self-explanatory | Reverted to inline per R-C |
| NIT-2 | `ClientFactory` comment "injectable" phrasing | Changed to fact description pointing to `set_client_factory` |



Guard case negative drill (temporary probe file, deleted): **all 6 violation types intercepted** (plain assignment, annotated assignment,

`typing.Callable`, string forward-reference, inside module-level `if`, class body), **3 allowed shapes zero false positives**

(data table `dict[str, Callable[...]]`, bare declaration `Field: Callable[...]`, instance attribute inside function body).



### 9.3 Deviation Log



1. **Wave merge execution**: Wave 0/1 merged per file (same file's "alias definition + consumer sites" changed at once),

   wave gate (pyright per wave) unchanged; rationale: splitting the same file across waves would leave it in a

   "defined but unused" intermediate state between waves, and double the edit rounds.

2. **Three aliases reverted to inline per R-C**: `commands.SetApplyHook` (1 consumer across repo),

   `editor_view.diffview.DiffKeyHandler` (key-table element type, table name already self-explanatory),

   `services.idle_tracker.Clock` (parameter name is `clock`). Final: **19** new aliases added,

   **9** existing plain-assignment aliases migrated (`ClosedHook` / `CommandFunc` / `ActionFunc` /

   `PromptCompleter` / `OutputFn` / `ExitFn` / `ConnectFn` / `NotificationFn` /

   `ExitState`), `yate/` has **33** `type X =` sites (5 before change).

3. **Unplanned consumer site**: `yate/editor_view/palette.py` added

   `from yate.keymaps.base import ActionRunner` (not listed in §IV table), alongside

   `flows/overlay_flows.py` as an `execute_action` reuse site.

4. **§4.3 one line did not hold**: the original plan "`editor_view/terminal.py` reuses `OutputFn`/`ExitFn`"

   had no aliasable annotation — that `on_output` / `on_exit` are concrete methods

   (`terminal.py:166,177`), removed from the table; instead reused by the three consumer sides

   `tests/test_terminal.py`, `tests/test_app_terminal.py`, `tools/smoke_test/scenarios/integration.py`.

5. **theme alias uses qualified form**: the 7 components already do `from . import theme`, so write

   `theme.Unsubscribe` rather than inserting another line `from .theme import Unsubscribe`,

   to avoid two imports pointing to `theme` in the same module.



### 9.4 Execution Note (aligned with `subagent-workflow.md`)



All 38 changed files of this task land in `yate/` (product source), while `subagent-workflow.md` §1.3

stipulates subagents must not modify product source, so **code implementation is done by the main agent personally**; subagents were used only for

the read-only independent review in Wave 3 (`code-review-expert`, 1 member, 139 tool calls throughout,

producing measured gate data and 14 issues, all handled in 9.2). This is an explicit tradeoff when rules conflict,

not skipping the review step.



## X. Existing Smoke-Test Failure Fix (added 2026-10-07)



The only full-suite smoke failure exposed during review was located and fixed. Full root cause, evidence chain, and lessons learned are in the review record

[reviews/2026-10-07-smoke-set-options-matrix.md](../reviews/2026-10-07-smoke-set-options-matrix.md).



- **Symptom**: `set_options_matrix / keymap_warned` failed consistently — full smoke 101/102 scenarios,

  1235/1236 checks; single-scenario rerun also failed (ruling out timing flakiness).

- **Root cause**: the assertion hardcoded the literal `"unknown keymap"`, but `8b529d4` (table-driven `:set`, A8/A9) had already moved that message

  into the option table `SET_OPTION_SPECS["keymap"].invalid_message` (`"keymap must be vsc or vim"`).

  `yate/editor.py:750`'s `unknown keymap: <name> (vsc|vim)` belongs to the `:keymap <name>` command path,

  which is a different path and different wording from `:set`. The baseline JSON (`smoke_baselines/set_options_matrix.json`)

  is only for comparison, not for judging; its historical `ok: true` record long masked this failure.

- **Fix**: `tools/smoke_test/scenarios/view.py`'s assertion changed to read the wording from

  `SET_OPTION_INDEX["keymap"].invalid_message`, i.e. **follow the option table** rather than hardcoding a string;

  **zero product-source changes** (`yate/` untouched a single byte). Baseline file needs no change: label and expected unchanged.

- **Measured (run personally by main agent)**: single scenario `--scenario set_options_matrix` **16/16 checks**;

  full smoke `--skip-slow` **102/102 scenarios, 1236/1236 checks**, exit 0 (101/102 before fix);

  `pyright yate/ tests/ tools/` 0 errors; full pytest + coverage gate see §XI.

- **Logged**: review record entered into `.trae/reviews/README.md` quick-view #37 and the round summary table.



## XI. Gate Summary and PR !62 Review Handling (added 2026-10-07)



### 11.1 Final Gates (run personally by main agent, all exit code 0)



| Command | Result |
|---|---|
| `python -m pyright yate/ tests/ tools/` | `0 errors, 0 warnings, 0 informations` |
| `python -m pytest tests --cov=yate --cov-branch --cov-report=term-missing --cov-fail-under=75` | **1996 passed / 9 skipped**, coverage **91.44%** |
| `python -m pytest tests/test_architecture.py -q` | **25 passed** |
| `python -m tools.smoke_test run --skip-slow --no-color` | **102/102 scenarios, 1236/1236 checks** |



### 11.2 Gitee PR !62 AI Teammate Review (note 51465923)



⚠️ **0 blocking + 2 improvements** (both maintainability), self-assessed risk low, positively affirmed "pure type-annotation refactor, no runtime behavior change".

Both verified item by item by the main agent to **hold true**, and both fixed; full record at

[reviews/2026-10-07-pr62-alias-types-ai-review.md](../reviews/2026-10-07-pr62-alias-types-ai-review.md).



| # | Issue | Handling |
|---|---|---|
| M1 | `_assigns_callable_alias` does substring matching on the value of `ast.Assign`, which false-positives on module-level string constants (doc / message templates containing `Callable[`) | String heuristic **limited to the annotation branch**: under deferred annotations only annotations can be quoted forward-references; string values at assignment positions are always plain text, which pyright also does not treat as aliases |
| M2 | Tuple-unpacking alias `X, Y = Callable[...], Callable[...]` missed (`ast.Tuple` directly returns False) | `_is_callable_annotation` adds `ast.Tuple` / `ast.List` element recursion; **chose not to register an exemption** — an exemption would leave the hole long-term in the only regression-prevention case, and the recursion only recognizes "element itself is top-level `Callable[...]`", consistent with the "judge top-level only" principle, and will not misjudge `dict[str, Callable[...]]` data tables |



Negative drill (probe file created and deleted with the command, not committed): **all 7 violation types intercepted** (plain assignment, annotated assignment,

`typing.Callable` qualified name, string forward-reference annotation, inside module-level `if`, **tuple unpacking**, class body),

**4 allowed shapes zero false positives** (data table, bare declaration, string constants containing `Callable[`, constant tuple, instance attribute inside function body).
