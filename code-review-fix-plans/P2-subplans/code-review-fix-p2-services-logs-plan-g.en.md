# SP7 — services and logs (N27 N28 N31)

> Wave two · Size S · The [P2 original](../code-review-fix-nice-to-have-plan-c.md) is
> the sole normative source.

## Exclusive File List

**Product (explicitly authorized file-by-file in the task brief):**
- `yate/services/extensions.py` (N27, import ordering)
- `yate/services/trust.py` (N28, `Path | None` → `Optional[Path]`)
- `yate/logs.py` (N31, `warn()` silently drops output when stderr is None)

**Tests:** `tests/test_extensions.py`, `tests/test_trust.py`, `tests/test_tracing.py`
(additions only; N27 is pure reordering with no test)

Do not touch any other file; report out-of-scope findings to the main agent.

## Step 0: Re-verify Current State

Check the P2 original's anchors one by one (N27: the internal import group in
extensions.py is not alphabetical — verified that `yate.registries` is misplaced after
`yate.services.trust`; N28: three occurrences of `Path | None` at trust.py:45/68/115;
N31: logs.py `warn()` falls back to `print(file=None)` stdout when `sys.stderr is None`).
P1 has already touched trust.py (S39 minimal hardening + returning bool) and logs.py
(S36 filename pid); use the current code as the baseline.

## Item Execution

### N27 — extensions.py import ordering

1. **Input**: the N27 line of the P2 original.
2. **Steps**: adjust only the within-group order to alphabetical (move `yate.registries`
   before `yate.services.trust`); do not merge groups, do not add or remove imports.
3. **Acceptance**: pyright 0 diagnostics; `test_extensions.py` fully green; diff contains
   only import order.

### N28 — unify `Optional[X]` in trust.py

1. **Input**: the N28 line of the P2 original (spec §3.2: use `Optional[X]` rather than
   `X | None`).
2. **Steps**: replace the three signatures (`load_trusted_workspaces` / `trust_workspace`
   / `is_trusted`); if `Optional` is already imported, do not add a new import.
3. **Acceptance**: pyright 0 diagnostics; `test_trust.py` fully green (including the
   `is True` / `is False` contract assertions backfilled by S39).

### N31 — `warn()` silently drops output when stderr is unavailable

1. **Input**: the N31 line of the P2 original (`if sys.stderr is not None:` before the
   print, consistent with the docstring's "Never raises").
2. **Steps**: read the current implementation of `warn()` and its docstring promise; add
   a guard branch; add one sentence to the docstring describing behavior when stderr is
   unavailable.
3. **Output**: under `sys.stderr = None` (the pythonw scenario), `warn()` neither raises
   nor writes to stdout.
4. **Acceptance**: new case in `test_tracing.py` — monkeypatch `sys.stderr = None` → call
   `warn()` and assert it does not raise and capsys shows no stdout output; all existing
   tracing cases stay green.

## Wrap-up Checklist

- [ ] `.venv\Scripts\python.exe -m pyright yate/services/extensions.py yate/services/trust.py yate/logs.py tests/test_extensions.py tests/test_trust.py tests/test_tracing.py` → 0 diagnostics
- [ ] `.venv\Scripts\python.exe -m pytest tests/test_extensions.py tests/test_trust.py tests/test_tracing.py -q` → exit 0
- [ ] Report: change list + commands actually run and their results + calibration record

## Calibration Record

(Implemented 2026-09-25)

- N28 line-number drift: the P2 original's anchors `trust.py:27,50,71` were pre-P1 stale
  numbers; the three `Path | None` occurrences actually measured at 45/68/115 (signatures
  at 46/69/116 after implementation); added the `from typing import Optional` import.
- N27's reordering scope widened to full-group alphabetical order: merely moving
  `registries` before `trust` would leave a secondary disorder with `services.trust`
  before `services.shell`; final order `paths → registries → shell → trust →
  workspace → session`, diff contains only import order.
- N31: entry of `warn()` becomes `if sys.stderr is None: return` + docstring gains the
  pythonw behavior; guard test
  `test_warn_silently_drops_output_when_stderr_is_none` (monkeypatch, capsys double-empty
  assertions).
