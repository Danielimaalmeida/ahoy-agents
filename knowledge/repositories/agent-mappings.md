# Agent-to-repository mapping

**Version:** 3.12
**Reviewed:** 2026-12-21

## Purpose

Register which agents own implementation, testing, and review work for each
child repository, so the Planner can route work packages without guessing at
ownership (operating rule 3).

This mapping is load-bearing. The Planner assigns a specialist agent per work
package from the names below, and the harness dispatches to whatever name it
finds in the plan. Agents come from one of two locations, indicated by the
`source` column in each repository's table:

- **Control-repo agents (`Ahoy .github/agents/ahoy-*.agent.md`):**
  `ahoy-frontend-developer`, `ahoy-ui-developer`, `ahoy-backend-developer`,
  `ahoy-node-developer`, and `ahoy-a11y-reviewer` live in this control
  repository (`fio/ahoy-agents-and-skills`) under `.github/agents/` and are
  injected into the child repository checkout at runtime by the implementation
  workflow (`ahoy-implement.yml`). They are **not** committed in child
  repositories' `.github/agents/` — planners must verify them in this control
  repository and must not expect them in child checkouts or block planning
  because they are absent there.
- **Repository-local agents (`.github/agents/...`):** agents without the `Ahoy`
  prefix (such as `security-remediation`, `gitops-implementer`,
  `gitops-manifest-validator`, `workflow-implementer`, and
  `terraform-implementer`) live in the owning child repository's
  `.github/agents/`.

A stale name means the harness dispatches to an agent that does not exist — so
refresh this mapping whenever a control-repo or repository-local agent file
changes, and treat the live files in their **owning** location (this control
repository for `Ahoy .github/agents/...`, the child repository for repo-local
`.github/agents/...`) as authoritative when they differ. The harness's prompt
carries the dispatch contract (work package, status vocabulary, handoff report,
and rules for questions); child repositories do not keep a local copy of it.

### Validation-only exception for non-runtime changes

Classify a work package by its changed artifacts before applying the normal
agent sequence. When a package is limited to workflows, composite actions,
helper scripts, manifests, Terraform, or repository configuration, validation
is the implementation work: use the repository-native YAML, schema, render,
contract, static, or formatting checks named in the repository section.

Do not add a test source file, test framework, test-only CI workflow, or
test-engineer package merely to satisfy `test_ids`, a review expectation, or a
generic "add tests" convention. This exception overrides a repository's
normal "always dispatch the test engineer" sequence when no application
runtime behavior is changed. Add automated tests only when the Jira
acceptance criteria, an existing harness/convention for that artifact, or a
demonstrated regression explicitly requires them. If new infrastructure would
be needed, record the validation gap or ask for clarification rather than
silently expanding scope.

Each repository section must supply everything the harness dispatch contract
needs to send: the plan alias, the GitHub slug, the default branch, the agents
with their phases, and the order they run in.

### Removal-only validation exception

The same validation-only rule applies to a package that only removes an unused
field, property, route, configuration key, dead mapping, or other artifact and
does not introduce replacement runtime behavior. The Planner must mark the
affected criterion `verification_mode: static_absence` when the proof is the
deletion plus static absence checks, or `native_validation` when an existing
compile, schema, migration, render, or repository-native check is the stronger
proof. The plan must record why a new executable test would be boilerplate and
name the replacement evidence in `verification_rationale`.

Do not add a test source file or a test-engineer package solely to make a
removal criterion look covered. A schema removal still needs migration-aware
native validation when the repository already has it; the exception removes
boilerplate endpoint/contract tests, not evidence of a migration that fails to
apply. If the removal changes runtime behavior, adds a replacement path, or
has a demonstrated regression, use `verification_mode: test` and the normal
specialist sequence.

---

## `fio-frontend`

| field | value |
|---|---|
| plan alias | `frontend` |
| slug | `enterprise.ghe.com/fio/fio-frontend` |
| default branch | `main` |
| branch prefix | `feature` \| `hotfix` \| `chore` \| `release` |

### Agents

| agent | source | phase | writes code | notes |
|---|---|---|---|---|
| `ahoy-frontend-developer` | Ahoy `.github/agents/ahoy-frontend-developer.agent.md` | `coding` | yes | Primary Angular implementation worker for scoped frontend work packages (Angular, Density, Figma). Owns first-pass tests for application behavior it implements, including the Playwright E2E; workflow/config-only packages use validation only. |
| `ahoy-a11y-reviewer` | Ahoy `.github/agents/ahoy-a11y-reviewer.agent.md` | `accessibility-verification` | **no** | Reports WCAG 2.2 AA findings. Review-only, no edit tool. Never assign a work package that requires code changes. |

The repository's own `frontend-engineer` agent
(`.github/agents/frontend-engineer.agent.md`) is **not** dispatched: it is the
interactive worker for a person working outside the Ahoy flow.

### Work package sequence

The Planner orders frontend work packages as:

1. `ahoy-frontend-developer` — implementation plus first-pass tests for runtime
   behavior, or native validation for workflow/config-only changes
2. `ahoy-a11y-reviewer` — whenever the work package changes user-facing UI

`open_pr: true` goes to the **last** work package in the sequence for this
repository. Note that `ahoy-a11y-reviewer` cannot open a pull request — it has no
edit or push capability — so when it is last, assign `open_pr: true` to the
preceding agent and dispatch the accessibility review afterwards, before
running the `child_ready` gate.

### Repository-specific evidence

Returns `density_evidence`, `figma_evidence` and `e2e_evidence` in addition to
the contract's required fields. Captain records these into
`child_repos[].evidence` verbatim without interpreting them.

### Accessibility ownership

This repository owns accessibility review for the delivery, pre-PR, where a
running app and browser inspection are available. The Ahoy `reviewer` therefore
does **not** cover accessibility; that remains `ahoy-a11y-reviewer`'s
responsibility.

---

## `fio-backend`

| field | value |
|---|---|
| plan alias | `backend` |
| slug | `enterprise.ghe.com/fio/fio-backend` |
| default branch | `main` |
| branch prefix | `feature` \| `hotfix` \| `release` |

### Agents

| agent | source | phase | writes code | notes |
|---|---|---|---|---|
| `ahoy-backend-developer` | Ahoy `.github/agents/ahoy-backend-developer.agent.md` | `implementation` | yes | Quarkus/Java implementation by layer (domain -> persistence -> service -> resource -> tests). Owns unit + `@QuarkusTest`/REST Assured (`*IT.java`) tests for runtime behavior it implements; workflow/config-only packages use validation only. Flags graph-performance evidence when AGE repository/query code changes. |
| `security-remediation` | `.github/agents/security-remediation.agent.md` | `security-remediation` | yes (fixes only) | Only in scope when a CVE/vulnerability finding exists. Follows Assess -> Analyze -> Act; requires graph-performance evidence if the fix touches AGE code. |

The repository's own `backend-engineer` agent
(`.github/agents/backend-engineer.agent.md`) is **not** dispatched: it is the
interactive worker for a person working outside the Ahoy flow. A repo-local
review agent was removed during the Ahoy alignment because its checklist
(architecture, code quality, DB/migrations, security, testing, Jira/PR
standards) was a pure diff/text review with no capability the Ahoy reviewer
lacks. Unlike `ahoy-a11y-reviewer` in the frontend repo, it needed no running
app or browser: the Ahoy `reviewer` already covers convention, boundaries,
craft, security and error paths. Do not reintroduce it — another reviewer on
the same diff is duplicated surface that drifts.

### Work package sequence

1. `ahoy-backend-developer` — implementation plus unit and `*IT.java`
   integration tests for runtime behavior, or native/static validation for
   workflow/config-only and removal-only changes
2. `security-remediation` — only when a CVE/vulnerability is in scope

There is no test-engineer step. Review is handled entirely by Ahoy's `reviewer`
after the pull request is open — not by a repo-local agent.

`open_pr: true` goes to the **last** work package in the sequence:
`ahoy-backend-developer` normally, or `security-remediation` when it is in
scope and last.

### Repository-specific evidence

Returns `graph_performance_evidence` in addition to the contract's required
fields whenever a performance-sensitive AGE path is touched (reading or
creating electrical/mechanical structures and elements, via AGE repositories,
`QueryBuilder`, `CypherFunctionCaller` or `GraphInsertDataGenerator`), as the
agent's own before/after check and not as a repository test; otherwise `N/A`
with the reason. Captain records
this into `child_repos[].evidence` verbatim without interpreting it.

---

## `fio-factory-viewer`

| field | value |
|---|---|
| plan alias | `factory-viewer` |
| slug | `enterprise.ghe.com/fio/fio-factory-viewer` |
| default branch | `main` |
| branch prefix | `feature` \| `hotfix` \| `release` |

### Agents

Same dispatched agents as `fio-backend` (`ahoy-backend-developer`,
`security-remediation`), applied to this job's Panache persistence and
FactoryViewer sync path. There is no AGE graph code here, so
`graph_performance_evidence` is always `not-applicable`.

| agent | source | phase | writes code | notes |
|---|---|---|---|---|
| `ahoy-backend-developer` | Ahoy `.github/agents/ahoy-backend-developer.agent.md` | `implementation` | yes | Quarkus/Java implementation by layer (entity/repository -> service -> FactoryViewer client -> job -> tests). Owns unit + `@QuarkusTest` coverage for observable sync behaviour; workflow/config-only packages use validation only. Does not add production Flyway migrations — this job consumes the shared CDM schema; test-only schema lives under `src/test/resources/db/testschema/`. |
| `security-remediation` | `.github/agents/security-remediation.agent.md` | `security-remediation` | yes (fixes only) | Only in scope when a CVE/vulnerability finding exists. Follows Assess -> Analyze -> Act. |

The repository's own `backend-engineer` agent
(`.github/agents/backend-engineer.agent.md`) is **not** dispatched: it is the
interactive worker for a person working outside the Ahoy flow. Review is
handled entirely by Ahoy's `reviewer` after the pull request is open — not by
a repo-local agent. See the `fio-backend` section for the full rationale.

### Work package sequence

1. `ahoy-backend-developer` — implementation plus its tests for runtime
   behavior, or native validation for workflow/config-only changes
2. `security-remediation` — only when a CVE/vulnerability is in scope

There is no test-engineer step. `open_pr: true` goes to the **last** work
package in the sequence: `ahoy-backend-developer` normally, or
`security-remediation` when it is in scope and last.

### Repository-specific evidence

Returns `graph_performance_evidence: not-applicable` (this job has no AGE
graph code) in addition to the contract's required fields. Captain records
this into `child_repos[].evidence` verbatim without interpreting it.

---

## `fio-prisma`

| field | value |
|---|---|
| plan alias | `prisma` |
| slug | `enterprise.ghe.com/fio/fio-prisma` |
| default branch | `main` |
| branch prefix | `feature` \| `hotfix` \| `release` |

### Agents

Same dispatched agents as `fio-backend` (`ahoy-backend-developer`,
`security-remediation`), applied to this Quarkus 3 / Java 21 service. It reads a
FIO database table with Hibernate ORM Panache and calls the FIO backend
(`fio-backend`) with a WEN machine-to-machine token. There is no AGE graph
code here, so `graph_performance_evidence` is always `not-applicable`.

| agent | source | phase | writes code | notes |
|---|---|---|---|---|
| `ahoy-backend-developer` | Ahoy `.github/agents/ahoy-backend-developer.agent.md` | `implementation` | yes | Quarkus/Java implementation by layer (entity/repository -> service -> REST client -> resource -> tests). Owns unit + `@QuarkusTest`/REST Assured/WireMock tests for runtime behavior it implements; workflow/config-only packages use validation only. **Read-only database:** this service has no Flyway and never creates, alters or drops schema (`quarkus.hibernate-orm.schema-management.strategy=none`); the schema is owned by `fio-backend`, so a change that needs a table, column or index is `blocked` and belongs in that repository. See the repo's `.github/skills/db-migrations/SKILL.md`. |
| `security-remediation` | `.github/agents/security-remediation.agent.md` | `security-remediation` | yes (fixes only) | Only in scope when a CVE/vulnerability finding exists. Follows Assess -> Analyze -> Act. |

The repository also carries `.github/agents/backend-engineer.agent.md` (and
`.github/agents/backend-engineer-incremental.agent.md`), autonomous end-to-end
engineers (retrieve the Jira story, open the pull request, resolve review
findings). They are **not** dispatched by Ahoy, because they do not follow the
harness dispatch contract; use them only for interactive work
outside the Ahoy delivery flow. Review is handled entirely by Ahoy's `reviewer`
after the pull request is open — not by a repo-local agent. See the
`fio-backend` section for the rationale.

### Work package sequence

1. `ahoy-backend-developer` — implementation plus its tests for runtime
   behavior, or native validation for workflow/config-only changes
2. `security-remediation` — only when a CVE/vulnerability is in scope

There is no test-engineer step. `open_pr: true` goes to the **last** work
package in the sequence: `ahoy-backend-developer` normally, or
`security-remediation` when it is in scope and last.

### Verification

Run `mvn verify -DskipITs=false`; integration tests need Docker (Testcontainers
Postgres) and WireMock stubs under `src/test/resources/mappings/`. Pull request
CI runs lint (Checkstyle), unit tests, integration tests and SonarQube.

### Repository-specific evidence

Returns `graph_performance_evidence: not-applicable` (no AGE graph code) in
addition to the contract's required fields. Captain records this into
`child_repos[].evidence` verbatim without interpreting it.

---

## `fio-import-job`

| field | value |
|---|---|
| plan alias | `import-job` |
| slug | `enterprise.ghe.com/fio/fio-import-job` |
| default branch | `main` |
| branch prefix | `feature` \| `hotfix` \| `release` |

### Agents

A Quarkus batch job (`@QuarkusMain` `MasterDataImporterInit`, no REST
endpoints) that runs two imports into the shared CDM PostgreSQL schema, one
after the other:

- **CDH:** regions, locations and buildings from CDH through AWS Athena
  (`AthenaRepository` -> `CDHImportService` -> `CDM*Repository`), with site IDs
  from the `fv-sites-*.csv` resources.
- **ADM:** articles from the ADM API's CSV export (`ADMClientService` ->
  `AdmCsvArticleParser` -> `AdmArticleImportService` -> `CDMArticleRepository`).

The schema belongs to `fio-backend`: this repository has no Flyway and
never adds or changes production schema. A change that needs a table, column
or index is `blocked` here and belongs in `fio-backend`. There is no AGE
graph code.

| agent | source | phase | writes code | notes |
|---|---|---|---|---|
| `ahoy-backend-developer` | Ahoy `.github/agents/ahoy-backend-developer.agent.md` | `implementation` | yes | Implements the work package and every test that proves it, following entity -> infrastructure (Athena / ADM client / CDM repository) -> service. The repository has no integration-test setup (no `@QuarkusTest`, Testcontainers or WireMock; Athena and the ADM API are external), so the evidence is Mockito + JUnit 5 unit tests at the service and parser seams, e.g. `CDHImportServiceTest`, `AdmArticleImportServiceTest`, `AdmCsvArticleParserTest`. Do not build integration infrastructure for a package. Workflow/config-only packages use validation only. |
| `security-remediation` | `.github/agents/security-remediation.agent.md` | `security-remediation` | yes (fixes only) | Only in scope when a CVE/vulnerability finding exists. Follows Assess -> Analyze -> Act. |

The repository's own `backend-engineer` agent is **not** dispatched: it is the
interactive worker for a person working outside the Ahoy flow. Review is
handled entirely by Ahoy's `reviewer` after the pull request is open — not by
a repo-local agent.

### Work package sequence

1. `ahoy-backend-developer` — implementation plus its tests for runtime
   behavior, or native validation for workflow/config-only changes
2. `security-remediation` — only when a CVE/vulnerability is in scope

There is no test-engineer step. `open_pr: true` goes to the **last** work
package in the sequence: `ahoy-backend-developer` normally, or
`security-remediation` when it is in scope and last.

### Verification

Run `./mvnw test` and `./mvnw checkstyle:check`. `./mvnw verify
-DskipITs=false` also runs the `*IT.java` suite, but the repository has none.
Pull request CI (`build.yml`) runs lint, unit tests and SonarQube.

### Repository-specific evidence

Returns `graph_performance_evidence: not-applicable` (no AGE graph code) in
addition to the contract's required fields. Captain records this into
`child_repos[].evidence` verbatim without interpreting it.

---

## `fio-mcp-server`

| field | value |
|---|---|
| plan alias | `mcp-server` |
| slug | `enterprise.ghe.com/fio/fio-mcp-server` |
| default branch | `main` |
| branch prefix | `feature` \| `hotfix` \| `release` |

### Agents

A stateless Quarkus MCP server (`quarkus-mcp-server-http`) that exposes FIO data
to AI assistants. `@Tool` methods in `com.acme.fio.mcp.tool` (`*McpTools`)
validate their input, call the FIO API through MicroProfile REST clients in
`client/` (each registers `AuthTokenForwardingFilter`), and format the result
with the builders in `util/`. There is no database, Flyway, Hibernate or AGE
graph code; a change the FIO API does not support yet is `blocked` here and
belongs in `fio-backend`.

| agent | source | phase | writes code | notes |
|---|---|---|---|---|
| `ahoy-backend-developer` | Ahoy `.github/agents/ahoy-backend-developer.agent.md` | `implementation` | yes | Implements the work package and every test that proves it, following dto -> client -> tool, per the repository's `add-mcp-tool` and `add-rest-client` skills. The repository has no integration-test setup (no `@QuarkusTest` or `*IT.java`; the FIO API is external), so the evidence is Mockito + JUnit 5 unit tests at the tool and util seams, e.g. `FacilityMcpToolsTest`, `McpOutputBuilderTest`. JaCoCo enforces 80% line and branch coverage. Do not build integration infrastructure for a package. Workflow/config-only packages use validation only. |
| `security-remediation` | `.github/agents/security-remediation.agent.md` | `security-remediation` | yes (fixes only) | Only in scope when a WIZ/AAA finding exists (dependency CVE, container image CVE, IaC misconfiguration, or code-level issue). Follows Triage -> Research -> Apply -> Verify -> Document. |

Review is handled entirely by Ahoy's `reviewer` after the pull request is
open — not by a repo-local agent.

### Work package sequence

1. `ahoy-backend-developer` — implementation plus its tests for runtime
   behavior, or native validation for workflow/config-only changes
2. `security-remediation` — only when a WIZ/AAA finding is in scope

There is no test-engineer step. `open_pr: true` goes to the **last** work
package in the sequence: `ahoy-backend-developer` normally, or
`security-remediation` when it is in scope and last.

### Verification

Run `./mvnw test` (includes the JaCoCo 80% line + branch check) and
`./mvnw checkstyle:check`. Pull request CI (`build.yml`) runs lint, unit tests
and SonarQube.

### Repository-specific evidence

Returns `graph_performance_evidence: not-applicable` (no AGE graph code) in
addition to the contract's required fields.

---

## `fio-ops`

`fio-ops` is the GitOps repository: Helm charts for all three
environments (TEST, INT, PROD), reconciled by the cluster's ArgoCD, plus the
cert-operator configuration that issues certificates and the External Secrets
configuration that pulls Terraform-provisioned secrets out of the key vault.
There is no application runtime to unit-test here — validation means proving the
rendered manifests are well-formed and that the intended value actually
changed, not exercising business logic. Most work is narrow and repetitive:
image tag bumps, ConfigMap env-var changes, ingress rule changes; less often a
chart is modified or a new one configured.

#### Two working lines — only one is Ahoy's

| line | environment | how work lands | Ahoy delivery? |
|---|---|---|---|
| `develop` | TEST | committed and pushed directly; no pull request | **no** |
| `main` | INT, PROD | pull request opened directly against `main` | **yes** |

This split is the single most important fact about routing into this
repository, and it is not a style preference — it is a hard capability
boundary: the `child_ready` gate will not pass a repository without an open
pull request with at least one green status check, and the `pr` gate
re-verifies the same. TEST-only work pushed straight to `develop` cannot reach
`ready` or `pr_review` and cannot be evidenced. **Ahoy deliveries into
`fio-ops` are scoped to the `main` line — INT and PROD.** TEST/`develop`
work stays with the interactive `ops-assistant` agent, outside the delivery
flow. The Planner must not plan a TEST-only work package into an Ahoy
delivery; if a story's ops change is TEST-only, say so and stop rather than
routing it here.

| field | value |
|---|---|
| plan alias | `ops` |
| slug | `enterprise.ghe.com/fio/fio-ops` |
| base branch for deliveries | `main` — never `develop`, per the boundary above |
| branch prefix | `gitops/<ticket_id>-<short-desc>` (no enforced convention pre-existed on `main`; this is the convention the two agents below use) |

#### Agents

| agent | source | phase | writes code | notes |
|---|---|---|---|---|
| `gitops-implementer` | `.github/agents/gitops-implementer.agent.md` | `implementation` | yes | The workhorse. Image tag bumps in `values-<env>.yaml`, ConfigMap env-var changes, ingress rule changes, chart template edits, new-chart onboarding, and cert-operator / External Secrets manifest changes. Verifies which `values-<env>.yaml` files actually exist for the touched chart before assuming coverage — it is **not uniform** across charts (e.g. `fio-mcp-server` has only `values-test.yaml`; `fio-postgres-exporter` has no `values-test.yaml`; `fio-alerts` has no `values-int.yaml`). Runs `helm lint` / `helm template` per affected environment plus the manual security/limits/probes checklist in `.github/instructions/helm-charts.instructions.md`, and captures an ArgoCD diff when cluster access is available. |
| `gitops-manifest-validator` | `.github/agents/gitops-manifest-validator.agent.md` | `validation-hardening` | yes (validation only) | Conditional, not mandatory — dispatched only when a specific named gap exists: an unrendered environment overlay, a missed policy/checklist item, or a missing ArgoCD diff. Does not touch chart or values files; a values change discovered while closing a gap routes back to `gitops-implementer` via `remaining_gaps`. |
| `security-remediation` | not yet present in this repository | `security-remediation` | yes (fixes only) | Not yet built. Would only be in scope for a CVE or misconfiguration finding (image CVE, Helm/IaC misconfiguration, an External Secrets/cert-operator exposure), mirroring `fio-backend` and `fio-mcp-server`. Until it exists, route any such finding to `gitops-implementer` as a normal work package or stop `BLOCKED` and say so. |

No repo-local reviewer exists here, consistent with every other mapped
repository. Ahoy's `reviewer` covers security and failure modes — missing
resource limits, overly broad RBAC, unpinned or floating image tags, a secret
referenced but never provisioned, an ingress opened wider than intended — as
well as chart and manifest structure, naming, and consistency across the three
environment value sets.

`ops-assistant` (`.github/agents/ops-assistant.agent.md`) is left unchanged and not
dispatched by Captain — it is the correct tool for interactive TEST/`develop`
work, which Ahoy does not govern.

**A known CI gap to compensate for:** the only pull-request-triggered
workflow in this repository (`on-pull-request-opened.yml`) posts a Teams
notification and produces a passing status check, but runs no helm lint,
template, or schema validation. That check being green satisfies
the `child_ready` gate mechanically but proves nothing about the manifests —
all manifest validation must happen agent-side and be recorded as evidence,
never inferred from the PR's CI status.

#### Work package sequence

1. `gitops-implementer` — manifest/chart changes plus first-pass `helm lint` /
   `helm template` / checklist validation for each affected environment
2. `gitops-manifest-validator` — only when a specific validation gap is named
3. `security-remediation` — not yet built; only when a CVE or misconfiguration
   is in scope and the agent exists

`open_pr: true` goes to the last work package in the sequence, against `main`,
following the same rule as the other mapped repositories.

#### `test_ids` in a repository with no tests

This repository has no application test suite. the `child_ready` gate still
requires at least one acceptance criterion with a `test_ids` entry, and greps the
**changed lines of the pull request diff** for each `test_id` as a literal
string — it does not run anything. Which side of the diff counts follows the
criterion's `verification_mode`: `test` and `native_validation` must land on an
**added** line, while `static_absence` may match a **removed** one, because the
line that proves a deletion is a removed line. So the Planner assigns
`test_ids` here as the **literal asserted manifest value** the change must produce: the exact
image tag being deployed, the exact ConfigMap key introduced, the exact
ingress host/path added — not a test-file name. The assigned string must be
specific enough to be meaningful (`1.42.0` or
`ghcr.io/.../appx-backend:1.42.0`, not `tag`). A child that disagrees with an
assigned string reports it in `remaining_gaps` and uses it anyway — the
literal is binding per the harness dispatch contract.

#### Repository-specific evidence

Modeled on `graph_performance_evidence` in `fio-backend`:

| field | contents |
|---|---|
| `manifest_validation_evidence` | the `helm lint` / `helm template` / checklist commands actually run, and their results, per affected environment |
| `argocd_diff_evidence` | a rendered ArgoCD diff or dry-run against the target `Application`, or `N/A — no cluster access in session` when unavailable |
| `environments_touched` | which of TEST / INT / PROD this change actually affects, verified against which `values-<env>.yaml` files exist for the touched chart — never assumed |

Captain records all three into `child_repos[].evidence` verbatim without
interpreting them. Where cluster access is genuinely unavailable, the correct
status is `unverified`, not `ready` — this repository is the most likely place
in the estate for that status to be earned honestly, since ArgoCD access from
a delivery session is not guaranteed.

---

## `fio-reusable-workflows`

Reusable GitHub Actions workflows, composite actions, and helper scripts
consumed by the other Guardians repositories. There is no application runtime
and no test suite — validation means proving the YAML is well-formed and that
the assigned `workflow_call` contract actually changed.

| field | value |
|---|---|
| plan alias | `reusable-workflows` |
| slug | `enterprise.ghe.com/fio/fio-reusable-workflows` |
| default branch | `main` |
| branch prefix | `feature` \| `hotfix` \| `release` \| `chore` \| `docs` |

### Agents

| agent | source | phase | writes code | notes |
|---|---|---|---|---|
| `workflow-implementer` | `.github/agents/workflow-implementer.agent.md` | `implementation` | yes | The only dispatched agent. Owns reusable workflow / composite action / helper-script changes **and** first-pass validation in one pass. Scope is `.github/workflows/*.yml`, `.github/actions/**`, `.github/scripts/**`, and `README.md` when a public `workflow_call` contract changes. Must not add a test source file, test framework, or test-only workflow unless the Jira acceptance criteria or an existing repository harness explicitly requires it. |

There is **no** test-engineer, `security-remediation`, or repo-local reviewer.
The Planner must not invent one. Ahoy's `reviewer` reviews after the pull
request is open.

### Work package sequence

1. `workflow-implementer` — implementation plus first-pass YAML/`actionlint` /
   `workflow_call` contract validation; no new test infrastructure by default

`open_pr: true` goes to this agent — it is always last.

### `test_ids` in a repository with no tests

Same rule as `fio-ops`: the Planner assigns `test_ids` as the **literal
asserted workflow value** the change must produce — an exact job id,
`workflow_call` input/secret/output name, step id, reusable workflow filename,
or composite action input — not a test-file name. the `child_ready` gate greps
the pull request diff for those strings. Job ids and input names are often
shorter than the 8-character minimum the `plan` gate enforces, so qualify them
(`build-and-push`, `workflow_call.inputs.ref`) rather than assigning a bare
`build` or `ref`. The implementer proves them with existing
YAML/actionlint/contract validation; it does not create a JavaScript
test, shell test, or dedicated GitHub test workflow just to provide evidence.

### Repository-specific evidence

| field | contents |
|---|---|
| `workflow_validation_evidence` | YAML parse, `actionlint` if installed, `gh workflow` syntax check if possible, and confirmation of `on.workflow_call` inputs/secrets/outputs — commands actually run, never invented |

Captain records this into `child_repos[].evidence` verbatim without
interpreting it. If a required check could not run, the correct status is
`unverified`, not `ready`.

---

## `fio-infrastructure`

Infrastructure as code for CDM cloud resources (Azure + AWS) using Terraform
workspaces `test`, `int`, and `prod`, with state in Azure Storage. There is no
application runtime and no test suite — validation means `terraform fmt` /
`terraform validate` (and Checkov when installed) plus the assigned resource
address or tfvars key actually appearing in the diff. The agent never applies.

| field | value |
|---|---|
| plan alias | `terraform` |
| slug | `enterprise.ghe.com/fio/fio-infrastructure` |
| default branch | `main` |
| branch prefix | `feature` \| `hotfix` \| `release` \| `chore` \| `docs` |

### Agents

| agent | source | phase | writes code | notes |
|---|---|---|---|---|
| `terraform-implementer` | `.github/agents/terraform-implementer.agent.md` | `implementation` | yes | The only dispatched agent. Owns root `*.tf`, `modules/**`, `backend/*.tfvars`, env tfvars, and first-pass validation in one pass. May touch `.github/workflows/` or `README.md` only when the assigned package requires it. Never `terraform apply` / `destroy`. |

There is **no** test-engineer, `security-remediation`, or repo-local reviewer.
The Planner must not invent one. Ahoy's `reviewer` reviews after the pull
request is open.

### Work package sequence

1. `terraform-implementer` — implementation plus first-pass `terraform fmt` /
   `terraform validate` / Checkov (if installed)

`open_pr: true` goes to this agent — it is always last.

### `test_ids` in a repository with no tests

Same rule as `fio-ops`: the Planner assigns `test_ids` as the **literal
asserted Terraform value** the change must produce — an exact resource
address, variable name, output name, module name, workspace name, tfvars key,
or backend key — not a test-file name. the `child_ready` gate greps the pull
request diff for those strings.

### Repository-specific evidence

| field | contents |
|---|---|
| `terraform_validation_evidence` | `terraform fmt`, `terraform init -backend=false` + `terraform validate`, and Checkov if installed — commands actually run, never invented. Never includes apply. |

Captain records this into `child_repos[].evidence` verbatim without
interpreting it. Live Azure/AWS credentials are not required for `ready` when
fmt + validate succeeded. If validate cannot run, the correct status is
`unverified`, not `ready`.

---

## `ahoy-backend`

| field | value |
|---|---|
| plan alias | `ahoy-backend` |
| slug | `enterprise.ghe.com/fio/ahoy-backend` |
| default branch | `main` |
| branch prefix | `feature` \| `hotfix` \| `chore` \| `release` |
| sonar project | `fio_ahoy-backend` |

### Agents

| agent | source | phase | writes code | notes |
|---|---|---|---|---|
| `ahoy-node-developer` | Ahoy `.github/agents/ahoy-node-developer.agent.md` | `implementation` | yes | Node.js 24 / TypeScript ESM implementation worker across `packages/contracts`, `packages/core`, `apps/api`, `apps/reconciler`, `apps/worker`, `apps/setup-hosted`, and `tests/e2e`. Owns `node --test` unit and Postgres 17 DB tests (at `127.0.0.1:55432`, never skipped silently when DB code or migrations change), sequential SQL migrations in `packages/core/migrations/`, package boundary compliance (`scripts/check-boundaries.mjs`), OpenAPI contract sync (`openapi/ahoy-v1.yaml`), and Prettier formatting (`npm run format:check`); workflow/config-only packages use validation only. |

There is no test-engineer step or repo-local reviewer. Review is handled
entirely by Ahoy's `reviewer` after the pull request is open.

### Work package sequence

1. `ahoy-node-developer` — implementation plus unit and Postgres 17 DB tests
   for runtime behavior, or native/static validation for workflow/config-only
   and removal-only changes

`open_pr: true` goes to `ahoy-node-developer` — it is always last.

### Verification

Run `npm run build`, `npm run typecheck` (runs `scripts/check-boundaries.mjs`
and `tsc --noEmit` across every workspace), `npm test` (with Postgres 17
running at `127.0.0.1:55432` via `packages/core/scripts/dev-postgres.sh start`
whenever DB code or migrations are touched), and `npm run format:check`. Pull
request CI (`tests.yml`) runs build, typecheck/boundaries, tests against
Postgres 17 with coverage (`npm run test:coverage`), and SonarQube
(`fio_ahoy-backend`).

### Repository-specific evidence

No additional custom evidence fields beyond the contract's required fields.
`validation_commands` must record the exact build, typecheck/boundary,
`npm test` (confirming Postgres 17 DB tests ran rather than skipped whenever DB
code or migrations change), and `npm run format:check` results, plus OpenAPI
contract updates (`openapi/ahoy-v1.yaml`) when HTTP routes or payloads change.

---

## `ahoy-frontend`

| field | value |
|---|---|
| plan alias | `ahoy-frontend` |
| slug | `enterprise.ghe.com/fio/ahoy-frontend` |
| default branch | `main` |
| branch prefix | `feature` \| `hotfix` \| `chore` \| `release` |

### Agents

| agent | source | phase | writes code | notes |
|---|---|---|---|---|
| `ahoy-ui-developer` | Ahoy `.github/agents/ahoy-ui-developer.agent.md` | `coding` | yes | Angular 22 implementation worker for scoped `ahoy-frontend` work packages (standalone signals/OnPush, custom Ahoy design system in `src/app/ui/` and `styles/tokens.css`, strict TypeScript 6, layer boundaries, OpenAPI client types, WCAG 2.2 AA). Does not use ACME Density. Owns first-pass Vitest (`ng test --watch=false`) tests for application behavior it implements — and Playwright E2E only when specs exist or are explicitly requested (`playwright/tests/` does not exist yet); workflow/config-only packages use validation only. |
| `ahoy-a11y-reviewer` | Ahoy `.github/agents/ahoy-a11y-reviewer.agent.md` | `accessibility-verification` | **no** | Reports WCAG 2.2 AA findings against `docs/accessibility.md` (not ACME Density). Review-only, no edit tool. Never assign a work package that requires code changes. Static diff checks apply directly; if browser verification is needed in `ahoy-frontend`, note that this repo starts with `npm run mock:api` and `npm run start:local` (not `npm run start:keycloak`). |

Note: if Figma/browser design checks are enabled for `ahoy-frontend`, add
`ahoy-ui-developer` to `ui_agents` in Team settings › Figma.

### Work package sequence

The Planner orders `ahoy-frontend` work packages as:

1. `ahoy-ui-developer` — implementation plus first-pass Vitest tests for
   runtime behavior (and Playwright E2E only when specs exist or are requested),
   or native validation for workflow/config-only changes
2. `ahoy-a11y-reviewer` — whenever the work package changes user-facing UI

`open_pr: true` goes to the **last** work package in the sequence for this
repository. Note that `ahoy-a11y-reviewer` cannot open a pull request — it has
no edit or push capability — so when it is last, assign `open_pr: true` to the
preceding agent and dispatch the accessibility review afterwards, before
running the `child_ready` gate.

### Verification

Run `npm run build`, `npm run typecheck` (includes `scripts/check-boundaries.mjs`),
`npm run lint` (ESLint, Stylelint, and `npm run tokens:check`),
`npx ng test --watch=false` (Vitest via `ng test`), `npm run format`, and
`npm run api:check` (when `openapi/ahoy-v1.yaml` or `core/api` changes). Run
`npm run playwright` against `npm run mock:api` and `npm run start:local` only
when Playwright E2E specs exist or are requested (`playwright/tests/` does not
exist yet). Pull request CI runs linting, formatting, and Vitest coverage.

### Repository-specific evidence

`ahoy-frontend` uses its own custom Ahoy design system (`src/app/ui/`,
`styles/tokens.css`, `docs/design/design-system/`), **not** ACME Density — so
`density_evidence` does not apply and is not expected. `validation_commands`
must record the exact commands run (`npm run build`, `npm run typecheck`,
`npm run lint` including `tokens:check`, `npx ng test --watch=false`,
`npm run format`, and `npm run api:check` when OpenAPI/API files change).
Returns `figma_evidence` only when the story has a Figma design spec (ensure
`ahoy-ui-developer` is listed in `ui_agents` under Team settings › Figma when
Figma/browser design checks are enabled) and `e2e_evidence` only when
Playwright E2E specs exist or are explicitly requested for the work package.
Captain records any returned fields into `child_repos[].evidence` verbatim
without interpreting them.

### Accessibility ownership

This repository owns accessibility review for the delivery, pre-PR, against
`docs/accessibility.md` (WCAG 2.2 AA). The Ahoy `reviewer` therefore does
**not** cover accessibility; that remains `ahoy-a11y-reviewer`'s
responsibility.

---

## Repositories not yet mapped

These repositories exist in `knowledge/system/repository-inventory.md` but do
not have a phase-based agent (implementer / test-engineer / reviewer) that
conforms to the harness dispatch contract.
The Planner must stop as `BLOCKED` naming the missing mapping rather than
inventing an agent name or dispatching to a non-conforming agent, unless the
user explicitly asks to work in the repository outside the Ahoy delivery flow.

| repository | slug | what exists today | why it is not mapped |
|---|---|---|---|
| `fio-import-facilities` | `enterprise.ghe.com/fio/fio-import-facilities` | No `.github/` directory at all — a small standalone Node.js facilities-import script | No implementation, test, or review agent defined. |

Add a section per repository above, following the same shape as the mapped
repositories, once each gets a conforming agent set — following the same
shape: plan alias, slug, default branch, agents with phases and whether they
write code, work package sequence, and who may open the pull request.