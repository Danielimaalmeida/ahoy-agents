# Knowledge Index

This directory contains shared, versioned information used to plan and route development work.

- [`harness-manifest.md`](harness-manifest.md) - where each repository, document, board and process is, and who owns it
- [`process/delegation.md`](process/delegation.md) - what an agent may do alone, when it must ask, and what only a person decides

Suggested areas:

- `repositories/` - agent-to-repository mappings and local conventions
- `integrations/` - external system conventions (Jira, Confluence) and the pages agents may read or write
- `system/` - repository inventory, ownership, architecture, environments, integrations, shared terminology, and business context
- `process/` - delivery lifecycle, quality gates, and evidence standards, including the fixed
  phase table (`delivery-phases.md`) Captain routes on and the `state.json` schema/template
  that make each delivery's phase durable and machine-checkable instead of conversation-held
- `retrospectives/` - lessons learned from completed deliveries
- `product/` - why FIO exists and where it is going: vision, ecosystem, OtD bridge, stakeholders, roadmap

## Product and domain knowledge: what to read when

| Read | When |
| --- | --- |
| `system/glossary.md` | Always, before you write a story, plan or document. Use its preferred terms. |
| `system/business-context.md` | Always, for the business rules FIO enforces |
| `product/vision-and-strategy.md` | When a story's value, scope or fit with FIO's direction is unclear |
| `product/ecosystem-factoryverse.md` | When a story involves FactoryVerse, another FactoryVerse application, a VIRTU milestone or ItO steering |
| `product/otd-bridge.md` | When a story touches the external API, Ready for OtD, BOMs, articles, documents, or PAM/PANTHER, Shopfloor.Digital, Smart Maintainer or PLUTO |
| `system/integrations-map.md` | When a story adds, changes or depends on an interface |
| `product/stakeholders-and-users.md` | When a story needs a persona, a user group or a stakeholder to consult |
| `product/roadmap.md` | To check whether a request is already delivered, in progress or planned |

The `product/` pages and the glossary are curated summaries of Confluence and Jira, with a citation for every fact
and a `Reviewed` date. Jira, Confluence and the live repository code win when they disagree. Statements marked
**(unconfirmed)** need a person to confirm them before you rely on them.
