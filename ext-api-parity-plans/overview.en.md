# ext-api-parity — Extension system API surface expansion and Lua/Python alignment (Gitee IKK4K6 NEXT STEPS)

## Background and Goals

Issue IKK4K6 note_51570814 (REVIEWS & NEXT STEPS) sets out four requirements:

1. **API surface**: The API exposed by the extension system should correspond to the public members of most modules (gaps in theme / clipboard / docs / actions).

2. **Rebind shortcuts, add command**: bind_key can only bind callbacks; missing "key → named action" rebind and unbind, missing run action by name.

3. **Lua/Python same members**: `_yate.lua` lacks events / ui / theme / clipboard / docs / actions / bind_action / unbind_key / keymaps.

4. **Lua passes IDE lint**: No `.luarc.json`, no `---@meta` definition file; the `yate` global in user scripts is an unknown-global under lua-language-server.

## Current-state anchors (forensic findings)

- Python side: `yate/services/extension_api.py` (accessors: app/buffer/doc/workspace/keymaps/lsp/highlight/syntax/sprites/ui/events; registrars: register_action/bind_key/command/register_command; services: message/shell/open_path/save).

- Lua side: `yate/extensions/_yate.lua` only offers message/register_command/register_action/bind_key/shell/open_path/save/buffer()/doc()/workspace() + pass-through as-is (api/highlight/sprites/lsp/syntax).

- `Keymap.add_binding`'s action parameter is already `str | ActionFunc` (`yate/keymaps/base.py:273`); `bind_action` has an existing low-level implementation.

- `KeyUi.execute_action: ActionRunner` (`yate/keymaps/base.py:222`) runs an action by name and returns a bool.

- `editor.py:400` `extension_context()` assembles ExtensionContext; `ed.key_ui` is already built (`editor.py:321`).

- The loader skips files with the `_` prefix (`extension_loader.py:74`) → `_yate.d.lua` will not be loaded.

- Layering constraint R4: services (L3) are forbidden from importing `yate.editor_view` (L2) → the theme bridge must be injected via an ExtensionContext callback (editor.py is L4 and may import theme).

- R6: Across all branches, 0 occurrences of TYPE_CHECKING / Any / ignore (existing noqa in lua/runtime.py excepted; none may be added).

## Sub-plans and waves

| Wave | Sub-plan | File scope | Content |
| --- | --- | --- | --- |
| wave-1 | plan_a | extension_bridges.py / extension_api.py / editor.py / test_extension_bridges.py / test_extension_api.py | Python API surface: the four bridges theme/clipboard/docs/actions + add_segment factory + EditorEvent re-export + bind_action/unbind_key + ExtensionContext callbacks |
| wave-2 | plan_b | _yate.lua / _yate.d.lua (new) / .luarc.json (new) / lua.example / test_lua_extensions.py / test_lua_defs.py (new) | Lua full-member mirror + `---@meta` definition file + repository-level lua lint config + drift guard tests |
| wave-2 | plan_c | docs/extensions.en.md / .zh.md / example_ext.py.example | Bilingual manual new sections + Python example template migrated to the new API |
| wave-3 | Wrap-up (main control) | CHANGELOG / yate/resources/changelog.* / plan backfill | Full gate suite + changelog regeneration + review-record backfill + push |

```mermaid

graph LR

    A[wave-1: plan_a Python API 面] --> B[wave-2: plan_b Lua 对齐+lint]

    A --> C[wave-2: plan_c 双语文档+示例]

    B --> D[wave-3: 全量门禁+changelog+回填+推送]

    C --> D

```

## Global gates

- `python -m pyright` (strict, 0 diagnostics)

- `python -m pytest tests` (all green; architecture tests include R1-R13 guards)

- `python -m pytest tests --cov=yate --cov-branch --cov-report=term-missing --cov-fail-under=75`

- `python -m tools.smoke_test compare` (baseline 0 drift)

- changelog: `python -m tools.changelog` regenerate (release process constraint)

## Conventions

- Paths within the plan are all relative to the repository root.

- `.lua` / `lua.example` comments and annotations must all be in English (rule 377).

- New code must not add Any / TYPE_CHECKING / ignore (R6); no vague naming allowed.

- Branch: `enh/ext-api-parity` (stacked on STEP 1 `enh/extension-system-enhance` tip 8e852b3, that branch is not merged into master).

## Execution log (backfilled 2026-10-13)

| Wave | Commit | Content |
| --- | --- | --- |
| Plan | `e35220f` | docs(plans): four plans written to disk |
| wave-1 | `7be8064` | plan_a Python API surface (four bridges + add_segment + EditorEvent re-export + bind_action/unbind_key) |
| (master sync) | `c0f7ccb` | executor merged into origin/master (PR !79 pack-lupa), see "process notes" |
| wave-2 | `d1bc7c7` | plan_c bilingual manual §4.10-4.14 revised/added + example_ext migrated to new API |
| wave-2 | `1b721d8` | plan_b Lua full mirror (23 functions + 6 pass-throughs) + _yate.d.lua + .luarc.json + drift guard |
| pyright fix | `291048b` | clipboard monkeypatch stub annotated (strict 0) |
| changelog | `559af88` | tools.changelog regenerated (Unreleased includes this wave) |
| pr-review fix | `56284d8` | theme bridge KeyError error-contract test |

## Full gate suite measured (final code tree)

- `python -m pyright`: **0 errors**, 2 warnings (clipboard.py's pyperclip reportMissingModuleSource, pre-existing)

- `python -m pytest tests --cov=yate --cov-branch --cov-fail-under=75 -q`: **exit 0**, coverage **91.94%** (threshold 75%); after fixes 291048b/56284d8 the affected files were re-run all green (bridges 20 + api 24 + events 12 + lua 26 + defs 3 + examples 9 + ui_contributions)

- `python -m tools.smoke_test compare`: **1352/1352 checks, 112/112 scenarios, exit 0** (0 drift)

- lupa is installed in the dev venv (yate[lua] optional dependency): **26 live-lua cases actually passed** (previously skipped)

- changelog: `python -m tools.changelog generate` passed; missing-zh is pre-existing lag (tolerated in Unreleased, consistent with STEP 1 precedent)

## Review record (pr-review skill, review mode, round 1)

Review scope: the 5 task commits of `e35220f..HEAD` (master !79 merge content and artifacts excluded as noise).

| Level | Location | Finding | Disposition |
| --- | --- | --- | --- |
| MINOR | tests/test_extension_bridges.py | The theme bridge docstring promises KeyError pass-through, but there is no contract test (if later someone adds a try/except fallback to set(), it would go undetected) | **Fixed** `56284d8` (added test_theme_bridge_set_propagates_unknown_theme) |
| MINOR (no fix, logged) | extension_bridges.py:420 `add_segment(self, id, ...)` | `id` shadows the builtin; consistent with StatusSegment.id field name and Lua positional-argument API, renaming would cause three-way drift | Kept |
| INFO | .luarc.json `runtime.version: "Lua 5.4"` | lupa embeds a higher version (per runtime.py's require stop-value comment), which LLS does not yet support; 5.4 is the nearest usable tier, and the gap does not affect library-file linting | Manual §4.14 already covers it, no action |
| INFO (process note) | Commit `c0f7ccb` | A wave executor merged into origin/master (PR !79) without disclosing it in the report; branch topology remains the expected stacked shape, content uncontaminated | Logged, no rework needed |

**Conclusion: APPROVE** (AI pre-review; merge decision rests with humans). Six-dimensional check: functional correctness (A13 full-path rollback, Lua nil idiom including 0 truth-value semantics correct), security (no new sinks, bind pre-checks fail loudly), performance (no hot-path changes), maintainability (bridge naming/docs aligned with the existing five bridges), architecture boundaries (R4 empirically no editor_view import; R6 all 0; R13 theme only broadcast via set_theme), hard gates all green.

## Deviation log (all disclosed in the executor report)

1. plan_a: `set_theme` injection uses a local `_set_theme` adapter (theme.set_theme returns a Theme; pyright strict rejects returning a value into a None slot via lambda); the ExtensionContext's new required field synced the construction sites in 6 out-of-scope test files (a consequence of the dataclass required field, within the task-spec authorized scope).

2. plan_b: `error("unknown event: " .. tostring(name))` (guards against nil-concatenation anomalies); the "single source of truth" phrasing in the `_yate.lua` header that contradicted the `_yate.d.lua` artifact was rewritten in sync; when lupa was missing, the skip mechanism was used (later lupa was installed and cases actually ran).

3. plan_c: Two existing §6 statements contradictory with the new API were corrected for consistency ("the .d.lua is not distributed with the package", "events/ui can only go through the raw bridge").
