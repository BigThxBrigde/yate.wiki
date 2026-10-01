# app-capability-injection-plan (Eliminating App[Any]/App[object] and `self.app` in Flow Modules)

Source: gitee issue `IKJB0Q` (ENH - Eliminate App[object], App[Any], and the chaos of `self.app` across modules; consider refactoring).

Two rounds of issue comments have converged on the final design — **Semantic Capability Injection**:

`App[None]` precision + verbs injected as bound methods + queries surfaced as `Callable` + AST guards.

This plan is written to disk per plan-before-execute; execution branch `ref/app-capability-injection`.

## 〇. Point-by-Point Comparison with Issue Comment note_51414622 (Final Recommendation)

That comment's §5.5 gives a Stage 0-5 rollout path; this plan maps onto it as follows:

| Comment Stage | Content | Landing Point in This Plan |
|---|---|---|
| Stage 0 | Plan document written to disk and approved | This document (`.trae/documents/app-capability-injection-plan.md`) |
| Stage 1 | 7 sites `App[Any]/App[object]` → `App[None]` | §5 Stage 1 (verbatim identical) |
| Stage 2 | `has_modal_screen` unified across three sites, surfaced to Editor | §5 Stage 2, CompletionFlows row: delete `_modal`, inject `has_modal_screen: Callable[[], bool]` (wired to `ed.has_modal_screen`); window_flows already accepted that Callable, Editor is the sole owner |
| Stage 3 | Module-by-module capability-ization, **one commit per module**, order document_flows → shell_flows → lsp_sync → completion → window_flows → overlays | §5 Stage 2's 6-module table; execution strictly follows that order with an independent commit per module (this plan's Stage 2 is the comment's Stage 3) |
| Stage 4 | Decision point: Editor keeps `App[None]` (default) or full slicing | Adopted the default: Editor remains the sole holder of `App[None]` (declared in §1 Non-Goals + §4 architecture diagram; the ADR is recorded in this document, no separate doc needed) |
| Stage 5 | 2 new guards + `architecture-boundaries.md` §4 interaction table / §6 + `overview.md` sync + CHANGELOG | §5 Stage 3 (guards and doc sync), Stage 4 (gates and wrap-up) |
| Guard 3 (marked "optional" in the comment) | Whitelist for `self.app.<attr>` inside Editor | **Not done this round**: the comment explicitly marks it optional, and Guard 2 (L3, ban `self.app` except in editor.py) already makes Editor the only writable point; the remaining marginal benefit of a whitelist is just "new out-of-position API surface inside Editor"; enable it later if Editor's `self.app` usage expands |
| Verification commands | pyright strict 0 diagnostics / `pytest tests/ -q` all green / smoke `--fail-only` | §5 Stage 4 + §7 verification command summary (consistent) |

The comment's §5.1 factual basis (run_worker 12 sites, screen stack 7 sites, focused 5 sites, theme bridge/exit 4 sites)

matches §2 research fact list #2/#3; design rules D1-D4 land in Stage 2 (D1/D2/D3)

and Stage 3 (D4) respectively.

## 一. Goals and Non-Goals

### Goals

1. Eliminate `App[Any]` / `App[object]` annotations repo-wide: 7 injection sites aligned with `YateApp(App[None])`.

2. The 6 L3 flow classes stop holding an `app` handle entirely (`self.app` disappears): verbs are received as **bound methods**

   (`spawn` etc.; pyright derives the full signature automatically from the Textual definition at the wiring site, zero mirroring tax),

   state queries are received as **semantic `Callable`** (provided by Editor — the state owner — reusing the existing

   `has_modal_screen` / `push_overlay` injection pattern, zero new types, zero Protocols, zero rule reversals).

3. `Editor` becomes L3's sole `App[None]` holder and capability distribution point.

4. Guards solidified: 2 new architecture tests (ban `App[Any]`/`App[object]`; ban `self.app` in L3 except in `editor.py`),

   architecture tests 20 → 22.

5. Rules and docs synced: `architecture-boundaries.md` (§4 interaction table + §6 guard list),

   the layering master outline `overview.md`, and CHANGELOG.

### Non-Goals

- Leave `Editor`'s own `self.app` usages untouched (screen stack / focused / theme bridge / run_worker / exit —

  Editor is by design the sole holding point).

- No Plan B (scoped Protocol), no capability push-down to L1 (see rejected alternatives).

- No runtime behavior changes; no new `*Ui` packaging records (measured parameter delta is at most +2, below

  `window_flows`' existing 12-parameter precedent).

- Do not touch `editor_view/*` (L2 has zero `self.app` usage, already covered by R3).

## 二. Research Fact List (All Verified by Measurement)

| # | Fact | Location |
|---|---|---|
| 1 | `YateApp(App[None])`, the real type is precise | `yate/app.py:79` |
| 2 | 7 injection sites: `App[Any]`×4 (editor/overlays/lsp_sync/shell_flows) + `App[object]`×3 (completion/document_flows/window_flows) | `yate/editor.py:339`, `yate/completion.py:46`, `yate/document_flows.py:50`, `yate/overlays.py:37`, `yate/lsp_sync.py:33`, `yate/window_flows.py:46`, `yate/shell_flows.py:34` |
| 3 | `self.app` usages: 29 total — 10 in Editor itself (kept), 19 across 6 flow modules (eliminated) | grep measurement |
| 4 | `has_modal_screen` query duplicated in 3 places; window_flows already injects it as `Callable[[], bool]` (`ed.has_modal_screen` plain method passed directly) | `yate/editor.py:462`, `yate/completion.py:84-85`, `yate/editor.py:275` |
| 5 | `focused is explorer_tree` query duplicated in 2 places (one in Editor, two in window_flows) | `yate/editor.py:616`, `yate/window_flows.py:187,191` |
| 6 | lsp_sync's `prompt.idle() + app.push_screen` is semantically identical to `overlays.push` (self-evident from the comment "Same pre-clear as the editor's push_overlay") | `yate/lsp_sync.py:117-122` |
| 7 | shell_flows already accepts `push_overlay: Callable[[Screen[Any]], None]` (wired to `ed.overlays.push`) — precedent for bound-method/semantic injection | `yate/shell_flows.py:42`, `yate/editor.py:248` |
| 8 | Textual 8.2.8 signatures: `DOMNode.run_worker(...) -> Worker[ResultType]` (no overloads; params work/name/group/description/exit_on_error/start/exclusive/thread); `App.push_screen` has `TYPE_CHECKING` overloads returning `AwaitMount \| Future`; `pop_screen() -> AwaitComplete` | `.venv/Lib/site-packages/textual/dom.py:496`, `textual/app.py:2895,3096` |
| 9 | All constructor wiring is concentrated in `editor.py`'s `_build_widgets` / `_build_pane_stack` | `yate/editor.py:152-281` |
| 10 | Only 1 test constructs a flow class directly (OverlayFlows + `_FakeApp`); the rest go through `run_test` with a real App | `tests/test_changelog_view.py:63` |
| 11 | `app.py:152` is the repo's only `Editor(` construction site | grep measurement |
| 12 | No worktree for this task; master `919ec4d` | `git worktree list` |

## 三. Alternatives and Rejection Rationale

| Alternative | Content | Rejection/Adoption Rationale |
|---|---|---|
| God protocol v0 (`AppProtocol` with 88 members) | A single shared interface | **Rejected**: cause of death for v0; `app_features/` was already deleted, this would inevitably resurrect it |
| Narrow Protocol / scoped Protocol (Plan B) | Per-consumer protocol mirroring the framework surface | **Rejected (this round)**: none of the R2 entry conditions (second shell / large-scale FakeApp unit tests / breaking Textual change) currently hold; paying the mirroring tax buys nothing. Revisit with issue Plan B when a trigger condition appears |
| All callbacks | Everything via `Callable` | **Rejected**: long-signature mirroring tax for `run_worker`; capability slicing gets the same type-time contract for free via bound methods |
| Capability push-down to L1 (Plan D) | Split into scheduling/navigation/theme collaborators | **Rejected**: `run_worker`/screen stack are tightly bound to the App lifecycle; pushing down would create thin wrappers = retracing the `app_features/` path; the user explicitly rejected thin delegation |
| Annotations only, no structural change | 7 sites to `App[None]`, keep `self.app` | **Rejected (incomplete)**: only removes the "type hole"; the "semantic illusion" (parameter named app but actually a shell handle) remains; the issue's core demand is eliminating the chaos |
| **Capability slicing injection (adopted)** | Verbs = bound methods, queries = semantic Callable, Editor sole holding point | The final version converged on across two rounds of issue comments; zero new types, zero rule reversals, zero mirroring tax, and it incidentally removes the duplication of `has_modal_screen` ×3 and `explorer_focused` ×2 |

## 四. Target Architecture

```mermaid

flowchart TD

    subgraph L4["L4 外壳"]

        APP["YateApp(App[None])"]

    end

    subgraph L3["L3 调度"]

        ED["Editor<br/>唯一 App[None] 持有者 + 能力分发点"]

        F["*Flows × 6 + LspSync<br/>构造签名即契约，零 self.app"]

    end

    APP -->|"App[None] 精确注入"| ED

    ED -->|"动词: spawn=app.run_worker 等绑定方法<br/>(pyright 接线处自动推导, 零镜像税)"| F

    ED -->|"查询: has_modal_screen / explorer_focused /<br/>current_screen 语义 Callable"| F

    F -->|"push_overlay=overlays.push 复用"| F

```

## 五. Step-by-Step Implementation Plan

Each step gets its own commit and its own gate: `python -m pyright yate/ tests/ tools/` zero diagnostics +

`python -m pytest tests/ -q` all green (interpreter always `.venv\Scripts\python.exe`,

executed inside the worktree).

### Stage 1 — Precision-ize 7 Annotations to `App[None]` (Mechanical)

- Input: facts #1/#2.

- Changes: `yate/editor.py`, `yate/completion.py`, `yate/document_flows.py`,

  `yate/overlays.py`, `yate/lsp_sync.py`, `yate/window_flows.py`, `yate/shell_flows.py`

  — `App[Any]`/`App[object]` → `App[None]` (this step changes annotations only).

- Output: `App[Any]`/`App[object]` at 0 sites repo-wide.

- Acceptance: pyright + pytest all green.

### Stage 2 — Per-Module Capability Slicing (Wiring Only, No Logic Changes)

Constructor signature changes (`app` parameter removed, capabilities wired in per module; all wiring in `yate/editor.py`):

| Module | Removed | Injected Capabilities | Replaced self.app Usages |
|---|---|---|---|
| `document_flows.py` DocumentFlows | `app` | `spawn: Callable[..., Worker[object]]` | run_worker ×2 |
| `shell_flows.py` ShellFlows | `app` | `spawn` | run_worker ×2 |
| `lsp_sync.py` LspSync | `app`, plus the `prompt.idle()+push_screen` segment | `spawn` + `push_overlay: Callable[[Screen[Any]], None]]` (wired to `ed.overlays.push`, reusing the existing pattern; also deletes the `prompt.idle()` pre-clear duplicated by overlays.push) | run_worker ×2, push_screen ×1 |
| `completion.py` CompletionFlows | `app`, delete `_modal` property | `spawn` + `has_modal_screen: Callable[[], bool]` (wired to `ed.has_modal_screen`) | run_worker ×1, screen_stack ×1 |
| `window_flows.py` WindowFlows | `app` | `spawn` + `explorer_focused: Callable[[], bool]` | run_worker ×4, focused ×2 |
| `overlays.py` OverlayFlows | `app` | `push_screen: Callable[..., object]`, `pop_screen: Callable[[], object]`, `current_screen: Callable[[], Screen[Any]]` | push_screen ×1, pop_screen ×1, screen ×2 |

Editor-side additions (state owner surfaced, facts #4/#5):

```python

def explorer_focused(self) -> bool:

    """True while the explorer tree widget holds focus."""

    return self.app.focused is self.explorer_tree



def current_screen(self) -> Screen[Any]:

    """The screen currently on top of the shell's screen stack."""

    return self.app.screen

```

`editor.py`'s own `handle_key:616` switches to `self.explorer_focused()`; other Editor

`self.app` usages stay untouched. Wiring sites always use keyword arguments (`spawn=app.run_worker` etc.),

so the wiring line is itself the contract documentation.

- Output: 6 flow modules with 0 `self.app` sites, `App` import reduced to type surface only (`Worker`/`Screen`).

- Acceptance: pyright + pytest all green + `tools` smoke test (see Stage 4 gate).

- Test sync: `tests/test_changelog_view.py::_make_editor`'s OverlayFlows construction changes to

  pass `push_screen=app.push_screen` / `pop_screen=lambda: None` /

  `current_screen=lambda: app.screen` (`_FakeApp` no longer needs to be cast to App).

### Stage 3 — 2 Architecture Guards (20 → 22)

Added to `tests/test_architecture.py`:

1. `test_app_annotations_are_precise`: AST scan over `yate/**`, forbid

   `App[Any]` / `App[object]` subscripts (only `App[None]` allowed).

2. `test_flow_modules_hold_no_app_handle`: AST scan over top-level modules in `yate/*.py`

   (excluding `editor.py`), forbid `self.app` attribute chains.

Guard registry sync: add an "L3 needs shell capabilities" row to `architecture-boundaries.md` §4 interaction table

(verbs = bound-method injection / queries = Editor semantic Callable), add 2 case cross-references to §6;

add an execution record to `app-layering-refactoring-plans/overview.md`; sync `CHANGELOG.md` +

`CHANGELOG.zh.md` bilingually.

- Acceptance: `python -m pytest tests/test_architecture.py -q` → 22 passed;

  negative drill (temporarily restore one `App[Any]` / `self.app`, confirm the case catches it) then revert.

### Stage 4 — Full Gates + Wrap-Up

- `python -m pyright yate/ tests/ tools/` zero diagnostics

- `python -m pytest tests/ -q` all green

- Smoke: `tools` smoke entry (`--fail-only`) verifies UI behavior is unchanged

- Backfill measured numbers and deviation records into the plan document; commit step by step per `git-commit-message.md`

  (`ref(editor)`/`ref(flows)`/`test(architecture)`/`docs(rules)`…), commit only, do not push.

## 六. Risk List and Rollback

| Risk | Mitigation |
|---|---|
| Behavior regression | Wiring-only changes, no logic changes; each Stage 2 module has an independent commit that can be reverted individually; smoke test's 932 checks as backstop |
| `Callable[..., Worker[object]]` loses call-site keyword checking (typos in `group=`/`exclusive=`/`exit_on_error=` won't error) | Only 5 kinds of kwargs usage repo-wide, all covered by smoke paths; the wiring site (`spawn=app.run_worker`) still gets full pyright signature checking |
| `push_screen` return value (AwaitMount) swallowed to `object` by the annotation | All 6 call sites are fire-and-forget (measured: no site uses the return value); if an await is needed later, narrow the annotation to the real type then |
| Bound method lifecycle | `app.run_worker` etc. are bound to the App instance; App and Editor share a lifecycle (app.py holds editor), flow classes are constructed by Editor and die with it, no dangling references |
| Test `_FakeApp` surface | Only `test_changelog_view.py` constructs a flow class directly; refactor in sync |
| Rules drifting from code | Stage 3 forces rules + overview.md + CHANGELOG to be committed in the same batch as code |

Rollback path: if any Stage hits an unresolvable problem, `git revert` that Stage's commit;

the branch is independent of master and does not affect the main repo.

## 七. Acceptance Command Summary (Inside the Worktree)

```powershell

.\.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

.\.venv\Scripts\python.exe -m pytest tests/ -q

.\.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q   # 22 passed

.\.venv\Scripts\python.exe -m tools.smoke_test run --fail-only

```

## 八. Execution Record (Backfilled 2026-09-30)

### 8.1 Implementation Artifacts (branch `ref/app-capability-injection`, worktree

`../yate-app-capability-injection`, based on master `919ec4d`)

| Stage | Commit | Content |
|---|---|---|
| Stage 1 | `993c9c3` `ref(editor)` | 7 sites `App[Any]`/`App[object]` → `App[None]` |
| Stage 2a | `ae2c6ec` `ref(flows)` | DocumentFlows: `spawn` injected, `run_worker` ×2 eliminated |
| Stage 2b | `7d7b6cf` `ref(flows)` | ShellFlows: `spawn` injected, `run_worker` ×2 eliminated |
| Stage 2c | `51a5af2` `ref(lsp)` | LspSync: `spawn` + `push_overlay` (reuses `overlays.push`, dedupes `prompt.idle()` pre-clear) |
| Stage 2c-fix | `98a1128` `test(explorer)` | `test_explorer.py`'s `SimpleNamespace` host gets `_spawn` added (see deviation #1) |
| Stage 2d | `6b03fca` `ref(completion)` | CompletionFlows: `spawn` + `has_modal_screen` (deletes `_modal` property) |
| Stage 2e | `2ebcdf4` `ref(window)` | WindowFlows: `spawn` + `explorer_focused` (`run_worker` ×4, `focused` ×2 eliminated) |
| Stage 2f | `6f6baee` `ref(overlay)` | OverlayFlows: `push_screen` / `pop_screen` / `current_screen` injected |
| Stage 3 | `de33c2b` `test(architecture)` | 2 guards + negative drill (both confirmed to block, then reverted) |
| Stage 3-docs | `cb6a43d` `docs(rules)` | rules §4/§6 + overview.md + bilingual CHANGELOG sync |

### 8.2 Measured Gate Numbers (All with `.venv\Scripts\python.exe`, Inside the Worktree)

| Gate | Planned Target | Measured |
|---|---|---|
| `pyright yate/ tests/ tools/` | 0 diagnostics | **0 errors, 0 warnings, 0 informations** (exit 0) |
| `pytest tests/test_architecture.py -q` | 22 passed | **22 passed** (exit 0) |
| `pytest tests/ -q` | all green | **all green (exit 0, 1460 cases collected)** |
| `tools.smoke_test run --fail-only` | all scenarios pass | **89/89 scenarios, 932/932 checks (exit 0, 95.67s)** |

Final-state evidence: `App[Any]` / `App[object]` at **0** sites repo-wide; `self.app` remains only in

`editor.py` (kept by design: 11 lines, 12 references, including the `self.app = app` holding point) and

mentioned in a `keyproto/driver_windows.py` docstring (does not match the AST, harmless to the guard);

the architecture test guards' negative drills were both caught

(`app.py:42` `App[object]`, `shell_flows.py` `self.app` probe).

### 8.3 Deviation Records (Relative to This Plan)

1. **`tests/test_explorer.py` also needed syncing** (the plan's §Risk table only registered

   `test_changelog_view.py` as a test host). After Stage 2c,

   `test_close_documents_under_notifies_lsp_did_close` drove `LspSync.documents_closed` with an unbound method,

   and the host `SimpleNamespace` lacked `_spawn`. Fixed by adding

   `_spawn=app.run_worker` (commit `98a1128`).

2. **All constructor wiring uses keyword arguments**: not explicitly promised by the plan; after a positional/keyword mix

   produced a syntax error during implementation, everything was unified to full keywords (e.g.

   `OverlayFlows(push_screen=..., pop_screen=..., current_screen=..., config=...)`),

   which is error-proof and self-documenting.

3. **OverlayFlows construction moved before LspSync**: `LspSync` needs

   `push_overlay=ed.overlays.push` wired directly, so the original construction order (lsp first) was untenable;

   a comment was added in editor.py's construction section noting "Overlays is built before its consumers".

4. **Full CHANGELOG regeneration pulled in historical entries not yet accounted for on master**: `tools.changelog`

   generates from full git history, and the last CHANGELOG generation predated commits such as master `919ec4d`,

   so this is normal tool backfill; Chinese overrides for this round's 9 commits were registered one by one

   (`tools/changelog/zh_overrides.json`); pre-existing history marked `[缺中文]` is out of scope for this round.

### 8.4 Code Review (2026-09-30, Two Reviewers Cross-Validating)

Two independent reviewers reviewed all changes in parallel (each independently re-ran the gates); unanimous conclusion:

**0 blocker / 0 major**; semantic equivalence checked point by point against master (including lsp_sync's `prompt.idle()`

pre-clear fully preserved via `OverlayFlows.push`, and all `run_worker` ×12 kwargs preserved),

construction order, test hosts, and AST guard positive/negative probes all fine. All 3 minor issues were fixed:

| # | Issue | Fix Commit |
|---|---|---|
| 1 | `WindowFlows.explorer_tree` dead parameter (its original read site was replaced by the `explorer_focused` injection) | `2632a19` `ref(window)` |
| 2 | App handle guard docstring formatting (§2.3) and scan-surface wording corrected | `f264058` `test(architecture)` |
| 3 | App annotation guard strengthened: qualified form (`textual.app.App[Any]`) and stringified annotations in three positions (variable/parameter/return value), validated with 9 positive/negative probes | `f264058` `test(architecture)` |

Re-testing after fixes: pyright 0 diagnostics, architecture tests 22 passed, full pytest exit 0.
