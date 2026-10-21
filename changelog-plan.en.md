# Bilingual Changelog Auto-Maintenance and Runtime Display Implementation Plan

> **Implementation status**: ✅ Implemented —— 2026-10-05 full review: documentation claims are consistent with code artifacts.

>

> - The generator `tools/changelog/` (model / gitdata / classify / segments / translations / gitee / render / cli + `zh_overrides.json`) has landed; the four artifacts `CHANGELOG.md`, `CHANGELOG.zh.md`, `yate/resources/changelog.en.md`, `yate/resources/changelog.zh.md` have all been committed.

> - `pyproject.toml` now uses `dynamic = ["version"]` (hatchling regex reads `yate/__init__.py`, current version **0.2.4**); `pack/pack.ps1` / `pack/pack.sh` now run `generate --bundle-only` before build and support a skip switch (`-SkipChangelog` / `--skip-changelog`).

> - Runtime: `yate/editor_view/manual.py` has been generalized into `MarkdownDocScreen` (id prefix `doc-*`) + `load_doc_markdown` / `load_changelog_markdown` (returns placeholder text on missing resource, no exception); `yate/app_features/docs.py` provides the module-level `show_changelog(app, lang)`; `yate/cli.py` already has `--changelog [en|zh]` early return; `:changelog` is registered in `yate/commands.py`.

>   **(2026-09-28 review correction)** Originally written as `app_features/commands.py`: that package was **removed** during the layering refactor (`yate/app_features/` directory does not exist, guarded by architecture test `tests/test_architecture.py::test_app_features_package_is_gone`), `:changelog` is now registered in `register_commands()` via `reg("changelog", _changelog, ...)` at `yate/commands.py:269` (forwarded to `Editor.show_changelog`, `yate/editor.py:1423`).

> - CI: `.github/workflows/test.yml` now uses `fetch-depth: 0` and adds `python -m tools.changelog check`; `.workflow/test.yml` adds this gate in sync.

> - Deviations from this document (write-back, updated 2026-09-23): `app_features/docs.py` has been removed, and the doc-screen logic moved to `yate/editor_view/manual.py` (`MarkdownDocScreen`) and `yate/editor.py` (`Editor.show_manual` / `show_changelog` methods). `AppProtocol` is no longer used; concrete `Editor` methods are used instead.

>   `_prev_manual_theme` / `_prev_doc_theme` no longer exist—the doc-screen's temporary theme switch/restore mechanism was removed by `overlay-theme-consistency-plan.md` (now backed by the Textual theme bridge), and `MarkdownDocScreen(app, kind=..., lang=..., title=...)` still keeps the `app` argument (used for pushing the screen and loading resources, no longer holds theme state).

> Based on the Git history of the Gitee repository (`https://gitee.com/jermaine/yate.git`), automatically generate and maintain a **bilingual CHANGELOG** long-term, visible at three entry points:

>

> - Repo root `CHANGELOG.md` / `CHANGELOG.zh.md` (Gitee web browsing);

> - Bundled resources `yate/resources/changelog.en.md` / `changelog.zh.md` (inside wheel / PyInstaller package);

> - Runtime display: CLI `yate --changelog [en|zh]` prints and exits directly; within the TUI, `:changelog [en|zh]` browses via the Markdown doc screen.

>

>   The generation flow is integrated into the `pack/` packaging scripts; **whenever changelog resources are missing in a build, the runtime only shows an "unavailable" notice and never crashes.**

---

## 1. Current State (based on code/repo facts)

| Fact | Evidence |
|------|------|
| Remote repo is on Gitee | `git remote -v` → `https://gitee.com/jermaine/yate.git` |
| Currently **no tags and no CHANGELOG** | `git tag` is empty; no `CHANGELOG*` at repo root |
| Commit messages already follow Conventional Commits style | `feat:` / `fix(scope):` / `refactor:` / `chore:` |
| Version number **duplicated, with drift risk** | ](../../pyproject.toml#L7) and ](../../yate/__init__.py#L11) are both `0.1.0` |
| Bilingual docs are paired by convention | `README.md`/`README.zh.md`; `yate/docs/*.en.md`/`*.zh.md`; `resources/manual.en.md`/`manual.zh.md` |
| A mature Markdown doc screen already exists | ](../../yate/editor_view/manual.py): worker-thread loading, Markdown rendering, in-screen search (~300 lines, **must not be duplicated**) |
| The `:manual zh|en` command pattern | [commands.py:186](yate/app_features/commands.py#L186) `reg("manual", lambda args: app.show_manual(args or "en"), ...)` |
| How the manual is opened | ](../../yate/app.py#L1408) `show_manual(lang)`: temporarily switches to the catppuccin-mocha theme before pushing ManualScreen, restores after closing |
| Resource reading method | `importlib.resources.files("yate.resources")`, currently falls back to `manual.en.md` when missing |
| PyInstaller already packages the whole resources directory | ](../../pack/yate.spec#L59-L63) and yate-onefile.spec both have `(pkg_path("resources"), "yate/resources")`——**new md files need no spec change** |
| wheel also auto-includes resources | per pyproject.toml comment: non-code files under resources are auto-packaged by hatchling |
| Packaging scripts | ](../../pack/pack.ps1) / ](../../pack/pack.sh) choose the interpreter, install build extra, call PyInstaller; pack.bat only passes through ps1 |
| Quality gates | pyright strict zero diagnostics; pytest; CI in `.github/workflows/test.yml`, `.workflow/test.yml` |
| The manual appendix already has a release section placeholder | `manual.zh.md:1196` "Appendix: Release and Bilingual Changelog Maintenance" (needs to be refreshed in sync after implementation) |

---

## 2. Spec Freeze (define the rules first to avoid rework later)

1. **Version-segment boundary**: prefer git tags (`vX.Y.Z`, annotated tags); during transition, fall back to parsing the added line `__version__ = "X.Y.Z"` in `git log -p -- yate/__init__.py`; **a bump commit belongs to the new version**, interval `[bump, next bump)`.

2. **Repeated bump with the same version number**: merge into the same segment, do not split.

3. **Cold start** (currently no tags): all history goes into the current `__version__` (0.1.0), labeled "Initial release / 首个版本".

4. **Unreleased segment**: commits after the last boundary go into the top `[Unreleased]/[未发布]`.

5. **Order**: newest→oldest version; within a version use `--topo-order` (**do not split by date**; author date is shown only), to avoid boundary drift under merge history.

6. **Merge commits** are ignored by default (`--no-merges`); `feat!:` and `BREAKING CHANGE` footers go into the breaking-change group at the top of the version segment.

7. **Bilingual source**: English is auto-generated from the Conventional Commits subject; Chinese comes from the manual override table `tools/changelog/zh_overrides.json` (indexed by short hash); missing translations fall back to English with an inline `[缺中文]` marker.

8. **Generated files must not be hand-edited**: all four artifact file headers declare auto-generation; manual info only goes into the override table.

9. **Zero new dependencies**: standard library only.

10. **Missing resource = degrade gracefully**: when `changelog.*.md` is absent from the build, CLI/TUI only shows a fixed "unavailable" notice, exit code 0, no exception, no crash.

11. **The check gate only validates released segments**: `[Unreleased]/[未发布]` is a moving window whose content may lag arbitrarily—otherwise the commit that generates the artifact itself makes the file "stale", leaving the gate red forever (self-bootstrap regression). The gate only asserts that **released version segments are immutable and complete**; Unreleased is refreshed uniformly by `generate` at release time (see 4.1).

---

## 3. Overall Architecture

```mermaid

flowchart LR

    subgraph Source["事实来源（只读）"]

        G["本地 git 历史<br/>log / tag / log -p"]

        O["zh_overrides.json<br/>人工中文翻译"]

        API["Gitee OpenAPI v5<br/>可选 --online"]

    end

    subgraph Tool["tools/changelog（开发期，不打包）"]

        D[gitdata.py] --> C[classify.py] --> S[segments.py]

        O --> T[translations.py]

        S --> T --> R[render.py]

        GE[gitee.py<br/>链接/可选API] --> R

        API -.可选.-> GE

    end

    R --> W1["CHANGELOG.md / CHANGELOG.zh.md<br/>仓库根（Web 浏览）"]

    R --> W2["yate/resources/changelog.en.md<br/>changelog.zh.md（随包资源）"]

    W2 --> CLI["yate --changelog [en|zh]"]

    W2 --> TUI[":changelog [en|zh] 文档屏"]

    style W2 fill:#c8e6c9,color:#1a5e20

    style CLI fill:#bbdefb,color:#0d47a1

    style TUI fill:#bbdefb,color:#0d47a1

```

Release/packaging chain:

```mermaid

sequenceDiagram

    participant Dev as 开发者

    participant Pack as pack.ps1 / pack.sh

    participant Gen as python -m tools.changelog

    participant PI as PyInstaller

    Dev->>Dev: 日常提交（英文 Conventional Commits）

    Dev->>Gen: zh-commit <hash> "中文摘要"（按需）

    Note over Pack: 打包开始（自动）

    Pack->>Gen: generate（刷新根目录 + resources 四处产物）

    alt git 不可用/生成失败

        Gen-->>Pack: 警告但退出 0；保留 resources 内已提交版本

    end

    Pack->>PI: 按 spec 打包（resources 整目录已自动入包）

    Note over Dev: 正式发布额外动作

    Dev->>Dev: bump __version__ → generate → 提交四个产物 → tag → push

```

---

## 4. Generator Module Design (`tools/changelog/`)

```

tools/

  __init__.py

  changelog/

    __init__.py

    __main__.py

    cli.py            # generate / check / zh-commit

    model.py          # Commit / ReleaseSegment

    gitdata.py        # git CLI 唯一边界（subprocess，UTF-8 显式编码）

    classify.py       # Conventional Commits 解析与分组

    segments.py       # 版本切段（纯函数）

    translations.py   # zh_overrides.json 读写合并

    gitee.py          # remote 解析、commit/compare 链接、可选 API

    render.py         # 双语 Markdown 渲染（根目录版 / 随包版两种文件头）

    zh_overrides.json

```

Key points (implementation detail constraints):

- **gitdata**: `git log --topo-order --no-merges --pretty=format:%H%x1f%h%x1f%ad%x1f%s%x1f%b%x1e --date=short`, under Windows use `subprocess.run(..., encoding="utf-8")` to prevent the GBK codepage; bump is extracted from added lines in `git log -p -- yate/__init__.py`, no manual version points maintained.

- **classify grouping**: feat→Features/新功能; fix→Bug Fixes/问题修复; perf→Performance/性能; refactor→Refactors/重构; docs→Documentation/文档; test→Tests/测试; build/ci/chore→Tooling/构建与工程; others→Other/其他; `chore(release)` and pure version bumps themselves are not listed as entries.

- **gitee**: parse both HTTPS/SSH remotes; generate `{web}/commit/{sha}` and `{web}/compare/vA...vB` links offline; `--online` uses the stdlib urllib (5s timeout) to verify push status, warning on failure without aborting; token is read only from the `GITEE_TOKEN` env var.

- **Dual render targets**:

  - Root version file header: `> Generated by ... do not edit by hand` + cross-links between Chinese and English;

  - Bundled version (resources) file header is changed to be user-facing: `# Changelog`/`# 变更日志` + a line with the generated version and date, **without** the "do not edit" developer wording (files inside the resource package are not editable anyway).

- **CLI**:

  - `generate [--online] [--root-only|--bundle-only] [--check]` (by default writes all four; `--check` writes no files, reusing the released-segment comparison from 4.1);

  - `check`: released-segment gate (algorithm in 4.1); inconsistent → exit 1;

  - `zh-commit <hash> <summary> [details]`: deduplicated write to the override table (`ensure_ascii=False`, keys sorted, indent 2).

### 4.1 `check` Comparison Scope (self-bootstrap regression fix)

**Problem**: the commit that produces the `generate` artifact is not itself in the committed file, so every subsequent ordinary commit makes the freshly rendered `[Unreleased]` differ from disk—a full-text comparison would leave the gate red forever.

**Fix**: split the "freshly rendered result" and the "disk file" into version segments by the `^##` heading, and **validate only released segments with one-way existence + verbatim consistency**:

1. Slice: from each `## [X.Y.Z] …` heading up to before the next `##` is one version segment; the file header before the heading (generated notice / cross-links) is excluded from comparison; the `## [Unreleased]` segment (Chinese `## [未发布]`) is skipped entirely;

2. **Direction: fresh render → disk**. Every released segment in the fresh result must appear verbatim in the corresponding disk file (same named target: root version / bundled version × en/zh, four files), with CRLF→LF and trailing-whitespace normalization applied to each segment before comparison;

3. Extra released segments on disk (e.g. when a shallow clone lacks history) do not cause failure—only check whether "the immutable fresh history has all landed on disk", not the reverse;

4. The Unreleased segment's existence and content are not validated, only an info line is printed (e.g. `unreleased: disk behind by N commits (refreshed uniformly at release)`), exit code 0;

5. **Failure scenarios** (exit code 1, output the target file + version heading):

   - a released segment present in the fresh result is missing on disk (typical: forgot `generate` after a bump commit);

   - content drift within the same version segment (hash, links, grouping hand-edited);

   - a Chinese translation was added later for a released commit but not re-generated (the zh file's released segment changes accordingly, a correct failure);

6. **No `.git` history** (sdist unpack, source archive): history cannot be rendered, print `SKIP: no git history` and exit 0, do not block; CI must check out with full history (step 9 of section 8) to avoid turning the gate into a meaningless SKIP.

Implementation location: slicing and comparison are pure functions in `render.py` (`split_sections()` / `released_sections_diff(on_disk, fresh)`), shared by `check` and `generate --check`, and directly unit-testable with synthetic data.

---

## 5. Single Source of Truth for Version Number

`pyproject.toml`: remove the static `version = "0.1.0"`, change to:

```toml

[project]

dynamic = ["version"]




[tool.hatch.version]

source = "regex"

path = "yate/__init__.py"

regex = '__version__\\s*=\\s*"(?P<version>[^"]+)"'

```

From then on, releases only change `yate/__init__.py` in one place; the wheel version, `--version` output, and changelog segmentation all come from the same source. Verify that `pip install -e .` and the hatchling build pick up the correct version number.

---

## 6. pack Script Integration

**Zero spec-file changes**: both specs already bundle the entire `yate/resources` directory, so new files are auto-included (still verify the in-package path after an actual build).

### 6.1 `pack/pack.ps1`

Insert after selecting the spec and before calling PyInstaller:

```powershell

# Refresh bundled bilingual changelogs (best-effort: a checkout without
# git history keeps the last committed resources/changelog.*.md).

if (-not $SkipChangelog) {

    Write-Host "Refreshing changelogs ..." -ForegroundColor Cyan

    & $pythonExe -m tools.changelog generate --bundle-only

    if ($LASTEXITCODE -ne 0) {

        Write-Host "WARNING: changelog generation failed; continuing with shipped files." -ForegroundColor Yellow

    }

}

```

- Add the parameter `[switch]$SkipChangelog` (pass-through switch, add one line to the help text);

- On generation failure, **warn only, do not block packaging** (consistent with the runtime degrade policy);

- pack.bat passes through `%*`, no change needed; add `--skip-changelog` to the help comment.

### 6.2 `pack/pack.sh`

Add `--skip-changelog` to argument parsing; run symmetrically before PyInstaller:

```bash

if [ "$skip_changelog" -eq 0 ]; then

    echo "Refreshing changelogs ..."

    if ! "$py" -m tools.changelog generate --bundle-only; then

        echo "WARNING: changelog generation failed; continuing with shipped files." >&2

    fi

fi

```

### 6.3 Workspace Pollution Policy

`resources/changelog.*.md` are committed as **release artifacts** (refreshed and committed by generate at formal release), therefore:

- Normal source run / wheel install: always see the log of the most recent release;

- The pre-build auto-refresh only makes the package include entries newer than the last release; if the workspace differs after packaging, the script prints one clear notice, **does not auto-checkout or auto-commit** (whether to commit is a release decision, to avoid the tool messing with git state).

---

## 7. Runtime Display

### 7.1 Resource Access Layer: Generalizing manual.py's Load Functions

Add a generic function in ](../../yate/editor_view/manual.py) (keep `load_manual_markdown` as a thin wrapper, call surface unchanged):

```python

_DOC_LANGS = ("en", "zh")

_UNAVAILABLE = {

    "en": "# Changelog\n\nNo changelog is shipped with this build.",

    "zh": "# 变更日志\n\n此构建未包含变更日志。",

}




def load_doc_markdown(kind: str, lang: str = "en") -> str:

    """Read resources/<kind>.<lang>.md; fall back to en, then to a

    fixed 'unavailable' notice. Never raises for a missing resource."""

    lang = lang.strip().lower()

    if lang not in _DOC_LANGS:

        lang = "en"

    root = files("yate.resources")

    resource = root.joinpath(f"{kind}.{lang}.md")

    if not resource.is_file() and lang != "en":

        resource = root.joinpath(f"{kind}.en.md")

    if not resource.is_file():

        return _UNAVAILABLE[lang]

    return resource.read_text(encoding="utf-8")




def load_manual_markdown(lang: str = "en") -> str:

    return load_doc_markdown("manual", lang)




def load_changelog_markdown(lang: str = "en") -> str:

    return load_doc_markdown("changelog", lang)

```

Note that the existing manual fallback is "fall back to en when language is missing"; the new function adds a placeholder return for the case where **both files are missing** (manual keeps its original behavior: manual is a required resource, and on missing it still relies on the existing `OSError` worker fallback, its semantics unchanged—at implementation time let manual still allow `OSError` to bubble up to the worker's existing try/except; changelog takes the placeholder path).

### 7.2 Doc-Screen Generalization (avoid copying the 300-line search logic)

The view-layer component lives in ](../../yate/editor_view/manual.py) (module name kept to reduce import-surface changes), parameterizing `ManualScreen` into a generic Markdown doc screen. **Keeping the class name `ManualScreen` would be misleading**, therefore:

- Rename to `MarkdownDocScreen`, constructor signature `__init__(self, yate, *, kind: str, lang: str, title: str)`; rename the CSS selector / DOM id / hit class from `manual-*` to `doc-*` together (full mapping below, change all at once, with pyright strict + Textual tests as backstop);

- The worker now calls `load_doc_markdown(kind, lang)`; the loading text is parameterized by title (`f" loading {title}…"`, e.g. `loading changelog…` / `loading manual…`);

- The resource-load functions `load_doc_markdown` / `load_changelog_markdown` also stay in manual.py (view layer reads its own resources, consistent with current layout);

- The two `self.screen` casts inside `_SearchInput` are updated to the new type name accordingly.

**Rename mapping (inside manual.py + test references, mixing old and new is forbidden)**:

| Old name | New name |
|------|------|
| `ManualScreen` (class) | `MarkdownDocScreen` |
| `#manual-box` | `#doc-box` |
| `#manual-search-bar` | `#doc-search-bar` |
| `#manual-search-input` | `#doc-search-input` |
| `#manual-search-status` | `#doc-search-status` |
| `#manual-scroll` | `#doc-scroll` |
| `#manual-loading` | `#doc-loading` |
| `#manual-md` | `#doc-md` |
| `#manual-footer` | `#doc-footer` |
| `.manual-hit` | `.doc-hit` |
| `.manual-hit-current` | `.doc-hit-current` |
| CSS selector prefix `ManualScreen ...` | `MarkdownDocScreen ...` |
| event id check `"manual-search-input"` in `on_input_*` | `"doc-search-input"` |
| `_prev_manual_theme` (app state) | `_prev_doc_theme` |

Unchanged: module file name `editor_view/manual.py` (reduce import-surface changes), `_SearchInput` class name, `_FOOTER_SEARCH/_FOOTER_BROWSE` constants, `.hint` class, `load_manual_markdown` function name (thin wrapper preserved).

**Test sync**: in ](../../tests/test_app_textual.py) the doc-screen cases at lines 998–1246 reference the old name in about 20 places (import, `assertIsInstance(..., ManualScreen)`, all `query_one("#manual-*")`, `query(".manual-hit*")`); replace all of them; the parametrized table at line 1760 `("manual", "ManualScreen")` becomes `("manual", "MarkdownDocScreen")`, and append a line `("changelog", "MarkdownDocScreen")` to cover the new command's overlay-clear behavior.

### 7.3 Feature Wiring Layer: new `yate/app_features/docs.py`

Doc viewing (manual + changelog) is a single application feature, following the established app_features contract (see the functional-collaborator shape of [terminal.py](yate/app_features/terminal.py): module-level functions receive `app`, file header `# pyright: reportPrivateUsage=false`). **Do not build a separate module for changelog**; migrate `show_manual` here too, to avoid two homes for symmetric functionality:

```python

# yate/app_features/docs.py

"""Bundled markdown doc viewer lifecycle: manual + changelog."""




def show_doc(app: "YateApp", *, kind: str, lang: str, title: str) -> None:

    """Push the MarkdownDocScreen, switching theme for the duration."""

    if not app.mounted or isinstance(app.screen, MarkdownDocScreen):

        return

    app._prev_doc_theme = app.theme

    app.theme = "catppuccin-mocha"

    app._push_overlay(

        MarkdownDocScreen(app, kind=kind, lang=lang, title=title),

        callback=lambda _r: _restore_theme(app),

    )




def show_manual(app: "YateApp", lang: str = "en") -> None:

    show_doc(app, kind="manual", lang=lang, title="user manual")




def show_changelog(app: "YateApp", lang: str = "en") -> None:

    show_doc(app, kind="changelog", lang=lang, title="changelog")




def _restore_theme(app: "YateApp") -> None:

    if app._prev_doc_theme is not None:

        app.theme = app._prev_doc_theme

        app._prev_doc_theme = None

```

State ownership follows the terminal.py precedent ("lifecycle flags stay on the app because the key handlers, commands and tests read them directly"): `_prev_manual_theme` is renamed to the generic `_prev_doc_theme`, still declared on YateApp, accessed by docs.py via the private contract.

app.py keeps only the **thin facade** (consistent with the explorer/terminal delegation style, ensuring zero changes to the call surface of commands, keymaps, and the extension API):

```python

def show_manual(self, lang: str = "en") -> None:

    docs.show_manual(self, lang)




def show_changelog(self, lang: str = "en") -> None:

    docs.show_changelog(self, lang)

```

Layering summary:

| Layer | Location | Responsibility |
|----|------|------|
| view component | `editor_view/manual.py` | `MarkdownDocScreen` rendering/search + `load_doc_markdown` resource reading |
| feature wiring | `app_features/docs.py` (new) | screen-push timing, theme switch/restore |
| facade/state | `app.py` | two thin delegate methods + `_prev_doc_theme` |
| command | `app_features/commands.py` | register `:manual` / `:changelog` |

### 7.4 `:changelog` ex command

Register like `:manual` in [commands.py](yate/app_features/commands.py):

```python

reg("changelog", lambda args: app.show_changelog(args or "en"),

    "open the changelog (:changelog zh|en, default en)")

```

The command palette auto-includes it (the existing reg mechanism needs no extra wiring). On missing resource the screen is pushed normally, showing placeholder Markdown, and closes via esc/q as usual.

### 7.5 CLI `--changelog` option

Add a parameter in ](../../yate/cli.py):

```python

parser.add_argument(

    "--changelog",

    nargs="?",

    const="en",

    choices=["en", "zh"],

    default=None,

    metavar="LANG",

    help="print the changelog (en|zh, default en) and exit",

)

```

In `main()`, handle it at the same level as `--version`, **before** config loading and YateApp construction (reads only importlib.resources, zero side effects):

```python

if args.changelog is not None:

    from yate.editor_view.manual import load_changelog_markdown

    print(load_changelog_markdown(args.changelog))

    return 0

```

On missing resource, print a fixed notice (en/zh per chosen language), **exit code 0**, without constructing YateApp or reading yaterc.

### 7.6 What We Will NOT Do

- Do not auto-fetch the latest changelog online (offline-first; you see what's packaged);

- Do not add key bindings (`:changelog` and the command palette are enough; avoid occupying keys);

- `tools/` does not enter the runtime (spec only collects the `yate` package, naturally isolated).

---

## 8. Implementation Steps

1. **Unify the version source**: pyproject uses dynamic version; verify editable install and build.

2. **Generator**: implement `tools/changelog/` per section 4 (gitdata→classify→segments→gitee→translations→render→cli).

3. **Cold-start generation**: run for real in the current repo, produce the four files and manually verify hash links.

4. **pack integration**: modify pack.ps1 / pack.sh (switch, warn without aborting, end-of-run notice).

5. **Resource layer and display layer**:

   - manual.py adds `load_doc_markdown` / `load_changelog_markdown`, generalizes the doc screen into `MarkdownDocScreen` (id changed to `doc-*`);

   - new `app_features/docs.py`: migrate `show_manual` lifecycle logic, add `show_changelog`, share `show_doc`;

   - app.py's `show_manual` becomes a thin delegate, add `show_changelog` thin delegate, rename `_prev_manual_theme` to `_prev_doc_theme`;

   - commands.py registers `:changelog` (`:manual` call surface unchanged).

6. **CLI**: `--changelog` parameter and early-return branch.

7. **Tests** (section 9).

8. **Docs**:

   - refresh `manual.zh.md:1196` / the corresponding `manual.en.md` appendix (pack integration, `:changelog`, `--changelog`, degrade behavior);

   - add `:changelog` / `--changelog` to the manual command reference table and CLI examples;

   - add changelog links and a CLI example line to both README files.

9. **CI**: add the changelog gate to both workflows:

   - `.github/workflows/test.yml`: `actions/checkout@v4` defaults to `fetch-depth: 1` shallow clone, and must be explicitly changed to `with: fetch-depth: 0`, otherwise tag/bump history is missing and check can only SKIP; then add a step `python -m tools.changelog check`;

   - `.workflow/test.yml` (Gitee Go): the pipeline fully clones the repo itself, so just add `python -m tools.changelog check` next to the pytest step.

   The gate only compares released segments (4.1), so daily feat/fix commits will not turn it red.

10. **Translations**: add `zh_overrides.json` for recent core features/fixes; the rest may progressively fill in with `[缺中文]`.

### Release Operation Flow (written into the manual appendix)

```

1. 改 yate/__init__.py: __version__ = "0.2.0"

2. git commit -m "chore(release): v0.2.0"

3. python -m tools.changelog zh-commit <hash> "中文摘要"   # 按需

4. python -m tools.changelog generate --online            # 刷新四个文件

5. git add CHANGELOG.md CHANGELOG.zh.md yate/resources/changelog.*.md \
           tools/changelog/zh_overrides.json

6. git commit -m "docs: changelog for v0.2.0"

7. git tag -a v0.2.0 -m "v0.2.0"; git push --follow-tags

8. pack/pack.ps1（打包时会再次刷新；正式发布应先完成 4-7）

```

---

## 9. Test Plan

New `tests/test_changelog_tool.py` (generator, mostly synthetic data, IO boundaries only stubbed in gitdata):

- classify: various type/scope/`!:`/BREAKING footer/no-prefix categorization; release bump filtering;

- segments: tag boundary, bump fallback, repeated bump merge, cold-start single segment, Unreleased, out-of-order dates don't affect topo segmentation;

- render: bilingual titles/grouping/hash/Gitee links/compare links; missing-translation fallback marker; root version vs bundled version file-header differences;

- gitee.parse_remote: HTTPS/SSH;

- zh-commit: JSON key sorting, no Chinese escaping, deduplication;

- `generate --bundle-only` writes exactly the two resources files, `--root-only` writes exactly the two root files, default writes all four;

- `check` gate (core anti-regression cases, feed `released_sections_diff` directly with synthetic text, then verify end-to-end via `git init` at the CLI layer):

  - **Self-bootstrap scenario (must be green)**: disk released segments match the fresh result, only Unreleased lags due to new commits (more/fewer entries / entire segment missing) → exit 0;

  - **Bump not refreshed (must be red)**: the fresh result has a new version segment absent on disk → exit 1, output contains the missing version heading;

  - **Released segment hand-edited (must be red)**: within the same version segment, hash/links/grouping differ verbatim from the fresh result → exit 1;

  - **Translation added later (must be red)**: a released commit's translation added to the zh override table but not regenerated → zh file comparison fails;

  - **One-way tolerance**: disk has older released segments absent from the fresh result (simulating shallow clone) → exit 0;

  - **Newline normalization**: disk CRLF, fresh LF → exit 0;

  - **No history**: `.git` absent → `check` prints SKIP and exits 0;

  - the four target files report diff locations independently (root/bundled × en/zh);

  - `generate --check` and `check` use the same comparison function, behavior identical;

- git log parser uses fixture strings (including Chinese subject, record separators);

- end-to-end: when git is available, use TemporaryDirectory + `git init` to create commits, otherwise skip.

New runtime cases (can be merged into a new file `tests/test_changelog_view.py` alongside `tests/test_diagnostics.py`, and extend `tests/test_cli.py`):

- `load_changelog_markdown`: returns content when the resources file exists; returns placeholder text (en/zh) **without raising** when missing; `lang="fr"` falls back to en;

- `load_doc_markdown("manual", ...)` behaves identically to the original `load_manual_markdown` (regression protection);

- CLI `--changelog`: patch the resource read, assert output, exit code 0, YateApp not constructed, config not loaded; on missing resource outputs the "unavailable" notice and exits 0;

- `:changelog` registration exists (command-registry assertion, per existing command tests);

- `app_features/docs.py` wiring: `show_changelog`/`show_manual` don't push when not mounted, don't re-push when already on a doc screen (guard logic equivalent to existing `show_manual`; a fake app can assert `_push_overlay` call count and the passed `kind`/`lang`, and that the close callback restores the theme);

- app facade delegation: `YateApp.show_changelog` / `show_manual` call the `docs` module (patch docs functions to assert forwarding, keep the call surface stable);

- doc-screen headless smoke: instantiate `MarkdownDocScreen(kind="changelog")`, on missing resource the `_load` coroutine doesn't raise and content is placeholder (per existing Textual screen test style; if no screen-test scaffold exists, rely on loader-level tests instead, don't build a heavy harness).

```powershell

python -m pytest tests/test_changelog_tool.py tests/test_changelog_view.py tests/test_cli.py -v

python -m pytest tests/ -v

```

---

## 10. Manual Verification Plan

```powershell

# 生成与门禁（自举场景）

python -m tools.changelog generate

git add CHANGELOG.md CHANGELOG.zh.md yate/resources/changelog.*.md

git commit -m "docs: changelog"

# 该提交自身让 Unreleased 滞后，但已发布段未变 → 门禁仍为绿：

python -m tools.changelog check                                 # 退出码 0

python -m tools.changelog generate --check                      # 同上，不写文件



# 发布红线：bump 版本后忘记刷新 → 新已发布段缺失，门禁变红

# （改 yate/__init__.py 的 __version__ 并提交后）

python -m tools.changelog check                                 # 退出码 1，列出缺失版本

python -m tools.changelog generate

python -m tools.changelog check                                 # 恢复 0



# 无 .git 历史（如源码归档目录）

python -m tools.changelog check                                 # SKIP，退出码 0



# CLI 展示

yate --changelog

yate --changelog zh

# 临时移走 resources/changelog.*.md 后：

yate --changelog                         # 打印"未包含变更日志"，退出码 0



# TUI

yate

:changelog

:changelog zh

# 屏内 / 搜索、esc/q 关闭行为与 :manual 一致



# 打包链路

.\pack\pack.ps1

# 构建日志含 "Refreshing changelogs ..."

# 核对 dist\yate\yate\resources\changelog.en.md / changelog.zh.md 存在

.\pack\pack.ps1 -SkipChangelog          # 跳过步骤也能成功

.\pack\pack.ps1 -OneFile

# 包内资源（onefile 解压临时目录）同样可被 --changelog 读到



# wheel

python -m hatchling build

# 检查 wheel 内 yate/resources/changelog.*.md 存在

```

Manual checkpoints: the root CHANGELOG link is clickable on the Gitee web; PowerShell shows no Chinese mojibake; the three missing-resource entry points (CLI, TUI, language fallback) all produce no traceback.

---

## 11. File Change List

| File | Action | Description |
|------|------|------|
| `pyproject.toml` | Modify | version becomes dynamic, regex reads `__init__.py` |
| `tools/__init__.py`, `tools/changelog/` (9 modules + override table) | Add | generator |
| `CHANGELOG.md` / `CHANGELOG.zh.md` | Add | root generated artifacts (committed) |
| `yate/resources/changelog.en.md` / `changelog.zh.md` | Add | bundled generated artifacts (committed, refreshed at pack time) |
| `pack/pack.ps1` / `pack/pack.sh` | Modify | best-effort refresh before build + skip switch |
| `yate/editor_view/manual.py` | Modify | generalize `MarkdownDocScreen` and `load_doc_markdown`; changelog load functions and placeholder text |
| `yate/app_features/docs.py` | Add | doc-view feature wiring: `show_doc`/`show_manual`/`show_changelog`, theme switch/restore |
| `yate/app.py` | Modify | `show_manual`/`show_changelog` thin delegates; rename `_prev_manual_theme` to `_prev_doc_theme` |
| `yate/app_features/commands.py` | Modify | register `:changelog` (`:manual` call surface unchanged) |
| `yate/cli.py` | Modify | `--changelog [en|zh]` early-return branch |
| `tests/test_changelog_tool.py` / `test_changelog_view.py` | Add | generator and runtime display tests |
| `tests/test_cli.py` | Modify | `--changelog` cases (incl. missing-resource degrade) |
| `tests/test_app_textual.py` | Modify | doc-screen cases at lines 998–1246 sync id/class renames (~20 places); line 1760 parametrized table renamed and a `:changelog` line appended |
| `README.md` / `README.zh.md` | Modify | Changelog links and CLI examples |
| `yate/resources/manual.zh.md` / `manual.en.md` | Modify | refresh release appendix; command table/CLI examples add changelog |
| `.github/workflows/test.yml` | Modify | checkout changed to `fetch-depth: 0` + add `changelog check` gate |
| `.workflow/test.yml` | Modify | add `changelog check` gate (Gitee Go full clone) |
| `.trae/documents/changelog-plan.md` | Modify | this document (this update) |

---

## 12. Future Extensible Directions

- Gitee Release integration: the `publish` subcommand auto-creates Releases from version segments (authenticated via `GITEE_TOKEN`);

- `#12` in commit messages auto-expands into a Gitee issue link;

- Add a "changelog resource present / version" line to the `--diag` report, linking with the diagnostics system;

- `generate --emoji` optional icons, plain text by default;

- Attach contributor / commit-count stats to version segments (`git shortlog` data already available).
