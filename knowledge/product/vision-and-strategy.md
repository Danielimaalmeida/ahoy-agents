# FIO Vision and Strategy

**Version:** 0.1 (draft, pending product owner review)
**Reviewed:** 2026-11-02

## Purpose

Why FIO exists, what it is for, and where it is heading. Read this before you draft, refine or plan a story whose
value or scope is not obvious from the Jira issue alone. For the business rules FIO enforces, read
`knowledge/system/business-context.md`. For terms, read `knowledge/system/glossary.md`.

Citations: `[C:<id>]` is a Confluence page,
`https://atc.acmegroup.net/confluence/pages/viewpage.action?pageId=<id>`. A bare key such as `R3DA-9458` is a Jira
issue. Statements marked **(unconfirmed)** come from a single source or from inference, and need a person to confirm
them before you rely on them.

## In one sentence

FIO (Factory Information Organiser, formerly CDM) is the ACME system where production planners create, approve and
maintain the object-oriented **facility model**: master data, the electrical structure, the mechanical structure,
articles and documents. Other systems consume this model, from FactoryVerse's 3D tools in planning (ItO) to
maintenance and shop-floor systems in operations (OtD).

## The problem FIO solves

The information about a production facility used to be spread across separate files for each order: electrical
plans, design drawings, BOMs in several formats, layout files and CAD. The data was not object-oriented. One
component, such as a drive motor, appeared in the electrical plan, a spare-parts BOM and a CAD model under
inconsistent names. Nobody could tell reliably which objects a facility consists of, and machines could not process
the data. [C:1957000818]

The original idea (2022, business department TV-D-9RG) was to turn these documentation files into one
object-oriented model, a knowledge graph. In that model every facility object is a node, and the views of each
planning discipline (electrical, mechanical) are linked. [C:1957000818]

## Mission

> "We help ACME employees who work in planning and maintaining facilities achieve easy access to good quality enriched
> data by providing a user friendly tool to create and view the holistic facility model." [C:6883968957]

## Ambition

Confirmed by the product side on 2026-11-02:

> FIO is the single source of truth for facility structure data. Planners create it in ItO; FIO hands it over,
> checked and release-ready, to the OtD systems that operate and maintain the plant.

The business already describes FIO as "the central application to capture, maintain and release facility
information" [C:9011636528]. Consumers outside FactoryVerse call it "the single source of truth for factory
infrastructure data" [C:8303904928].

## Value

- **For planners:** one overview of every facility, with responsible persons, an approval workflow and a quality
  indicator, instead of scattered files. [C:9011636528]
- **For maintenance and operations (OtD):** facility structures and BOMs flow to SAP maintenance through PANTHER and
  no longer need to be typed in by hand. This also removes the need for costly SAP BNAC licences. See
  `otd-bridge.md`. [C:7485308752] `R3DA-9458`
- **For the virtual factory (FactoryVerse):** 3D tools such as FactoryExplorer and FactoryViewer can link 3D objects
  to real facility data, through AKZ identifiers and points of interest. See `ecosystem-factoryverse.md`.
- **For AI:** machine-readable facility data is a basis for planning assistants and smart maintenance. FIO already
  exposes its data to AI assistants through its MCP server. [C:1957000818] [C:8737415223]
- **For purchasing and standardisation:** ADM article usage metrics and prices across facilities give leverage in
  negotiations. [C:8858273534]

**FIO's KPI is the number of facilities in FIO.** A Grafana dashboard tracks its growth (decided 2026-11-02,
Product side). FIO measures no other outcome KPI, such as time saved or a data-quality percentage. FactoryVerse
measures adoption per application but has no FIO entry. [C:6169229915]

## Strategic direction 2026–2027

The pillars below are reconstructed from the refinement notes, milestone scoping and the requirements register.
No published FIO roadmap page exists yet (see `roadmap.md`). **(unconfirmed as an official strategy)**

1. **Planning foundation in ItO.** FIO is the master-data and metadata hub of FactoryVerse Stream 2 "Source Data
   Supply & Quality". It supplies the facility hierarchy, AKZ and the electrical and mechanical structures that the
   3D planning tools use.
2. **Bridge to OtD.** FIO supplies PANTHER/PAM and Shopfloor.Digital with release-ready structures. These are the
   FactoryVerse milestones for 2027 (MS01/2027 PAM, MS02/2027 SF.D). The fixed date is that the SAP BNAC licences
   end on 30 April 2027. Priority order: PANTHER first, Shopfloor.Digital second, then PRISMA.
3. **Documents on the technical object.** FIO stores documents classified per VDI 2770 along the facility structure,
   for Smart Maintainer. Audit-proof archiving in ECM follows in 2027.
4. **AI-ready data.** The FIO MCP server, the FactoryExplorer chatbot integration and AKZ label recognition in scans
   all use FIO as their trusted facility source.
5. **Rollout and scale.** More plants, bulk onboarding imports, and API performance and capacity that can serve bulk
   machine consumers.

## Positioning decisions

| Date | Decision | Source |
| --- | --- | --- |
| 2026-09-29 | FIO is for **planning**: planners design future facilities. PANTHER/SAP is for **execution**: 24/7 maintenance, finance, OtD and Shopfloor.Digital. | [C:8904638590] |
| 2026 (requirements register) | OtD attributes (maintenance plant, work centre, planner group, cost centre and similar) are maintained in PANTHER, not in FIO. | [C:7805101635] |
| 2026 | PANTHER treats FIO as the source of truth for manufacturer, article number, quantity, description and ADM ID. | [C:8013401932] |
| 2026 | FIO itself is not an AI system in the sense of the EU AI Act. | [C:7308936962] |
| 2026-11-02 | FIO owns document storage on the technical object. SmartIH requested it and consumes it. | Product side, this repository |
| 2026-11-02 | FIO taking on OtD terms or part of the ItO→OtD translation is the intended future direction, **not yet decided**. | Product side, this repository |

## What FIO is not

- It is not a maintenance or ERP system. It does not hold SAP functional locations, equipment, maintenance plans or
  OtD attributes.
- It is not a 3D tool. 3D geometry lives in FactoryVerse (Nucleus/USD). FIO holds the metadata that 3D objects link to.
- It is not where centrally managed reference data originates. Regions, locations and buildings come from the Cloud
  Data Hub; technologies and suppliers come from ACME reference lists.

## History

| When | Event | Source |
| --- | --- | --- |
| 2022-01 | Business idea in DIFACO ("Digital Plant Model and Virtual Commissioning"), named CDM, Common Data Management | [C:1957000818] |
| 2025 | FactoryVerse milestone "CDM MVP" (`R3DA-5243`). The MVP shows a facility's electrical data, from an EPLAN upload, with one planner role. | [C:7136013013] [C:7307329093] |
| 2025-07 | OTHER_COMPANY creates the FIO Product Depot in R3DA | [C:7018459810] |
| 2025-10-20 | First PROD release (`FIO_G_25_13_1`, "CDM Product") | [C:7018459810] |
| 2026 H1 | Mechanical structure (`R3DA-6264`) and ADM enrichment of the electrical structure (`R3DA-6266`) | [C:7136013013] |
| 2026-02 | Kick-off of PAM@FIO, the integration with OtD maintenance | [C:7901112609] |
| 2026-05 | FIO MCP server for AI assistants | `fio-mcp-server` |
| 2026-06-30 | Ready for OtD flag and the reduced structure API delivered (`R3DA-10655`) | `R3DA-10655` |
| 2026-10 | CQCOPSD architecture review of APP-34194 "Factory Information Organiser 1.0"; BOM endpoint for PANTHER (`R3DA-13270`) | [C:8737415223] |

## Product identity

| Item | Value |
| --- | --- |
| Name | Factory Information Organiser (FIO). Formerly CDM, Common Data Management. |
| ConnectIT | APP-34194 |
| IT compliance (YPA) | YPA-07010. The FIO team answers only for this YPA, not for the parent sub-product's (YPA-11868). |
| ACME IT product | Factory Planning & Digital Twin (SWP-2206), sub-product Source & Meta Data Integration (SWP-4852) |
| Environments | PROD `fio.acmegroup.net`, INT `fio-int.acmegroup.net` |
| Release naming | `FIO_G_<YY>_<sprint>_1`, about every three weeks; PROD follows TEST/INT by two weeks |
| Development team | OTHER_COMPANY "The Guardians" (Porto) |
| Ownership | OTHER_COMPANY is responsible for FIO. OTHER_COMPANY built it from scratch, so it fulfils the FPDT 2026 target "transition 1 sub-product to OTHER_COMPANY ownership" [C:7494513025] (confirmed 2026-11-02) |
| Legacy names still in use | Repository names were `r3da_appx_*` before the move to `enterprise.ghe.com/fio`; the Jira release component `CDM`, the ConnectIT name, Java package `com.acme.ito` |

## Open questions

- Is there an official FIO roadmap or vision for 2027 (outside the Jira Portfolio plan)?
