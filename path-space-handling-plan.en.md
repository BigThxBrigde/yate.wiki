# path-space-handling-plan (Path Space Detection and Fix, issue IKJK0B)


> Source: [Gitee issue IKJK0B](https://gitee.com/jermaine/yate/issues/IKJK0B)

> (BUG - path space detection and fix), i.e. the leftover TODO from [diff-tool-plan.md](diff-tool-plan.md)

> S5. Execution branch: `feat/diff-tool` (PR49 unmerged, `:diff` code only exists on this branch,

> follow-up tasks reuse the existing worktree `D:/Programming/yate-diff-tool` and its `.venv`, no new ones created).



## I. Goals and Non-Goals



### Goals



1. `:diff` supports paths containing spaces: `"..."` / `'...'` quote-wrapped tokens are parsed as a single path.

2. Audit all "command-line string → path" entry points across the repo and unify quote-handling conventions:

   `:e` / `:saveas` / `:sp` / `:vs` gain paired-quote stripping (space paths without quotes still work).

3. Change `Editor.run_command` args splitting to `split(maxsplit=1)`,

   preserving original spaces inside paths (current `" ".join(parts[1:])` collapses consecutive spaces).

4. Backfill documentation: mark diff-tool-plan.md S5 as fixed; backfill this plan with actual test results.



### Non-Goals



- Do not fix improvement items 1/2 in the PR49 review record (2026-10-03-pr49-diff-tool-ai-review.md)

  (tab highlight offset / long-line performance) — the review explicitly says "verify first, then act", unrelated to path spaces.

- Do not change CLI `--diff` (argparse + shell quoting, natively supports space paths, verified no change needed).

- Do not add quote stripping for prompt bar path input — the convention is limited to the `:` command line.

- Do not introduce escape (backslash escaping) support — conflicts with Windows path semantics; quotes are sufficient.



## II. Investigation Evidence (Key Facts List)



| # | Fact | Location |

|---|---|---|

| F1 | `:diff` uses `args.split()` to tokenize, space paths get fragmented | `yate/commands.py:300` |

| F2 | `:e` treats the whole args as a single path (`args.strip()` → `Path(args)`), spaces work but quotes become literals; **the "quote parsing precedent" mentioned in S5 does not actually exist** (plan doc wording is inaccurate, this plan supplies that convention) | `yate/commands.py:99-104` |

| F3 | `:saveas` passes the whole string into `save_as` → `_submit_save_as`, same as F2 | `yate/commands.py:46-47`、`document_flows.py:308` |

| F4 | `:sp`/`:vs` pass the whole args into `split_with_path` (`args.strip()` → `Path(text)`), same as F2 | `yate/commands.py:75-79`、`window_flows.py:74` |

| F5 | `run_command` uses `text.split()` + `" ".join(parts[1:])`, consecutive spaces inside paths get collapsed | `yate/editor.py:853-854` |

| F6 | CLI `--diff` goes through argparse (`nargs="+"`), shell handles quoting, space paths natively work | `yate/cli.py:188-195` |

| F7 | All other `.split()` call sites in the repo are unrelated to paths (textobjects syntax names / logs version strings); `shlex` is only in two places and both are shell semantics (terminal shell / LSP launch command line), not path convention | `textobjects.py:426`、`logs.py:140`、`shells.py:35`、`extensions/python_lsp.py:71` |

| F8 | worktree is clean, `.venv` self-verifies pointing to this worktree (sandbox usable) | `D:/Programming/yate-diff-tool` |



## III. Alternative Solutions and Rejection Reasons



### `:diff` multi-path tokenization



- **Option A (adopted): self-written quote-aware tokenizer (`_split_paths`)** — whitespace tokenization,

  whitespace inside `"` / `'` segments not split, quote characters stripped; unclosed quotes best-effort (remainder at line end counts as one

  token). ~20 lines, no platform branching, Windows backslash paths preserved as-is.

- Option B (rejected): `shlex.split(posix=True)` — Windows path backslashes get eaten

  (`C:\dir` → `C:dir`), and this project's primary platform is Windows.

- Option C (rejected): `shlex.split(posix=False)` — quotes remain in token requiring secondary stripping,

  and single/double quote behavior is odd (`shlex`'s posix=False semantics are designed for shell, not for paths).



### Single-path commands (`:e` etc.) quote handling



- **Option D (adopted): paired-quote stripping (`_strip_quotes`)** — strips only when the result is still non-empty and the first/last

  are paired `"`/`'`; does not tokenize, preserving the existing usability of "space paths without quotes".

- Option E (rejected): single-path commands also go through tokenizer — `:e a b` (without quotes) would be split into two

  tokens, breaking the existing F2 behavior.



### Placement



- **Option F (adopted): helper placed as module-level private functions in `commands.py`** — the only consumers are

  the command table; "use a function instead of inventing a class", no new module, not in a leaf layer.

- Option G (rejected): sink down to `registries.py` or create a new parsing leaf — over-abstraction,

  violates "don't add abstraction for hypothetical needs".



## IV. Parsing Convention (after fix)



```mermaid

flowchart LR

    A[":&lt;cmd&gt; rest-of-line"] --> B["run_command<br/>text.split(maxsplit=1)<br/>(F5 修复: 保留原始空格)"]

    B --> C{entry}

    C -->|":diff"| D["_split_paths(args)<br/>引号感知切多 token"]

    C -->|":e / :saveas<br/>:sp / :vs"| E["_strip_quotes(args)<br/>成对引号剥离, 不切分"]

    C -->|"其余命令"| F[原样传 args]

    D --> G[Path(token)...]

    E --> H[Path(整段)]

    style A fill:#bbdefb,color:#0d47a1

    style D fill:#c8e6c9,color:#1a5e20

    style E fill:#c8e6c9,color:#1a5e20

```



## V. Step-by-step Implementation



### Step 1 — `yate/commands.py`: quote-convention helper + wiring for five commands



- Input: §IV convention; F1–F4.

- Changes:

  - Add module-level `_strip_quotes(text: str) -> str` and

    `_split_paths(args: str) -> list[str]` (with docstrings, PEP 257 prose style).

  - `_diff`: `tokens = _split_paths(args)`; add "quote paths with spaces" to usage hint.

  - `_edit` / `_saveas` / `_split` / `_vsplit`: pass args through `_strip_quotes` before downstream.

- Output: quote paths like `"C:\my dir\a.txt"` and unquoted space paths both open as expected.

- Acceptance: `.venv\Scripts\python.exe -m pyright yate/` zero diagnostics;

  Step 3 tests pass.



### Step 2 — `yate/editor.py`: `run_command` uses `split(maxsplit=1)`



- Input: F5.

- Change: `name, args = parts[0], parts[1] if len(parts) > 1 else ""`

  (replacing `" ".join(parts[1:])`).

- Output: consecutive spaces inside paths preserved as-is.

- Acceptance: pyright + Step 3 tests.



### Step 3 — Tests



- Input: §V Step 1/2 behavior.

- Changes:

  - New `tests/test_command_path_args.py`: `_split_paths` /

    `_strip_quotes` unit tests (paired quotes, mixed single/double, unclosed best-effort,

    empty-quote discard, multi-space preservation); `run_command` maxsplit behavior (including `:diff`

    quote-path pilot case going through `open_diff`).

  - Augment `tests/test_diff_integration.py`: `diff "spaced a.txt" "spaced b.txt"`

    opens a two-pane diff (real temp dir containing spaces).

- Output: new cases all green.

- Acceptance: `.venv\Scripts\python.exe -m pytest tests/test_command_path_args.py tests/test_diff_integration.py -q`.



### Step 4 — Documentation backfill



- Input: actual test results.

- Changes: mark diff-tool-plan.md S5 as fixed (with commit hash); backfill execution log into this plan.

- Acceptance: relative path references in docs compliant (doc-conventions §V).



### Step 5 — Closing Gate



- `.venv\Scripts\python.exe -m pyright yate/ tests/` zero diagnostics;

- `.venv\Scripts\python.exe -m pytest tests/ -q` all green (including 22 architecture tests);

- coverage `--cov-fail-under=75`; commit step-by-step per `git-commit-message.md` (no push).



## VI. Risks and Rollback



| Risk | Mitigation | Rollback |

|---|---|---|

| `run_command` maxsplit change affects whitespace semantics of args for non-path commands | Only `:set`/`:theme` etc. self-`strip()`, unaffected; verify F1–F4 coverage command by command | single commit revert |

| Unclosed-quote best-effort doesn't match user intuition | Remainder at line end is one token as a whole ("forgot to close" intuition); locked by unit test | same as above |

| `:sp "x y"` becomes empty string after quote stripping | `_strip_quotes` doesn't strip empty string (len<2 guard clause), behavior same as current | same as above |



## VII. Execution Log (backfilled 2026-10-03)



- [x] Step 1: commit `d7b84be` (`fix(commands)`, +53/−6) — `_strip_quotes`

  (commands.py:37-46) and `_split_paths` (commands.py:49-77) landed;

  `:diff` / `:e` / `:saveas` / `:sp` / `:vs` five wiring points match §IV convention,

  usage hint adds `(quote paths with spaces)`.

- [x] Step 2: commit `7a91c80` (`fix(editor)`, +2/−2) — `run_command`

  changed to `split(maxsplit=1)` (editor.py:853-854).

- [x] Step 3: commit `528648b` (`test(commands)`, +202) — new

  `tests/test_command_path_args.py` 13 cases (10 helper unit + 3 pilot),

  `tests/test_diff_integration.py` augmented with 1 two-pane case in a quoted space-containing dir.

  Test infra note: `wait_until` can't be reused across files because tests/ has no `__init__.py`,

  inlined per `test_app_textual.py` precedent, and used precise `Pilot[None]` generic to avoid `Any`.

- [x] Step 4: this commit — S5 status and 4 minor TODOs registered and backfilled into diff-tool-plan.md.

- [x] Step 5 gate (code-review-expert actual run + main agent review, both exit code 0):

  pyright `yate/ tests/` 0 errors; `pytest tests/ -q` all green (1 skipped);

  architecture test `tests/test_architecture.py` 22 passed; coverage 91.39%

  (`--cov-fail-under=75` met, changed lines 0 missing); smoke 89/89 scenarios,

  932/932 checks.

- [x] Review conclusion (closed-loop step 5): no blocker / major; 1 WARNING (plan

  doc backfill gap) filled by this commit; 4 minors (quote-path integration test ×3 commands,

  boundary-convention lock-in assertion, `wait_until` sink to conftest, `:diff --3way` flag coverage)

  registered as leftover TODOs in diff-tool-plan.md, not expanding scope this round.

- [x] Deviation log: none.
