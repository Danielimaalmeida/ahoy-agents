# R3DA FIO Ahoy Workspace

Shared, versioned agents and guidance for the software development team's agentic AI workflow. This repository stores agent profiles, reusable skills, repository mappings, delivery process definitions, and curated knowledge. It does **not** contain the Ahoy harness, web application, or application implementation code.

![How it works](ahoy-harness.svg)

## Ahoy repositories

Ahoy's runtime and web interface live in separate repositories:

| Repository | Responsibility |
|---|---|
| [ahoy-frontend](https://enterprise.ghe.com/fio/ahoy-frontend) | Ahoy web frontend |
| [ahoy-backend](https://enterprise.ghe.com/fio/ahoy-backend) | Hosted Ahoy harness: orchestration, gates, delivery state, and agent execution |
| This repository | Agent profiles, reusable skills, mappings, and shared process and domain knowledge |

For installation, running Ahoy, deployment, and runtime tests, use the documentation in the frontend and harness repositories. There is no local Ahoy server or delivery CLI to run from this repository.

## What lives here

```text
.github/
  agents/                 Agent profiles and their phase-specific instructions
  skills/                 Reusable skills loaded by agents
  copilot-instructions.md Shared operating rules
knowledge/
  harness-manifest.md     Map of the environment: repositories, docs, boards, processes, owners
  INDEX.md                Entry point to shared knowledge
  repositories/           Agent-to-repository mappings and local conventions
  system/                 Repository inventory and business context
  integrations/           Jira and Confluence conventions
  process/                Delivery lifecycle, phase table, and state template
```

Start with the [harness manifest](knowledge/harness-manifest.md), the map of where each repository, document, board and process is and who owns it, then the [knowledge index](knowledge/INDEX.md). The [repository inventory](knowledge/system/repository-inventory.md) identifies the team's repositories, and the [agent mappings](knowledge/repositories/agent-mappings.md) define specialist ownership and repository-specific conventions. [Delegation](knowledge/process/delegation.md) says what an agent may do alone, when it must ask, and what only a person decides.

Application code, build configuration, and tests belong in their owning repositories. Those repositories' live instructions and conventions remain authoritative for implementation work.

## FIO cost forecasting

[Cost analyst](.github/agents/cost-analyst.agent.md) is a user-invocable, ad hoc agent for
infrastructure forecasts, budget-versus-actual comparisons, and sizing cost
scenarios. It combines 4Wheels Managed cloudroom consumption, separate management
fees, direct Azure costs, and tooling charges, with explicit shared-cost allocation.
It never changes infrastructure or approves spending.

Supply the forecast horizon, confirmed FIO cluster/cloudroom scope, and billing
exports or approved read-only API access. A historical workbook can be supplied
as a budget baseline. See the [4WM billing guide](knowledge/integrations/4wheels-billing.md)
for the API contract, publication lag, source limitations, and fee rules.
For live monthly retrieval, put `FOURWM_COOKIE` in a local, Git-ignored `.env`
at the repository root (the raw session Cookie header value, not curl syntax).
The helper loads it automatically; an existing environment variable overrides it.
the [retrieval skill](.github/skills/4wm-billing/SKILL.md) documents the bundled
Python helper. It retrieves three expected published months by default and
checks cloudroom access before fetching consumption reports.
Example: "Use the Cost analyst to forecast FIO's 2026 year-end costs and compare them with
fio_costs_2026.xlsx."

## How the harness uses this repository

When a story is created, the hosted harness pins a commit of this repository and uses its agent profiles, [phase table](knowledge/process/phases.tsv), and [state template](knowledge/process/state.template.json). The [delivery phase definitions](knowledge/process/delivery-phases.md) describe each actor's responsibilities and the gates between them.

The harness owns routing, gate execution, story state, pushes, pull requests, and spend. Agents perform only their assigned phase and write only the artifacts their profiles permit. Paths such as `specs/<STORY-ID>/state.json` in agent instructions refer to the execution workspace supplied by the harness, not to delivery records maintained in this repository.

The delivery flow is:

1. **Intake:** The Intake analyst validates an existing Jira issue and persists its source snapshot.
2. **Planning:** The Planner defines scope, work packages, specialist ownership, and evidence for each acceptance criterion.
3. **Plan review:** A person approves the plan, sends it back, or rejects it.
4. **Implementation:** Specialists change and verify code in the owning repositories; the harness pushes branches and opens pull requests.
5. **Pull request review:** The Reviewer checks the changes and evidence for every acceptance criterion.
6. **Delivery gate:** A person accepts the delivery or sends it back. Agents never approve or merge pull requests.

See the [delivery phase definitions](knowledge/process/delivery-phases.md) for rework, blocking conditions, and routing details.

> A gate is only a gate if at least one of its inputs comes from somewhere the agent does not control.

Agents do not run their own gates or advance a story's phase. Human approval is required for both the plan and the delivery; silence is never approval.

## Maintaining agents and guidance

Follow [.github/copilot-instructions.md](.github/copilot-instructions.md) when updating this repository.

- Keep shared process and reusable guidance here; keep repository-specific implementation details in the owning repository.
- Select specialists from the registered mappings rather than guessing ownership.
- Keep the phase definitions and their machine-readable table in sync.
- Treat agent artifact paths, state fields, verification anchors, and handoff formats as contracts consumed by the harness. Coordinate contract changes with the hosted harness repository; a prose-only change must preserve them.
- Do not commit credentials, delivery state, generated application artifacts, or local child-repository checkouts.
