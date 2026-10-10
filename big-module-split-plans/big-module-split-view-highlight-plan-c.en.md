# Wave c: editor_view/editor → highlighting + welcome (issue IKK5F7)



## Goal



`yate/editor_view/editor.py` (1007 lines) is split into:



- New `yate/editor_view/highlighting.py` (~300 lines):

  - `_tokenize_with_states` (original 72–86), `HighlightProbe` (89–109);

  - `HighlightMixin` class: `_init_highlight_state()` (refactored from the `_hl_*`/`_match_buckets` init block in `EditorView.__init__`), `_HIGHLIGHT_DEBOUNCE_S`,

    `_tokens_for` (417–453), `_rebuild_tokens_on_edit` (455–557),

    `tokens_for` (559–567), `highlight_probe` (569–578),

    `_schedule_highlight` (580–602), `_launch_highlight` (604–624),

    `_highlight_later` (626–661).

  - imports: `asyncio`, `Document`, `Token`, two tokenize functions, `tracing`;

    do not import other modules in this package.

- New `yate/editor_view/welcome.py` (~115 lines): `_WELCOME_BANNER` (59–66),

  `_WelcomeRow` (69); `_welcome_lines` (806–863) turned into a function

  `welcome_rows(t, vim_keys, cache)` (cache passed by caller as `self._welcome_cache`);

  `_render_welcome` (865–888) turned into `render_welcome_row(...)`, with its inner

  `self._welcome_lines(...)` call (editor.py:870) changed to call

  `welcome_rows(t, vim_keys, cache)`. imports: rich + `.theme` +

  `yate.__version__`.

- `editor.py` slimmed down (~680 lines): `EditorView(ScrollView, HighlightMixin)`;

  keep PaneRegistry (frozen whitelist Protocol, in place), `LEFT_BUTTON`, `S_*`

  constants, all message handling, mouse geometry, `render_line` render pipeline,

  `_welcome_active` (coupled to session, stays in widget); **also keep the `_welcome_lines`**

  thin delegate method** (about 3 lines: `return welcome_rows(t, vim_keys,

  self._welcome_cache)`) — see item 2 under "Test Breakage Surface" below.



## Rationale for Non-Splittable Parts (A11 Criteria)



`render_line` + `_row_style_ranges`/`_matches_for_row`/`_cell_style`/

`_diagnostic_underlines` are a render pipeline sharing a single lookup pass (splitting would require changing a long parameter list and would sever

`_row_style_ranges`'s in-place write-back to `_match_buckets`); the 4 `on_mouse_*` methods are strongly coupled to the Textual mouse-capture contract.



## Test Breakage Surface (must be checked in sync; 2 patch surfaces + 1 non-breakage surface)



1. `tests/test_app_render.py:143–157` monkeypatch

   `yate.editor_view.editor._tokenize_with_states` → change patch to

   `yate.editor_view.highlighting._tokenize_with_states`.

2. `tests/test_app_render.py:102–117` five call sites invoke the instance method

   `editor._welcome_lines(theme.active(), vim_keys=...)` and assert

   **cache identity** (`is first` / `is vim_rows`). Disposition: EditorView keeps the

   `_welcome_lines` thin delegate (delegating to `welcome_rows(..., self._welcome_cache)`),

   the cache dict object is unchanged, the identity assertion semantics are unchanged, and the test needs zero changes. Alternative (rejected):

   also change the test to call `welcome_rows(..., cache=editor._welcome_cache)` —

   feasible but pointless churn, and changes the test assertion surface more than keeping the delegate.

   `UI_FROZEN_FILES` is untouched (flows still import from `yate.editor_view.editor`).

3. Non-breakage surface (verified, no changes needed): `tests/test_app_render.py:166–168`

   `monkeypatch.setattr(editor, "_schedule_highlight", ...)` is an **instance-level**

   patch — after `_schedule_highlight` moves into HighlightMixin it is still resolved via MRO as an instance-visible method, and instance attribute shadowing works as before.



## Architecture Guard



No new `editor_view` import surface (intra-package split), `UI_FROZEN_FILES` untouched.



## Rules-Side Sync



- Remove `editor_view/editor.py` from the line-count guard exemption set (`tests/test_architecture.py`);

- Remove the `editor_view/editor.py` entry from the §三.7 exemption list in `.trae/rules/architecture-boundaries.md` (deregistration temporarily added in wave a).



## Acceptance Commands



```powershell

.venv\Scripts\python.exe -m pyright yate/editor_view/

.venv\Scripts\python.exe -m pytest tests/test_app_render.py tests/test_support_mouse.py tests/test_dispatch_guards.py tests/test_architecture.py -q

```



## Estimate



`highlighting.py` ~300; `welcome.py` ~115; `editor.py` ~680.
