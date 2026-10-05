# SP4 — Documentation Backfill and Issue Closure


> **Implementation Status**: ✅ Implemented — 2026-10-05 full review: documentation self-statement is consistent with code artifacts.

> Estimate: 30min | Exclusive files: `.trae/reviews/review.md`, `.trae/documents/code-review-fix-plans/code-review-fix-nice-to-have-plan-c.md`, `.trae/documents/keybinding-fix-wt-plans/*.md`

> **(2026-09-28 review correction: originally written as `.trae/issues/review.md` — the `.trae/issues/` directory has been fully migrated to `.trae/reviews/`,

> current path is `.trae/reviews/review.md`.)**



## Goal



Align four pieces of documentation with the actual code state: review.md, P2 plan N8, this sub-plan set, and the Gitee issue reply draft.



## Implementation Steps



### Step 4.1　`.trae/reviews/review.md` (originally `.trae/issues/review.md`, directory migrated during the 2026-09-28 review)

Add a new entry "Windows Terminal keybinding failure (IKH1RA)" to the historical issues section:

- Symptom: `ctrl+p`/`ctrl+1`/`ctrl+/` fail under WT;

- Root cause: `\x1f` naming drift (`ctrl+underscore` not registered) + conhost/Textual double modifier loss (`ctrl+1` has no legacy encoding);

- Resolution: `ctrl+p` fixed with the `9fa5ac8` refactor; `ctrl+/` fixed by SP1; `ctrl+1` documented as CSI-u-only (SP3),

  the fundamental fix follows approach B in `win-keybinding-plan.md`;

- Attach measured figures (pytest/pyright pass counts, using SP5 actual values).



### Step 4.2　P2 Plan N8 Closure

In `.trae/documents/code-review-fix-plans/code-review-fix-nice-to-have-plan-c.md`, item N8:

Status ⏸ → ✅; remove the note "pending thorough fix after KeyBinding is refactored in WT";

Link this sub-plan set and `wt-keybinding-fix-plan.md`; note that `ctrl+1` is partially moved into the scope of approach B.



### Step 4.3　Sub-Plan Set Status Writeback

- `overview.md` status: pending implementation → implemented (with each SP commit sha);

- Each SP file checks its acceptance-criteria checkboxes (using actual results, not pre-checked).



### Step 4.4　Gitee Issue Reply Draft

Write to `keybinding-fix-wt-plans/keybinding-fix-wt-issue-reply.md` (new file, in Chinese):

Symptom confirmation → root cause of the three keys respectively (one paragraph, citing Textual naming facts) → fix version/commit → `ctrl+1` alternative path and follow-up fundamental fix plan → acknowledgements.

(The draft is for manual pasting to Gitee only; it is not published automatically.)



## Testing



Documentation only; none. Cross-check that the four documents have fully consistent wording on the "three keys status" (✅ fixed / ✅ fixed / 📄 documented + fundamental fix scheduled).



## Acceptance Criteria



- [ ] The four documents are consistent in wording; N8 has no dangling references;

- [ ] All commit shas actually exist (verify with `git log --oneline`).



## Rollback



Single commit revert.
