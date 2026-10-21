# 2026-10-18 pr-review · `ref/repo-audit-r2` Branch Review (PR-level AI Pre-review)

- Review target: branch `ref/repo-audit-r2` (worktree `../yate-repo-audit-r2`), base = master `9e84e97`

  (merge-base), changes to 44 files / +3621 −51 (including content merged from `enh/full-repo-audit`, `enh/repo-audit-r3`)

- Method: `pr-review` skill's six-dimensional framework (functional correctness / security / performance / maintainability / architecture boundaries / hard gates),

  main agent personally reads diffs file-by-file and independently re-runs all gates

- Form: **read-only facts document** (doc-conventions §二.1) — only records findings and verification conclusions; fix actions belong to the plan

  [`../documents/repo-audit-r2-review-fixes-plan.md`](../documents/repo-audit-r2-review-fixes-plan.md)

---

## I. Measured Gates (run by main agent, worktree sandbox `.venv`, Python 3.13.2)

| Gate | Command | Result |
|---|---|---|
| pyright strict | `python -m pyright yate/ tests/ tools/` | `0 errors, 0 warnings, 0 informations` (exit 0) |
| pytest (no instrumentation) | `python -m pytest tests/ -q` | all green (exit 0) |
| coverage | `python -m pytest tests/ -q --cov=yate --cov-branch` | 92.00%, `fail_under=75` passed |
| architecture + gate config | `python -m pytest tests/test_architecture.py tests/test_gate_config.py -q` | 40 passed (architecture 35 + gates 5), consistent with rule §六 "35 cases" |
| smoke | `python -m tools.smoke_test run --skip-slow --json --report` | 107/107 scenarios, 1304/1304 checks, exit 0 (Windows local; `--skip-slow`) |

## II. Findings (1 MAJOR + 5 MINOR)

### F1 [MAJOR] `yate/app.py:262` — `poll_idle` empty screen stack race raises `ScreenStackError`

Under coverage instrumentation (`--cov`), full runs failed 1–2 cases each in **3/3** runs; the failing cases belong to three files **not modified by this branch**:

| Run | Failed case |
|---|---|
| 1 | `tests/test_app_render.py::test_doc_search_debounce_merges_rapid_typing` |
| 2 | `tests/test_app_manual.py::test_shell_command_runs_without_freezing_ui`, `tests/test_completion_popup.py::test_escape_dismissal_survives_a_pending_debounce` |
| 3 | `tests/test_app_find_replace.py::test_project_replace_end_to_end_open_edit_replace` |

Root cause captured on the 3rd run (error raised by unmodified code):

```text

textual.app.ScreenStackError: No screens on stack

  yate/app.py:262 in poll_idle → if isinstance(self.screen, ScreensaverScreen):

```

That is, the 1-second idle polling timer accesses `self.screen` when the app's screen stack is already empty (during teardown). Control sample:

Without `--cov`, full run passes 1/1; failing cases pass when re-run individually / per file (`test_app_render.py` + `test_manual.py`

15 passed); master under the same `--cov` condition passed once in a control sample (control sample only ran once, attribution is reserved).

Impact: the test job in `.github/workflows/test.yml` runs with `--cov`, and this branch adds a pilot-heavy

smoke job, raising overall pilot load.

### F2 [MINOR] Local `--cov` run flagged red by `fail_under=75`; escape hatch only documented in pyproject comment

Measured `pytest tests/test_app_render.py --cov=yate` → `ERROR: Coverage failure: total of 32 is less

than fail-under=75` (exit 1). The single-source target was met, but "local runs must add `--cov-fail-under=0`" is not in the rule surface.

### F3 [MINOR] `.workflow/test.yml:69` — comment contradicts new convention

The command already dropped `--cov-fail-under=75`, but the line's comment still reads `# --cov uses the [tool.coverage.*] config in

pyproject; fail-under stays identical` (file header line 22 already has the correct convention; line 69 was missed in the update).

### F4 [MINOR] `.github/workflows/test.yml:91` — new smoke job's Linux leg unverified

The job runs `python -m tools.smoke_test run --json --report` on both `ubuntu-latest` / `windows-latest` legs

(20-minute budget). The command shape and the Windows leg are already measured (107/107, 90s, `--skip-slow`); CI runs the full

112 scenarios (including `slow`-tagged ones), and the Linux leg (TERM / fonts / terminal probing) cannot be reproduced locally — a red light would block the PR.

### F5 [MINOR] New plan documents carry local real paths (doc-conventions §五)

`repo-audit-r2-architecture-plan-d.md:126,135,145,238,278`,

`repo-audit-r2-doc-hygiene-plan-a.md:40,202`, `repo-audit-r2-plans/overview.md:133`

contain forms like `d:\Programming\yate\...`, `d:\Programming\fake` — exactly the forms this audit established as "forbidden" under doc-conventions §五 (partly as counter-examples / evidence citations, partly as drill commands), and while the source side already has guards, the document side does not.

This is distinct from the existing ruling of "migrate the 42 existing occurrences on next edit": these are **newly added** files.

### F6 [MINOR] `.trae/reviews/README.md` — three 2026-10-18 review records not indexed

`2026-10-18-full-repo-audit.md` / `2026-10-18-full-repo-audit-r3.md` / `2026-10-18-repo-audit-r2.md`

were not registered into the directory index per doc-conventions §二.1 (the last entry in the table is 2026-10-17).

## III. Verification Conclusions (no finding items)

- Trust gate anchor is correct: `yate/yaterc.py:121` judges by the rc's owning directory (`project.parent`) rather than cwd,

  `is_trusted` internally `resolve()`s, normalizing relative / short-name / symlink spellings; skip reasons are passed back via `notes`

  to `cli.py:403`, merged into `config.errors` and surfaced in the startup warning; bilingual manual kept in sync.

- Test pollution eradicated: all `trust_workspace` / `is_trusted` call sites within `tests/` have been redirected

  to `TRUST_FILE` (test_config / test_extensions / test_app_lsp / test_trust).

- Silent exception-swallowing fixes (`editor_lsp/manager.py` didClose/didSave, `services/fonts.py`,

  `services/user_setup.py`) are all lazy `%` logging (R12 compliant), each with a paired "reverse path produces no noise" control case.

- `yate/session.py` close_under focus-retention change is correct: `Document` is a plain class (identity equality),

  `self.docs.index(active)` retrieves by identity, with no risk of structural-equality mismatch.

- `tests/test_gate_config.py` scenario-count lower bound of 19 matches the measurement (21 files − 2 package modules).

## IV. Conclusion

```text

Overall: REQUEST_CHANGES — 1 MAJOR (F1: pilot timing jitter under coverage load, needs confirmation before merge)

```

Whether to merge is decided by the human reviewer; for F1 it is recommended to re-run the branch and master once more under the same conditions (full run with `--cov`) for qualitative confirmation before merging.
