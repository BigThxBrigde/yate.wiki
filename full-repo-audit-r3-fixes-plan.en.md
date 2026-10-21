# full-repo-audit-r3-fixes-plan

- Branch: `enh/repo-audit-r3` (worktree `../yate-repo-audit-r3`, sandbox `.venv` freshly created/rebuilt)

- Date: 2026-10-18

- Status: Unattended execution (22:00–06:00 rule; plan approval treated as granted; this line serves as the approval record)

- Sole source of truth: all 8 rule documents under [`../rules/`](../rules/); review facts under

  [`../reviews/2026-10-18-full-repo-audit-r3.md`](../reviews/2026-10-18-full-repo-audit-r3.md)

- Related master plan: [`full-repo-audit-plan.md`](full-repo-audit-plan.md) (this round reruns independently on the new branch)

## I. Goals and Non-Goals

**Goals**: Close the **3 real defects** confirmed by this round's fresh 12-dimension audit—

- F1 (Dimension 1 MAJOR): `session.py` `close_under` silently switches away from the active tab;

- F2 (Dimension 2 HIGH): project-level `yaterc` bypasses `is_trusted` to auto-`exec`;

- F3 (Dimension 4 MINOR): `editor_lsp/client.py` dead constant `ERR_REQUEST_CANCELLED`.

And add corresponding regression tests so the final gate state is verifiable.

**Non-Goals**:

- Do not re-lay the conclusions of dimensions already covered in the previous two rounds where the code is unchanged (architecture/robustness/naming etc. were re-reviewed by this round's sub-agents as compliant);

- Do not refactor `themes.py` constructor duplication and hardcoded key-map names along the way (Dimensions 4/6 MINOR, registered as backlog);

- Do not perform performance optimization without profiler evidence (Dimension 3 concern);

- Do not touch the "registered but not fixed" documentation backlog (underscore tokenization / local path exposure);

- Within the loop, only commit, do not push (whether to push at wrap-up is subject to the user's later instructions).

## II. Fix Items and Exclusive File List

| ID | File:Line | Change | Exclusive File |

|---|---|---|---|

| F1 | `yate/session.py:181` `close_under` | If the active tab survives, recompute `self.index` by identity; if deleted, fall back to a neighbor | `yate/session.py` |

| F1·Test | `tests/test_session.py` | Add `test_close_under_keeps_the_active_tab_when_a_preceding_tab_is_closed` | `tests/test_session.py` |

| F2 | `yate/yaterc.py:99` `default_rc_paths` | Project-level `yaterc` is loaded only when `is_trusted(project.parent)` (**2026-10-18 review revision**: the anchor is changed from `here` (startup directory) to the directory the rc file belongs to—the `here` anchor has two boundary flaws: when the trust store records the repo itself, the rc in the repo's **parent** directory gets allowed (security residue); when starting `yate sub/dir/file.py`, the subdirectory is not in the trust store (false negative). `is_trusted` is imported at module level and gains a `notes` output param, attaching a user-visible hint when skipped) | `yate/yaterc.py` |

| F2·Test | `tests/test_config.py` | Add `trust_workspace` to the two existing tests; add `test_default_rc_paths_skips_untrusted_project_rc` | `tests/test_config.py` |

| F3 | `yate/editor_lsp/client.py:45` | Remove dead constant `ERR_REQUEST_CANCELLED` | `yate/editor_lsp/client.py` |

Exclusive file list (non-overlapping): `yate/session.py`, `tests/test_session.py`, `yate/yaterc.py`,

`tests/test_config.py`, `yate/editor_lsp/client.py`.

## III. Acceptance Commands (worktree sandbox interpreter)

After each file change:

```powershell

.venv\Scripts\python.exe -m pyright yate/session.py yate/yaterc.py yate/editor_lsp/client.py

.venv\Scripts\python.exe -m pytest tests/test_session.py tests/test_config.py -q

```

Final full gate (run personally by the main agent):

```powershell

.venv\Scripts\python.exe -m pyright yate/ tests/ tools/

.venv\Scripts\python.exe -m pytest tests/ -q --cov --cov-fail-under=75

.venv\Scripts\python.exe -m pytest tests/test_architecture.py -q

```

Judgment: pyright 0/0/0, pytest exit 0, architecture 32 passed, coverage ≥75% to pass; fix any red gate.

## IV. Risks and Rollback

| Risk | Mitigation / Rollback |

|---|---|

| F1 changes to `close_under` affect the deletion flow | Keep and extend the existing `close_under` tests; add a regression test to lock the "active tab stays alive" semantics; `close_active` is untouched |

| F2 changes project `yaterc` loading behavior | Only affects the narrow scenario "untrusted directory + project yaterc present" (aligned with `extensions/` auto-loading behavior, safer); user-level `~/.yate/yaterc` and explicit `-u` are unaffected; the two existing tests were changed to first `trust_workspace` |

| F3 removing the constant causes missing references | Repo-wide grep shows zero references (including tests); after removal pyright + full test suite show zero regression |

| Mistakenly fixing "registered but not fixed" items | Explicitly excluded by Non-Goals; the change file list is only 5 files, no scope creep |

## V. Step–Commit Mapping (filled in after execution)

| Step | Commit | Content |

|---|---|---|

| Step 1 | `176d40f` | `fix(session): keep active tab when a preceding tab is closed` (session.py + test_session.py) |

| Step 2 | `fbb9945` | `fix(security): gate auto-loaded project yaterc behind workspace trust` (yaterc.py + test_config.py) |

| Step 3 | `6bc750c` | `refactor(lsp): drop unused ERR_REQUEST_CANCELLED constant` (client.py) |

| Step 4 | `30eee0d` | `docs(reviews): add 2026-10-18 full-repo-audit-r3 record` |

| Step 5 | `12f458f` | `docs(plan): add full-repo-audit-r3 fixes plan` |

## VI. Deviation Log

- This round creates a new worktree/branch per the user's instruction (not reusing `yate-full-repo-audit`); the master plan reuses the existing

  `full-repo-audit-plan.md`, with no separate plan document (to avoid duplicate sprawl).

- Sub-agent review confirmed that the previous two rounds' "registered but not fixed" items (theme constructor duplication / hardcoded key-map / documentation tokenization and path exposure)

  remain controlled style and are not fixed this round.

- Push within the loop: this plan does not authorize pushing; if a push is needed at wrap-up, an explicit user instruction is required.
