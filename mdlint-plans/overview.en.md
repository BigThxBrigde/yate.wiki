# mdlint -- Markdown lint tool & wiki integration (overview)

## I. Goals and Non-Goals

### Goals

1. Create the `tools/mdlint` package: wrap `pymarkdownlnt` as the backend, providing `python -m tools.mdlint`

   CLI (`--lang zh|en`, `--check`/`--fix`, `--list-rules`);

2. Two independent rule sets: `zh` (Chinese typography: CJK-Latin spacing, full-width punctuation, Chinese quotation marks, trailing punctuation in headings)

   and `en` (general Markdown conventions: line length, heading style, fence language, list markers, single H1);

3. Chinese-specific rules are implemented via custom pymarkdown plugins (feasibility verified, see below);

4. A repository-provided git hook (`.githooks/pre-commit`) automatically fixes + checks staged Markdown files;

5. Integrate lint on the `tools/pack/wiki.py` side: wiki-generated Chinese pages use the `zh` rules, English pages use

   the `en` rules, reusing the existing `Code` enum and error-reporting system;

6. No changes to `tools/translate`.

### Non-Goals

- Do not replace/modify `tools/translate`;

- Do not introduce the `pre-commit` framework (use the built-in git hook);

- Do not touch product source `yate/` (including `yate/docs/`);

- Do not create `.markdownlint.json` / `.pymarkdown.json` for `pymarkdownlnt`

  (rule configuration is encapsulated in `tools/mdlint/rules.py`).

## II. Key Design Decisions

### 2.1 pymarkdown Python API Availability (Verified)

| Probe | Conclusion |
|---|---|
| `from pymarkdown.api import PyMarkdownApi` | OK, version 0.9.41 |
| `api.scan_string(text)` | OK, returns `PyMarkdownScanPathResult`, `scan_failures` contains `rule_id` / `rule_name` / `line_number` / `column_number` |
| `api.fix_string(text)` | OK, returns `PyMarkdownFixStringResult`, containing `was_fixed: bool` + `fixed_file: str` |
| `api.add_plugin_path(dir)` | OK, loads custom plugins in the directory |
| `api.set_boolean_property(key, val)` | OK, can dynamically toggle rules |

### 2.2 Custom Plugin Mechanism (Verified)

| Constraint | Value |
|---|---|
| Plugin ID format | `aannn` or `aaannn` (2-3 letters + 3 digits), this plan uniformly uses `YMnnn` |
| Class name convention | File name with `.py` removed then PascalCase: `ym_cjk_spacing.py` -> `YmCjkSpacing` |
| Base class | `pymarkdown.plugin_manager.rule_plugin.RulePlugin` |
| Line-level scanning | `next_line(context: PluginScanContext, line: str)` |
| Reporting errors | `self.report_next_line_error(context, line, column_1_based)` |
| Fix capability | No custom fix for now (Chinese rule fix is complex; the first version only does scan) |

### 2.3 How the Two Rule Sets Are Implemented

- **en rules**: purely pymarkdown built-in rule configuration (enable/disable + parameter tuning),

  no custom plugins needed;

- **zh rules**: pymarkdown built-in rules (relaxing some English-specific rules) + 4 custom plugins

  (`YM001`--`YM004`);

- Rule configuration is encapsulated in `tools/mdlint/rules.py`, defined as Python data structures,

  with no reliance on external TOML/JSON config files.

### 2.4 wiki Integration Strategy

- lint runs **before writing to disk**: first fix, then write fixed content;

- if violations remain after fix → log a warning, do not block the wiki run;

- in `--check` mode, lint violations do not affect the `needs_translation` determination;

- the manifest digest is still computed from the **original bytes of the Chinese source** (lint does not modify the source and does not affect freshness);

- worker threads do not touch the filesystem (existing constraint unchanged): lint runs in the main thread before writing to disk.

## III. Sub-plan Index

| Sub-plan | File | Exclusive File List | Wave |
|---|---|---|---|
| A: Core package + custom plugins | `mdlint-core-plan-a.md` | `tools/mdlint/__init__.py`, `__main__.py`, `cli.py`, `lint.py`, `rules.py`, `plugins/ym_cjk_spacing.py`, `plugins/ym_fullwidth_punct.py`, `plugins/ym_chinese_quotes.py`, `plugins/ym_heading_trailing_punct.py`, `tests/test_mdlint.py`, `tests/test_mdlint_plugins.py` | wave-1 |
| B: wiki integration | `mdlint-wiki-plan-b.md` | `tools/pack/wiki.py` (modified), `tools/pack/errors.py` (modified), `tests/test_pack_wiki_lint.py` | wave-2 |
| C: git hook + dependencies | `mdlint-hook-plan-c.md` | `.githooks/pre-commit` (new), `pyproject.toml` (modified), `tests/test_githook.py` | wave-1 (parallel with A) |

## IV. Execution Wave Schedule

```mermaid

flowchart LR

    W1["wave-1: plan_a || plan_c"]

    W2["wave-2: plan_b"]

    W1 -->|"all acceptance passed"| W2

```

| Wave | Sub-plan | Parallel/Serial | Acceptance Criteria |
|---|---|---|---|
| wave-1 | plan_a (core package + plugins) **\|\|** plan_c (git hook + dependencies) | Parallel (files do not overlap) | `python -m pytest tests/test_mdlint.py tests/test_mdlint_plugins.py tests/test_githook.py -q` all green + `pyright --pythonplatform Windows` zero diagnostics |
| wave-2 | plan_b (wiki integration) | Serial (depends on wave-1) | `python -m pytest tests/test_pack_wiki.py tests/test_pack_wiki_errors.py tests/test_pack_wiki_parallel.py tests/test_pack_wiki_lint.py -q` all green + `pyright --pythonplatform Windows` zero diagnostics |
| Wrap-up | Full gate | Serial | `python -m pytest tests/ -q -n auto` all green + `pyright --pythonplatform Windows` zero diagnostics + `python -m pytest tests/test_architecture.py -q` all green (`-n auto` relies on `pytest-xdist` introduced by master; the full suite is measured to be significantly faster than serial) |

## V. Dependency Graph

```mermaid

flowchart TD

    A["plan_a: tools/mdlint core package<br/>+ custom plugins"]

    C["plan_c: .githooks/pre-commit<br/>+ pyproject.toml"]

    B["plan_b: tools/pack/wiki.py<br/>integrated lint"]




    A -->|"LintEngine + rules imported"| B

    C -->|"pymarkdownlnt dependency added"| B

    A -.->|"files do not overlap"| C



    style A fill:#bbdefb,color:#0d47a1

    style C fill:#bbdefb,color:#0d47a1

    style B fill:#c8e6c9,color:#1a5e20

```

## VI. Risk List

| Risk | Impact | Mitigation |
|---|---|---|
| pymarkdown API changes in future versions | May break mdlint on upgrade | Pin `pymarkdownlnt>=0.9.41,<1.0` |
| Custom plugins coupled with pymarkdown internal API | Upgrading pymarkdown may break plugins | Plugins only use the public base classes `RulePlugin` / `PluginDetails` / `PluginScanContext` |
| Existing wiki tests change behavior due to lint intervention | Test failures | lint does nothing to valid Markdown; test fixtures are all simple valid Markdown |
| Side effects of the git hook on the development workflow | Slower commits / accidental modification of the staging area | hook only processes `*.md`; explicit `git add` after fix; `--no-verify` can bypass |
| wiki Chinese pages become out of sync with the source after lint fix | User confusion | Source files are not modified; wiki output is the "published state", fix only applies to output |
| manifest digest consistency | freshness determination is corrupted | digest is still computed from source bytes; lint does not modify the source, so it has no effect |

## VII. Rollback Path

- Changes for each sub-plan do not overlap; rolling back a single sub-plan does not affect the others;

- Delete the entire `tools/mdlint/` package to roll back plan_a;

- The lint integration point in `tools/pack/wiki.py` is an independent function call; removing the call rolls back plan_b;

- Delete the `.githooks/` directory + `git config --unset core.hooksPath` to roll back plan_c;

- Remove the `pymarkdownlnt` dependency line in `pyproject.toml` to roll back the dependency change.

## VIII. Change Log

- 2026-10-21: Removed the git pre-commit hook at user's request (no lint on commit),

  the hook part of plan_c is voided; `tools/mdlint` and pre-publish wiki lint are retained.
