# Release Tool Hardening Plan: Pre-flight Guards + Automatic Rollback

> Status: **Completed** (implemented 2026-09-26; S1–S6 all landed) · drafted the same day.
> Background: the v0.2.5 release exposed three classes of risk in the release tool — no rollback on mid-run failure,
> no validation of the current branch, and no validation of remote sync (see §1 Current State for details).
> Goal: refuse to run on non-master; refuse to run when behind the remote; roll back automatically to the pre-release state on failure.
> Single source of truth: this document.

## 1. Current State (measured evidence as of 2026-09-26)

| # | Fact | Evidence |
|---|---|---|
| F1 | During the v0.2.5 release the tool crashed at the second bump, leaving `__init__.py` as a half-finished bump that required a manual `git checkout --` to recover | hands-on session log |
| F2 | The dirty check covered only `yate/__init__.py`; uncommitted files elsewhere did not stop the run; the current branch was not validated at all, so feature branches could create tags | [cli.py](../../tools/release/cli.py) old release() |
| F3 | Being behind the remote was only discovered as a non-fast-forward failure at the final push, by which time the bump/changelog commits and the tag had already landed locally; recovery required a manual rebase + regeneration + re-tagging | same + v0.2.5 hands-on |
| F4 | Default-branch detection failed when the `origin/HEAD` reference was missing (a pitfall hit in v0.2.5), but that failure originally occurred at the push stage (after all changes) | timing of `_default_branch()` returning None |
| F5 | **Staged WIP** (compiles): gitdata gains `current_branch()`; cli gains `_RunState` / `current_branch` / `assert_in_sync` (fetch + behind count) / `_local_tag_exists` + `assert_tag_available` (local `rev-parse` + remote `ls-remote`) / `_snapshot_texts` / `_run_steps` (pipeline extracted, recording tag_created/branch_pushed) / `_abort_with_rollback`; `release()` rewritten as guards-first + try/rollback | git staging area diff (cli.py + gitdata linkage) |
| F6 | `main()` already has an `except RuntimeError → exit 1` exit; guard rejection messages can be used directly, no change needed | [cli.py](../../tools/release/cli.py#L462-L471) |
| F7 | Existing test baseline: `_default_branch` real-git-repo cases ×2, `files_dirty` real-git-repo cases ×2, monkeypatch cases ×2 (including `test_release_aborts_without_detectable_branch` — after the guards-first rework that case's message is unchanged and it should still fail before any mutation; expected compatible) | [test_release_tool.py](../../tests/test_release_tool.py) |

## 2. Design

```mermaid
flowchart TB
    START["release(version)"] --> G0{"Guard 0: version files dirty?"}
    G0 -- dirty --> REFUSE["RuntimeError rejection (zero side effects)"]
    G0 -- clean --> G1{"Guard 1: default branch detectable?<br/>origin/HEAD or --branch"}
    G1 -- undetectable --> REFUSE
    G1 --> G2{"Guard 2: current branch == push target?"}
    G2 -- no --> REFUSE
    G2 -- yes --> G3["Guard 3: fetch origin + rev-list count<br/>behind >0 → reject"]
    G3 --> G4{"Guard 4: tag already exists locally/remotely?"}
    G4 -- exists --> REFUSE
    G4 -- all pass --> SNAP["Snapshot journal:<br/>byte contents of 5 files + HEAD sha + _RunState"]
    SNAP --> RUN["_run_steps pipeline<br/>bump → changelog → gates → tag → push"]
    RUN -- "RuntimeError (incl. GitError)" --> RB{"branch_pushed?"}
    RB -- no --> ROLL["Rollback: delete tag → reset --mixed to orig_head<br/>→ byte-restore files from snapshot → exit 1"]
    RB -- yes --> MANUAL["No rollback (commits are public)<br/>print manual recovery instructions → exit 1"]
    RUN -- success --> DONE["print release complete → exit 0"]
```

**Key design decisions**:

1. **All guards are read-only**: when any of G0–G4 rejects, the tree, history, tags, and remote are all untouched — the rollback mechanism only serves mid-pipeline failures (after G4).
2. **Snapshot rather than diff**: store the target files' byte contents directly — **(2026-09-28 verification: 5 files in total, not 7)**
   1 file in `_VERSION_FILES` (`yate/__init__.py`) + **4 files** in `_CHANGELOG_FILES` (`CHANGELOG.md` /
   `CHANGELOG.zh.md` / `yate/resources/changelog.en.md` / `yate/resources/changelog.zh.md`),
   see `tools/release/cli.py:39-46`; restoring is simply writing back; `reset --mixed` only rewinds the branch pointer and index
   without touching the working tree; the two together guarantee byte-level restoration without swallowing concurrent edits.
   (Reason for the reduced snapshot count: the static version assertion in `tests/test_theme_palettes.py` in `_VERSION_FILES`
   was deleted upstream and no longer participates in bumping.)
3. **No rollback after branch_pushed**: the branch is already on the remote; a reset would create a divergence, worse than the failure itself — degrade to printing two manual instructions (push the tag / abandon the release).
4. **GitError normalization**: fetch/push failures are both `gitdata.GitError(RuntimeError)` subclasses; a single `except RuntimeError` catches everything.
5. **dry-run does not enter the journal**: under dry-run the guards skip the branch/remote/tag checks (no fetch), keeping only the version-file dirty check and default-branch detection; behavior is compatible with the old version.

## 3. Remaining Steps (the WIP already contains all of §1 F5's code)

| Step | Action | Input | Output | Acceptance |
|---|---|---|---|---|
| S1 | Add tests: guard group ×4 — wrong-branch rejection / behind-remote rejection / local tag exists rejection / remote tag exists rejection (real git repo + `ls-remote` against a local bare origin) | F5 guard functions | 4 new cases in test_release_tool.py | new cases all green; `git log` count unchanged in rejected scenarios (zero-side-effect assertion) |
| S2 | Add tests: rollback group ×3 — rollback on gate failure (monkeypatch `gate_check` to raise) / rollback on version-test failure / rollback skipped after branch_pushed (fake push: branch succeeds, tag fails) | `_abort_with_rollback` | 3 new cases | after rollback HEAD == orig_head, tag absent, 5 files byte-equal (2026-09-28 verification: originally written as 7 files); skip branch prints instructions and does not reset |
| S3 | Add test: dry-run zero-change smoke (relaxed-guards path) | `release(dry_run=True)` | 1 case | exit 0 and no new commits, no tag |
| S4 | Gates | — | — | `pyright tools/ tests/` 0; `pytest tests/test_release_tool.py -q` all green; `pytest tests/ -q` full run all green |
| S5 | Commit | S1–S4 outputs | single commit `feat(tools): add pre-flight guards and rollback to release tool` | `git status` clean; pushing left to the user |
| S6 | Doc backfill | measured numbers | add calibration entries to this document | consistent with the §5 list |

## 4. Test Matrix (8 new cases + regression of 6 existing cases)

| Case | Method | Core assertions |
|---|---|---|
| refuses on wrong branch | real repo checkout `dev`, `--branch master` | RuntimeError contains `checked out on`; commit count unchanged |
| refuses when behind remote | origin 1 commit ahead, local not pulled | RuntimeError contains `behind origin`; fetch occurred but zero changes |
| refuses on existing local tag | pre-create `v999.0.0` | RuntimeError contains `already exists locally` |
| refuses on existing remote tag | pre-create tag on bare origin | RuntimeError contains `already exists on origin` |
| rollback on gate failure | monkeypatch `gate_check` → RuntimeError | tag deleted, HEAD restored, files byte-equal |
| rollback on version-test failure | monkeypatch `run_version_tests` → non-zero | same as above |
| rollback skipped after push | fake `git_push`: branch succeeds, tag raises | no reset; stderr contains `recover manually` |
| dry-run zero mutation | `release("999.0.0", dry_run=True)` | exit 0; log/tag/files all unchanged |

## 5. Risks and Safeguards

| Risk | Assessment | Safeguard |
|---|---|---|
| `ls-remote` network dependency on the real remote (test environment) | low | test origin uses a local bare repo path (`file://` or a direct path); runs offline |
| Rollback restoration conflicts with the user's concurrent edits | medium (user edited a changelog file while the pipeline ran) | no detection before the snapshot overwrites, but the changelog files are under the tool's purview anyway; document notes "do not modify the working tree while the pipeline is running" |
| Fetch failure (offline) blocks a locally completable `--no-push` release | medium | current guards still fetch for `--no-push`; if measured as obstructive, after S4 fold `assert_in_sync` into the `not no_push` branch (logged as pending; no preset decision) |
| Existing case compatibility (F7) | low | `test_release_aborts_without_detectable_branch` message unchanged; S4 full regression as backstop |

## 6. What We Will Not Do (anti-over-engineering)

- No stash-level full working-tree snapshot (only files under the tool's purview are snapshotted; **2026-09-28 verification: now 5 files**, see §2 item 2);
- No remote tag deletion rollback (remote tags appear only in the `ls-remote` guard; deleting a remote tag after a failed pipeline push is a manual decision);
- No external libraries introduced (shutil/os byte read/write + gitdata suffice).

## 7. Calibration Record

- 2026-09-26 draft: the core code listed in F5 was staged (uncommitted); S1–S6 pending; at drafting time it was verified that it compiled, imports left no residual `Optional` (§3.2 compliant), and the `main()` exit was compatible.
- 2026-09-26 implementation: S1–S6 all landed; measured numbers —
  - **8 new tests** added (guards ×4 / rollback ×3 / dry-run ×1, mapping one-to-one to the §4 matrix); the dedicated run
    `pytest tests/test_release_tool.py` **14/14 all green** (6 existing + 8 new);
  - Gates: `pyright tools/ tests/` **0 errors / 0 warnings / 0 informations**;
    full `pytest tests/` **1231 collected** (baseline 1223 + 8), exit 0, 7 skipped consistent with the baseline;
  - Commit: `4e6566b feat(tools): add pre-flight guards and rollback to release tool`
    (cli.py +240/−39, gitdata.py +5, tests +259);
  - **Deviations and fixes**: ① the new cases initially did not patch `discover_repo_root`, so `release()` escaped into the real yate repo
    (guards read the outer branch name), and the wrong-branch case "happened to pass" — all 8 cases were given
    `_point_release_at` pointing to the temp repo, and the wrong-branch assertion was tightened to match `'dev'`; ② in the dry-run path the gates
    really run (`_run_steps` does not skip gates for dry_run); tests control the gate return values via `_stub_pipeline`;
    cli behavior unchanged (consistent with the old dry-run semantics); ③ `_clone_upstream` was extracted as a shared helper reused by the
    behind / remote-tag cases. The §5 pending item (whether `--no-push` exempts fetch) was not triggered: fetching a local bare origin from a real repo runs offline and does not impede testing.
- **2026-09-28 verification** (measured numbers updated only; conclusions unchanged):
  - `pytest tests/test_release_tool.py -q` → **14 passed** (consistent with the record; unchanged);
  - `pytest tests/ --collect-only -q` → **1354 collected** (the 1223 / 1231 in the record were values at the time;
    the repo-wide test count has kept growing since); `pytest tests/ -q` exit 0 all green;
  - `pyright yate/ tests/ tools/` → **0 errors / 0 warnings / 0 informations**;
  - snapshot file count changed from 7 to **5** (`_VERSION_FILES` now contains only `yate/__init__.py`); see §2 item 2.

## 8. Verification Checklist (synced with the commit message's Test plan)

Automated gates (measured passing):

- [x] `.venv\Scripts\python.exe -m pytest tests/test_release_tool.py -q` → 14 passed (6 existing + 8 new)
- [x] `.venv\Scripts\python.exe -m pyright tools/ tests/` → 0 diagnostics
- [x] `.venv\Scripts\python.exe -m pytest tests/ -q` → 1231 passed / 7 skipped (baseline 1223 + 8)

Manual verification before merge (pending):

- [ ] Run `.venv\Scripts\python.exe -m tools.release <next> --dry-run` on a feature branch
      → rejected before any change, message contains `checked out on ...`
- [ ] Do one complete release on the latest master (may start with `--no-push`) → full flow goes through
