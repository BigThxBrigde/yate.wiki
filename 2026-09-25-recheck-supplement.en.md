# yate Code Review — Re-review Supplement — 2026-09-25

## Re-review Supplement — 2026-09-25

> Source: 2 improvement items reported by an external review tool, pointing to `editor_core/document.py` and

> `editor_view/editor.py`; the main agent verified on-site by reading the code: **① Not valid (the cited code does not exist, false positive)**,

> **② Valid but not fixed**. Both are registered here, and **neither has been fixed**. Review baseline: current code as of 2026-09-25

> (branch `issues/nice-to-have-enh`).

- ⛔ **EOL write-back behavior on buffer-embedded `\r` needs confirmation (Not valid / false positive, functional)** — reported location

  [`document.py` `save()`](../../yate/editor_core/document.py)

  **Report description**: On save, `if self.eol != "\n": text = text.replace("\n", self.eol)`,

  if content pasted or inserted during editing contains a literal `\r`, CRLF files would produce anomalous sequences such as `\r\r\n`.

  **Verification conclusion: the premise does not hold**, with four grounds:

  1. A repo-wide search for `\beol\b` (including `fileformat`) in `yate/` returned **0 hits** — `Document` has no `eol`

     attribute, and there is **no EOL write-back (LF→CRLF) conversion anywhere in the codebase**;

  2. [`save()` line 168](../../yate/editor_core/document.py#L168) takes `self.buffer.get_text()`

     and directly `encode`s and writes to disk, **without any line-ending replacement**, so it is impossible to stack an extra `\r\r\n` on top of an existing `\r`;

  3. The only newline normalization is in [`Document.open()` line 67](../../yate/editor_core/document.py#L67),

     and what it does is **exactly the defensive normalization the suggestion asks for**: `text.replace("\r\n", "\n").replace("\r", "\n")`

     — i.e. "collapse to LF on read, uniformly write LF on save" (the comment above `open()` already states this contract explicitly);

  4. Adding the suggested fix code to `save()` would, conversely, be adding a conversion to a path that does not exist.

  **Disposition**: archived as a false positive. The record is retained for re-review should an EOL option ever be introduced.

  **Derived observation (not logged as an item, currently no reachable path)**: `TextBuffer.insert_text`

  ([buffer.py:309](../../yate/editor_core/buffer.py#L309)) does not handle CR; but the current editor **has no system-clipboard paste integration**

  (the `paste` action goes through an internal register, see [actions.py:117](../../yate/actions.py#L117); the `Paste` event is only consumed by the terminal panel,

  [terminal.py:224](../../yate/editor_view/terminal.py#L224)), so there is no entry point for a literal `\r` to enter the buffer.

  **If a system-clipboard paste entry point is added in the future, CR normalization must be performed at that entry point**, otherwise files containing bare CR will be written.

- [x] **`HighlightProbe.doc` suggested to use a precise type (Low, maintainability)** —

  [`editor.py:62`](../../yate/editor_view/editor.py#L62)

```python

  @dataclass(frozen=True)

  class HighlightProbe:

      doc: object     # ← broad type, weakens the static-checking value of the probe as a public debug interface

  ```

**Verified: valid.** Line 19 of the file already does `from yate.editor_core.document import Document`,

  so it can be tightened directly to `doc: Document`. As a product of the previous round's S28 (deep-testing private highlight attributes),

  the probe is the only interface tests are allowed to touch, and type precision directly determines the guard's effectiveness.

  **Fix caveats (from verification)**:

- Line 144 of the same file has the initial value `self._hl_doc: object = None`, which also needs changing, but it is a **`None` initial value**,

  so writing `Document` directly would be flagged by pyright strict; it should be changed to `Optional[Document] = None`;

  whereas the `HighlightProbe.doc` field is passed a truthy value when constructed by `highlight_probe()`, so it can be written as `Document` without Optional;

- The affected guard is at [test_app_textual.py:338-343](../../tests/test_app_textual.py#L338-L343)

  (`highlight_probe().doc is editor.doc`) — an identity comparison, so tightening the type does not affect passing.

  **✅ Fixed (2026-10-01, `68ad332`, branch `fix/reviews-open-issues-fixes`)**:

  `doc: object` → `doc: Document | None`, `_hl_doc: object = None` → `Document | None = None`.

  This deviates from the original note "the probe field can be written as `Document` without Optional" (since `highlight_probe()` may be legally called before the first pass,

  under pyright strict `Document | None` is the zero-diagnostic form) — see

  [reviews-open-issues-fixes-plan.md](../documents/reviews-open-issues-fixes-plan.md) §3 F8 deviation record.
