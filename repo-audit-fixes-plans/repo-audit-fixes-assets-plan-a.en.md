# Sub-plan plan-d: Documentation Asset Migration (A15)



> Belongs to wave: **wave-1** (does not overlap with rules-docstring / tests-guard / changelog-zh files, can run in parallel).

> Executor: **sub-agent** (`.trae/`, `tools/`, test comments; does not modify product source logic).

> Source: Review A15.



## I. Input



- `.trae/documents/fancy-sym-plans/roster.svg` (633 KB, the largest single file in peripheral scope, a non-document asset within `.trae/documents`);

- `.trae/documents/keybinding-fix-wt-plans/pb6_real_input_harness.py` (13.87 KB), `verify_matrix.ps1` (6.1 KB), `win32im_probe.py` (2.24 KB);

- Reference-surface measurement (main plan §1): **no document references** the current paths of these 4 files; the only code reference is the comment at `tests/test_keyproto.py:117` mentioning `keybinding-fix-wt-plans/win32im_probe.py` (as a description of the data source); the `roster.svg` references related to `tools/pack` (`tools/pack/rosters.py:24`, `yate/docs/yaterc.*.md`) refer to **the artifact output by the tool to the repository root**, which is unrelated to this migration and must not be modified.



## II. Exclusive File List



1. Move out (git mv): `.trae/documents/fancy-sym-plans/roster.svg` → `.trae/assets/fancy-sym/roster.svg` (`.trae/assets/` is a newly created directory)

2. Move out (git mv): `.trae/documents/keybinding-fix-wt-plans/pb6_real_input_harness.py` → `tools/probes/pb6_real_input_harness.py`

3. Move out (git mv): `.trae/documents/keybinding-fix-wt-plans/verify_matrix.ps1` → `tools/probes/verify_matrix.ps1`

4. Move out (git mv): `.trae/documents/keybinding-fix-wt-plans/win32im_probe.py` → `tools/probes/win32im_probe.py`

5. Update: the path in the comment at `tests/test_keyproto.py:117` → `tools/probes/win32im_probe.py`

6. Create: directory description for `tools/probes/` (if the directory exists as a package, `__init__.py` is required; these 3 files are one-off probe/harness scripts and do not participate in the pyright strict gate — if the pyright config includes the full `tools` tree and causes diagnostics on the probe files, append `"tools/probes/**"` to the `exclude` in `[tool.pyright]` in `pyproject.toml` and record this deviation in this document)



Note: `pyproject.toml` is under the main agent's jurisdiction. If a sub-agent needs to modify the exclude list, it must first request it in the report and have the main agent apply the change (subagent-workflow §1.3).



## III. Execution Steps



1. Migrate item by item with `git mv` (preserve history);

2. Update the comment path at `tests/test_keyproto.py:117`;

3. Grep the whole repository for the old paths to confirm zero residue:

   ```powershell

   Select-String -Path **\*.md,**\*.py -Pattern "fancy-sym-plans/roster.svg","keybinding-fix-wt-plans/pb6_real_input_harness","keybinding-fix-wt-plans/verify_matrix","keybinding-fix-wt-plans/win32im_probe"

   ```

   (Narratives in historical plan documents that mention these scripts' **file names themselves** may be retained; only current-path references must be migrated.)

4. `.trae/assets/` does not need a README (the directory is self-explanatory); the three files in `tools/probes/` are kept as-is without modification.



## IV. Verification Plan



- Verification objectives: purity of the document tree (`.trae/documents/` contains only `.md`), and asset traceability (git mv preserves history).

- Commands (exit code 0):



```powershell

.venv\Scripts\python.exe -m pytest tests/test_keyproto.py -q

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

git status --short

```



- Manual verification: `Get-ChildItem .trae/documents -Recurse -Include *.svg,*.ps1,*.py` returns zero results; `git log --follow tools/probes/win32im_probe.py` can trace back to the original location.



## V. Risks and Rollback



- Risk: extremely low — the reference surface has been measured to be empty. If a future plan document needs to reference roster.svg, the new path `.trae/assets/fancy-sym/roster.svg` shall be used.

- Rollback: reverse the `git mv` migration.
