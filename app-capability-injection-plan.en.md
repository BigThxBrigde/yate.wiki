# app-capability-injection-plan (Eliminating App[Any]/App[object] and flow modules' self.app)



> **Implementation status**: ✅ Implemented — 2026-10-05 full reconciliation: the document's self-description is consistent with the code artifacts.

Two rounds of issue comments converged on the final design — **Semantic Capability Injection**:

`App[None]` precision + verbs injected via bound methods + queries surfaced via `Callable` + AST guards.

This plan is persisted per plan-before-execute; execution branch `ref/app-capability-injection`.



## 0. Section-by-section mapping against issue comment note_51414622 (final proposal)



That comment's §5.5 gives the Stage 0-5 rollout path; this plan maps to it as follows:



| Comment Stage | Content | This plan's landing point |
|---|---|---|
| Stage 0 | Plan document persisted and approved | This document (`.trae/documents/app-capability-injection-plan.md`) |
| Stage 1 | 7 `App[Any]/App[object]` → `App[None]` | §5 Stage 1 (verbatim) |
| Stage 2 | Unify `has_modal_screen` in three places, surfacing to Editor | §5 Stage 2 CompletionFlows row: remove `_modal`, inject `has_modal_screen: Callable[[], bool]` (wired to `ed.has_modal_screen`); window_flows already collected that Callable, with Editor as the sole owner |
| Stage 3 | Capability-ize module by module, one commit per module, order document_flows → shell_flows → lsp_sync → completion → window_flows → overlays | The 6-module table in §5 Stage 2; during execution strictly follow that order, one independent commit per module (this plan's Stage 2 is the comment's Stage 3) |
| Stage 4 | Decision point: Editor keeps `App[None]` (default) or full slicing | Adopt the default: Editor keeps `App[None]` as the sole holder (declared in §1 Non-goals + §4 architecture diagram; ADR recorded in this document, no separate doc needed) |
| Stage 5 | 2 new guards + `architecture-boundaries.md` §4 interaction table/§6 + `overview.md` sync + CHANGELOG | §5 Stage 3 (guards and doc sync), Stage 4 (gating and wrap-up) |
| Guard 3 (comment marks "optional") | Editor-internal `self.app.<attr>` allowlist | **Not done this round**: the comment explicitly marks it optional, and Guard 2 (L3 forbids `self.app` except editor.py) already makes Editor the only writable point, so the marginal benefit of the allowlist is only "catching newly added out-of-bounds API surface inside Editor"; enable it later if Editor's `self.app` usage expands |
| Verification commands | pyright strict 0 diagnostics / `pytest tests/ -q` all green / smoke `--fail-only` | §5 Stage 4 + §7 acceptance command summary (consistent) |



The comment's §5.1 factual basis (run_worker 12 sites, screen stack 7 sites, focused 5 sites, theme bridge/exit 4 sites)

matches survey facts #2/#3 in §2; the four design rules D1-D4 land in Stage 2 (D1/D2/D3)

and Stage 3 (D4) respectively.



## 1. Goals and Non-goals



### Goals



1. Eliminate all `App[Any]` / `App[object]` annotations repo-wide: align the 7 injection sites with `YateApp(App[None])`.

2. The 6 L3 flow classes no longer hold an `app` handle at all (`self.app` disappears): verbs take **bound methods**

   (`spawn`, etc.; pyright auto-derives the full signature from the Textual definition at the wiring site, zero mirroring tax),

   state queries take **semantic `Callable`s** (provided by Editor — the state owner — reusing the existing

   `has_modal_screen` / `push_overlay` injection pattern, zero new types, zero Protocol, zero rule reversals).

3. `Editor` becomes the sole `App[None]` holder and capability distribution point at L3.

4. Solidify guards: 2 new architecture tests (forbid `App[Any]`/`App[object]`; L3 forbids `self.app` except `editor.py`), architecture tests 20 → 22.

5. Sync rules and docs: `architecture-boundaries.md` (§4 interaction table + §6 guard list),

   the layering overview `overview.md`, and CHANGELOG.



### Non-goals



- Do not touch `Editor`'s own `self.app` usage (screen stack/focused/theme bridge/run_worker/exit —

  Editor is the sole holder by design).

- Do not do Option B (scoped Protocol), do not sink capability to L1 (see rejected alternatives).

- Do not change any runtime behavior; do not add new `*Ui` packaging records (measured max parameter increase is +2, below

  the existing 12-parameter precedent in `window_flows`).

- Do not handle `editor_view/*` (L2 has zero `self.app` usage, already covered by R3).



## 2. Survey fact list (all empirically verified)



| # | Fact | Location |
|---|---|---|
| 1 | `YateApp(App[None])`, precise true type | `yate/app.py:79` |
| 2 | 7 injection sites: `App[Any]`×4 (editor/overlays/lsp_sync/shell_flows) + `App[object]`×3 (completion/document_flows/window_flows) | `yate/editor.py:339`, `yate/completion.py:46`, `yate/document_flows.py:50`, `yate/overlays.py:37`, `yate/lsp_sync.py:33`, `yate/window_flows.py:46`, `yate/shell_flows.py:34` |
| 3 | `self.app` usage totals 29 sites: Editor itself 10 (kept), 6 flow modules 19 (eliminated) | grep empirical |
| 4 | `has_modal_screen` query duplicated in 3 places; window_flows already injects it as `Callable[[], bool]` (`ed.has_modal_screen` passed as a plain method) | `yate/editor.py:462`, `yate/completion.py:84-85`, `yate/editor.py:275` |
| 5 | `focused is explorer_tree` query duplicated in 2 places (Editor once, window_flows twice) | `yate/editor.py:616`, `yate/window_flows.py:187,191` |
| 6 | lsp_sync's `prompt.idle() + app.push_screen` is semantically identical to `overlays.push` (comment self-proves "Same pre-clear as the editor's push_overlay") | `yate/lsp_sync.py:117-122` |
| 7 | shell_flows already collects `push_overlay: Callable[[Screen[Any]], None]` (wired to `ed.overlays.push`) — precedent for bound-method/semantic injection | `yate/shell_flows.py:42`, `yate/editor.py:248` |
| 8 | Textual 8.2.8 signatures: `DOMNode.run_worker(...) -> Worker[ResultType]` (no overload; params work/name/group/description/exit_on_error/start/exclusive/thread); `App.push_screen` has a `TYPE_CHECKING` overload returning `AwaitMount \| Future`; `pop_screen() -> AwaitComplete` | `.venv/Lib/site-packages/textual/dom.py:496`, `textual/app.py:2895,3096` |
| 9 | All construction wiring is centralized in `editor.py`'s `_build_widgets` / `_build_pane_stack` | `yate/editor.py:152-281` |
| 10 | Only 1 test directly constructs flow classes (OverlayFlows + `_FakeApp`); the rest use `run_test` with a real App | `tests/test_changelog_view.py:63` |
| 11 | `app.py:152` is the only `Editor(` construction site in the repo | grep empirical |
| 12 | No worktree for this task; master `919ec4d` | `git worktree list` |



## 3. Alternative options and rejection reasons



| Option | Content | Reject / adopt reason |
|---|---|---|
| God protocol v0 (`AppProtocol` 88 members) | Single shared interface | **Rejected**: v0's cause of death — `app_features/` was already deleted, would inevitably be revived |
| Narrow Protocol / scoped Protocol (Option B) | Per-consumer mirrored framework-surface protocol | **Rejected (this round)**: R2 admission conditions (second shell / large-scale FakeApp unit tests / breaking Textual changes) none currently hold; paying mirroring tax buys nothing. Launch Option B per the issue when triggers appear |
| All callbacks | Everything via `Callable` | **Rejected**: `run_worker`'s long-signature mirroring tax; capability slicing gets the same typed contract for free via bound methods |
| Capability sink to L1 (Option D) | Split scheduler/navigation/theme collaborators | **Rejected**: `run_worker`/screen stack are strongly bound to App's lifecycle; sinking would force thin wrappers = retracing `app_features/`; user explicitly rejected thin delegation |
| Only change annotations, keep structure | 7 `App[None]`, keep `self.app` | **Rejected (incomplete)**: only removes the "type hole"; the "semantic illusion" (param named app, actually a shell handle) remains; the issue's main ask is to eliminate the mess |
| **Capability slicing injection (adopted)** | verb=bound method, query=semantic Callable, Editor sole holder | The final version converged from two issue comment rounds; zero new types, zero rule reversals, zero mirroring tax, and incidentally eliminates the `has_modal_screen` ×3 and `explorer_focused` ×2 duplications |



## 4. Target architecture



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



## 5. Step-by-step implementation plan



Each step is an independent commit with independent gating: `python -m pyright yate/ tests/ tools/` zero diagnostics +

`python -m pytest tests/ -q` all green (interpreter always `.venv\Scripts\python.exe`,

executed inside the worktree).



### Stage 1 — 7 annotation precision to `App[None]` (mechanical)



- Input: facts #1/#2.

- Changes: `yate/editor.py`, `yate/completion.py`, `yate/document_flows.py`,

  `yate/overlays.py`, `yate/lsp_sync.py`, `yate/window_flows.py`, `yate/shell_flows.py`

  — `App[Any]`/`App[object]` → `App[None]` (this step changes annotations only).

- Output: `App[Any]`/`App[object]` at 0 sites repo-wide.

- Acceptance: pyright + pytest all green.



### Stage 2 — Module-by-module capability slicing (wiring changes only, logic unchanged)



Constructor signature changes (`app` param removed, capabilities wired per module; wiring all in `yate/editor.py`):



| Module | Removed | Injected capability | Replaced `self.app` usage |
|---|---|---|---|
| `document_flows.py` DocumentFlows | `app` | `spawn: Callable[..., Worker[object]]` | run_worker ×2 |
| `shell_flows.py` ShellFlows | `app` | `spawn` | run_worker ×2 |
| `lsp_sync.py` LspSync | `app`, plus the `prompt.idle()+push_screen` block | `spawn` + `push_overlay: Callable[[Screen[Any]], None]]` (wired to `ed.overlays.push`, reusing the existing pattern; also delete the `prompt.idle()` pre-clear duplicated with overlays.push) | run_worker ×2, push_screen ×1 |
| `completion.py` CompletionFlows | `app`, remove `_modal` property | `spawn` + `has_modal_screen: Callable[[], bool]` (wired to `ed.has_modal_screen`) | run_worker ×1, screen_stack ×1 |
| `window_flows.py` WindowFlows | `app` | `spawn` + `explorer_focused: Callable[[], bool]` | run_worker ×4, focused ×2 |
| `overlays.py` OverlayFlows | `app` | `push_screen: Callable[..., object]`, `pop_screen: Callable[[], object]`, `current_screen: Callable[[], Screen[Any]]` | push_screen ×1, pop_screen ×1, screen ×2 |



Editor side additions (state owner surfaced, facts #4/#5):



```python

def explorer_focused(self) -> bool:

    """True while the explorer tree widget holds focus."""

    return self.app.focused is self.explorer_tree





def current_screen(self) -> Screen[Any]:

    """The screen currently on top of the shell's screen stack."""

    return self.app.screen

```



`editor.py`'s own `handle_key:616` switches to using `self.explorer_focused()`; the rest of Editor's

`self.app` usage stays unchanged. Wiring always uses keyword arguments (`spawn=app.run_worker`, etc.),

the wiring line itself is the contract documentation.



- Output: 6 flow modules have 0 `self.app` sites; `App` import only remains for type surface (`Worker`/`Screen`).

- Acceptance: pyright + pytest all green + `tools` smoke (see Stage 4 gating).

- Test sync: `tests/test_changelog_view.py::_make_editor`'s OverlayFlows construction changes to

  pass `push_screen=app.push_screen` / `pop_screen=lambda: None` /

  `current_screen=lambda: app.screen` (`_FakeApp` no longer needs casting to App).



### Stage 3 — 2 architecture guards (20 → 22)



`tests/test_architecture.py` additions:



1. `test_app_annotations_are_precise`: AST-scan `yate/**`, forbid

   `App[Any]` / `App[object]` subscripts (only `App[None]` allowed).

2. `test_flow_modules_hold_no_app_handle`: AST-scan top-level modules in `yate/*.py`

   (excluding `editor.py`), forbid `self.app` attribute chains.



Sync guard registration: `architecture-boundaries.md` §4 interaction table adds an "L3 needs shell capability" row

(verb=bound-method injection / query=Editor semantic Callable), §6 adds 2 use-case cross-references;

`app-layering-refactoring-plans/overview.md` adds an execution record; `CHANGELOG.md` +

`CHANGELOG.zh.md` synced bilingually.



- Acceptance: `python -m pytest tests/test_architecture.py -q` → 22 passed;

  negative drill (temporarily revert one `App[Any]` / `self.app` to confirm interception) then restore.



### Stage 4 — Full gating + wrap-up



- `python -m pyright yate/ tests/ tools/` zero diagnostics

- `python -m pytest tests/ -q` all green

- Smoke: `tools` smoke entry (`--fail-only`) verifies UI behavior unchanged

- Backfill the plan doc with measured numbers and deviation records; commit step-by-step per `git-commit-message.md`

  (`ref(editor)`/`ref(flows)`/`test(architecture)`/`docs(rules)`…), commit only, do not push.



## 6. Risk list and rollback



| Risk | Measure |
|---|---|
| Behavioral regression | Wiring-only changes, no logic changes; Stage 2 independent commit per module allows individual revert; smoke 932 checks as backstop |
| `Callable[..., Worker[object]]` loses call-site keyword checking (`group=`/`exclusive=`/`exit_on_error=` typos won't error) | Only 5 kinds of kwargs usage repo-wide, all covered by smoke paths; the wiring site (`spawn=app.run_worker`) is still fully signature-checked by pyright |
| `push_screen` return value (AwaitMount) swallowed to `object` by annotation | All 6 call sites are fire-and-forget (measured: none use the return value); if await is needed later, narrow the annotation to the real type at that time |
| Bound-method lifecycle | `app.run_worker` etc. are bound to the App instance; App and Editor share a lifecycle (app.py holds editor), flow classes are constructed by Editor and live/die with it, no dangling |
| Test `_FakeApp` surface | Only `test_changelog_view.py` directly constructs a flow class; sync-transform it |
| Rules and code drift apart | Stage 3 forces rules + overview.md + CHANGELOG to be committed in the same batch as code |



Rollback path: if any Stage hits an unresolvable problem, `git revert` that Stage's commit;

the branch is independent of master and does not affect the main repo.



## 7. Acceptance command summary (inside worktree)



```powershell

.\.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

.\.venv\Scripts\python.exe -m pytest tests/ -q

.\.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q   # 22 passed

.\.venv\Scripts\python.exe -m tools.smoke_test run --fail-only

```



## 8. Execution log (backfilled 2026-09-30)



### 8.1 Implementation artifacts (branch `ref/app-capability-injection`, worktree

`../yate-app-capability-injection`, based on master `919ec4d`)



| Stage | Commit | Content |
|---|---|---|
| Stage 1 | `993c9c3` `ref(editor)` | 7 `App[Any]`/`App[object]` → `App[None]` |
| Stage 2a | `ae2c6ec` `ref(flows)` | DocumentFlows: `spawn` injected, `run_worker` ×2 eliminated |
| Stage 2b | `7d7b6cf` `ref(flows)` | ShellFlows: `spawn` injected, `run_worker` ×2 eliminated |
| Stage 2c | `51a5af2` `ref(lsp)` | LspSync: `spawn` + `push_overlay` (reuse `overlays.push`, dedupe `prompt.idle()` pre-clear) |
| Stage 2c-fix | `98a1128` `test(explorer)` | `test_explorer.py`'s `SimpleNamespace` host adds `_spawn` (see deviation #1) |
| Stage 2d | `6b03fca` `ref(completion)` | CompletionFlows: `spawn` + `has_modal_screen` (remove `_modal` property) |
| Stage 2e | `2ebcdf4` `ref(window)` | WindowFlows: `spawn` + `explorer_focused` (`run_worker` ×4, `focused` ×2 eliminated) |
| Stage 2f | `6f6baee` `ref(overlay)` | OverlayFlows: `push_screen` / `pop_screen` / `current_screen` injected |
| Stage 3 | `de33c2b` `test(architecture)` | 2 guards + negative drill (both confirmed intercepted then restored) |
| Stage 3-docs | `cb6a43d` `docs(rules)` | rules §4/§6 + overview.md + bilingual CHANGELOG sync |



### 8.2 Measured gating numbers (all `.venv\Scripts\python.exe`, inside worktree)



| Gate | Planned target | Measured |
|---|---|---|
| `pyright yate/ tests/ tools/` | 0 diagnostics | **0 errors, 0 warnings, 0 informations** (exit 0) |
| `pytest tests/test_architecture.py -q` | 22 passed | **22 passed** (exit 0) |
| `pytest tests/ -q` | all green | **all green (exit 0, 1460 cases collected)** |
| `tools.smoke_test run --fail-only` | all scenarios pass | **89/89 scenarios, 932/932 checks (exit 0, 95.67s)** |



Final-state evidence: `App[Any]` / `App[object]` at **0** sites repo-wide; `self.app` survives only in

`editor.py` (kept by design: 11 lines, 12 references, including the `self.app = app` holder point) and

mentioned in a `keyproto/driver_windows.py` docstring (AST does not match, does not affect the guard);

both architecture-test guard negative drills were intercepted

(`app.py:42` `App[object]`, `shell_flows.py` `self.app` probes).



### 8.3 Deviation records (relative to this plan)



1. **`tests/test_explorer.py` also needs syncing** (the plan's §risk table only registered

   `test_changelog_view.py` as the one test host). After Stage 2c,

   `test_close_documents_under_notifies_lsp_did_close` drives `LspSync.documents_closed` via an unbound method,

   and the host `SimpleNamespace` lacked `_spawn`. Added

   `_spawn=app.run_worker` to fix (commit `98a1128`).

2. **All construction wiring uses keyword arguments**: not explicitly promised by the plan; after a

   positional/keyword mix produced a syntax error during implementation, unified to all-keyword (e.g.

   `OverlayFlows(push_screen=..., pop_screen=..., current_screen=..., config=...)`),

   error-preventing and self-documenting.

3. **OverlayFlows construction moved before LspSync**: `LspSync` needs

   `push_overlay=ed.overlays.push` directly wired, and the original construction order (lsp first) did not hold;

   added a comment in editor.py's construction block: "Overlays is built before its consumers".

4. **CHANGELOG full regeneration surfaced unbooked historical entries on master**: `tools.changelog`

   generates fully from git history; CHANGELOG's last generation predated commits such as master `919ec4d`,

   which is normal tool completion; this round's 9 commits' Chinese overrides are registered one by one

   (`tools/changelog/zh_overrides.json`), and the pre-existing historical `[缺中文]` is out of scope for this round.



### 8.4 Code review (2026-09-30, two reviewers cross-validating)



Two independent reviewers reviewed all changes in parallel (each re-ran the gates independently) and reached a consistent conclusion:

**0 blocker / 0 major**; semantic equivalence was point-by-point compared against master (including lsp_sync's `prompt.idle()`

pre-clear fully preserved via `OverlayFlows.push`, and `run_worker` ×12 kwargs preserved one by one),

construction order, test hosts, and AST guard positive/negative probes all had no issues. All 3 minors fixed:



| # | Issue | Fix commit |
|---|---|---|
| 1 | `WindowFlows.explorer_tree` dead parameter (original read point replaced by `explorer_focused` injection) | `2632a19` `ref(window)` |
| 2 | App-handle guard docstring format (§2.3) and scanning-surface wording corrected | `f264058` `test(architecture)` |
| 3 | App-annotation guard strengthened: qualified form (`textual.app.App[Any]`) and three positions of stringified annotations (variable/param/return), verified with 9 positive/negative probes | `f264058` `test(architecture)` |



After fixes, re-test: pyright 0 diagnostics, architecture tests 22 passed, full pytest exit 0.
