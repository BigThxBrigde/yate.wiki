# mdlint -- Markdown lint tool & wiki integration (overview)

## I. Goals and Non-Goals

### Goals

1. Create a new `tools/mdlint` package: wrap `pymarkdownlnt` as the backend, provide `python -m tools.mdlint` CLI (`--lang zh|en`, `--check`/`--fix`, `--list-rules`);

2. Two independent rule sets: `zh` (Chinese typography: CJK-Latin spacing, fullwidth punctuation, Chinese quotation marks, heading trailing punctuation) and `en` (general Markdown conventions: line length, heading style, fenced language, list markers, single H1);

3. Chinese-specific rules implemented via pymarkdown custom plugins (feasibility verified, see below);

4. Repository ships its own git hook (`.githooks/pre-commit`) that auto fix + check for staged Markdown files;

5. Integrate lint on the `tools/pack/wiki.py` side: wiki-produced Chinese pages use `zh` rules, English pages use `en` rules, reusing the existing `Code` enum and error reporting system;

6. `tools/translate` left unchanged (not a single line modified).

### Non-Goals

- Do not replace/modify `tools/translate`;

- Do not introduce the `pre-commit` framework (use the built-in git hook);

- Do not touch product source code `yate/` (including `yate/docs/`);

- Do not create `.markdownlint.json` / `.pymarkdown.json` for `pymarkdownlnt` (rule config is consolidated in `tools/mdlint/rules.py`).

## II. Key Design Decisions

### 2.1 pymarkdown Python API Availability (Verified)

| Probe | Result |
|---|---|
| `from pymarkdown.api import PyMarkdownApi` | OK, version 0.9.41 |
| `api.scan_string(text)` | OK, returns `PyMarkdownScanPathResult`, `scan_failures` contains `rule_id` / `rule_name` / `line_number` / `column_number` |
| `api.fix_string(text)` | OK, returns `PyMarkdownFixStringResult`, contains `was_fixed: bool` + `fixed_file: str` |
| `api.add_plugin_path(dir)` | OK, loads custom plugins in the directory |
| `api.set_boolean_property(key, val)` | OK, can dynamically toggle rules |

### 2.2 Custom Plugin Mechanism (Verified)

| Constraint | Value |
|---|---|
| Plugin ID format | `aannn` or `aaannn` (2-3 letters + 3 digits); this plan uniformly uses `YMnnn` |
| Class name convention | PascalCase after removing `.py` from filename: `ym_cjk_spacing.py` -> `YmCjkSpacing` |
| Base class | `pymarkdown.plugin_manager.rule_plugin.RulePlugin` |
| Line-level scan | `next_line(context: PluginScanContext, line: str)` |
| Error reporting | `self.report_next_line_error(context, line, column_1_based)` |
| Fix capability | No custom fix for now (Chinese rule fix is complex; first version does scan only) |

### 2.3 How the Two Rule Sets Are Implemented

- **en rules**: pure pymarkdown built-in rule configuration (enable/disable + parameter tuning); no custom plugin needed;

- **zh rules**: pymarkdown built-in rules (relaxing some English-specific rules) + 4 custom plugins (`YM001`--`YM004`);

- Rule configuration is consolidated in `tools/mdlint/rules.py`, defined as Python data structures, without depending on external TOML/JSON config files.

### 2.4 wiki Integration Strategy

- lint runs **before writing to disk**: fix first, then write fixed content;

- If violations remain after fix → log a warning, do not block the wiki run;

- In `--check` mode, lint violations do not affect the `needs_translation` decision;

- The manifest digest is still computed from the **original Chinese source bytes** (lint does not modify the source, does not affect freshness);

- The worker thread does not touch the filesystem (existing constraint unchanged): lint runs on the main thread before writing to disk.

## III. Sub-Plan Index

| Sub-Plan | File | Exclusive File List | Wave |
|---|---|---|---|
| A: Core package + custom plugins | `mdlint-core-plan-a.md` | `tools/mdlint/__init__.py`, `__main__.py`, `cli.py`, `lint.py`, `rules.py`, `plugins/ym_cjk_spacing.py`, `plugins/ym_fullwidth_punct.py`, `plugins/ym_chinese_quotes.py`, `plugins/ym_heading_trailing_punct.py`, `tests/test_mdlint.py`, `tests/test_mdlint_plugins.py` | wave-1 |
| B: wiki integration | `mdlint-wiki-plan-b.md` | `tools/pack/wiki.py` (modified), `tools/pack/errors.py` (modified), `tests/test_pack_wiki_lint.py` | wave-2 |
| C: git hook + dependencies | `mdlint-hook-plan-c.md` | `.githooks/pre-commit` (new), `pyproject.toml` (modified), `tests/test_githook.py` | wave-1 (parallel with A) |

## IV. Execution Wave Table

```mermaid

flowchart LR

    W1["wave-1: plan_a || plan_c"]

    W2["wave-2: plan_b"]

    W1 -->|"all acceptance passed"| W2

```

| Wave | Sub-Plan | Parallel/Serial | Acceptance Criteria |
|---|---|---|---|
| wave-1 | plan_a (core package + plugins) **\|\|** plan_c (git hook + dependencies) | Parallel (files do not overlap) | `python -m pytest tests/test_mdlint.py tests/test_mdlint_plugins.py tests/test_githook.py -q` all green + `pyright --pythonplatform Windows` zero diagnostics |
| wave-2 | plan_b (wiki integration) | Serial (depends on wave-1) | `python -m pytest tests/test_pack_wiki.py tests/test_pack_wiki_errors.py tests/test_pack_wiki_parallel.py tests/test_pack_wiki_lint.py -q` all green + `pyright --pythonplatform Windows` zero diagnostics |
| Closing | Full gate | Serial | `python -m pytest tests/ -q -n auto` all green + `pyright --pythonplatform Windows` zero diagnostics + `python -m pytest tests/test_architecture.py -q` all green (`-n auto` depends on `pytest-xdist` introduced by master; full suite measured notably faster than serial) |

## V. Dependency Graph

```mermaid

flowchart TD

    A["plan_a: tools/mdlint core package<br/>+ custom plugins"]

    C["plan_c: .githooks/pre-commit<br/>+ pyproject.toml"]

    B["plan_b: tools/pack/wiki.py<br/>integration lint"]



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
| Custom plugins coupled to pymarkdown internal API | Upgrading pymarkdown may break plugins | Plugins only use the public base classes `RulePlugin` / `PluginDetails` / `PluginScanContext` |
| Existing wiki tests change behavior due to lint intervention | Test failures | lint makes zero changes to valid Markdown; test fixtures are all simple valid Markdown |
| Side effects of git hook on dev workflow | Slower commits / accidental modifications to staging | hook only processes `*.md`; explicit `git add` after fix; `--no-verify` can bypass |
| wiki Chinese pages become out of sync with source after lint fix | User confusion | Source files unchanged; wiki output is "published state", fix only applies to output |
| manifest digest consistency | freshness decision corrupted | digest still computed from source bytes; lint does not modify source, so no impact |

## VII. Rollback Path

- Changes in each sub-plan do not overlap; rolling back a single sub-plan does not affect the others;

- Deleting the entire `tools/mdlint/` package rolls back plan_a;

- The lint integration point in `tools/pack/wiki.py` is an independent function call; removing the call rolls back plan_b;

- Deleting the `.githooks/` directory + `git config --unset core.hooksPath` rolls back plan_c;

- Removing the `pymarkdownlnt` dependency line in `pyproject.toml` rolls back the dependency change.

## VIII. Change Log

- 2026-10-21: Removed the git pre-commit hook per user request (no lint on commit); the hook portion of plan_c is void; `tools/mdlint` and pre-publish lint in the wiki are retained.

- 2026-10-22: Second round of review (`python-code-review` + `TRAE-code-review` + `pr-review`) fixed 5 items and recorded 1 known limitation; see [plan_a §11](mdlint-core-plan-a.md).
