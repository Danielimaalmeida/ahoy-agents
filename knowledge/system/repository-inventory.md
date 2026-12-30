# R3DA Repository Inventory

**Version:** 1.6
**Reviewed:** 2026-12-29

## Purpose

Provide concise routing context for the active R3DA child repositories. This inventory does not replace repository-local guidance.

| Canonical remote | URL | Role | Default branch | Feature team | Ownership |
| --- | --- | --- | --- | --- | --- |
| `fio/fio-frontend` | `https://enterprise.ghe.com/fio/fio-frontend` | Frontend application | `main` | `OTHER_COMPANY` | `The Guardians` |
| `fio/fio-backend` | `https://enterprise.ghe.com/fio/fio-backend` | Backend application | `main` | `OTHER_COMPANY` | `The Guardians` |
| `fio/ahoy-backend` | `https://enterprise.ghe.com/fio/ahoy-backend` | Ahoy control plane — backend API, reconciler, worker, and setup CLI | `main` | `OTHER_COMPANY` | `The Guardians` |
| `fio/ahoy-frontend` | `https://enterprise.ghe.com/fio/ahoy-frontend` | Ahoy web frontend application | `main` | `OTHER_COMPANY` | `The Guardians` |
| `fio/fio-ops` | `https://enterprise.ghe.com/fio/fio-ops` | GitOps deployment repository — Helm charts for TEST/INT/PROD, reconciled by the cluster's ArgoCD; also hosts cert-operator and External Secrets configuration | `main` (INT/PROD) · `develop` (TEST) [^ops] | `OTHER_COMPANY` | `The Guardians` |
| `fio/fio-infrastructure` | `https://enterprise.ghe.com/fio/fio-infrastructure` | Infrastructure as code | `main` | `OTHER_COMPANY` | `The Guardians` |
| `fio/fio-mcp-server` | `https://enterprise.ghe.com/fio/fio-mcp-server` | MCP integration server | `main` | `OTHER_COMPANY` | `The Guardians` |
| `fio/fio-import-job` | `https://enterprise.ghe.com/fio/fio-import-job` | Data import | `main` | `OTHER_COMPANY` | `The Guardians` |
| `fio/fio-reusable-workflows` | `https://enterprise.ghe.com/fio/fio-reusable-workflows` | Team workflow automation | `main` | `OTHER_COMPANY` | `The Guardians` |
| `fio/fio-factory-viewer` | `https://enterprise.ghe.com/fio/fio-factory-viewer` | FV POI manager background job | `main` | `OTHER_COMPANY` | `The Guardians` |
| `fio/fio-prisma` | `https://enterprise.ghe.com/fio/fio-prisma` | FIO Prisma importer service (Quarkus, read-only FIO database access) | `main` | `OTHER_COMPANY` | `The Guardians` |
| `fio/fio-import-facilities` | `https://enterprise.ghe.com/fio/fio-import-facilities` | Facilities data import script | `main` | `OTHER_COMPANY` | `The Guardians` |
| `fio/ahoy-evals` | `https://enterprise.ghe.com/fio/ahoy-evals` | Evals for the agents the Ahoy harness runs; not an Ahoy delivery target | `main` | `OTHER_COMPANY` | `The Guardians` |

[^ops]: `fio-ops` is the one repository here with two working lines. Day-to-day
TEST work is committed directly to `develop` with no pull request; INT and PROD
changes go via a pull request straight into `main`. Only the `main` line can carry
an Ahoy delivery, because the `child_ready` gate and the `pr` gate both require an
open pull request. See `knowledge/repositories/agent-mappings.md`.

## Planning context

The Planner must inspect the live target repository's `.github/copilot-instructions.md`, `.github/instructions/`, applicable `.github/skills/`, workflows/CI, manifests, README, and relevant source. This inventory is routing context, not a copy of those files.
