# Sub-plan plan-d: Document Asset Migration (A15)

> Wave: **wave-1** (non-overlapping with rules-docstring / tests-guard / changelog-zh file scopes, can run in parallel).

> Executor: **sub-agent** (`.trae/`, `tools/`, test comments; does not modify product source logic).

> Source: review A15.

## I. Inputs

- `.trae/documents/fancy-sym-plans/roster.svg` (633 KB, the largest single peripheral file, a non-document asset within `.trae/documents`);

- `.trae/documents/keybinding-fix-wt-plans/pb6_real_input_harness.py` (13.87 KB), `verify_matrix.ps1` (6.1 KB), `win32im_probe.py` (2.24 KB);

- Reference-surface measurement (main plan §I): **no document references** the current paths of these 4 files; the only code reference is a comment at `tests/test_keyproto.py:117` mentioning `keybinding-fix-wt-plans/win32im_probe.py` (as a data-source note); the `roster.svg` references related to `tools/pack` (`tools/pack/rosters.py:24`, `yate/docs/yaterc.*.md`) refer to **the tool's output product at the repo root** and are unrelated to this migration and must not be modified.

## II. Exclusive File List

1. Move out (git mv): `.trae/documents/fancy-sym-plans/roster.svg` → `.trae/assets/fancy-sym/roster.svg` (`.trae/assets/` is a new directory)

2. Move out (git mv): `.trae/documents/keybinding-fix-wt-plans/pb6_real_input_harness.py` → `tools/probes/pb6_real_input_harness.py`

3. Move out (git mv): `.trae/documents/keybinding-fix-wt-plans/verify_matrix.ps1` → `tools/probes/verify_matrix.ps1`

4. Move out (git mv): `.trae/documents/keybinding-fix-wt-plans/win32im_probe.py` → `tools/probes/win32im_probe.py`

5. Update: the path in the comment at `tests/test_keyproto.py:117` → `tools/probes/win32im_probe.py`

6. Create: directory note for `tools/probes/` (if the directory exists as a package, an `__init__.py` is required; these 3 files are one-off probe/harness scripts and do not participate in the pyright strict gate — if the pyright config including all of `tools` causes diagnostic errors on the probe files, append `"tools/probes/**"` to the `exclude` in `pyproject.toml` `[tool.pyright]` and record this deviation in this file)

Note: `pyproject.toml` is under the main agent's jurisdiction; if a sub-agent needs to modify exclude, first request it in the report, and the main agent will apply the change (subagent-workflow §I.3).

## III. Execution Steps

1. Migrate each item with `git mv` (preserve history);

2. Update the comment path at `tests/test_keyproto.py:117`;

3. Grep the whole repo for old paths to confirm zero residue:

   ```powershell

Select-String -Path **\*.md,**\*.py -Pattern "fancy-sym-plans/roster.svg","keybinding-fix-wt-plans/pb6_real_input_harness","keybinding-fix-wt-plans/verify_matrix","keybinding-fix-wt-plans/win32im_probe"

   ```

   

(Historical plan documents may retain narratives that mention these scripts' **filenames themselves**; only the current path references must be migrated.)

4. No README is needed in `.trae/assets/` (the directory is self-explanatory); the three files in `tools/probes/` are kept as-is without modification.



## IV. Verification Plan



- Verification goals: document-tree purity (`.trae/documents/` contains only `.md`), assets traceable (git mv preserves history).

- Commands (exit code 0):



```powershell

.venv\Scripts\python.exe -m pytest tests/test_keyproto.py -q

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

git status --short

```

- Manual verification: `Get-ChildItem .trae/documents -Recurse -Include *.svg,*.ps1,*.py` yields zero results; `git log --follow tools/probes/win32im_probe.py` can be traced back to the original location.

## V. Risks and Rollback

- Risk: very low — the reference surface has been measured as empty. If a future plan document needs to reference roster.svg, use the new path `.trae/assets/fancy-sym/roster.svg`.

- Rollback: simply reverse the `git mv` migration.
