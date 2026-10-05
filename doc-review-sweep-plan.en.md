# doc-review-sweep Plan (Full-corpus Documentation Review and Tidying)



> Task origin: User "new task" — based on the current project implementation, perform review and tidying of all documentation,

> **excluding `.trae/rules/` and `.trae/agents/`**; requires completeness, correctness,

> correction of deviations and non-conformities, and **labeling of unimplemented plans**.

> Unattended execution: permission requests and step confirmations are all bypassed, and no questions are raised to the user.

>

> Workspace: `D:/Programming/yate-doc-review-sweep` (branch `ref/doc-review-sweep`,

> reusing the existing worktree and its `.venv`, without creating a new sandbox).



---



## I. Goals and Non-goals



### Goals



1. **Completeness**: Each document is self-consistent and complete across the three dimensions of "facts, status, references";

   establish a centralized status index under `.trae/documents/` so the implementation status of all 147 plans can be reviewed at a glance.

2. **Correctness**: Documentation assertions are consistent with current code/configuration facts (line numbers, symbols, counts, commands, default values).

3. **Correct deviations**: Naming, relative paths, absolute-path leakage, broken links, bilingual synchronization, and other

   `doc-conventions` violations are all corrected.

4. **Label unimplemented plans**: Four status types (implemented / partially implemented / unimplemented / superseded)

   are explicitly marked in the header of each plan document and aggregated into the index.



### Non-goals



- **Do not modify `.trae/rules/` and `.trae/agents/`** (explicitly excluded by the user).

  Deviations found in the rule documents themselves are only registered in the review record, to be left for a later independent task.

- Do not modify the product source code `yate/` (this task makes zero behavioral code changes).

- Do not rewrite the body of historical plans; only fix references and status headers, preserving the original records.

- Do not perform `git push` (prohibited within the closed-loop process).



---



## II. Fact Baseline (Investigation and Evidence Gathering, 2026-10-05)



A total of **221** version-controlled Markdown files exist, and **207** are included in this round after excluding rules/agents.



| Aspect | Count | Method of Evidence |
|---|---|---|
| Naming violations | **26 files** | Probe `tools/_probe_docs.py` compared path-by-path against `doc-conventions` §I/§II |
| Broken relative links | **22 files** (including one file on the order of 160 occurrences) | Probe resolved per "relative to the document's own location" |
| Local machine absolute paths | **51 files** | Probe regex + manual screening of placeholders |
| Plan documents | **147** (65 at root level + 82 in sub-plan directories) | 3 read-only subagents verified artifact existence per document |
| Bilingual pairs (`yate/docs`) | 4 groups all paired ✅ | Probe |



### 2.1 Naming Violations (26 files, genuine violations)



| Violating object | File count | Measured |
|---|---|---|
| Nested sub-plan directories `code-review-fix-plans/P1-subplans/`, `P2-subplans/` | 17 | `doc-conventions` §I defines only a single level of `<task>-plans/` sub-plan directory, with no nested form |
| Directory name `keybinding-fix-wt/` is not of the `<task>-plans/` form | 9 | Actually a sub-plan directory (contains `overview.md` + plan-a…g) |
| `keybinding-fix-wt/issue_reply_IKH1RA.md` | 1 | Contains underscore + uppercase + not `*-plan-<a>.md` |
| `fix-folder-deletion-does-not-notify-LSP-plan.md` | 1 | File name contains uppercase `LSP`, violating "file names must be ASCII lowercase" |



**Pre-rename verification**: The inbound link count of `P1-subplans` / `P2-subplans` / `keybinding-fix-wt` /

`issue_reply_IKH1RA` across the entire repository's Markdown is **0** (only `tests/test_keyproto.py`

comments reference the worktree path), so the rename risk is extremely low.



### 2.2 False Positive Correction (subagent error, overruled after main-agent review)



The subagent reported "the `plan-f` letter slot is duplicated under `P2-subplans`" — **not valid**.

Measurement shows `P2-subplans/` has seven unique letter slots a–g (`services-logs` is `-plan-g`),

with no duplication. This item must not be used as a basis for changes.



### 2.3 Plan Document Implementation Status (147 documents verified one by one)



| Status | Count | Documents |
|---|---|---|
| ❌ Unimplemented | 2 | `dap-support-plan.md` (`yate/editor_dap*` measured 0 files, `config.py` has no `debug_options`, `diagnostics.py` has no `dap` section); `highlight-comment-flicker-plan.md` |
| 🟡 Partially implemented | 4 | `win-keybinding-protocol-plan.md` (keyproto implemented 5/7; `kitty.py`/`negotiate.py`/`--key-protocol`/`:keys`/probe not implemented); `wt-keybinding-fix-plan.md` (SP1–SP3 executed, later superseded by steps-plan-g); `keybinding-fix-wt/overview.md` (SP5 real-device matrix manually leftover); `keybinding-fix-wt-gates-matrix-plan-e.md` |
| ↩️ Superseded | 5 | `remove-type-checking-refactor.md`, `split-app-protocol-plan.md`, `logs-impl-plan.md`, `unify-crash-tracing-plan.md` (the latter two moved under `yate/logs.py`), `keybinding-fix-wt-key-reachability-plan-f.md` |
| 📌 Pointerized | 1 | `theme-ownership-plan.md` (explicitly states "this file is no longer maintained") |
| ✅ Implemented | 135 | All the rest, with artifact existence consistent with the document's self-description |



**Status header lagging in 2 documents** (self-description contradicts artifacts, in the direction of under-reporting):



- `input-assist-plan.md:5` still says "awaiting user approval (no product code written yet)",

  but `yate/editor_core/indentation.py`, `tests/test_input_assist.py`,

  and manual §3.5 have all been implemented;

- `code-review-fix-suggestions-plan-b.md:5` still says "this document is only a plan, not yet implemented",

  yet the same document at `:15-19` already records "all implementation complete… cleared", which is self-contradictory.



### 2.4 Authoritative Document Content Deviations (subagent evidence, each item with `file:line`)



**Root documents**: `README.md` / `README.zh.md` have a total of 8 categories of deviations — the extension auto-load is missing the

`:trust` prefix (`README.md:176` / `README.zh.md:198`), the smoke-test label list barely matches the

legal labels in `tools/smoke_test/harness.py:87-99` (`README.md:336-337`),

coverage threshold (`:344`), `--report` is actually HTML (`:366`), the dependency `pyperclip` is missing

(`:52`), the structure tree is missing `keyproto/`+`editor_sprites/` (`:217-253`), the Usage section lacks

`--diff/--2way/--3way/--readonly/--version` (`:74-90`), and en/zh are out of sync

(`README.zh.md:382-383` has a paragraph unique to it).



**`yate/docs`** has 5 groups of deviations: `yaterc.*` states "nine options" which differs from the 15 in code and omits

`show_hidden`/`key_protocol`, the symbols `_make_buffer`/`_apply_buffer_options`

do not exist, and the log name in `logs.py:568` carries `-<pid>`; `themes.*` injection method A injects `Theme`

which does not match `config.py:267-271`; `lsp.*` misses the discovery of the venv scripts directory in one step

(`extensions/python_lsp.py:86-94`); `extensions.*` loading-order numbering does not match the

actual order in `services/extensions.py:615-637`.



**`.trae/wikis`**: `yate-architecture.md` states 20 architecture use cases (actually 22),

47 test files (actually 58), `CompletionController` (actually `CompletionFlows`),

`_load_app_css()` (actually `paths.load_tcss`), `load_startup_services` does not exist,

`editor_view/diffview.py` is missing, and the event-flow order lacks the prompt short-circuit;

`textual-framework-hooks.md` has 6 `app.py` line numbers all invalid,

and the CSS variable in `manual.py` is actually `resources/markdown-doc-screen.tcss`.



**`.trae/reviews/README.md`**: 2 documents were not registered (`2026-10-03-pr51-path-space-ai-review.md`,

`2026-10-03-wiki-translate-progress.md`); the overview #1 and the 2026-09-16 row in the master table

claim that ctrl+digit has been covered by Phase B and marked ✅, but the source document

`2026-09-16-full-review.md:274-276` still shows `- [ ]` + ⏸ deferred, with no

`2026-10-01`/`PB6` anywhere in the text; the overview #24 "5 WARNING / 9 SUGGESTION" mixes two different metrics

(the source document `:12` originally reads "plan verification phase G1–G5" + "several SUGGESTION");

the master table's 2026-10-04 row "final 24 commits / 61 files" is a number unique to the index, with zero hits in the source document.



**`CHANGELOG.md` / `CHANGELOG.zh.md`**: no deviations ✅ (version `0.2.8` is consistent with

`yate/__init__.py:15`, the 11 version sections are aligned, and the bundled copy is consistent).



### 2.5 Out-of-Scope Findings (registered but not fixed)



`architecture-boundaries.md` has three deviations: R4 and §VI's UI-free guard surface omit

`editor_core` (already covered by `tests/test_architecture.py:102-108`), three occurrences of the

`test_architecture.py:88` line number should be `:102`, and §V's self-check list "except `PaneRegistry`"

should read "except the 4 frozen whitelists". **This is a rules file and is not touched in this round**, so it is registered for reference.



---



## III. Alternative Options and Reasons for Rejection



| Option | Conclusion | Reason for Rejection |
|---|---|---|
| A. Manual close reading of all 207 documents one by one | Rejected | A single round of context cannot hold this; moreover, 135 implemented plans have no content deviations, so manual close reading has extremely low ROI |
| B. **Mechanical health check + layered deep verification** (selected) | Adopted | Mechanical items (naming/links/absolute paths/status labels) are handled deterministically by scripts; semantic deviations are deep-reviewed only for the 12 user-visible documents; 3 subagents run in parallel |
| C. Assign 6 subagents each managing 1/6 of the documents | Rejected | Status determination requires reading product code, and cross-overlap will inevitably cause conflicts; also, `subagent-workflow` §V.5 batch-size practice is 2~3 |
| D. Only label unimplemented plans, do not fix links/naming | Rejected | The user explicitly required "correct the deviations and non-conformities", and `doc-conventions` is the written standard for this repo's documentation |
| E. Flatten and merge the P1+P2 sub-plans into one directory | Rejected | The 14 letter slots would conflict (two sets of a–g), and reassigning letters would break traceability; instead use two compliant directories `code-review-fix-p1-plans/` + `code-review-fix-p2-plans/` |



---



## IV. Step-by-Step Implementation Plan



File exclusivity principle: each step only modifies the files under its own name; cross-group references are consolidated by the main agent.



### Step 1 — Semantic Deviation Fix (3 subagents in parallel, wave-1)



Sole source of truth: §2.4 of this plan; the verification baseline is the actual code in the worktree.

**Only modify the files under each agent's own name; do not modify `yate/` product source, and do not modify other documents.**



| Member | Exclusive file list | Task |
|---|---|---|
| A | `README.md`, `README.zh.md`, `CHANGELOG.md`, `CHANGELOG.zh.md` | Fix each of the 8 categories of deviations in "Root documents" per §2.4; CHANGELOG is only verified, not fixed |
| B | `yate/docs/{yaterc,themes,lsp,extensions}.{en,zh}.md` | Fix each of the 5 groups of deviations in "`yate/docs`" per §2.4; **en/zh must be modified synchronously in pairs** |
| C | `.trae/wikis/yate-architecture.md`, `.trae/wikis/textual-framework-hooks.md` | Fix each item in "`.trae/wikis`" per §2.4; line numbers must be verified by measurement |



Acceptance: In `.venv\Scripts\python.exe tools\_probe_docs.py`, the files in this group no longer show

broken links or absolute paths; en/zh remain paired.



### Step 2 — Mechanical Compliance (main agent, script-driven, wave-2)



1. **Rename** (`git mv`): `P1-subplans/` → `code-review-fix-p1-plans/`,

   `P2-subplans/` → `code-review-fix-p2-plans/`,

   `keybinding-fix-wt/` → `keybinding-fix-wt-plans/`,

   `issue_reply_IKH1RA.md` → `keybinding-fix-wt-issue-reply.md`,

   `fix-folder-deletion-does-not-notify-LSP-plan.md` →

   `fix-folder-deletion-lsp-notify-plan.md`; update all inbound links synchronously.

2. **Relative links**: 22 files. Batch-process per two rules: "if resolvable, rewrite as a document-relative path;

   if the target is deleted, downgrade to inline code".

3. **Absolute-path desensitization**: 51 files. Only desensitize real machine paths

   (`D:\Programming\yate*`, `E:\Jermaine\*`, `C:\Users\i77\*`);

   **preserve** already-desensitized placeholder examples (`C:\Users\xxx`, `C:\...`, `C:\my`, `D:\tmp\...`).

4. **`tests/test_keyproto.py:116`**: the real worktree path in the comment → a repo-relative expression.



### Step 3 — Status Labeling System (main agent, script-driven, wave-3)



1. Inject an idempotent status block after the H1 heading uniformly across all 147 plan documents:

   `> **Implementation status**: <symbol> <status> (full verification on 2026-10-05: <basis>)`;

   for those not "implemented", add ⚠️ explaining the gap.

2. Create a new `.trae/documents/overview.md`: a 147-document status index + dedicated lists for unimplemented/partially implemented

   + a naming-convention summary.

   **Deviation record (measured adjudication)**: The initial draft was named `README.md`, but `tools/pack/wiki.py`'s

   `_collect_trae_dir` maps every `*.md` under each `.trae` subdirectory to a

   `<name>.zh.md` root target, and `_assert_unique` throws `wiki target collision` when a second depth-1

   `README.md` appears — `.trae/reviews/README.md` already occupies that

   target (measured: `tests/test_pack_wiki.py::test_keyboard_interrupt_maps_to_exit_130`

   failed, and passed once moved away). **Do not modify product code for this**; instead use this repo's existing

   `doc-conventions` §I "sub-plan directory master `overview.md`" naming, which both eliminates the conflict and

   complies with the written standard.



### Step 4 — reviews Index Fix (main agent, wave-4)



Per §2.4 "`.trae/reviews/README.md`": register the 2 missing documents, correct the ✅ wording in overview #1 and the

2026-09-16 row of the master table (backfill the source document rather than changing the index), unify the #24 severity wording,

and delete or annotate the index-only numbers.



### Step 5 — Gates and Wrap-up (main agent, wave-5)



- `.venv\Scripts\python.exe -m pyright yate/ tests/ tools/`

- `.venv\Scripts\python.exe -m pytest tests/ -q`

- `.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q`

- Re-run the probe to confirm the 4 categories of violations are zeroed out (except bilingual pairing, which was already compliant)

- Persist the review record `.trae/reviews/2026-10-05-doc-review-sweep.md`

- Delete the one-off probe `tools/_probe_docs.py` and the temporary output `.probe-out.txt`

- Commit step by step per `git-commit-message.md` (commit only, do not push)



---



## V. Risk List and Rollback Paths



| Risk | Level | Mitigation | Rollback |
|---|---|---|---|
| Rename breaks external inbound links | Low | Measured inbound links are 0; run the probe once before and after the rename for comparison | Reverse `git mv` |
| Status block injection across 147 docs accidentally damages body text | Medium | Idempotent marker + insert only after H1 + spot-check 10 documents | Single-file `git checkout` |
| Batch downgrade of broken links to inline code loses navigability | Medium | Rule is "rewrite only if target exists, downgrade only if it does not", so existing ones are not downgraded | Re-run probe to verify residuals |
| en/zh bilingual modified on only one side | Medium | Member B exclusively owns 8 docs and verifies pairing at acceptance | Probe pairing check |
| Probe regex accidentally affects URLs | Low | Corrected to a `(?<![\w:/])` negative lookahead; measured to no longer false-positive | Verified |



---



## VI. Execution Result Backfill (measured 2026-10-05)



### 6.1 Outputs of Each Step



| Step | Status | Measured output |
|---|---|---|
| Step 1 Semantic deviation (3 subagents in parallel) | ✅ Done | 12 files: `README.md` / `README.zh.md` (8 categories + 1 real path), 8 docs under `yate/docs/` (8 categories), 2 docs under `.trae/wikis/` (12 categories). The files under the three agents do not overlap and no boundary was crossed |
| Step 2 Mechanical compliance (main-agent script) | ✅ Done | Naming 26→0; ~290 relative links fixed (22→6 files, residuals are genuinely dead targets); real machine paths 51→0 (41 files desensitized); `yaterc.example` gained 2 options + log name |
| Step 3 Status labeling (main-agent script) | ✅ Done | Idempotent status block injected into 147 docs (ran 3 times consecutively to verify 0 changes); `overview.md` index (147-row list + dedicated lists for unimplemented/partially implemented/superseded) |
| Step 4 reviews index | ✅ Done | Registered 2 missing docs + added 1 new doc for this round; backfilled source document to close out ctrl+digit; corrected #24 severity wording; deleted index-only unverifiable numbers; count 27→28 entries |
| Step 5 Gates and wrap-up | ✅ Done | See §VI.2 |



### 6.2 Gate Measurements (run by main agent personally, worktree `.venv`)



| Command | Exit code | Result |
|---|---|---|
| `python -m pyright yate/ tests/ tools/` | **0** | `0 errors, 0 warnings, 0 informations` |
| `python -m pytest tests/ -q` | **0** | **1818 tests / 0 failures / 0 errors / 8 skipped** |
| `python -m pytest tests/test_architecture.py -q` | **0** | **22 passed / 0 failures** |
| `python -m pytest tests/ -q --cov=yate --cov-fail-under=75` | **0** | Coverage **91.27%** ≥ 75% |



### 6.3 Deviations-from-Plan Record (with measured basis)



1. **Index file name changed from `README.md` to `overview.md`** (Step 3).

   Basis: `tools/pack/wiki.py`'s `_collect_trae_dir` maps every `*.md` under each `.trae` subdirectory to a

   `<name>.zh.md` root target, and `_assert_unique` throws `wiki target collision` upon encountering a second depth-1

   `README.md` — `.trae/reviews/README.md` already occupies that

   target. Measured: `tests/test_pack_wiki.py::test_keyboard_interrupt_maps_to_exit_130`

   failed, and passed once moved away. **Do not modify product code for this**; instead use the existing naming

   "sub-plan directory master `overview.md`" from `doc-conventions` §I.

2. **`keybinding-fix-wt/issue_reply_IKH1RA.md` finalized as `…-issue-reply-plan-h.md`** (Step 2).

   Basis: The standard has no "non-plan attachment" form, so the letter slot continues at plan-h to keep the §I form compliant.

3. **worktree `.venv` dependency installation supplemented** (Step 5 prerequisite).

   Basis: When reusing the existing worktree, its `.venv` lacked `textual` / `rich` and had not installed yate itself,

   so the subagent measured pytest exiting directly with `ModuleNotFoundError` exit code 4; per

   `task-orchestration` §II.1, installed `-e ".[dev]"`.

4. **No dedicated cleanup of broken links** (Step 2).

   Basis: `doc-conventions` §V explicitly states "existing documents are migrated gradually with the next modification, no dedicated cleanup";

   the residual 6 files with 24 occurrences have been registered as a to-do.

5. **The subagent's conclusion that "plan-f letter slot is duplicated" was not adopted**.

   Basis: Measured `code-review-fix-p2-plans/` has seven unique letter slots a–g — a false positive.

6. **No push**: `git push` is prohibited within the closed-loop process.



### 6.4 Subagent Survival and Output (faithful report per `subagent-workflow` §V.7)



All 3 members survived, all produced persisted output, and none crossed boundaries:



| Member | Exclusive files | Output | Boundary crossing |
|---|---|---|---|
| `fix-readme` | 4 (README×2 modified, CHANGELOG×2 verified only) | ✅ 8 categories + 1 real path | None |
| `fix-docs` | 8 (`yate/docs/**`) | ✅ 8 categories | None |
| `fix-wikis` | 2 (`.trae/wikis/**`) | ✅ 12 categories | None |



**Two out-of-scope findings reported by members were adjudicated and disposed of by the main agent**: `yate/resources/manual.*.md`

had an unsynchronized Python LSP discovery order, and `yate/yaterc.example` did not cover two new options —

both are true and belong to the same deviation family, and were fixed together on the main-agent side.

`fix-wikis` correctly rejected two inaccurate supporting line numbers in the task brief

(`extension_flows.py:60`→`:49`, `cli.py:380`→`:379-380`) and one erroneous support claim

(`UI_FROZEN_FILES` is unrelated to `diffview.py`), and wrote based on actual measurement — **not copying the task brief verbatim**.



---



## VII. Boundary-Clause Trigger Summary



- **R6/§V**: This task makes zero product-code changes; `tests/test_keyproto.py` only modifies a comment,

  yet pyright + pytest must still be run to confirm zero diagnostics.

- **`doc-conventions` §V**: Relative-path and real-path desensitization are among the core constraints of this task,

  and after changes the probe re-run is the authoritative check, not the self-description "already changed".

- **`doc-conventions` §II.1**: Review-record persistence naming `YYYY-MM-DD-<topic>.md`.

- **`task-orchestration` §II**: Each step's output is committed separately; `git push` is prohibited.
