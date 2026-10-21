# find-replace-complete Overview (issue IKL7AT)

> Gitee issue IKL7AT "Feat - Fully implement find/replace feature". Sub-plan directory structure follows

> `.trae/rules/doc-conventions.md` §1 (overview `overview.md` + sub-plans

> `find-replace-complete-<subtask>-plan-<a|b|...>.md`, alphabetical order = wave order);

> content format follows `.trae/rules/plan-before-execute.md` §2.

> Working directory: worktree `feat/find-replace-complete`, interpreter

> `.venv\Scripts\python.exe`.

## 1. Goals and Non-Goals

### Goals

1. **Confirm-each replacement**: after the two-step input of `F4` (`replace`) completes, enter a single-key confirmation loop

   `[i/N] replace 'x' with 'y'? (y)es (n)o (a)ll (q)uit`, replace one-by-one / skip /

   replace the rest all / quit (plan-b).

2. **Project-wide find and replace**: new shortcut `ctrl+h` (vsc and vim share the same action

   `project_replace`), opens FindReplaceScreen: workspace-level search, results grouped by file,

   enter to jump, `r` to replace current file / `a` to replace all (plan-c/d).

3. **Theme self-contained coloring** (R13): View and confirmation prompts are colored on the component side via `theme.attach` /

   `theme.active()`, L3 does not touch `.styles.*`.

4. **One shared operation logic**: vsc / vim bind the same action; the confirmation loop goes through the shared

   PromptBar, behaving consistently across both keymaps.

### Non-Goals

- No search-result syntax highlighting (only match-fragment highlighting);

- No unified project-level undo for replacement (disk replacement has no undo, see risk R3);

- Do not make vim **insert mode** respond to ctrl+h (normal mode is sufficient, see

  plan-d §Fact F11 static argumentation);

- Do not change existing `:s` semantics, do not add Protocol / EventBus / string event names (R2/§4).

## 2. Alternative Options and Rejection Rationale

| # | Topic | Selected | Rejected and rationale |
|---|---|---|---|
| D1 | Confirmation loop carrier | Add optional `on_key` single-key callback to `PromptBar.activate` (returns True = consumed), semantics handled in PromptFlows | keymap pending state: both vim/vsc state machines would need new branches, contradicting "one shared operation logic"; display can only go through the message line, no progress |
| D2 | Confirmation loop termination criterion | Fixed processed count: on entering loop record `total = len(matches)`, each step `done += 1`, **check `done >= total` before advancing** | Detect wrap-around to start: inside `replace_current`, `update()` recomputes ([search.py:131](../../yate/editor_core/search.py#L131)), `matches` rebuilt, `index = -1`, the start match object becomes invalid. Fixed count mathematically guarantees termination within `total` steps |
| D2b | Semantics of `a` (all) | `replace_all` entire buffer (including previously skipped matches), message explicitly shows the total | Replace only the remainder: flow side must self-maintain a match sublist and handle recompute drift, complexity exceeds the minimal set |
| D3 | View location | New file `yate/editor_view/find_replace.py` | Reuse modals.py: `_OverlayScreen` is a simple display base class; stuffing in input + options + results + worker violates single responsibility, and pushes modals.py toward the 800-line threshold |
| D4 | Engine location | New L0 `yate/editor_core/project_search.py` pure-function API (caller passes line sets / file contents, engine does not touch IO); sink `SearchEngine._compile` into shared `compile_query` with a thin delegation | Put in services: match/replace is a pure text algorithm (established layering of editor_core); putting it in services would force lateral dependencies or duplicate compile semantics (source of behavior drift) |
| D4b | regex semantics of `replace_lines` | Per-match concatenation algorithm (for each match text do `pattern.sub(replacement, text)` then concatenate) | Direct `pattern.sub(replacement, line)` whole-line replace: the backreference semantics of `SearchEngine.replace_all` is **relative to a single match text** ([search.py:158](../../yate/editor_core/search.py#L158)), whole-line sub behaves inconsistently under patterns with empty matches (e.g. `a*`) |
| D5 | Project-replace orchestration entry | `OverlayFlows.open_project_replace()` (construct Screen + `self.push`) | Independent `FindReplaceFlows`: A18 integration checklist of six steps all must be done, but the new flow has no independent state (construct + push is the existing OverlayFlows pattern), pure ceremony cost |
| D6 | Replacement persistence strategy | `session.is_open(path)` hit → in-memory buffer (temporary SearchEngine `update + replace_all`, preserve dirty/undo); not opened → disk read-modify-write | All disk writes: bypass undo, dirty the in-memory copy of already-open document (divergence), trigger external-change reload |
| D7 | Search worker | Screen's own `run_worker(partial(...), group=..., exclusive=True, exit_on_error=False)` (palette paradigm, [palette.py:404-409](../../yate/editor_view/palette.py#L404-L409)) | Inject SpawnFn: Screen lifecycle is naturally bound to the worker, injection only adds a constructor parameter |

## 3. Sub-Plan Index and Wave Table

| Wave | Sub-plan | Exclusively changed files | Dependencies |
|---|---|---|---|
| wave-1 | [plan-a](find-replace-complete-engine-plan-a.md) engine layer | `yate/editor_core/project_search.py` (new), `yate/editor_core/search.py` | — |
| wave-2 | [plan-b](find-replace-complete-confirm-replace-plan-b.md) confirm-each replacement | `yate/flows/prompt_flows.py`, `yate/editor_view/commandline.py`, `tests/test_app_find.py` | — (b and a have no data dependency, scheduler may run in parallel with a at discretion) |
| wave-2 | [plan-c](find-replace-complete-find-view-plan-c.md) Find & Replace View | `yate/editor_view/find_replace.py` (new), `yate/resources/find-replace-screen.tcss` (new), `tests/test_app_find_replace.py` (new) | a (`search_files` / `replace_lines` API) |
| wave-3 | [plan-d](find-replace-complete-wiring-plan-d.md) wiring | `yate/flows/overlay_flows.py`, `yate/editor.py`, `yate/actions.py`, `yate/commands.py`, `yate/keymaps/vsc.py`, `yate/keymaps/vim.py`, `tests/test_architecture.py` | c (FindReplaceScreen constructor signature) |
| wave-4 | [plan-e](find-replace-complete-tests-plan-e.md) integration tests | `tests/test_app_find_replace.py` (append), `tests/test_app_find.py` (if patches needed) | all of a–d |
| wave-5 | [plan-f](find-replace-complete-docs-plan-f.md) docs | `yate/resources/manual.en.md`, `yate/resources/manual.zh.md` | d (keybindings finalized) |

> Exclusive test-file split (ensure b∥c files do not overlap within wave-2): b's pilot cases go into

> existing `tests/test_app_find.py`; c's pilot cases go into new

> `tests/test_app_find_replace.py`; e only appends and runs full regression.

> Wave scheduling follows `subagent-workflow`: 2~3 per batch in the same wave run in parallel, next wave proceeds only when the previous wave's acceptance command exits with code 0.

### Dependency Graph

```mermaid

flowchart LR

    A["plan-a<br/>project_search engine<br/>(editor_core)"] --> C["plan-c<br/>FindReplaceScreen<br/>(editor_view + tcss)"]

    B["plan-b<br/>confirm-replace loop<br/>(prompt_flows + commandline)"] --> D["plan-d<br/>wiring<br/>(overlay_flows + editor +<br/>actions + keymaps)"]

    A --> D

    C --> D

    B --> E["plan-e<br/>integration tests"]

    C --> E

    D --> E

    E --> F["plan-f<br/>bilingual manual"]

    D --> F

    style A fill:#bbdefb,color:#0d47a1

    style B fill:#bbdefb,color:#0d47a1

    style C fill:#c8e6c9,color:#1a5e20

    style D fill:#fff3e0,color:#e65100

    style E fill:#f8bbd0,color:#880e4f

    style F fill:#e1bee7,color:#4a148c

```

## 4. Architecture Boundary Impact (R clauses cross-reference, aggregated across all waves)

| Clause | Impact | Handling |
|---|---|---|
| R2 | No new Protocol | All concrete objects / `Callable` / PEP 695 `type` alias |
| R6 | No TYPE_CHECKING | New code `from __future__ import annotations` + full annotations |
| R9 | FindReplaceScreen is a ModalScreen, self-contained `DEFAULT_CSS` (`load_tcss`), id not in shell app.tcss | Not triggered; screen-internal ids (`#fr-find` etc.) do not conflict with shell |
| R10 | Screen-internal up/down/enter/r/a/escape, confirm single-key consumed at this layer then `stop + prevent_default`, unrecognized keys fall-through | Design constraint + pilot cases anchor (plan-b / plan-c / plan-e) |
| R11 | overlay_flows.py newly imports `yate.editor_view.find_replace` | **`UI_FROZEN_FILES["flows/overlay_flows.py"]` is a precise module set, must explicitly append the set element** (one of plan-d's changed files) |
| R12 | New module logging `log = tracing.get_logger(__name__)`, lazy % formatting | Guards #14/#15 auto-cover |
| R13 | FindReplaceScreen self-draws via `theme.attach`; PromptFlows does not touch `.styles.*` | Guard #20 unaffected |
| §3.7 | New-file line budget: project_search ≤ 250, find_replace ≤ 500, prompt_flows increment ≤ 120 (currently 145 lines), commandline.py increment ≤ 30 | All below 800, no exemption |
| §3.5 | `project_search` not in `editor_core/__init__.py` package root (not a plugin public API surface) | Package root stays lazy |
| §6 #29 | Absolute intra-package import (`from yate.editor_core import project_search`) | No relative-import guard covers |
| Naming guard | New identifiers `compile_query` / `LineMatch` / `FileMatch` / `FindReplaceScreen` / `open_project_replace` / `reveal_match` | No `*Feature/*Host/*Ops/*Delegate/*Controller`; flow orchestration is OverlayFlows verb method |

## 5. Master Risk List and Rollback Path

| # | Risk | Mitigation | Rollback |
|---|---|---|---|
| R1 | Terminal ambiguity between ctrl+h and backspace (`\x08` double meaning) | Verified keymaps/base.py `parse_key("<ctrl-h>")` and keyproto `event_to_raw` both consistently produce `chr(8)`; pilot cases anchor the runtime path | Remove the binding line from both tables (single-line rollback; action stays, reachable from command palette) |
| R2 | Confirmation loop infinite-loops when replacement text self-matches | D2 fixed count **check before advance** + self-match start always `< cursor` (cursor stops at end of replacement text) skipped by `_nearest_index` forward branch; plan-a engine test anchors | Restore `_do_replace` to direct `replace_all` (single-method revert) |
| R3 | Disk replacement has no undo, write failure interrupts | Only unopened files go to disk; `replace_lines` skips write when unchanged; OSError counted and reported without interrupting; disclosed to user (non-goals column) | Re-run `a` converges idempotently (text no longer matches after replacement) |
| R4 | Large workspace freezes UI / result explosion | Worker thread + exclusive group + `max_matches=2000` / `max_file_bytes=2MB` caps + 0.3s debounce (`call_later`, §4 convention) | One-line constant adjustment |
| R5 | New Screen exceeds 800 lines | Line budget ≤500 written into plan-c | Split result rendering into `find_replace_render.py` (standby, not enabled) |
| R6 | `_compile` sink behavior drift | Thin delegation + plan-a four-option-combination equivalence test | Restore `_compile` original implementation (self-contained 10 lines), project_search keeps local copy and notes deviation |
| R7 | UI_FROZEN_FILES missing registration → architecture test red | plan-d explicitly lists the registration step | No rollback needed, registering fixes it |
| R8 | `Input.Changed` vs key-sequence race in confirm state | flow's `on_key` hook does `stop + prevent_default` for y/n/a/q/escape/ctrl+c/enter and printable keys; Input produces no Changed; plan-b test anchors | None |

## 6. Investigation Facts List (verified, `file:line`)

| # | Fact | Location |
|---|---|---|
| F1 | `SearchEngine.replace_current`: replace active match → `update` recompute → bool; guard read_only | [search.py:115-132](../../yate/editor_core/search.py#L115-L132) |
| F2 | `replace_all`: guard → update → snapshot → batch per line (regex sub on **single match text**) → cursor clamp → `commit(before, "step")` → recompute | [search.py:134-174](../../yate/editor_core/search.py#L134-L174) |
| F3 | `_compile` is the only query→`re.Pattern` compile point (L41-51); `update` skips `start == end` empty match (L63) | [search.py:41-67](../../yate/editor_core/search.py#L41-L67) |
| F4 | `_nearest_index` forward picks `>= (row, col)`, else **wrap to 0**; `next` first call nearest, thereafter `(index ± 1) % len` | [search.py:71-105](../../yate/editor_core/search.py#L71-L105) |
| F5 | `PromptFlows._do_replace` does direct `replace_all` after two-step prompt; constructor injects session/panes/prompt/message/readonly_notice/refresh | [prompt_flows.py:94-103](../../yate/flows/prompt_flows.py#L94-L103) |
| F6 | `CommandInput.on_key` (L153-188): escape/ctrl+c → cancel; tab → complete; up/down → history; rest goes to Input | [commandline.py:153-188](../../yate/editor_view/commandline.py#L153-L188) |
| F7 | `PREFIXES` (L36-50) has no replace_confirm; `activate(mode, *, initial, placeholder, on_submit, on_changed, refocus) -> bool` with `is_mounted` guard (L267-305); `_show_message` clears `_on_submit`/`_on_changed` and hides input (L317-326) — **confirm loop progress can only go through `input.placeholder`, cannot use `write()`** | [commandline.py](../../yate/editor_view/commandline.py) |
| F8 | vsc search group L97-100: `_k("<ctrl-f>", "find", ...)` form, no ctrl+h | [vsc.py:97-100](../../yate/keymaps/vsc.py#L97-L100) |
| F9 | vim CMD group L178-190: `KeyBinding(parse_key("<f4>"), "replace", ..., CMD)`, no ctrl+h; `CMD = "Vim: command"` (L80) | [vim.py:178-190](../../yate/keymaps/vim.py#L178-L190) |
| F10 | `parse_key("<ctrl-h>")` = `"\x08"` (C0 mapping); keyproto-driven `event_to_raw` also produces `chr(8)` for ctrl+h — both sides consistent | keymaps/base.py `parse_key`, keyproto/legacy.py |
| F11 | **vim ctrl+h effective path (statically provable)**: `"\x08"` is not in `\x1f` branch nor `_FUNCTION_KEYS` (only F1-F12, L71) → `_handle_normal` (L452) → built-in normal branches all miss → falls to `_extension_binding` (L693); it scans the full `_index` and only excludes literal `category != "general"` (L231-244) — built-in table CMD class `"Vim: command"` ≠ `"general"` → hits dispatch | [vim.py](../../yate/keymaps/vim.py) |
| F12 | `OverlayFlows.__init__` 16 params, no `session` (L38-74); `push` first `prompt.idle()` clears stale message (L76-89); `_build_pane_stack` construction at [editor.py:239-256](../../yate/editor.py#L239-L256), `open_path=ed.document_flows.open_path_later` (L251) | [overlay_flows.py](../../yate/flows/overlay_flows.py) |
| F13 | `UI_FROZEN_FILES["flows/overlay_flows.py"]` is a **precise module set**, newly added editor_view import must explicitly append an element | tests/test_architecture.py |
| F14 | `Workspace.walk_files(limit=5000)` / `is_text_file` (suffix + byte sniffing) ready-made | services/workspace.py |
| F15 | PaletteScreen paradigm: `DEFAULT_CSS = load_tcss(...)`, `theme.attach` self-contained, `run_worker(partial(...), group, exclusive=True, exit_on_error=False)`, inside worker `asyncio.to_thread` | [palette.py](../../yate/editor_view/palette.py) |
| F16 | `session.is_open(path) -> Document | None` (L85), `search = SearchEngine()` (L54), `docs` (L52) | [session.py](../../yate/session.py) |
| F17 | `editor_core/__init__.py` is a re-export surface with exception notes; `project_search` not in package root | editor_core/__init__.py |
| F18 | CHANGELOG.md header "Generated by tools.changelog — do not edit by hand" (L3), **has Unreleased section (L6) but cannot be hand-edited** — collected by tool from conventional commit messages | [CHANGELOG.md](../../CHANGELOG.md) |
| F19 | Architecture guards auto-scan all `.py` under `yate/` (size / naming / logging / R12 etc.), new files are guarded with zero registration | tests/test_architecture.py |
| F20 | actions search group L196-204, `reg(name, lambda ctx: editor.<flows>..., desc)` convention | [actions.py:196-204](../../yate/actions.py#L196-L204) |
| F21 | editor.py already has `message` (L547) / `refresh_ui` (L559) / `readonly_notice` (L750); **no** ready-made open+reveal combo method (prompt_flows.goto_line L128-144's `set_cursor + view.reveal_cursor()` is the nearest reference) | [editor.py](../../yate/editor.py) |
| F22 | registries query API is `ActionRegistry.get(name)` (L53), not `lookup` | [registries.py:53](../../yate/registries.py#L53) |
| F23 | pilot test paradigm: `asyncio.run(scenario())` + `YateApp(keymap="vim")` + `app.run_test(size=(100, 30))` + `pilot.press/pause`; conftest provides `message_text` / `wait_until` | [test_app_find.py](../../../tests/test_app_find.py) |

## 7. Deviations from the Task Description Investigation List (4 items)

1. **F11**: vim ctrl+h is not a "bet to be verified by scheduling a pilot" — `_extension_binding`

   only excludes literal `"general"`, the built-in table category `"Vim: command"` is unaffected,

   statically provable to take effect; pilot case retained as regression anchor.

2. **F13**: `UI_FROZEN_FILES` is a precise module set; the claim "overlay_flows is already in

   the whitelist" does not hold — must append the set element (plan-d explicitly lists it).

3. **F18**: CHANGELOG has an Unreleased section but its header explicitly forbids hand-editing; plan-f does not change

   CHANGELOG, instead relies on conventional commit (`feat(search): ...`) collected by

   `tools.changelog`.

4. **plan-d file list**: adding `session` param to `OverlayFlows.__init__` necessarily affects

   the construction site in editor.py (F12), so plan-d's exclusive list must include `yate/editor.py`

   (including the new `reveal_match` method, F21).

## 8. Manual Verification Checklist (non-automatable parts, run at wrap-up)

1. Real terminal press ctrl+h: View opens, theme color follows current theme (reopen after `:theme` switch follows).

2. vim mode insert state press ctrl+h: View does not open (declared in non-goals column).

3. Integrated terminal focused press ctrl+h: belongs to terminal panel (TOGGLE_KEYS semantics unchanged).

4. `.gitignore` deep files do not appear in project search (`walk_files` ignore rules).

## 9. Execution Result Backfill (2026-10-16 closed loop)

### Waves and Commits

| Wave | Commit | Result |
|---|---|---|
| Plan | `c326922` | 7-file sub-plan persisted |
| wave-1 plan-a | `b875128` | project_search.py (182 lines) + `_compile` sink; 14 engine cases + 2 delegation anchors |
| wave-1 plan-b | `ad237e5` | Confirmation loop (key_hook public-field naming; planned skeleton `_on_key` triggered pyright `reportPrivateUsage`); 10 pilot cases; main agent added focus regression (`_end_confirm` explicit `focus_editor`, otherwise hidden Input swallows F5) |
| wave-2 plan-c | `f80e54a` | FindReplaceScreen (463 lines) + tcss + 12 cases; live test found `open_path_later` async open vs reveal race (handed to plan-d) |
| wave-3 plan-d | `bc690ba` | Wiring + `reveal_match` (sync open + leaf view-state writeback, empirically anchored by timing-ordered case); UI_FROZEN registration; chained registration of `test_changelog_view` construction point and `test_action_table` FORWARDED_HOOKS |
| Gate fix | `0030e80` | Cleared 5 pre-existing pyright issues: drift guard switched to public `update()` API, `Pilot[None]`, literal `split` narrowing widened via `[*...]` |
| wave-4 plan-e | `30a3f30` | 6 cross-wave integration cases (readonly case duplicated with plan-c so skipped; enter assertion defined per product behavior as match **start**, consistent with Vim convention) |
| wave-5 plan-f | `de5774d` | Bilingual manual paired update (keymap table ×2 + §7.1); F4 line description synced fix |
| Review fix | `2f2c652` / `3d2f2f6` | See §10 |

### Gate Final State (measured)

- `python -m pyright yate/ tests/ tools/` → **0 errors** (exit code 0);

- `python -m pytest tests/ -q` → all green (exit code 0; `test_screensaver` one unrelated

  pre-existing flake, rerun all green);

- `python -m pytest tests/test_architecture.py -q` → 31 passed;

- New tests total: engine 16 + confirm 10 + screen 27 (including wiring and integration).

### §8 Manual Checklist Execution

This sandbox is headless; the 4 real-terminal verifications were **not executed**, left for post-merge manual verification (checklist unchanged).

## 10. PR Pre-Review and Fixes (closed-loop record)

- Record: [`.trae/reviews/2026-10-16-find-replace.md`](../reviews/2026-10-16-find-replace.md);

  Fix plan: [`find-replace-complete-review-fixes-plan.md`](../documents/find-replace-complete-review-fixes-plan.md).

- Round 1: 2 MAJOR (disk replace `splitlines` breaks EOL / `\u2028` fidelity; non-atomic `write_text`)

  - 2 MINOR deferred (hit file second read, empty replacement string blocked by guard — the latter is a plan-c approved decision).

- Fix: `split("\n")` byte-level round-trip + `Document.save` convention atomic write (temp file +

  `copystat` + `utime` + `os.replace`) + 2 regression cases (`2f2c652`);

  round-2 re-review further fixed `mkstemp` not under guard for the batch-interrupt gap (`3d2f2f6`).

- Round 2 conclusion: **no outstanding issue** (2 MINOR registered as follow-up, not blocking merge).

- Follow-up fix (2026-10-16 second batch): `FileMatch.hit_lines` carries hit-line text along with scan,

  `_scan` avoids second read; empty-replace guard removed (overturns plan-c

  §4.2.12), "delete all matches" reachable (fix plan §6, registered in review record).
