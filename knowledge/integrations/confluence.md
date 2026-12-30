# Confluence integration conventions

## Routing

| Setting | Value |
| --- | --- |
| Space | `R3DA` |
| Business logic / product reference | [FIO - User Guide](https://atc.acmegroup.net/confluence/spaces/R3DA/pages/8255529813/FIO+-+User+Guide) |
| Product documentation | [FIO - Product Depot](https://atc.acmegroup.net/confluence/spaces/R3DA/pages/7018459796/FIO+-+Product+Depot) |
| Process reference | [Agile Working Model](https://atc.acmegroup.net/confluence/spaces/AWM/pages/236906918/Agile+Working+Model) (space `AWM`) |

## Product Depot

The Product Depot holds the manuals that back the product's YPA. Its
[Operations Manual](https://atc.acmegroup.net/confluence/spaces/R3DA/pages/7020022578/FIO+-+Operations+Manual)
subtree changes most often, as operational processes are documented or revised.

`.github/agents/awm-docs-keeper.agent.md` maintains these pages on request.
It updates existing pages only, and writes nothing without explicit human
authorization.

**Never touched, by any agent:**
[FIO - IT Security Documentation](https://atc.acmegroup.net/confluence/spaces/R3DA/pages/7020022589/FIO+-+IT+Security+Documentation),
the Product Depot root page, and the `ITGOV` master content included into it.

## Business refinement notes

Weekly working notes, not YPA manuals. `.github/agents/notes-writer.agent.md`
creates and updates them.

| Page | Role |
| --- | --- |
| [FIO Business Refinements](https://atc.acmegroup.net/confluence/spaces/R3DA/pages/8536997166/FIO+Business+Refinements) (`8536997166`) | Series root |
| `{YYYY} Q{n} Business Refinement Notes` | Quarter parent (child of the series root) |
| `FIO Business Refinement Notes - YYYY-MM-DD` | One meeting (child of the quarter parent) |

Shape is a two-column **Topics / Notes** table. The Notes writer drafts, confirms, then
creates. It may create a missing quarter parent; it does not delete, move, or
rename, and it does not invent meeting content.

## Sprint review pages (The Guardians)

Per-sprint review dashboard, not YPA manuals. The Notes writer clones the latest
Guardians page and retargets the Jira filters.

| Page | Role |
| --- | --- |
| [Sprints 2026](https://atc.acmegroup.net/confluence/spaces/R3DA/pages/7774160044/Sprints+2026) (`7774160044`) | Year root (find `Sprints 2027` live; do not create it) |
| `Sprint {YYYY}/{NN} Cycle {c}` | Shared R3DA sprint folder — already exists; the Notes writer must not create it |
| `{YYYY}/{NN} - The Guardians` | This team's page only |

Filters that change every sprint: sprint name (`{YYYY}/{NN} OTHER_COMPANY Guardians`),
numeric sprint id, and the created/resolution date window. Board buttons and
the sprint-health gadget board id stay. The Notes writer does not create other feature
teams' pages.

## Usage

The Intake analyst reads this page for product and business-logic context during Jira
story intake, per `.github/agents/intake-analyst.agent.md`, using the configured
Confluence MCP. Treat it as a pointer, not a copy: do not duplicate
its content into this repository. If the page moves or is replaced, update
the link here rather than adding a new file.

The exception is the curated product knowledge under `knowledge/product/`,
`knowledge/system/glossary.md` and `knowledge/system/integrations-map.md`. These
pages summarise strategy, ecosystem and integration facts that are spread
across many Confluence spaces. Each fact cites its page id, and each page has a
`Reviewed` date. They summarise and link; they do not mirror manuals or the
User Guide. When Confluence and a summary disagree, Confluence wins, and the
summary is corrected.
