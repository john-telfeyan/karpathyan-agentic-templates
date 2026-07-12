# Knowledge Wiki — Master Index

**Start here.** This is the master index of every wiki page and how they relate.
It implements Andrej Karpathy's LLM-wiki pattern: `../raw/` (frozen sources) →
this `wiki/` folder (processed knowledge) → this index, with `INGEST_LOG.md`
recording each ingest.

## The three layers

- **`../raw/`** — immutable source documents. Never edit; treat as frozen inputs.
- **`./` (this `wiki/` folder)** — processed knowledge. One markdown page per concept,
  cross-linked with `[[page-name]]` (the filename without `.md`).
- **`INDEX.md`** (this file) — the map: every page, its one-line summary, and the
  relationship map below.
- **`INGEST_LOG.md`** — append-only log of every ingest (a raw source turned into wiki pages).

## How to search (answer a question)

1. Scan the page table below.
2. Open the relevant sibling `*.md` page in this folder and follow its `[[links]]`.
3. Open `../raw/` or the code only to verify a detail the wiki is missing.

## How to update (after a change)

1. Find the affected page(s) via this index.
2. Update the page to match the new source of truth (code wins; if they disagree,
   the wiki is stale — fix it).
3. Update this index if a page was added/removed or a relationship changed.
4. Append one line to `INGEST_LOG.md`.

## Related: the skills library

Long-form *procedures* (playbooks, checklists, workflows) don't live in the wiki —
they live as skills in `.claude/skills/`, which Claude Code loads on demand.
The wiki holds *knowledge*; skills hold *methods*. To create a skill, copy
`.claude/skills/template-skill/` or invoke the `skill-creator` skill.

## Pages

| Page | Summary |
|---|---|
| [[The-Complete-Guide-to-Building-Skill-for-Claude]] | Anthropic's full guide to authoring skills: anatomy, progressive disclosure, descriptions, testing. Read before writing a new skill. |
| `schema_maps/schema_template.md` | Fill-in template for documenting a data table (identity, semantics, grain, field-by-field map). Copy per dataset. |

## Relationship map

_Describe how the pages connect as the wiki grows (which concepts depend on which)._
