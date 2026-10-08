# Pre-existing smoke-test failure fix: `set_options_matrix / keymap_warned` — 2026-10-07



> Discovery path: independent review step of issue IKJUWP (callback aliasing) on branch `ref/callable-aliases`,

> hit when `code-review-expert` ran the full smoke test; the review reproduced the same failure on a clean export of `master`,

> confirming it is **unrelated to this branch** — a pre-existing defect (latent since `8b529d4`).

> Related plan: [callable-aliases-plan.md](../documents/callable-aliases-plan.md) §nine gating table.



## I. Symptom



`python -m tools.smoke_test run --skip-slow` full smoke run: 101/102 scenarios,

1235/1236 checks, the only failing item



```

set_options_matrix / keymap_warned   expected True / actual False

```



Re-running the single scenario also fails (unrelated to concurrency, ruling out timing-related flakiness).



## II. Root cause (evidence chain)



The failing assertion is at `tools/smoke_test/scenarios/view.py:113` (before the fix):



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



And this option's `invalid_message` is `"keymap must be vsc or vim"` from `yate/config.py:264`

— `_parse_keymap` returns `None` for unregistered names, taking the "invalid value" branch,

**not** the `unknown keymap: ... (vsc|vim)` message at `yate/editor.py:750`

(the latter belongs to the `:keymap <name>` command path, still in use to this day; the two paths have always had different wording).



Timeline forensics:



```

git log -S "unknown keymap"          -- yate tools tests → 42d9b12 / 9fa5ac8 / 5c22c8d / ef1d964（断言与旧文案同期）

git log -S "keymap must be vsc or vim" -- yate tools tests → 8b529d4（表驱动 :set，A8/A9）

```



`8b529d4 refactor(config): split the loader into yaterc.py and table-drive :set`

moved the parsing and messages into `SET_OPTION_SPECS`, changing the wording, while the smoke assertion remained pinned to the old string,

causing it to fail consistently from then on. In `tools/smoke_test/smoke_baselines/set_options_matrix.json`,

`keymap_warned` is recorded as `ok: true` — that is a baseline recorded before A8; the baseline only serves as a reference and is not used for pass/fail judgment,

so the failure was always masked by "the baseline says it's good."



Conclusion: **the product behavior is correct, the test assertion is stale**. The fix direction is to fix the assertion, not to revert the message to the old wording

(the table-driven wording is intentional design and is consistent with the `invalid_message` of other options).



## III. Fix



`tools/smoke_test/scenarios/view.py` — the assertion is changed to **follow the option table** instead of pinning a literal:



```python

from yate.commands import SET_OPTION_INDEX

...

        # The reject wording lives in the option table (A8), so read it from

        # there instead of pinning a literal that a table edit would outdate.

        keymap_reject = SET_OPTION_INDEX["keymap"].invalid_message

        checks.append(Check("keymap_warned", True,

                            keymap_reject in message_text(app)))

```



This way the assertion still verifies the contract that "an illegal keymap is rejected **and** the user sees the message agreed in the table",

but changing the wording next time will no longer cause the smoke test to fail consistently. The baseline file needs no change: neither label nor expected changed,

after the fix the actual value returns to `true`, consistent with the baseline.



Ruling out collateral issues: the `option_warned` (`"unknown option"`) in the same scenario corresponds to

`yate/commands.py:266`, which was not touched by A8; it has always passed in the full smoke run and remains as-is.



## IV. Verification (run by the main agent personally, within the worktree `.venv`)



| Command | Exit code | Result |
|---|---|---|
| `python -m tools.smoke_test run --scenario set_options_matrix --no-color` | 0 | **16/16 checks**, including `keymap_warned = True` |
| `python -m tools.smoke_test run --skip-slow --no-color` | 0 | **102/102 scenarios, 1236/1236 checks** (before fix 101/102) |
| `python -m pyright yate/ tests/ tools/` | 0 | `0 errors` |
| `python -m pytest tests/ -q` | 0 | all green (pure test-code change, product source unchanged) |



## V. Generalization



Checked the other points that might have suffered similar rot in the same batch; the conclusion is no change needed:



- Across the whole repo, only this one assertion pins the `:set` option-table wording (`grep "unknown keymap"` only hits

  the other command path at `yate/editor.py:750` and this scenario);

- the wording hit by other smoke assertions (`unknown option`, `keymap`, `theme`, `terminal_height`, etc.)

  all come from code paths not rewritten by A8/A9;

- suggested follow-up (not done, out of scope for this task): if the smoke baseline were changed to "participate in judgment" rather than pure reference,

  such stale assertions would be exposed at recording time; the change scope involves baseline comparison logic and needs a separate initiative.
