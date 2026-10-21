# 2026-10-17 Branch `enh/full-repo-audit` Four-Skill Joint Review (Round 3)

- Branch: `enh/full-repo-audit` (worktree `../yate-full-repo-audit`, HEAD `58116ba`)

- Scope: all changes in `git diff master...HEAD` (28 files, +2717/−205; of which 10 code files

  +357/−181, the rest being plan/rule/review documents)

- Form: **read-only factual document** — records only findings and verification conclusions, contains no remediation schedule (doc-conventions §二.1)

- Review chain: per user instruction, `TRAE-code-review` / `TRAE-security-review` /

  `python-code-review` / `pr-review` four skills independently review the same diff in sequence; the main agent aggregates and de-duplicates

- Cross-references: previous two rounds of review and fixes

  [`2026-10-17-full-repo-audit-code-review.md`](2026-10-17-full-repo-audit-code-review.md),

  [`../documents/full-repo-audit-code-review-fixes-plan.md`](../documents/full-repo-audit-code-review-fixes-plan.md)

  (C-1…C-6 all landed); remediation plan

  [`../documents/full-repo-audit-four-review-fixes-plan.md`](../documents/full-repo-audit-four-review-fixes-plan.md)

## I. Per-Skill Conclusions

| # | Skill | Conclusion | Findings (pre-dedup) |
|---|---|---|---|
| 1 | TRAE-code-review | REQUEST_CHANGES | 1 MAJOR (FS-1) + 2 verifier cross-confirmations |
| 2 | TRAE-security-review | No exploitable issues (✅ clean) | 0 — this diff adds no new input entry/exit points; emulator clamping narrows the attack surface |
| 3 | python-code-review | MINOR ISSUES | 1 WARNING (same item as FS-1) + zero SUGGESTION |
| 4 | pr-review | See §III Gate and Adjudication | 1 MAJOR (same item as FS-1); architecture boundary self-check six dimensions, zero violations |

**Net findings after dedup: 1 code defect (FS-1, MAJOR) + 1 documentation wording inaccuracy (FS-2, MINOR).**

## II. Per-Finding Details

### FS-1 [MAJOR] `key_name` decoding of kitty CSI-u modifier bits omits base offset subtraction, round-trip is inconsistent

- Location: `yate/keymaps/keys.py:172-180` (the new L0 file moved wholesale from `base.py` in this branch)

- Evidence (runtime probe, 2026-10-17, main agent empirical measurement):

  - `parse_key("<ctrl-1>")` → `'\x1b[49;5u'` (kitty convention `mod = 1 + bitmask`,

    shift=1 / alt=2 / ctrl=4)

  - `key_name('\x1b[49;5u')` → `'<shift-ctrl-1>'` (should be `<ctrl-1>`)

  - `key_name('\x1b[49;6u')` → `'<alt-ctrl-1>'` (should be `<shift-ctrl-1>`)

- Root cause: `parse_key` emits codes per the kitty protocol (modifier field = 1 + bitmask), but `key_name` decoding

  (`m = re.fullmatch(r"\x1b\[(\d+);(\d+)u", key)` then `mod & 1` / `mod & 2` /

  `mod & 4`) treats the modifier field as a **bare bitmask**, misclassifying the base offset 1 as the shift bit.

- Reachability: the default key table [`yate/keymaps/vsc.py:113`](../../yate/keymaps/vsc.py) binding

  `<ctrl-1> → focus_editor` goes through `KeyBinding.key_label` (`keymaps/base.py:49-51`)

  into the help overlay, where the label displays as `<shift-ctrl-1>`; extension/user bindings behave the same.

- Provenance: the defect was moved wholesale from `base.py` along with `c525d70` (keymaps split), not newly written in this round; but

  keys.py is a new file added in this diff, so by the "diff-introduced surface" criterion it counts as a finding of this round.

- Cross-validation: TRAE-code-review skill §5.5 dual verifier subagents confirm existence and severity in parallel

  (2/2, high confidence), consistent with the main agent's probe on all three sides.

### FS-2 [MINOR] Fix plan document's statement on C-4 distinguishability is inaccurate (documentation wording, not code)

- Location: [`../documents/full-repo-audit-code-review-fixes-plan.md`](../documents/full-repo-audit-code-review-fixes-plan.md)

  §六 Wave B: "negative distinguishes old implementation, old implementation gets `4`"

- Empirical derivation: under a narrow region (DECSTBM 1;2), the old clamp `min(count, rows)` yields 4 iterations and the new clamp

  yields 2, but **under both implementations `emu.max_scroll()` is 2** (the region's 3rd/4th scrolls are idempotent no-ops,

  producing no further scrollback) — the test's discriminative power comes from the work upper bound, not from that assertion value.

- Impact: the execution record statement in the plan document does not match empirical measurement (the test case itself remains valid, and the anchoring semantics are correct).

## II·Addendum, FS-3 (acceptance-phase appended report, discovered during 2026-10-17 implementation)

None of the four-skill reviews ran a smoke test; exposing when Wave A acceptance re-ran the smoke gate in combination:

### FS-3 [MAJOR] Smoke replace scenario did not sync the per-match confirm loop contract (pre-existing on master)

- Symptom: `replace_single_all` FAIL(3) / `replace_all_clamp` FAIL(4) — after the second enter,

  zero replacements, matches not cleared, `modified` False.

- Characterization (triple evidence): stash A/B controlled-failure diffs are byte-identical + re-running on master main also fails →

  **not introduced by this branch**; root cause is master `ad237e5` (2026-10-16) which changed F4 replace into a per-match confirm loop

  (after the second enter it enters `replace_confirm`: y for one-by-one / a for all / q to quit), while the smoke scenario still asserts

  the old "second enter replaces all".

- Disposition: per the full-repo-audit branch charter, fix it in this branch (scenario adds `replace_confirm` anchor + `a`

  all-replace fallback key), see remediation plan Wave A2.

## III. pr-review Gate Empirical Results (main agent personally ran, worktree sandbox)

| Gate | Result | Exit Code |
|---|---|---|
| `python -m pyright yate/ tests/ tools/` | 0 errors / 0 warnings / 0 informations | 0 |
| `python -m pytest tests/test_architecture.py -q` | 32 passed | 0 |
| `python -m pytest tests/ -q` | 2485 passed, 9 skipped (progress dots counted character-by-character, zero F/E) | 0 |
| `python -m pytest tests/ -q --cov --cov-fail-under=75` | TOTAL 91% (`coverage report`, same water level as the 91.94% pre-branch) | 0 (≥75) |

Architecture boundary self-check (pr-review dimension 5): this diff shows no R1–R14 violation signals; no new

`Protocol` / `TYPE_CHECKING` / `App[Any]` / `# type: ignore`; naming contains no

`*Feature` / `*Host` / `*Ops` / `*Delegate` / `*Controller`; `keys.py` is a compliant

L0 leaf (only `import re`); `base.py` re-export form is consistent with internal usage

(`KEY_ALIASES` / `SPECIAL_KEYS` are pure re-exports using explicit `as`; `key_name` / `parse_key`

have internal usage at `base.py:51,112` hence are ordinary imports).

## IV. Disposition Status

- Remediation schedule for FS-1 / FS-2 see

  [`../documents/full-repo-audit-four-review-fixes-plan.md`](../documents/full-repo-audit-four-review-fixes-plan.md)

  (cross-linked);

- Re-review (step 6 pr-review) conclusion see §VI of this record (appendix in the same file, not a separate record).

## V. Reproduction Notes (read-only)

```powershell

git -C ../yate-full-repo-audit --no-pager diff master...HEAD --stat   # 33 files / +3185-212

.venv\Scripts\python.exe -c "from yate.keymaps.keys import parse_key, key_name; print(key_name(parse_key('<ctrl-1>')))"  # <ctrl-1> (correct after FS-1 fix)

```

The probe is a one-time verification and is not committed (misc-rules §二).

## VI. Re-Review (Task Step 6, pr-review Round 2, 2026-10-17)

- Scope: cumulative diff `master...HEAD` (including the three fix commits `0f54f17` / `4fcb8df` / `02879c9`).

- Incremental six-dimension item-by-item check: functional correctness (probe + all 8 CSI-u combinations + round-trip;

  smoke scenario pinned to `replace_confirm` contract anchor); security no new surface; performance no hot-path change;

  maintainability (English comments, docstring corrections); architecture zero violations (keys.py still L0 with zero new dependencies,

  no relative imports, no TYPE_CHECKING/Protocol/Any); gates all green (pyright 0/0/0,

  full 2485p/9s, architecture 32, coverage 91.97%, smoke 107/107·1304/1304, all exit 0).

- During re-review, one counting discrepancy was cleared: before and after the fix the total checks are both 1304 —

  `invariant:saved_matches_disk` is a conditional invariant (harness.py:391-399); before the fix

  `modified=False` triggered it (6 explicit + 6 invariant = 12), after the fix `modified=True` skips it

  (7 + 5 = 12), total conserved with no anomaly.

- **Conclusion: APPROVE, zero outstanding issues** — the "register → plan → implement → review" iteration reached no issue output,

  task closed.
