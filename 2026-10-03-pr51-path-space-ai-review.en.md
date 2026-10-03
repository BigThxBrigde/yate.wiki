# yate Code Review — Gitee PR #51 Review (fix/path-space-handling branch) — 2026-10-03


## Gitee PR #51 Review (fix/path-space-handling branch) — 2026-10-03


> **Scope**: PR #51 `fix/path-space-handling` → `master` (issue IKJK0B: ex command line

> with space-containing path parsing — [yate/commands.py](../../yate/commands.py) adds quote-aware

> tokenizer `_split_paths` (`:diff`) and paired-quote stripping `_strip_quotes` (`:e` /

> `:saveas` / `:sp` / `:vs`), [yate/editor.py](../../yate/editor.py)

> `run_command` changed to `split(maxsplit=1)`, with `tests/test_command_path_args.py`

> and `tests/test_diff_integration.py` appended; review point includes plan e7da154 / fix

> d7b84be + 7a91c80 / test 528648b / backfill 6073ef6, 5 commits total). This log records

> **Gitee AI teammate review**

> ([original comment](https://gitee.com/jermaine/yate/pulls/51#note_51435445_conversation_191349311),

> 2026-10-03 15:05): conclusion **⚠️ No blockers, can merge after optimization** — functionality / security /

> performance ✅ passed, maintainability ⚠️ needs optimization, risk level **low** (0 blockers / 1 improvement).


### AI Findings — Item-by-Item Registration and Disposition


- [ ] **Improvement 1: `_saveas` / `_split` / `_vsplit`'s `_strip_quotes` calls lack

  preceding `.strip()`** (maintainability) —

  [yate/commands.py](../../yate/commands.py) three sites call `_strip_quotes(args)` directly

  without stripping first; the reviewer pointed out that when args contains trailing whitespace, the first and last characters won't match and quotes are silently not stripped,

  downstream will receive a path with literal quotes; suggested to align with `_edit`'s style (first `args.strip()`

  then strip quotes).


  *Verification conclusion (2026-10-03): the failure scenario is currently unreachable — the only source of args for the three commands is

  `Editor.run_command` ([editor.py](../../yate/editor.py) entry `text.strip()`

  + `split(maxsplit=1)` consumes the first whitespace run, args carries no leading/trailing whitespace); this is a defensive

  consistency and interface-contract unification issue, not a behavioral defect.*


### Disposition (2026-10-03 user decision)


**No separate fix in this registration** (⏸): no blockers, scenario unreachable. If an args source other than `run_command` appears later (e.g., an extension API calling the command table directly), review this item first before acting.
