# Full-Repo-Audit Four-Skill Review Fix Plan

- Branch / worktree: `enh/full-repo-audit` @ `../yate-full-repo-audit`

- Source record: [`../reviews/2026-10-17-four-skill-review.md`](../reviews/2026-10-17-four-skill-review.md)

  (Four-skill joint review: TRAE-code-review / TRAE-security-review / python-code-review /

  pr-review, net findings FS-1 MAJOR + FS-2 MINOR)

- Execution-deviation registration: the user instruction "fully unattended … until no issues are produced" = a **pre-authorization** of the approval step in plan-before-execute §二.3; once this plan is written to disk it is deemed approved,

  and no interruption for confirmation is needed; the remaining workflow (investigate → plan → implement → gate → backfill → commit) is executed item by item as usual.

## I. Goals and Non-Goals

### Goals

1. **FS-1**: Fix `yate/keymaps/keys.py::key_name` decoding of the kitty CSI-u modifier field —

   per the kitty protocol (modifier field = 1 + bitmask, shift=1/alt=2/ctrl=4), subtract the base offset 1 before bit-testing;

   simultaneously fix the two test assertions that nailed down the erroneous behavior, and add round-trip coverage.

2. **FS-2**: Fix the inaccurate statement in `full-repo-audit-code-review-fixes-plan.md` §六 Wave B regarding the distinguishability of C-4

   ("old implementation yields 4" → measured: both implementations' `max_scroll()` equal 2,

   the distinguishing factor comes from the upper bound of work amount rather than the asserted value).

### Non-Goals

- Do not change the encoding side of `parse_key` (already correct per kitty protocol: `\x1b[{ord};5u`);

- Do not touch the keyproto subsystem (`chord_to_key_name` / `frame_to_key_name` are independent surfaces);

- Do not handle kitty event-type extensions (`;1:3u` colon form, currently falls back to repr, out of scope);

- Do not rewrite the rest of the relocation code in keys.py (keep the pure-relocation surface diff-review-friendly).

## II. Investigation Facts (all empirical)

| # | Fact | Evidence |
|---|---|---|
| 1 | `parse_key("<ctrl-1>")` → `"\x1b[49;5u"`; `key_name("\x1b[49;5u")` → `"<shift-ctrl-1>"` (wrong); `key_name("\x1b[49;6u")` → `"<alt-ctrl-1>"` (wrong, should be `<shift-ctrl-1>`) | Runtime probe 2026-10-17 (review record §二 FS-1) |
| 2 | Decoding defect point: `keys.py:171` `code, mod = int(m.group(1)), int(m.group(2))` — `mod` does not subtract the base offset, `mod & 1` misjudges the base value 1 as shift | [keys.py:169-180](../../yate/keymaps/keys.py) |
| 3 | Reachable in production: default key table `vsc.py:113` `_k("<ctrl-1>", "focus_editor", ...)` → `KeyBinding.key_label` (`base.py:51` `key_name(self.key)`) → help overlay label mislabeled | grep + base.py code reading |
| 4 | Tests nail down erroneous behavior: `test_key_notation.py:199-203` (`;1u`→`<shift-a>`、`;5u`→`<shift-ctrl-a>`、`49;5u`→`<shift-ctrl-1>`) and `:247` (round-trip assertion `<ctrl-1>`→`<shift-ctrl-1>`); root cause is that the original author misunderstood kitty modifier-field semantics when writing `key_name` and its tests, while the `parse_key` side was written correctly | [test_key_notation.py:197-247](../../tests/test_key_notation.py) |
| 5 | Only consumption surface of `key_name`: `base.py:51` (help overlay); keyproto has independent `chord_to_key_name` that does not pass through this function | Repo-wide grep `key_name` |
| 6 | All 8 kitty modifier combinations correct after fix: `1→none`、`2→shift`、`3→alt`、`4→alt+shift`、`5→ctrl`、`6→shift+ctrl`、`7→alt+ctrl`、`8→shift+alt+ctrl` | Derived from kitty keyboard protocol spec (verified combination by combination in §四) |

## III. Alternative Options and Rejection Rationale

| Option | Conclusion | Rationale |
|---|---|---|
| A. `keys.py` decoding-side `mod -= 1` (selected) | ✅ | Single-point fix; consistent with the encoding side / protocol spec; unique consumption surface, minimal blast radius |
| B. Change `parse_key` encoding to bare bitmask | ❌ | The encoding side is currently correct (kitty protocol is 1+mask); changing it would decouple from the sequences real terminals send; also the legacy key-input path (`\x1b[49;5u` direct input) would be mis-decoded |
| C. Special-case `;5u` back to `<ctrl-N>` inside `key_name` | ❌ | Treats the symptom: `;1u`/`;3u`/`;7u` etc. combinations remain wrong; accumulating special cases violates the "pure string logic" module shape |
| D. Fix FS-2 docs together with FS-1 (same commit) | ❌ | Keep code fix and doc fix as separate commits: gate semantics differ (code goes through full gate, docs exempt per misc-rules §三); mixing blurs rollback boundaries |
| E. Fix implementation only, leave tests alone | ❌ | Tests 199-203/247 assert exactly the defective behavior; not changing them turns tests red after fix; changing tests is not "assert-to-green" but correcting a mis-nailed characterization to protocol semantics |

## IV. Step-by-Step Implementation

### Wave A — FS-1 Code and Tests (gate not exempt)

**Input**: Investigation facts 1–6.

**Files changed**:

1. `yate/keymaps/keys.py` (1 line):

   `code, mod = int(m.group(1)), int(m.group(2)) - 1`, plus a comment explaining

   that the kitty modifier field is 1 + bitmask;

2. `tests/test_key_notation.py` (two function bodies):

   - `test_key_name_decodes_csi_u_modifier_bits`: change to assertions for all 8 kitty combinations

     (`1u→a` / `2u→<shift-a>` / `3u→<alt-a>` / `4u→<alt-shift-a>` /

     `5u→<ctrl-a>` / `6u→<shift-ctrl-a>` / `7u→<alt-ctrl-a>` / `8u→<shift-alt-ctrl-a>`;

     `49;5u→<ctrl-1>`、`49;6u→<shift-ctrl-1>`); docstring corrected to match semantics;

   - `test_key_name_normalises_specs_that_share_a_code`: `:247` changed to

     `== "<ctrl-1>"`;

   - `test_key_name_inverts_parse_key_for_reversible_specs`: list adds

     `"<ctrl-1>"` (ctrl-digit round-trip coverage).

**Output**: `key_name(parse_key(spec)) == spec` holds for all reversible specs.

**Acceptance commands** (real exit codes backfilled in §六):

```powershell

.venv\Scripts\python.exe -c "from yate.keymaps.keys import parse_key, key_name; assert key_name(parse_key('<ctrl-1>')) == '<ctrl-1>'; assert key_name('\x1b[49;5u') == '<ctrl-1>'; assert key_name('\x1b[49;6u') == '<shift-ctrl-1>'; assert key_name('\x1b[97;1u') == 'a'; print('ok')"

.venv\Scripts\python.exe -m pytest tests/test_key_notation.py -q

.venv\Scripts\python.exe -m pytest tests/test_keyproto.py tests/test_vsc_keymap.py tests/test_vim_keymap.py tests/test_keymap_set.py -q

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

.venv\Scripts\python.exe -m pytest tests/ -q

.venv\Scripts\python.exe -m pytest tests/ -q --cov --cov-fail-under=75

```

### Wave A2 — FS-3 Smoke-Scenario Contract Sync (acceptance append report, pre-existing on master)

**Source**: The smoke gate (107 scenarios) in the Wave A acceptance combination exposed

`replace_single_all` / `replace_all_clamp` 2 scenario failures; A/B comparison (stash fix ↔

revert) + master main checkout re-run empirically shows **unrelated to this branch, master fails the same way** — root cause is

master `ad237e5` (per-match confirm loop) changed F4 replace semantics (after the second enter

it enters a `replace_confirm` single-key loop: y for one-by-one / a for all / q to quit), while the smoke scenarios still assert against the old

"second enter replaces all" contract. Per the full-repo-audit branch charter, registered as FS-3 and fixed in this branch.

**File changed**: `tools/smoke_test/scenarios/search.py` (two scenario functions):

1. `_replace_single_all`: after the second enter, add a `replace_confirm` pattern anchor check,

   then press `a` (the loop's all-replace fallback key) to restore the "replace all" scenario intent; the original 4 terminal-state assertions

   (`replaced` / `query_kept` / `no_matches_left` / `modified`) unchanged;

2. `_replace_all_clamp`: similarly add `replace_confirm` anchor + press `a` for all-replace;

   the clamp semantics assertions (`anchor_cleared` / `cursor_inside_line` / `editable_after_replace`)

   unchanged — `ea3a323`'s clamp fix is inside `SearchEngine.replace_all`, and the loop `a` branch

   goes through the same function, so the contract is unchanged.

**Acceptance command**: `python -m tools.smoke_test run --no-color` → 107/107, exit 0.

### Wave B — FS-2 Doc Fix (pure docs, tests exempt per misc-rules §三)

**Input**: Review record §二 FS-2.

**File changed**: `.trae/documents/full-repo-audit-code-review-fixes-plan.md`

§六 Wave B: correct "negatively distinguish the old implementation, old implementation yields `4`" to the measured fact —

under a narrow region the old clamp runs 4 iterations, the new clamp runs 2, but both implementations' `max_scroll()` equal 2,

the differentiating factor comes from the upper bound of work amount; also append a correction note in §六 (keep the original text and mark the erratum,

do not silently rewrite history).

### Wave C — Re-review (task step 6)

After Wave A/B are complete and committed, use pr-review to re-review the cumulative diff; if there are issues, return to

the "register → plan → implement" loop; if no issues, wrap up.

## V. Risks and Rollback

| Risk | Mitigation | Rollback |
|---|---|---|
| Modifier-bit semantics inversion affects the real kitty keyboard input path | Verified the input path does not go through `keys.key_name` (keyproto independent; the non-kitty mode on the Textual side does not produce CSI-u); unique consumption surface, presentation layer only | Revert single commit |
| Test assertion fix introduces new coverage gap | Full enumeration of 8 combinations + round-trip list extension | Revert single commit |
| Coverage fluctuation | Fix deletes no code, only 1 line of semantics + test enhancement | Gate as backstop |
| FS-2 erratum conflicts with original review-record wording | The review record itself states a "measured inference" conclusion; the two documents cross-link consistently | No rollback needed (docs) |

```mermaid

flowchart LR

    A["FS-1<br/>keys.py:171 mod-1<br/>+ 2 处测试修正 + round-trip 扩展"] --> B["Wave A 验收<br/>探针 + 定向测试 + 全量门禁"]

    C["FS-2<br/>修复计划文档勘误"] --> D["Wave B 纯文档"]

    B --> E["提交 commit A"]

    D --> F["提交 commit B"]

    E --> G["Wave C: pr-review 复审"]

    F --> G

    G -->|无 issue| H["收尾: 回填 + 终验"]

    G -->|有 issue| I["登记→计划→实施 迭代"]

    I --> G

    style A fill:#c8e6c9,color:#1a5e20

    style C fill:#fff3e0,color:#e65100

    style H fill:#bbdefb,color:#0d47a1

```

## VI. Execution Log (2026-10-17 implementation backfill)

### Wave A (FS-1)

- `keys.py` decoding fix + no-modifier early return + comment (final form see

  [keys.py:169-182](../../yate/keymaps/keys.py)); `test_key_notation.py` three places:

  CSI-u all 8 combinations rewritten, `:247` round-trip fix, reversible list adds `<ctrl-1>`.

- Acceptance measurements (worktree sandbox):

  - probe `probe ok` (round-trip `<ctrl-1>`, `;5u→<ctrl-1>`, `;6u→<shift-ctrl-1>`,

    `;1u→a` all correct)

  - `pytest tests/test_key_notation.py -q` → exit 0

  - targeted four suites (keyproto/vsc/vim/keymap_set) → exit 0

- **Deviation log**:

  1. The plan text only wrote the single line `mod -= 1`; probe measurement showed `mod=1` (no modifier) sequences landed on `"<a>"`

     instead of the bare character, so added `if not mod: return chr(code)` early-return of 2 lines (same intent, minimal surface,

     consistent with kitty "no modifier = bare key name" semantics);

  2. Two typos in expected test values fixed in place (`;4u` spec order is `<shift-alt-a>` — code bit order

     shift→alt→ctrl).

### Wave A2 (FS-3, acceptance append report)

- `tools/smoke_test/scenarios/search.py` two scenarios add `replace_confirm` anchor +

  `a` all-replace fallback key; during implementation, first A/B (stash ↔ revert) + master re-run proved master pre-existing.

- Acceptance measurements: two scenarios 24/24 checks exit 0 → full smoke **107/107 scenarios,

  1304/1304 checks, exit 0**.

### Wave B (FS-2)

- [`full-repo-audit-code-review-fixes-plan.md`](full-repo-audit-code-review-fixes-plan.md)

  §六 Wave B appended an erratum paragraph after the note (original text preserved); pure docs exempt from tests per misc-rules §三.

### Closing Gate (final full re-test, run personally by main agent, worktree sandbox, all real exit codes)

| Gate | Result | Exit code |
|---|---|---|
| `pyright yate/ tests/ tools/` | 0 errors / 0 warnings / 0 informations | 0 |
| `pytest tests/ -q` | 2485 passed, 9 skipped (zero F/E) | 0 |
| `pytest tests/test_architecture.py -q` | 32 passed | 0 |
| `pytest tests/ -q --cov --cov-fail-under=75` | **91.97%** ≥75 | 0 (first round hit timing flake in `test_shell_command_runs_without_freezing_ui` instrumentation, exit 1: independent re-run 3/3 passed, gate re-run exit 0, qualitatively a pre-existing infrequent flake on the branch, not introduced by this change) |
| `tools.smoke_test run --skip-slow` | **107/107 scenarios, 1304/1304 checks** | 0 |

### Commits

- `0f54f17` `fix(keymaps): decode kitty CSI-u modifier field with base offset`

  ——keys.py + test_key_notation.py (FS-1, Wave A)

- `4fcb8df` `test(smoke): sync replace scenarios with per-match confirm loop`

  ——tools/smoke_test/scenarios/search.py (FS-3, Wave A2)

- `docs(audit)` this commit: review record + fix plan + index + erratum (FS-2 and this document, Wave B)
