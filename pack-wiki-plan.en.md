# pack-wiki Plan: New Wiki Generator in tools.pack (Bilingual Project Wiki)

> Task origin: user requirement "add a new submodule to tools.pack,
> `python -m tools.pack wiki`, generating the wiki into a sibling `${repo}.wiki`".
> Branch `feat/pack-wiki` (worktree `../yate-pack-wiki`).

## 1. Goals and Non-Goals

**Goals**

1. Add submodule `wiki.py` to `tools/pack/` with the `python -m tools.pack wiki`
   subcommand (following the `icon` / `rosters` single-module + CLI registration pattern).
2. Collect the four categories of md sources and output bilingual pages to
   `<repo>/../yate.wiki` (gitee/github wiki repository layout).
3. Generate `Home.md` (Chinese, default landing page), `Home.en.md`,
   `_Sidebar.md` (Chinese), `_Sidebar.en.md`, with all links resolvable.
4. `--push` option: after committing locally in the wiki repository, push to both
   `origin` (gitee) and `github` remotes.

**Non-Goals**

- No LLM/translation API is integrated in the tool (translation goes through an
  external command hook + manually/agent-maintained translations, see §3.1);
- Source documents are not modified; wiki pages are generated artifacts and source
  documents remain the single source of truth;
- **No push is performed** within this task's closed loop (discipline constraint);
  pushing is done explicitly by the user.

## 2. Current Facts (measured 2026-09-29)

| Fact | Location/Number |
|---|---|
| `tools/pack` single-module pattern: `icon.py` / `rosters.py`, subcommands registered by `cli.py:build_parser` | `tools/pack/cli.py:31` |
| `.trae/documents` contains 103 md files (42 in root + 61 in 7 subdirectories); 4 non-md files (roster.svg, 3 probe scripts) are not collected | measured |
| `.trae/reviews` 23 files, `.trae/wikis` 2 files (paths after this renaming) | measured |
| `yate/docs` 8 files = 4 bilingual pairs (extensions/lsp/themes/yaterc); `yate/resources` has `manual.zh.md` + `manual.en.md`; `changelog.*.md` excluded per requirements | measured |
| **Chinese documents needing English translations: 128 files, 1.4 MB total** | measured |
| `d:\Programming\yate.wiki` already exists: git repository, `master` branch, origin pointing to the gitee wiki, with only a single `Home.md` placeholder page | measured |
| When this task runs in a worktree the repository directory is named `yate-pack-wiki`; **the default target must not be derived from the directory name** | constraint |

## 3. Choices and Rejection Rationale

1. **Translation mechanism**: `--translate-cmd` external hook (Chinese in on stdin,
   English out on stdout) + translations stored on disk as `.en.md` files serving as
   a cache (never overwrite a non-empty translation; only `--force` retranslates) +
   **the existing 128 files are fully translated by parallel subagents dispatched by
   the main agent within this task** (batch discipline in §5 Wave C). Translations
   belong to the "manually maintained translation library", isomorphic to the existing
   convention of `tools/changelog/zh_overrides.json`.
   Rejected: built-in LLM API in the tool (new network/secret dependencies, unusable
   offline); hook only without translating existing stock (violates requirement 5
   "all these documents need to be bilingual").
2. **Page naming**: unified `<name>.zh.md` / `<name>.en.md` paired suffixes
   (consistent with the existing bilingual-pair convention in `yate/docs`; source
   `yaterc.zh.md` is still written as `yaterc.zh.md`).
   Rejected: no suffix for zh, suffix only for en (zh/en link generation logic forks;
   the Sidebar would need two sets of rules).
3. **Default target derivation**: basename of `git remote get-url origin` minus
   `.git` plus `.wiki` (in a worktree this also yields `yate.wiki`).
   Rejected: deriving from the repository directory name (wrong in the worktree
   scenario); hard-coded path (not portable).
4. **On-disk layout (interpretation of requirement 2)**: based at `.trae`,
   depth-1 files (`documents/x.md`, `reviews/x.md`, `wikis/x.md`) → wiki root;
   depth ≥ 2 keeps the subdirectory (`documents/<plans>/x.md` → `<plans>/x.md`).
   That is, roughly 67 files in the root + 7 plans subdirectories.
   Rejected: keeping top-level directory names like `documents/`, `reviews/` (it
   would void the "no subdirectory → root" clause, and the directory names are
   meaningless to wiki readers). **If this interpretation mismatches the user's
   intent, just say so at approval time; the change is confined to the single
   collect function.**
5. **Navigation**: `Home.md` / `_Sidebar.md` are Chinese (the default landing page
   filename in gitee/github wikis must be `Home.md`, and Chinese is the primary
   audience), with parallel English versions `Home.en.md` / `_Sidebar.en.md`;
   Sidebar sections (Guides / Architecture Notes / Refactoring Plans / Plan Sets /
   Review Records).
   Rejected: injecting a language-switch bar into every page (modifies generated
   content, complicates idempotency checks; not done in v1).
6. **Idempotency rules**: zh pages are fully rebuilt from sources every run; en pages
   are not overwritten when non-empty; `.translation-manifest.json` (wiki repository
   root) records the zh source sha256 — if the source changed but the en translation
   was not updated → report stale (never silently overwrite). `--check` exits 1 on
   missing/stale (usable as a gate).

## 4. Collection and On-Disk Mapping (Acceptance Table)

| Source | Handling | Wiki destination |
|---|---|---|
| `.trae/documents/*.md` (42) | rebuild from zh source | `<name>.zh.md` (root) |
| `.trae/documents/<plans>/**/*.md` (61) | keep subdirectory | `<plans>/<name>.zh.md` |
| `.trae/reviews/*.md` (23) | rebuild from zh source | `<name>.zh.md` (root) |
| `.trae/wikis/*.md` (2) | rebuild from zh source | `<name>.zh.md` (root) |
| `yate/docs/<topic>.zh.md` + `.en.md` (4 pairs) | bilingual direct copy | same name on disk |
| `yate/resources/manual.zh.md` + `manual.en.md` | bilingual direct copy | same name on disk |
| `changelog.*.md`, non-md files inside documents | excluded | — |
| All zh pages | need en translations | `<name>.en.md` (reported if missing, see §3.1) |

Expected page totals: zh 133 + en 133 + Home/_Sidebar ×2 + manifest.

## 5. Step-by-Step Implementation

### Wave A: Tool Implementation (inside the worktree)

Exclusive files: `tools/pack/wiki.py` (new), `tools/pack/cli.py`,
`tools/pack/__init__.py` (docstring), `tests/test_pack_wiki.py` (new).

CLI spec:

```
python -m tools.pack wiki [--target DIR] [--translate-cmd CMD] [--check] [--force] [--push]
```

Module design (functional, following python-coding-style: `from __future__ import annotations`,
complete annotations, docstrings, no TYPE_CHECKING/Any):

- `collect_sources(repo_root) -> dict[str, Path]`: collect per §4, returning wiki
  relative path → source path;
- `build_pages(...)`: write zh pages, resolve en pages (existing translation → keep;
  stale/missing → go through `--translate-cmd` or report missing);
- `render_home(...)` / `render_sidebar(...)`: bilingual navigation, links use the
  wiki link form **relative to the current page directory, without the `.md` suffix**
  (gitee/github dual compatibility);
- `load_manifest` / `store_manifest`: sha256 manifest;
- `push_wiki(...)`: `git add -A` → commit → `push origin master`; if the `github`
  remote is missing, `git remote add github https://github.com/BigThxBrigde/yate.wiki`
  then push;
- Output follows the current `tools.pack` practice of `print` (CLI tool, not yate
  runtime logging; R12 not involved).

Acceptance commands (Wave A exit criteria):

```
.venv\Scripts\python -m pyright yate/ tests/ tools/   # zero diagnostics
.venv\Scripts\python -m pytest tests/test_pack_wiki.py -q   # all green
```

Test surface (fake source tree via tmp_path): collection scope and exclusions,
root/subdirectory placement rules, bilingual pair direct copy, en no-overwrite and
--force, translate-cmd hook invocation (monkeypatch subprocess), manifest stale
detection, Home/_Sidebar generation and link target existence, --check exit code;
push asserts the command sequence via monkeypatch, no network.

### Wave B: First Run Generation (zero translation)

```
.venv\Scripts\python -m tools.pack wiki        # target derived as d:\Programming\yate.wiki
```

Acceptance: zh 133 pages + bilingual source direct copies + Home/_Sidebar ×2 on disk;
`--check` reports 128 missing (expected); the wiki repository's `git status` shows all
new additions.

### Wave C: Stock Translation (subagents dispatched by the main agent, non-code wave)

- Batch discipline (subagent-workflow): 2–3 concurrent `general-purpose` members per
  batch (cap 6), spawn with explicit `acceptEdits`, liveness check in the same turn
  as spawn, on death no retry — the main agent translates personally;
- 4–5 source documents per member (about 10–12 batches), exclusive files = the `.en.md`
  files under each member's name inside `yate.wiki`; modifying any other file forbidden;
- Acceptance (run by the main agent personally): `python -m tools.pack wiki --check`
  exit code 0 (0 missing / 0 stale);
- **Cost statement**: 1.4 MB of Chinese translated to English in full — multiple
  batches, long-running; if the approval requires a reduced scope (e.g. only
  `wikis/` + guides + Home/Sidebar), this wave executes the reduced version and
  backfills a deviation record.

### Wave D: Review and Wrap-up

- code-review-expert review (pyright/pytest/architecture tests/coverage + spot checks
  of wiki artifact links);
- Two local commits in the wiki repository: `docs: regenerate wiki from sources`,
  `docs: add english translations` (**no push**);
- yate repository commits per `git-commit-message.md` (`feat(tools): add wiki
  generator submodule` etc., one commit per wave);
- Backfill this plan document with real numbers and deviation records.

## 6. Risks and Rollback

| Risk | Mitigation |
|---|---|
| gitee/github rendering differences for subdirectory wiki pages and relative links | Links uniformly use the "page-relative + no .md suffix" dual-compatible form; acceptance includes a local link resolution script |
| Subagent translation interrupted / zero output | Death-detection discipline + only on-disk results count + `--check` re-verification; missing translations do not block tool delivery (logged as leftover) |
| Overwriting the existing `Home.md` placeholder in `yate.wiki` | Content is a single welcome sentence; git history allows rollback; no backup needed before generation |
| Wrong target derivation under worktree | §3.3 uses the origin URL basename; covered by tests |
| Rollback | yate repository: revert the corresponding commits; yate.wiki repository: `git revert`; both at single-commit granularity |

## 7. Flow Diagram

```mermaid
flowchart LR
    A["Source collection<br/>documents/reviews/wikis + docs + manual"] --> B["collect_sources<br/>excludes agents/rules/skills/changelog/non-md"]
    B --> C["zh page rebuild<br/><name>.zh.md"]
    C --> D{"en page resolution"}
    D -->|existing translation, not stale| E[Keep]
    D -->|missing or stale, hook present| F["--translate-cmd translation"]
    D -->|missing, no hook| G[Report missing]
    C --> H["Home / _Sidebar<br/>zh + en bilingual navigation"]
    E --> I["manifest sha256"]
    F --> I
    I --> J["--push: commit + push<br/>origin(gitee) + github"]
    style J fill:#fff3e0,color:#e65100
```

## 8. Execution Record (backfilled at wrap-up)

(To be backfilled: measured numbers per wave, deviation records, commit hashes)
