# which-key sub-plan f: rule docs write-back + bilingual manual

wave-4 (serial, executed after plan-e acceptance — write-back content must be based on wave-3 measured facts). Documentation only.

## Inputs

- Measured facts after plan-e lands: panel id, combo position, `<f9>` / `:check-keys` behavior,

  `UI_FROZEN_FILES` new keys, and the R11 freeze coupling in `flows/whichkey_flows.py`.

- Current rule doc clauses: [architecture-boundaries.md](../../rules/architecture-boundaries.md)

  R9 (id freeze list), §一 L3 flows list, R11 (freeze whitelist note), §三.8

  (flows integration list).

- Manual sync obligation (doc-conventions §三): `yate/docs/` bilingual pairs, added simultaneously.

## Goals

1. Align architecture boundary rules with implementation (R9 new id, §一 L3 list, R11 whitelist note).

2. Add which-key user manual (English / Chinese pair): features, `<f9>`, `:check-keys`,

   behavioral differences between vim and vsc.

## Non-goals

- No historical-path cleanup of existing docs (doc-conventions §五 last item: migrate on next edit);

- Do not touch CHANGELOG / README (release process handled separately).

## Exclusive file list

| File | Action |
|---|---|
| `.trae/rules/architecture-boundaries.md` | Modify (3 places) |
| `yate/docs/which-key.en.md` | Create |
| `yate/docs/which-key.zh.md` | Create |

## Specific changes

### 1. architecture-boundaries.md

1a. **R9**: append `#which-key` to the id freeze list, and annotate per the `#statusbar` precedent

「widget id and styles are owned by the component (`yate/resources/which-key.tcss`),

not referenced by shell CSS」; the hard-dependency diagram is unchanged (L3→L2 solid line already covers it).

1b. **§一 L3 list**: append `whichkey_flows.py` to the `flows/` subpackage list (next to `overlay_flows.py` in parentheses).

1c. **R11**: add a sentence at the flows freeze note — `whichkey_flows.py` registers `editor_view` / `editor_view.whichkey`

for the which-key task (this doc), with keys seen in `UI_FROZEN_FILES`.

### 2. which-key.en.md / which-key.zh.md (paired, consistent structure)

Sections: Overview (auto popup on pending chords, pinned sheet via F9),

Keymap differences (vim: auto popup for operators/prefixes/registers/counts

and the ctrl+w chord; vsc: pinned sheet only), Conflict checking

(`:check-keys`, duplicate + reserved classes), Limitations

(F9 terminal availability, no yaterc persistence yet).

Both added simultaneously; Chinese is a faithful translation of the English (no section added or removed).

### 3. Acceptance (misc-rules §三: pure doc change exempt from tests)

```text

git diff --stat .trae/rules/architecture-boundaries.md

```

Manual check: R9 list contains `#which-key`; §一 L3 list matches

the key set in `tests/test_architecture.py::UI_FROZEN_FILES` (ten flows keys);

both manuals have the same number of sections. No test gate (pure docs).

## Risks and rollback

- Rule text drifting from implementation: this plan runs after wave-3, so write-back is based on measured facts;

  the guard surface (`UI_FROZEN_FILES`) itself landed in plan-e, and the rule text only describes facts.

- Rollback: `git checkout -- .trae/rules/` + delete both manuals, with no cascading impact.
