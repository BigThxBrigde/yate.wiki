# plan-c: Remove all thin delegates/shells

> **Implementation status**: ✅ Implemented — 2026-10-05 full verification: the document's self-description matches the code artifacts.

> `ShellFlows`/`OverlayFlows`/`CompletionFlows` naming. Line numbers are based on `07004a0`; the rename wave

> does not change the line-number structure; use actual measurements when executing.

> Mechanism basis: architecture-boundaries §四 line 1 "1:1 direct calls to specific collaborators' methods".

> **Zero behavior change, no new test cases added.**


## I. Input (HEAD `07004a0`, measured)

| Item | Evidence |
|---|---|
| prompt_flows 6 delegates | editor.py:1064-1086 |
| `shell_prompt` flow entry (only external caller actions.py:147) | editor.py:1056-1062 |
| shell 2 delegates (run_shell_command_later has zero callers across the repo) | editor.py:1209-1213, 1215-1217 |
| `install_font` delegate (external commands.py:287) | editor.py:1242-1244 |
| completion 3 delegates (all only called internally by editor: close ×6 at :546/566/588/615/635/1025, request :746, accept :760) | editor.py:1258-1274 |
| lsp 1 delegate (commands.py:284) | editor.py:1278-1280 |
| overlays 7 delegates (push_overlay has zero callers; external actions.py:141/142/146/150/154, commands.py:122/125/255/258/261, internal :780/:802) | editor.py:1284-1314 |
| `refresh_explorer` delegate (only caller set_show_hidden:1325) | editor.py:1318-1320 |
| `prompt_completions` assembly shell (PromptBar wiring :132; 5 test sites) | editor.py:1100-1108; test_app_textual.py:2295/2427/2432/2435/2438 |
| actions.py 12 sites / commands.py 8 sites | actions.py:132-135/140/141/142/146/147/150/154; commands.py:122/125/255/258/261/284/287 |
| Timing constraint: extension_context precedes shell construction | editor.py:117-118, 307-310, 324 (master plan §四) |
| `Screen` / `ShellResult` leave zero residue after deletion | editor.py:30+1286, 64+1211 |
| KeyUi 2 field references to delegates (precedes prompt_flows construction) | editor.py:119-126 |
| ShellFlows already holds `prompt`; `run_later(str)` and PromptBar `on_submit(str)` wire directly | shell_flows.py:37/47/70 |


## II. Exclusive file list (only these are changed)

`yate/editor.py`, `yate/shell_flows.py`, `yate/completion.py`, `yate/actions.py`,
`yate/commands.py`, `tests/test_app_textual.py`, `tests/test_changelog_view.py`,
`tests/test_action_table.py`, `.trae/rules/architecture-boundaries.md` (only :149).


## III. Steps

1. **editor.py: delete 23 thin delegates/shells** (§一 line numbers): prompt_flows 6, shell_prompt,
   shell 2, install_font, completion 3, show_diagnostics, overlays 7,
   refresh_explorer, prompt_completions method bodies. Delete orphan section headers `# === lsp` /
   `# === overlays`; remove "thin delegating methods" from `_build_pane_stack` docstring.

2. **ShellFlows.open_prompt()** (added after `run_later`, bound directly with `on_submit=self.run_later`
   without lambda; action name `shell_prompt` unchanged):

   ```python

   def open_prompt(self) -> None:

       """Open the shell prompt (``:!`` / F2)."""

       self.prompt.activate(

           "shell", placeholder="shell command", on_submit=self.run_later,

       )

   ```

3. **completion read-only fallback cohesion**: CompletionFlows catches `BufferReadOnlyError`
   (construct with `readonly_notice: Callable[[], None]` injection, refresh already exists) — the accept
   path self-handles notice+refresh, and Editor's accept_completion shell disappears accordingly.

4. **prompt_completions direct binding**: `_build_widgets` :132 changed to
   `partial(prompt_completions, commands=ed.commands, session=ed.session,
   workspace=ed.workspace)` (zero lambda; partial already imported).

5. **KeyUi deferred factory**: delete `_build_models` :119-126; call `_build_key_ui(self)`
   after `__init__` :310, binding `find_prompt=ed.prompt_flows.find_prompt`,
   `goto_prompt=ed.prompt_flows.goto_prompt` directly.

6. **editor internal call sites**: :746 → `self.completion.request(manual=True)`;
   :760 → `self.completion.accept()`; :780/:802 → `self.overlays.open_command_palette()`
   / `open_file_palette()`; :1230 → `self.prompt_flows.goto_line_command(text)`;
   :1325 → `self.explorer_tree.refresh_tree()`; :324 → master plan §四 lambda;
   :546/566/588/615/635/1025 → `self.completion.close()`.

7. **actions.py 12 sites / commands.py 8 sites**: prompt_flows 5 sites (actions :132-135/140)
   → `editor.prompt_flows.<same name>`; overlays 10 sites (actions :141/142/146/150/154,
   commands :122/125/255/258/261) → `editor.overlays.<same name>`; shell 2 sites
   (actions :147 → `editor.shell.open_prompt()`, commands :287 →
   `editor.shell.install_font()`); lsp 1 site (commands :284 →
   `editor.lsp_sync.show_diagnostics()`).

8. **tests**: test_app_textual :630/794 → `overlays.open_file_palette`,
   :707/742/767 → `overlays.open_command_palette`, :2557 → `prompt_flows.goto_prompt`,
   :2682 → `prompt_flows.find_next`, :2295/2427-2438 → call module function directly
   `prompt_completions(..., commands=app.editor.commands, session=…, workspace=…)`;
   test_changelog_view :152/168/178/187 → `editor.overlays.*`; test_action_table
   recorder minimal adaptation (sub-recorder; assertion set unchanged).

9. **rule sync**: architecture-boundaries.md:149 delete the `run_shell_command_later`
   example text (§四 async task line).

10. Delete imports: editor.py:30 `Screen`, :64 `ShellResult`.


## IV. Acceptance commands (all exit code 0; probe exit code 1 = pass)

```powershell

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

.venv\Scripts\python.exe -m pytest tests/ -q --cov=yate --cov-fail-under=75

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q

git grep -n -I "editor\.find_prompt\|editor\.find_next\|editor\.replace_prompt\|editor\.goto_prompt\|editor\.goto_line\|editor\.show_\|editor\.push_overlay\|editor\.open_file_palette\|editor\.open_command_palette\|editor\.toggle_screensaver\|editor\.run_shell_command\|editor\.shell_prompt()\|editor\.install_font\|editor\.close_completion\|editor\.request_completion\|editor\.accept_completion\|editor\.refresh_explorer" -- yate tests

```

Also run a smoke test per the `textual-pilot-smoke` skill (baseline 932 passing, expected all green).


## V. Commit

Single commit: `refactor(editor): drop thin delegates and shells, call owners directly`.


## VI. Risks and rollback

| Risk | Mitigation |
|---|---|
| KeyUi construction order | `_build_key_ui` placed after `_build_pane_stack`; pyright as fallback |
| extension_context precedes shell | Master plan §四: in-convention lambda deferred resolution |
| completion fallback cohesion changes behavior | try/except semantics copied verbatim (notice text and refresh timing unchanged); smoke coverage |
| recorder adaptation exceeds expectations | minimal sub-recorder; assertion set unchanged |
| rollback | single-commit `git revert` |
