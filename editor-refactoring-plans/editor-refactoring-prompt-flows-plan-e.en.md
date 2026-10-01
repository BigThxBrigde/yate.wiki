# plan_E — Moving Find/Replace/Jump Flows Out (Wave 5, Wrap-up)



## Goal

Move the prompt-driven find / live highlight / replace / line jump flows out into `yate/prompt_flows.py`;

the wrap-up wave includes a coverage gate and documentation backfill.



## Files Changed (Exclusive)

- Create `yate/prompt_flows.py`

- `yate/editor.py`

- `tests/test_architecture.py` (R11 registration)



## Inputs (Methods to Move Out, editor.py Line Numbers)

| Method | Lines | Destination |

|---|---|---|

| `find_prompt` | 959-967 | `PromptFlows.find_prompt` |

| `_live_search` / `_submit_search` | 969-977 | Same private names |

| `find_next` | 980-992 | `PromptFlows.find_next` |

| `replace_prompt` / `_replace_find_step` / `_do_replace` | 994-1022 | Same names |

| `goto_prompt` / `goto_line_command` / `goto_line` | 1024-1064 | Same names |



## Implementation

1. `PromptFlows` constructor parameters: `session: EditorSession`, `panes: PaneManager`,

   `prompt: PromptBar`, `message: Callable[[str, str], None]`,

   `readonly_notice: Callable[[], None]` (= Editor._readonly_notice, single source of truth).

   No app dependency — all synchronous operations, pure session/view interaction.

2. Thin delegation in editor.py (call surfaces of KeyUi, actions.py:132-135, and commands unchanged):

   `find_prompt` / `find_next` / `replace_prompt` / `goto_prompt` /

   `goto_line_command` (run_command `:42` bare-number branch, called at editor.py:1263) /

   `goto_line`, 2-4 lines each.

   `_live_search` / `_submit_search` / `_replace_find_step` / `_do_replace` internalized.

   `page()` untouched (view scrolling, not a prompt flow); `_cancel_prompt` untouched (4 lines, hook point).

3. `UI_FROZEN_FILES["prompt_flows.py"] = {"yate.editor_view",

   "yate.editor_view.commandline"}`.

4. Wrap-up: `python -m pytest tests/ -q --cov=yate --cov-branch --cov-report=term-missing

   --cov-fail-under=75` (memory rule: review includes coverage); backfill the README overview with

   real numbers for each wave (editor.py line counts before/after, measured pyright/pytest/smoke/coverage

   results, deviation records).



## Output / Acceptance

Unified gate all zeros + coverage ≥ 75; `/`, `?`, `n`/`N`, `:s`, Ctrl+G, `:42` behavior unchanged

(zero test diff); smoke 5 scenarios green.



## Rollback

Single-commit revert.
