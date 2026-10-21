# plan-d — Docs / Examples / Smoke / CHANGELOG (wave-3)

Parent plan: [../extension-system-enhance-plan.md](../extension-system-enhance-plan.md)

Prerequisites: wave-1 (plan-a) and wave-2 (plan-b ∥ plan-c) acceptance all green.

## Goal

The bilingual manual synchronously documents the new API surface; example templates demonstrate the new capabilities; smoke covers UI contribution points; CHANGELOG recorded bilingually.

## Changed Files (exclusive list)

| File | Action |
|---|---|
| `yate/docs/extensions.en.md` / `extensions.zh.md` | Add "Events" / "Status bar segments" sections; supplement the Lua section with setup/teardown patterns and annotation notes; bilingual sync |
| `yate/extensions/example_ext.py.example` | Add event subscription + status bar segment example (including unsubscribe demo) |
| `yate/extensions/lua.example` | Add explicit setup/teardown patterns (keep top-level compatibility demo) |
| `tools/smoke_test.py` | Add scenario `extension_status_segment` (temporary extension registers segment → assert status bar text) |
| `tools/smoke_baselines/*.json` | Regenerate `snapshot` (new scenario added) |
| `CHANGELOG.md` / `CHANGELOG.zh.md` | Unreleased entries: events / ui segments / lua hooks / lua package layering |

## Steps

1. Bilingual manual (translate en first, then sync zh; relativize path references, per doc-conventions §5).
2. Example template updates (code comments in English, per misc-rules §4).
3. smoke scenario + snapshot baseline regeneration; run `run` and `compare` once each.
4. Bilingual CHANGELOG.
5. Cross-check test count references in the manual (if touched by files changed in this task, sync to measured values).

## Acceptance Commands

```text

.venv\Scripts\python.exe -m tools.smoke_test run

.venv\Scripts\python.exe -m tools.smoke_test compare

python tools\check_docs_links.py        # if this script exists, use its actual name; skip if it does not

.venv\Scripts\python.exe -m pytest tests/ -q

```

(Pure documentation steps themselves are exempt from testing per misc-rules §3; this sub-plan includes smoke script and example changes, so smoke and full pytest still run.)

## Rollback

Revert documentation/example/baseline files one by one; rolling back the smoke scenario does not touch the runtime.
