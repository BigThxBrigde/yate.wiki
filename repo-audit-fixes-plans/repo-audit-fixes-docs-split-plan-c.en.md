# Sub-plan plan-h: Division of Labor for User Documentation (A16)


> Belongs to wave: **wave-3** (no file overlap with flows-package-plan-c, can run in parallel; executed by the main agent — files are inside the `yate/` package).

> Source: review A16.


## I. Input


- Two staging points: `yate/docs/` (4 topics × bilingual: extensions / lsp / themes / yaterc, for off-site reading) and `yate/resources/manual.en.md` (75.32 KB) / `manual.zh.md` (72.32 KB) (rendered in-app, distributed with the wheel, confirmed packaged per pyproject:163 comment);

- Overlap instance: `resources/manual.zh.md:932-947` and `docs/themes.zh.md:96-120` each explain theme template usage once;

- Constraints: the manual is a hard requirement for **offline reading** in-app and cannot be reduced to links; bilingual pairing is a hard constraint (doc-conventions §三).


## II. Exclusive File List


1. `yate/docs/README.md` (new, will enter the wheel via hatchling — content written as bilingual brief notes aimed at "source tree readers", harmless)

2. `yate/docs/themes.en.md` / `themes.zh.md` (add a source declaration to the header of the theme template section, content not rewritten)

3. `yate/resources/manual.en.md` / `manual.zh.md` (add a source declaration to the header of the theme template section, content not rewritten)


## III. Specific Changes


Division of labor finalized (single authoritative declaration, content not merged):

- `yate/docs/` = **authoritative for off-site reading** (GitHub/Gitee rendering, externally linkable);

- `yate/resources/manual.*.md` = **authoritative for in-app** (`:help` manual rendering, offline-capable, packaged per release);

- The theme template section is allowed to coexist in both places (offline requirement), but each adds a one-line source declaration cross-referencing the other, eliminating "overlap with no owner".


Specific landing points:

1. `docs/README.md`: bilingual (two sections in the same file) describing the division of labor above + the four-topic list + "use `:help` to read the manual in-app";

2. `docs/themes.*.md` theme template section (en around :96 / zh :96-120) — insert a blockquote at the header:

   > For the in-app offline version, see the `:help` manual (`yate/resources/manual.*.md`) section of the same name; if the two differ, the authoritative scope declared by each side prevails — this file is the off-site authority.

3. `manual.*.md` theme template section (zh :932-947 / en corresponding section) — insert the corresponding declaration at the header (this file is the in-app authority; the off-site version is at the repo `yate/docs/themes.*.md`).


Declaration wording should follow a unified bilingual style when executed; do not rewrite any body text or alter section structure (to avoid conflicts with future updates to the two files).


## IV. Verification Plan


- Pure documentation change, exempt from pyright / pytest per misc-rules §三.

- Manual verification:

  1. Bilingual pairing check — `docs/README.md` and the two en/zh declarations all appear in pairs (doc-conventions §三);

  2. `Select-String -Path yate\docs\themes.*.md,yate\resources\manual.*.md -Pattern "权威"` (or the corresponding English "authoritative") to confirm all 4 declarations are present;

  3. Spot-check in-app rendering: after running `.venv\Scripts\python.exe -m yate`, open the manual via `:help` and confirm the theme section displays normally (the declaration is a plain blockquote and does not break Markdown rendering).


## V. Risk and Rollback


- Risk: extremely low; the only point to note is that the manual file is packaged into the wheel, so the declaration text is published along with it (expected).

- Rollback: revert the single commit.
