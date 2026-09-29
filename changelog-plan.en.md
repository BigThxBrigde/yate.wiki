# Bilingual Changelog Automated Maintenance and Runtime Display Implementation Plan

> **Implementation status (verified 2026-09-22): ✅ Implemented.**
>
> - The generator `tools/changelog/` (model / gitdata / classify / segments /
>   translations / gitee / render / cli + `zh_overrides.json`) is in place; all four
>   artifacts `CHANGELOG.md`, `CHANGELOG.zh.md`, `yate/resources/changelog.en.md`,
>   `yate/resources/changelog.zh.md` have been committed.
> - `pyproject.toml` has been changed to `dynamic = ["version"]` (hatchling regex reads
>   `yate/__init__.py`, current version **0.2.4**); `pack/pack.ps1` / `pack/pack.sh`
>   now run `generate --bundle-only` before building and support a skip switch
>   (`-SkipChangelog` / `--skip-changelog`).
> - Runtime: `yate/editor_view/manual.py` has been generalized into `MarkdownDocScreen`
>   (id prefix `doc-*`) + `load_doc_markdown` / `load_changelog_markdown`
>   (returning placeholder text when a resource is missing, never raising);
>   `yate/app_features/docs.py` provided a module-level `show_changelog(app, lang)`;
>   `yate/cli.py` has an early-return `--changelog [en|zh]`; `:changelog` is registered in
>   `yate/commands.py`.
>   **(Corrected on verification 2026-09-28)** The original text wrote `app_features/commands.py`:
>   that package has been **deleted** in the layering refactor (the `yate/app_features/`
>   directory no longer exists, guarded by the architecture test
>   `tests/test_architecture.py::test_app_features_package_is_gone`);
>   `:changelog` is now registered by `reg("changelog", _changelog, ...)`
>   in `register_commands()` at `yate/commands.py:269`
>   (forwarding to `Editor.show_changelog`, `yate/editor.py:1423`).
> - CI: `.github/workflows/test.yml` now uses `fetch-depth: 0` and has added
>   `python -m tools.changelog check`; `.workflow/test.yml` added the same gate.
> - Differences from this document (written back, updated 2026-09-23): `app_features/docs.py` has been deleted;
>   the doc-screen logic moved to `yate/editor_view/manual.py` (`MarkdownDocScreen`) and
>   `yate/editor.py` (`Editor.show_manual` / `show_changelog` methods).
>   `AppProtocol` is no longer used; concrete `Editor` methods instead.
>   `_prev_manual_theme` / `_prev_doc_theme` no longer exist — the doc screen's temporary
>   theme switch/restore mechanism was removed by `overlay-theme-consistency-plan.md`
>   (replaced by the Textual theme bridge); `MarkdownDocScreen(app, kind=..., lang=..., title=...)`
>   still keeps the `app` argument (used for screen pushing and resource loading, no longer holding theme state).

> Based on the Git history of the Gitee repository (`https://gitee.com/jermaine/yate.git`),
> automatically generate and maintain a **bilingual CHANGELOG** over the long term, visible at three entry points:

- Repository root `CHANGELOG.md` / `CHANGELOG.zh.md` (Gitee web browsing);
- Bundled package resources `yate/resources/changelog.en.md` / `changelog.zh.md`
  (inside the wheel / PyInstaller bundle);
- Runtime display: CLI `yate --changelog [en|zh]` prints and exits directly;
  inside the TUI, `:changelog [en|zh]` browses via a Markdown doc screen.

> The generation flow is integrated into the `pack/` packaging scripts; **whenever a changelog
> resource is missing during any build, the runtime only shows an "unavailable" notice
> and never crashes.**

---

## 1. Current state (based on code/repository facts)

| Fact | Evidence |
|------|------|
| Remote repository is on Gitee | `git remote -v` → `https://gitee.com/jermaine/yate.git` |
| Currently **no tags, no CHANGELOG** | `git tag` empty; no `CHANGELOG*` in the root |
| Commit messages already follow Conventional Commits style | `feat:` / `fix(scope):` / `refactor:` / `chore:` |
| Version number is **written in two places, with drift risk** | [pyproject.toml](pyproject.toml#L7) and [yate/__init__.py](yate/__init__.py#L11) both say `0.1.0` |
| Bilingual doc pairing convention | `README.md`/`README.zh.md`; `yate/docs/*.en.md`/`*.zh.md`; `resources/manual.en.md`/`manual.zh.md` |
| A mature Markdown doc screen already exists | [manual.py](yate/editor_view/manual.py): worker-thread loading, Markdown rendering, in-screen search (~300 lines, **must not be duplicated**) |
| `:manual zh|en` command pattern | [commands.py:186](yate/app_features/commands.py#L186) `reg("manual", lambda args: app.show_manual(args or "en"), ...)` |
| How the manual is opened | [app.py:1408](yate/app.py#L1408) `show_manual(lang)`: temporarily switches to the catppuccin-mocha theme before pushing ManualScreen, restores it on close |
| How resources are read | `importlib.resources.files("yate.resources")`, currently falling back to `manual.en.md` when missing |
| PyInstaller already bundles the whole resources directory | [yate.spec:59-63](pack/yate.spec#L59-L63) and yate-onefile.spec both have `(pkg_path("resources"), "yate/resources")` — **adding new md files requires no spec change** |
| The wheel likewise includes resources automatically | pyproject.toml comment states clearly: non-code files under resources are packaged automatically by hatchling |
| Packaging scripts | [pack.ps1](pack/pack.ps1) / [pack.sh](pack/pack.sh) select the interpreter, install build extras, invoke PyInstaller; pack.bat merely passes through to the ps1 |
| Quality gates | pyright strict with zero diagnostics; pytest; CI in `.github/workflows/test.yml`, `.workflow/test.yml` |
| The manual appendix already has a release section placeholder | `manual.zh.md:1196` "Appendix: Release and bilingual changelog maintenance" (needs to be refreshed in sync after implementation) |

---

## 2. Frozen conventions (decide the rules first to avoid rework later)

1. **Version segment boundaries**: prefer git tags (`vX.Y.Z`, annotated); during the transition
   period, fall back to parsing added lines `__version__ = "X.Y.Z"` from
   `git log -p -- yate/__init__.py`;
   **a bump commit belongs to the new version**, interval `[bump, next bump)`.
2. **Repeated bumps with the same version number**: merge into one segment, do not split.
3. **Cold start** (no tags yet): all history goes into the current `__version__` (0.1.0),
   labeled "Initial release / 首个版本".
4. **Unreleased segment**: commits after the last boundary go into the top `[Unreleased]/[未发布]`.
5. **Ordering**: versions new→old; within a version, `--topo-order`
   (**do not cut segments by date**; author date is display only),
   to avoid boundary drift under merged history.
6. **Merge commits** are ignored by default (`--no-merges`); `feat!:` and `BREAKING CHANGE`
   footers go into the breaking-changes group at the top of the version segment.
7. **Bilingual sources**: English is auto-generated from the Conventional Commits subject;
   Chinese comes from the manual override table `tools/changelog/zh_overrides.json`
   (indexed by short hash); missing translations fall back to English with an inline
   `[缺中文]` marker.
8. **Generated files must not be hand-edited**: all four artifact file headers declare
   auto-generation; manual information only goes into the override table.
9. **Zero new dependencies**: standard library only.
10. **Missing resources degrade gracefully**: when `changelog.*.md` is absent from a build,
    CLI/TUI only shows the fixed "unavailable" notice, exit code 0, no exceptions, no crash.
11. **The check gate only validates released segments**: `[Unreleased]/[未发布]` is a moving window
    whose content may lag arbitrarily — otherwise the commit that generates the artifacts
    itself makes the file "stale" and the gate stays permanently red (bootstrap regression).
    The gate only asserts that **released version segments are immutable and complete**;
    Unreleased is refreshed uniformly by `generate` at release time (see 4.1).

---

## 3. Overall architecture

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

Release/packaging pipeline:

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

## 4. Generator module design (`tools/changelog/`)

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

- **gitdata**: `git log --topo-order --no-merges
  --pretty=format:%H%x1f%h%x1f%ad%x1f%s%x1f%b%x1e --date=short`;
  on Windows use `subprocess.run(..., encoding="utf-8")` to guard against the GBK code page;
  bumps are extracted from added lines in `git log -p -- yate/__init__.py`, no manual version markers maintained.
- **classify grouping**: feat→Features/新功能; fix→Bug Fixes/问题修复;
  perf→Performance/性能; refactor→Refactors/重构; docs→Documentation/文档;
  test→Tests/测试; build/ci/chore→Tooling/构建与工程; everything else→Other/其他;
  `chore(release)` and pure version bumps themselves do not become entries.
- **gitee**: parses both HTTPS/SSH remotes; offline generation of
  `{web}/commit/{sha}` and `{web}/compare/vA...vB` links;
  `--online` uses the standard-library urllib (5s timeout) to verify push status; failure only warns and does not abort;
  the token is read only from the `GITEE_TOKEN` environment variable.
- **Dual render targets**:
  - Root version file header: `> Generated by ... do not edit by hand` +
    cross-links between the two languages;
  - Bundled version (resources) file header is end-user-facing:
    `# Changelog`/`# 变更日志` + one line with the generated version and date, **without**
    developer wording like "do not edit" (files inside a resource bundle are not editable anyway).
- **CLI**:
  - `generate [--online] [--root-only|--bundle-only] [--check]`
    (writes all four locations by default; `--check` writes nothing, reusing the released-segment comparison from 4.1);
  - `check`: released-segment gate (algorithm in 4.1), exit 1 on mismatch;
  - `zh-commit <hash> <summary> [details]`: deduplicated write into the override table
    (`ensure_ascii=False`, sorted keys, indent 2).

### 4.1 `check` comparison semantics (bootstrap-regression fix)

**Problem**: the commit that produced `generate`'s artifacts is not itself present in
the committed files, so every subsequent ordinary commit makes the freshly rendered
`[Unreleased]` inconsistent with disk — a full-text comparison would leave the
gate permanently red.

**Fix**: split both "the fresh render result" and "the on-disk file" into version segments
by `^## ` headings, and **perform one-way existence + verbatim consistency checking only
on released segments**:

1. Slicing: from each `## [X.Y.Z] …` heading up to (but excluding) the next `## ` is one version segment;
   the file header before the first heading (generated notice/cross-links) is not compared;
   the `## [Unreleased]` segment (Chinese `## [未发布]`) is skipped entirely;
2. **Direction: fresh render → disk**. **Every** released segment in the fresh result must appear
   verbatim in the corresponding on-disk file (four same-named targets: root/bundle × en/zh);
   before comparison, each segment is normalized for CRLF→LF and trailing whitespace;
3. Extra released segments on disk (e.g. when a shallow clone lacks history) do not count as failure —
   the check is only "are all fresh immutable-history segments present on disk"; the reverse is not checked;
4. The Unreleased segment's existence and content are not validated; only an info line is printed
   (e.g. `unreleased: 磁盘落后 N 个提交（发布时统一刷新）`), exit code 0;
5. **Failure scenarios** (exit code 1, output names the target file + version heading):
   - Disk is missing a released segment present in the fresh result (typically: forgot to
     `generate` after the bump commit);
   - Content drift in a same-version segment (hash, links, grouping hand-edited);
   - A Chinese translation was retroactively added for a released commit without re-running generate
     (the zh file's released segment changed accordingly — this is a correct failure);
6. **No `.git` history** (unpacked sdist, source archive): history cannot be rendered; print
   `SKIP: no git history` and exit 0 without blocking; CI must check out the full history
   (Section 8, step 9), to prevent shallow clones from turning the gate into a meaningless SKIP.

Implementation location: slicing and comparison are pure functions inside `render.py`
(`split_sections()` / `released_sections_diff(on_disk, fresh)`),
shared by `check` and `generate --check`; synthetic data can be unit-tested directly.

---

## 5. Single source of truth for the version number

Remove the static `version = "0.1.0"` from `pyproject.toml` and replace with:

```toml
[project]
dynamic = ["version"]

[tool.hatch.version]
source = "regex"
path = "yate/__init__.py"
regex = '__version__\\s*=\\s*"(?P<version>[^"]+)"'
```

From then on, a release only touches one place, `yate/__init__.py`; the wheel version,
`--version` output, and changelog segmenting all share the same source. Verify that
`pip install -e .` and hatchling builds pick up the correct version.

---

## 6. pack script integration

**Zero spec-file changes**: both specs already bundle the entire `yate/resources`
directory, so new files ship automatically (during implementation, still verify the
in-bundle paths after an actual build).

### 6.1 `pack/pack.ps1`

Insert after the spec selection and before invoking PyInstaller:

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

- New parameter `[switch]$SkipChangelog` (pass-through switch, plus one help-text line);
- Generation failure **only warns, never blocks packaging** (consistent with the runtime degradation policy);
- pack.bat passes through `%*` and needs no change; its help comment gains `--skip-changelog`.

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

### 6.3 Workspace pollution policy

`resources/changelog.*.md` is **committed as a release artifact** (refreshed and committed
by generate at each formal release), therefore:

- Running from normal source / a wheel install: always shows the log from the most recent release;
- The pre-package auto-refresh only ensures the bundle contains entries newer than the last release;
  after packaging, if the workspace shows a diff, the script prints one explicit notice and
  **neither auto-checkouts nor auto-commits**
  (whether to commit is a release decision; avoid the tool touching git state on its own).

---

## 7. Runtime display

### 7.1 Resource access layer: generalize manual.py's loading functions

Add generic functions to [manual.py](yate/editor_view/manual.py)
(keeping `load_manual_markdown` as a thin wrapper so the call surface stays intact):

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

Note that the existing manual fallback is "fall back to en when the language is missing"; the
new function adds a placeholder return for the case where **both files are missing** (the manual keeps
its original behavior: the manual is a mandatory resource, so when missing it still relies on
the existing `OSError` worker fallback without changing its semantics — during implementation let
the manual continue to allow OSError to bubble up to the worker's existing try/except;
changelog takes the placeholder path).

### 7.2 Doc screen generalization (avoid duplicating the 300-line search logic)

The view-layer component lives in [manual.py](yate/editor_view/manual.py)
(module name kept to minimize import surface changes); parameterize `ManualScreen`
into a generic Markdown doc screen; **keeping the class name `ManualScreen` would be
misleading**, therefore:

- Rename it to `MarkdownDocScreen` with the constructor signature
  `__init__(self, yate, *, kind: str, lang: str, title: str)`;
  rename the CSS selectors / DOM ids / hit classes from `manual-*` to `doc-*` as well
  (full mapping below; do it in one pass, with pyright strict + Textual tests as the safety net);
- The worker switches to calling `load_doc_markdown(kind, lang)`; the loading text is
  parameterized by title (`f" loading {title}…"`, e.g. `loading changelog…` /
  `loading manual…`);
- The resource-loading functions `load_doc_markdown` / `load_changelog_markdown` also stay in
  manual.py (the view layer reads its own resources, consistent with the current layout);
- The two casts of `self.screen` inside `_SearchInput` are updated to the new type name in sync.

**Rename mapping (inside manual.py + test references; old and new names must never be mixed)**:

| Old name | New name |
|------|------|
| `ManualScreen`（类） | `MarkdownDocScreen` |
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
| `on_input_*` event id check `"manual-search-input"` | `"doc-search-input"` |
| `_prev_manual_theme`（app 状态） | `_prev_doc_theme` |

Unchanged: the module file name `editor_view/manual.py` (minimizes import surface changes),
the `_SearchInput` class name, the `_FOOTER_SEARCH/_FOOTER_BROWSE` constants,
the `.hint` class, and the `load_manual_markdown` function name (thin wrapper kept).

**Test sync**: the doc-screen cases at lines 998–1246 of
[test_app_textual.py](tests/test_app_textual.py) reference the old names in about 20 places (imports,
`assertIsInstance(..., ManualScreen)`, all `query_one("#manual-*")`,
`query(".manual-hit*")`); replace them all; the parametrized table at line 1760
`("manual", "ManualScreen")` becomes `("manual", "MarkdownDocScreen")`,
and append a row `("changelog", "MarkdownDocScreen")` to cover the new command's
overlay-clear message behavior.

### 7.3 Feature wiring layer: add `yate/app_features/docs.py`

Doc viewing (manual + changelog) is a single application feature; follow the established
app_features contract (modeled on [terminal.py](yate/app_features/terminal.py)'s
functional-collaborator shape: module-level functions taking `app`, with file header
`# pyright: reportPrivateUsage=false`); **do not create a separate module for changelog**;
migrate `show_manual` in as well, to avoid housing symmetric features in two places:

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

State ownership follows the terminal.py precedent ("lifecycle flags stay on the app because
the key handlers, commands and tests read them directly"):
`_prev_manual_theme` is renamed to the generic `_prev_doc_theme`, still declared on
YateApp, accessed by docs.py under the private contract.

app.py keeps only a **thin facade** (delegation consistent with explorer/terminal,
guaranteeing zero call-surface changes for commands, keymaps, and the extension API):

```python
def show_manual(self, lang: str = "en") -> None:
    docs.show_manual(self, lang)

def show_changelog(self, lang: str = "en") -> None:
    docs.show_changelog(self, lang)
```

Layer placement overview:

| Layer | Location | Responsibility |
|----|------|------|
| View component | `editor_view/manual.py` | `MarkdownDocScreen` rendering/search + `load_doc_markdown` resource reading |
| Feature wiring | `app_features/docs.py`（新增） | Screen-push timing, theme switch/restore |
| Facade/state | `app.py` | Two thin delegate methods + `_prev_doc_theme` |
| Commands | `app_features/commands.py` | Register `:manual` / `:changelog` |

### 7.4 The `:changelog` ex command

In [commands.py](yate/app_features/commands.py), register it in the mold of `:manual`:

```python
reg("changelog", lambda args: app.show_changelog(args or "en"),
    "open the changelog (:changelog zh|en, default en)")
```

It is picked up automatically by the command palette (the existing reg mechanism needs no extra
wiring). When the resource is missing the screen still pushes normally, showing placeholder
Markdown; esc/q closes as usual.

### 7.5 CLI `--changelog` option

Add an argument in [cli.py](yate/cli.py):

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

In `main()`, handle it at the same tier as `--version`, **before** config loading and YateApp
construction (it only reads importlib.resources, with zero side effects):

```python
if args.changelog is not None:
    from yate.editor_view.manual import load_changelog_markdown
    print(load_changelog_markdown(args.changelog))
    return 0
```

When the resource is missing, print the fixed notice (en/zh per the selected language),
**exit code 0**, without constructing YateApp or reading yaterc.

### 7.6 What we will not do

- No automatic online fetching of the latest changelog (offline first; what is packaged is what you see);
- No new keybindings (`:changelog` and the command palette suffice, to avoid consuming key slots);
- `tools/` does not enter the runtime (the spec only collects the `yate` package, a natural isolation).

---

## 8. Implementation steps

1. **Unify the version source**: change pyproject to dynamic version, verify editable installs and builds.
2. **Generator**: implement `tools/changelog/` per Section 4 (gitdata→classify→
   segments→gitee→translations→render→cli).
3. **Cold-start generation**: run it for real in the current repository, produce the four files, and
   manually verify the hash links.
4. **pack integration**: modify pack.ps1 / pack.sh (switch, warn-without-abort, completion notice).
5. **Resource layer and display layer**:
   - Add `load_doc_markdown` / `load_changelog_markdown` to manual.py,
     and generalize the doc screen into `MarkdownDocScreen` (ids become `doc-*`);
   - Add `app_features/docs.py`: migrate the `show_manual` lifecycle logic in,
     add `show_changelog`, sharing `show_doc`;
   - Make app.py's `show_manual` a thin delegate, add a `show_changelog` thin delegate,
     and rename `_prev_manual_theme` to `_prev_doc_theme`;
   - Register `:changelog` in commands.py (the `:manual` call surface is unchanged).
6. **CLI**: the `--changelog` argument and the early-return branch.
7. **Tests** (Section 9).
8. **Docs**:
   - Refresh the corresponding appendix in `manual.zh.md:1196` / `manual.en.md` (pack integration,
     `:changelog`, `--changelog`, degradation behavior);
   - Add `:changelog` / `--changelog` to the manual's command reference table and CLI examples;
   - Add a changelog link and a one-line CLI example to both READMEs.
9. **CI**: add the changelog gate to both workflows:
   - `.github/workflows/test.yml`: `actions/checkout@v4` defaults to
     `fetch-depth: 1` shallow clones; it must be explicitly changed to `with: fetch-depth: 0`,
     otherwise tag/bump history is missing and check can only SKIP; then add a step
     `python -m tools.changelog check`;
   - `.workflow/test.yml` (Gitee Go): the pipeline itself clones the repository fully; simply add
     `python -m tools.changelog check` next to the pytest step.
   The gate only compares released segments (4.1); ordinary feat/fix commits will not turn it red.
10. **Translation**: fill `zh_overrides.json` for recent core feature/fix commits; the rest may be
    progressively completed with `[缺中文]` markers.

### Release operation flow (to be written into the manual appendix)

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

## 9. Test plan

Add `tests/test_changelog_tool.py` (generator; mostly synthetic data; IO boundaries stubbed only in
gitdata):

- classify: classification of each type/scope/`!:`/BREAKING footer/no-prefix; release
  bump filtering;
- segments: tag boundaries, bump fallback, repeated-bump merging, cold-start single segment,
  Unreleased, out-of-order dates not affecting topo segmenting;
- render: bilingual headings/groupings/hashes/Gitee links/compare links; missing-translation
  fallback markers; file-header differences between the root version and the bundled version;
- gitee.parse_remote: HTTPS/SSH;
- zh-commit: JSON key sorting, unescaped Chinese, dedup;
- `generate --bundle-only` writes exactly the two resources locations, `--root-only` writes exactly
  the two root locations, default writes all four;
- `check` gate (the core anti-regression cases; feed `released_sections_diff` synthetic text
  directly, and verify the CLI layer end-to-end with `git init`):
  - **Bootstrap scenario (must be green)**: the disk's released segments match the fresh result, with only
    Unreleased lagging due to new commits (more/fewer entries, or the whole segment missing) → exit 0;
  - **Bump without refresh (must be red)**: the fresh result contains a new version segment the disk
    lacks → exit 1, output includes the missing version heading;
  - **Released segment hand-edited (must be red)**: within a same-version segment, hashes/links/groupings
    differ verbatim from the fresh result → exit 1;
  - **Retroactive translation (must be red)**: the zh override table gains a translation for a released
    commit without regenerating → the zh file comparison fails;
  - **One-way tolerance**: the disk contains an older released segment absent from the fresh result
    (simulating a shallow clone) → exit 0;
  - **Line-ending normalization**: disk CRLF, fresh LF → exit 0;
  - **No history**: when `.git` is absent, `check` prints SKIP and exits 0;
  - The four target files report diff positions independently (root/bundle × en/zh);
  - `generate --check` and `check` use the same comparison function and behave identically;
- The git log parser uses fixture strings (including Chinese subjects and record separators);
- End-to-end: when git is available, create commits in a TemporaryDirectory with `git init`; otherwise skip.

Add runtime test cases (they may go into a new file `tests/test_changelog_view.py` alongside
`tests/test_diagnostics.py`, plus extensions to `tests/test_cli.py`):

- `load_changelog_markdown`: returns content when the resources file exists; returns the
  placeholder text (en/zh) when the file is missing, **without raising**; `lang="fr"` falls back to en;
- `load_doc_markdown("manual", ...)` behaves identically to the original `load_manual_markdown`
  (regression protection);
- CLI `--changelog`: patch resource reading, assert output, exit code 0,
  YateApp not constructed, config not loaded; when the resource is missing, the "unavailable" notice is
  printed with exit code 0;
- `:changelog` registration exists (command registry assertion, modeled on existing command tests);
- `app_features/docs.py` wiring: `show_changelog`/`show_manual` do not push when not
  mounted, and do not double-push when the current screen is already a doc screen (the guard logic is
  equivalent to the current `show_manual`; a fake app can assert the `_push_overlay` call count and
  the passed `kind`/`lang`, with the close callback restoring the theme);
- App facade delegation: `YateApp.show_changelog` / `show_manual` call the
  `docs` module (patch the docs functions and assert forwarding, keeping the call surface stable);
- Doc screen headless smoke test: instantiate `MarkdownDocScreen(kind="changelog")`;
  when the resource is missing, the `_load` coroutine does not raise and the content is the placeholder
  (modeled on the existing Textual screen test style; if no screen-test infrastructure exists, rely on
  the loading-function-level tests and do not build a heavy new harness).

```powershell
python -m pytest tests/test_changelog_tool.py tests/test_changelog_view.py tests/test_cli.py -v
python -m pytest tests/ -v
```

---

## 10. Manual verification plan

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
::changelog
::changelog zh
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

Manual checkpoints: the root CHANGELOG links are clickable on the Gitee web UI; PowerShell shows
Chinese without mojibake; all three entry points handle a missing resource (CLI, TUI, language
fallback) without any traceback.

---

## 11. File change list

| File | Action | Notes |
|------|------|------|
| `pyproject.toml` | Modify | Version becomes dynamic, regex reads `__init__.py` |
| `tools/__init__.py`、`tools/changelog/`（9 模块 + 覆盖表） | Add | Generator |
| `CHANGELOG.md` / `CHANGELOG.zh.md` | Add | Root-generated artifacts (committed) |
| `yate/resources/changelog.en.md` / `changelog.zh.md` | Add | Bundled artifacts (committed, refreshed at pack time) |
| `pack/pack.ps1` / `pack/pack.sh` | Modify | Best-effort pre-build refresh + skip switch |
| `yate/editor_view/manual.py` | Modify | Generalize `MarkdownDocScreen` and `load_doc_markdown`; changelog loading functions and placeholder text |
| `yate/app_features/docs.py` | Add | Doc-viewing feature wiring: `show_doc`/`show_manual`/`show_changelog`, theme switch/restore |
| `yate/app.py` | Modify | `show_manual`/`show_changelog` thin delegates; `_prev_manual_theme` renamed `_prev_doc_theme` |
| `yate/app_features/commands.py` | Modify | Register `:changelog` (`:manual` call surface unchanged) |
| `yate/cli.py` | Modify | `--changelog [en|zh]` early-return branch |
| `tests/test_changelog_tool.py` / `test_changelog_view.py` | Add | Generator and runtime display tests |
| `tests/test_cli.py` | Modify | `--changelog` cases (including missing-resource degradation) |
| `tests/test_app_textual.py` | Modify | Doc-screen cases at lines 998–1246 synced with id/class renames (~20 places); parametrized table at line 1760 renamed plus a new `:changelog` row |
| `README.md` / `README.zh.md` | Modify | Changelog link and CLI example |
| `yate/resources/manual.zh.md` / `manual.en.md` | Modify | Refresh the release appendix; command table/CLI examples gain changelog |
| `.github/workflows/test.yml` | Modify | checkout changed to `fetch-depth: 0` + `changelog check` gate added |
| `.workflow/test.yml` | Modify | `changelog check` gate added (Gitee Go full clone) |
| `.trae/documents/changelog-plan.md` | Modify | This document (this update) |

---

## 12. Future extension directions

- Gitee Release integration: a `publish` subcommand creates Releases automatically from version
  segments (authenticated via `GITEE_TOKEN`);
- Expand `#12` in commit messages into Gitee issue links automatically;
- The `--diag` report gains a line stating "whether the changelog resource exists/its version",
  linked to the diagnostics system;
- `generate --emoji` for optional icons, plain text by default;
- Contributor/commit-count statistics appended to version segments (`git shortlog` data already exists).
