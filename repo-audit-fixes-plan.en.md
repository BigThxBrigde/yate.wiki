# Repository Architecture Audit Fix Plan (repo-audit-fixes-plan)



> Source review: [`.trae/reviews/2026-10-07-repo-architecture-audit.md`](../reviews/2026-10-07-repo-architecture-audit.md)

> (A1–A20: 0 Critical / 8 Major / 9 Minor / 3 Suggestion).

> Norm sources: [`../rules/architecture-boundaries.md`](../rules/architecture-boundaries.md)、

> [`../rules/plan-before-execute.md`](../rules/plan-before-execute.md)、

> [`../rules/doc-conventions.md`](../rules/doc-conventions.md)、

> [`../rules/subagent-workflow.md`](../rules/subagent-workflow.md).

> This plan is committed on the worktree branch `ref/repo-audit-fixes`; **implementation does not begin without approval**.



---



## I. Investigation Facts List (2026-10-07 as-measured evidence)



The evidence in the review record has been re-verified item by item; among it, **5 items were found inconsistent with the current state or in need of correction**, and disposition decisions follow this list:



| # | Original review finding | As-measured fact | Impact on decision |
|---|---|---|---|
| F1 | A5-②: "`tools.changelog check` needs a new `--require-zh` gate" | `--require-zh` **already exists** (`tools/changelog/cli.py:13-15, 206-207, 296`); only CI did not enable it; but its semantics fail on **all segments** (including unreleased) missing translations (`_missing_zh` is based on the full `entries` history, `cli.py:90-93, 197`), which does not match the review's suggestion of "released = mandatory, unreleased = warning" | This round changes to: ① clear the backlog; ② **modify** `--require-zh` semantics to released-only (unreleased segments downgraded to warnings, aligned with the released-only semantics of `check`'s staleness gate, `cli.py:169-177` is already released-only); ③ enable in CI |
| F2 | A5: 40+ entries `[缺中文]` (missing Chinese) | True (unreleased + v0.2.9 segment 36+, grep output truncated, measured 40+; note: the grep pattern must treat the square brackets literally) | Maintain the backlog-clearing action |
| F3 | A3: `session.py:16` claims "L0-only dependencies" but `editor_core` and `services.workspace` "are not L0 list members" | **False positive in the review**: `editor_core`, `services/*`, and `config` are all in the §I L0 list of [`../rules/architecture-boundaries.md`](../rules/architecture-boundaries.md); the dependencies in `session.py:30-34` (`yate.config` / `yate.editor_core` / `yate.logs` / `yate.services.workspace`) are **all** L0 list members, so the docstring declaration holds | session.py is **not changed**; A3 only handles the registries.py side (that half-item is true: `registries.py:19` imports `keymaps.base`, and `keymaps/base.py:17` imports `yate.session`, meaning registries actually sits above keymaps) |
| F4 | A13: "Quick-glance #5 (2026-09-26 'extension setup half-registration' fixed) coexists with A13; verify the fix scope of `55e1055`" | `55e1055` (2026-10-01) is a **ConPTY handle serialization fix** (`yate/editor_term/pty_proc.py` + `tests/test_pty_proc.py`), unrelated to extension half-registration; `services/extensions.py:6-9` docstring still declares "reclamation not guaranteed", `ExtensionAPI` does not record registration actions, and the `load_file` except branch only clears `sys.modules` (`extensions.py:519-525`) | A13 confirmed not yet mechanized; this round **does** it; and registries has no `unregister` (`registries.py:40-96`), Keymap has no `remove_binding` (`keymaps/base.py:235-273`), so these must be added |
| F5 | A11 line-count list: regex_backend 1097 / vim 1013 / diffview 901 | Continued growth after the review: `regex_backend.py` **1225**, `keymaps/vim.py` **1107**, `editor_view/diffview.py` **1035** (the rest measured consistently: config 924 / editor 907 / buffer 871 / editor_term/emulator 856 / editor_lsp/manager 818; logs.py 686 still in the "explicitly not split" list); on the tests side, 8 files ≥1000 lines (test_app_textual 5222 / vim_keymap 1663 / editor_core 1305 / lsp 1249 / config 1184 / changelog_tool 1079 / diffview 1064 / ts_backend 1029) | A11 more urgent; line-count registration follows this list |



The rest verified as passing (consistent with the review): A1 five-package re-export and consumers (`session.py:31`, `services/extensions.py:41,48`, `editor_view/statusbar.py:19-20`, `editor.py:34-36`, `lsp_sync.py:20-21`, `document_flows.py:27-28`, `completion.py:19-21`, `prompt_completion.py:13`, `commands.py:14`, `editor_view/terminal.py:24`, `editor_view/chrome.py:18`, `editor_view/editor.py:22`, and 13 other places inside yate + 15 in tests + plugin doc example `yate/docs/extensions.en.md:307`); A2 (`keyproto/__init__.py:16-17` declaration, `driver_windows.py:33-36` two private modules `textual._xterm_parser` / `textual.drivers._writer_thread` (the review writes "three", but `windows_driver` has no underscore—a slip of the pen) and `:55` `yate.logs`); A4 (two pipelines grep `pyright` with zero hits); A6 (dev/ts two groups of 26 lines duplicated row by row, `pyproject.toml:24-53` vs `:57-88`); A7/A8/A10/A14/A15/A16/A17 evidence all true (A15 addendum: 4 assets inside `.trae/documents` have no doc references, `tests/test_keyproto.py:117` comment references the `win32im_probe.py` path which must be updated along with the migration).



**Environment facts**: the worktree venv is Python 3.13 + pip 24.3.1 (`pip --version` as measured).



---



## II. Goals and Non-Goals



### Goals



1. All 17 "do this round" items among A1–A20 are landed (disposition see §III); the deviation between rules and implementation is cleared to zero;

2. pyright strict zero diagnostics, `pytest tests/ -q` all green, architecture guard all green—**every wave** is a hard acceptance gate;

3. Every behavioral change has a corresponding test; rule-text revisions (A1/A3/A11/A18) are synchronized with the code;

4. CI adds the pyright gate and a Python 3.13 leg; the missing-translation gate for Chinese translations is put in place.



### Non-Goals



- A12 plugin event-subscription API (new feature development, not done this round, see §III);

- A19 `editor_sprites/chars/` merge (the review recommends maintaining the status quo; just register it);

- Code-level splitting of the 8 over-threshold files in A11 (regex_backend / vim.py etc.; register an exemption list + criteria, split under a separate initiative);

- The flows/ migration changes no behavioral logic (pure move + import adjustment);

- No introduction of Protocol / TYPE_CHECKING / public type layer / EventBus (red lines see §VII).



---



## III. Item-by-Item Disposition Decisions (A1–A20)



| # | Disposition | Wave | Rationale (with selection pointers) |
|---|---|---|---|
| A1 | **Do**—route (b'): written exception + targeted editor_lsp convergence | wave-2 | Selection argument see §IV.1 |
| A2 | **Do** | wave-2 | For `yate.logs`, choose "exemption noted" (reverting to stdlib logging would instead violate R12 unified tracing); converge textual private APIs into a thin adapter module |
| A3 | **Do** (registries side only, lowest-cost option ②) | wave-1 | The session.py half-item is a false positive (F3); rule text revised in sync |
| A4 | **Do** (GitHub-side lint job; Gitee-side comment explanation) | wave-5 | Review recommends keeping GitHub execution only under Gitee build-machine limits |
| A5 | **Do** (two steps: clear backlog wave-1 / gate wave-5) | wave-1, 5 | Large backlog (40+ entries), parallel independent sub-agents; fix gate semantics first (F1) then enable |
| A6 | **Do** (guard-test route); PEP 735 migration **deferred** | wave-1 | venv pip 24.3.1 < 25.1, PEP 735 needs pip upgrade and changed CI install syntax (`pip install --group`), risk/benefit mismatch; guard test eliminates the only real harm (version drift) |
| A7 | **Do** | wave-5 | Pure move + import adjustment, zero behavior change; independent sub-agent to avoid interfering with product changes |
| A8 | **Do** | wave-4 | Single options table in config.py (L0), apply mapping stays in commands.py (L3 cannot go backward) |
| A9 | **Do** | wave-4 | Same file domain as A8 (config.py), must be done by the same executor in the same sub-plan |
| A10 | **Do** (merged into flows/ migration) | wave-3 | See §IV.2 |
| A11 | **Do** (rule clause + exemption list); code split **deferred** | wave-1 | The core problem this round is "threshold idling"; three files kept growing after the review (F5), splitting needs a separate initiative to prevent regressions |
| A12 | **Not doing** (registered for deferral: plugin event subscription is new feature development) | — | Review already characterized it as capability-surface expansion; it should be designed per the established mechanism (callback list) in architecture-boundaries §IV within an independent feature task, not stuffed into the fix round |
| A13 | **Do** (mechanize half-registration reclamation) | wave-4 | F4 confirms not yet mechanized and 55e1055 is unrelated; snapshot-restore rollback design see sub-plan |
| A14 | **Do** (Linux 3.13 leg); macOS leg **not doing** | wave-5 | venv already runs on 3.13 (environment fact), tree-sitter `<0.26` upper bound already pins the 3.13 heap-corruption issue; macOS user-base need unproven |
| A15 | **Do** | wave-1 | Assets have no doc references (except `tests/test_keyproto.py:117` comment), zero-risk migration |
| A16 | **Do** (division-of-labor written down + source declaration; do not forcibly merge content) | wave-3 | manual is a hard requirement for in-app offline reading, cannot be deleted; docs is the off-site authority; the two cross-reference source declarations to eliminate "overlap with no owner" |
| A17 | **Do** | wave-1 | tests/README.md explains the "organized by behavior" convention + 7 indirect-coverage mappings for test modules with no same-name module |
| A18 | **Do** (write the intake list into the rules) | wave-1 | Review explicitly does not recommend sharing context types (public type-layer red line) |
| A19 | **Not doing** (register: maintain status quo, re-evaluate when role count >40) | — | Review recommends original text maintain status quo |
| A20 | **Do** (register exemption + re-review after A8) | wave-1, 4 | The `:set` backend setter in editor.py:769-840 partly converges along with A8's table-driven approach; after re-review, if still >800 lines, register in the exemption list |



---



## IV. Alternative Options and Rejection Rationale



### 4.1 A1: re-export rule, choose one of two



**Rejected route (a)—fully ban re-export**: change all consumers to submodule-path imports. Rejection reasons:

1. The five packages' re-exports already constitute the **plugin public API contract**—the plugin manual explicitly examples

   `from yate.editor_syntax import LangSpec` (`yate/docs/extensions.en.md:307` / `extensions.zh.md:281`); route (a) breaks existing user plugins and the documentation promise;

2. Change surface ~30 places (yate 13 + tests 15 + docs 2), mechanical but all negative value;

3. The only real defect (`import yate.editor_lsp` transitively loads the 818-line `manager.py`) only needs targeted fixing, no full rollout.



**Adopted route (b')—written exception + targeted convergence**:

- `architecture-boundaries.md` §III.5 revised into a three-tier formulation: ① package `__init__.py` lazy by default; ② UI/service packages (`editor_view` / `services`) forbid re-export (codify existing convention); ③ pure L0 leaf packages (`editor_core` / `editor_syntax` / `editor_term` / `keymaps`) allow **limited** re-export as the plugin public API surface, with the exception reason noted in the `__init__.py` docstring;

- **Targeted convergence**: `editor_lsp/__init__.py` stops re-exporting `LspManager` (the 818-line heavy module is the only lazy violation), keeping lightweight client symbols (`Completion` / `Diagnostic` / `ServerConfig` and other pure data classes); 8 consumer sites changed to `from yate.editor_lsp.manager import LspManager`;

- Coordination with the rule text: §III.5 original "do not re-export submodule symbols" changed to the above three-tier formulation, and a one-line exception note added to each of the five `__init__.py`—**rule revision and code land in the same sub-plan**, with no "two approaches" window period.



### 4.2 flows/ migration (review §VI): do



**Reject "don't do it, just unify naming"**: only changing suffixes without moving would lock A10's benefit at the naming layer, and the root-cause layering distortion of 23 `.py` files flat in the root (the main 3.2 deduction point) remains; moreover, changing suffixes already touches the import surface, so the marginal cost of moving is near zero. **Reject "split logs.py together"**: the review already argued logs.py's three-service cohesion should be maintained. **Adopt the migration**: the review already checked the change surface (editor.py 10 imports + 2 same-layer cross-refs + 4 tests), no editor_view backward references, no new dependency direction created; `flows/__init__.py` stays lazy (empty + docstring); the breakage surface for external imports via `yate.overlays` etc. is minimal at the 0.2.9 stage. Compliance points: synchronously revise rule §I L3 list, the R11 frozen-file list, the `UI_FROZEN_FILES` key paths in `tests/test_architecture.py`, and the docstring references in docs (`yate/editor_view/diffview.py:68`, `tools/smoke_test/scenarios/*.py` comments, `window_flows.py:21`, `document_flows.py:26`, etc.—measured 24 places).



### 4.3 A6: PEP 735 vs guard test



PEP 735 (`[dependency-groups]`) rejected: venv pip 24.3.1 (<25.1), both CI pipelines need pip upgrade and the install syntax becomes `pip install --group dev`, and the Gitee Go build-machine pip version is uncontrollable; the benefit is only eliminating 26 lines of duplication. **Adopt guard test**: `tests/test_dependency_groups.py` uses stdlib `tomllib` to parse pyproject, asserting each line of the ts group (including version constraints) appears verbatim in the dev group—eliminating the only real harm (ts upgraded but dev not updated, causing `.[dev]` type-check and ts-backend version drift). PEP 735 registered for deferral (re-evaluate after pip baseline ≥25.1).



### 4.4 A5 gate semantics



Reject "CI directly enables the existing `--require-zh`": its semantics fail on any missing translation across full history, so every new commit to an unreleased segment would fail CI, and the gate would immediately be bypassed or turned off. **Adopt**: split `_missing_zh` into released/unreleased buckets (`_build_segments` already returns `release_segments` carrying version), change `--require-zh` to released=mandatory + unreleased=print warning, consistent with the released-only semantics of `check`'s staleness gate (`cli.py:169-177`).



### 4.5 A11/A20: split vs exemption registration



Reject "split regex_backend / vim.py this round": the two total 2332 lines of core logic (tokenizer / motion / operator); splitting is a high-risk refactor inconsistent with the "review fix" task nature, and needs a separate plan first (plan-before-execute criteria 3/4). **Adopt**: the rule adds an "over-threshold disposition" clause (exemption list = single-responsibility long files + registered reason; split criterion = multi-responsibility mixed types must split), all 8 files registered with reasons noted; editor.py (A20) re-checked for line count after A8's table-driven landing, stays in the exemption list if still over.



---



## V. Execution Wave Overview



Executor convention (subagent-workflow §I.3): for sub-plans editing `yate/` product source, the executor = **the main agent in person**; tests / tools / pack / .github / .trae / docs may be delegated to sub-agents (2~3 in a batch in parallel, hard cap 6).



| Wave | Sub-plan | Executor | A items | Exclusive file domain |
|---|---|---|---|---|
| wave-1 | plan-a rule and docstring revision | Main agent | A3, A11, A18, A20(register) | `.trae/rules/architecture-boundaries.md`, `yate/registries.py` |
| wave-1 | plan-b test guard and coverage notes | Sub-agent | A6, A17 | `tests/test_dependency_groups.py`(new), `tests/README.md`(new) |
| wave-1 | plan-c Chinese translation clearing | Sub-agent | A5-① | `tools/changelog/zh_overrides.json`, `CHANGELOG.zh.md`(generate refresh) |
| wave-1 | plan-d doc asset migration | Sub-agent | A15 | `.trae/documents/fancy-sym-plans/`, `.trae/documents/keybinding-fix-wt-plans/`, `tools/probes/`(new), `.trae/assets/`(new), `tests/test_keyproto.py:117` comment |
| wave-2 | plan-e re-export written exception and convergence | Main agent | A1 | 5 package `__init__.py`, 8 editor_lsp consumer sites, `tests/test_architecture.py`, `tests/test_lsp.py`, rule §III.5 |
| wave-2 | plan-f keyproto layering convergence | Main agent | A2 | `yate/keyproto/*`(3 files), `tests/test_keyproto.py` new cases, rule keyproto description |
| wave-3 | plan-g flows/ sub-package migration and naming unification | Main agent | A10, §VI | `yate/flows/`(new), 9 files moved from root, `yate/editor.py`, 4 `tests/` import sites, `tests/test_architecture.py`, rule §I/R11 |
| wave-3 | plan-h user-doc division-of-labor written down | Main agent | A16 | `yate/docs/*.md`(README new + themes bilingual), `yate/resources/manual.en/zh.md` |
| wave-4 | plan-i config-domain refactor (options table + split) | Main agent | A8, A9, A20(re-review) | `yate/config.py`, `yate/yaterc.py`(new), `yate/commands.py`, `yate/prompt_completion.py`(after wave-3 becomes `yate/flows/prompt_completion.py`), `yate/editor.py`, related tests |
| wave-4 | plan-j extension half-registration mechanization | Main agent | A13 | `yate/services/extensions.py`, `yate/registries.py`, `yate/keymaps/base.py`, `tests/test_extensions.py`, `tests/test_registries.py` |
| wave-5 | plan-k CI gate completion | Sub-agent | A4, A14, A5-② | `.github/workflows/test.yml`, `.workflow/test.yml`, `tools/changelog/cli.py` + `segments.py`, `tests/test_changelog_tool.py` |
| wave-5 | plan-l giant test-file split | Sub-agent | A7 | `tests/test_app_textual.py`, split-out `tests/test_app_*.py`(new) |
| wave-6 | Wrap-up (no sub-plan) | Main agent | Full gate + doc backfill + CHANGELOG + commit | `.trae/documents/**` backfill, `CHANGELOG*` |



```mermaid

flowchart TD

    W1["wave-1<br/>plan-a rules/docstring (main)<br/>∥ plan-b test guard (sub)<br/>∥ plan-c translation clearing (sub)<br/>∥ plan-d asset migration (sub)"]

    W2["wave-2<br/>plan-e re-export convergence (main)<br/>∥ plan-f keyproto convergence (main)"]

    W3["wave-3<br/>plan-g flows/ migration (main)<br/>∥ plan-h doc division (main)"]

    W4["wave-4<br/>plan-i config-domain refactor (main)<br/>∥ plan-j extension rollback mechanism (main)"]

    W5["wave-5<br/>plan-k CI gate (sub)<br/>∥ plan-l test split (sub)"]

    W6["wave-6<br/>full gate + backfill + commit (main)"]

    W1 --> W2 --> W3 --> W4 --> W5 --> W6

    style W6 fill:#c8e6c9,color:#1a5e20

```



Dependency notes: wave-2 → wave-3 serial (plan-e and plan-g both touch `editor.py` / flows module import surface); wave-3 → wave-4 serial (plan-i's `prompt_completion.py` path depends on plan-g); wave-1 plan-c → wave-5 plan-k serial (backlog must be fully cleared before enabling `--require-zh`); the rest of the same-wave files do not overlap and may run in parallel.



---



## VI. Module Interaction and Architecture Change Diagram



```mermaid

flowchart TD

    subgraph before["before wave-3 (current state)"]

        ED1["yate/editor.py (L3)"] --> F1["8 flow modules flat in root<br/>completion / overlays / lsp_sync /<br/>*_flows / prompt_completion"]

    end

    subgraph after["after wave-3"]

        ED2["yate/editor.py (L3)"] --> FL["yate/flows/ sub-package<br/>__init__ lazy (empty + docstring)<br/>unified *_flows.py naming"]

        FL --> EV["editor_view/* (L2)<br/>R11 frozen surface unchanged"]

        FL --> S["session.py (L1)"]

        REG["registries.py (L1)<br/>docstring corrected: sits above keymaps"] -.->|ActionContext| KM["keymaps/base.py (L0)"]

        KM --> S

    end

    style FL fill:#bbdefb,color:#0d47a1

    style REG fill:#fff3e0,color:#e65100

```



Boundary clauses and guards triggered (`tests/test_architecture.py`):

- **plan-e**: rule §III.5 text revision (not an R-clause change, codifying lazy semantics); new guard case `test_editor_lsp_package_root_is_light` (package root does not import `manager`);

- **plan-g**: R11 (frozen-file-list key path migration), §I L3 list; existing cases `test_collaborators_keep_widget_coupling_frozen` / `test_flow_modules_hold_no_app_handle` path surface updated in sync;

- **plan-i**: R4 (config.py / yaterc.py both in the `UI_FREE_PACKAGES` guard surface; after split, the guard list adds `yaterc.py`);

- **plan-j**: L1 shared model adds `unregister` / `remove_binding` (registry public API, no new dependency edges, no R-clause change).



---



## VII. Red-Line Self-Check



- **Protocol / TYPE_CHECKING / Any / `# type: ignore`**: none of the sub-plans add any; plan-i's `SetOption` is a config-specific dataclass (not a protocol, not a public type layer, audit A8 already noted compliant); plan-f's adapter module uses **named imports** for textual private symbols rather than Any;

- **Package `__init__` lazy**: `flows/__init__.py` empty + docstring; plan-e's exception path and the revised §III.5 text land in sync (§IV.1); `yaterc.py` is a module split, not touching the package root;

- **pyright strict zero diagnostics**: every wave's acceptance command includes `python -m pyright yate/ tests/ tools/` (wave-1/5 sub-plans touching tools/tests likewise run the full set);

- **New behavior must have tests**: plan-b (dependency-group consistency), plan-e (package-root lightweight guard), plan-f (adapter-module smoke + layering guard), plan-i (options-table completeness + `_set` table-driven behavior), plan-j (rollback three-state: new reclamation / overwrite restore / no side effect), plan-k (released-only gate semantics)—detailed cases see each sub-plan;

- **subagent boundary**: the four sub-plans in wave-1/5 all do not edit `yate/` (plan-c touches `CHANGELOG.zh.md` which is a root-level doc, plan-k touches `tools/`, both compliant).



---



## VIII. Risk List and Rollback Paths



| # | Risk | Impact | Mitigation | Rollback |
|---|---|---|---|---|
| R1 | plan-g migration misses external references (extension ecosystem imports via `yate.overlays`) | User plugin ImportError | Before migration, grep the whole repo for the 24-reference list (§IV.2); CHANGELOG breaking-change entry + docs sync | `git revert` single commit; or temporarily keep a shim module at the old path outside `yate/flows/__init__` (not recommended, violates lazy) |
| R2 | plan-i config split misses a consumer change | Startup crash | After split, grep `yate.config` full verification of 35 sites (listed in investigation); pyright strict unresolved symbols will error | Restore `yaterc.py` symbols as compat re-export in config.py (module-level, does not violate package-root lazy) then clean up gradually |
| R3 | plan-j rollback mechanism harms built-in registrations (wrong overwrite-restore semantics) | Built-in action/command/key-binding loss | Snapshot-restore design (record the pre-overwrite value); three-state test cases; built-in table loads before extensions, extensions not overwriting built-ins is the normal scenario | Rollback = remove the recording mechanism, restore docstring declaration (documented convention fallback) |
| R4 | plan-c translation quality / terminology inconsistency | Doc appearance | Based on existing terms in `tools/changelog/zh_overrides.json` ("扩展/键映射/工作区" extension/keymap/workspace); verify entry by entry via `zh-commit` | Single-file JSON rollback |
| R5 | plan-l split misses moving a test or smuggles in a behavior change | Coverage gap | Iron rule: pure move, `pytest tests/test_app_textual.py tests/test_app_*.py -q` case count identical before/after; diff review forbids changing assertions | Single-commit rollback |
| R6 | plan-k pyright CI fails to fetch npm on the runner | CI red-light false positive | `pyright --version` warm-up step (runner has node built in); on failure temporarily switch to `--outputjson` for diagnosis, do not turn off the gate | revert workflow commit |
| R7 | 3.13 leg exposes Textual/tree-sitter compatibility issues | CI red-light | venv already runs the full test suite on 3.13 (environment fact); tree-sitter `<0.26` upper bound already pinned | remove 3.13 include from matrix and note the reason in the workflow |
| R8 | Textual pilot timing flaky failures during parallel waves | Misjudged regression | subagent-workflow §III.3: rerun first to confirm; wave-5's two sub-agents limit acceptance commands to their own subset, full regression deferred to wave-6 | rerun |



---



## IX. Execution Readiness Checklist (per-wave acceptance command summary)



Unified form: PowerShell, interpreter `.venv\Scripts\python.exe`, based at the repo root. Each command passing returns exit code 0.



```powershell

# ---- Common (run every wave) ----

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

.venv\Scripts\python.exe -m pytest tests/ -q

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q



# ---- wave-1 plan-a (A3/A11/A18) ----

# The common commands above suffice (registries docstring + rule text, no behavior change)



# ---- wave-1 plan-b (A6/A17) ----

.venv\Scripts\python.exe -m pytest tests/test_dependency_groups.py -q



# ---- wave-1 plan-c (A5-①) ----

.venv\Scripts\python.exe -m tools.changelog check

# stats line "missing zh translation(s)" must be 0



# ---- wave-1 plan-d (A15) ----

# Common commands + reference integrity (manually confirm old-path grep zero hits):

#   Select-String -Path **\*.md -Pattern "fancy-sym-plans/roster.svg","keybinding-fix-wt-plans"



# ---- wave-2 plan-e (A1) ----

.venv\Scripts\python.exe -c "import yate.editor_lsp, sys; assert 'yate.editor_lsp.manager' not in sys.modules"

.venv\Scripts\python.exe -m pytest tests/test_architecture.py tests/test_lsp.py -q



# ---- wave-2 plan-f (A2) ----

.venv\Scripts\python.exe -m pytest tests/test_keyproto.py -q



# ---- wave-3 plan-g (A10 + flows migration) ----

.venv\Scripts\python.exe -m pytest tests/test_architecture.py tests/test_app_textual.py tests/test_explorer.py tests/test_changelog_view.py tests/test_prompt_completion.py -q



# ---- wave-3 plan-h (A16) ----

# Docs only: misc-rules exemption; manually verify bilingual pairs (docs README + themes bilingual + manual source declaration)



# ---- wave-4 plan-i (A8/A9/A20) ----

.venv\Scripts\python.exe -m pytest tests/test_config.py tests/test_action_table.py tests/test_prompt_completion.py tests/test_app_textual.py -q

# editor.py line-count re-check: (Get-Content yate\editor.py).Count



# ---- wave-4 plan-j (A13) ----

.venv\Scripts\python.exe -m pytest tests/test_extensions.py tests/test_registries.py tests/test_keymap_set.py -q



# ---- wave-5 plan-k (A4/A14/A5-②) ----

.venv\Scripts\python.exe -m pytest tests/test_changelog_tool.py -q

.venv\Scripts\python.exe -m tools.changelog check --require-zh   # after semantics fix, locally reproducible CI



# ---- wave-5 plan-l (A7) ----

.venv\Scripts\python.exe -m pytest tests/test_app_textual.py tests/test_app_explorer.py tests/test_app_terminal.py tests/test_app_panes.py tests/test_app_find.py -q



# ---- wave-6 (main agent wrap-up) ----

# Common three + manual smoke:

.venv\Scripts\python.exe -m yate --help

.venv\Scripts\python.exe -m tools.smoke_test --help

```



---



## X. Sub-Plan Index



Sub-plans are committed at [`repo-audit-fixes-plans/`](repo-audit-fixes-plans/overview.md) (master plan):



- wave-1: [`repo-audit-fixes-rules-docstring-plan-a.md`](repo-audit-fixes-plans/repo-audit-fixes-rules-docstring-plan-a.md) (main agent)·

  [`repo-audit-fixes-tests-guard-plan-a.md`](repo-audit-fixes-plans/repo-audit-fixes-tests-guard-plan-a.md) (sub-agent)·

  [`repo-audit-fixes-changelog-zh-plan-a.md`](repo-audit-fixes-plans/repo-audit-fixes-changelog-zh-plan-a.md) (sub-agent)·

  [`repo-audit-fixes-assets-plan-a.md`](repo-audit-fixes-plans/repo-audit-fixes-assets-plan-a.md) (sub-agent)

- wave-2: [`repo-audit-fixes-reexports-plan-b.md`](repo-audit-fixes-plans/repo-audit-fixes-reexports-plan-b.md) ·

  [`repo-audit-fixes-keyproto-plan-b.md`](repo-audit-fixes-plans/repo-audit-fixes-keyproto-plan-b.md) (both main agent)

- wave-3: [`repo-audit-fixes-flows-package-plan-c.md`](repo-audit-fixes-plans/repo-audit-fixes-flows-package-plan-c.md) ·

  [`repo-audit-fixes-docs-split-plan-c.md`](repo-audit-fixes-plans/repo-audit-fixes-docs-split-plan-c.md) (both main agent)

- wave-4: [`repo-audit-fixes-config-options-plan-d.md`](repo-audit-fixes-plans/repo-audit-fixes-config-options-plan-d.md) ·

  [`repo-audit-fixes-extension-rollback-plan-d.md`](repo-audit-fixes-plans/repo-audit-fixes-extension-rollback-plan-d.md) (both main agent)

- wave-5: [`repo-audit-fixes-ci-plan-e.md`](repo-audit-fixes-plans/repo-audit-fixes-ci-plan-e.md) (sub-agent)·

  [`repo-audit-fixes-test-split-plan-e.md`](repo-audit-fixes-plans/repo-audit-fixes-test-split-plan-e.md) (sub-agent)



Deferred / not-doing registry: A12 (plugin event subscription—independent feature task, plan first per the architecture-boundaries §IV callback-list mechanism); A19 (maintain status quo, re-evaluate merging `editor_sprites/chars/` when role count >40); A6-PEP735 (pending pip baseline ≥25.1); A11 code split (regex_backend / vim.py / diffview etc. await a separate initiative).



---



## XI. Execution Record (wave-6 backfill, 2026-10-07)



Gate measurements (worktree venv, Python 3.13): pyright **0 errors** / pytest full **0 failures** /

coverage **91.42%** (branch mode, `--cov-fail-under=75` passed) / architecture guard all green /

`python -m yate --help` smoke normal.



| Wave | Result | Commit |
|---|---|---|
| Plan | Master plan + 12 sub-plans committed (incl. §I F1–F5 fact corrections) | `0fb54d0` |
| wave-1 | plan-a rules/docstring (`9334a23`); plan-b dependency-group guard + tests README (`e97bec9`); plan-c translation clearing—measured **489 entries** (plan estimated 40+, grep truncation underestimated, cleared in full against the "zero-out" acceptance line) (`abae30c`); plan-d asset migration + pyright exclude (`3f7b3f7`) | 4 commits |
| wave-2 | plan-e re-export written exception + editor_lsp convergence (`27e5b2a`); plan-f keyproto closure (`304215a`); negative drill 3/3 intercepted | 2 commits |
| wave-3 | plan-g flows/ migration—root 23 → 14 `.py` (`7e928de`); plan-h doc division written down (`00f6b03`) | 2 commits |
| wave-4 | plan-i config split (310 lines) + yaterc.py (794 lines) + `:set` table-driven (`8b529d4`, deviates from D1/D2); plan-j extension setup snapshot-restore rollback (`a78d300`) | 2 commits |
| wave-5 | plan-k CI lint job + 3.13 leg + released-only `--require-zh` semantics (`6100df0`; **`--require-zh` removed from CI gate per user decision** (`36728aa`), kept as local opt-in); plan-l 5222-line test split into 9 files (`fb030fd`, 166-case multiset conserved) | 3 commits |
| wave-6 | Full gate + CHANGELOG absorbs 13 commits and adds translation (`e305421`/`94b6c7f`) + this section backfill | — |



**Deviation record** (all with measurement basis, declared in the corresponding commit messages):



- **D1** (plan-i consumer surface): the sub-plan listed 6 production imports; measured an additional **49** on the tests side

  `cfg.load_config` etc. `cfg.` attribute forms + 3 `test_cli` patch targets, all migrated.

- **D2** (plan-i/pyright strict): `_KNOWN_OPTIONS` and 3 other validation constants and

  `SET_OPTION_INDEX` / `SET_APPLY` / `SET_OPTIONS` renamed to public names—strict's

  `reportPrivateUsage` forbids cross-module private access, conflicting with the "zero ignore-comment" hard gate.

- **D3** (plan-k): `_missing_zh` → public `missing_zh` (same D2 reason);

  **`--require-zh` per user decision not entered into the CI gate** (`36728aa`), released-only semantics kept as local opt-in.

- **D4** (plan-l): did not create `test_app_screensaver.py` (original file had no screensaver cases);

  added `test_app_manual.py` / `test_app_lsp.py` / `test_app_render.py` not named in the plan

  (actual functional-domain partitioning; forcing the planned 5 named files would reach ~2700 lines, violating the ≤1200-line goal);

  term's 3 cases follow `_FakePty` into the terminal domain.

- **D5** (plan-d): `pb6_real_input_harness.py` docstring usage path updated along with the migration;

  `tools/probes/**` added to pyright `exclude` (one-time legacy probes not entering the strict gate).

- **A20 re-check**: `editor.py` still 907 lines (plan-i did not move out the setter), kept in the exemption list per plan-a registration.
