# plan_E — Extracting Find/Replace/Goto Flows Out (Wave 5, Wrap-up)


> **Implementation status**: ✅ Implemented — full review on 2026-10-05: the document description is consistent with the code artifacts.

prompt-driven find / live highlight / replace / line-goto extracted to `yate/prompt_flows.py`;

the wrap-up wave includes the coverage gate and documentation backfill.


## Changed Files (exclusive)

- New `yate/prompt_flows.py`

- `yate/editor.py`

- `tests/test_architecture.py` (R11 registration)


## Input (extracted methods, editor.py line numbers)

| Method | Line | Destination |
|---|---|---|
| `find_prompt` | 959-967 | `PromptFlows.find_prompt` |
| `_live_search` / `_submit_search` | 969-977 | same-name private |
| `find_next` | 980-992 | `PromptFlows.find_next` |
| `replace_prompt` / `_replace_find_step` / `_do_replace` | 994-1022 | same-name |
| `goto_prompt` / `goto_line_command` / `goto_line` | 1024-1064 | same-name |


## Implementation

1. `PromptFlows` constructor parameters: `session: EditorSession`, `panes: PaneManager`,
   `prompt: PromptBar`, `message: Callable[[str, str], None]`,
   `readonly_notice: Callable[[], None]` (= Editor._readonly_notice, single source).

   No app dependency — all synchronous operations, pure session/view interaction.

2. editor.py thin delegation (KeyUi and actions.py:132-135, the call surface of commands unchanged):

   `find_prompt` / `find_next` / `replace_prompt` / `goto_prompt` /
   `goto_line_command` (run_command `:42` bare-number branch called at editor.py:1263) /
   `goto_line`, each 2-4 lines.

   `_live_search` / `_submit_search` / `_replace_find_step` / `_do_replace` internalized.

   `page()` unchanged (view scrolling, not a prompt flow); `_cancel_prompt` unchanged (4 lines, hook point).

3. `UI_FROZEN_FILES["prompt_flows.py"] = {"yate.editor_view",
   "yate.editor_view.commandline"}`.

4. Wrap-up: `python -m pytest tests/ -q --cov=yate --cov-branch --cov-report=term-missing
   --cov-fail-under=75` (memory rule: review includes coverage); README master backfill with real
   numbers per wave (editor.py line counts before/after, pyright/pytest/smoke/coverage measurements, deviation records).


## Output / Acceptance

Unified gate all 0 + coverage ≥ 75; `/`, `?`, `n`/`N`, `:s`, Ctrl+G, `:42` behavior unchanged
(tests zero diff); smoke 5 scenarios green.


## Rollback

Single-commit revert.
