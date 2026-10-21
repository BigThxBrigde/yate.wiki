# ext-enh-review-fixes-plan.md — Extension System Enhancement Branch Review Fixes Plan

> Source review record: [../reviews/2026-10-13-extension-system-enhance.md](../reviews/2026-10-13-extension-system-enhance.md)

> Branch: `enh/extension-system-enhance` (worktree `yate-extension-system-enhance`)

> Date: 2026-10-13

## I. Goals and Non-Goals

**Goals**: Fix the merged [CRITICAL]/[WARNING]/[MINOR] findings from two rounds of review (code-review-expert + pr-review), re-run the full gate, and backfill evidence.

**Non-Goals**: Do not change the public semantics of the event/extension API; do not perform premature performance optimization; do not alter the document structure (if a finding touches documentation, only make a synchronized revision).

## II. Alternative Options and Rejection Rationale

- **Option A (adopted)**: Small-step fixes — one independent minimal diff per finding, keeping the existing design (EventHub synchronous dispatch, pull model, A13 rollback) untouched. Rationale: all review conclusions are minor-level (no blocker/major; if a subagent reports an escalation, return to §IV for an iterative redesign), and a redesign with zero architectural benefit violates plan-before-execute §III "do not add abstraction for hypothetical needs."

- **Option B (rejected)**: Add a message deduplication/aggregation layer to `EventHub`. Rationale: building abstraction for rare multi-failure scenarios violates "use a function when a function suffices; do not build a class"; simply register the observation.

- **Option C (rejected)**: Keep `set_theme` early-return and add documentation noting message loss. Rationale: confirmation messages are existing user-visible behavior, and accompanying loss is a regression; fixing the behavior is better than documenting it.

## III. Step-by-Step Implementation Plan

### Step 1: `set_theme` guard wraps only event emission (pr-review MINOR-1)

- Input: review record §1.2 MINOR-1

- Files changed: `yate/editor.py`

- Approach: Remove the `if name == theme.active().name: return` early-return; add a guard at the `self.events.emit(EditorEvent.THEME_CHANGED, ...)` site (`if name != theme.active().name` or equivalent boolean), keeping the message line unchanged.

- Output: Repeated `:theme <current>` restores output `theme: <label>`, and no event is emitted.

- Acceptance command:

  `.venv\Scripts\python.exe -m pytest tests/test_extensions.py tests/test_ui_contributions.py -q`

  plus the full gate in Step 4 below.

### Step 2: Deduplicate keymap target resolution (pr-review MINOR-2)

- Input: review record §1.2 MINOR-2

- Files changed: `yate/services/extensions/api.py`

- Approach: Extract private helpers (functions, no classes): `_keymap_targets(keymap) -> list[str]` and `_keymap_or_none(target, caller) -> Keymap | None` (on `unknown`, `log.warning` lists the registered name and returns None), consolidating the three call sites.

- Output: `bind_key` / `bind_action` / `unbind_key` have no duplicate resolution blocks; behavior unchanged (existing tests keep their assertions).

- Acceptance command: `.venv\Scripts\python.exe -m pytest tests/test_extension_api.py tests/test_extension_bridges.py tests/test_lua_extensions.py -q`

### Step 3: Shadowing determination resolve defense (pr-review MINOR-3)

- Input: review record §1.2 MINOR-3

- Files changed: `yate/services/extensions/loader.py`

- Approach: Wrap `owner.path.resolve()` / `record.path.resolve()` in try (on OSError, treat as different paths and report shadowing as usual — conservative side), consistent with `load_file`'s defense.

- Output: Exception paths no longer raise.

- Acceptance command: `.venv\Scripts\python.exe -m pytest tests/test_extensions.py -q`

### Step 4: Fixes after merging subagent findings (reserved)

- Input: code-review-expert report (process each item in severity order after backfill)

- Files changed: per the report

- Acceptance command: full gate in §IV

### Step 5: Closing gate and backfill

- Main agent runs personally:

  1. `.venv\Scripts\python.exe -m pyright yate/ tests/ tools/` (0 diagnostics)

  2. `.venv\Scripts\python.exe -m pytest tests/ -q` (all green)

  3. `.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q`

  4. `.venv\Scripts\python.exe -m pytest tests --cov=yate --cov-branch --cov-report=term-missing --cov-fail-under=75`

  5. `.venv\Scripts\python.exe -m tools.smoke_test run`

- Backfill the gate table in review record §I.1 and the fixes record in §III; commit (`fix(extensions): ...` / `docs(reviews): ...` per git-commit-message.md).

## IV. Risk List and Rollback

- Risk: Step 1 changes `set_theme` control flow — the existing semantics that THEME_CHANGED with the same value is not emitted must be preserved (re-run to confirm if backed by a test; add one if not).

- Risk: Step 2 refactors key resolution — purely mechanical consolidation, relying on existing bind/unbind tests as a safety net.

- Rollback: single commit per step, `git revert` suffices; no data migration.

## V. Execution Waves

Step 1–3 have non-overlapping files and can be completed in one batch; Step 4 depends on the subagent report; Step 5 is a serial closing step.

## VI. Execution Log (2026-10-13 closing backfill)

- **Step 1–3**: Executed (persisted in a prior session; this continuation reproduces and verifies per the "only trust persisted results" discipline: targeted subset 112 passed / exit 0).

- **Step 4**: code-review-expert re-dispatched report recovered (first-round members judged dead, re-dispatched after changing config, see review record §II), W1 and pr-review MINOR-1 confirmed as同源; S1–S6 all adopted and handled: S2/S3/S4/S6 fixed directly, S1 adopted option ① (bringing `StatusSegment` into the facade, freezing the facade from 13 → 14 names, synchronized in four places), S5 synchronized the rule list line count (933 → 983, guard口径 measured in practice).

- **Step 5**: Main agent ran the full gate personally (all exit 0): pyright 0 diagnostics; full pytest alone all green; architecture tests 31 passed; coverage **91.95%** (≥75); smoke **112/112 scenarios, 1352/1352 checks**. Results synchronized and backfilled to review record §I.1/§II/§III.

### Deviation Log

1. **Commit granularity**: The Step 1–3 fixes were persisted but not committed in a prior session, and overlap at the file level with the Step 4 S2/S3/S4/S6 fixes on `api.py` / `test_events.py`; hunk-level splitting is unreliable — the two rounds of code-level fixes were merged into one `fix` commit (S1 facade work as a separate commit, documentation backfill as a separate commit), not mechanically executed as "one commit per step."

2. **S1 selection**: The subagent's option ① (bring into the facade) was adopted rather than option ② (document the exception) — manual-referenced members are open API per python-coding-style §1.2, and open API should live on the frozen facade; `UiExtensionBridge` remains for the `EXTENSION_SUBMODULE_FROZEN` allowlist (statusbar injection annotation), and the 14-name facade口径 is aligned across rules/guards/manual/smoke in four places.

3. **MINOR-4 kept as a registered item unchanged** (consistent with the Option B rejection rationale).
