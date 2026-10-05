# Full Documentation Review (doc-review-sweep) — 2026-10-05


> **Scope**: All version-controlled Markdown in the repository (**221 files**), **excluding** `.trae/rules/`

> and `.trae/agents/` (explicitly excluded by the user), with **207 files** actually included.

> **Method**: Mechanical health check (naming / relative links / absolute paths / bilingual pairing) + semantic deep verification on 12 user-visible

> documents (3 read-only subagents verifying files in parallel) + per-file evidence gathering on implementation status of 147 plan documents.

> **Reference baseline**: the actual code in worktree `ref/doc-review-sweep`, not the documents' own narratives.

> Plan and per-item disposition see [`../documents/doc-review-sweep-plan.md`](../documents/doc-review-sweep-plan.md);

> plan status summary entry see [`../documents/overview.md`](../documents/overview.md).

>

> This document is a **read-only factual record** (`doc-conventions` §二.1), recording only findings and verification conclusions.



---



## I. Mechanical Health Check Results



| Check item | Before remediation | After remediation | Verdict |
|---|---|---|---|
| Naming violations (`doc-conventions` §一/§二) | **26 files** | **0** | ✅ Zeroed out |
| Broken relative links | **22 files** | **6 files** | 🟡 Only genuinely broken targets remain (see §四) |
| Real machine-local paths (§五) | **51 files** | **0** | ✅ Zeroed out |
| Redacted placeholder examples (retained per §五) | — | 12 files | ✅ Within scope |
| `yate/docs` bilingual pairing | 4 groups all paired | 4 groups all paired | ✅ Always compliant |



### 1.1 Naming Violations (26 files → 0)



| Violation | File count | Disposition |
|---|---|---|
| `code-review-fix-plans/P1-subplans/`, `P2-subplans/` nested subplan directories (the spec defines only one level of `<task>-plans/`) | 17 | Eliminate nesting: first rename to `code-review-fix-p1-plans/` / `code-review-fix-p2-plans/`, then promote to `.trae/documents/` direct subplan directories; relative references in 16 documents rolled back one level |
| `keybinding-fix-wt/` directory name not in `<task>-plans/` form | 9 | → `keybinding-fix-wt-plans/` |
| `keybinding-fix-wt/issue_reply_IKH1RA.md` (underscore + uppercase + not `*-plan-<a>.md`) | 1 | → `keybinding-fix-wt-issue-reply-plan-h.md` (letter slot continued after plan-h) |
| `fix-folder-deletion-does-not-notify-LSP-plan.md` (filename contains uppercase) | 1 | → `fix-folder-deletion-lsp-notify-plan.md` |



All renames **preserved directory depth** (except the two promoted directories); inbound links were fully synced via script and the probe was re-run to verify.



### 1.2 Relative Links (22 → 6 files)



Approximately **290 occurrences** were fixed, by three mechanically determinable categories:



1. **Written as repo-root-relative** (e.g. `[x](yate/cli.py#L95)` under `.trae/documents/`) → rewritten to document-relative;

2. **Missing one level of `../`** (e.g. `../../yate/diagnostics.py` landing in `.trae/yate/`) → add one level;

3. **Cross-directory same-name files / pre-rename old names** (`code-review-fix-suggestions-plan-b.md`,

   `plan_A_assembly.md` → `editor-refactoring-assembly-plan-a.md`) → point to the real path.



**The remaining 6 files are genuinely broken targets**, retained as-is per `doc-conventions` §五 "legacy documents migrate gradually with the next edit, **no dedicated cleanup**", and registered as todos (see §四).



---



## II. Semantic Drift (User-Visible Documents, 12 files)



Three read-only subagents verified in parallel by non-overlapping file splits; the lead agent re-reviewed each piece of evidence.



### 2.1 Root Documents (`README.md` / `README.zh.md`; `CHANGELOG.*` verified **no drift**)



| # | Drift | Evidence | Disposition |
|---|---|---|---|
| 1 | Extension auto-loading omits the `:trust` prerequisite | `extensions.py:621-633` skips and warns for untrusted workspaces | Add bilingual note |
| 2 | Smoke-test tag list barely matches valid tags (writing `--tag misc` raises SystemExit) | `tools/smoke_test/harness.py:87-99` has 11 valid; `:514-520` exits on unknown tag | Bilingual: change to code truth + explain `misc` is a primary-tag fallback, `slow` is a boolean switch |
| 3 | Coverage threshold "actions >=50%" does not exist | `report.py:332` both share 60% | Bilingual: change to share 60% |
| 4 | `--report` described as machine-readable | `tools/smoke_test/cli.py:66-69` is a standalone HTML | Bilingual: distinguish `--json` / `--report` |
| 5 | Dependency list omits `pyperclip` | `pyproject.toml:12-15` | Bilingual: add it |
| 6 | Structure tree omits `keyproto/` `editor_sprites/` `*_flows.py`, `resources/` explanation incomplete | Directory measured | Bilingual: add it |
| 7 | Usage lacks `--diff` `--2way` `--3way` `--readonly` `--version`, `:diff` | `cli.py:64,72-77,161-163,180-200`; `commands.py:365` | Bilingual: add them |
| 8 | en/zh out of sync (Chinese side has an extra changelog paragraph lacking resource-fallback explanation) | `editor_view/manual.py:47-59` | **Add to English side** (keep Chinese side) |
| 9 | `cd d:\Programming\yate-pack-wiki` real path | §五 violation | → `cd <checkout>` |



### 2.2 `yate/docs` Bilingual Manuals (8 files)



| # | Drift | Evidence | Disposition |
|---|---|---|---|
| 1 | yaterc claims "only nine options", actually 15 | `config.py:60-64` + 5 table entries | Change to wording without hardcoded number |
| 2 | yaterc lacks `show_hidden` / `key_protocol` | `config.py:631-638` / `:70,151,577-584` | Bilingual: add two lines |
| 3 | yaterc points to `_make_buffer` / `_apply_buffer_options` (do not exist in repo) | actually `session.py:72-83`'s `make_buffer` / `apply_buffer_options` | Bilingual: point to `yate/session.py` |
| 4 | yaterc log name lacks `-<pid>` | `logs.py:568-571` | Bilingual: fix |
| 5 | themes claims method A injects `Theme` + `register_theme` | `config.py:267-271` only injects `register_theme` | Bilingual: change wording, align with `yaterc.*` |
| 6 | lsp Python server discovery order misses the venv scripts directory step | `extensions/python_lsp.py:37-50,86-94` | Bilingual: add step 3 (3 steps → 4 steps) |
| 7 | extensions claims "load order is number order", but `--ext-dir` is actually first | `services/extensions.py:615-637` | Bilingual: change to real sequence |
| 8 | extensions `:trust` omits that symlink workspaces are rejected | `extension_flows.py:79-88` | Bilingual: add a sentence |



**Collateral fixes (subagent proactively reported, lead agent adjudicated)**: `yate/resources/manual.{en,zh}.md`

also had a 3-step Python LSP discovery order, the same drift as §2.2-6, now synced to 4 steps;

`yate/yaterc.example` did not cover `show_hidden` / `key_protocol`, and its example log name

also lacked `-<pid>`; all three were filled in together.



### 2.3 `.trae/wikis` (2 files)



| Drift | Evidence | Disposition |
|---|---|---|
| Architecture use case written as 20 (actually 22) | `tests/test_architecture.py` measured 22 `def test_*` | Change to 22, verification date changed to 2026-10-05 |
| Test file count written as 47 (actually 58) | `tests/` measured 58 `test_*.py` | Change to 58 |
| `CompletionController` (no such symbol in repo) | `completion.py:51 class CompletionFlows`; `editor.py:342` | Change to `CompletionFlows` |
| `_load_app_css()` (no such function in repo) | `app.py:32,82-83` uses `paths.load_tcss("app.tcss")` | Change to `yate.paths.load_tcss` |
| `editor.py::load_startup_services` (does not exist) | actually `editor.py:433-434` → `extension_flows.py:49,104`; headless `cli.py:379-380` | Replace and add headless |
| `extensions/` line counts C# highlighting as an extension | `yate/extensions/` only has `python_lsp.py` + 6 `*.py.example`; C# belongs to the built-in syntax layer | Change to accurate wording |
| §3 `editor_view/` table missing `diffview.py` | `editor_view/diffview.py:233,520,528` | Add row |
| §4 event-flow order inconsistent with code and missing prompt short-circuit | `editor.py:553-645` actual dispatch order | Rewrite by measured order + add 9-row dispatch-order table |
| Module list missing `keyproto/frames.py`, `services/clipboard.py`, `editor_core/{diff,indentation,textobjects}.py`, `dist_meta.py`, `tools/translate/`, R6 flow module family | Directory measured | Add in |
| `textual-framework-hooks.md` **6 `app.py` line numbers all broken** | Measured one by one: `ENABLE_COMMAND_PALETTE` 46, `get_driver_class` 65, `on_event` 224, `get_theme_variable_defaults` 282, `action_quit` 298, `execute_action("quit")` 306 | All updated, verification date changed to 2026-10-05 |
| `$doc-hit-*` variable attribution error | Actually in `resources/markdown-doc-screen.tcss:51,54`, loaded by `manual.py:183` | Point to resource file |
| Theme-bridge variable line number `theme.py:618-619` | Measured `:645-646` | Fix |



---



## III. `.trae/reviews/` Index Verification



| Finding | Disposition |
|---|---|
| **2 documents unregistered**: `2026-10-03-pr51-path-space-ai-review.md`, `2026-10-03-wiki-translate-progress.md` | Quick-view table adds #26 / #27, round master table adds 2 rows, count updated from "11 unclosed items" to "27 entries: 12 unclosed / 14 closed / 1 partially closed" |
| Quick-view #1 and master-table 2026-09-16 row claim ctrl+digit is ✅, but source document `2026-09-16-full-review.md:274-276` still has `- [ ]` + ⏸ deferred, with no `2026-10-01`/`PB6` anywhere in the text | **Backfill source document** (review records are read-only factual documents; closure evidence must land in the source document): add ✅ closure note, stating win32-input-mode landed, PB6 real-device frame `[49;2;0;1;40;1_` 12/12 PASS, legacy limitation already marked by PB4, residue merged into quick-view #10 |
| Quick-view #24 severity口径 (caliber) mixed ("5 WARNING" comes from source doc's "plan-verification phase" qualifier, "9 SUGGESTION" was summed by the index itself) | Change to match source doc: `0 CRITICAL / 5 WARNING (plan-verification phase G1–G5) / several SUGGESTION (18 in total line by line: G1–G8 + H1–H10)` |
| Master-table 2026-10-04 row's "final 24 commits / 61 files / +3597 −257" is an **index-exclusive number** (zero hits in source doc and fix plan) | Remove unverifiable numbers, retain the review-time value recorded in the source document |



**False-positive correction**: Subagent reported "letter slot `plan-f` duplicated under `P2-subplans`" — **does not hold**.

Measurement shows the directory has seven unique letter slots a–g (`services-logs` is `-plan-g`), no duplication,

so no change was made on this basis (`subagent-workflow` §五.6: only trust on-disk results and review evidence).



---



## IV. Plan Document Implementation Status (147 files, per-file evidence)



| Status | Count | Items and basis |
|---|---|---|
| ❌ **Not implemented** | **2** | `dap-support-plan.md` (`yate/editor_dap*` measured zero files, `extensions/python_dap.py` and `yate/docs/dap.*.md` do not exist, `config.py` has no `debug_options`), `highlight-comment-flicker-plan.md` (no dedicated artifacts) |
| 🟡 **Partially implemented** | **4** | `win-keybinding-protocol-plan.md` (`keyproto/` landed 5 modules; `kitty.py` / `negotiate.py` / `--key-protocol` / `keys` command / `tools/probe_keys.py` not landed), `wt-keybinding-fix-plan.md` (SP1–SP3 executed, remainder taken over by steps-plan-g), `keybinding-fix-wt-plans/overview.md` and `keybinding-fix-wt-gates-matrix-plan-e.md` (SP5 three-terminal real-device manual matrix not executed, i.e. quick-view #10) |
| ↩️ **Superseded** | **7** | `remove-type-checking-refactor.md`, `split-app-protocol-plan.md`, `logs-impl-plan.md`, `unify-crash-tracing-plan.md` (the latter two implementations migrated to `yate/logs.py`), `keybinding-fix-wt-plans/keybinding-fix-wt-key-reachability-plan-f.md` (root-cause hypothesis falsified by probe), `theme-ownership-plan.md` (explicitly "no longer maintained"), `editor-refactoring-plans/overview.md` |
| ✅ **Implemented** | **134** | Document self-description consistent with code artifacts |



**Status headers were stale for 2 files** (self-description contradicting artifacts, in the direction of under-reporting): `input-assist-plan.md`

(still says "awaiting user approval, no product code written yet", but `editor_core/indentation.py`,

`tests/test_input_assist.py`, bilingual manual §3.5 are all landed);

`code-review-fix-plans/code-review-fix-suggestions-plan-b.md`

(still says "plan only, not implemented", yet a later record in the same doc says "all implementation complete").



**Disposition**: all 147 files uniformly injected with a retrievable status block (idempotent, re-run three times to verify 0 changes),

summary entry `.trae/documents/overview.md`.



---



## V. Todos (Not Handled This Round, with Reasons)



1. **6 documents, 24 broken links**: targets already deleted or outside the repo —

   `yate/app_features/*` (removed by layering refactor, see `dap-support-plan.md` 13 places,

   `changelog-plan.md` 3 places, `wq-safety-plan.md` 3 places, `typing-flicker-debounce-plan.md` 1 place),

   `yate/crash.py` (`pytest-isolation-plan.md` / `setup-defaults-plan.md` 1 place each),

   `.venv/Lib/site-packages/textual/widget.py` (`typing-flicker-debounce-plan.md` 1 place),

   `../changes.diff` (`wq-safety-plan.md` 1 place).

   **Reason**: `doc-conventions` §五 explicitly states "legacy documents migrate gradually with the next edit, no dedicated cleanup";

   bulk-downgrading to inline code would lose the historical hint that "an artifact once existed here".

2. **3 one-off scripts inside `keybinding-fix-wt-plans/`** (`win32im_probe.py`,

   `pb6_real_input_harness.py`, `verify_matrix.ps1`): these are plan-evidence attachments rather than documents,

   with no corresponding form in `doc-conventions`, retained in place.

3. **3 drifts in `.trae/rules/architecture-boundaries.md`** (user explicitly excluded rules this round):

   ① R4 and §六 UI-free guard surface omit `editor_core` (`tests/test_architecture.py:102-108`

   already includes it); ② three occurrences of `test_architecture.py:88` line number should be `:102`;

   ③ §五 self-check list "except `PaneRegistry`" should be "except 4 frozen whitelist classes".

   Suggest opening a separate task to handle.

4. **`tests/test_app_textual.py::test_type_save_find_help_keymap` timing-related flakiness**:

   running with `--cov` produced 1 `ScreenStackError` (`app.py:252 poll_idle` screensaver polling racing with

   screen teardown). Re-ran alone 3 times consecutively all green, full run with coverage also all green,

   judged as **pre-existing flakiness under coverage slowdown**, not introduced this round (zero product-code changes this round),

   per `subagent-workflow` §三.3 no assertion change.



---



## VI. Measured Gate (Run by Lead Agent Personally, worktree `.venv`)



| Command | Exit code | Result |
|---|---|---|
| `python -m pyright yate/ tests/ tools/` | **0** | `0 errors, 0 warnings, 0 informations` |
| `python -m pytest tests/ -q` | **0** | **1818 tests / 0 failures / 0 errors / 8 skipped** (JUnit XML source) |
| `python -m pytest tests/test_architecture.py -q` | **0** | **22 passed / 0 failures** |
| `python -m pytest tests/ -q --cov=yate --cov-fail-under=75` | **0** | coverage **91.27%** ≥ 75% (TOTAL 13126 statements / 928 miss) |



**Environment drift record**: When reusing the existing worktree `D:/Programming/yate-doc-review-sweep`, its `.venv` was found to be

**incomplete** (missing `textual` / `rich`, and yate itself not installed). Subagent measured

`.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q` directly

raised `ModuleNotFoundError` exit code 4. Per `task-orchestration` §二.1 installed

`.venv\Scripts\python.exe -m pip install -e ".[dev]"`, self-proved

`yate.__file__` points to this worktree, and the gate could only run after `textual 8.2.8` was in place.
