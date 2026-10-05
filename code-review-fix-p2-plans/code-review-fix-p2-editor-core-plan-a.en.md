# SP1 — editor_core Kernel (N1 N5 N6)



> **Implementation Status**: ✅ Implemented — 2026-10-05 full review: documentation claims are consistent with code artifacts.



## Exclusive File List



**Product (explicit per-file authorization from the task brief):**

- `yate/editor_core/document.py` (N1)

- `yate/editor_core/buffer.py` (N5)

- `yate/editor_core/search.py` (N6)



**Tests:** `tests/test_editor_core.py` (only add new cases; existing cases must not be modified)



Do not touch any other file; report out-of-scope findings to the lead agent.



## Step 0: Status Review



Verify each P2 original-source anchor line by line (N1: document.py normalizes EOL to LF on open; N5: buffer.py removes space indentation by tab_width; N6: search.py `replace_current` implemented independently). If line numbers have drifted, record them in the "Calibration Log" section of this file and sync the P2 original.

Any item that has disappeared (fixed elsewhere) → skip implementation, only backfill.



## Item Execution



### N1 — Save Writes Back Using the Original Dominant EOL (Behavior Change)



1. **Input**: P2 original N1 line (strategy: record the original dominant EOL on open, write back using it on save; existing files only, new files always use LF).

2. **Steps**:

   - `Document` detects each line ending on open and stores the dominant EOL (crlf / lf / cr) as an instance attribute;

   - `save()` writes back using that attribute (LF files and newly created files keep current behavior, writing LF);

   - docstring documents the behavior (including the boundary case of externally changing EOL via `:w`: governed by detection at open time).

3. **Output**: After editing and saving a CRLF file, line endings remain CRLF; LF files are unchanged.

4. **Acceptance**: Add a round-trip case — construct a CRLF file → open → edit → save → re-read and assert CRLF is preserved; new file still saves as LF; when CR stands alone as a class, write back using the recorded value.

5. **Note**: Coordinate with atomic write (mkstemp + os.replace) — detection happens at the load stage, leaving the save chain untouched.



### N5 — Outdent Aligns to the Previous Tab Stop



1. **Input**: P2 original N5 line (`rrem = removed % tab_width`, `removed - (rrem or tab_width)`; whole-Tab stripping is preserved).

2. **Steps**: Only modify the space-indentation branch; keep the whole-Tab stripping and mixed-indentation paths as-is.

3. **Output**: With tab_width=4, outdenting "3 spaces" removes 3 and "8 spaces" removes 4.

4. **Acceptance**: Add two assertion cases (3 spaces → 0; 8 spaces → 4); existing outdent cases all pass.



### N6 — `replace_current` Reuses `replace_range`



1. **Input**: P2 original N6 line (internally switch to calling `replace_range`, remove the duplicate implementation).

2. **Steps**: Change to a delegated call; confirm cursor/undo semantics match the current implementation (read both sides and compare before deleting).

3. **Output**: Zero behavior change, duplicate implementation removed.

4. **Acceptance**: Existing replace cases all pass; if a semantic difference is found after delegation (e.g. anchor handling), stop and report — do not silently change semantics.



## Closing Checklist



- [ ] `.venv\Scripts\python.exe -m pyright yate/editor_core/document.py yate/editor_core/buffer.py yate/editor_core/search.py tests/test_editor_core.py` → 0 diagnostics

- [ ] `.venv\Scripts\python.exe -m pytest tests/test_editor_core.py -q` → exit 0

- [ ] Report: list of changes + actual run commands and results + N1 behavior change description (for manual user confirmation) + calibration log



## Calibration Log



(Implemented 2026-09-25)



- All three anchor points still exist, no expired items; gate measured: pyright 0 diagnostics, `test_editor_core.py` all green

  (6 added: CRLF round-trip, CR write-back, new-file LF, two outdent cases, single-step undo contract).

- **N1 behavior change calibration**: `Document.__init__` adds `eol: str = "\n"` field; `open()` calls the newly added

  `_dominant_eol(text)` before normalization (counts CRLF/isolated LF/isolated CR and takes the most frequent, ties broken CRLF > LF > CR);

  `save()` writes back using `self.eol` before encode. Atomic write chain unchanged. **Awaiting manual user confirmation on a real CRLF file**;

  if unsatisfied, can be rolled back at low cost (single point `Document.eol`).

- **N6 semantic calibration (accepted by lead agent)**: empty replacement changes from silent no-op to deleting the match — `replace_current`

  has no product callers (reached only by tests), so the difference is unreachable; regex backreference expansion is preserved.

- N5: space branch changed to `rrem = removed % tab_width`, `" " * (removed - (rrem or tab_width))`,

  whole-Tab stripping untouched, removed `max(0, …)`.
