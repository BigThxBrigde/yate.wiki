# 2026-10-16 Full-Repository Multi-Dimensional Audit (Gitee IKMD0E)

- Issue: [Gitee IKMD0E](https://gitee.com/jermaine/yate/issues/IKMD0E) (ENH - Full-Repository Multi-Dimensional Audit)

- Branch: `enh/full-repo-audit` (worktree `../yate-full-repo-audit` @ `b36f9b3` + plan commit)

- Audit plan: [`../documents/full-repo-audit-plan.md`](../documents/full-repo-audit-plan.md)

- Fix plan: [`../documents/full-repo-audit-review-fixes-plan.md`](../documents/full-repo-audit-review-fixes-plan.md)

- Form: read-only facts document (records findings and verification conclusions; no fix scheduling)

- wave-1 evidence collection: 3 read-only sub-agents working in parallel by domain (correctness + robustness / security + performance / maintainability + extensibility + doc conventions),

  all BLOCKER/MAJOR findings must be independently re-verified by the lead agent (with reproduced commands tested live) before being written into this record

## I. Baseline Gates (Verified by Lead Agent in Person)

| Gate | Result |
|---|---|
| `pyright yate/ tests/ tools/` | 0 errors / 0 warnings / 0 informations, exit 0 |
| `pytest tests/ -q` | All green (100% passing), exit 0 (including 31 architecture test cases) |
| Exemption list line counts (re-tested using the `splitlines()` metric) | editor.py 1024 / vim.py 1184 / buffer.py 1069 / wiki.py 1495 / langdefs.py 813 / logs.py 690 — fully consistent with each entry registered in rule §3.7, zero drift |
| Threshold-approaching observation items | `services/yxp.py` 705, `editor_view/panes.py` 694 (IKMCZW registration maintained) |
| Branch diff surface | 1 plan document file, zero product-code changes (before fixes) |

## II. Per-Dimension Conclusions

### Dimension 1 Functional Correctness — 2 MAJOR + 1 MINOR

- **[MAJOR] F-1 `yate/editor_term/emulator.py:591-601`**: EL mode 1 overruns bounds while autowrap is suspended (pen state).

  `_print` pushes `cur[1]` to `== self.cols` (`emulator.py:380-383`); at this point `EL1`'s

  `range(0, col + 1)` reads `line[self.cols]` → `IndexError`. `K` is not in the pen-clearing set

  `"HfABCDEFGdsu"` (`emulator.py:492`), so the pen state survives across sequences.

  **Lead-agent reproduction test**: `TerminalEmulator(cols=10).feed(b"0123456789"); feed(b"\x1b[1K")`

  → `IndexError: list assignment index out of range` (emulator.py:601). The existing test

  `test_erase_line_modes`'s EL1 case first sends `\x1b[3G` to reposition the cursor, so the pen state is not covered (guard gap).

- **[MAJOR] F-2 `yate/editor_term/emulator.py:546-549, 670-676`**: `S`/`T` (scroll region)

  count has no upper bound — while the same file's `_insert_chars:630` / `_delete_chars:638` / `_insert_lines:655` /

  `_delete_lines:665` all apply `min(count, …)` clamping, only `S`/`T` are missed;

  `ESC[999999999S` triggers an O(count×rows) loop.

  **Lead-agent reproduction test**: `feed(b"\x1b[999999999S")` hangs (the probe's idle timeout forced termination — which itself is the evidence).

- **[MINOR] F-3 `yate/keymaps/vim.py:483-489, 946-956, 1018`**: count has no upper bound; `9999999999j`

  -style input suspends billions of single-step moves at once. Requires extremely long user keystrokes to reach; not an untrusted external input, so registered as "not fixed."

- The remaining hot paths (`buffer.py` in full, 11 files under `flows/`) passed boundary spot checks with zero findings (empty input / None / zero values / out-of-bounds clamping /

  mutable default arguments all verified item by item); the previously-fixed H1/H5/M5 from the 2026-10-12 review were re-verified as fixed and are not re-reported.

### Dimension 2 Security — 1 MAJOR + 6 Verified

7 suspicious items were each confirmed along the "input source → propagation → sink" chain:

- **[MAJOR] F-4 Project rc and cwd/themes have no trust gatekeeping (trust-invariant bypass)**:

  `yaterc.py:83-96` discovers the project rc from cwd and ancestor directories → `cli.py:364-379` unconditionally execs it at startup

  (all built-ins available); `cli.py:369-372` unconditionally loads `Path.cwd()/themes/*.py` and execs

  (`theme_files.py:70`). This directly conflicts with the self-declared invariant in `yate/services/trust.py:3-5`:

  "Opening a repository must never execute the repository's own code":

  cloning a repository and opening yate inside it executes the repository's own Python (reproduction: place a `yaterc`

  containing arbitrary Python inside the directory → starting yate in that directory executes it). Amplification of the bypass: the project rc can declare

  `extensions = ["./extensions/evil.py"]`, and the paths declared by the rc are loaded unconditionally

  (`loader.py:285-293` only gates the default `./extensions`), bypassing the `:trust` gatekeeping.

  `yaterc.en.md` registers it as a vimrc-style design, but vim's `exrc` counterpart also has a confirmation threshold —

  this record judges it MAJOR per the self-declared invariant in trust.py, characterizing it as "design tradeoff vs invariant conflict"; see the fix plan document for remediation.

- 6 items verified: `services/shell.py:72-74` shell=True (input = user `:!` / explicit extension call,

  cwd/pid not entering the command string); `tools/pack/wiki.py:627-636` shell=True (`--translate-cmd`

  is a local CLI argument, translation text goes through stdin); `pty_proc.py:255` subprocess (argv list + noqa: S603 in place);

  lua runtime (chunkname constant, no user-controllable interpolation; trust level = Python extension, lupa default runtime

  un-reviewed, registered as a MINOR observation item); `yxp.py` zip-slip regression surface is complete (name normalization / double validation / manual extraction /

  symlink / TOCTOU digest); for dangerous file operations, all 7 files' input sources are user-explicit or self-produced paths.

- `# type/pyright: ignore` 13+1 instances verified one by one: all rationale annotations are complete (scenarios hold), verified.

- Outbound connections: yate/ has 0 real outbound connections; tools/ only has `tools/changelog/gitee.py:110-118` urlopen

  (build tool, CLI-argument input source, timeout + exception handling in place).

### Dimension 3 Performance — 5 MINOR Suspicion Items Registered (No Optimizations Without Profiler)

| # | Location | Suspicion |
|---|---|---|
| P-1 | `yate/flows/prompt_flows.py:54-58` → `editor_core/search.py:50-64` | live search re-scans the entire buffer line by line with `finditer` on every keystroke |
| P-2 | `yate/editor_core/search.py:71-81` | `_index_at_or_after` is linear O(matches), called on every keystroke during replace confirmation |
| P-3 | `yate/editor_term/emulator.py:436-446, 655-672` | scroll / insert-delete lines shift row by row, O(count×rows) |
| P-4 | `yate/editor_term/emulator.py:612-620` | `_erase_display` repeatedly constructs blank lines per row |
| P-5 | `yate/services/workspace.py:117-124, 171-176` | `read_text` inside the directory-traversal loop (required by .gitignore semantics) |

All 24 in-loop string concatenations across the repo were visually inspected one by one and none are inside loop bodies; no confirmed redundant computation found. Fixes require profiler testing first.

### Dimension 4 Maintainability — 2 MINOR

- **F-5** `tests/test_workspace_filter.py:56`: the comment mentions `Optional[Path]` (§3.2 "0 occurrences repo-wide"

  drifts to 1 occurrence in comments).

- **F-6** `tools/yxp/__init__.py`: a pure-docstring module missing `from __future__ import annotations`

  (the only one missing among 60 `.py` files in tools/).

- Zero other findings: public docstring spot checks (yxp.py / cli.py / wiki.py / mouse_flows /

  extension_flows / api.py) all complete; legacy syntax yate/ tools/ 0 occurrences; nesting ≤3; magic numbers all have named constants;

  `from __future__` yate/ 139/139, tools/ 59/60.

### Dimension 5 Robustness — 1 MINOR (3+1 Places Silently Swallowing Exceptions)

- Bare `except:` 0 (verified); all 26 `except Exception` sites carry `noqa: BLE001 - <reason>`.

- **F-7 [MINOR]** 4 places substantively swallow exceptions silently (no log, no feedback, literally violating python-coding-style §4.5

  item 3): `editor_lsp/manager.py:366-368, 444-447` (didOpen/didChange notification failures silenced),

  `services/user_setup.py:278-280`, `services/fonts.py:224-227`. Registered as a to-do.

- best-effort silent blocks (logs.py / client.py / pty_proc.py / shell.py / terminal.py, 14 sites total)

  all have comments backing them as the "explicitly silenced" exemption, registered for record but not filed as a task; 4 EAFP-form sites are not exception-swallowing.

- Zero confirmed resource-leak findings (all `open` use `with`; 3 Popen sites fully managed; `tools/probes/pb6_real_input_harness.py:268`

  Popen has no terminate fallback, registered as MINOR — a dev probe, short-lived).

### Dimension 6 Extensibility — Zero Findings

The facade `__all__` 14 names were each verified consistent and resolvable; import paths / API names / bridge methods / event surfaces /

buffer methods referenced by the bilingual manuals exist 100% in the implementation; the `*Flows` integration checklist (§3.8 six-step) passed item by item (10 flow modules +

`LspSync` + pure-function module naming, 9 class-attribute declarations in editor.py, factory construction, and assembly comments all present).

### Dimension 7 Project Structure / Dimension 8 Single Responsibility — Zero New Findings (Incremental Re-check)

Cross-reference [2026-10-16-repo-structure-audit.md](2026-10-16-repo-structure-audit.md) (same-day IKMCZW);

This round of incremental re-check: exemption list line counts zero drift (§I), no regression of the lazy `__init__` convention for packages, no newly misplaced files.

### Dimension 9 Architectural Boundary Rules — Zero Findings

R1–R14 violation signals all grep to 0 (`import yate.app` out of bounds / TYPE_CHECKING / `Optional[` / `self.log` /

class-level `ScrollBar.renderer` / `X = Callable[` / relative imports / extension parts direct references); all 31 architecture test cases pass.

### Dimension 10 Gate Rules — All Green

The four gates are in the §I baseline; coverage baseline references the branch's existing record of 91.92% (≥75%), with final-state measurement executed at Step 7 after fixes.

### Dimension 11 Code Documentation Conventions — 2 MINOR + 1 Suspicion

- **F-8** `yate/services/extensions/lua/__init__.py:10`: docstring contains Chinese ("architecture

  boundaries §3.5"), while misc-rules §4 requires docstrings in English.

- **F-9** `yate/docs/extensions.en.md:373` vs `extensions.zh.md:346`: SCSS/LESS left in the

  regex backend for inconsistent reasons in strictness (en "no grammar for them exists" is an absolute assertion vs zh "PyPI

  has no corresponding tree-sitter grammar package" implicitly scoped to PyPI), a semantic divergence under the hard bilingual-sync constraint (doc-conventions §3).

- **F-10 (registered, not fixed)** `tools/probes/verify_matrix.ps1` has ~20 lines of Chinese comments (legacy evidence attachment,

  doc-review-sweep already logged its form dispute); `tools/changelog/__init__.py:12` (`[缺中文]`

  section marker name) and `tools/probes/pb6_real_input_harness.py:211` (actual-evidence citation `key=先`)

  are quotative Chinese; misc-rules §4 has no explanatory clause, leaving a rule gap pending ruling.

- Zero other findings: 0 Chinese `#` comments inside yate/; all 4 pairs of bilingual manuals are paired; `#:` spot checks pass for 17+ files;

  all four root documents present with no renames.

### Dimension 12 Rule Discipline — 2 MINOR (Legacy)

- **F-11** `.trae/reviews/2026-09-26-readonly-feature.md` filename hits the `*-feature` suffix ban

  (doc-conventions §6; there is a metric discrepancy with doc-review-sweep's "naming violations 26→0" conclusion — this file

  is not included in its violation table). Legacy, to be migrated on next modification; registered, not fixed.

- **F-12** `.trae/documents/ext-api-parity-plans/` sub-plan files use underscore word-splitting

  (`plan_a.md`…`plan_d.md`, whereas the canonical form is `<task>-<subtask>-plan-<a|b...>.md`).

  Legacy, to be migrated on next modification; registered, not fixed. (A sub-agent report once wrongly claimed a reference-count drift at architecture-boundaries.md:10 —

  the lead agent re-checked and found that line references app-layering-refactoring-plans/, where plan_a–g actually exist

  and are named compliantly, so the false report was rejected.)

- Zero other findings: 0 `*-ops*` files; 0 files with mixed date formats; no README.md inside documents; git log

  of the last 40 entries all conventional English; SIZE_EXEMPT_FILES is synchronized and consistent with rule §3.7 in both places.

## III. Disposition Summary

| Level | ID | Disposition |
|---|---|---|
| MAJOR | F-1 (EL1 pen overrun) | Confirmed real issue → fixed (see fix-plan doc Fix-A) |
| MAJOR | F-2 (S/T count unbounded) | Confirmed real issue → fixed (Fix-B) |
| MAJOR | F-4 (trust-invariant bypass) | **⏸ User ruled not to fix (2026-10-17)** — see the addendum below |
| MINOR | F-3 / F-5~F-12 / P-1~P-5 / lua runtime observation / pb6 Popen | Registered as to-do, not blocking wrap-up |
| False-report rejected | 2 sub-agent reports (architecture-boundaries.md:10 reference drift; F8 count drift) | Rejected after lead-agent re-check; rationale in F-12 |

> **2026-10-17 Addendum (F-4 final ruling)**: The repository owner ruled that **trust's scope is limited to extensions only**

> (`yate/services/trust.py` and the `:trust` model exist precisely for this), and the project yaterc is a vimrc-style

> deliberate design (`yate/docs/yaterc.*.md` already registers this model), so no workspace trust gatekeeping is applied.

> Accordingly, the Fix-C commit `7bc9c4c` has been fully reverted (`2cb30cc`, including the gate tests and bilingual docs),

> `trust.py` keeps its extensions-only responsibility unchanged; after the revert, a full gate re-test passed all green

> (pyright 0/0/0, pytest full run exit 0, 31 architecture tests passed, verified by the lead agent on 2026-10-17).

Fix plan: [`../documents/full-repo-audit-review-fixes-plan.md`](../documents/full-repo-audit-review-fixes-plan.md)

(mutually linked with this record; limited to audit-confirmed BLOCKER/MAJOR + documentation drift, no drive-by refactoring).
