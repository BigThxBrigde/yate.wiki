# yate Plan Document Index (.trae/documents)

This directory holds **plan and planning documents**: one main plan per task `<task>-plan.md`; for larger efforts, split by wave into a sub-plan directory `<task>-plans/` (overview `overview.md` + sub-plans `<task>-<subtask>-plan-<a|b|c...>.md`, where the letter is unique within the directory).

**Every document has a uniform, searchable status block in its header**:

```text

> **Implementation Status**: <icon> <status> —— <verification date and basis>

```

Status takes four values: **Implemented / Partially Implemented / Not Implemented / Superseded**. This index is generated from the same data by `tools/_gen_index.py`, so it will not drift from the document headers.

2026-10-05 full verification: each document was checked line by line against its code artifacts for consistency.

> **Review records are not in this directory**; see [`.trae/reviews/`](../reviews/README.md).

---

## I. Status At-a-Glance

- ✅ **Implemented**: 134 documents
- 🟡 **Partially Implemented**: 4 documents
- ❌ **Not Implemented**: 2 documents
- ↩️ **Superseded**: 7 documents
- **Total**: 147 documents

---

## II. Topic: Not Implemented / Partially Implemented / Superseded

Before referencing any artifact paths from these documents, first verify the file exists per the basis given in its status block.

### 🟡 Partially Implemented (4 documents)

- [`keybinding-fix-wt-plans/keybinding-fix-wt-gates-matrix-plan-e.md`](keybinding-fix-wt-plans/keybinding-fix-wt-gates-matrix-plan-e.md) —— automated part implemented; SP5 on-device matrix pending manual work (see At-a-Glance #10 above)
- [`keybinding-fix-wt-plans/overview.md`](keybinding-fix-wt-plans/overview.md) —— SP1–SP5 automation implemented; three-terminal on-device manual matrix not executed (`.trae/reviews/README.md` At-a-Glance #10)
- [`win-keybinding-protocol-plan.md`](win-keybinding-protocol-plan.md) —— `keyproto/` has 5 modules landed; `kitty.py`, `negotiate.py`, `--key-protocol`, `tools/probe_keys.py` not landed
- [`wt-keybinding-fix-plan.md`](wt-keybinding-fix-plan.md) —— SP1–SP3 executed; subsequent roadmap taken over by `keybinding-fix-wt-plans/keybinding-fix-wt-steps-plan-g.md`

### ❌ Not Implemented (2 documents)

- [`dap-support-plan.md`](dap-support-plan.md) —— `yate/editor_dap*` measured at zero files; `extensions/python_dap.py`, `yate/docs/dap.*.md` do not exist; `config.py` has no `debug_options`
- [`highlight-comment-flicker-plan.md`](highlight-comment-flicker-plan.md) —— no dedicated artifacts; prerequisite `typing-flicker-debounce-plan.md` is implemented but this document was not done

### ↩️ Superseded (7 documents)

- [`editor-refactoring-plans/overview.md`](editor-refactoring-plans/overview.md) —— historical overview; artifacts merged into `app-layering-refactoring-plans/` and `editor-split-plans/`
- [`keybinding-fix-wt-plans/keybinding-fix-wt-key-reachability-plan-f.md`](keybinding-fix-wt-plans/keybinding-fix-wt-key-reachability-plan-f.md) —— root-cause hypothesis disproved by probe, superseded by `keybinding-fix-wt-steps-plan-g.md` in the same directory
- [`logs-impl-plan.md`](logs-impl-plan.md) —— feature landed but not in `yate/tracing.py` as this document envisioned; actually in `yate/logs.py`
- [`remove-type-checking-refactor.md`](remove-type-checking-refactor.md) —— superseded by the layering refactor starting 2026-09-22; `TYPE_CHECKING` cleared to zero and guarded by architecture tests
- [`split-app-protocol-plan.md`](split-app-protocol-plan.md) —— plan completed; intermediate artifact `yate/interfaces.py` deleted with R2 and superseded by R8
- [`theme-ownership-plan.md`](theme-ownership-plan.md) —— states "this file is no longer maintained"; sole source is `theme-ownership-refactoring-plans/overview.md`
- [`unify-crash-tracing-plan.md`](unify-crash-tracing-plan.md) —— feature implemented, consolidated into the single module `yate/logs.py`

---

## III. Full List

| # | Plan Document | Status |
|---|---|---|
| 1 | [`app-capability-injection-plan.md`](app-capability-injection-plan.md) | ✅ Implemented |
| 2 | [`app-layering-refactoring-plans/app-layering-refactoring-functional-tables-plan-c.md`](app-layering-refactoring-plans/app-layering-refactoring-functional-tables-plan-c.md) | ✅ Implemented |
| 3 | [`app-layering-refactoring-plans/app-layering-refactoring-gate-docs-plan-f.md`](app-layering-refactoring-plans/app-layering-refactoring-gate-docs-plan-f.md) | ✅ Implemented |
| 4 | [`app-layering-refactoring-plans/app-layering-refactoring-leaf-models-plan-a.md`](app-layering-refactoring-plans/app-layering-refactoring-leaf-models-plan-a.md) | ✅ Implemented |
| 5 | [`app-layering-refactoring-plans/app-layering-refactoring-pane-model-to-session-plan-g.md`](app-layering-refactoring-plans/app-layering-refactoring-pane-model-to-session-plan-g.md) | ✅ Implemented |
| 6 | [`app-layering-refactoring-plans/app-layering-refactoring-shell-wiring-plan-d.md`](app-layering-refactoring-plans/app-layering-refactoring-shell-wiring-plan-d.md) | ✅ Implemented |
| 7 | [`app-layering-refactoring-plans/app-layering-refactoring-tests-tools-plan-e.md`](app-layering-refactoring-plans/app-layering-refactoring-tests-tools-plan-e.md) | ✅ Implemented |
| 8 | [`app-layering-refactoring-plans/app-layering-refactoring-widget-selfhold-plan-b.md`](app-layering-refactoring-plans/app-layering-refactoring-widget-selfhold-plan-b.md) | ✅ Implemented |
| 9 | [`app-layering-refactoring-plans/overview.md`](app-layering-refactoring-plans/overview.md) | ✅ Implemented |
| 10 | [`changelog-plan.md`](changelog-plan.md) | ✅ Implemented |
| 11 | [`clipboard-review-round2-fixes-plan.md`](clipboard-review-round2-fixes-plan.md) | ✅ Implemented |
| 12 | [`code-coverage-and-test-expansion-plan.md`](code-coverage-and-test-expansion-plan.md) | ✅ Implemented |
| 13 | [`code-review-fix-p1-plans/code-review-fix-p1-editor-view-rendering-plan-c.md`](code-review-fix-p1-plans/code-review-fix-p1-editor-view-rendering-plan-c.md) | ✅ Implemented |
| 14 | [`code-review-fix-p1-plans/code-review-fix-p1-keymaps-and-completion-plan-d.md`](code-review-fix-p1-plans/code-review-fix-p1-keymaps-and-completion-plan-d.md) | ✅ Implemented |
| 15 | [`code-review-fix-p1-plans/code-review-fix-p1-services-and-logs-plan-e.md`](code-review-fix-p1-plans/code-review-fix-p1-services-and-logs-plan-e.md) | ✅ Implemented |
| 16 | [`code-review-fix-p1-plans/code-review-fix-p1-syntax-highlight-perf-plan-a.md`](code-review-fix-p1-plans/code-review-fix-p1-syntax-highlight-perf-plan-a.md) | ✅ Implemented |
| 17 | [`code-review-fix-p1-plans/code-review-fix-p1-terminal-subsystem-plan-b.md`](code-review-fix-p1-plans/code-review-fix-p1-terminal-subsystem-plan-b.md) | ✅ Implemented |
| 18 | [`code-review-fix-p1-plans/code-review-fix-p1-test-hygiene-and-document-plan-f.md`](code-review-fix-p1-plans/code-review-fix-p1-test-hygiene-and-document-plan-f.md) | ✅ Implemented |
| 19 | [`code-review-fix-p1-plans/code-review-fix-p1-toolchain-plan-g.md`](code-review-fix-p1-plans/code-review-fix-p1-toolchain-plan-g.md) | ✅ Implemented |
| 20 | [`code-review-fix-p1-plans/overview.md`](code-review-fix-p1-plans/overview.md) | ✅ Implemented |
| 21 | [`code-review-fix-p2-plans/code-review-fix-p2-editor-core-plan-a.md`](code-review-fix-p2-plans/code-review-fix-p2-editor-core-plan-a.md) | ✅ Implemented |
| 22 | [`code-review-fix-p2-plans/code-review-fix-p2-editor-dispatch-components-plan-f.md`](code-review-fix-p2-plans/code-review-fix-p2-editor-dispatch-components-plan-f.md) | ✅ Implemented |
| 23 | [`code-review-fix-p2-plans/code-review-fix-p2-editor-syntax-plan-b.md`](code-review-fix-p2-plans/code-review-fix-p2-editor-syntax-plan-b.md) | ✅ Implemented |
| 24 | [`code-review-fix-p2-plans/code-review-fix-p2-keymaps-registry-plan-e.md`](code-review-fix-p2-plans/code-review-fix-p2-keymaps-registry-plan-e.md) | ✅ Implemented |
| 25 | [`code-review-fix-p2-plans/code-review-fix-p2-services-logs-plan-g.md`](code-review-fix-p2-plans/code-review-fix-p2-services-logs-plan-g.md) | ✅ Implemented |
| 26 | [`code-review-fix-p2-plans/code-review-fix-p2-terminal-plan-c.md`](code-review-fix-p2-plans/code-review-fix-p2-terminal-plan-c.md) | ✅ Implemented |
| 27 | [`code-review-fix-p2-plans/code-review-fix-p2-toolchain-plan-d.md`](code-review-fix-p2-plans/code-review-fix-p2-toolchain-plan-d.md) | ✅ Implemented |
| 28 | [`code-review-fix-p2-plans/overview.md`](code-review-fix-p2-plans/overview.md) | ✅ Implemented |
| 29 | [`code-review-fix-plans/code-review-fix-critical-plan-a.md`](code-review-fix-plans/code-review-fix-critical-plan-a.md) | ✅ Implemented |
| 30 | [`code-review-fix-plans/code-review-fix-nice-to-have-plan-c.md`](code-review-fix-plans/code-review-fix-nice-to-have-plan-c.md) | ✅ Implemented |
| 31 | [`code-review-fix-plans/code-review-fix-suggestions-plan-b.md`](code-review-fix-plans/code-review-fix-suggestions-plan-b.md) | ✅ Implemented |
| 32 | [`code-review-fixes-plan.md`](code-review-fixes-plan.md) | ✅ Implemented |
| 33 | [`completion-staleness-check-plan.md`](completion-staleness-check-plan.md) | ✅ Implemented |
| 34 | [`crash-diagnostic-plan.md`](crash-diagnostic-plan.md) | ✅ Implemented |
| 35 | [`dap-support-plan.md`](dap-support-plan.md) | ❌ Not Implemented |
| 36 | [`diag-command-plan.md`](diag-command-plan.md) | ✅ Implemented |
| 37 | [`diag-package-sync-plans/diag-package-sync-diagnostics-plan-a.md`](diag-package-sync-plans/diag-package-sync-diagnostics-plan-a.md) | ✅ Implemented |
| 38 | [`diag-package-sync-plans/diag-package-sync-pack-metadata-plan-b.md`](diag-package-sync-plans/diag-package-sync-pack-metadata-plan-b.md) | ✅ Implemented |
| 39 | [`diag-package-sync-plans/overview.md`](diag-package-sync-plans/overview.md) | ✅ Implemented |
| 40 | [`diff-review-fixes-plan.md`](diff-review-fixes-plan.md) | ✅ Implemented |
| 41 | [`diff-tool-plan.md`](diff-tool-plan.md) | ✅ Implemented |
| 42 | [`diff-tool-plans/diff-tool-diff-engine-plan-a.md`](diff-tool-plans/diff-tool-diff-engine-plan-a.md) | ✅ Implemented |
| 43 | [`diff-tool-plans/diff-tool-diffview-plan-b.md`](diff-tool-plans/diff-tool-diffview-plan-b.md) | ✅ Implemented |
| 44 | [`diff-tool-plans/diff-tool-integration-plan-c.md`](diff-tool-plans/diff-tool-integration-plan-c.md) | ✅ Implemented |
| 45 | [`diff-tool-plans/overview.md`](diff-tool-plans/overview.md) | ✅ Implemented |
| 46 | [`dist-copy-plan.md`](dist-copy-plan.md) | ✅ Implemented |
| 47 | [`doc-plans-naming-convention-plan.md`](doc-plans-naming-convention-plan.md) | ✅ Implemented |
| 48 | [`editor-refactoring-plans/editor-refactoring-assembly-plan-a.md`](editor-refactoring-plans/editor-refactoring-assembly-plan-a.md) | ✅ Implemented |
| 49 | [`editor-refactoring-plans/editor-refactoring-lsp-sync-plan-b.md`](editor-refactoring-plans/editor-refactoring-lsp-sync-plan-b.md) | ✅ Implemented |
| 50 | [`editor-refactoring-plans/editor-refactoring-overlays-plan-d.md`](editor-refactoring-plans/editor-refactoring-overlays-plan-d.md) | ✅ Implemented |
| 51 | [`editor-refactoring-plans/editor-refactoring-prompt-flows-plan-e.md`](editor-refactoring-plans/editor-refactoring-prompt-flows-plan-e.md) | ✅ Implemented |
| 52 | [`editor-refactoring-plans/editor-refactoring-shell-plan-c.md`](editor-refactoring-plans/editor-refactoring-shell-plan-c.md) | ✅ Implemented |
| 53 | [`editor-refactoring-plans/overview.md`](editor-refactoring-plans/overview.md) | ↩️ Superseded |
| 54 | [`editor-split-plans/editor-split-delegates-plan-c.md`](editor-split-plans/editor-split-delegates-plan-c.md) | ✅ Implemented |
| 55 | [`editor-split-plans/editor-split-docs-plan-a.md`](editor-split-plans/editor-split-docs-plan-a.md) | ✅ Implemented |
| 56 | [`editor-split-plans/editor-split-documents-plan-d.md`](editor-split-plans/editor-split-documents-plan-d.md) | ✅ Implemented |
| 57 | [`editor-split-plans/editor-split-extension-flows-plan-f.md`](editor-split-plans/editor-split-extension-flows-plan-f.md) | ✅ Implemented |
| 58 | [`editor-split-plans/editor-split-flows-rename-plan-b.md`](editor-split-plans/editor-split-flows-rename-plan-b.md) | ✅ Implemented |
| 59 | [`editor-split-plans/editor-split-windows-plan-e.md`](editor-split-plans/editor-split-windows-plan-e.md) | ✅ Implemented |
| 60 | [`editor-split-plans/overview.md`](editor-split-plans/overview.md) | ✅ Implemented |
| 61 | [`fancy-sym-plan.md`](fancy-sym-plan.md) | ✅ Implemented |
| 62 | [`fancy-sym-plans/fancy-sym-config-plan-c.md`](fancy-sym-plans/fancy-sym-config-plan-c.md) | ✅ Implemented |
| 63 | [`fancy-sym-plans/fancy-sym-docs-plan-e.md`](fancy-sym-plans/fancy-sym-docs-plan-e.md) | ✅ Implemented |
| 64 | [`fancy-sym-plans/fancy-sym-final-plan-f.md`](fancy-sym-plans/fancy-sym-final-plan-f.md) | ✅ Implemented |
| 65 | [`fancy-sym-plans/fancy-sym-rosters-tool-plan-b.md`](fancy-sym-plans/fancy-sym-rosters-tool-plan-b.md) | ✅ Implemented |
| 66 | [`fancy-sym-plans/fancy-sym-screen-plan-d.md`](fancy-sym-plans/fancy-sym-screen-plan-d.md) | ✅ Implemented |
| 67 | [`fancy-sym-plans/fancy-sym-sprites-plan-a.md`](fancy-sym-plans/fancy-sym-sprites-plan-a.md) | ✅ Implemented |
| 68 | [`fancy-sym-plans/overview.md`](fancy-sym-plans/overview.md) | ✅ Implemented |
| 69 | [`fancy-sym-review-fixes-plan.md`](fancy-sym-review-fixes-plan.md) | ✅ Implemented |
| 70 | [`fix-folder-deletion-lsp-notify-plan.md`](fix-folder-deletion-lsp-notify-plan.md) | ✅ Implemented |
| 71 | [`highlight-comment-flicker-plan.md`](highlight-comment-flicker-plan.md) | ❌ Not Implemented |
| 72 | [`input-assist-plan.md`](input-assist-plan.md) | ✅ Implemented |
| 73 | [`input-assist-review-fixes-plan.md`](input-assist-review-fixes-plan.md) | ✅ Implemented |
| 74 | [`keybinding-fix-wt-plans/keybinding-fix-wt-ctrl-slash-mapping-plan-a.md`](keybinding-fix-wt-plans/keybinding-fix-wt-ctrl-slash-mapping-plan-a.md) | ✅ Implemented |
| 75 | [`keybinding-fix-wt-plans/keybinding-fix-wt-dispatch-guards-diag-plan-b.md`](keybinding-fix-wt-plans/keybinding-fix-wt-dispatch-guards-diag-plan-b.md) | ✅ Implemented |
| 76 | [`keybinding-fix-wt-plans/keybinding-fix-wt-docs-backfill-plan-d.md`](keybinding-fix-wt-plans/keybinding-fix-wt-docs-backfill-plan-d.md) | ✅ Implemented |
| 77 | [`keybinding-fix-wt-plans/keybinding-fix-wt-gates-matrix-plan-e.md`](keybinding-fix-wt-plans/keybinding-fix-wt-gates-matrix-plan-e.md) | 🟡 Partially Implemented |
| 78 | [`keybinding-fix-wt-plans/keybinding-fix-wt-issue-reply-plan-h.md`](keybinding-fix-wt-plans/keybinding-fix-wt-issue-reply-plan-h.md) | ✅ Implemented |
| 79 | [`keybinding-fix-wt-plans/keybinding-fix-wt-key-reachability-plan-f.md`](keybinding-fix-wt-plans/keybinding-fix-wt-key-reachability-plan-f.md) | ↩️ Superseded |
| 80 | [`keybinding-fix-wt-plans/keybinding-fix-wt-manual-terminal-notes-plan-c.md`](keybinding-fix-wt-plans/keybinding-fix-wt-manual-terminal-notes-plan-c.md) | ✅ Implemented |
| 81 | [`keybinding-fix-wt-plans/keybinding-fix-wt-steps-plan-g.md`](keybinding-fix-wt-plans/keybinding-fix-wt-steps-plan-g.md) | ✅ Implemented |
| 82 | [`keybinding-fix-wt-plans/overview.md`](keybinding-fix-wt-plans/overview.md) | 🟡 Partially Implemented |
| 83 | [`logging-for-layers-plan.md`](logging-for-layers-plan.md) | ✅ Implemented |
| 84 | [`logs-impl-plan.md`](logs-impl-plan.md) | ↩️ Superseded |
| 85 | [`lsp-support-plan.md`](lsp-support-plan.md) | ✅ Implemented |
| 86 | [`overlay-theme-consistency-plan.md`](overlay-theme-consistency-plan.md) | ✅ Implemented |
| 87 | [`pack-wiki-plan.md`](pack-wiki-plan.md) | ✅ Implemented |
| 88 | [`pack-wiki-review-fixes-plan.md`](pack-wiki-review-fixes-plan.md) | ✅ Implemented |
| 89 | [`path-space-handling-plan.md`](path-space-handling-plan.md) | ✅ Implemented |
| 90 | [`pr47-review-fixes-plan.md`](pr47-review-fixes-plan.md) | ✅ Implemented |
| 91 | [`py-style-audit-plan.md`](py-style-audit-plan.md) | ✅ Implemented |
| 92 | [`pytest-isolation-plan.md`](pytest-isolation-plan.md) | ✅ Implemented |
| 93 | [`python-312-upgrade-plans/overview.md`](python-312-upgrade-plans/overview.md) | ✅ Implemented |
| 94 | [`python-312-upgrade-plans/python-312-upgrade-plan-a.md`](python-312-upgrade-plans/python-312-upgrade-plan-a.md) | ✅ Implemented |
| 95 | [`python-312-upgrade-plans/python-312-upgrade-plan-b.md`](python-312-upgrade-plans/python-312-upgrade-plan-b.md) | ✅ Implemented |
| 96 | [`python-312-upgrade-plans/python-312-upgrade-plan-c.md`](python-312-upgrade-plans/python-312-upgrade-plan-c.md) | ✅ Implemented |
| 97 | [`python-312-upgrade-plans/python-312-upgrade-plan-d.md`](python-312-upgrade-plans/python-312-upgrade-plan-d.md) | ✅ Implemented |
| 98 | [`python-312-upgrade-plans/python-312-upgrade-plan-e.md`](python-312-upgrade-plans/python-312-upgrade-plan-e.md) | ✅ Implemented |
| 99 | [`python-code-review-fixes-plan.md`](python-code-review-fixes-plan.md) | ✅ Implemented |
| 100 | [`readonly-option-plan.md`](readonly-option-plan.md) | ✅ Implemented |
| 101 | [`release-tool-hardening-plan.md`](release-tool-hardening-plan.md) | ✅ Implemented |
| 102 | [`release-tool-plan.md`](release-tool-plan.md) | ✅ Implemented |
| 103 | [`remove-inline-default-css-plans/overview.md`](remove-inline-default-css-plans/overview.md) | ✅ Implemented |
| 104 | [`remove-inline-default-css-plans/remove-inline-default-css-plan-a.md`](remove-inline-default-css-plans/remove-inline-default-css-plan-a.md) | ✅ Implemented |
| 105 | [`remove-inline-default-css-plans/remove-inline-default-css-plan-b.md`](remove-inline-default-css-plans/remove-inline-default-css-plan-b.md) | ✅ Implemented |
| 106 | [`remove-inline-default-css-plans/remove-inline-default-css-plan-c.md`](remove-inline-default-css-plans/remove-inline-default-css-plan-c.md) | ✅ Implemented |
| 107 | [`remove-type-checking-refactor.md`](remove-type-checking-refactor.md) | ↩️ Superseded |
| 108 | [`review-vscode-keymap-plan.md`](review-vscode-keymap-plan.md) | ✅ Implemented |
| 109 | [`reviews-open-issues-fixes-plan.md`](reviews-open-issues-fixes-plan.md) | ✅ Implemented |
| 110 | [`reviews-plans-full-sweep-plan.md`](reviews-plans-full-sweep-plan.md) | ✅ Implemented |
| 111 | [`screensaver-extension-api-plan.md`](screensaver-extension-api-plan.md) | ✅ Implemented |
| 112 | [`screensaver-p1-p7-fix-plan.md`](screensaver-p1-p7-fix-plan.md) | ✅ Implemented |
| 113 | [`scrollbar-tab-click-plan.md`](scrollbar-tab-click-plan.md) | ✅ Implemented |
| 114 | [`setup-defaults-plan.md`](setup-defaults-plan.md) | ✅ Implemented |
| 115 | [`smoke-test-improvement-plan.md`](smoke-test-improvement-plan.md) | ✅ Implemented |
| 116 | [`split-app-protocol-plan.md`](split-app-protocol-plan.md) | ↩️ Superseded |
| 117 | [`split-panes-plan.md`](split-panes-plan.md) | ✅ Implemented |
| 118 | [`syntax-langs-plan.md`](syntax-langs-plan.md) | ✅ Implemented |
| 119 | [`syntax-langs-review-fixes-plan.md`](syntax-langs-review-fixes-plan.md) | ✅ Implemented |
| 120 | [`system-clipboard-plan.md`](system-clipboard-plan.md) | ✅ Implemented |
| 121 | [`tcss-split-plan.md`](tcss-split-plan.md) | ✅ Implemented |
| 122 | [`theme-layer-refactor-plans/overview.md`](theme-layer-refactor-plans/overview.md) | ✅ Implemented |
| 123 | [`theme-layer-refactor-plans/theme-layer-refactor-baseline-plan-a.md`](theme-layer-refactor-plans/theme-layer-refactor-baseline-plan-a.md) | ✅ Implemented |
| 124 | [`theme-layer-refactor-plans/theme-layer-refactor-decouple-plan-b.md`](theme-layer-refactor-plans/theme-layer-refactor-decouple-plan-b.md) | ✅ Implemented |
| 125 | [`theme-layer-refactor-plans/theme-layer-refactor-gate-commit-plan-d.md`](theme-layer-refactor-plans/theme-layer-refactor-gate-commit-plan-d.md) | ✅ Implemented |
| 126 | [`theme-layer-refactor-plans/theme-layer-refactor-guard-docs-plan-c.md`](theme-layer-refactor-plans/theme-layer-refactor-guard-docs-plan-c.md) | ✅ Implemented |
| 127 | [`theme-ownership-plan.md`](theme-ownership-plan.md) | ↩️ Superseded |
| 128 | [`theme-ownership-refactoring-plans/overview.md`](theme-ownership-refactoring-plans/overview.md) | ✅ Implemented |
| 129 | [`theme-ownership-refactoring-plans/theme-ownership-refactoring-architecture-guards-plan-d.md`](theme-ownership-refactoring-plans/theme-ownership-refactoring-architecture-guards-plan-d.md) | ✅ Implemented |
| 130 | [`theme-ownership-refactoring-plans/theme-ownership-refactoring-gate-docs-plan-e.md`](theme-ownership-refactoring-plans/theme-ownership-refactoring-gate-docs-plan-e.md) | ✅ Implemented |
| 131 | [`theme-ownership-refactoring-plans/theme-ownership-refactoring-scrollbar-injection-plan-b.md`](theme-ownership-refactoring-plans/theme-ownership-refactoring-scrollbar-injection-plan-b.md) | ✅ Implemented |
| 132 | [`theme-ownership-refactoring-plans/theme-ownership-refactoring-theme-broadcast-plan-a.md`](theme-ownership-refactoring-plans/theme-ownership-refactoring-theme-broadcast-plan-a.md) | ✅ Implemented |
| 133 | [`theme-ownership-refactoring-plans/theme-ownership-refactoring-theme-gap-terminal-message-plan-f.md`](theme-ownership-refactoring-plans/theme-ownership-refactoring-theme-gap-terminal-message-plan-f.md) | ✅ Implemented |
| 134 | [`theme-ownership-refactoring-plans/theme-ownership-refactoring-widget-theme-selfhold-plan-c.md`](theme-ownership-refactoring-plans/theme-ownership-refactoring-widget-theme-selfhold-plan-c.md) | ✅ Implemented |
| 135 | [`themes-expansion-plan.md`](themes-expansion-plan.md) | ✅ Implemented |
| 136 | [`translate-cmd-tool-plan.md`](translate-cmd-tool-plan.md) | ✅ Implemented |
| 137 | [`typing-flicker-debounce-plan.md`](typing-flicker-debounce-plan.md) | ✅ Implemented |
| 138 | [`ui-refine-plan.md`](ui-refine-plan.md) | ✅ Implemented |
| 139 | [`unify-crash-tracing-plan.md`](unify-crash-tracing-plan.md) | ↩️ Superseded |
| 140 | [`vim-keymap-review-motion-fixes-plan.md`](vim-keymap-review-motion-fixes-plan.md) | ✅ Implemented |
| 141 | [`vim-keymap-review-plan.md`](vim-keymap-review-plan.md) | ✅ Implemented |
| 142 | [`wiki-translate-progress-plan.md`](wiki-translate-progress-plan.md) | ✅ Implemented |
| 143 | [`win-keybinding-plan.md`](win-keybinding-plan.md) | ✅ Implemented |
| 144 | [`win-keybinding-protocol-plan.md`](win-keybinding-protocol-plan.md) | 🟡 Partially Implemented |
| 145 | [`wq-safety-plan.md`](wq-safety-plan.md) | ✅ Implemented |
| 146 | [`wt-keybinding-fix-plan.md`](wt-keybinding-fix-plan.md) | 🟡 Partially Implemented |
| 147 | [`yaterc-pyright-plan.md`](yaterc-pyright-plan.md) | ✅ Implemented |

---

## IV. Naming and Reference Conventions (Summary)

For the full spec see `.trae/rules/doc-conventions.md`; key points:

- Main plan `<task>-plan.md`; sub-plan directory `<task>-plans/` (**single level only**, no further nesting of `*-subplans/`); sub-plan `<task>-<subtask>-plan-<a|b|c...>.md`, where the letter is unique within the directory; sub-plan directory overview is fixed as `overview.md` (not `README.md`).
- Filenames are ASCII lowercase hyphenated words; mixing dates with topics is forbidden; mixed Chinese-English is forbidden.
- In-body references to in-repo files must use **relative paths** (relative to this document's own location); drive-letter paths, user directories, and repo-root absolute paths are forbidden; environment details must be sanitized to a portable form.
- A single plan must not exceed 1 MB; if it does, it must be split per the sub-plan conventions.

---

## V. This Round (2026-10-05) Full Review Disposition Summary

- **Naming**: 26 non-compliant files fixed — `P1-subplans/` / `P2-subplans/` nesting eliminated and renamed to `code-review-fix-p1-plans/` / `code-review-fix-p2-plans/`; `keybinding-fix-wt/` → `keybinding-fix-wt-plans/`; `issue_reply_IKH1RA.md` → `keybinding-fix-wt-issue-reply-plan-h.md`; `fix-folder-deletion-does-not-notify-LSP-plan.md` → `fix-folder-deletion-lsp-notify-plan.md`. Renames preserved directory depth, and inbound links were all synchronized.
- **Relative links**: fixable cases (target exists but written as repo-root-relative, or missing a `../` level) were fixed; **genuinely dead** targets (`yate/app_features/*`, `yate/crash.py`, `.venv/.../textual/widget.py`, etc., already deleted or outside the repo) were left as-is per `doc-conventions` §5 "no special cleanup of legacy docs" and registered as a to-do.
- **Status annotation**: all 147 documents had the unified status block injected; this index is the summary entry point.
- **Unhandled items registered**: 3 one-off scripts inside `keybinding-fix-wt-plans/` (`win32im_probe.py`, `pb6_real_input_harness.py`, `verify_matrix.ps1`) are plan evidence attachments rather than documents; no corresponding form in the conventions, so they are retained in place.
