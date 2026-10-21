# yate Code Review — Gitee PR #51 Review (fix/path-space-handling branch) — 2026-10-03

## Gitee PR #51 Review (fix/path-space-handling branch) — 2026-10-03

> **Scope**: PR #51 `fix/path-space-handling` → `master` (issue IKJK0B: ex command line

> space-containing path parsing — [yate/commands.py](../../yate/commands.py) adds quote-aware

> tokenizer `_split_paths` (`:diff`) and paired quote stripping `_strip_quotes` (`:e` /

> `:saveas` / `:sp` / `:vs`), [yate/editor.py](../../yate/editor.py)

> `run_command` changed to `split(maxsplit=1)`, with `tests/test_command_path_args.py`

> and `tests/test_diff_integration.py` additions; review point covers plan e7da154 / fix

> d7b84be + 7a91c80 / test 528648b / backfill 6073ef6, 5 commits total). This entry registers

> **Gitee AI teammate review**

> ([original comment](https://gitee.com/jermaine/yate/pulls/51#note_51435445_conversation_191349311),

> 2026-10-03 15:05): conclusion **⚠️ No blockers, mergeable after optimization** — functionality / security /

> performance ✅ passed, maintainability ⚠️ pending optimization, risk level **low** (0 blockers / 1 improvement).

### Itemized Registration and Disposition of AI Findings

- [ ] **Improvement 1: `_saveas` / `_split` / `_vsplit` calls to `_strip_quotes` lack

  the preceding `.strip()`** (maintainability) —

  [yate/commands.py](../../yate/commands.py) calls `_strip_quotes(args)` directly

  in three places without stripping first; the reviewer noted that when args contains trailing

  whitespace, the leading and trailing characters no longer match, so quotes are silently not

  stripped and downstream receives a path with literal quotes; suggested aligning with `_edit`'s

  approach (strip `args.strip()` first, then strip quotes).

  *Verification conclusion (2026-10-03): the failure scenario is currently unreachable — the only

  source of args for the three commands is `Editor.run_command` ([editor.py](../../yate/editor.py)

  entry `text.strip()` — `split(maxsplit=1)` consumes the first whitespace run, args carries no

  leading/trailing whitespace); this is a defensive consistency and interface-convention unification

  issue, not a behavioral defect.*

### Disposition (2026-10-03 user decision)

**No separate fix registered this time** (⏸): no blockers, scenario unreachable. If an args source

other than `run_command` appears later (e.g., an extension API calling the command table directly),

review this item first before acting.
