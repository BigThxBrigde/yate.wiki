# SP4 — Documentation backfill and issue closure

> Prerequisite: SP1–SP3 committed
> Estimate: 30min　|　Exclusive files: `.trae/reviews/review.md`, `.trae/documents/code-review-fix-plans/code-review-fix-nice-to-have-plan-c.md`, `.trae/documents/keybinding-fix-wt/*.md`
> **(2026-09-28 verification correction: originally written as `.trae/issues/review.md` — the `.trae/issues/`
> directory has been migrated wholesale to `.trae/reviews/`;
> the current path is `.trae/reviews/review.md`.)**

## Goal

Bring four documents in line with the actual state of the code: review.md, P2 plan N8, this sub-plan
set, and the Gitee issue reply draft.

## Implementation steps

### Step 4.1　`.trae/reviews/review.md` (formerly `.trae/issues/review.md`, directory migrated at the 2026-09-28 verification)

Add an entry "Windows Terminal keybinding failures (IKH1RA)" to the historical issues section:

- Symptom: under WT, `ctrl+p`/`ctrl+1`/`ctrl+/` stop working;
- Root cause: `\x1f` naming drift (`ctrl+underscore` unregistered) + conhost/Textual both dropping
  modifiers (`ctrl+1` has no legacy encoding);
- Disposition: `ctrl+p` was fixed by the `9fa5ac8` refactor; `ctrl+/` fixed by SP1; `ctrl+1` documented
  as CSI-u-only (SP3), with the permanent fix going to option B of `win-keybinding-plan.md`;
- Attach measured numbers (pytest/pyright pass counts, using SP5's actual values).

### Step 4.2　Close P2 plan N8

In `.trae/documents/code-review-fix-plans/code-review-fix-nice-to-have-plan-c.md`, item N8:
status ⏸ → ✅; remove the note "pending a thorough fix after the KeyBinding WT refactor";
link this sub-plan set and `wt-keybinding-fix-plan.md`; note that part of `ctrl+1` moves into option B's
scope.

### Step 4.3　Write back sub-plan set status

- `overview.md` status: pending → implemented (attach each SP's commit sha);
- Tick the acceptance-criteria checkboxes in each SP file (using actual results, not pre-ticked).

### Step 4.4　Gitee issue reply draft

Write `keybinding-fix-wt/issue_reply_IKH1RA.md` (new file, in Chinese):
symptom confirmation → root cause of each of the three keys (one paragraph, citing Textual naming
facts) → fixed version/commit → the alternative path for `ctrl+1` and the follow-up permanent fix plan →
acknowledgments.
(The draft is for manual pasting into Gitee only; no automatic posting.)

## Tests

Pure documentation; none. Cross-check that the four documents state the "three-key status" in exactly
the same terms (✅ fixed / ✅ fixed / 📄 documented + permanent fix scheduled).

## Acceptance criteria

- [ ] The four documents are consistent in wording; N8 has no dangling references;
- [ ] All commit shas actually exist (verify with `git log --oneline`).

## Rollback

Single-commit revert.
