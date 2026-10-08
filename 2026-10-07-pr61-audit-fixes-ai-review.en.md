# Gitee PR !61 AI Teammate Review (repo-audit-fixes) — 2026-10-07


> Source: [PR !61 comment note 51464779](https://gitee.com/jermaine/yate/pulls/61#note_51464779_conversation_191468771)

> (AI teammate "PR Watcher", responding to `jermaine`'s `/review` command, triggered 2026-10-07 16:56 / completed 17:07,

> body retrieved via Gitee API; PR !61 is the review-fix round for this worktree branch `ref/repo-audit-fixes`.

> Review scope: the full PR of 94 files (architecture-rule sync + audit fixes), including the core files with executable logic changes:

> `yate/config.py`, `yate/yaterc.py`, `yate/commands.py`, `yate/services/extensions.py`,

> `yate/registries.py`, `yate/keymaps/base.py`, `yate/keyproto/*`, `tools/changelog/cli.py`,

> two CI workflows.


## I. Review Conclusion (Bot Self-Assessment)


**⚠️ No blocking issues, 1 improvement suggestion, can be merged after optimization. Risk level: low.**


| Review Rule | Conclusion |
|---|---|
| Functionality & Logic | ✅ Passed (verified consistent: `SET_OPTION_SPECS` keyed to match `SET_APPLY`, `parse_bool` dependency, changelog `released_shas` namespace, and extension rollback reversal-undo semantics; functionally equivalent with no defects) |
| Security | ✅ Passed (no new risks of SQL/XSS/command injection/sensitive info leakage; yaterc executing as Python is an existing design) |
| Performance | ✅ Passed (no nested loops/redundant queries; CI improvement cost is controllable) |
| Maintainability | ⚠️ To be optimized (1 item, see below) |


Positive findings: table-driven design, private API gateway, module decomposition, and enhanced test coverage have significantly improved overall maintainability.


## II. Improvement Items and Disposition


| # | Issue | Evidence | Bot Suggestion | Disposition |
|---|---|---|---|---|
| M1 | `SET_APPLY[spec.name]` directly indexes without a runtime fallback: the invariant "if SPEC exists then APPLY must exist" is guarded only by `tests/test_set_options.py`; if a new option is added later without a matching apply, `:set` will throw a bare `KeyError` and crash instead of giving a graceful message | `yate/commands.py` `_set` dispatch point | Option 1: assert the invariant at import time; Option 2: change to `SET_APPLY.get()` + `log.error` + warn message | ✅ **Fixed (Option 2)**: the dispatch point changed to `.get()`; on miss, `log.error("set missing apply handler for %r")` and the message line reports `internal error: no handler for <name>` (warn); invariant guarding remains the responsibility of `test_set_option_specs_cover_all_dispatched_options`. **Option 1 (import-time assert) not adopted**: `assert` is stripped under `-O` (same precedent as sidelog #23); switching to a module-level explicit fail-fast would upgrade "table inconsistency interceptable by tests" into "the entire app fails to start", yielding negative benefit; the runtime fallback plus the key-set guard that runs every CI round already covers the combined scenario of "tests skipped + human forgot to add". New regression case added `test_set_dispatch_survives_a_missing_apply` (removes one handler via the public dispatch surface `register_commands`, asserts a warn message rather than a crash) |


## III. Gate


`.venv\Scripts\python.exe -m pyright yate/ tests/ tools/` → 0 errors;

`.venv\Scripts\python.exe -m pytest tests/test_set_options.py -q` → all green (including new cases);

Commit see the disposition column of this document, registered in [README.md](README.md) sidelog #36.
