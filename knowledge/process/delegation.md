# Delegation

Who decides what in a delivery: what an agent does alone, when it stops and asks, when Ahoy stops the story for a
person, and what only a person may do.

**Reviewed:** 2026-12-29

**Enforced by Ahoy** means Ahoy's code makes it so; **Instructed** means only a prompt or a page says so; **Not
covered** means nothing says it. Ahoy's behaviour is described in its [design][design] and [halts][halts]. Numbers are
defaults unless marked fixed, and each links to where it is set.

## 1. The agent decides alone

| Action or situation | Who decides | Guarantee |
| --- | --- | --- |
| How to build a work package within the approved plan, in its repository's checkout, with the tests the plan names | Implementer | Instructed |
| Which files a run writes: only those its phase allows. Any other write refuses the run (`run_output_violation`) | Ahoy | Enforced by Ahoy |
| Change YAML files directly in a child repository's `.github/workflows/` when the criteria need it. The publish job refuses any other `.github/` change | Implementer | Enforced by Ahoy |
| Which repositories and specialists a work package needs, from the [agent mappings](../repositories/agent-mappings.md). A repository with no mapping stops the plan as `BLOCKED` | Planner | Instructed |
| Whether each acceptance criterion is met. Findings of medium severity or above go back as rework | Reviewer | Instructed |
| Act on Copilot's pull request comments: they enter each review round by themselves | Reviewer | Enforced by Ahoy |
| Send a run back to its agent when it went over its cap, ran out of time, left no pull request, or missed the planned test anchors: at most 2 times per phase and cause (fixed, [repair.ts][repair]), then halt | Ahoy | Enforced by Ahoy |
| Fix red CI: at most 2 fixes per rework round and repository (fixed, [ci-fix-ceiling.ts][ci]), then the story is `blocked` | Implementer, sent by Ahoy | Enforced by Ahoy |
| Start a defect story by itself, only if a team admin turned defect watch on (off by default), within its caps on AIU, starts per day and open stories (Team settings › Defects, [configuration][config-doc]). Both human gates still apply | Ahoy | Enforced by Ahoy |
| Propose changes to the [business rules](../system/business-context.md) and [lessons](lessons.md), as a pull request to this repository, when Business-rule review is on (Team settings › Agents) | Knowledge keeper | Enforced by Ahoy |

## 2. The agent stops and asks

| Action or situation | Who decides | Guarantee |
| --- | --- | --- |
| Requested behaviour, scope, ownership or a source fact is uncertain: ask or report it, never assume ([instructions](../../.github/copilot-instructions.md)) | A person answers | Instructed |
| The planner has questions: it asks them with `ask_person` and stops. The next planning run starts with the answers. Only planning runs get this tool | A person answers | Enforced by Ahoy |
| An implementer cannot go on without a decision: it reports `blocked` with its question, and Ahoy halts the story | A person | Enforced by Ahoy |
| The reviewer cannot judge: it reports `BLOCKED`, and Ahoy halts the story | A person | Enforced by Ahoy |
| The Jira issue changed after intake: the agent says so, and the story goes back through intake and plan approval | A person | Instructed |
| An ad hoc agent that writes to Jira or Confluence (story writer, notes writer, docs keeper) shows its draft and writes only after the person confirms | The person using it | Instructed |

## 3. Ahoy stops the story and a person decides

| Situation | Who decides | Guarantee |
| --- | --- | --- |
| The plan is ready: gate `plan_accepted`. Approve, send back with a reason, or reject | A person | Enforced by Ahoy |
| The delivery is ready: gate `delivery_accepted`. Accept or send back | A person | Enforced by Ahoy |
| The story's AIU budget is spent (`budget_exhausted`). Only a person can give it more | A person | Enforced by Ahoy |
| A run is still over its AIU cap or time limit after its repairs. Per-phase defaults in [config.ts][config], set in Team settings › Phases | A person | Enforced by Ahoy |
| A repository reaches its rework ceiling: default 3 review rounds, per repository or story ([rework-ceiling.ts][rework]). The story is `blocked` | A person | Enforced by Ahoy |
| Red CI after its 2 fixes in a round. The story is `blocked` | A person | Enforced by Ahoy |
| A gate's artifact was sent back 4 times: the default revision ceiling ([story-state.ts][state]) halts it | A person | Enforced by Ahoy |
| A run wrote outside its allowed files (`run_output_violation`) | A person | Enforced by Ahoy |

## 4. Only a person may do it

| Action | Who decides | Guarantee |
| --- | --- | --- |
| Approve a plan or accept a delivery. Silence is never approval, and there is no automatic approval | A person, through Ahoy | Enforced by Ahoy |
| Merge a pull request Ahoy opened. Ahoy has no merge call; the implementation job holds no write token, and a separate publish job pushes the branch and opens the pull request | A person | Enforced by Ahoy |
| Merge or push when an agent runs outside Ahoy, in a person's own session | A person | Instructed |
| Raise a story's budget, rework ceiling or revision ceiling | A person | Enforced by Ahoy |
| Have agents act on people's pull request comments ("Assess comments", with the spend confirmed) | A person | Enforced by Ahoy |
| Change Team settings: phase caps, agents, defect watch | A team admin | Enforced by Ahoy |
| Merge a knowledge-review proposal. Rules and lessons count only once merged; Ahoy never changes this repository's default branch | A person | Enforced by Ahoy |
| Create a Jira issue from Ahoy. No Ahoy agent writes to Jira | A person | Enforced by Ahoy |
| Edit the FIO IT Security Documentation, the Product Depot root or the `ITGOV` content ([confluence.md](../integrations/confluence.md)) | Never through an agent | Instructed |
| Apply infrastructure changes. Agents validate Terraform and never apply it ([agent mappings](../repositories/agent-mappings.md)) | A person | Instructed |
| Push to `fio-ops` `develop` (TEST), which takes direct pushes with no pull request. Ahoy cannot deliver there | A person | Instructed |
| Commit a secret or credential | Never | Instructed |
| Release INT to PROD, with a Jira release and an ITSM change request, or roll a release back ([Deployment Plan][deploy]) | The DevOps team | Instructed |
| Decide which security finding to fix, and when | No team process yet | Not covered |

## Accountability

Whoever approves the plan or accepts the delivery answers for it, whoever or whatever wrote it. Ahoy records each
human decision with who made it and when ([delivery-phases.md](delivery-phases.md)), and commits credit the story's
owner as author ([design][design], D20). Responsibility is never delegated to an agent.

## Gaps

Rows that are only Instructed or Not covered, where a mistake would be hard to undo:

- **Secrets:** a committed credential must be rotated. Only instructions prevent it.
- **Terraform apply:** a wrong apply can destroy resources. Only the mapping's evidence rule forbids it.
- **Release or rollback to PROD:** only the Deployment Plan describes it; nothing stops a release without its Jira
  release, change request or backup.
- **Merge or push outside Ahoy:** a person's session holds their own token; only the instructions stop an agent merging.
- **Protected Confluence pages:** the docs keeper and notes writer hold page-write tools; only instructions keep them
  off the governance pages.
- **Direct pushes to `fio-ops` `develop`:** they reach TEST with no pull request and no review.

[deploy]: https://atc.acmegroup.net/confluence/spaces/R3DA/pages/7020022583/FIO+-+Deployment+Plan
[design]: https://enterprise.ghe.com/fio/ahoy-backend/blob/main/docs/design.md
[halts]: https://enterprise.ghe.com/fio/ahoy-backend/blob/main/docs/halts.md
[config-doc]: https://enterprise.ghe.com/fio/ahoy-backend/blob/main/docs/configuration.md
[config]: https://enterprise.ghe.com/fio/ahoy-backend/blob/main/packages/core/src/config.ts
[repair]: https://enterprise.ghe.com/fio/ahoy-backend/blob/main/packages/core/src/domain/repair.ts
[ci]: https://enterprise.ghe.com/fio/ahoy-backend/blob/main/packages/core/src/gates/ci-fix-ceiling.ts
[rework]: https://enterprise.ghe.com/fio/ahoy-backend/blob/main/packages/core/src/gates/rework-ceiling.ts
[state]: https://enterprise.ghe.com/fio/ahoy-backend/blob/main/packages/core/src/domain/story-state.ts
