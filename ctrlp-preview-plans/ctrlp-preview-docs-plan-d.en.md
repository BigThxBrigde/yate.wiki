# plan-d: Documentation and Full Gate Checks

> See `overview.md` for the master plan. Prerequisite: the key names and default-value semantics settled in plan-a/c.

## 1. Objective

Synchronize the `file_preview` configuration item (hard constraint) into the bilingual manual, update the configuration samples, and additionally add one sentence to the palette section of the manual; then run the final full gate checks.

## 2. Exclusive File List

- `yate/docs/yaterc.en.md` (modified)
- `yate/docs/yaterc.zh.md` (modified)
- `yaterc.example` (modified)
- `yate/resources/manual.en.md` (modified, one sentence)
- `yate/resources/manual.zh.md` (modified, one sentence)

## 3. Per-File Change Details

### `yate/docs/yaterc.en.md` / `yaterc.zh.md`

- Add a new **file_preview** subsection after the `screen_saver` subsection (bilingual content aligned, en/zh each as separate paragraphs, structurally mirror images of each other):

  - Key table: `enable` (master switch, default True; when False, behaves identically to the old Ctrl+P behavior), `position` (`right`/`left`, the side of the preview pane), `size` (percentage of palette width for the preview, 10–80, default 40), `max_lines` (maximum number of lines to read/highlight, default 2000, truncated with a notice when exceeded), `max_size` (byte limit, default 1 MiB; when exceeded, no read, only a notice);
  - Example code block (consistent with the plan-a docstring example);
  - One behavioral note: the preview applies automatic syntax highlighting by file type; binary files and large files degrade gracefully with a notice;
  - Reference the existing "syntax palette" subsection (syn_* colors come from the theme).

### `yaterc.example`

- After the `screen_saver` comment block, add a `file_preview` commented sample (style aligned with existing entries: `#` comment + key-value + trailing inline explanation).

### `yate/resources/manual.en.md` / `manual.zh.md`

- After the "Ctrl+P opens quick open" entry in §3.8 (near lines 304–309 in en, corresponding section in zh), append one sentence: the preview pane shows file content and syntax highlighting following the cursor, configurable via `file_preview` (en/zh synchronized). If the zh line numbers drift, locate by the section heading `3.8`, not by line number.

## 4. Architecture Boundary Self-Check

- Relative path references in docs (doc-conventions §5): new content references code identifiers with inline code, no absolute paths ✓
- Bilingual paired updates (§3: added together, updated together) ✓
- Root-level filenames unchanged ✓

## 5. Acceptance Commands

Pure documentation + already-verified code; this wave's gate checks are the final gate checks (within the worktree):

```powershell

.venv\Scripts\python.exe -m pyright yate/ tests/

.venv\Scripts\python.exe -m pytest tests/ -q

```

Expected: pyright zero diagnostics; pytest all green (including the 22 test_architecture cases); coverage `--cov-fail-under=75` is re-verified by the review step with the full command:

```powershell

.venv\Scripts\python.exe -m pytest tests/ -q --cov=yate --cov-fail-under=75

```

Smoke test: plan-e has registered 3 preview scenarios (render/truncate/off); this wave runs the full smoke re-verification at closure (including no regression in existing scenarios):

```powershell

.venv\Scripts\python.exe -m tools.smoke_test

```

## 6. Rollback

Pure documentation rollback is risk-free; if gate checks fail, handle per the risk table in overview §7.
