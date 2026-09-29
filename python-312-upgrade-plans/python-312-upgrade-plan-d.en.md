# Plan SP3 — PEP 604 Legacy Migration: `Optional[X]`/`Union[X, Y]` → `X | Y` (313 sites / 53 files)

> Subordinate to the [master plan](overview.md); prerequisite: SP2 (pyupgrade in place).
> 308 `Optional[` sites + 5 `Union[` sites (F10/F11); split into 3 sub-batches by architecture layer,
> **with validation checkpoints between batches** (single final commit);
> in-batch failures are re-run with file-level rollback (`git checkout -- <file>`).

## 1. Tool and Unified Command

```powershell
.venv\Scripts\pyupgrade.exe --py312-plus --keep-percent-format <files...>
```

pyupgrade also cleans up emptied `typing` imports (when `Optional`/`Union` are no longer used).
**Never run it bare** (without `--keep-percent-format` it would rewrite log `%` formatting; see the master plan).

## 2. Sub-Batches and Exclusive File Lists

Numbers = `Optional[` hit counts; **★ = the file also contains `Union[` sites** (rewritten by pyupgrade as well).

### 3a · yate Leaf Layer + L1 (23 files / 155 Optional sites + 4 Union sites)

| File | Optional | Union |
|---|---|---|
| `yate/editor_core/buffer.py` | 7 | |
| `yate/editor_core/document.py` | 6 | |
| `yate/editor_core/search.py` | 4 | |
| `yate/editor_lsp/client.py` | 13 | |
| `yate/editor_lsp/manager.py` | 16 | |
| `yate/editor_lsp/protocol.py` | 4 | |
| `yate/editor_syntax/regex_backend.py` | 11 | |
| `yate/editor_syntax/ts_backend/backend.py` | 1 | |
| `yate/editor_syntax/ts_backend/languages.py` | 5 | |
| `yate/editor_term/emulator.py` | 7 | |
| `yate/editor_term/pty_proc.py` | 16 | ★ L31 (`ExitState = int \| Literal[...]`) |
| `yate/logs.py` | 24 | |
| `yate/config.py` | 7 | |
| `yate/services/extensions.py` | 11 | |
| `yate/services/workspace.py` | 3 | |
| `yate/services/trust.py` | 3 | |
| `yate/services/fonts.py` | 1 | |
| `yate/services/shell.py` | 1 | |
| `yate/extensions/python_lsp.py` | 2 | |
| `yate/session.py` | 9 | ★ L267 (`Node = Leaf \| Split`) |
| `yate/registries.py` | 2 | |
| `yate/keymaps/base.py` | 1 | ★ L168 / L232 (`str \| ActionFunc`) |
| `yate/keymaps/registry.py` | 1 | |

Batch-level validation: pyright across the repo at 0 + one fully green `pytest tests/ -q` run.

### 3b · yate L2–L4 (14 files / 93 sites)

| File | Optional |
|---|---|
| `yate/editor_view/editor.py` | 20 |
| `yate/editor_view/commandline.py` | 8 |
| `yate/editor_view/explorer.py` | 9 |
| `yate/editor_view/terminal.py` | 8 |
| `yate/editor_view/panes.py` | 7 |
| `yate/editor_view/completion.py` | 5 |
| ~~`yate/editor_view/keys.py`~~ | ~~3~~ |
| `yate/editor_view/theme.py` | 3 |
| `yate/editor_view/palette.py` | 2 |
| `yate/editor_view/manual.py` | 2 |
| `yate/editor.py` | 15 |
| `yate/completion.py` | 4 |
| `yate/app.py` | 6 |
| `yate/cli.py` | 1 |

> **(Verified 2026-09-28)** The struck-through `yate/editor_view/keys.py` (3 sites at the time)
> **no longer exists as a file**:
> the key-name → raw-byte translation has been folded into the L0 leaf package `yate/keyproto/legacy.py`
> (`event_to_raw` :52 / `textual_key_to_raw` :87). All other counts in the table are values at migration
> time; the migration result still holds — repo-wide `Optional[` / `Union[` measured at **0 sites**.

Batch-level validation same as 3a.

### 3c · tests + tools (16 files / 60 Optional sites + 1 Union site)

| File | Optional | Union |
|---|---|---|
| `tests/test_pty_proc.py` | 13 | |
| `tests/test_lsp.py` | 8 | |
| `tests/test_release_tool.py` | 4 | |
| `tests/test_fonts.py` | 3 | |
| `tests/test_panes.py` | 3 | |
| `tests/test_changelog_tool.py` | 3 | |
| `tests/test_terminal.py` | 2 | |
| `tests/test_app_textual.py` | 1 | |
| `tests/test_key_notation.py` | 1 | ★ L440 |
| `tools/smoke_test/harness.py` | 8 | |
| `tools/smoke_test/report.py` | 4 | |
| `tools/smoke_test/scenarios/integration.py` | 4 | |
| `tools/release/cli.py` | 2 | |
| `tools/changelog/cli.py` | 2 | |
| `tools/smoke_test/cli.py` | 1 | |
| `tools/smoke_test/scenarios/_base.py` | 1 | |

Batch-level validation same as 3a.

## 3. Boundaries and Risks

- Pure annotation rewriting, zero behavior change; `from __future__ import annotations` is in place
  repo-wide (rule §4.1), so all annotations are lazily evaluated; the three runtime type aliases
  (`Node = Leaf | Split`, `ExitState = int | Literal[...]`, `str | ActionFunc`) are runtime-equivalent
  to `Union[...]` on 3.12 (the pytest import path alone covers this).
- No quoted-form `Optional["..."]` anywhere in the repo (F11); the rewrite surface is uniform with no special cases.
- `git diff` review: only annotation lines and typing import lines may change; any change to method
  bodies/strings/log statements means rolling back that file individually and re-running.

## 4. Validation Commands

- **Batch-level** (at the end of each sub-batch):
  ```powershell
  .venv\Scripts\python.exe -m pyright yate tests tools   # 0
  .venv\Scripts\python.exe -m pytest tests/ -q           # all green in one run
  ```
- **Wave wrap-up** (standard gates):
  ```powershell
  .venv\Scripts\python.exe -m pytest tests/ -q                # all green twice in a row
  .venv\Scripts\python.exe -m tools.smoke_test run --fail-only # exit 0
  git grep -n -E "Optional\[|Union\[" -- yate tests tools      # zero hits
  ```

## 5. Commit

- Single commit: `refactor(types): adopt PEP 604 unions across the codebase`
- Message body key points: 313 annotation sites across 53 files rewritten via
  `pyupgrade --py312-plus --keep-percent-format`; zero behavior change
  (PEP 604 unions are runtime-equivalent; annotations are lazy via
  `from __future__ import annotations`).
