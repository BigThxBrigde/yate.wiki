# Extension System Enhancement STEP 1 — Master Plan (Gitee issue #IKK4K6)

Task: `extension-system-enhance`　Branch: `enh/extension-system-enhance`　

worktree: `../yate-extension-system-enhance` (sandbox venv rebuilt and self-verified)

Source: `https://gitee.com/jermaine/yate/issues/IKK4K6` (Enhance - Extension System Enhancement STEP 1)

## 一、Goals and Non-Goals

### Goals (STEP 1 Scope)

1. **Event subscription system**: Extensions can subscribe to editor events (document save/open/close/activate, diagnostics update, keymap scheme switch, theme switch); callbacks are guard-protected, support unsubscription and A13 rollback.

2. **UI contribution points (first: status bar segment)**: Extensions register status bar text segments via `api.ui` (align/priority/provider); StatusBar (L2) renders them; A13 rollback covers them.

3. **Lua extensions mirror the Python model**:

   - On the Python side, `services/lua_extensions.py` is split into the `services/lua/` package (library.py / runtime.py; the service package root does not re-export, §三.5);

   - Lua scripts support explicit `setup(api)` / `teardown(api)` hooks (preserving the old "top-level is setup" semantics, backward compatible);

   - `_yate.lua` gains EmmyLua type annotations (the Lua equivalent of an "open pyi", for lua-language-server completion); no separate `.d.lua` copy is published (single source of truth).

4. **A18 review**: Verify the L3 flow-module assembly friction and the current state of the integration docs; record the conclusion in §八 of this document.

5. **Docs and examples**: Bilingual manual synchronized (events / ui / lua hooks), example templates updated, bilingual CHANGELOG, smoke scenarios extended.

### Non-Goals (future STEPs)

- Deeper UI contribution points such as custom widgets / panels / menus;

- `api.theme` registration bridge (the theme_dirs mechanism already covers this);

- `BUFFER_MODIFIED` per-keystroke events (requires an editor_core TextBuffer hook design; separate review);

- Multi-file packaging of the Lua API (`_yate.lua` remains a single-file library);

- Extension management UI (`:extensions` panel).

## 二、Investigation Findings List (file:line)

| # | Fact | Location |

|---|---|---|

| F1 | Plugin API exposes only setup/teardown hooks, no event subscription | `yate/services/extension_api.py:73-334` (full API surface) |

| F2 | `api.app` directly exposing ExtensionContext is the only escape hatch (A12) | `yate/services/extension_api.py:156-159` |

| F3 | A13 rollback scope mechanism is mature: `start_scope`/`rollback_scope`, action/command/bind_key all record undo | `yate/services/extension_api.py:89-152, 271-289` |

| F4 | The four `api.*` bridges (lsp/highlight/syntax/sprites) are the existing layering paradigm | `yate/services/extension_bridges.py` |

| F5 | Lua uses lupa: each extension has its own runtime, top-level is setup, global teardown is extracted | `yate/services/lua_extensions.py:129-147`; loader `_load_lua` `yate/services/extension_loader.py:156-183` |

| F6 | The Lua API library is a single-file `_yate.lua` (138 lines, flat functions + raw passthrough), no annotations | `yate/extensions/_yate.lua` |

| F7 | StatusBar already receives a concrete `extension_loader` object (L2 depends on L0 service precedent) | `yate/editor_view/statusbar.py:69-83`; `yate/editor.py:146-149` |

| F8 | Document flow emission points: `_open_document`/`activate_doc`/`save_document`/`open_path_later` | `yate/flows/document_flows.py:108-237` |

| F9 | Diagnostics event entry point: `lsp_sync.on_event` checks `event == "diagnostics"` | `yate/flows/lsp_sync.py:76-85` |

| F10 | Keymap/theme switch points: `Editor.select_keymap` / `Editor.set_theme` | `yate/editor.py:778-784, 809-834` |

| F11 | Session close hook: `EditorSession(on_closed=...)` → lsp_sync | `yate/editor.py:83-85`; `yate/session.py:36-37` |

| F12 | L3 assembly: `editor.py` 30 class attribute declarations + `OverlayFlows` 16 params, `DocumentFlows` 12 params hand-injected | `yate/editor.py:220-297, 324-354` |

| F13 | Architecture rules forbid a global EventBus and string event names; the new-signal threshold (≥3 dynamic subscription scenarios) is met (extensions dynamically added/removed × 7 event types) | `architecture-boundaries.md` §四 |

| F14 | A18 integration checklist is already documented in architecture rules §三.8 (6 steps) | `architecture-boundaries.md` §三.8 |

## 三、Alternatives and Rejection Rationale

| Decision Point | Adopted | Rejected Route and Rationale |

|---|---|---|

| Event identifier | `EditorEvent` enum members (not strings) | String event names are explicitly forbidden by §四; enum members are identities, not ad-hoc strings, and are completion-friendly |

| Event hub ownership | A `EventHub` instance in L0 `services/events.py`, injected via Editor construction (not a module-level singleton) | Module-level global EventBus is forbidden; session layer L1 cannot hold it (it must be emitted by L3 flows) |

| Payload shape | One frozen dataclass per event (e.g. `DocumentSaved(doc)`), callback `Callable[..., object]` | Shared Protocol payload is forbidden by §三.1; `Any` payload loses type information |

| `BUFFER_MODIFIED` | Not done in STEP 1 | TextBuffer (L0, exempt-list file) needs a new content-change hook, and `Document.open` bypasses session creation of buffer, so the hook points are not converged—handled as a separate item |

| Status bar segment rendering | Pull model: StatusBar pulls provider text from the registry on each `refresh_status` | Push model (`segment.set_text`) would require the segment object to hold a widget reference and handle invalidation timing—high complexity; pull aligns with StatusBar's existing refresh cadence |

| Status bar segment ownership | `UiExtensionBridge` lives in `extension_bridges.py` (following the F4 paradigm); StatusBar receives this concrete object via construction injection | Creating a separate `services/ui_contributions.py` (only one class and one table—over-splitting); StatusBar holding loader and drilling down (deepening coupling) |

| Lua explicit setup | After chunk execution, if global `setup` is callable, call it; otherwise keep "top-level is setup" | Forced migration (breaks existing scripts); or removing top-level semantics (same as above) |

| pyi | Inline EmmyLua annotations in `_yate.lua` | Publishing a separate `yate.d.lua` copy (dual-source maintenance drift); Python side needs no pyi (yate is installable, types are available) |

| Assembly friction (F12) | Keep as-is + register A18 conclusion | Shared context type is forbidden by the §三.1 red line; constructor injection is intentional design |

| Event/segment rollback | subscribe/add during setup are recorded in the A13 scope and automatically undone on failure | Not rolling back would leave ghost listeners/segments from failed extensions |

## 四、Execution Waves

```mermaid

flowchart TD

    W1["wave-1: plan-a 事件订阅系统"] --> W2a["wave-2: plan-b Lua 分层+钩子"]

    W1 --> W2b["wave-2: plan-c UI 贡献点(状态栏段)"]

    W2a --> W3["wave-3: plan-d 文档/示例/冒烟/CHANGELOG"]

    W2b --> W3

```

- **wave-1**: plan-a (exclusively owns `editor.py`, `extension_api.py`, `document_flows.py`, `lsp_sync.py`).

- **wave-2**: plan-b (exclusively owns `services/lua*`, `extension_loader.py`, `_yate.lua`) ∥ plan-c (exclusively owns `statusbar.py`; `extension_api.py`/`editor.py` are serially released by wave-1). **File non-overlap verification**: plan-b does not touch editor.py / extension_api.py.

- **wave-3**: plan-d (docs, examples, smoke, CHANGELOG).

- Each wave's acceptance commands must be all green (exit 0) before the next wave begins.

## 五、Risks and Rollback

| Risk | Mitigation | Rollback |

|---|---|---|

| Event callbacks slowing down keystroke/save hot paths | Same-thread synchronous dispatch + guard; docs state the performance contract; events only hook low-frequency points (save/open/switch/diagnostics) | Remove a single event, or revert the entire plan-a commit |

| StatusBar throwing while pulling extension segments | Provider wrapped via `_guarded_callback`; on failure shows a placeholder and raises a message | Segment registration can be removed |

| Lua package split breaks loader import | loader import changed in sync; entry paths like `is_lua_available` are locked in tests | Restore `lua_extensions.py` (git single-file restore) |

| New guard surface in architecture tests | `services/lua/` falls under the `services/*` guard (verify glob shape at implementation time, register if necessary) | Fix per test output |

| editor.py exceeds exempt line count | Update §三.7 exempt list line count and `SIZE_EXEMPT_FILES` in sync when modifying | — |

| Bilingual manual drift | en/zh submitted in sync; bilingual sync is a hard constraint | — |

## 六、Acceptance Gates (shared across all waves)

```text

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/        # 0 诊断

.venv\Scripts\python.exe -m pytest tests/ -q                    # 全绿

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q

.venv\Scripts\python.exe -m pytest tests/ -q --cov=yate --cov-branch --cov-report=term-missing --cov-fail-under=75

.venv\Scripts\python.exe -m tools.smoke_test run                # UI 变更必跑

```

## 七、Commit Splitting (commit each step separately, do not push)

1. `docs(plans): add extension-system-enhance plan for gitee issue IKK4K6`

2. `feat(events): add extension event subscription system` (plan-a)

3. `refactor(lua): split lua bridge into package and mirror setup hooks` (plan-b)

4. `feat(ui): add status segment contribution point` (plan-c)

5. `docs(extensions): document events, status segments and lua hooks` (plan-d)

6. `test(smoke): ...` / `docs(changelog): ...` (split within plan-d if needed)

## 八、A18 Review Conclusion (filled in at wrap-up)

**Assembly friction measured** (2026-10-13, after this branch landed):

- `DocumentFlows.__init__` takes 13 params, `LspSync.__init__` takes 10; this round each added one `events: EventHub` collaborator. The measured integration cost is: 1 line declaring a class attribute in editor.py + 1 line of constructor argument in `_build_models`/`_build_widgets` + 2 lines of `__init__` parameter and assignment in the flow module, about 4 lines per collaborator. Construction points are concentrated in the `_build_*` factories; pyright infers the full signature at the wiring site—no string lookup, no runtime assembly failure surface. Friction is controllable; keep the constructor-injection status quo (the shared context type remains forbidden by architecture rule §三.1 red line, left unchanged).

- The two new capabilities this round (events/ui) take the `services/*` bridge route rather than adding new flows modules, so step 5 of the architecture rule §三.8 checklist (`UI_FROZEN_FILES` registration) is not triggered; the six-step checklist itself needs no revision.

- `test_flow_modules_hold_no_app_handle` (guard #22) keeps passing for the `document_flows.py` / `lsp_sync.py` changes this round; flow modules still hold zero App handles.

**Conclusion**: The A18 checklist matches the current state; no rule change needed. If future STEPs add new flows modules, follow the six steps in §三.8.

## 九、Review and Iteration Log (filled in at wrap-up)

### 9.1 code-review-expert (first round, whole-branch diff)

Conclusion: **No blocker; 1 major + 3 minor + 4 nit**, all fixed in bd702a8:

| # | Severity | Finding | Resolution |

|---|---|---|---|

| 1 | major | `DiagnosticsUpdated` payload semantics were inaccurate: publish targets any open document (including background-pane files), but the original implementation bound it to the "active document" | `LspManager.EventHook` signature gains a `doc` parameter (state events always None, diagnostics carry the owning document); `lsp_sync` emits only when doc is known; test hooks updated in sync |

| 2 | minor | `DOCUMENT_OPENED` fired after `DOCUMENT_ACTIVATED` (lifecycle inverted) | Both `_open_document` and `_open_document_async` changed so OPENED precedes `activate_doc` |

| 3 | minor | The manual's claim about Lua's reachable full `api.*` export surface was inaccurate | Docs changed to Python-only wording; do not add the `_yate.lua` export surface (avoid scope creep) |

| 4 | minor | New files had untested error paths | Added tests for the two error paths in `library.py` (find_spec exception → False, unreadable resource → RuntimeError) and the `ui is None` early-return branch in `statusbar.py` |

| 5 | nit | Left extension segment bold was inconsistent with the right | Removed (incidentally re-snapshotted the smoke baseline, see deviation 5 in 9.4) |

| 6 | nit | `StatusSegment.align` used a bare Literal | Consolidated into PEP 695 `type SegmentAlign = Literal["left", "right"]` |

| 7 | nit | `DocumentClosed.docs` used a list | Changed to `tuple[Document, ...]` inside the frozen dataclass |

| 8 | nit | runtime.py chunkname constant's quote-free invariant had no comment | Added comment |

### 9.2 pr-review (second round, `.trae/skills/pr-review`)

Conclusion: **APPROVE** (six-dimension review + hard gates measured: pyright 0 diagnostics, pytest all green, architecture tests 29 passed, smoke compare 112/112). 2 MINOR fixes in bbfe1b6:

- `events.py` enum docstring for DIAGNOSTICS_UPDATED was not synced with fix #1 in 9.1—aligned to "payload carries the document the diagnostics actually belong to";

- Manual §4.11 lacked a provider cost hint (pull model calls provider on every refresh)—added bilingually (en/zh): "keep providers lightweight, put heavy work in event listeners".

Review notes recorded and left unchanged: `lsp_sync` skips `update_echo` for unknown uri publishes (intentional, noted in docstring); an over-wide left status segment is clipped by Textual and does not crash (adversarial long-text scenario; no width cap added for now, truncation can be evaluated in a future STEP).

### 9.3 Final Gate Values

pyright 0 diagnostics; pytest all green (the only failure `test_shell.py::test_run_shell_timeout_kills_the_grandchild_process` was a Windows process-tree timing flake, unrelated to this branch, passed on rerun); architecture tests 29 passed; coverage 91.90% (gate 75); smoke run/compare 112 scenarios with 1352 checks all passed.

### 9.4 Deviation Log (vs. sub-plans)

1. **smoke tool path**: plan-d wrote a single file `tools/smoke_test.py` and `tools/smoke_baselines/`, but the actual layout is the `tools/smoke_test/` package (scenarios in `scenarios/modules.py`) and `tools/smoke_test/smoke_baselines/`—executed per the actual paths.

2. **CHANGELOG**: plan-d planned to hand-edit `CHANGELOG.md`, but the file header declares "do not edit by hand" and the generator supports an automatic `[Unreleased]` section—changed to running `python -m tools.changelog generate` at wrap-up plus `zh-commit` to add Chinese translations for the branch's 8 commits.

3. **Manual §3 fidelity fix**: The en/zh manuals previously stated "setup failure does not roll back", which contradicts the implemented A13 rollback; fixed incidentally with plan-d (beyond plan-d's file list, a correction of existing docs).

4. **Commit splitting**: §七 originally listed 6 items; actually 9 commits (+ review fix bd702a8, pr-review fix bbfe1b6, wrap-up CHANGELOG/doc backfill), finer granularity with unchanged semantics.

5. **Status bar baseline re-snapshot**: After the review fix removed the left segment bold, reran `snapshot --scenario extension_status_segment` per plan; measured that SVG rows are not in the default baseline (`--svg` must be explicitly enabled to enter the baseline), baseline JSON had zero drift, verified by compare 112/112.
