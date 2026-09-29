# yate Code Review — readonly feature Review (Two Rounds) — 2026-09-26

## readonly feature Review (Two Rounds) — 2026-09-26

> **Scope**: the read-only mode feature on the `issues/readonly-opt-impl` branch (`cfd9d12..dd47be0`, including the
> `c3fcd6f` merge into master). Two review rounds: **local self-review** (main agent before the PR + 2 verification
> subagents cross-checking, fix commits `8b6b1b4`/`d960a08`) and the **Gitee PR #24 review** (1 blocking + 8 improvements, fix commits
> `1f82fae`/`dd47be0`). For the item-by-item handling rationale and the measured gates see
> [readonly-option-plan.md §5](../documents/readonly-option-plan.md).
> **Gates (measured 2026-09-26)**: pyright 0 diagnostics across the repo; pytest 1239 passed / 7 skipped;
> architecture guard tests 13 passed.
>
> **Gitee PR #24 AI teammate review record** ([original comment](https://gitee.com/jermaine/yate/pulls/24#note_51374919_conversation_190960220),
> reviewed 2026-09-26 19:30): verdict ⛔ **1 blocking + 8 improvements, please revise before merging**; risk level
> **medium**. Four-dimension assessment: functionality and logic ❌ failed; security ⚠️ needs improvement; performance ✅ passed;
> maintainability ⚠️ needs improvement. Potential impact (summary of the original text): the blocking item makes `--readonly`
> ineffective as soon as a new document is opened within the session — users might mistakenly modify content in a session they
> believe is read-only; `Document.save()` lacks an L0 guardrail and could be bypassed by extensions via `api.doc.save()` to
> write to disk despite read-only. The PR section entries below have been compared item by item against the original comment
> (9/9 matched, nothing missing, nothing added); all were fixed in `1f82fae`/`dd47be0`; improvement 2 duplicated a local
> self-review item and was deduplicated.

### Local Self-Review (commits 8b6b1b4, d960a08)

- [x] **Status bar `name_budget` fails to subtract `lock_cells` (Minor, behavior)** —
  [`statusbar.py:119`](../../yate/editor_view/statusbar.py#L119)
  with read-only + long filename truncation, the right block overflows by 2 columns and gets clipped.
  *✅ Fixed (2026-09-26, `8b6b1b4`) — budget subtracts `lock_cells`; guard: with a 100-character filename the pilot
  asserts the right block still hugs the edge (`test_readonly_statusbar_lock_keeps_right_block_visible`).*

- [x] **vim `i/I/a/A` still enter INSERT when read-only, inconsistent with the `o/O` entry rejection (Minor, behavior)** —
  [`vim.py:374-393`](../../yate/keymaps/vim.py#L374-L393)
  after entering insert mode, a warning is emitted on every keystroke; `o/O` instead are rejected at the entry point and the cursor had already moved before the error was raised (single-key ghost movement).
  *✅ Fixed (2026-09-26, `8b6b1b4`) — the insert entry branch of `_handle_normal` pre-checks at entry and raises
  `BufferReadOnlyError` (aligned with vim E21), no longer moving the cursor; guard: a 6-key unit test
  `test_insert_entry_refused_on_read_only_buffer` (asserts it stays in NORMAL and the content is unchanged).*

- [x] **`set_readonly` docstring says "Toggle" but it actually sets an explicit value; the manual en/zh have the same problem (Low)** —
  [`editor.py:1112`](../../yate/editor.py#L1112)
  *✅ Fixed (2026-09-26, `d960a08`) — docstring and manual en/zh uniformly changed to "Set/设置" in all three places.*

- [x] **`_open_readonly` docstring claims an unnamed/welcome no-op case (that path is unreachable, Low)** —
  [`editor.py:364`](../../yate/editor.py#L364)
  both call sites always pass either a Document with a path or None; the described case does not exist and is misleading.
  *✅ Fixed (2026-09-26, `8b6b1b4`) — docstring rewritten to describe the actual situation; the method was subsequently
  deleted in the PR blocking-item-1 refactor below, and this entry is kept for the record only.*

- [x] **`execute_action` does not document the "action refused due to read-only returns True" contract (Low, R10 related)** —
  [`editor.py:663`](../../yate/editor.py#L663)
  the docstring only says "False when it is unknown", while the return value determines whether a key falls through.
  *✅ Fixed (2026-09-26, `8b6b1b4`) — docstring supplemented with the refusal→True (request consumed and message shown) semantics.*

- [x] **Extension docs lack a note about `doc.save()` direct calls bypassing read-only (Low)** —
  [`extensions.en.md`](../../yate/docs/extensions.en.md) / `extensions.zh.md`
  *✅ Fixed (2026-09-26, `d960a08` note) — subsequently tightened into the L0 guardrail semantics by PR improvement 6 below.*

### Gitee PR #24 Review (commits 1f82fae, dd47be0)

- [x] **(Blocking) `--readonly` only affects the startup file arguments; later opens within the session do not inherit it (Major)** —
  [`editor.py`](../../yate/editor.py) `_open_target` applies the flag only on the startup path;
  later opens via `:e`/splits/the explorer etc. are unrestricted.
  *✅ Fixed (2026-09-26, `1f82fae`) — the flag pushed down into `_open_document` / `_open_document_async`
  (the convergence point of all open paths): newly opened documents always inherit; reuse detection via `session.is_open` —
  reopening an already-unlocked document does not re-lock it; `_open_readonly` deleted; manual en/zh updated to session semantics. Guard:
  `test_readonly_session_applies_to_later_opens` (including a reuse-without-re-locking sequence).*

- [x] **The save-refused message misleads users into unlocking and overwriting the source file, and there is no proper save-as outlet (Major)** —
  [`editor.py:510-538`](../../yate/editor.py#L510-L538)
  the message only states the refusal, with no guidance; `:saveas` did not exist before.
  *✅ Fixed (2026-09-26, `1f82fae`) — message rewritten to guide toward `:saveas`; added the `:saveas` command +
  `Editor.save_as` (vim `:sav` semantics: unlock first before committing the write, roll back the flag if the write fails); manual en/zh
  gained a `:saveas` line and command quick-reference. Guard: `test_readonly_saveas_writes_elsewhere_and_unlocks`
  (source file untouched, buffer unlocked, a subsequent `:w` writes to the new path). Incidental finding: the first version of the command description contained the fuzzy subsequence `t-h-e-m-e`, which made the command palette match one extra entry for the input "theme" and broke the existing `filtered_count == 1` assertion;
  the description was rewritten to avoid it.*

- [x] **`Document.save()` can be called directly by extensions to bypass read-only (Major)** —
  [`document.py`](../../yate/editor_core/document.py)
  the review only suggested "documenting it"; after actually reading the code, it was tightened instead.
  *✅ Fixed (2026-09-26, `1f82fae`) — L0 guardrail: raise `BufferReadOnlyError` when read-only (extension
  `api.doc.save()` can no longer bypass it); the extension docs note changed to "clear the flag first before persisting (`:saveas` does exactly this)".
  Guard: `test_save_refused_on_read_only_document`.*

- [x] **`execute_action` does not refresh the UI after catching a read-only exception (Minor)** —
  [`editor.py:677-679`](../../yate/editor.py#L677-L679)
  *✅ Fixed (2026-09-26, `1f82fae`) — added `refresh_ui()` (a refused action may have moved the cursor/changed anchors before raising).*

- [x] **`accept_completion` handled asymmetrically with the keystroke path (Minor)** —
  [`editor.py:1282`](../../yate/editor.py#L1282)
  *✅ Fixed (2026-09-26, `1f82fae`) — added `refresh_ui()`; the popup is already closed before the buffer write,
  so no state residue on exception (verified upon re-check).*

- [x] **readonly and show_hidden boolean parsing conventions diverge (Minor)** —
  [`commands.py:125`](../../yate/commands.py#L125)
  *✅ Fixed (2026-09-26, `1f82fae`) — extracted module-level `_TRUTHY`/`_FALSY` + `_parse_bool` shared by both branches;
  invalid show_hidden values changed from silently treated as False to a warning.*

- [x] **`icons.py` comment glyphs lost (Low)** —
  [`icons.py`](../../yate/editor_view/icons.py)
  the PLUG/LOCK comments were reduced to `#  (description)` — the review tool does not render Nerd Font glyphs.
  *✅ Fixed (2026-09-26, `1f82fae`) — a script restored the `# <glyph> (description)` convention (codepoints verified via repr).*

- [x] **Tests hardcode `"\uf023"` and status bar text concatenation is duplicated (Low)** —
  [`test_app_textual.py`](../../tests/test_app_textual.py)
  *✅ Fixed (2026-09-26, `dd47be0`) — assertions now reference `icons.LOCK`; a `_status_strip` helper was added
  for deduplication. (Review improvement 2 "`name_budget` fails to subtract" is the same item as the local self-review; the review was based on an older HEAD, so it was deduplicated.)*

### Items Ruled Out After Investigation (recorded to prevent re-raising)

- **Guardrails firing before the no-op early return**: keys that should be silent no-ops, such as `u` on an empty undo stack, `p` on an empty register, `J` on the last line, etc., also trigger the read-only warning. Both verifiers (2/2) judged it to be **reasonable design** — uniform interception at the entry point guarantees no partial writes,
  consistent with vim E21 behavior, no state corruption; not listed as a defect.
