# yate Code Review — Recheck Supplement — 2026-09-25

## Recheck Supplement — 2026-09-25

> Source: 2 improvement items reported by an external review tool, pointing at
> `editor_core/document.py` and `editor_view/editor.py`; verified on the spot by the
> main agent reading the code: **① does not hold (the described code does not exist;
> false positive)**, **② holds and is unfixed**. Both are logged here, **neither is
> fixed**. Recheck baseline: current code as of 2026-09-25 (branch
> `issues/nice-to-have-enh`).

- ⛔ **Behavior of EOL write-back for embedded `\r` inside the buffer needs confirmation
  (does not hold / false positive, functional)** — Reported location:
  [`document.py` `save()`](../../yate/editor_core/document.py)
  **Report description**: on save, `if self.eol != "\n": text = text.replace("\n", self.eol)`;
  if content pasted or inserted during editing contains literal `\r`, CRLF files could end
  up with abnormal sequences such as `\r\r\n`.
  **Verification conclusion: the premise does not hold**, on four grounds:

  1. A repo-wide search of `yate/` for `\beol\b` (including `fileformat`) yields **0
     hits** — `Document` has no `eol` attribute, and **no EOL write-back (LF→CRLF)
     conversion exists anywhere in the codebase**;
  2. [`save()` line 168](../../yate/editor_core/document.py#L168) takes
     `self.buffer.get_text()` and directly `encode`s it to disk with **no newline
     replacement whatsoever**, so it is impossible to layer `\r\r\n` on top of existing `\r`;
  3. The only newline normalization is in [`Document.open()` line 67](../../yate/editor_core/document.py#L67),
     and it does **exactly the defensive
     normalization the suggestion asks for**: `text.replace("\r\n", "\n").replace("\r", "\n")`
     — i.e. "collapse to LF on read, write LF uniformly on save" (the comment above
     `open()` states this contract explicitly);
  4. If the suggested fix were added to `save()`, it would instead add a conversion to a
     code path that does not exist.

  **Disposition**: archived as a false positive. The record is kept so it can be
  rechecked if an EOL option is ever actually introduced.
  **Derived observation (not filed as an item; no reachable path for now)**:
  `TextBuffer.insert_text`
  ([buffer.py:309](../../yate/editor_core/buffer.py#L309)) does not handle CR; however
  the editor currently has **no system clipboard paste wired in** (the `paste` action
  goes through the internal register, see [actions.py:117](../../yate/actions.py#L117);
  the `Paste` event is consumed only by the terminal panel,
  [terminal.py:224](../../yate/editor_view/terminal.py#L224)), so literal `\r` has no
  way into the buffer. **If a system clipboard paste entry point is added in the future,
  CR normalization must be done at that entry point**, otherwise files containing bare
  CR will be written out.

- [ ] **`HighlightProbe.doc` should use a precise type (Low, maintainability)** —
  [`editor.py:62`](../../yate/editor_view/editor.py#L62)
  ```python
  @dataclass(frozen=True)
  class HighlightProbe:
      doc: object     # ← loose type, weakening the probe's static-check value as a public debug interface
  ```
  **Verification: holds.** Line 19 of that file already has
  `from yate.editor_core.document import Document`, so it can be tightened directly to
  `doc: Document`. As a product of the previous round's S28 (tests deep-accessing private
  highlight attributes), the probe is the only interface tests are allowed to touch, and
  type precision directly determines the guard's effectiveness.
  **Fix notes (from verification)**:
  - The initializer on line 144 of the same file, `self._hl_doc: object = None`, also
    needs changing, but since it is a **`None` initializer**, writing `Document` directly
    would be flagged by pyright strict; it should become `Optional[Document] = None`;
    whereas `HighlightProbe.doc` is constructed with a real value passed in by
    `highlight_probe()`, so it can be typed `Document` without Optional;
  - The affected guard is [test_app_textual.py:338-343](../../tests/test_app_textual.py#L338-L343)
    (`highlight_probe().doc is editor.doc`) — an identity comparison, so tightening the
    type does not affect it passing.
