# SP1 — editor_core kernel (N1 N5 N6)

> Wave 1 · Scale M · The [P2 original](../code-review-fix-nice-to-have-plan-c.md) is the single normative source.

## Exclusive file list

**Product (explicitly authorized per file by the task brief):**
- `yate/editor_core/document.py` (N1)
- `yate/editor_core/buffer.py` (N5)
- `yate/editor_core/search.py` (N6)

**Tests:** `tests/test_editor_core.py` (new cases only; existing cases must not be changed)

Do not touch any other file; report out-of-scope findings to the main agent.

## Step 0: Re-verify current state

Check each P2 original anchor one by one (N1: document.py normalizes to LF on open; N5: buffer.py strips space indent
by tab_width; N6: search.py `replace_current` is a duplicate implementation). If line numbers have drifted, record it
in this file's "Calibration record" section and sync the P2 original. If any item has already disappeared (fixed
elsewhere) → skip implementation, only back-fill.

## Item execution

### N1 — Save writes back with the original dominant EOL (behavior change)

1. **Input**: the N1 line in the P2 original (policy: record the original dominant EOL at open time and write back
   according to it on save; only for pre-existing files — new files are always LF).
2. **Steps**:
   - On `Document` open, detect each line ending, take the dominant EOL (crlf / lf / cr) and store it as an instance
     attribute;
   - `save()` writes back according to that attribute (LF files and new files keep the status quo, writing LF);
   - Document the behavior in the docstring (including the `:w` edge case of externally changed EOLs: the value
     detected at open time prevails).
3. **Output**: after editing and saving a CRLF file, its line endings remain CRLF; LF files unchanged.
4. **Acceptance**: add a round-trip case — construct a CRLF file → open → edit → save → re-read and assert CRLF is
   preserved; a newly created file still saves as LF; when CR forms its own dominant class, write back per the
   recorded value.
5. **Note**: coordinate with atomic write (mkstemp + os.replace) — detection happens in the load phase and does not
   touch the save chain.

### N5 — Outdent aligns to the previous tab stop

1. **Input**: the N5 line in the P2 original (`rrem = removed % tab_width`, `removed - (rrem or tab_width)`; whole-tab
   stripping preserved).
2. **Steps**: only change the space-indent branch; the whole-tab stripping and mixed-indent status-quo paths stay as
   they are.
3. **Output**: with tab_width=4, outdenting "3 spaces" removes 3 and "8 spaces" removes 4.
4. **Acceptance**: add two assertion cases (3 spaces → 0; 8 spaces → 4); all existing outdent cases stay green.

### N6 — `replace_current` reuses `replace_range`

1. **Input**: the N6 line in the P2 original (internally call `replace_range` instead, removing the duplicate
   implementation).
2. **Steps**: switch to a delegated call; confirm cursor/undo semantics match the current implementation (read both
   sides and compare before deleting).
3. **Output**: zero behavior change; the duplicate implementation is removed.
4. **Acceptance**: all existing replace cases stay green; if a semantic difference is found after delegation (e.g.
   anchor handling), stop and report — do not silently change semantics.

## Wrap-up checklist

- [ ] `.venv\Scripts\python.exe -m pyright yate/editor_core/document.py yate/editor_core/buffer.py yate/editor_core/search.py tests/test_editor_core.py` → 0 diagnostics
- [ ] `.venv\Scripts\python.exe -m pytest tests/test_editor_core.py -q` → exit 0
- [ ] Report: change list + actually-run commands and results + N1 behavior-change explanation (for the user's manual
  confirmation) + calibration record

## Calibration record

(Implemented 2026-09-25)

- All three anchors still exist, no invalid entries; measured gates: pyright 0 diagnostics, `test_editor_core.py` all
  green (6 new cases: CRLF round-trip, CR write-back, new-file LF, two outdent cases, single-step undo contract).
- **N1 behavior-change calibration**: `Document.__init__` gained an `eol: str = "\n"` field; `open()` calls the new
  `_dominant_eol(text)` before normalization (counts CRLF / isolated LF / isolated CR and takes the most frequent,
  ties broken as CRLF > LF > CR); `save()` writes back per `self.eol` before encoding. The atomic-write chain was not
  touched. **Pending manual confirmation by the user on a real CRLF file**; rollback is cheap if unsatisfactory
  (single point: `Document.eol`).
- **N6 semantic calibration (accepted by the main agent)**: an empty replacement changes from a silent no-op to
  deleting the match — `replace_current` has no product callers (only tests touch it), so the difference is
  unreachable; regex backreference expansion is preserved.
- N5: the space branch changed to `rrem = removed % tab_width` and `" " * (removed - (rrem or tab_width))`; whole-tab
  stripping untouched; `max(0, …)` removed.
