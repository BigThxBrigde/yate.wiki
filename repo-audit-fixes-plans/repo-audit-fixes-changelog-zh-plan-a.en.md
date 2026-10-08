# Sub-plan plan-c: CHANGELOG Chinese Translation Payoff (A5-①)


> Belongs to wave: **wave-1** (does not overlap with rules-docstring / tests-guard / assets files, can run in parallel).

> Executor: **sub-agent** (only refreshes `tools/changelog/zh_overrides.json` and the root-level `CHANGELOG.zh.md`).

> Source: review A5; research fact F1 (`--require-zh` already exists but its semantics need correction — the semantic correction belongs to wave-5 plan-e; this plan only pays off the existing backlog).


## I. Input


- `CHANGELOG.zh.md` unreleased + v0.2.9 section has 40+ `[缺中文]` placeholders (measured 36+ grep hits with truncated output);

- `tools/changelog/zh_overrides.json` (34.89 KB) has not kept up with new commits;

- Mechanism: `python -m tools.changelog zh-commit <hash> <summary> [<detail>]` upserts entries one by one (`tools/changelog/translations.py`); `python -m tools.changelog generate` re-renders the bilingual file using overrides; `python -m tools.changelog check` validates the freshness of published sections and prints `missing zh` statistics.


## II. Exclusive File List


1. `tools/changelog/zh_overrides.json`

2. `CHANGELOG.zh.md` (refreshed only via the `generate` command, not manually edited)


## III. Execution Steps


1. List the missing entries:

   ```powershell

   .venv\Scripts\python.exe -m tools.changelog check

   ```

   Record the output `missing zh: <hash, ...>` and the missing count in the `stats` line (pre-execution baseline).

2. For each missing short_sha, take the English summary from the corresponding entry in `CHANGELOG.md`, translate it into Simplified Chinese, then upsert:

   ```powershell

   .venv\Scripts\python.exe -m tools.changelog zh-commit <short_sha> "<Chinese summary>"

   ```

   Terminology follows the existing entries in `tools/changelog/zh_overrides.json` (extension / key mapping / workspace / screensaver sprite / syntax highlighting, etc.); `docs:` type commit summaries keep a concise verb-object form, consistent with the style of adjacent translated entries.

3. After all upserts, refresh the bilingual file and re-verify:

   ```powershell

   .venv\Scripts\python.exe -m tools.changelog generate

   .venv\Scripts\python.exe -m tools.changelog check

   ```

   The `check` output `missing zh translation(s)` must be **0**; `CHANGELOG.zh.md` must have zero hits for `[缺中文]`.

4. Self-check with git diff: `CHANGELOG.md` (English side) must not have any changes (overrides only affect zh rendering); if a diff appears on the en side, it means `generate` introduced unexpected behavior — stop and report.


## IV. Verification Plan


- Verification goal: clear the zh coverage gap to establish a baseline for enabling the `--require-zh` gate in wave-5 plan-e.

- Commands (exit code 0):


```powershell

.venv\Scripts\python.exe -m tools.changelog check

.venv\Scripts\python.exe -m pytest tests/test_changelog_tool.py -q

```


- Additional assertion: `Select-String -Path CHANGELOG.zh.md -Pattern "缺中文"` has zero hits.

- Manual verification: spot-read 10 translations in the v0.2.9 section to confirm no machine-translation artifacts and that terminology is consistent with old entries.


## V. Risks and Rollback


- Risk R4 (main plan): translation quality / terminology inconsistency → follow the existing overrides terminology table and perform a readability check entry by entry; `generate` may reorder the unreleased section (expected tool behavior, covered by the released-only staleness gate in check).

- Note: after payoff, if the main branch receives new commits into the unreleased section, the missing count will rise again — acceptance of this plan is based on the **git history at execution time**; before enabling the gate in wave-5, run the incremental payoff once more.

- Rollback: `git checkout -- tools/changelog/zh_overrides.json CHANGELOG.zh.md` restores with a single command.
