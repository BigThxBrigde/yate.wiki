# screen-none-narrow-plan

> Status: Approved (user explicitly instructed "create a new branch and worktree to execute"; this document is the execution basis) |

> Branch: `ref/screen-none-narrow` (based on `fix/scrollbar-style-unify` @ `2c545d4`) |

> worktree: `../yate-screen-none-narrow`

> Execution note: `plan-architect-designer` spawn failed (the defined model `qwen-3.7-plus` was not registered at runtime,

> `Model "qwen-3.7-plus" not found`; the task tool has no parameter to specify a model when spawning, so the fallback rule

> in `task-orchestration.md` §1.3.5 ("specify model when spawning") cannot be applied in this runtime). Per §3 fallback, the

> main agent designed it personally and labels the fact as such.

## I. Goals and Non-Goals

**Goals**

1. Narrow all `Screen[object]` / `Screen[Any]` in yate's own type annotations to `Screen[None]`

   (all of yate's overlay screens are `ModalScreen[None]`; the type surface should faithfully reflect the domain fact);

2. Incidently remove the now-unnecessary `typing.Any` imports and `# noqa: Any` comments;

3. Add an AST guard to prevent regression (same shape as the existing `test_app_annotations_are_precise`).

**Non-Goals**

- Do not change Textual's upstream types (`App.screen -> Screen[object]` is a third-party declaration; can only `cast` at its boundary, see python-coding-style §4.4: cast preferred over ignore);

- Do not change `SpawnFn = Callable[..., Worker[object]]` (Worker result type is unrelated to Screen, out of scope);

- Do not change the `push_screen: Callable[..., object]` injection annotation (no `Screen[...]` subscript, not part of this narrowing surface);

- Zero behavioral change (`cast` only affects type checking and is a no-op at runtime).

## II. Investigation and Evidence (file:line-level facts, re-verified in the new worktree)

### Upstream types (immutable; the only legitimate boundary for cast)

- `App.screen` property is declared as `-> Screen[object]`

  (`.venv\Lib\site-packages\textual\app.py:1627`);

- `App.push_screen` is a generic overload: `screen: Screen[ScreenResultType]` +

  `callback: ScreenResultCallbackType[ScreenResultType]`

  (`app.py:2876-2902`) — when passing `Screen[None]`, the type parameter is inferred as `None`, so types are compatible.

### yate's own occurrences (full-repo `Screen\[` scan completed, no omissions)

| # | Location | Current state | Disposition |
|---|---|---|---|
| 1 | `yate/editor.py:534-536` | `def current_screen(self) -> Screen[object]: return self.app.screen` | Change return type to `Screen[None]`; at the implementation `cast` the upstream wide type (only legitimate boundary, with an English-rationale comment); need to add `cast` import |
| 2 | `yate/flows/overlay_flows.py:44` | `current_screen: Callable[[], Screen[object]]` | Change to `Callable[[], Screen[None]]` |
| 3 | `yate/flows/overlay_flows.py:84-88` | `push(..., screen: Screen[Any], callback: Callable[[Any], None] \| None = None)  # noqa: Any` | Change to `screen: Screen[None]`, `callback: Callable[[None], object] \| None`; remove `# noqa: Any`; the `Any` import (`overlay_flows.py:15`) is removed accordingly |
| 4 | `yate/flows/__init__.py:36` | `type OverlayPusher = Callable[[Screen[Any]], None]  # noqa: Any` | Change to `Callable[[Screen[None]], None]`; remove noqa and `Any` import (`flows/__init__.py:21`, no other usage remains in file); add a comment "every yate overlay is ModalScreen[None]" |
| 5 | `tests/test_changelog_view.py:68` | `current_screen=lambda: app.screen` | Change to `lambda: cast(Screen[None], app.screen)`; `cast` already imported at `test_changelog_view.py:12`, need to add `from textual.screen import Screen` |

### Compatibility verification

- `current_screen` consumers only do isinstance checks (`overlay_flows.py:119/143/231`:

  MarkdownDocScreen / DiffScreen / ScreensaverScreen); narrowing has zero behavioral impact;

- `OverlayPusher` consumers `shell_flows.py` / `lsp_sync.py` only push

  `OutputScreen` (`ModalScreen[None]`), compatible;

- The 7 call sites of `overlay_flows.push` (same file `:102/:111/:121/:126/:131/:176/:192/:249`)

  all pass `ModalScreen[None]` and none pass a callback, compatible;

- Injection point `editor.py:241` (`current_screen=ed.current_screen`) is narrowed on both sides, compatible;

- `tests/test_changelog_view.py:68`'s lambda is the only test-surface injection point.

## III. Alternatives and Rejection Rationale

**Option A (adopted): narrow own annotations + `cast` at upstream boundary**

As in the §II table. The type surface is faithful, `Any` is eliminated, and cast only appears at the third-party wide-type boundary with a comment.

**Option B (rejected): keep `Screen[object]`, narrow per call site via isinstance**

Shifts the narrowing burden onto every consumer; the semantics of `current_screen` ("current overlay screen") are distorted at the type level;

the user explicitly required narrowing. Rejected.

**Option C (rejected): replace `cast` with `# type: ignore` / pyright ignore**

python-coding-style §4.2 / §4.4 explicitly forbids ignore and requires cast. Rejected.

## IV. Step-by-Step Implementation

### Step 1: Narrow annotations across four files

- **Input**: 5 locations in the §II table (4 source files + 1 test file)

- **Output**: pyright reports zero wide types for `Screen`-related annotations; zero runtime change;

- **Acceptance commands**:

  ```powershell

d:\Programming\yate-screen-none-narrow\.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

  d:\Programming\yate-screen-none-narrow\.venv\Scripts\python.exe -m pytest tests/test_changelog_view.py tests/test_architecture.py -q --cov-fail-under=0

  ```

### Step 2: Add AST guard test case

- **Input**: `tests/test_architecture.py` (following the AST scanning pattern of the existing `test_app_annotations_are_precise`)

- **Change**: Add `test_screen_annotations_are_precise` — AST scans all `AnnAssign` / parameter and return annotations in `yate/**`, forbidding the subscript forms `Screen[object]` and `Screen[Any]`

  (`Screen[None]` is the only precise form; negative drill: re-insert one violation, confirm the guard catches it, then revert);

- **Output**: regression guard;

- **Acceptance command**:

  ```powershell

  d:\Programming\yate-screen-none-narrow\.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q --cov-fail-under=0

```

### Step 3: Full gate (run by the main agent personally)

```powershell

d:\Programming\yate-screen-none-narrow\.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

d:\Programming\yate-screen-none-narrow\.venv\Scripts\python.exe -m pytest tests/ -q --cov-fail-under=75

```

- **Output**: exit code 0; backfill this document; commit step by step (`ref(flows)` / `test(architecture)` / `docs(plans)`).

## V. Risk List and Rollback

| Risk | Probability | Mitigation |
|---|---|---|
| Textual may push an internal screen (not `Screen[None]`) at runtime, making the cast semantically inaccurate | Low | cast only affects static checking; yate never triggers Textual's built-in screens; the guard comment and cast-site comment already state the premise |
| Textual upgrade reloads the return type of `App.screen` | Low | cast-site comment states the premise; the upgrade review process (precedent at `keyproto/textual_internals.py`) will catch it |
| Generic `push_screen` incompatible with `Callable[[None], object]` callback | Low | all call sites pass no callback; the `_push_screen` injection annotation is `Callable[..., object]` (wide accept), verified against pyright in practice |

**Rollback path**: single commit revert; no data/config migration.

## VI. Execution Log (backfilled)

- [x] Step 1: implement + accept

  - `yate/editor.py`: add `from typing import cast`; `current_screen` return type

    `Screen[object]` → `Screen[None]` (:535), at implementation `cast("Screen[None]", self.app.screen)` (:540),

    with an English comment stating "yate pushes screens that are all `ModalScreen[None]`; the upstream declaration of `App.screen` is

    `Screen[object]`, so assert here at this third-party boundary (cast preferred over ignore)".

  - `yate/flows/overlay_flows.py`: remove `from typing import Any` (originally :15);

    `current_screen` injection annotation → `Callable[[], Screen[None]]` (:43);

    `push` signature → `screen: Screen[None]` / `callback: Callable[[None], object] | None = None`

    and remove `# noqa: Any` (:83-87).

  - `yate/flows/__init__.py`: remove `from typing import Any` (originally :21);

    `OverlayPusher` → `Callable[[Screen[None]], None]` and remove `# noqa: Any`,

    add comment "every yate overlay is a `ModalScreen[None]`" (:34-37).

  - `tests/test_changelog_view.py`: add `from textual.screen import Screen` (:16);

    injection point `current_screen=lambda: cast(Screen[None], app.screen)` (:70).

  - Acceptance in practice:

    - `python -m pyright yate/ tests/ tools/` → exit code 0, `0 errors, 0 warnings, 0 informations`;

    - `python -m pytest tests/test_changelog_view.py tests/test_architecture.py -q --cov-fail-under=0`

      → exit code 0, 46 passed.

- [x] Step 2: guard test + negative drill

  - `tests/test_architecture.py` adds `_stringified_imprecise_screen` /

    `_imprecise_screen_annotations` / `test_screen_annotations_are_precise`

    (following the AST scanning of `_imprecise_app_annotations` / `test_app_annotations_are_precise`:

    `Subscript` `Screen` name/attribute + `AnnAssign` + `ast.arg` + function `returns` positions,

    and covering stringified forward references; only `Screen[None]` allowed).

  - Negative drill: temporarily revert `yate/flows/overlay_flows.py:43` to

    `Callable[[], Screen[object]]` → guard test FAILED,

    `AssertionError: (WindowsPath('.../yate/flows/overlay_flows.py'), [43])`; then reverted.

  - Acceptance in practice: `python -m pytest tests/test_architecture.py -q --cov-fail-under=0`

    → 1 failed before revert (expected drill), exit code 0 after revert, 36 passed.

- [x] Step 3: full gate (pyright / pytest exit code)

  - `python -m pyright yate/ tests/ tools/` → exit code 0, `0 errors, 0 warnings, 0 informations`;

  - `python -m pytest tests/ -q --cov-fail-under=75` → exit code 0 (ran in background + exit code persisted

    to `.full_pytest.exit` confirmed as `EXIT=0`, log ran to `[100%]` with no F/E markers;

    this suite is extremely slow on this machine, on the order of ~75 minutes, with multiple mid-run cases showing no progress for a long time but `UserModeTime`

    kept growing, not a deadlock).

  - Note: not rerunning the full suite just to capture the summary line (the first run already gave authoritative exit code 0);

    pass count / coverage percentage not obtained (`-q` summary not persisted); if exact numbers are needed, the main agent reruns at wrap-up or reads `coverage.xml`.

- [x] Commit log (no git commit executed per instruction; to be handled uniformly by the main agent at wrap-up: `ref(flows)` /

  `test(architecture)` / `docs(plans)`)

- [x] [Review] `code-review-expert` review — **PASS (no blocker / major / minor)**.

  Reviewer in practice: pyright full repo 0 diagnostics exit 0; `pytest test_architecture + test_changelog_view`

  → 47 passed exit 0; smoke `python -m tools.smoke_test run` → **112/112 scenarios,

  1354/1354 checks, exit 0**; guard negative effectiveness additionally verified via in-memory AST simulation (all 6 violation shapes hit,

  `Screen[None]` and docstring zero false positives). The review skills (python-code-review / TRAE-code-review)

  were not registered in this runtime; completed per the role definition's built-in 7-dimension framework with self-critique, labeled as such.

- [x] [Wrap-up] Main agent independent review (not citing member self-reported numbers) — pyright full repo **0 errors, exit 0**;

  full `pytest tests/ -q --cov-fail-under=75` **passed once exit 0** (no timing flakiness this run;

  the ~75 minutes in the member sandbox is due to that environment being slow, not a code issue).

- [x] Commit log — main agent committed in three commits (commit only, no push).
