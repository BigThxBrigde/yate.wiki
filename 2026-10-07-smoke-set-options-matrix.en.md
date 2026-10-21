# Smoke Test Pre-existing Failure Fix: `set_options_matrix / keymap_warned` — 2026-10-07

> Discovery path: Hit during the independent review phase of issue IKJUWP (callback aliasing), branch `ref/callable-aliases`, when `code-review-expert` ran the full smoke test; the review reproduced the same failure on a clean `master` export, confirming it is **unrelated to this branch** and is a pre-existing defect (latent since `8b529d4`).

> Related plan: [callable-aliases-plan.md](../documents/callable-aliases-plan.md) §9 Gate Table.

## I. Symptom

`python -m tools.smoke_test run --skip-slow` full smoke test: 101/102 scenarios, 1235/1236 checks, single failing item

```

set_options_matrix / keymap_warned   expected True / actual False

```

Re-running the single scenario also fails (unrelated to concurrency, ruling out timing-related flakiness).

## II. Root Cause (Evidence Chain)

The failing assertion is located at `tools/smoke_test/scenarios/view.py:113` (before fix):

```python

await run_command(pilot, "set keymap=nope")

checks.append(Check("keymap_warned", True, "unknown keymap" in message_text(app)))

```

The actual message for `:set keymap=nope` is determined by the **option table** (`yate/commands.py:268-270`):

```python

parsed = spec.parse(value)

if parsed is None:

    editor.message(spec.invalid_message, kind="warn")

```

And the option's `invalid_message` is `"keymap must be vsc or vim"` from `yate/config.py:264`

— `_parse_keymap` returns `None` for unregistered names, taking the "invalid value" branch, **not** the `unknown keymap: ... (vsc|vim)` message at `yate/editor.py:750`

(the latter belongs to the `:keymap <name>` command path, still in use to this day; the two paths have always had different wording).

Timeline forensics:

```

git log -S "unknown keymap"          -- yate tools tests → 42d9b12 / 9fa5ac8 / 5c22c8d / ef1d964 (assertion and old wording contemporaneous)

git log -S "keymap must be vsc or vim" -- yate tools tests → 8b529d4 (table-driven :set, A8/A9)

```

`8b529d4 refactor(config): split the loader into yaterc.py and table-drive :set`

moved parsing and messaging into `SET_OPTION_SPECS`, changing the wording accordingly, while the smoke assertion was still pinned to the old string, causing it to fail consistently from then on. In `tools/smoke_test/smoke_baselines/set_options_matrix.json`, `keymap_warned` is recorded as `ok: true` — that is a baseline captured before A8; the baseline serves only as a reference and does not participate in the verdict, so the failure was always masked by "the baseline says it's good."

Conclusion: **Product behavior is correct; the test assertion is stale.** The fix is to correct the assertion, not to revert the message to the old wording (the table-driven wording is intentional and consistent with other options' `invalid_message`).

## III. Fix

`tools/smoke_test/scenarios/view.py` — the assertion now **follows the option table** instead of pinning a literal:

```python

from yate.commands import SET_OPTION_INDEX

...

        # The reject wording lives in the option table (A8), so read it from

        # there instead of pinning a literal that a table edit would outdate.

        keymap_reject = SET_OPTION_INDEX["keymap"].invalid_message

        checks.append(Check("keymap_warned", True,

                            keymap_reject in message_text(app)))

```

This way the assertion still verifies the contract that "an invalid keymap is rejected **and** the user sees the message agreed in the table," but a future wording change will no longer cause the smoke test to fail consistently. The baseline file needs no change: both label and expected are unchanged, and after the fix the actual value returns to `true`, consistent with the baseline.

Ruling out collateral issues: the same scenario's `option_warned` (`"unknown option"`) corresponds to `yate/commands.py:266`, which was untouched by A8 and has always passed in the full smoke test, so it remains as-is.

## IV. Verification (run by main agent personally, within worktree `.venv`)

| Command | Exit Code | Result |
|---|---|---|
| `python -m tools.smoke_test run --scenario set_options_matrix --no-color` | 0 | **16/16 checks**, including `keymap_warned = True` |
| `python -m tools.smoke_test run --skip-slow --no-color` | 0 | **102/102 scenarios, 1236/1236 checks** (101/102 before fix) |
| `python -m pyright yate/ tests/ tools/` | 0 | `0 errors` |
| `python -m pytest tests/ -q` | 0 | All green (test code only changed, product source unchanged) |

## V. Lessons Beyond the Immediate Fix

The same batch audited other points that might have suffered similar rot; the conclusion is no change needed:

- Across the whole repo, only this one assertion pins a `:set` option-table wording (`grep "unknown keymap"` only hits the other command path at `yate/editor.py:750` and this scenario);
- The other smoke assertions' wording (`unknown option`, `keymap`, `theme`, `terminal_height`, etc.) all come from code paths not rewritten by A8/A9;
- Suggested follow-up (not done, out of scope for this task): if the smoke baseline were changed from "reference only" to "participating in verdict," such stale assertions would surface at recording time; the change touches baseline comparison logic and needs a separate initiative.
