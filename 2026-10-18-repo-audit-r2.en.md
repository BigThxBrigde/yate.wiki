# 2026-10-18 repo-audit-r2 · plan_d execution record (closing the architecture-guard gap)

- Source plan: [`../documents/repo-audit-r2-plans/repo-audit-r2-architecture-plan-d.md`](../documents/repo-audit-r2-plans/repo-audit-r2-architecture-plan-d.md) (overview [`overview.md`](../documents/repo-audit-r2-plans/overview.md))

- Wave: wave-2 (runs in parallel with `plan_c`; exclusive files, no overlap)

- Landing scope: `tests/test_architecture.py` adds **2** guards + `.trae/rules/architecture-boundaries.md` §六 sync

  (The plan called for 3; see §四 A-3 unlanded item)

---

## I. Guard list (2 added, cases 33 / 34)

| # | Case | Rule guarded | Scan surface | Exemption surface |

|---|---|---|---|---|

| 33 | `test_comments_and_docstrings_stay_ascii` | `misc-rules.md` §四 "comments and in-code annotation docs must be English" | `COMMENT` tokens and module/class/function docstrings of all `.py` files in `yate/` + `tools/` + `tests/` | `NON_ASCII_COMMENT_EXEMPT`: 6 **quotation-type** pre-existing hits measured in practice, registered one by one (see §二); string literals are not in the interception surface |

| 34 | `test_no_debug_prints_in_library_modules` | `python-coding-style.md` §4.6 "ban `print()` for debugging" | `ast.Call(func=ast.Name(id="print"))` of all `.py` files in `yate/`, judged by "module + nearest host function name" | `PRINT_EXEMPT_SITES`: `cli.py::main` / `cli.py::_manage_extensions` / `diagnostics.py::print_report` / `logs.py::warn`; `tools/` is not in the scan surface |

Rejected charset `BANNED_COMMENT_RANGES`: `§`(U+00A7), `°`(U+00B0), CJK punctuation (U+3000–U+303F),

CJK unified ideographs (U+4E00–U+9FFF), fullwidth/halfwidth (U+FF00–U+FFEF). ASCII and other Latin/Greek letters are allowed

(do not use `str.isascii()` as a blanket rule, to avoid accidentally catching quotation-accented letters).

## II. Live negative samples (evidence of zero false positives from the guards)

All 6 exemptions for case 33 are **live negative samples** — they are in the scan surface today; if the exemption table were written too narrowly or a key were wrong,

the case would immediately go red. The measured source and exemption reason for each:

| Location | Character | Nature (exemption reason) |

|---|---|---|

| `tests/test_pack_spec.py:226` `::_returned_call` | U+00A7 | docstring quotes the rule number `§4.5` it executes itself |

| `tests/test_pack_spec.py:594` `::test_contents_dirname_…runtime_dir` | U+00A7 | same as above (quotes external behavior + rule) |

| `tools/changelog/__init__.py::<module>` | U+7F3A | docstring records the zh marker `[缺中文]` it **produces** — a product string, not Chinese prose |

| `tools/changelog/segments.py::<module>` | U+00A7 | docstring quotes the frozen changelog plan section `§2` |

| `tools/probes/pb6_real_input_harness.py::ensure_english_layout` | U+5143 | docstring quotes measured evidence (`x` → the combined `先` key), belonging to the F-10 evidence-attachment specification |

| `yate/editor_sprites/characters.py:62` (module-level `#:` comment) | U+00A7 | registry comment quotes plan section `§4.4` |

The 4 exempt hosts for case 34 contain a total of **12** pre-existing `print()` calls (7 in `cli.py` + 5 in `_manage_extensions`,

1 in `diagnostics.py::print_report`, 1 in `logs.py::warn`); measured results match the table in plan §三 A-1 **entry by entry**.

Consequence of the dual registration by "module + host function name": adding a helper function in `cli.py` that prints would still fail

(the mitigation for the risk line "exemption surface written too narrowly" in plan §八 has been landed).

The live negative sample `tests/test_cells.py:69` `cell_to_char("ab（cd", 4)` that plan §三 A-2 had presumed

**is still in the scan surface** (confirmed by measurement: the fullwidth `（` at `:69` and `:76` are both inside **string literals**;

wave-1's `plan_a` only rewrote the **comments** in the same section). It is precisely the live evidence for the allowance spec

"non-ASCII string literals must not be intercepted": after this landing, the case passes, proving the guard treats string literals as test data

rather than comments. If someone later mistakenly extends the scan surface to `ast.Constant`, these two lines would immediately turn the guard red.

## III. Negative-test drill record (four elements, hard requirement of plan §七)

| Drill | Inserted content | Case | Observed failure output | Restore confirmation |

|---|---|---|---|---|

| A-2 (comment branch) | append `# probe` + U+8BD5 U+63A2 to end of `yate/logs.py` | `test_comments_and_docstrings_stay_ascii` | `AssertionError: ["yate/logs.py:692 comment ['U+8BD5', 'U+63A2']"]`, exit code 1 | `git checkout -- yate/logs.py` → rerun exit code 0, `git status` shows no such file |

| A-2 (docstring branch) | insert `probe 汉字.` at first line of module docstring in `yate/editor_core/words.py:1` | same as above | `AssertionError: ["yate/editor_core/words.py:1 docstring <module> ['U+6C49', 'U+5B57']"]`, exit code 1 | `git checkout -- yate/editor_core/words.py` → rerun exit code 0 |

| A-1 | append top-level `print("probe")` to end of `yate/editor_core/words.py` | `test_no_debug_prints_in_library_modules` | `AssertionError: [… 'editor_core/words.py:84 print() in <module>()']`, exit code 1 | `git checkout -- yate/editor_core/words.py` → rerun exit code 0, `git status` shows no such file |

The docstring-branch drill of A-2 is a supplement **not listed in the plan**: after the pyright fix, the `_docstring_site()` helper added a line-number path;

drilling only the comment branch was insufficient to prove that path can be intercepted, so it was added.

## IV. A-3 not landed (deviation from plan, measurement-based)

Plan §三 A-3 required adding a "document real-path desensitization" guard, and §八 stipulates "before landing, must first run a read-only rehearsal

to confirm zero pre-existing hits". **The read-only rehearsal measured 42 pre-existing hits / 21 files, conflicting with that premise**:

- `.trae/documents/` 15 files: `dist-copy-plan.md`(10), `pr60-ctrlp-preview-review-fixes-plan.md`(4),

  `repo-audit-r2-architecture-plan-d.md`(5), `doc-review-sweep-plan.md`(3),

  `dap-support-plan.md`(2), `multi-cursor-plans/overview.md`(2), `path-space-handling-plan.md`(2),

  and `diag-command-plan.md` / `editor-syntax-langdefs-plan.md` / `logs-impl-plan.md` /

  `lua-extensions-plan.md` / `pack-wiki-review-fixes-plan.md` /

  `repo-audit-r2-doc-hygiene-plan-a.md` / `split-module-tests-plans/overview.md` 1 each;

- `.trae/reviews/` 4 entries: `2026-10-03-python-code-review.md`, `2026-10-05-doc-review-sweep.md`,

  `2026-10-07-pr60-ctrlp-preview-ai-review.md`, `2026-10-07-pr60-round2-ai-review.md` 1 each;

- `yate/docs/lsp.en.md` / `yate/docs/lsp.zh.md` 1 each (`C:\tools\pyright-langserver.cmd`).

Hits fall into two categories: **real worktree paths** in historical docs (`D:\Programming\yate-*`) and **placeholder forms**

(`C:\Python311`, `D:\tmp\yate-releases`, `/home/user/project`). The plan §三 exemption surface requires placeholder lines

to contain `xxx` / `...` / `<user>` markers; these lines **contain none**, so the exemption surface cannot cover them.

**Disposition**: per the plan-executor discipline "stop and report when encountering a situation not covered by the plan", this sub-plan **did not land** A-3,

and also **did not** force green by widening the scan surface or adding exemption lists. Cleaning up these 42 hits requires modifying 21 historical docs,

all outside this sub-plan's exclusive file list; the main agent must decide: clean the backlog, or narrow the scan surface in a separate case.

`architecture-boundaries.md` §六 has explicitly registered this gap as an "unlanded item" to avoid drift between rule text and guard surface.

## V. Measured gates (all exit codes 0)

| Verification target | Command | Result |

|---|---|---|

| All architecture cases green | `.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q` | 34 passed, exit code 0 (baseline 32) |

| New guard targeting | `… -m pytest tests/test_architecture.py -q -k "ascii or debug_prints"` | 2 passed, exit code 0 |

| Count sync (rule vs guard) | `… -c "import re,pathlib;…len(re.findall(r'^\| \d+ \| ',t,re.M))"` | outputs `34` |

| Changed file type zero diagnostics | `.venv\Scripts\python.exe -m pyright tests/test_architecture.py` | `0 errors, 0 warnings, 0 informations`, exit code 0 |

The full-repo `pytest tests/ -q` is run uniformly by the main agent during wave aggregation (this sub-plan does not run concurrently, to avoid interfering with the Textual pilot).

## VI. Rule-text sync locations

`.trae/rules/architecture-boundaries.md`:

- `:56` "§六 32 architecture-guard cases" → `34 个`;

- `:368-370` count sentence → `已落地 **34 个用例**` (keep the 2026-10-17 `32 passed` as a historical anchor);

- §六 guard entry list end append 2 entries (non-ASCII comment discipline / ban `print()` in library modules) + 1 paragraph "unlanded item" note;

- `:470` comparison-table title → `**34 个用例逐条对照**` (2026-10-18 measured 34 passed; 2026-10-17 was 32 passed);

- comparison table append `| 33 |` / `| 34 |` two rows.

## Final closure (2026-10-18, main agent)

### Merge

- `enh/repo-audit-r3` → `ref/repo-audit-r2`: clean merge (yaterc trust gating /

  active tab / LSP constant cleanup + r3 docs).

- `enh/full-repo-audit` → `ref/repo-audit-r2`: 3 file conflicts (that branch's fix form for the same batch of

  silently-swallowed exceptions is weaker — no exception details, cleanup path logged to a non-printing channel),

  all resolved per this branch's already-reviewed version; its review records and fix-plan docs were merged in.

### Review disposition (code-review-expert; two skills unavailable, single-track fallback per script)

- [CRITICAL]: none.

- [WARNING] W1 (tests pollute the real trust store) / W2 (trust anchor should be the rc's own directory) /

  W3 (skipping without user-visible prompt + manual not synced) / W4 (new cases time-sensitive): all fixed

  (commit `0c44e55`).

- [SUGGESTION] S1-S6: S1/S2/S4/S5/S6 fixed; S3 landed by extending the ASCII guard to the `*.py.example` template.

### Final gates (run by main agent personally, all exit codes 0)

| Gate | Result |

|---|---|

| pyright strict | 0 errors / 0 warnings / 0 informations |

| pytest full + architecture guards | 2508 passed / 9 skipped (incl. test_architecture 35 passed) |

| coverage (fail_under=75, pyproject single source) | 91.99% |

| smoke test tools.smoke_test | 112/112 scenarios, 1354/1354 checks |

### Outstanding

- Document-surface real-path backlog (42 / 21 files) registered as a todo per doc-conventions §五 "migrate with next modification, no special cleanup" (guards only cover the source-code surface).

- During review it was found the developer's real trust store had been polluted by existing tests (18 pytest temp-dir entries);

  this is local-environment data and must be cleaned manually (outside repo scope).
