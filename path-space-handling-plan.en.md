# path-space-handling-plan (Path Space Detection and Fix, issue IKJK0B)

> **Implementation status**: ✅ Implemented — full verification on 2026-10-05: the document's self-description matches the code artifacts.

> (BUG - path space detection and fix), i.e. the leftover TODO from [diff-tool-plan.md](diff-tool-plan.md)

> S5. Execution branch: `feat/diff-tool` (PR49 unmerged, `:diff` code exists only on this branch,

> continuation task reuses the existing worktree `<worktree>` and its `.venv`, no new ones created).

## I. Goals and Non-Goals

### Goals

1. `:diff` supports paths containing spaces: `"..."` / `'...'` quoted tokens are parsed as a single path.

2. Audit all repo-wide "command-line string → path" entry points and unify quote-handling semantics:

   `:e` / `:saveas` / `:sp` / `:vs` gain paired-quote stripping (space paths remain usable without quotes).

3. `Editor.run_command` arg splitting changed to `split(maxsplit=1)`,

   preserving original in-path spaces (current `" ".join(parts[1:])` collapses consecutive spaces).

4. Backfill docs: mark diff-tool-plan.md S5 as fixed; backfill actual test results into this plan.

### Non-Goals

- Do not fix improvement items 1/2 in the PR49 review record (2026-10-03-pr49-diff-tool-ai-review.md)

  (tab highlight offset / long-line performance) — review disposition explicitly said "verify first, then act", unrelated to path spaces.

- Do not change CLI `--diff` (argparse + shell quotes, natively supports space paths, verified no change needed).

- Do not add quote stripping to prompt bar path input — semantics are scoped to the `:` command line only.

- Do not introduce escape (backslash escaping) support — conflicts with Windows path semantics; quotes are sufficient.

## II. Investigation and Evidence (Key Facts List)

| # | Fact | Location |
|---|---|---|
| F1 | `:diff` uses `args.split()` to split tokens, space paths get fragmented | `yate/commands.py:300` |
| F2 | `:e` treats the whole args as a single path (`args.strip()` → `Path(args)`); spaces usable but quotes become literals; **the "quote parsing precedent" mentioned in S5 does not actually exist** (plan doc phrasing inaccurate, this plan supplies that semantics) | `yate/commands.py:99-104` |
| F3 | `:saveas` passes the whole string into `save_as` → `_submit_save_as`, same as F2 | `yate/commands.py:46-47`, `document_flows.py:308` |
| F4 | `:sp`/`:vs` pass whole args into `split_with_path` (`args.strip()` → `Path(text)`), same as F2 | `yate/commands.py:75-79`, `window_flows.py:74` |
| F5 | `run_command` uses `text.split()` + `" ".join(parts[1:])`, consecutive in-path spaces get collapsed | `yate/editor.py:853-854` |
| F6 | CLI `--diff` goes through argparse (`nargs="+"`), shell handles quotes, space paths natively usable | `yate/cli.py:188-195` |
| F7 | All other repo-wide `.split()` call sites are unrelated to paths (textobjects syntax name / logs version string); `shlex` only in two places both with shell semantics (terminal shell / LSP launch command line), not path semantics | `textobjects.py:426`, `logs.py:140`, `shells.py:35`, `extensions/python_lsp.py:71` |
| F8 | worktree clean, `.venv` self-verified pointing to this worktree (sandbox usable) | `<worktree>` |

## III. Alternative Approaches and Rejection Reasons

### `:diff` multi-path splitting

- **Option A (adopted): self-written quote-aware tokenizer (`_split_paths`)** — whitespace splitting,

  whitespace inside `"` / `'` segments not split, quote chars stripped; unclosed quotes best-effort (trailing line remainder counts as one

  token). ~20 lines, no platform fork, Windows backslash paths preserved as-is.

- Option B (rejected): `shlex.split(posix=True)` — Windows path backslashes get eaten

  (`C:\dir` → `C:dir`), and this project's primary platform is Windows.

- Option C (rejected): `shlex.split(posix=False)` — quotes retained in token requiring a second strip,

  and single/double quote behavior is odd (`shlex`'s posix=False semantics are designed for shell, not paths).

### Single-path commands (`:e` etc.) quote handling

- **Option D (adopted): paired-quote stripping (`_strip_quotes`)** — strip only when after stripping it's still non-empty and the head/tail

  form a paired `"`/`'`; no splitting, preserving the existing usability of "unquoted space paths".

- Option E (rejected): single-path commands also go through tokenizer — `:e a b` (unquoted) would be split into two

  tokens, breaking the existing F2 behavior.

### Placement

- **Option F (adopted): helper as a module-level private function in `commands.py`** — the only consumer is

  the command table; "use a function if a function suffices, don't build a class", no new module, no leaf layer.

- Option G (rejected): sink into `registries.py` or create a new parsing leaf — over-abstraction,

  violating "don't add abstraction for hypothetical needs".

## IV. Parsing Semantics (after fix)

```mermaid

flowchart LR

    A[":&lt;cmd&gt; rest-of-line"] --> B["run_command<br/>text.split(maxsplit=1)<br/>(F5 fix: preserve original spaces)"]

    B --> C{entry}

    C -->|":diff"| D["_split_paths(args)<br/>quote-aware split into multiple tokens"]

    C -->|":e / :saveas<br/>:sp / :vs"| E["_strip_quotes(args)<br/>paired-quote strip, no splitting"]

    C -->|"other commands"| F[pass args as-is]

    D --> G[Path(token)...]

    E --> H[Path(whole segment)]

    style A fill:#bbdefb,color:#0d47a1

    style D fill:#c8e6c9,color:#1a5e20

    style E fill:#c8e6c9,color:#1a5e20

```

## V. Step-by-Step Implementation

### Step 1 — `yate/commands.py`: quote-semantics helper + wiring of five commands

- Input: §IV semantics; F1–F4.

- Changes:

  - Add module-level `_strip_quotes(text: str) -> str` and

    `_split_paths(args: str) -> list[str]` (with docstrings, PEP 257 prose style).

  - `_diff`: `tokens = _split_paths(args)`; add "quote paths with spaces" to usage hint.

  - `_edit` / `_saveas` / `_split` / `_vsplit`: pass args through `_strip_quotes` before handing downstream.

- Output: quoted paths like `"C:\my dir\a.txt"` and unquoted space paths both open as expected.

- Acceptance: `.venv\Scripts\python.exe -m pyright yate/` zero diagnostics;

  Step 3 tests pass.

### Step 2 — `yate/editor.py`: `run_command` uses `split(maxsplit=1)`

- Input: F5.

- Change: `name, args = parts[0], parts[1] if len(parts) > 1 else ""`

  (replacing `" ".join(parts[1:])`).

- Output: consecutive in-path spaces preserved as-is.

- Acceptance: pyright + Step 3 tests.

### Step 3 — Tests

- Input: §V Step 1/2 behavior.

- Changes:

  - New `tests/test_command_path_args.py`: unit tests for `_split_paths` /

    `_strip_quotes` (paired quotes, single/double mixed, unclosed best-effort,

    empty-quote discard, multi-space preservation); `run_command` maxsplit behavior (including a pilot case for `:diff`

    quoted path reaching `open_diff`).

  - Add to `tests/test_diff_integration.py`: `diff "spaced a.txt" "spaced b.txt"`

    opens a two-pane diff (real temp dir containing spaces).

- Output: new cases all green.

- Acceptance: `.venv\Scripts\python.exe -m pytest tests/test_command_path_args.py tests/test_diff_integration.py -q`.

### Step 4 — Doc backfill

- Input: actual test results.

- Changes: mark diff-tool-plan.md S5 as fixed (with commit hash); backfill execution record into this plan.

- Acceptance: relative path references in doc comply (doc-conventions §V).

### Step 5 — Closing gate

- `.venv\Scripts\python.exe -m pyright yate/ tests/` zero diagnostics;

- `.venv\Scripts\python.exe -m pytest tests/ -q` all green (incl. 22 architecture tests);

- coverage `--cov-fail-under=75`; commit stepwise per `git-commit-message.md` (no push).

## VI. Risks and Rollback

| Risk | Mitigation | Rollback |
|---|---|---|
| `run_command` maxsplit change affects whitespace semantics of args for non-path commands | Only `:set`/`:theme` etc. self-`strip()`, unaffected; verify coverage of F1–F4 command by command | single commit revert |
| Unclosed-quote best-effort diverges from user intuition | Trailing line remainder counts as one token ("forgot to close" intuition); locked by unit tests | same as above |
| `:sp "x y"` becomes empty string after quote strip | `_strip_quotes` does not strip empty string (len<2 guard clause), behavior same as current | same as above |

## VII. Execution Record (backfilled 2026-10-03)

- [x] Step 1: commit `d7b84be` (`fix(commands)`, +53/−6) — `_strip_quotes`

  (commands.py:37-46) and `_split_paths` (commands.py:49-77) landed;

  `:diff` / `:e` / `:saveas` / `:sp` / `:vs` five wiring points consistent with §IV semantics,

  usage hint adds `(quote paths with spaces)`.

- [x] Step 2: commit `7a91c80` (`fix(editor)`, +2/−2) — `run_command`

  changed to `split(maxsplit=1)` (editor.py:853-854).

- [x] Step 3: commit `528648b` (`test(commands)`, +202) — new

  `tests/test_command_path_args.py` 13 cases (10 helper unit tests + 3 pilot),

  `tests/test_diff_integration.py` adds 1 two-pane case with quoted space-containing dir.

  Test infra note: `wait_until` cannot be reused across files because tests/ lacks `__init__.py`,

  inlined per `test_app_textual.py` precedent, and used precise `Pilot[None]` generic to avoid `Any`.

- [x] Step 4: this commit — S5 status and 4 minor TODOs registered and backfilled into diff-tool-plan.md.

- [x] Step 5 gate (code-review-expert actual run + main-agent review, both exit code 0):

  pyright `yate/ tests/` 0 errors; `pytest tests/ -q` all green (1 skipped);

  architecture test `tests/test_architecture.py` 22 passed; coverage 91.39%

  (`--cov-fail-under=75` met, changed lines 0 missing); smoke 89/89 scenarios,

  932/932 checks.

- [x] Review conclusion (closed-loop step 5): no blocker / major; 1 WARNING (plan

  doc backfill gap) filled by this commit; 4 minor (quoted-path integration tests ×3 commands,

  boundary-semantics lock assertions, `wait_until` sink into conftest, `:diff --3way` flag coverage)

  registered as leftover TODOs in diff-tool-plan.md, not expanding scope this round.

- [x] Deviation record: none.
