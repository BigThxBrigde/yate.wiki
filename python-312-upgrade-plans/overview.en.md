# Python Minimum-Version Upgrade Plan (Master Plan): 3.10.x → 3.12.x

> Status: **Fully executed (2026-09-25, all four waves landed, see the last entry of the §5 calibration record)** · Drafted 2026-09-25 and split the same day into a master plan + 5 wave sub-plans.
> Goal: raise the `requires-python` floor from 3.10 to 3.12. **The core motivation is runtime performance gains**
> (3.11 ~1.25× mean speedup + 3.12 another +5%, obtained for free with zero code changes); secondary is adopting 3.12
> modern syntax (`typing.override`, PEP 604 `X | None`, PEP 695 guidance), **with zero behavior changes and zero
> regressions throughout**.
> **Single authoritative source: this directory** — this master plan governs the whole (evidence / risks / waves /
> conventions / calibration); each `plan_SP*.md` is the execution brief for its wave (exclusive file list + verification
> commands + gates). On conflict, the master plan prevails.

## 0. Sub-Plan Index

| Sub-plan | Wave | Nature | Prerequisite | Deliverable |
|---|---|---|---|---|
| [python-312-upgrade-plan-a.md](python-312-upgrade-plan-a.md) | Survey and baseline | Read-only survey (main agent, serial, first) | — | @override target list + counts (for D1) + baseline numbers back-filled into this doc's calibration record; **no commit** |
| [python-312-upgrade-plan-b.md](python-312-upgrade-plan-b.md) | Declarative bump | Mechanical change of 8 files | SP0 | commit `chore(project): raise python floor to 3.12`; **performance gains take full effect from here** |
| [python-312-upgrade-plan-c.md](python-312-upgrade-plan-c.md) | Rules modernization for 3.12 and tooling | Docs only (revision landed ahead of time) | SP1 | Re-check commit `docs(rules)` (4fe388c) + pyupgrade in place |
| [python-312-upgrade-plan-d.md](python-312-upgrade-plan-d.md) | PEP 604 legacy migration | pyupgrade codemod ×3 sub-batches | SP2 | commit `refactor(types): adopt PEP 604 unions across the codebase` |
| [python-312-upgrade-plan-e.md](python-312-upgrade-plan-e.md) | `typing.override` adoption | Manual decoration (per the D1 branch) | SP3 + D1 | commit `refactor(types): annotate overrides with typing.override` |

Decision gates: **D1** is settled at the end of SP0 (consumed by SP4); **D2** is an optional wrap-up verification (see the §3 wave diagram).

## 1. Current-State Inventory (evidence measured 2026-09-25)

| # | Fact | Evidence |
|---|---|---|
| F1 | Declared floor 3.10: `requires-python = ">=3.10"`, pyright `pythonVersion = "3.10"` | [pyproject.toml](../../../pyproject.toml#L10) L10 / L47 |
| F2 | Dev venv actually runs **Python 3.13.2** — already above 3.12; no venv rebuild needed | `.venv\Scripts\python.exe -V` |
| F3 | Zero repo-wide hits for all 3.12 removals: no `distutils`, `typing.io/re`, `utcnow`, `get_event_loop`, `asyncore`/`asynchat`/`smtpd`/`imp`, `shutil.rmtree(onerror=)`, `randrange` float args, removed unittest aliases (`assertEquals`/`makeSuite` etc.), no `sys.version_info` version-shim branches | Repo-wide grep (yate/tests/tools) |
| F4 | Near-zero modern-typing candidates: no substantive use of `TypeVar` / `Generic` / `TypeAlias` / `typing.Self` / `StrEnum` (all hits are prose or keyword tables); only 1 `IntEnum` (editor_lsp/client.py:152, no change needed) | Repo-wide grep |
| F5 | **No `Protocol` substantive classes** (the only hit, `LspProtocolError`, is an ordinary exception-class name); no PEP 695 `type` alias candidates | Repo-wide grep |
| F6 | `@override` applies to ≈55 base-class override methods (`on_*` / `compose` / `render` / `watch_*` / `key_*` / common dunders) across 17 yate files; a few more in tests/tools | Grep count (yate/) |
| F7 | `asyncio.wait_for` ×38 in total (6 in yate, in editor_lsp; the rest in tests) | grep |
| F8 | Floor declarations scattered across non-code files: pyproject (2 places), `.github/workflows/test.yml` (3.11), `.workflow/test.yml` (Gitee Go, 3.11), overview.md / README.zh.md, resources/manual.{en,zh}.md, `.trae/rules/python-coding-style.md` §top | grep `3\.10|3\.11` |
| F9 | `asyncio.timeout` (3.11+) / `itertools.batched` (3.12) / `tomllib` (3.11) have **no landing scenarios**: yaterc parsing is a hand-written parser; migrating `wait_for` to `asyncio.timeout` is a semantic refactor (cancellation timing and nesting semantics differ), zero benefit | grep + config.py state |
| F10 | pyupgrade `--py312-plus` rewrite targets: old-style generics `Dict[`/`List[`/`Tuple[`/`Set[` and `TypeAlias` **0 places**; **5 `Union[`** ([session.py](../../../yate/session.py#L267) L267, [keymaps/base.py](../../../yate/keymaps/base.py#L168) L168/L232, [pty_proc.py](../../../yate/editor_term/pty_proc.py#L31) L31, [test_key_notation.py](../../../tests/test_key_notation.py#L440) L440) + 308 `Optional[` (F11) — the PEP 604 codemod target surface | Repo-wide grep + pyupgrade capability comparison (**2026-09-28 verification: SP3 fully executed; repo-wide `Optional[` / `Union[` both 0**) |
| F11 | `Optional[` repo-wide **308 places / 53 files** (yate 37 files 248; tests 9 files 38; tools 7 files 22); **no quoted form `Optional["..."]`**, so the pyupgrade rewrite surface is uniform with no special cases | Per-file grep counts (measured 2026-09-25; **2026-09-28 verification: now 0 places / 0 files repo-wide**) |

## 2. Risks and Protections

| Risk | Assessment | Protection |
|---|---|---|
| 3.12 removed/deprecated APIs hitting existing code | **Very low** (F3 proved zero hits) | Wave one keeps the `compileall -W error::SyntaxWarning` guard, preventing latent SyntaxWarnings like invalid escapes |
| Dependency availability on 3.12 | Low: `textual>=8.0` (currently 8.2.8) officially supports 3.12+; py-tree-sitter keeps its `<0.26` cap **unchanged** (its 0.26 Windows wheel has a python313.dll heap-corruption issue, unrelated to this upgrade; see the pyproject comment) | Decision gate D2: clean 3.12 venv wheel-install verification |
| CI (GitHub 3.11 leg + Gitee Go 3.11) contradicting the new floor | **Must be handled** (F8) | SP1 raises both pipelines to 3.12; if Gitee's public build machines lack a 3.12 image, D2 is triggered |
| `reportImplicitOverride` causing runaway diagnostics when enabled | Medium (F6 is a pattern count; the real number may be higher once dunders are included) | The survey step (SP0) enables it first and **counts precisely**; above threshold (>150) go to D1 branch B |
| Pre-existing flaky pilot cases interfering with gate judgments | Medium (3 spots hardened this session, after a lesson of 3 failures in 5 full runs) | Each wave's gate = pyright 0 + pytest **twice consecutively** all green + smoke all green; flaky failures rerun ×3 individually before being classified |

**Rollback strategy**: the four waves (declarative / rules / PEP 604 migration / @override) commit independently; all
four waves are zero-behavior-change, so `git revert` of any single wave's commit is a complete rollback with no
entanglement. Within SP3, a failed sub-batch rolls back **per file** (`git checkout -- <file>`) and reruns.

## 3. Waves and Dependencies

```mermaid
flowchart TB
    SP0["SP0 Survey and baseline (main agent)<br/>Baseline numbers recorded · SyntaxWarning guard ·<br/>reportImplicitOverride trial-enable count"]
    SP0 --> D1{"D1 decision gate (settled early, consumed by SP4)<br/>@override override-point count<br/>≤150 → branch A decorate all<br/>>150 → branch B decorate core chain only"}
    SP0 --> SP1["SP1 Declarative bump (mechanical, 8 files)<br/>pyproject · both CIs · README ×2 ·<br/>manual ×2 · coding-rules version number (already landed)"]
    SP1 --> SP2["SP2 Rules modernization for 3.12 (docs only, landed ahead of time)<br/>Re-check 4fe388c · pyupgrade introduced"]
    SP2 --> SP3["SP3 PEP 604 legacy migration (pyupgrade codemod, 313 places / 53 files)<br/>3a yate leaves+L1 (23 files 155 places) →<br/>3b yate L2–L4 (14 files 93 places) →<br/>3c tests+tools (16 files 60 places)"]
    SP3 --> SP4["SP4 @override adoption + rule codification<br/>typing.override decorates base-class overrides (per D1 branch) ·<br/>reportImplicitOverride = error into pyright config"]
    SP4 --> GATE["Wrap-up gate: pyright 0 + pytest ×2 + smoke<br/>(each wave commits independently after its own gate)"]
    GATE --> D2{"D2 decision gate (optional verification)<br/>Clean 3.12 venv wheel-install smoke<br/>Gitee build machine 3.12 image confirmation"}
    D2 --> DONE["Wrap-up: doc back-fill → commit (pushing decided by the user)"]
```

### Performance Gain Assessment (the upgrade's core motivation, added 2026-09-25)

Data source: external migration comparison recommendations (paraphrasing CPython official benchmarks and What's New,
not measured in this repo). Key conclusion: **most of the gains are free runtime-level speedups requiring no code
changes** — that is exactly the value of making the floor bump (SP1) a standalone first wave: once wave one lands, the
performance gains take full effect.

| Gain point | Official figure (paraphrased) | Relevance to yate |
|---|---|---|
| CPython 3.11 overall speedup | 10–60% faster than 3.10 on average, ~**1.25×** on the standard suite | **Full benefit**: all yate code gets it free with the interpreter upgrade |
| 3.12 further optimization | ~**+5%** (PEP 709 comprehension inlining, BOLT optimizations) | **Full benefit**, same as above |
| List comprehensions (PEP 709 inlining) | Up to 2× on microbenchmarks, ~11% in real code | **Highly relevant**: yate's hot paths are comprehension-heavy — `editor_syntax/regex_backend` line-by-line highlight scanning, `editor_term/emulator` render loop, `editor_core` search/document operations |
| asyncio performance improvements | Up to **75%** on some benchmarks | **Highly relevant**: yate is an asyncio-heavy app (Textual event loop, 38 `wait_for` in editor_lsp, editor_term pty reads/writes, completion flow); LSP round-trips and terminal throughput benefit directly |
| `isinstance` (runtime-checkable Protocol) | 2–20× | **No incremental gain** (F5: no Protocol substantive classes in this repo) |
| `tokenize` module (PEP 701) | Up to 64% | **No direct gain** (yate's highlighting is a homegrown regex engine and does not use tokenize) |

**Caveats (recorded honestly)**: some reports say 3.12 cold start is slightly slower than 3.10 (~25ms for
`python -c "pass"`, due to enhanced AST error positioning etc.). Negligible for yate: an interactive TUI session lasts
minutes, so a one-time 25ms cost is imperceptible; the perceived startup of the packaged exe (tools/pack) is
unaffected too.

**Relationship to "non-migration items"**: `asyncio.wait_for` → `asyncio.timeout` stays untouched — asyncio's speedup
comes from the interpreter/event loop itself (obtained by upgrading), independent of API form; the only benefit of
migrating that API is stylistic, and the semantic-refactor risk remains zero-benefit (F7/F9 verdicts unchanged).

### Non-Migration Items (explicitly recorded, to prevent over-engineering)

- `asyncio.wait_for` → `asyncio.timeout`: 38 places, most directly asserted by tests; migration is a semantic refactor with no benefit → **untouched** (F7/F9).
- `asyncio.gather(..., return_exceptions=True)` → `TaskGroup` (manager.py:668/674/680, client.py:325/330
  shutdown paths): on exception, TaskGroup cancels sibling tasks and raises ExceptionGroup, whereas here
  return_exceptions is **deliberately** used to swallow errors and let tasks clean up themselves (specifically
  re-checked 2026-09-25) → migration changes behavior → **untouched**.
- `asyncio.ensure_future(coro)` → `create_task` (manager.py:358, client.py:361): not deprecated in 3.12;
  behaviorally equivalent inside a running loop, purely stylistic, zero benefit → **untouched**.
- Comprehensions (PEP 709): **zero migration items** — inlining is interpreter behavior, sped up automatically by
  upgrading; the whole yate package has no convertible `for …: .append/extend()` manual loops (multiline grep
  measured zero hits, pattern effectiveness verified).
- `Optional[X]` → `X | None`: **originally listed as a non-migration item, overturned by decision on 2026-09-25** —
  §3.2 rules fully flipped, with migration split into its own SP3 batch (313 places including Union), no longer a
  "non-migration item".
- `from __future__ import annotations`: **kept** (compatible with PEP 695, rule R unchanged; no PEP 695 candidates in
  this repo, F5).
- `tomllib` / `StrEnum` / `itertools.batched`: no candidates (F4/F9) → zero changes; `typing.Self` has no legacy
  candidates (F4); it serves only as §3.2 guidance for new code, with no migration action.

### Tooling Strategy Assessment (revised 2026-09-25, second batch, based on external migration comparison recommendations)

The external recommendation's generic approach is a repo-wide `pyupgrade --py312-plus` rewrite + gate verification.
The assessment evolved with the §3.2 rule flip:

1. **PEP 604 migration: pyupgrade goes from "not adopted" to SP3's designated codemod**. `Optional[X]`/`Union[X, Y]`
   → `X | Y` is a mechanically equivalent rewrite (313 places, F10/F11); hand-rewriting each spot adds no value; the
   gates verify afterwards as backstop.
2. **Bare invocation still forbidden**: without `--keep-percent-format`, pyupgrade rewrites `'%s' % x` into an
   f-string, violating §4.6's lazy-log rule. SP3's unified command:
   `.venv\Scripts\pyupgrade.exe --py312-plus --keep-percent-format <files...>`.
3. **`@override` is outside the syntax-rewriting tool's capability**: inheritance-chain semantic judgment (whether a
   method truly overrides some base-class method) cannot be done without type information; `action_*` dispatch must
   not be decorated while Textual `on_*` must be — only a type checker can draw that boundary
   → SP4 stays a closed loop: pyright `reportImplicitOverride` trial-enable produces a precise work list (tool
   locating) → the main agent places each item (pyright only diagnoses, does not rewrite; no off-the-shelf codemod)
   → gate verification (pyright 0 + pytest ×2 + smoke).

pyupgrade is a one-off codemod and **does not enter dev extras** (avoiding hardening a dependency for an already
completed one-time migration); its installation and usage are recorded in SP3's execution log.

## 4. Execution Conventions

1. **Order**: SP0 → D1 → SP1 → SP2 → SP3 (3a→3b→3c serial) → SP4 → D2 → doc back-fill (this doc's calibration record +
   `review.md`'s unrelated entries untouched) → pushing decided by the user. **Each wave commits independently**; the
   next wave starts only after the previous wave's gates are all green.
2. **Gates** (at each wave's end, run by the main agent; commands in each plan file): pyright repo-wide 0 diagnostics;
   `pytest tests/ -q` all green twice consecutively (known flaky rerun ×3 individually for classification);
   `python -m tools.smoke_test run --fail-only` exit 0 (smoke not run concurrently).
   Exceptions: the SP2 docs-only wave downgrades to a single pytest run; SP3's per-sub-batch verification is pyright 0
   + a single pytest run.
3. **Brief authorization**: SP1's mechanical file changes and SP3's sub-batches (tool codemod + batch verification)
   may be delegated to subagents (parallel/serial), with briefs directly referencing the corresponding plan files
   (already containing exclusive file lists + verification commands + reporting requirements);
   SP4's `@override` has a wide blast radius, so the main agent is preferred, processing file by file with the
   `reportImplicitOverride` diagnostic list as the work list.
4. **Commits** (four commits, all zero-behavior-change, revertible per wave):
   - SP1 `chore(project): raise python floor to 3.12`
   - SP2 `docs(rules): modernize python coding style for 3.12` (**committed ahead of time**, 4fe388c)
   - SP3 `refactor(types): adopt PEP 604 unions across the codebase`
   - SP4 `refactor(types): annotate overrides with typing.override`

## 5. Calibration Record

- 2026-09-25 (drafting-phase re-check): measured item by item against external migration comparison recommendations
  (the `pyupgrade --py312-plus` tooling route); conclusions recorded in the "Tooling Strategy Assessment" section;
  F10 added, 5 `Union[` absorbed into the plan; F3's evidence surface expanded (`asyncore`/`asynchat`/`smtpd`/`imp`,
  `rmtree(onerror=)`, `randrange` floats all 0 hits).
- 2026-09-25 (second-batch revision): **decided §3.2 fully switches to `X | None`** (overturning the earlier
  "Optional stays" convention); waves re-cut to SP0→D1→SP1→SP2→SP3→SP4 (four commits); F11 added (`Optional[` 308
  places/53 files measured per file (**2026-09-28 verification: this is the pre-migration base; now 0 places repo-wide**),
  no quoted form); tooling strategy assessment rewritten — pyupgrade (with `--keep-percent-format`) promoted to SP3's
  designated codemod, `@override` still via the pyright work-list loop; SP2's rule revision and SP1's version-number
  line **landed ahead of time** (python-coding-style.md §Scope/§1.2/§1.3/§2.3/§3.2/§3.5/§5 checklist;
  architecture-boundaries.md checked and found unrelated, untouched); gates defined with downgrade exceptions for the
  docs-only wave and sub-batches.
- 2026-09-25 (third-batch supplement): **performance gains established as the upgrade's core motivation** (doc header +
  a new "Performance Gain Assessment" section in §3, mapping external official benchmark paraphrases onto yate
  relevance item by item: comprehension inlining × regex/emulator hot paths, asyncio speedup × LSP/pty/completion;
  isinstance/tokenize verified as no incremental gain for yate, honestly noted); cold-start +25ms risk assessed as
  negligible; the `wait_for`→`timeout` non-migration verdict upheld after a performance-lens re-check.
- 2026-09-25 (fourth-batch specific re-check): full sweep of comprehension and asyncio migration candidates under the
  performance lens; all conclusions fell into "non-migration items" — ① comprehension PEP 709 is interpreter behavior,
  zero migration (the yate package has no convertible `for…append/extend` loops; multiline grep zero hits, pattern
  effectiveness verified); ② migrating `gather(return_exceptions=True)` shutdown paths to TaskGroup would change
  behavior (manager.py:668/674/680, client.py:325/330); ③ `ensure_future` ×2 (manager.py:358, client.py:361) is
  equivalent to `create_task`, zero benefit. Wave structure unchanged, no new batches.
- 2026-09-25 (fifth-batch split): per the repo's existing `app-layering-refactoring-plans/` convention (master plan +
  sub-plans), the single-file plan was split into this directory (README master plan + plan_SP0…plan_SP4), migrated
  losslessly, with link depth `../../` → `../../../`; **SP1's file count corrected 9 → 8** (pyproject's 2 declaration
  points had been miscounted as 2 files); the fact that SP2's revision had already landed (4fe388c) written explicitly
  into plan_SP2.
- 2026-09-25 (sixth batch · execution back-fill): all four waves landed, zero behavior changes throughout. **SP0**:
  baseline pytest 1216 passed / 7 skipped (3 consecutive runs all green), pyright 0 / 142 files, smoke 917/917 checks
  88 scenarios, SyntaxWarning guard (compileall + pytest `-W error::SyntaxWarning`) all exit 0;
  reportImplicitOverride trial-enable count **32 places** (yate 21 + tests 11) → **D1 settled branch A** (≤150).
  **SP1** commit `ada345b` (8 files, both CI legs 3.11→3.12, no missing-image errors). **SP2** zero commits
  (4fe388c re-checked, all five items in place); pyupgrade temporarily installed into the venv, uninstalled after SP4.
  **SP3** commit `866bb45` (53 files 313 places, repo-wide `Optional[/Union[` reduced to zero); deviations:
  ① pyupgrade does not clean up orphaned names in multi-name typing imports (22+13+17 reportUnusedImport cleaned by a
  one-off script, plus 2 in-function/parenthesized imports fixed); ② 4 conservative skips (manager.py nested
  `Task[Optional[...]]` subscripts, pty_proc.py `ExitFn`/`ExitState`, and session.py's `Node` runtime alias) hand-rewritten
  (runtime-equivalent on 3.12); ③ **pyupgrade incidentally rewrote 5 `asyncio.TimeoutError` in editor_lsp to
  `TimeoutError`** — beyond the "annotation lines only" boundary, but the two have been the same object since 3.11
  (measured `asyncio.TimeoutError is TimeoutError` → True), runtime-equivalent, accepted and recorded. **SP4** commit
  `7a2cf79` (32 @override places + `reportImplicitOverride = "error"` permanently into pyproject): SP3's changes
  shifted work-list line numbers, so the 32 places were re-collected per "live pyright diagnostics are the work list"
  and inserted by script; `App.action_quit` was decorated per the work list because the Textual base class does have a
  same-named action (work list takes precedence over the `action_*` general rule); the import-merging script once
  swallowed newlines, gluing test_extensions.py together — corrected against the HEAD baseline with 10 import groups
  restored. **D2 not executed** (optional): the dev venv at 3.13.2 is already above the floor, all four waves' gates
  green, both CIs switched to 3.12; no clean 3.12 venv was built; it can be done anytime per plan_SP0/D2 if extra
  confidence is needed. Wrap-up gates same as each wave: pyright 0 (including new rules) + pytest 1216 ×2 + smoke
  917/917.
- (Back-filled at implementation: SP0 counts, baseline numbers, D1/D2 outcomes, deviations ← done)
- 2026-09-28 (verification): re-checked this directory's conclusions against the code implementation —
  - **SP3 conclusions still hold**: repo-wide (`yate/` + `tests/` + `tools/`) `Optional[` and `Union[` measured
    **0 places each** (`search_content` repo-wide count 0), consistent with §5's "SP3 execution back-fill"; the
    "308 / 313 places" in this doc's §1 F10/F11 and in `python-312-upgrade-plan-d.md`'s title are **pre-migration
    bases**, annotated in place everywhere, historical values not rewritten.
  - **`@override` (SP4)**: `pyproject.toml:58` remains `reportImplicitOverride = "error"`; measured
    `python -m pyright yate/ tests/ tools/` → 0 errors / 0 warnings / 0 informations.
  - **SP1 floor**: `pyproject.toml:10` `requires-python = ">=3.12"`, `[tool.pyright] pythonVersion = "3.12"`
    (:57), and the CI Python in `.github/workflows/test.yml:41` and `.workflow/test.yml` are all 3.12.
  - **Baseline numbers, current state** (original recorded values kept): `pytest tests/` now collects **1354**
    (then 1216 passed / 1231 collected); `tests/test_architecture.py` now **20 passed** (then 13); smoke now
    **89/89 scenarios, 932/932 checks** (then 88/88, 917/917).
  - **File-surface changes**: `yate/editor_view/keys.py` in `python-312-upgrade-plan-d.md`'s §3b table no longer
    exists (merged into `yate/keyproto/legacy.py`); annotated in place.
