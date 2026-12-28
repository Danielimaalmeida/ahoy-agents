# FIO Users and Stakeholders

**Version:** 0.1 (draft, pending product owner review)
**Reviewed:** 2026-11-02

## Purpose

This page covers who uses FIO, who depends on it and who decides about it. Read it when a story needs a persona, a
user group or a stakeholder to consult. The binding permissions are in `knowledge/system/business-context.md`.

The page names org units and roles, not people: names go out of date, and they are personal data. Look up the
current person in Confluence or Jira when you need one. Citations follow `vision-and-strategy.md`.

## Personas

| Persona | Who | Goals in FIO | Source |
| --- | --- | --- | --- |
| **Planner** (facility responsible) | A production or technology planner, often working with a supplier | Create facilities early, keep the structure plan, layout and electrical and mechanical structures complete, and submit them for approval | [C:8360899052] |
| **Business Admin** (German: "Fachlicher Koordinator") | The coordinator for one or more technology-location combinations | Approve or reject facilities, keep data quality in their area, and act with the same permissions as a facility responsible | [C:8360899052] [C:9011636528] `R3DA-13996` `R3DA-14093` |
| **Administrator** | The FIO product team or operations | Manage any facility | [C:7020022587] |
| **Reader** | Any ACME employee with access | Look up facilities and their structures | [C:9011636528] |
| **Maintenance planner** (IH-Planer), *indirect* | OtD maintenance | Receive release-ready structures in SAP through PANTHER | [C:7901112609] |
| **Machine consumer** | PANTHER, SDM, MCP clients, importers | Read stable, versioned data at volume | [C:8303904928] |

There are about 1,000 user accounts, an estimate from the IAM concept [C:7020022587]. FIO has no adoption KPI; its KPI
is the number of facilities in FIO.

The detailed personas are on the Figma board "[FIO] Discovery". Its content has not been extracted.

### Role model

The current role model is the one in the **IAM concept**, which the code enforces: User, Business Admin and
Administrator. [C:7020022587] It was confirmed on 2026-11-02. `knowledge/system/business-context.md` holds the
binding permissions.

Other Confluence pages describe older or draft models; do not use them:

- The draft landing page lists "Fachlicher Koordinator", which is the German name for Business Admin, and
  "Fachbereichsadmin", which is not a FIO role. [C:9011636528]
- The personas page names Planner and Business Admin. Those are personas, not roles. [C:8360899052]

## Stakeholders

| Group | Interest in FIO | Where they show up |
| --- | --- | --- |
| **FIO business side, TV-D-9RG** (production planning, digital plant model) | Owns the business requirements and the FIO roles. Runs business refinement. | Business Refinement Notes; DIFACO space |
| **FPDT / FactoryVerse leadership** (TV-D-9, FG-44x) | Milestones, budget, the platform direction | VIRTU milestones; FPDT workshops |
| **OTHER_COMPANY The Guardians** (Porto) | Builds and runs FIO | R3DA sprints, Tech Refinement Notes |
| **OTHER_COMPANY_Atomics** | Owns the FactoryExplorer FIO extension | VIRTU feature page |
| **Other Stream 2 teams** (FPM / Bimmers, ADM) | Shared source-data quality; article data | Stream 2 |
| **PAM / PANTHER** (TV-D-33, IT FG-754, SMARTIHS) | Release-ready structures, articles and BOMs for SAP | ASSETM and SMARTIHS spaces; `INSTANDH-3409` |
| **Shopfloor.Digital** (SF.D cluster) | Facilities and electrical structures for shop-floor apps | DSHOPFLOOR, SFDPSTI |
| **Smart Maintainer / SmartIH** (MT-451) | Documents along the technical object | Requirements register |
| **PLUTO / TP-3** | As-is facility data for G63 | FPDT sync 2026-10-27 |
| **Technology planners**: TKB (body shop), TOF (paint shop) and others | Day-to-day requirements: article search, warnings, imports | Requirements register; refinement |
| **Plants** | Rollout and onboarding | See below |

### Key contacts

These are the only personal names in the knowledge base (decided 2026-11-02). Everything else stays at org-unit
level. Check the names before relying on them: people change roles.

| Role | Name | Ask about |
| --- | --- | --- |
| Product Owner (business) | Stephan Purr | Product direction, priorities, business decisions |
| IT Product Owner | Sebastian Krenz | IT direction, architecture, compliance |
| FIO specialist, Regensburg | Sebastian Froehlich | Technical detail: PRISMA integration, mechanical structures |

## Plants and rollout

- **SAS push is live** (from Shopfloor.Digital) for Oxford, Leipzig and Rosslyn. [C:7308936962]
- **Onboarding in progress**: Spartanburg TKB (about 550 facilities). [C:8753529886]
- **Requested**: new parsers for Hams Hall and Steyr; requirements from TKB Regensburg and TKB Oxford. [C:7805101635]
- **Proposed**: Spartanburg G63 (TOF paint shop south, TKB open) as the as-is source for PLUTO. [C:9059033530]
- **Scale**: a plant has up to about 800 facilities, and one structure up to about 200,000 nodes. [C:7308936962]

## Where decisions are made

| Forum | Cadence | Decides |
| --- | --- | --- |
| FIO Business Refinement | Weekly | Business scope and priorities, answers to the business's questions |
| FIO Tech Refinement | Weekly | Technical approach, consumer contracts |
| FPDT / FactoryVerse milestone planning and workshops | Quarterly | Milestones, sagas, cross-stream priorities |
| Prime ItO Alignment and Refinement | Four times a year / monthly | Cross-domain priorities and ownership ("Verortung") |
| Plan and delivery gates (Ahoy) | Per story | Approval of an implementation plan and acceptance of a delivery |
