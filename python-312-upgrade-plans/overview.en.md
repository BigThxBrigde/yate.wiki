# Python Minimum Version Upgrade Plan (Master Plan): 3.10.x → 3.12.x



> **Implementation status**: ✅ Implemented —— 2026-10-05 full verification: document self-description is consistent with code artifacts.

> Goal: raise the `requires-python` floor from 3.10 to 3.12. **The core motivation is runtime performance gains**

> (3.11 ~1.25× average speedup + 3.12 another +5%, obtained for free with zero code changes), secondarily to adopt 3.12 modern syntax

> (`typing.override`, PEP 604 `X | None`, PEP 695 guidance), **zero behavioral changes and zero rollback throughout**.

> **Single source of truth: this directory** —— this master plan governs globally (evidence / risks / waves / conventions / calibration),

> each `plan_SP*.md` is the execution task book for its corresponding wave (exclusive file list + verification commands + gate). In case of conflict, the master plan takes precedence.



## 〇、Sub-plan Index



| Sub-plan | Wave | Nature | Prerequisite | Deliverable |
|---|---|---|---|---|
| [python-312-upgrade-plan-a.md](python-312-upgrade-plan-a.md) | Reconnaissance and baseline | Read-only reconnaissance (main agent, serial prerequisite) | — | @override location list + count (for D1) + baseline numbers backfilled into this document's calibration record; **no commit** |
| [python-312-upgrade-plan-b.md](python-312-upgrade-plan-b.md) | Declaration surface bump | Mechanical change to 8 files | SP0 | commit `chore(project): raise python floor to 3.12`; **performance gains take full effect from here** |
| [python-312-upgrade-plan-c.md](python-312-upgrade-plan-c.md) | Rules 3.12-ization and tool introduction | Pure documentation (revisions landed first) | SP1 | Review commit `docs(rules)` (4fe388c) + pyupgrade in place |
| [python-312-upgrade-plan-d.md](python-312-upgrade-plan-d.md) | PEP 604 legacy migration | pyupgrade codemod ×3 sub-batches | SP2 | commit `refactor(types): adopt PEP 604 unions across the codebase` |
| [python-312-upgrade-plan-e.md](python-312-upgrade-plan-e.md) | `typing.override` landing | Manual decoration (per D1 branch) | SP3 + D1 | commit `refactor(types): annotate overrides with typing.override` |

Decision gates: **D1** decided at end of SP0 (consumed by SP4); **D2** optional end-of-task verification (see §三 wave diagram).



## 一、Current State Inventory (2026-09-25 measured evidence)



| # | Fact | Evidence |
|---|---|---|
| F1 | Declared floor 3.10: `requires-python = ">=3.10"`, pyright `pythonVersion = "3.10"` | [pyproject.toml](../../../pyproject.toml#L10) L10 / L47 |
| F2 | Dev venv actually runs **Python 3.13.2** —— already above 3.12, no venv rebuild needed | `.venv\Scripts\python.exe -V` |
| F3 | 3.12 removals have zero hits across the repo: no `distutils`, `typing.io/re`, `utcnow`, `get_event_loop`, `asyncore`/`asynchat`/`smtpd`/`imp`, `shutil.rmtree(onerror=)`, `randrange` float args, removed unittest aliases (`assertEquals`/`makeSuite` etc.), no `sys.version_info` version-branching shim | Repo-wide grep (yate/tests/tools) |
| F4 | Type-modernization candidates near zero: no `TypeVar` / `Generic` / `TypeAlias` / `typing.Self` / `StrEnum` concrete usages (all hits are prose or keyword tables); only 1 `IntEnum` (editor_lsp/client.py:152, no change needed) | Repo-wide grep |
| F5 | **No `Protocol` concrete class** (only hit `LspProtocolError` is an ordinary exception class name); no PEP 695 `type` alias candidate | Repo-wide grep |
| F6 | `@override` applicable surface ≈ 55 base-class override methods (`on_*` / `compose` / `render` / `watch_*` / `key_*` / common dunders), distributed across 17 yate files; tests/tools have a few more | grep count (yate/) |
| F7 | `asyncio.wait_for` total 38 occurrences (yate 6 in editor_lsp, rest in tests) | grep |
| F8 | Floor declaration scattered in non-code files: pyproject (2 places), `.github/workflows/test.yml` (3.11), `.workflow/test.yml` (Gitee Go, 3.11), overview.md / README.zh.md, resources/manual.{en,zh}.md, `.trae/rules/python-coding-style.md` §opening | grep `3\.10|3\.11` |
| F9 | `asyncio.timeout` (3.11+) / `itertools.batched` (3.12) / `tomllib` (3.11) **have no landing scenario**: yaterc parsing is a hand-written parser; migrating `wait_for` to `asyncio.timeout` is a semantic refactor (cancellation timing and nesting semantics differ), zero gain | grep + config.py current state |
| F10 | pyupgrade `--py312-plus` rewrite targets: old-style generics `Dict[`/`List[`/`Tuple[`/`Set[` and `TypeAlias` **0 occurrences**; **5 `Union[`** ([session.py](../../../yate/session.py#L267) L267, [keymaps/base.py](../../../yate/keymaps/base.py#L168) L168/L232, [pty_proc.py](../../../yate/editor_term/pty_proc.py#L31) L31, [test_key_notation.py](../../../tests/test_key_notation.py#L440) L440) + 308 `Optional[` (F11) —— PEP 604 codemod target surface | Repo-wide grep + pyupgrade capability cross-check (**2026-09-28 verification: SP3 fully executed, repo-wide `Optional[` / `Union[` both 0 occurrences**) |
| F11 | `Optional[` repo-wide **308 occurrences / 53 files** (yate 37 files 248 occurrences; tests 9 files 38 occurrences; tools 7 files 22 occurrences); **no quoted form `Optional["..."]`**, pyupgrade rewrite surface is uniform with no special cases | grep per-file count (2026-09-25 measured; **2026-09-28 verification: now repo-wide 0 occurrences / 0 files**) |



## 二、Risks and Mitigations



| Risk | Assessment | Mitigation |
|---|---|---|
| 3.12 removed/deprecated API hits legacy code | **Very low** (F3 proves zero hits) | Wave one keeps `compileall -W error::SyntaxWarning` guard, to prevent latent SyntaxWarnings like invalid escapes |
| Dependency availability on 3.12 | Low: `textual>=8.0` (currently 8.2.8) officially supports 3.12+; keep py-tree-sitter `<0.26` upper bound **unchanged** (its 0.26 Windows wheel has python313.dll heap corruption issue, unrelated to this upgrade, see pyproject comment) | Decision gate D2: clean 3.12 venv wheel install verification |
| CI (GitHub 3.11 job + Gitee Go 3.11) conflicts with new floor | **Must handle** (F8) | SP1 raises both pipelines to 3.12; if Gitee public build machine has no 3.12 image, trigger D2 decision |
| `reportImplicitOverride` enabled causes diagnostic surface to spiral | Medium (F6 is only pattern count, real number may be higher with dunders) | Reconnaissance step (SP0) tries enabling first and **counts precisely**; if over threshold (>150) take D1 branch B |
| Existing flaky pilot cases interfere with gate judgment | Medium (this session hardened 3 cases, lesson from 5 runs with 3 failures) | Each wave gate = pyright 0 + pytest **two consecutive** full green + smoke full green; for sporadic, rerun ×3 alone first then characterize |



**Rollback strategy**: the four waves (declaration surface / rules-ization / PEP 604 migration / @override) each commit independently; all four waves are zero behavioral change,

any wave can be fully rolled back by `git revert` of a single commit, with no mutual entanglement. Failures within SP3 sub-batches roll back at the **file level** (`git checkout -- <file>`) and rerun.



## 三、Waves and Dependencies



```mermaid

flowchart TB

    SP0["SP0 Reconnaissance and baseline (main agent)<br/>baseline numbers retained · SyntaxWarning guard ·<br/>reportImplicitOverride trial enable count"]

    SP0 --> D1{"D1 decision gate (decided early, consumed by SP4)<br/>@override override point count<br/>≤150 → branch A full decoration<br/>>150 → branch B core chain only"}

    SP0 --> SP1["SP1 declaration surface bump (mechanical, 8 files)<br/>pyproject · dual CI · README ×2 ·<br/>manual ×2 · coding rule version number (landed)"]

    SP1 --> SP2["SP2 rules 3.12-ization (pure docs, landed first)<br/>review 4fe388c · pyupgrade introduced"]

    SP2 --> SP3["SP3 PEP 604 legacy migration (pyupgrade codemod, 313 occurrences / 53 files)<br/>3a yate leaves+L1 (23 files 155 occurrences) →<br/>3b yate L2–L4 (14 files 93 occurrences) →<br/>3c tests+tools (16 files 60 occurrences)"]

    SP3 --> SP4["SP4 @override landing + rule hardening<br/>typing.override decorates base-class overrides (per D1 branch) ·<br/>reportImplicitOverride = error into pyright config"]

    SP4 --> GATE["End gate: pyright 0 + pytest ×2 + smoke<br/>(each wave gates then commits independently)"]

    GATE --> D2{"D2 decision gate (optional verification)<br/>clean 3.12 venv wheel install smoke<br/>Gitee build machine 3.12 image confirmation"}

    D2 --> DONE["Wrap-up: doc backfill → commit (push at user's discretion)"]

```



### Performance Gain Assessment (core upgrade motivation, added 2026-09-25)



Data source: external migration reference advice (paraphrasing CPython official benchmarks and What's New, not measured in this repo).

Key conclusion: **the vast majority of gains are runtime-level free speedups requiring no code changes** —— this is exactly the value of making

the floor bump (SP1) an independent first wave: once wave one lands, performance gains take full effect.



| Gain point | Official number (paraphrased) | Relevance to yate |
|---|---|---|
| CPython 3.11 overall speedup | 10–60% faster than 3.10 on average, standard suite about **1.25×** | **Full benefit**: all yate code gets it for free as the interpreter upgrades |
| 3.12 overall further optimization | about **+5%** (PEP 709 comprehension inlining, BOLT optimization) | **Full benefit**, same as above |
| List comprehensions (PEP 709 inlining) | Micro-benchmark up to 2×, actual code about 11% | **Highly relevant**: yate's hot paths are comprehension-intensive —— `editor_syntax/regex_backend` per-line highlight scanning, `editor_term/emulator` render loop, `editor_core` search/document operations |
| asyncio performance improvement | Some benchmarks up to **75%** | **Highly relevant**: yate is a heavily asyncio application (Textual event loop, editor_lsp 38 `wait_for`, editor_term pty read/write, completion flow), LSP round-trips and terminal throughput benefit directly |
| `isinstance` (runtime-checkable Protocol) | 2–20× | **No increment** (F5: no Protocol concrete class in this repo) |
| `tokenize` module (PEP 701) | up to 64% | **No direct increment** (yate highlighting is a self-built regex engine, does not use tokenize) |



**Caveats (recorded faithfully)**: some tests claim 3.12 cold start is slightly slower than 3.10 (`python -c "pass"` order ~25ms,

from enhanced AST error location etc.). Negligible impact on yate: an interactive TUI session runs on the order of minutes, the one-time 25ms cost

is not perceptible; the startup perception of the packaged exe (tools/pack) is likewise unaffected.



**Relationship to "non-migrated items"**: `asyncio.wait_for` → `asyncio.timeout` stays unchanged —— asyncio's speedup

comes from the interpreter/event loop itself (obtained on upgrade), unrelated to API shape; the only gain from migrating that API is stylistic,

and the semantic refactor risk remains zero-gain (F7/F9 judgment unchanged).



### Non-Migrated Items (explicitly recorded to prevent over-engineering)



- `asyncio.wait_for` → `asyncio.timeout`: 38 occurrences, mostly directly asserted by tests, migration is a semantic refactor, no gain → **unchanged** (F7/F9).

- `asyncio.gather(..., return_exceptions=True)` → `TaskGroup` (manager.py:668/674/680, client.py:325/330

  shutdown paths): TaskGroup cancels sibling tasks and raises ExceptionGroup on exception, whereas here **deliberately** return_exceptions

  swallows errors to let tasks clean up themselves (2026-09-25 special review) → migrating changes behavior → **unchanged**.

- `asyncio.ensure_future(coro)` → `create_task` (manager.py:358, client.py:361): not deprecated in 3.12,

  both are equivalent within a running loop, only stylistic difference, zero gain → **unchanged**.

- Comprehensions (PEP 709): **zero migration items** —— inlining is interpreter behavior, automatically speeds up on upgrade; the entire yate package has no

  `for …: .append/extend()` hand-written loops convertible in form (multiline grep measured zero hits, pattern validity verified).

- `Optional[X]` → `X | None`: **originally listed as this item, overturned by decision on 2026-09-25** —— §3.2 rule fully flipped,

  migration work split into independent SP3 batch (313 occurrences including Union), no longer a "non-migrated item".

- `from __future__ import annotations`: **retained** (compatible with PEP 695, rule R unchanged; this repo has no PEP 695 candidates, F5).

- `tomllib` / `StrEnum` / `itertools.batched`: no candidates (F4/F9) → zero changes; `typing.Self` has no legacy candidates (F4),

  only serves as §3.2 new-code guidance, no migration action.



### Tooling Strategy Assessment (2026-09-25 second-batch revision, based on external migration reference advice)



The external advice's general approach is `pyupgrade --py312-plus` repo-wide rewrite + gate verification. Conclusion evolved with the §3.2 rule flip:



1. **PEP 604 migration: pyupgrade promoted from "not adopted" to designated SP3 codemod**. `Optional[X]`/`Union[X, Y]`

   → `X | Y` is a mechanical equivalent rewrite (313 occurrences, F10/F11), manual per-occurrence rewrite adds no value; post-migration gate verification covers it.

2. **Still forbidden to run bare**: without `--keep-percent-format`, pyupgrade rewrites `'%s' % x` into f-string,

   violating §4.6 lazy log-evaluation rule. SP3 unified command:

   `.venv\Scripts\pyupgrade.exe --py312-plus --keep-percent-format <files...>`.

3. **`@override` is outside syntax-rewrite tool capability**: inheritance-chain semantic judgment (whether a method truly overrides some base method)

   cannot be done without type information; the boundary that `action_*` dispatch must not be decorated while Textual `on_*` must be decorated can only be drawn by the type checker

   → SP4 keeps a closed loop: pyright `reportImplicitOverride` trial-enabled produces precise tickets (tool locates) → main agent lands each one file-by-file

   (pyright only diagnoses, does not rewrite, no ready codemod) → gate verification (pyright 0 + pytest ×2 + smoke).



pyupgrade is a one-time codemod, **not added to dev extras** (to avoid hardening a dependency for an already-completed one-time migration);

installation and usage records remain in the SP3 execution log.



## 四、Execution Conventions



1. **Order**: SP0 → D1 → SP1 → SP2 → SP3 (3a→3b→3c serial) → SP4 → D2 → doc backfill (this document's calibration record +

   unrelated entries in `review.md` untouched) → push at user's discretion. **Each wave commits independently**, next wave opens only after previous wave's gate is fully green.

2. **Gate** (end of each wave, run unified by main agent; commands in each plan file): pyright repo-wide 0 diagnostics;

   `pytest tests/ -q` two consecutive greens (known flaky rerun ×3 alone to characterize);

   `python -m tools.smoke_test run --fail-only` exit 0 (smoke not concurrent).

   Exception: SP2 pure-doc wave downgraded to single pytest run; each SP3 sub-batch's batch-level verification is pyright 0 + single pytest run.

3. **Task book delegation**: SP1 mechanical file changes, SP3 sub-batches (tool codemod + batch-level verification) may be delegated to sub-agents parallel/serial,

   task book directly references the corresponding plan file (already contains exclusive file list + verification commands + reporting requirements);

   SP4 `@override` wave has a large surface,倾向于 main agent processing file-by-file using the `reportImplicitOverride` diagnostic list as tickets.

4. **Commits** (four commits, all zero behavioral change, single-wave revertible):

   - SP1 `chore(project): raise python floor to 3.12`

   - SP2 `docs(rules): modernize python coding style for 3.12` (**landed first**, 4fe388c)

   - SP3 `refactor(types): adopt PEP 604 unions across the codebase`

   - SP4 `refactor(types): annotate overrides with typing.override`



## 五、Calibration Record



- 2026-09-25 (draft-stage review): per external migration reference advice (`pyupgrade --py312-plus` tooling route) measured item-by-item,

  conclusion recorded as "Tooling Strategy Assessment" section; added F10, 5 `Union[` incorporated into plan,

  F3 evidence expanded (`asyncore`/`asynchat`/`smtpd`/`imp`, `rmtree(onerror=)`, `randrange` float all 0 hits).

- 2026-09-25 (second-batch revision): **decided §3.2 full switch to `X | None`** (overturning prior "Optional retained" convention),

  waves re-cut to SP0→D1→SP1→SP2→SP3→SP4 (four commits); added F11 (`Optional[` 308 occurrences/53 files per-file measured (**2026-09-28 verification: this is pre-migration baseline, now repo-wide 0 occurrences**),

  no quoted form); Tooling Strategy Assessment rewritten —— pyupgrade (`--keep-percent-format`) promoted to designated SP3 codemod,

  `@override` still follows pyright ticket closed loop; SP2 rule revisions and SP1 version-number lines **landed first**

  (python-coding-style.md §scope/§1.2/§1.3/§2.3/§3.2/§3.5/§five list,

  architecture-boundaries.md verified unrelated and untouched); gate downgrade exceptions defined for pure-doc wave/sub-batches.

- 2026-09-25 (third-batch supplement): **performance gains established as core upgrade motivation** (doc header + §three new "Performance Gain Assessment" section,

  external official benchmark paraphrased data mapped item-by-item to yate relevance: comprehension inlining × regex/emulator hot paths, asyncio speedup ×

  LSP/pty/completion; isinstance/tokenize two items verified to have no increment for yate, faithfully annotated); cold-start +25ms risk

  assessed as negligible; `wait_for`→`timeout` non-migration judgment maintained after review from performance perspective.

- 2026-09-25 (fourth-batch special review): from performance perspective fully scanned comprehensions and asyncio migration candidates, all conclusions fall into

  "non-migrated items" —— ①comprehension PEP 709 is interpreter behavior, zero migration (yate package has no `for…append/extend` convertible

  loop, multiline grep zero hits and pattern validity verified); ②`gather(return_exceptions=True)` shutdown path

  migrating to TaskGroup changes behavior (manager.py:668/674/680, client.py:325/330); ③`ensure_future` ×2

  (manager.py:358, client.py:361) equivalent to `create_task`, zero gain. Wave structure unchanged, no new batches.

- 2026-09-25 (fifth-batch split): per repo's existing `app-layering-refactoring-plans/` (master plan + sub-plans) convention,

  single-file plan split into this directory (README master plan + plan_SP0…plan_SP4), content migrated losslessly, link depth

  `../../` → `../../../`; **corrected SP1 file count 9 → 8** (pyproject's 2 declaration points previously miscounted as 2 files);

  SP2 revision landed-first (4fe388c) fact explicitly written into plan_SP2.

- 2026-09-25 (sixth-batch · execution backfill): all four waves landed, zero behavioral change throughout. **SP0**: baseline pytest 1216 passed

  / 7 skipped (3 consecutive greens), pyright 0 / 142 files, smoke 917/917 checks 88 scenarios,

  SyntaxWarning guard (compileall + pytest `-W error::SyntaxWarning`) all exit 0;

  reportImplicitOverride trial-enabled count **32 occurrences** (yate 21 + tests 11) → **D1 decided branch A** (≤150).

  **SP1** commit `ada345b` (8 files, dual CI legs 3.11→3.12 no image error). **SP2** zero commit

  (4fe388c cross-checked five items all present), pyupgrade temporarily installed into venv, uninstalled after SP4. **SP3** commit `866bb45`

  (53 files 313 occurrences, repo-wide `Optional[/Union[` zeroed), deviations: ①pyupgrade does not clean orphan names in multi-name typing

  imports (22+13+17 reportUnusedImport cleaned by one-time script, plus 2 in-function/parenthesized imports fixed);

  ②4 places conservatively skipped (manager.py nested `Task[Optional[...]]` subscript, pty_proc.py `ExitFn`/`ExitState`

  and session.py `Node` runtime alias) hand-rewritten (3.12 runtime equivalent); ③**pyupgrade incidentally rewrote editor_lsp

  5 `asyncio.TimeoutError` to `TimeoutError`** —— exceeded the "annotation lines only" boundary, but since 3.11 both are

  the same object (measured `asyncio.TimeoutError is TimeoutError` → True), runtime equivalent, accepted and recorded.

  **SP4** commit `7a2cf79` (32 `@override` + `reportImplicitOverride = "error"` permanently into

  pyproject): SP3 changes drifted ticket line numbers, re-fetched 32 occurrences per "live pyright diagnostics as tickets" then script-inserted;

  `App.action_quit` decorated per ticket since Textual base class does have a same-named action (ticket takes priority over `action_*` general rule);

  import-merge script once swallowed newlines causing test_extensions.py to stick together, corrected per HEAD baseline and restored 10 import groups.

  **D2 not executed** (optional): dev venv 3.13.2 already above floor, four-wave gates all green, dual CI already switched to 3.12,

  no clean 3.12 venv rebuilt; if extra confidence needed, can supplement per plan_SP0/D2 anytime. End gate consistent with each wave:

  pyright 0 (incl. new rule) + pytest 1216 ×2 + smoke 917/917.

- (backfill at implementation: SP0 count, baseline numbers, D1/D2 decision results, deviations ← completed)

- 2026-09-28 (verification): reviewed consistency of all conclusions in this directory with code implementation ——

  - **SP3 conclusion still holds**: repo-wide (`yate/` + `tests/` + `tools/`) `Optional[` and `Union[` measured both **0 occurrences**

    (`search_content` repo-wide count 0), consistent with §five "SP3 execution backfill"; the "308 / 313 occurrences" in §one F10/F11 and

    `python-312-upgrade-plan-d.md` title are all **pre-migration baselines**, annotated in place everywhere, historical values not rewritten.

  - **`@override` (SP4)**: `pyproject.toml:58` still `reportImplicitOverride = "error"`, measured

    `python -m pyright yate/ tests/ tools/` → 0 errors / 0 warnings / 0 informations.

  - **SP1 floor**: `pyproject.toml:10` `requires-python = ">=3.12"`, `[tool.pyright] pythonVersion = "3.12"`

    (:57), `.github/workflows/test.yml:41` and `.workflow/test.yml` CI Python both 3.12.

  - **Baseline numbers current state** (original recorded values still retained): `pytest tests/` now **1354 collected** (then 1216 passed /

    1231 collected); `tests/test_architecture.py` now **20 passed** (then 13);

    smoke now **89/89 scenarios, 932/932 checks** (then 88/88, 917/917).

  - **File surface change**: `python-312-upgrade-plan-d.md` §3b table's `yate/editor_view/keys.py` no longer exists (merged into

    `yate/keyproto/legacy.py`), annotated in place.
