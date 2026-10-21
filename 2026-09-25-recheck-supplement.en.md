# yate Code Review — Follow-up Re-review — 2026-09-25

## Follow-up Re-review — 2026-09-25

> Source: 2 improvement items reported by an external review tool, pointing to `editor_core/document.py` and

> `editor_view/editor.py`; the main agent read the code on-site to verify: **① does not hold (the cited code does not exist — false positive)**,

> **② holds and was not fixed**. Both are registered here, **neither was fixed**. Review baseline: current code as of 2026-09-25

> (branch `issues/nice-to-have-enh`).

- ⛔ **Behavior of EOL write-back on `\r` embedded in buffer needs confirmation (does not hold / false positive, functional)** — reported location

  [`document.py` `save()`](../../yate/editor_core/document.py)

  **Report description**: On save, `if self.eol != "\n": text = text.replace("\n", self.eol)`,

  if content pasted or inserted during editing contains a literal `\r`, CRLF files would produce anomalous sequences such as `\r\r\n`.

  **Verification conclusion: premise does not hold**, four pieces of evidence:

  1. Repo-wide search for `\beol\b` in `yate/` (including `fileformat`) returned **0 hits** — `Document` has no `eol`

     attribute, and there is **no EOL write-back (LF→CRLF) conversion anywhere** in the codebase;

  2. [`save()` line 168](../../yate/editor_core/document.py#L168) calls `self.buffer.get_text()`

     and then directly `encode`s and writes to disk, with **no newline replacement** whatsoever, so it is impossible to stack an extra `\r\r\n` on top of an existing `\r`;

  3. The only newline normalization is in [`Document.open()` line 67](../../yate/editor_core/document.py#L67),

     and what it does **is exactly the defensive normalization suggested**: `text.replace("\r\n", "\n").replace("\r", "\n")`

     — i.e. "converge to LF on read, uniformly write LF on save" (the contract is already stated in the comment above `open()`);

  4. Adding the suggested fix code into `save()` would instead introduce a conversion on a path that does not exist.

  **Disposition**: archived as a false positive. Record retained for re-examination should an EOL option ever be introduced.

  **Derived observation (not yet an item, no reachable path at present)**: `TextBuffer.insert_text`

  ([buffer.py:309](../../yate/editor_core/buffer.py#L309)) does not handle CR; but the current editor **does not wire up system clipboard paste**

  (the `paste` action goes through an internal register, see [actions.py:117](../../yate/actions.py#L117); the `Paste` event is only consumed by the terminal panel,

  [terminal.py:224](../../yate/editor_view/terminal.py#L224)), so there is no entry point for a literal `\r` to enter the buffer.

  **Should a system clipboard paste entry be added in the future, CR normalization MUST be performed at that entry point**, otherwise a file with bare CR would be written.

- [x] **`HighlightProbe.doc` suggested to use a precise type (Low, maintainability)** —

  [`editor.py:62`](../../yate/editor_view/editor.py#L62)

```python

  @dataclass(frozen=True)

  class HighlightProbe:

      doc: object     # ← broad type, weakens the static-check value of the probe as a public debug interface

  ```

**Verified: holds.** That file already has `from yate.editor_core.document import Document` at line 19,

  so it can be tightened directly to `doc: Document`. As a product of the previous round S28 (tests deep-accessing private highlight attributes),

  the probe is the only interface tests are allowed to touch, and type precision directly determines the effectiveness of the guard.

  **Fix notes (from verification)**:

- The initial value `self._hl_doc: object = None` at line 144 of the same file also needs to change, but it is a **`None` initial value**,

  and writing `Document` directly would be flagged by pyright strict, so it should be changed to `Optional[Document] = None`;

  whereas the `HighlightProbe.doc` field is passed a real value when constructed by `highlight_probe()`, so it can be written as `Document` without Optional;

- The affected guard is at [test_app_textual.py:338-343](../../tests/test_app_textual.py#L338-L343)

  (`highlight_probe().doc is editor.doc`) — an identity comparison, so tightening the type does not affect passing.

  **✅ Fixed (2026-10-01, `68ad332`, branch `fix/reviews-open-issues-fixes`)**:

  `doc: object` → `doc: Document | None`, `_hl_doc: object = None` → `Document | None = None`.

  Divergence from the original "probe field can be written as `Document` without Optional" (since `highlight_probe()` may be legally called before the first pass,

  under pyright strict `Document | None` is the zero-diagnostic form) is recorded in

  [reviews-open-issues-fixes-plan.md](../documents/reviews-open-issues-fixes-plan.md) §三 F8 divergence record.
