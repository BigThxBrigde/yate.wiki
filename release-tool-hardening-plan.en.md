# Release Tool Hardening Plan: Pre-flight Guards + Automatic Rollback

> **Implementation status**: ✅ Implemented — 2026-10-05 full audit: documented description is consistent with code artifacts.

> Background: The v0.2.5 release process exposed three classes of risk in the release tool — no rollback on mid-process failure, no current-branch validation, and no remote-sync validation (see §1 Current State).

> Goal: refuse to run on non-master, refuse when behind remote, and automatically roll back to the pre-release state on failure.

> Single source of truth: this document.

## 1. Current State (2026-09-26 empirical evidence)

| # | Fact | Evidence |
|---|---|---|
| F1 | During the v0.2.5 release the tool crashed at the second bump, leaving a half-finished bump in `__init__.py`, requiring a manual `git checkout --` to recover | Session operation log |
| F2 | The dirty check only covers `yate/__init__.py`; other uncommitted files still run; the current branch is not validated at all, so feature branches can also create tags | [cli.py](../../tools/release/cli.py) old release() |
| F3 | Being behind remote only fails at non-fast-forward on the final push; by then the bump/changelog commit and tag are already local, and recovery requires manual rebase + regeneration + re-tagging | Same as above + v0.2.5 operation |
| F4 | When the `origin/HEAD` ref is missing, default-branch detection fails (hit during v0.2.5), but that failure originally occurred at the push stage (after all changes) | Timing of `_default_branch()` returning None |
| F5 | **Staged WIP** (compiles): gitdata adds `current_branch()`; cli adds `_RunState` / `current_branch` / `assert_in_sync` (fetch + behind count) / `_local_tag_exists` + `assert_tag_available` (local `rev-parse` + remote `ls-remote`) / `_snapshot_texts` / `_run_steps` (pipeline extraction, records tag_created/branch_pushed) / `_abort_with_rollback`; `release()` rewritten as guards-first + try/rollback | Git staging-area diff (cli.py + gitdata linkage) |
| F6 | `main()` already has a `except RuntimeError → exit 1` exit; guard rejection messages are directly usable, no change needed | [cli.py](../../tools/release/cli.py#L462-L471) |
| F7 | Existing test baseline: `_default_branch` real-git-repo cases ×2, `files_dirty` real-git-repo cases ×2, monkeypatch cases ×2 (including `test_release_aborts_without_detectable_branch` — after the new guards-first design this case's message is unchanged and should still fail before the first change, expected compatible) | [test_release_tool.py](../../tests/test_release_tool.py) |

## 2. Design

```mermaid

flowchart TB

    START["release(version)"] --> G0{"守卫 0：版本文件 dirty？"}

    G0 -- dirty --> REFUSE["RuntimeError 拒绝（零副作用）"]

    G0 -- clean --> G1{"守卫 1：默认分支可探测？<br/>origin/HEAD 或 --branch"}

    G1 -- 不可探测 --> REFUSE

    G1 --> G2{"守卫 2：当前分支 == 推送目标？"}

    G2 -- 否 --> REFUSE

    G2 -- 是 --> G3["守卫 3：fetch origin + rev-list 计数<br/>落后 >0 → 拒绝"]

    G3 --> G4{"守卫 4：tag 本地/远端已存在？"}

    G4 -- 存在 --> REFUSE

    G4 -- 全部通过 --> SNAP["快照 journal：<br/>5 文件字节内容 + HEAD sha + _RunState"]

    SNAP --> RUN["_run_steps 流水线<br/>bump → changelog → 门禁 → tag → push"]

    RUN -- "RuntimeError（含 GitError）" --> RB{"branch_pushed？"}

    RB -- 否 --> ROLL["回滚：删 tag → reset --mixed 回 orig_head<br/>→ 快照字节级还原文件 → exit 1"]

    RB -- 是 --> MANUAL["不回滚（提交已公开）<br/>打印人工恢复指引 → exit 1"]

    RUN -- 成功 --> DONE["print release complete → exit 0"]

```

**Key design decisions**:

1. **All guards are read-only**: When any of G0–G4 rejects, the tree, history, tags, and remote are all untouched — the rollback mechanism only serves mid-pipeline failures (after G4).

2. **Snapshot, not diff**: Directly store the byte content of the target files — **(2026-09-28 audit: 5 files total, not 7)**

   `_VERSION_FILES` 1 file (`yate/__init__.py`) + `_CHANGELOG_FILES` **4 files** (`CHANGELOG.md` /
   `CHANGELOG.zh.md` / `yate/resources/changelog.en.md` / `yate/resources/changelog.zh.md`),
   see `tools/release/cli.py:39-46`; restore by writing back; `reset --mixed` only rewinds the branch pointer and index,
   leaving the working tree untouched — together the two guarantee byte-level restoration without swallowing concurrent changes.

   (Reason for the reduced snapshot count: the static version assertion for `tests/test_theme_palettes.py` in `_VERSION_FILES`
   was deleted upstream and no longer participates in the bump.)

3. **No rollback after branch_pushed**: The branch is already on the remote; a reset would create a fork, which is worse than the failure itself — downgrade to printing two manual-recovery instructions (push the tag / discard the release).

4. **GitError normalization**: fetch/push failures are all subclasses of `gitdata.GitError(RuntimeError)`, caught by a single `except RuntimeError`.

5. **dry-run does not enter journal**: Under dry-run the guard skips the branch/remote/tag three checks (no fetch), keeping only the version-file dirty check and default-branch detection, behavior compatible with the old version.

## 3. Remaining Steps (WIP already contains all §1 F5 code)

| Step | Action | Input | Output | Acceptance |
|---|---|---|---|---|
| S1 | Add tests: guard group ×4 — wrong-branch rejection / behind-remote rejection / local-tag-exists rejection / remote-tag-exists rejection (real git repo + `ls-remote` against a local bare origin) | F5 guard functions | 4 new cases in test_release_tool.py | All new cases green; rejected scenarios show unchanged `git log` count (zero-side-effect assertion) |
| S2 | Add tests: rollback group ×3 — gate-failure rollback (monkeypatch `gate_check` to throw) / version-test-failure rollback / skip rollback after branch_pushed (fake push branch succeeds, tag fails) | `_abort_with_rollback` | 3 new cases | After rollback HEAD == orig_head, tag absent, 5 files byte-equal (2026-09-28 audit: originally wrote 7 files); skip-branch prints guidance and does not reset |
| S3 | Add test: dry-run zero-mutation smoke (guarded relaxed path) | `release(dry_run=True)` | 1 case | exit 0 and repo has no new commit, no tag |
| S4 | Gate | — | — | `pyright tools/ tests/` 0; `pytest tests/test_release_tool.py -q` all green; `pytest tests/ -q` all green |
| S5 | Commit | S1–S4 artifacts | single commit `feat(tools): add pre-flight guards and rollback to release tool` | `git status` clean; whether to push is up to the user |
| S6 | Doc backfill | Measured numbers | Calibration record additions to this document | Consistent with §5 checklist |

## 4. Test Matrix (8 new cases + 6 existing cases regression)

| Case | Method | Core assertion |
|---|---|---|
| refuses on wrong branch | real repo checkout `dev`, `--branch master` | RuntimeError contains `checked out on`; commit count unchanged |
| refuses when behind remote | origin has 1 extra commit, local not pulled | RuntimeError contains `behind origin`; fetch happened but zero changes |
| refuses on existing local tag | pre-create `v999.0.0` | RuntimeError contains `already exists locally` |
| refuses on existing remote tag | bare origin pre-create tag | RuntimeError contains `already exists on origin` |
| rollback on gate failure | monkeypatch `gate_check` → RuntimeError | tag fully deleted, HEAD restored, file bytes equal |
| rollback on version-test failure | monkeypatch `run_version_tests` → non-zero | same as above |
| rollback skipped after push | fake `git_push`: branch succeeds, tag throws | no reset; stderr contains `recover manually` |
| dry-run zero mutation | `release("999.0.0", dry_run=True)` | exit 0; log/tag/files all three unchanged |

## 5. Risks and Mitigations

| Risk | Assessment | Mitigation |
|---|---|---|
| `ls-remote` network dependency on real remote (test env) | Low | Test origin uses a local bare repo path (`file://` or direct path), runnable offline |
| Rollback restore conflicts with user's concurrent changes | Medium (user edits changelog files while pipeline runs) | No detection before snapshot overwrites, but changelog files are tool-managed; docs note "do not modify the working tree while the pipeline runs" |
| fetch failure (offline) wrongly blocks a locally-completable `--no-push` release | Medium | Current guard still fetches for `--no-push`; if it proves troublesome in practice, after S4 move `assert_in_sync` into the `not no_push` branch (registered as a pending item, not assumed) |
| Existing-case compatibility (F7) | Low | `test_release_aborts_without_detectable_branch` message unchanged; S4 full regression as backstop |

## 6. What Not To Do (avoid over-engineering)

- No stash-level full working-tree snapshot (only snapshot tool-managed files; **2026-09-28 audit: now 5**, see §2 item 2);
- No remote-tag deletion rollback (remote tags only appear in the `ls-remote` guard; deleting a remote tag after a pipeline remote-tag-push failure is a human decision);
- No external libraries introduced (shutil/os byte read-write + gitdata suffice).

## 7. Calibration Record

- 2026-09-26 draft: F5 core code staged (uncommitted), S1–S6 pending; at draft time verified compile pass, no leftover `Optional` on import (§3.2 compliant), `main()` exit compatible.

- 2026-09-26 implementation: S1–S6 all landed, measured numbers —

  - New tests **8** (guards ×4 / rollback ×3 / dry-run ×1, one-to-one with §4 matrix); dedicated
    `pytest tests/test_release_tool.py` **14/14 all green** (6 existing + 8 new);

  - Gate: `pyright tools/ tests/` **0 errors / 0 warnings / 0 informations**;
    `pytest tests/` full run **1231 collected** (baseline 1223 + 8), exit 0, 7 skipped consistent with baseline;

  - Commit: `4e6566b feat(tools): add pre-flight guards and rollback to release tool`
    (cli.py +240/−39, gitdata.py +5, tests +259);

  - **Deviation and correction**: ① New cases initially did not patch `discover_repo_root`, so `release()` escaped to the real yate repo
    (guard read the outer branch name), and the wrong-branch case had "passed by chance" — all 8 cases now use
    `_point_release_at` pointing at a temp repo, and the wrong-branch assertion was tightened to match `'dev'`; ② the dry-run path's gate
    actually runs (`_run_steps` does not skip the gate on dry_run); tests control the gate's return value via `_stub_pipeline`,
    cli behavior unchanged (consistent with old dry-run semantics); ③ `_clone_upstream` extracted into a shared helper reused by
    the behind / remote-tag two cases. §5 pending item (`--no-push` whether to exempt fetch) not triggered: real-repo fetch against
    a local bare origin runs offline, no test impact.

- **2026-09-28 audit** (only updating measured numbers, conclusions unchanged):

  - `pytest tests/test_release_tool.py -q` → **14 passed** (consistent with record, unchanged);

  - `pytest tests/ --collect-only -q` → **1354 collected** (the 1223 / 1231 in the record were then-current values,
    the full-suite test count has grown since); `pytest tests/ -q` exit 0 all green;

  - `pyright yate/ tests/ tools/` → **0 errors / 0 warnings / 0 informations**;

  - Snapshot file count changed from 7 to **5** (`_VERSION_FILES` now only contains `yate/__init__.py`), see §2 item 2.

## 8. Verification Checklist (synced with commit message Test plan)

Automated gate (verified passing):

- [x] `.venv\Scripts\python.exe -m pytest tests/test_release_tool.py -q` → 14 passed (6 existing + 8 new)
- [x] `.venv\Scripts\python.exe -m pyright tools/ tests/` → 0 diagnostics
- [x] `.venv\Scripts\python.exe -m pytest tests/ -q` → 1231 passed / 7 skipped (baseline 1223 + 8)

Pre-merge manual verification (pending):

- [ ] On a feature branch run `.venv\Scripts\python.exe -m tools.release <next> --dry-run`
      → rejected before any change, message contains `checked out on ...`
- [ ] Do a full release on latest master (can use `--no-push` first) → full flow works
