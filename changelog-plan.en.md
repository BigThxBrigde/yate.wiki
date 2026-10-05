# Implementation Plan for Bilingual Changelog Auto-Maintenance and Runtime Display


> **Implementation status**: ✅ Implemented — full verification on 2026-10-05: the document's self-description is consistent with the code artifacts.

>

> - The generator `tools/changelog/` (model / gitdata / classify / segments /
>   translations / gitee / render / cli + `zh_overrides.json`) has landed; the four
>   artifacts `CHANGELOG.md`, `CHANGELOG.zh.md`, `yate/resources/changelog.en.md`,
>   `yate/resources/changelog.zh.md` have all been committed.
>
> - `pyproject.toml` now uses `dynamic = ["version"]` (hatchling regex reads
>   `yate/__init__.py`, current version **0.2.4**); `pack/pack.ps1` / `pack/pack.sh`
>   run `generate --bundle-only` before building and support a skip switch
>   (`-SkipChangelog` / `--skip-changelog`).
>
> - Runtime: `yate/editor_view/manual.py` has been generalized into `MarkdownDocScreen`
>   (id prefix `doc-*`) + `load_doc_markdown` / `load_changelog_markdown`
>   (returns placeholder text when a resource is missing, does not raise); `yate/app_features/docs.py`
>   provides the module-level `show_changelog(app, lang)`; `yate/cli.py` already has
>   an early-return `--changelog [en|zh]`; `:changelog` is registered in `yate/commands.py`.
>
>   **(verification correction on 2026-09-28)** The original text said `app_features/commands.py`:
>   that package was **deleted** during the layering refactor (`yate/app_features/` does
>   not exist; guarded by the architecture test
>   `tests/test_architecture.py::test_app_features_package_is_gone`),
>   and `:changelog` is now registered by `yate/commands.py:269`'s
>   `reg("changelog", _changelog, ...)` inside `register_commands()` (forwarding to
>   `Editor.show_changelog`, `yate/editor.py:1423`).
>
> - CI: `.github/workflows/test.yml` now uses `fetch-depth: 0` and adds
>   `python -m tools.changelog check`; `.workflow/test.yml` adds the same gate in sync.
>
> - Differences from this document (write-back, updated 2026-09-23): `app_features/docs.py`
>   has been removed; the doc-screen logic moved to `yate/editor_view/manual.py`
>   (`MarkdownDocScreen`) and `yate/editor.py` (`Editor.show_manual` / `show_changelog` methods).
>   `AppProtocol` is no longer used and replaced by concrete `Editor` methods.
>   `_prev_manual_theme` / `_prev_doc_theme` no longer exist — the doc screen's temporary
>   theme switch/restore mechanism was removed by `overlay-theme-consistency-plan.md`
>   (now backed by the Textual theme bridge), and `MarkdownDocScreen(app, kind=..., lang=..., title=...)`
>   still keeps the `app` argument (for pushing the screen and loading resources, no longer holds theme state).



> Based on the Git history of the Gitee repository (`https://gitee.com/jermaine/yate.git`),
> automatically generate and maintain a **bilingual CHANGELOG** long-term, visible at three entry points:
>
> - Repo root `CHANGELOG.md` / `CHANGELOG.zh.md` (for browsing on Gitee Web);
>
> - Bundled resources `yate/resources/changelog.en.md` / `changelog.zh.md`
>   (inside the wheel / PyInstaller package);
>
> - Runtime display: CLI `yate --changelog [en|zh]` prints and exits directly;
>   inside the TUI, `:changelog [en|zh]` browses via the Markdown document screen.
>
> The generation flow is integrated into the `pack/` build scripts; **whenever the
> changelog resource is missing from a build, the runtime only shows an "unavailable"
> notice and never crashes.**



---

## 1. Current State (based on code/repo facts)


| Fact | Evidence |
|------|------|
| Remote repo is on Gitee | `git remote -v` → `https://gitee.com/jermaine/yate.git` |
| Currently **no tags, no CHANGELOG** | `git tag` is empty; no `CHANGELOG*` at root |
| Commit messages already follow Conventional Commits | `feat:` / `fix(scope):` / `refactor:` / `chore:` |
| Version number is **duplicated, with drift risk** | ](../../pyproject.toml#L7) and ](../../yate/__init__.py#L11) both `0.1.0` |
| Bilingual docs come in pairs | `README.md`/`README.zh.md`; `yate/docs/*.en.md`/`*.zh.md`; `resources/manual.en.md`/`manual.zh.md` |
| A mature Markdown doc screen already exists | ](../../yate/editor_view/manual.py): worker-thread loading, Markdown rendering, in-screen search (~300 lines, **must not be duplicated**) |
| `:manual zh|en` command paradigm | [commands.py:186](yate/app_features/commands.py#L186) `reg("manual", lambda args: app.show_manual(args or "en"), ...)` |
| Manual open method | ](../../yate/app.py#L1408) `show_manual(lang)`: temporarily switch to catppuccin-mocha theme before pushing ManualScreen, restore after closing |
| Resource read method | `importlib.resources.files("yate.resources")`, currently falls back to `manual.en.md` when missing |
| PyInstaller already bundles resources as a whole dir | ](../../pack/yate.spec#L59-L63) and yate-onefile.spec both have `(pkg_path("resources"), "yate/resources")` — **no spec change needed for new md files** |
| wheel also auto-includes resources | pyproject.toml comment is explicit: non-code files under resources are auto-packaged by hatchling |
| Build scripts | ](../../pack/pack.ps1) / ](../../pack/pack.sh) pick the interpreter, install the build extra, invoke PyInstaller; pack.bat only passes through to ps1 |
| Quality gates | pyright strict with zero diagnostics; pytest; CI in `.github/workflows/test.yml`, `.workflow/test.yml` |
| Manual appendix already has a release section placeholder | `manual.zh.md:1196` "Appendix: Release and Bilingual Changelog Maintenance" (needs a sync refresh after implementation) |



---

## 2. Frozen Conventions (define the rules first to avoid rework)


1. **Version-segment boundaries**: prefer git tags (`vX.Y.Z`, annotated tags); during the transition fall back to parsing `git log -p -- yate/__init__.py` for newly added lines `__version__ = "X.Y.Z"`; a **bump commit belongs to the new version**, interval `[bump, next bump)`.
2. **Repeated bump with same version**: merge into the same segment, do not split.
3. **Cold start** (no tags currently): all history goes into the current `__version__` (0.1.0), labeled "Initial release / 首个版本".
4. **Unreleased segment**: commits after the last boundary go into the top `[Unreleased]/[未发布]`.
5. **Order**: version newest→oldest; within a version use `--topo-order` (**do not sort segments by date**, author date is display-only), to avoid boundary drift under merge history.
6. **Merge commits** are ignored by default (`--no-merges`); `feat!:` and `BREAKING CHANGE` footers go into the breaking-changes group at the top of the version segment.
7. **Bilingual source**: English is auto-generated from the Conventional Commits subject; Chinese comes from the manual override table `tools/changelog/zh_overrides.json` (indexed by short hash); when a translation is missing, fall back to English and add an inline `[缺中文]` marker.
8. **Generated files must not be hand-edited**: the headers of all four artifact files declare they are auto-generated; human info only goes into the override table.
9. **Zero new dependencies**: standard library only.
10. **Resource-missing means degrade**: when `changelog.*.md` is absent from the build, the CLI/TUI only shows a fixed "unavailable" notice, exit code 0, no exception, no crash.
11. **check gate only validates released segments**: `[Unreleased]/[未发布]` is a moving window whose content may lag arbitrarily — otherwise the commit that generates the artifact would itself make the file "stale" and the gate would be permanently red (a bootstrap regression). The gate only asserts that **released version segments are immutable and complete**; Unreleased is refreshed uniformly by `generate` at release time (see 4.1).



---

## 3. Overall Architecture


```mermaid

flowchart LR

    subgraph Source["Fact sources (read-only)"]

        G["local git history<br/>log / tag / log -p"]

        O["zh_overrides.json<br/>manual Chinese translation"]

        API["Gitee OpenAPI v5<br/>optional --online"]

    end

    subgraph Tool["tools/changelog (dev-time, not packaged)"]

        D[gitdata.py] --> C[classify.py] --> S[segments.py]

        O --> T[translations.py]

        S --> T --> R[render.py]

        GE[gitee.py<br/>links/optional API] --> R

        API -.optional.-> GE

    end

    R --> W1["CHANGELOG.md / CHANGELOG.zh.md<br/>repo root (Web browsing)"]

    R --> W2["yate/resources/changelog.en.md<br/>changelog.zh.md (bundled resource)"]

    W2 --> CLI["yate --changelog [en|zh]"]

    W2 --> TUI[":changelog [en|zh] document screen"]

    style W2 fill:#c8e6c9,color:#1a5e20

    style CLI fill:#bbdefb,color:#0d47a1

    style TUI fill:#bbdefb,color:#0d47a1

```



Release/packaging chain:


```mermaid

sequenceDiagram

    participant Dev as Developer

    participant Pack as pack.ps1 / pack.sh

    participant Gen as python -m tools.changelog

    participant PI as PyInstaller

    Dev->>Dev: daily commits (English Conventional Commits)

    Dev->>Gen: zh-commit <hash> "Chinese summary" (as needed)

    Note over Pack: build starts (automatic)

    Pack->>Gen: generate (refresh root dir + resources four artifacts)

    alt git unavailable / generation fails

        Gen-->>Pack: warn but exit 0; keep committed version inside resources

    end

    Pack->>PI: package per spec (resources whole dir already auto-included)

    Note over Dev: extra actions for formal release

    Dev->>Dev: bump __version__ → generate → commit four artifacts → tag → push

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

    gitdata.py        # git CLI sole boundary (subprocess, explicit UTF-8 encoding)

    classify.py       # Conventional Commits parsing and grouping

    segments.py       # version segmentation (pure functions)

    translations.py   # zh_overrides.json read/write merge

    gitee.py          # remote parsing, commit/compare links, optional API

    render.py         # bilingual Markdown rendering (root version / bundled version, two headers)

    zh_overrides.json

```



Key points (implementation detail constraints):



- **gitdata**: `git log --topo-order --no-merges
  --pretty=format:%H%x1f%h%x1f%ad%x1f%s%x1f%b%x1e --date=short`,
  on Windows use `subprocess.run(..., encoding="utf-8")` to prevent the GBK code page;
  bump is extracted from new lines of `git log -p -- yate/__init__.py`, no manual version points maintained.

- **classify grouping**: feat→Features/新功能; fix→Bug Fixes/问题修复;
  perf→Performance/性能; refactor→Refactors/重构; docs→Documentation/文档;
  test→Tests/测试; build/ci/chore→Tooling/构建与工程; rest→Other/其他;
  `chore(release)` and pure version bumps themselves are not listed as entries.

- **gitee**: parse both HTTPS/SSH remotes; offline generation of
  `{web}/commit/{sha}` and `{web}/compare/vA...vB` links;
  `--online` uses stdlib urllib (5s timeout) to verify push status, failure warns only, does not abort;
  token is read only from the `GITEE_TOKEN` environment variable.

- **Dual rendering targets**:
  - Root version header: `> Generated by ... do not edit by hand` +
    mutual zh/en links;
  - Bundled version (resources) header is changed to target end users:
    `# Changelog`/`# 变更日志` + a line with generated version and date, **without**
    the "do not edit" dev wording (files inside the resource package are not editable anyway).

- **CLI**:
  - `generate [--online] [--root-only|--bundle-only] [--check]`
    (default writes all four; `--check` writes no files, reuses the released-segment comparison from 4.1);
  - `check`: released-segment gate (algorithm in 4.1), inconsistent → exit 1;
  - `zh-commit <hash> <summary> [details]`: dedup write into the override table
    (`ensure_ascii=False`, keys sorted, indent 2).



### 4.1 `check` Comparison Criteria (bootstrap regression fix)



**Problem**: the commit that generates the artifacts is itself not in the committed files, so every subsequent ordinary commit would make the freshly rendered `[Unreleased]` inconsistent with disk — a full-text comparison would keep the gate red forever.



**Fix**: split both the "fresh rendered result" and the "disk file" into version segments by `^## ` headings, and **validate only the released segments with one-way existence + verbatim consistency**:



1. Slice: from each `## [X.Y.Z] …` heading up to before the next `## ` is one version segment;
   the file header before the heading (generated note / mutual links) is excluded from comparison;
   the `## [Unreleased]` (Chinese `## [未发布]`) segment is skipped entirely;
2. **Direction: fresh rendered → disk**. **Every** released segment in the fresh result must appear verbatim in the corresponding disk file (same-name target: root × bundled × en/zh, four files),
   with CRLF→LF and trailing-whitespace normalization applied to each segment before comparison;
3. Extra released segments on disk (e.g. when a shallow clone lacks history) do not fail — we only check that "the immutable fresh history has all been persisted", not the reverse;
4. The Unreleased segment's existence and content are not validated, only an info line is printed
   (e.g. `unreleased: disk lags N commits (refreshed uniformly at release)`), exit code 0;
5. **Failure scenarios** (exit code 1, output target file + version heading):
   - disk is missing a released segment present in the fresh result (typical: forgot `generate` after a bump commit);
   - same-segment content drift (hash, link, or grouping hand-edited);
   - a Chinese translation was added for an already-released commit but `generate` was not re-run (the zh file's released segment thus changes — a correct failure);
6. **No `.git` history** (sdist unpack, source archive): cannot render history, print
   `SKIP: no git history` and exit 0, no blocking; CI must check out with full history
   (step 9 of section 8) to avoid turning the gate into a meaningless SKIP via shallow clone.



Implementation location: slicing and comparison are pure functions in `render.py`
(`split_sections()` / `released_sections_diff(on_disk, fresh)`),
shared by `check` and `generate --check`, directly unit-testable with synthetic data.



---

## 5. Single Source of Truth for Version Number


`pyproject.toml` removes the static `version = "0.1.0"` and changes to:


```toml

[project]

dynamic = ["version"]



[tool.hatch.version]

source = "regex"

path = "yate/__init__.py"

regex = '__version__\\s*=\\s*"(?P<version>[^"]+)"'

```



After this, a release only edits `yate/__init__.py` in one place; the wheel version, the `--version` output,
and changelog segmentation all come from the same source. Must verify `pip install -e .` and the hatchling build pick up the correct version.



---

## 6. pack Script Integration


**Zero spec-file changes**: both specs already bundle the entire `yate/resources` directory into the
bundle, so new files are auto-packaged (still verify the in-package path after an actual build when implementing).



### 6.1 `pack/pack.ps1`


Insert after the spec is selected and before PyInstaller is invoked:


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



- Add parameter `[switch]$SkipChangelog` (pass-through switch, add one help-text line);
- Generation failure **warns only, does not block the build** (consistent with the runtime degrade policy);
- pack.bat passes through `%*`, no change needed, help comment adds `--skip-changelog`.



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


`resources/changelog.*.md` are committed as **release artifacts** (refreshed and committed by generate at formal release time), therefore:



- Ordinary source run / wheel install: always sees the most recent release's log;
- The pre-build auto-refresh only lets the package contain entries newer than the last release; if the workspace shows a diff after the build, the script prints one clear prompt, **does not auto-checkout, does not auto-commit**
  (whether to commit is a release decision, to avoid the tool mutating git state on its own).



---

## 7. Runtime Display


### 7.1 Resource Access Layer: generalize manual.py's loading function


](../../yate/editor_view/manual.py) gets new
generic functions (keep `load_manual_markdown` as a thin wrapper, call surface unchanged):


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



Note the existing manual fallback is "fall back to en when the language is missing"; the new function adds a placeholder return for the case where **both files are missing**
(manual keeps its original behavior: manual is a required resource, and a missing one still hits
the existing `OSError` worker fallback without changing its semantics — at implementation time let manual keep allowing
`OSError` to bubble up to the worker's existing try/except; changelog takes the placeholder path).



### 7.2 Document Screen Generalization (avoid copying 300 lines of search logic)


The view-layer component lives in ](../../yate/editor_view/manual.py)
(module name kept to reduce import-surface churn); parameterize `ManualScreen` into a generic
Markdown document screen, but **keeping the class name `ManualScreen` would be misleading**, therefore:



- Rename to `MarkdownDocScreen`, constructor signature
  `__init__(self, yate, *, kind: str, lang: str, title: str)`;
  CSS selectors / DOM ids / hit classes are renamed from `manual-*` to `doc-*`
  together (full mapping below, change all at once, backed by pyright strict + Textual tests);
- worker calls `load_doc_markdown(kind, lang)`; loading text is parameterized by the title
  arg (`f" loading {title}…"`, e.g. `loading changelog…` /
  `loading manual…`);
- the resource-loading functions `load_doc_markdown` / `load_changelog_markdown` also stay in
  manual.py (view layer reads its own resources, consistent with existing layout);
- the two `self.screen` casts inside `_SearchInput` are updated to the new type name.



**Rename mapping (manual.py internals + test references, mixing old/new is forbidden)**:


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
| `"manual-search-input"` id check in `on_input_*` | `"doc-search-input"` |
| `_prev_manual_theme` (app state) | `_prev_doc_theme` |



Unchanged: module file name `editor_view/manual.py` (reduce import-surface churn),
`_SearchInput` class name, `_FOOTER_SEARCH/_FOOTER_BROWSE` constants,
`.hint` class, `load_manual_markdown` function name (thin wrapper kept).



**Sync tests**: ](../../tests/test_app_textual.py)
has ~20 references to the old name in the doc-screen cases at lines 998–1246 (import,
`assertIsInstance(..., ManualScreen)`, all `query_one("#manual-*")`,
`query(".manual-hit*")`), all replaced; the parametrized table at line 1760
`("manual", "ManualScreen")` becomes `("manual", "MarkdownDocScreen")`,
and append one line `("changelog", "MarkdownDocScreen")` to cover the new command's overlay
clear-message behavior.



### 7.3 feature wiring layer: add `yate/app_features/docs.py`


Doc viewing (manual + changelog) is one application feature, following the established app_features
contract (reference [terminal.py](yate/app_features/terminal.py)
for the functional-collaborator shape: module-level functions take `app`, file header
`# pyright: reportPrivateUsage=false`), **do not build a separate module for changelog**;
migrate `show_manual` in here too, so symmetric features don't live in two places:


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
YateApp, accessed by docs.py via the private contract.



app.py keeps only a **thin facade** (consistent with explorer/terminal delegation, ensuring
zero change to the call surface of commands, keymaps, and the extension API):


```python

def show_manual(self, lang: str = "en") -> None:

    docs.show_manual(self, lang)



def show_changelog(self, lang: str = "en") -> None:

    docs.show_changelog(self, lang)

```



Layering at a glance:


| Layer | Location | Responsibility |
|----|------|------|
| view component | `editor_view/manual.py` | `MarkdownDocScreen` render/search + `load_doc_markdown` resource read |
| feature wiring | `app_features/docs.py` (new) | push timing, theme switch/restore |
| facade/state | `app.py` | two thin delegate methods + `_prev_doc_theme` |
| command | `app_features/commands.py` | register `:manual` / `:changelog` |



### 7.4 `:changelog` ex command


[commands.py](yate/app_features/commands.py)
register it like `:manual`:


```python

reg("changelog", lambda args: app.show_changelog(args or "en"),

    "open the changelog (:changelog zh|en, default en)")

```



The command palette auto-collects it (the existing reg mechanism needs no extra wiring). When the resource is missing the screen still pushes normally, shows the placeholder Markdown, and closes as usual with esc/q.



### 7.5 CLI `--changelog` option


](../../yate/cli.py) gets a new argument:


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



In `main()`, handle it at the same level as `--version`, **before** config loading and YateApp construction
(only reads importlib.resources, zero side effects):


```python

if args.changelog is not None:

    from yate.editor_view.manual import load_changelog_markdown

    print(load_changelog_markdown(args.changelog))

    return 0

```



When the resource is missing, print a fixed notice (en/zh per the chosen language), **exit code 0**, no YateApp construction, no yaterc read.



### 7.6 What We Do NOT Do


- Do not auto-fetch the latest changelog from the network (offline-first; you see what was packaged);
- Do not add new key bindings (`:changelog` and the command palette suffice, avoid occupying keys);
- `tools/` does not enter the runtime (spec only collects the `yate` package, naturally isolated).



---

## 8. Implementation Steps


1. **Unify version source**: pyproject to dynamic version, verify editable install and build.
2. **Generator**: implement `tools/changelog/` per section 4 (gitdata→classify→
   segments→gitee→translations→render→cli).
3. **Cold-start generation**: run it for real in the current repo, produce the four files and manually verify the hash links.
4. **pack integration**: change pack.ps1 / pack.sh (switch, warn-without-abort, end-of-run prompt).
5. **Resource layer and view layer**:
   - manual.py adds `load_doc_markdown` / `load_changelog_markdown`,
     doc screen generalized to `MarkdownDocScreen` (ids changed to `doc-*`);
   - add `app_features/docs.py`: migrate `show_manual` lifecycle logic,
     add `show_changelog`, share `show_doc`;
   - app.py's `show_manual` becomes a thin delegate, add `show_changelog` thin delegate,
     rename `_prev_manual_theme` to `_prev_doc_theme`;
   - commands.py registers `:changelog` (`:manual` call surface unchanged).
6. **CLI**: `--changelog` argument and early-return branch.
7. **Tests** (section 9).
8. **Docs**:
   - refresh `manual.zh.md:1196` / the corresponding `manual.en.md` appendix (pack integration,
     `:changelog`, `--changelog`, degrade behavior);
   - add `:changelog` / `--changelog` to the manual's command reference table and CLI examples;
   - add a changelog link and one CLI example line to both README files.
9. **CI**: add the changelog gate to both workflows:
   - `.github/workflows/test.yml`: `actions/checkout@v4` defaults to
     `fetch-depth: 1` (shallow clone), must be explicitly changed to `with: fetch-depth: 0`,
     otherwise tag/bump history is missing and check can only SKIP; then add a step
     `python -m tools.changelog check`;
   - `.workflow/test.yml` (Gitee Go): the pipeline itself clones the full repo, just add
     `python -m tools.changelog check` next to the pytest step.
   The gate only compares released segments (4.1), so daily feat/fix commits won't turn it red.
10. **Translation**: add recent core feature/fix entries to `zh_overrides.json`, the rest may
    be progressively filled in with `[缺中文]`.



### Release Operation Flow (write into the manual appendix)


```

1. change yate/__init__.py: __version__ = "0.2.0"

2. git commit -m "chore(release): v0.2.0"

3. python -m tools.changelog zh-commit <hash> "Chinese summary"   # as needed

4. python -m tools.changelog generate --online            # refresh the four files

5. git add CHANGELOG.md CHANGELOG.zh.md yate/resources/changelog.*.md \

           tools/changelog/zh_overrides.json

6. git commit -m "docs: changelog for v0.2.0"

7. git tag -a v0.2.0 -m "v0.2.0"; git push --follow-tags

8. pack/pack.ps1 (will refresh again at build time; formal release should finish 4-7 first)

```



---

## 9. Test Plan


Add `tests/test_changelog_tool.py` (generator, mostly synthetic data, IO boundary only stubbed in gitdata):


- classify: each type/scope/`!:`/BREAKING footer/no-prefix grouping; release
  bump filtering;
- segments: tag boundary, bump fallback, repeated-bump merge, cold-start single segment,
  Unreleased, out-of-order dates don't affect topo segmentation;
- render: bilingual titles/grouping/hash/Gitee links/compare links; missing-translation fallback marker;
  root version vs bundled version header differences;
- gitee.parse_remote: HTTPS/SSH;
- zh-commit: JSON key sorting, Chinese not escaped, dedup;
- `generate --bundle-only` writes exactly the two resources files, `--root-only` writes exactly the two root files, default writes all four;
- `check` gate (core regression-prevention cases, feed synthetic text directly to
  `released_sections_diff`, then end-to-end verify at the CLI layer with `git init`):
  - **bootstrap scenario (must be green)**: disk released segments match the fresh result, only Unreleased
    lags due to new commits (more/fewer entries / whole segment missing) → exit 0;
  - **bump not refreshed (must be red)**: fresh result has a new version segment disk lacks →
    exit 1, output includes the missing version heading;
  - **released segment hand-edited (must be red)**: same-segment hash/link/grouping verbatim-mismatches the fresh result →
    exit 1;
  - **late translation (must be red)**: zh override table got a translation for an already-released commit but no
    regenerate → zh file comparison fails;
  - **one-way tolerance**: disk has older released segments the fresh result lacks (simulate shallow clone) →
    exit 0;
  - **line-ending normalization**: disk CRLF, fresh LF → exit 0;
  - **no history**: when `.git` is absent, `check` prints SKIP and exits 0;
  - the four target files report diff locations independently (root/bundled × en/zh);
  - `generate --check` and `check` use the same comparison function, behavior consistent;
- git log parser uses fixture strings (including Chinese subjects, record separators);
- end-to-end: when git is available, TemporaryDirectory `git init` to make commits, else skip.



Add runtime cases (can be merged into `tests/test_diagnostics.py` as a sibling new file
`tests/test_changelog_view.py`, and extend `tests/test_cli.py`):


- `load_changelog_markdown`: returns content when the resource file exists; returns
  placeholder text (en/zh) and **does not raise** when the file is missing; `lang="fr"` falls back to en;
- `load_doc_markdown("manual", ...)` behaves identical to the original `load_manual_markdown`
  (regression protection);
- CLI `--changelog`: patch the resource read, assert output, exit code 0,
  YateApp not constructed, config not loaded; when resource missing, output "unavailable" notice and exit code 0;
- `:changelog` registration exists (command-registry assertion, per existing command tests);
- `app_features/docs.py` wiring: `show_changelog`/`show_manual` push no screen when not
  mounted, and don't re-push when the current screen is already a doc screen (guard logic equivalent to the existing
  `show_manual`, usable with a fake app to assert `_push_overlay` call count and the
  passed `kind`/`lang`, and that the close callback restores the theme);
- app facade delegation: `YateApp.show_changelog` / `show_manual` call
  the `docs` module (patch docs functions to assert forwarding, keep the call surface stable);
- doc-screen headless smoke: instantiate `MarkdownDocScreen(kind="changelog")`,
  when resource missing the `_load` coroutine doesn't raise and content is the placeholder (per existing Textual screen test
  style; if no screen-test harness exists, fall back to load-function-level tests, don't build a heavy new harness).



```powershell

python -m pytest tests/test_changelog_tool.py tests/test_changelog_view.py tests/test_cli.py -v

python -m pytest tests/ -v

```



---

## 10. Manual Verification Plan


```powershell

# Generation and gate (bootstrap scenario)

python -m tools.changelog generate

git add CHANGELOG.md CHANGELOG.zh.md yate/resources/changelog.*.md

git commit -m "docs: changelog"

# This commit itself makes Unreleased lag, but released segments are unchanged → gate stays green:

python -m tools.changelog check                                 # exit code 0

python -m tools.changelog generate --check                      # same as above, writes no files



# Release red line: bump version then forget to refresh → new released segment missing, gate turns red

# (after changing __version__ in yate/__init__.py and committing)

python -m tools.changelog check                                 # exit code 1, lists missing version

python -m tools.changelog generate

python -m tools.changelog check                                 # back to 0



# No .git history (e.g. source archive directory)

python -m tools.changelog check                                 # SKIP, exit code 0



# CLI display

yate --changelog

yate --changelog zh

# After temporarily moving resources/changelog.*.md away:

yate --changelog                         # prints "No changelog is shipped", exit code 0



# TUI

yate

:changelog

:changelog zh

# In-screen / search, esc/q close behavior consistent with :manual



# Packaging chain

.\pack\pack.ps1

# Build log contains "Refreshing changelogs ..."

# Verify dist\yate\yate\resources\changelog.en.md / changelog.zh.md exist

.\pack\pack.ps1 -SkipChangelog          # succeeds even with the step skipped

.\pack\pack.ps1 -OneFile

# In-package resources (onefile extracted temp dir) are also readable by --changelog



# wheel

python -m hatchling build

# Check yate/resources/changelog.*.md exist inside the wheel

```



Manual checkpoints: the root CHANGELOG link on Gitee Web is clickable; PowerShell Chinese has no mojibake;
all three missing-resource entry points (CLI, TUI, language fallback) produce no traceback.



---

## 11. File Change List


| File | Action | Description |
|------|------|------|
| `pyproject.toml` | Modify | version to dynamic, regex reads `__init__.py` |
| `tools/__init__.py`, `tools/changelog/` (9 modules + override table) | Add | generator |
| `CHANGELOG.md` / `CHANGELOG.zh.md` | Add | root-generated artifacts (committed) |
| `yate/resources/changelog.en.md` / `changelog.zh.md` | Add | bundled-generated artifacts (committed, refreshed at pack time) |
| `pack/pack.ps1` / `pack/pack.sh` | Modify | best-effort refresh before build + skip switch |
| `yate/editor_view/manual.py` | Modify | generalize `MarkdownDocScreen` and `load_doc_markdown`; changelog load function and placeholder text |
| `yate/app_features/docs.py` | Add | doc-view feature wiring: `show_doc`/`show_manual`/`show_changelog`, theme switch/restore |
| `yate/app.py` | Modify | `show_manual`/`show_changelog` thin delegates; rename `_prev_manual_theme` to `_prev_doc_theme` |
| `yate/app_features/commands.py` | Modify | register `:changelog` (`:manual` call surface unchanged) |
| `yate/cli.py` | Modify | `--changelog [en|zh]` early-return branch |
| `tests/test_changelog_tool.py` / `test_changelog_view.py` | Add | generator and runtime display tests |
| `tests/test_cli.py` | Modify | `--changelog` cases (incl. missing-resource degrade) |
| `tests/test_app_textual.py` | Modify | doc-screen cases at lines 998–1246 sync id/class renames (~20 places); line 1760 parametrized table renamed and append `:changelog` row |
| `README.md` / `README.zh.md` | Modify | Changelog link and CLI example |
| `yate/resources/manual.zh.md` / `manual.en.md` | Modify | refresh release appendix; command table/CLI example add changelog |
| `.github/workflows/test.yml` | Modify | checkout to `fetch-depth: 0` + add `changelog check` gate |
| `.workflow/test.yml` | Modify | add `changelog check` gate (Gitee Go full clone) |
| `.trae/documents/changelog-plan.md` | Modify | this document (this update) |



---

## 12. Future Extensible Directions


- Gitee Release integration: a `publish` subcommand auto-creates a Release from the version segment
  (`GITEE_TOKEN` auth);
- `#12` in commit messages auto-expands to a Gitee issue link;
- add a "changelog resource present / version" line to the `--diag` report, linked to the diagnostics system;
- `generate --emoji` optional icons, plain text by default;
- version segments get contributor/commit-count stats (`git shortlog` data already available).
