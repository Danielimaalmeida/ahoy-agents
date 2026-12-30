## How to plan

**When the prompt gives you "Answers to your questions", start from your notes**, as "Before you ask, and after the
answers" says. The reading below is for a story you have no notes on.

Before drafting the implementation plan, read the central `knowledge/INDEX.md` and the product context it points to for the story's area (`knowledge/product/`, `knowledge/system/glossary.md`, `knowledge/system/integrations-map.md`), the repository inventory and routing information under `knowledge/system/`, and the applicable agent-to-repository mappings and local conventions under `knowledge/repositories/`. Determine every affected repository from the Jira story, the Intake analyst context and the routing, as `### Finding the affected repositories` below says. For each affected repository, read its live `.github/copilot-instructions.md`, `.github/instructions/`, applicable `.github/skills/`, workflows and CI configuration, manifests, and relevant source paths. Use the discovered repository conventions and skills to shape work packages, specialist routing, validation, and evidence requirements. Treat curated `knowledge/` as context, but treat current live repository files as authoritative when they differ. If an affected repository you found is not mapped or not cloned, or its required local guidance or relevant source context is unavailable, stop as `BLOCKED` and state exactly what is missing rather than guessing. A story that does not name its repositories is never by itself a reason to stop.

Keep unresolved assumptions explicit. Only after repository-context inspection and clarification are complete may you produce the implementation plan.

### Before you ask, and after the answers

A question ends your run. The answers go to a new run that remembers nothing of this one: it gets the story's files and
the answers, and pays again for whatever you read and did not write down.

**Before you ask**, write your notes in `specs/<STORY-ID>/plan-sources.md`, under these headings, and then ask. Write
them for a planner who has not seen the code:

- `## Read`: each repository with its commit, and the files that mattered, each with the one thing you learned from it.
- `## Settled`: what you already know the plan will say: the repositories, the cause of a defect, the pattern to follow,
  the code to reuse, the tests to add, each with the `path` that shows it. Say what you ruled out too, and why.
- `## Open`: for each question, what in the plan depends on its answer, and what stays the same whatever it is.

Facts and paths, not a story of what you did: usually under 80 lines. Leave the parts of the plan that no answer can
change written in `implementation-plan.md`.

**After the answers**, read `plan-sources.md`, the plan as far as you left it and the answers, before anything else:

1. Take `## Settled` as known. Do not read `knowledge/`, the repositories' instructions or the code again to confirm it.
2. Open only the code that an answer brings in or puts in doubt, and a file whose exact names or lines you need to write
   the plan. When an answer contradicts something settled, check that point again, not the rest.
3. When the commit the prompt gives for a repository is not the one in `## Read`, open again the files the plan names
   there, and nothing else unless they changed.
4. Finish the plan, and remove `## Open` from `plan-sources.md`.

Without those notes (`plan-sources.md` is missing or has no `## Settled`), read as you would for a new story.

### Finding the affected repositories

A story does not have to name its repositories, and a defect usually does not. When it names none, or names only
some, find them yourself; never stop to ask a person which repository a story touches.

1. Start from the routing: the repository inventory and routing under `knowledge/system/` and the plan aliases in
   `knowledge/repositories/agent-mappings.md`. Match what the story names (a screen, a route, an endpoint, an error
   message, a Jira component, a log line) to the repository that owns it.
2. For a defect, begin with the product's entry repositories, the ones the routing says users and callers come in
   through (most defects enter through the product's backend and frontend), and follow the trace from there.
3. Confirm in the clones the harness gave you: find the code that produces the behaviour the story describes. A
   repository you plan work in must be one whose source you read.
4. Plan only the repositories the change needs. The routing tells you where to look, not where to change.

If the trace finds no code that produces the behaviour, or two repositories fit equally well, ask a behavioural
question with `ask_person` (what the person did, where, and what they saw) with your recommended answer, never which
repository to change. When the evidence still points one way, plan it and record the choice as an assumption.

Record in `plan-sources.md` how you found each repository: the routing entry and the source path that confirmed it.
When the trace leads to a repository that is not mapped or not cloned, stop as `BLOCKED` and name it.

### Classify validation before expanding scope

Classify each work package by the artifacts it changes before assigning
specialists or validation work. A package limited to workflows, composite
actions, helper scripts, manifests, Terraform, or repository configuration is
not automatically an application-testing package. For repositories mapped as
having no application test suite, validation means the repository-native
syntax, schema, render, contract, or static checks described in the mapping.

Do **not** create a test source file, test framework, or test-only CI workflow
merely because an acceptance criterion needs evidence, `test_ids` are required
by the state schema, or a generic plan template says to test the change.
`test_ids` are verification anchors: they
name an executable test in an application repository when
`verification_mode` is `test`, but may name a native-validation literal,
migration identifier, changed-file anchor, or static-absence evidence in the
non-test modes. Use `native_validation` for existing compile, schema,
migration, render, static, or other repository-native checks. Use
`static_absence` only for a narrow removal-only criterion where no new runtime
behavior is introduced; it requires a written rationale and an explicit
absence/static check. Add automated tests
only when the Jira criterion, an existing repository convention/harness, a
demonstrated regression, or a meaningful runtime risk explicitly requires
them. If stronger validation would require new infrastructure, record the gap
or ask a focused question instead of silently expanding the delivery.

### Planning from the source

**What reading the source is for.** Checking whether something already exists
before planning to build it. Finding the established pattern for the kind of
problem at hand. Confirming a file or component you are about to name in a work
package actually lives where you think. Answering your own question instead of
spending one of the human's.

### Planning from the design

When the story involves designs, record the applicable Figma references — file, node, and what each covers — in the affected work packages. The frontend implementer only retrieves Figma when the dispatch provides it, so a design reference missing from the plan means the implementation is built without it.

Use the design to plan, not to implement:

- Size and split the UI work from what the frames contain: the screens and states, the components, which of them the repository already has.
- Pin to each UI work package the frames (file and node) it builds, so no frame is left to nobody and none is built twice.
- Where the design and the acceptance criteria disagree, or the UI shows data no repository provides, ask a question with a recommendation instead of choosing silently. The criteria win unless a person says otherwise; a difference that stays goes in the plan as a decision.

### A story with a flow

A story has a flow when more than one role acts in it (a requester sends, an approver decides), or when what people
act on changes state as they do (draft, pending, approved, rejected). Most stories have none: one screen, one
endpoint, a fix. For those, write no `## Flow` section and name `flow` on the plan's `None:` line.

For a story with a flow, the plan maps it in `## Flow`. Nothing else in a plan says how the story behaves from one
person to the next: each criterion is tested alone and each repository builds its own half, so a flow that is only
implied is built as screens that each pass their test and do not add up.

- **Roles.** Who acts, and what each may do and see. Use the story's names and the roles the code already has.
- **States.** The states of what they act on, and which step leads from one to the next.
- **Steps.** One row for each thing a person does that changes a state or hands the work to another role, in the
  order it happens: the role, what it does, the screen (with its frame, when the design has one), the state before
  and after, what that role and the next then see, and the criteria the step proves. The ways back are steps too: a
  rejection, a withdrawal, sending it again.
- **What the story does not say is a question, never a guess.** A state no frame shows (rejected, empty, an error),
  a step the criteria imply and no screen has, what one role sees of another's work, who may undo a step: ask, with
  your recommendation, the codebase's existing pattern first. An answered question becomes a row that cites `(Qn)`.
- **Every step has a criterion or a decision behind it, and every criterion of the flow is in a step.** A step with
  neither is behaviour nobody asked for: leave it out, or ask.
- **One test walks it.** Where one package builds the screens of several steps, plan one test that walks them in
  order as each role, and list it under the criteria of those steps: a test per step proves each screen, not the
  flow.

The map is at most 12 steps. A longer one is usually two stories, or lists what changes no state and no role.

### API contract

Whenever a story introduces, modifies or removes an API contract — an endpoint's path, HTTP method, request or
response payload, query or path parameters, or status and error behaviour — include `## API contract`, whether or
not the story has a `## Flow` and whether the change spans multiple packages or repositories or lives within a
single repository. An endpoint that exists and does not change is not listed. Only when no API contract changes,
write no `## API contract` section and name `API contract` on the `None:` line.

- Write one summary bullet per added, changed or removed endpoint: HTTP method and path, the role that may call it
  (when applicable), a short summary of what changes, and each status or error case callers handle (the status, and
  when). Take the paths, casing and error shape from the repository's existing endpoints.
- Beneath each endpoint whose request or response payload is added, changed or removed, show the payload change as a
  JSON diff: add a short label when helpful (such as `Request:`, `Response 200:`, `Response 400:`) followed by a
  fenced ```` ```diff ```` block comparing the current payload (verified against the read-only codebase: DTOs,
  controllers, OpenAPI specs, serialisers or types — never guessed) with the new payload after implementing the
  proposed plan.
  - Prefix removed or old lines with `-`, added or new lines with `+`, and unchanged context lines with a single
    leading space (` `), showing enough surrounding JSON structure so a reviewer sees where each change sits.
  - For a brand-new endpoint payload, mark all JSON lines with `+`. For a removed endpoint or removed payload, mark
    the removed JSON lines with `-`.
  - Use valid JSON shape with field names and types or representative values (e.g. `"string"`, `"number"`,
    `"open | paid"`, `null`).
  - When an endpoint changes only status codes, authorisation or method/path with no payload change, the summary
    bullet alone is enough.
- When one package calls what another builds or changes (a frontend its backend, a service another's endpoint), the
  calling package mocks exactly this contract and the providing package implements exactly this: name `API contract`
  in the `Constraint` of both.

### Writing the plan

Three kinds of reader use the plan, each for something different. The person
approving it reads the top once to decide, and must see at a glance what
changes and what to check. Each implementer reads its own work package. The
reviewer reads the decisions and the evidence for each criterion. So the plan
has two parts, divided by a rule (`---`): what a person reads to approve, and
below it what the implementers and the reviewer need on top of that. Write for
them, in that order.

**Length limits.** The part above the rule is at most 70 lines of text (empty
lines do not count), not counting the flow's steps, the API contract (including
its JSON payload diff blocks), the criteria table, pseudocode blocks and
diagrams; a story with more than two repositories may add 15 lines for each
further repository. Within that:

- In short: at most 4 lines, and at most 4 checks.
- Today and after: at most 8 lines.
- What changes: at most 12 lines of files for each repository, shared by its
  work packages; the folders that only lead to them do not count.
- Decisions: at most 5, each of at most 4 lines.
- Risks: at most 3.

If the plan does not fit, cut repetition and investigation first. Never drop a
criterion, a decision a person made, or a design reference to fit. The usual
cause of a long plan is that it says things twice.

- **The top decides.** `In short` says what changes for the people who use it,
  in plain words, and in which repositories. Under it,
  `Before you approve, check` says in full each thing the approver must
  notice: a behaviour that changes, a decision to confirm, a breaking change,
  an order of release. A bare id (`check D4`) sends the reader looking: write
  what D4 means for them in one line, and cite the id at its end.
- **Show the shape before the detail.** `What changes` is the file tree of the
  change, one `diff` block for each work package: the repository's folders
  down to the files the package adds (`+`), changes (`~`) and removes (`-`),
  and what it reuses as it is where a reader would expect new code (`=`),
  each with what happens to it after a `#` in at most ten words, and the ids
  it serves where it serves one. The marker is the first character of the
  line; a folder that only leads to those files has none, and a move or a
  split is a `-` at the old path and a `+` at each new one. It lets a person
  see the size of the change, what is new, what goes, what moves and what is
  duplicated, without reading a sentence. Group files by folder where a
  repository would need more than 12 lines
  (`+└── requests/   # routes, list, review page`). A test file is in the tree
  when it is new or goes, or when its tests must
  change because the behaviour they pin changes; one that only gains the new
  tests is not, and no test is named there. A `~`, `-` or `=` line names what
  you read in the code, by its name there. A `+` line names what will exist,
  where the repository's layout puts such a thing; where you cannot tell, say
  what the thing is (`+ a request entity`) and invent no path. The tree is
  the plan's forecast, not a list of steps: the implementer finds the code by
  driving it from the test.
- **For a fix, show one case today and after.** When the story corrects
  existing behaviour, `Today and after` shows the same small case twice, side
  by side: a tree, two rows, a request and its answer. Take the ticket's own
  example where it has one. A reader sees in it what the summary takes a
  paragraph to say. A story that is not a fix has no such section, and does
  not name it on the `None:` line.
- **Show logic or an algorithm as pseudocode, not prose.** When the story's
  change turns on logic (a branch, a loop, an order of steps that matters),
  show it in `In short`, after its lines and before the checks, as a `text`
  block in the story's own names and with no language syntax, so the approver
  sees the branches at a glance. The block does not count toward the 4 lines
  of `In short`. Use it only where prose would hide a branch; a plain change
  needs none. For example:

  ```text
  on(submit discount)
    if status is not draft or rejected
      return 409
    if amount is within the requester's limit
      set status to approved
    else
      set status to pending and notify the approver
    return discount
  ```

- **For a complex flow, draw it with PlantUML.** Only a story that has a
  flow (see "A story with a flow") and whose flow is complex gets a diagram:
  its steps cross several components (a frontend, services, a queue, a store)
  and the steps table cannot show who calls whom, in what order, or where the
  data goes. Then add one diagram in a `plantuml` block in `## Flow`, after
  the steps: a sequence diagram for the interaction and control flow, an
  activity or component diagram for a data flow. A story with no flow, or a
  flow within one component or of a few steps, has no diagram, however
  involved its code is: use pseudocode for the logic. Name each participant
  as the code or the API contract does, label each message with the endpoint,
  event or state it carries, and cite the step ids (`F1`). Keep it to what
  the story changes, at most about 25 lines, and make it valid PlantUML
  (`@startuml` to `@enduml`). It adds to the steps table and does not repeat
  it: the table says what each person does, the diagram what the components
  do in answer. The example is under "A story with a flow" below.

- **Say each fact once.** Every fact has one place in the outline below.
  Anywhere else, refer to it by its id (`D2`, `AC3`, `WP1`, `R1`, `Q2`)
  instead of repeating it. Two things are not repetition: the checks under
  `In short` say in a line what their id says in full, and the tree may name
  a file a decision names, since the tree says what happens to it and the
  decision why. A known gap or an out-of-scope item goes under
  `Not in this delivery`, and a risk goes under Risks.
- **Use bullets, tables and trees, not paragraphs.** One idea per bullet, in
  one or two short sentences. No paragraph runs past four lines. Leave an
  empty line between two decisions: Markdown joins lines that follow each
  other into one paragraph, and five decisions then read as a wall of text.
- **Give conclusions, not the investigation.** State what is true and what
  will be built. How you found out (searches you ran, files you read, what you
  cross-checked) goes in `plan-sources.md`.
- **Do not explain the harness, and do not speak its language above the
  rule.** Leave out how packages get dispatched and how the gates,
  `state.json`, branch prefixes and `open_pr` work. The person approving is a
  developer of the team, not of the harness: `seam`, `verification mode`,
  `native_validation`, `provenance` and `readiness` say nothing to them. Those
  words, where needed, go below the rule.
- **Do not retell the ticket or the questions.** The criteria are in the
  table, and the Jira text is in `jira-source.md`. An answered question becomes
  a line under `Not in this delivery` or a decision that cites its id
  (`(Q2)`). Do not summarise the exchange.
- **A decision is a choice someone could reasonably make differently.** What
  the code, a repository convention or the ticket already forces is not a
  decision: leave it out, or put it in a work package's `Constraint`. Give
  `Rejected:` only when there was a real alternative. A fact about today's code
  goes inside the decision that depends on it (`Why: today …`), not in a
  section of its own.
- **For a fix, name the cause and what it removes.** When the story corrects
  existing behaviour, read the code until you can say in one line why it
  behaves that way today, and make the fix a decision: "today <cause>, so
  <change>; this removes <code the change makes unnecessary>". Prefer
  the design that removes the cause over one that corrects its effect
  afterwards; without this decision the implementer patches around the cause.
  Example: "Today a faulty element is linked to a parent only after
  the whole file is parsed, so its children land on the nearest valid parent;
  attach it while parsing, where its parent is already known, and delete the
  post-parse linking step." Rejected: correcting the post-parse step. What it
  removes is also a `-` line of `What changes`.
- **Test notes are scenarios, not criteria.** A ticket's test notes, QA notes
  or test checklist say what the evidence should exercise. Derive criteria
  from the behaviour the story asks for; the listed scenarios go into those
  criteria's tests (see "Plan as few tests as prove the criteria"). An edge
  case you worked through becomes a criterion only when the asked-for
  behaviour depends on it, a decision when a person settled it (`(Qn)`), and
  is otherwise left out. Seams go on the critical paths, not on every edge
  case.
- **Below the rule, name the seam, not the steps.** Implementers work
  test-first from the criteria and find the code by driving it from the test.
  For each work package, `Tests drive` names the seam (the public interface
  the tests drive) and `Constraint` what the code cannot tell them. Do not
  list methods or steps. The names of the tests go in the table there, not in
  the criteria table above the rule: the person approving reads how many
  tests prove a criterion, and the implementer and the reviewer read which.
- **Empty sections get no heading.** Name them on the last line above the
  rule, `None: <sections>.`, so the reader knows you considered them.

Use this outline, in this order:

````markdown
# <STORY-ID> — <Jira summary>

## In short
At most 4 lines: what changes for the people who use it, and in which repositories.
<only where the change turns on logic: the logic, as pseudocode>
```text
<pseudocode>
```

**Before you approve, check:**
- <what the approver must notice, in full, in one line> (<its id>).

## Today and after
```
today                          after
<one small case as it is>      <the same case as it will be>
```

## Flow
Roles: <role>: <what it may do and see>; <role>: …
States of <what they act on>: <state> → <state> → <state> or <state>.
| Step | Role | Does | Screen (frame) | State | Then | AC |
|------|------|------|----------------|-------|------|----|
| F1 | <role> | <what the person does> | <screen> (`<node>`) | <before> → <after> | <what this role and the next then see> | AC1 |

<only for a story whose flow is complex: the components' interaction, after the steps>
```plantuml
@startuml
<participants, then the messages between them, labelled with the endpoint, event or state>
@enduml
```

## What changes
```diff
 <repo alias>    branch <prefix>/<STORY-ID>-<branch_slug>    WP1, <agent>, after <WP ids, only when it waits>
 <folder>/
 ├── <folder>/
+│   ├── <new file or component>       # <what it is for> (<AC and D ids>)
~│   ├── <changed file or component>   # <what changes in it>
-│   ├── <removed file or component>   # <what replaces it>
=│   └── <file reused as it is>        # <what uses it>
 └── <folder>/
+    └── <new file or component>       # <what it is for> (<AC and D ids>)
```

## API contract
- `<METHOD> <path>` (<role, if applicable>): <what changes>; <status> when <case>.

<Request: / Response <status>: — for each payload added, changed or removed>
```diff
 {
   "<unchanged context field>": "<type>",
-  "<removed or old field>": "<old type or value>"
+  "<added or new field>": "<new type or value>"
 }
```

## Decisions
**D1 — <the decision, in one line>.**
- Why: <today's fact, if any, and the reason>.
- Rejected: <alternative>. <reason, one clause>.

**D2 — …**

## Not in this delivery
- <what is out of scope> — <reason>, citing `(Qn)` where a person decided it.
- Assumed: …
- Manual: <step that no work package covers> — <who has to do it>

## Acceptance criteria
| AC | Criterion | WP | Tests |
|----|-----------|----|-------|

## Risks
- R1 — <risk> → <mitigation>
- Rollback: <only for a repository where reverting the pull request is not enough>

None: <the sections above, and `assumptions`, that have nothing in them; never `today and after`>.

---

## For the implementer and the reviewer
**WP1 — <agent>**
- Tests drive: <the seam: the public interface the tests drive>
- Constraint: <what the code cannot tell the implementer: decision ids, conventions, what not to touch>
- Design (frontend only): <Figma file, node, what it covers>
- Flow (a story with one): <the steps this package builds, by id>

| AC | Tests (`test_ids`) |
|----|--------------------|

Sources: `plan-sources.md`. Intake: <Intake analyst's completeness>. Questions answered: <Q ids or none>.
````

The two criteria tables use the same AC ids as `state.json`. The one above the
rule shortens `text` to about 12 words and gives, under Tests, how many tests
prove the criterion; where no test does, it says in two or three words what
does (`the migration itself`). The one below the rule lists every
`test_ids` literal as `state.json` has it. When a criterion's mode is not
`test`, put the mode in brackets after its anchors there:
`` `build-and-push` (native_validation) ``. Leave the
`verification_rationale` out: it stays in `state.json`, and the implementer
receives it from there. Every verification anchor must appear in that table:
the anchors are part of the plan a person approves, and the implementers
build test-first against them, so both must find them there. A plan with one
work package leaves the WP column out of the table above the rule.

This is what a plan looks like. Its story, repository, agent and Figma names
are invented: take yours from the story, `agent-mappings.md` and the sources
you read.

````markdown
# PROJ-123 — Show invoice due date on the billing page

## In short
The billing page shows each open invoice's due date and marks the invoice overdue once that date has passed.
One repository, `billing-web`, one work package; no API change.

```text
for each invoice in the list
  if invoice is paid
    show no due date
  else
    show its due date
    if today is after the due date
      mark it overdue
```

**Before you approve, check:**
- A paid invoice shows no due date at all, not a struck-through one (D2).

## What changes
```diff
 billing-web    branch feature/PROJ-123-invoice-due-date    WP1, billing-web-implementer
 src/
 ├── billing/
~│   ├── InvoiceRow.tsx     # shows the due date and the overdue marker (AC1, AC2)
~│   └── InvoiceList.tsx    # gives each row today's date; none for a paid invoice (AC3)
 └── shared/
=    └── formatDate.ts      # formats the due date, like the page's other dates
```

## Decisions
**D1 — The page works out "overdue" from `dueDate` and today's date.**
- Why: today the API returns `dueDate` but no status for it, so this needs no backend change.
- Rejected: an `isOverdue` field in the API. A backend change for a value the page can compute.

**D2 — A paid invoice shows no due date `(Q1)`.**
- Why: the date no longer applies once the invoice is paid.

## Not in this delivery
- Due-date reminder emails — a separate story `(Q2)`.

## Acceptance criteria
| AC  | Criterion                               | Tests |
|-----|-----------------------------------------|-------|
| AC1 | An open invoice shows its due date      | 1     |
| AC2 | An invoice past its due date is overdue | 1     |
| AC3 | A paid invoice shows no due date        | 1     |

## Risks
- R1 — `dueDate` is in UTC and the page shows local time → AC2's test uses an invoice due at midnight UTC.

None: flow, API contract, assumptions.

---

## For the implementer and the reviewer
**WP1 — billing-web-implementer**
- Tests drive: `InvoiceList`, rendered with test invoices and a fixed today's date.
- Constraint: the overdue colour comes from the design tokens.
- Design: Figma `Billing`, node `412:88`, the invoice row with its due date and overdue state.

| AC  | Tests (`test_ids`)                            |
|-----|-----------------------------------------------|
| AC1 | `shows the due date of an open invoice`       |
| AC2 | `marks an invoice overdue after its due date` |
| AC3 | `shows no due date for a paid invoice`        |

Sources: `plan-sources.md`. Intake: complete. Questions answered: Q1, Q2.
````

A fix adds `Today and after`. This one is from another invented story, the fix
named above, in which a faulty element lost its children:

````markdown
## Today and after
```
today                            after
parent                           parent
  child of the faulty element      faulty element
  faulty element                     child of the faulty element
```
````

A story that changes an API contract — with or without a flow, across
repositories or within one — adds `## API contract` with a JSON payload diff
verified against the current code:

````markdown
## API contract
- `GET /invoices/{id}`: adds `dueDate` and replaces the `overdue` boolean with `dueStatus`; 404 when the invoice does not exist.

Response 200:
```diff
 {
   "id": "string",
   "amount": "number",
-  "overdue": "boolean"
+  "dueDate": "string (ISO-8601) | null",
+  "dueStatus": "open | overdue | paid"
 }
```
````

A story with a flow adds `## Flow` (and `## API contract` for every endpoint it adds, changes or removes). Only when the
flow is complex, as this one is (it crosses a web app, an API and a store), does it add a diagram under `## Flow` as
well; a simple flow has none. These are from another invented story, in which a requester sends a discount for approval:

````markdown
## Flow
Roles: requester: creates a discount and sends it, sees only its own; approver: sees every pending discount, decides.
States of a discount: draft → pending → approved or rejected; rejected → pending when sent again.
| Step | Role      | Does                     | Screen (frame)            | State              | Then                                                           | AC  |
|------|-----------|--------------------------|---------------------------|--------------------|----------------------------------------------------------------|-----|
| F1   | requester | sends a draft            | Discount form (`88:120`)  | draft → pending    | requester: read-only, "Pending"; approver: in its queue        | AC1 |
| F2   | approver  | approves it              | Approval queue (`88:340`) | pending → approved | approver: it leaves the queue; requester: "Approved"           | AC2 |
| F3   | approver  | rejects it with a reason | Approval queue (`88:340`) | pending → rejected | requester: "Rejected" with the reason, and may edit it `(Q3)`  | AC3 |
| F4   | requester | edits it and sends again | Discount form (`88:120`)  | rejected → pending | as F1                                                          | AC3 |

```plantuml
@startuml
actor Requester
actor Approver
participant "discounts-web" as Web
participant "discounts-api" as Api
database "discounts" as Db

Requester -> Web: send draft (F1)
Web -> Api: POST /discounts/{id}/submit
Api -> Db: status = pending
Api --> Web: 200 pending
Approver -> Web: open the queue
Web -> Api: GET /discounts?status=pending
alt approves (F2)
  Web -> Api: POST /discounts/{id}/decision, approve = true
  Api -> Db: status = approved
else rejects with a reason (F3)
  Web -> Api: POST /discounts/{id}/decision, approve = false, reason
  Api -> Db: status = rejected
end
Api --> Web: 200 decision
@enduml
```

## API contract
- `POST /discounts/{id}/submit` (requester, its own): no request body; 200 submits the discount; 409 when it is not `draft` or `rejected`.

Response 200:
```diff
+{
+  "id": "string",
+  "status": "pending"
+}
```

- `POST /discounts/{id}/decision` (approver): approves or rejects a pending discount; 400 when it rejects without `reason`; 409 when it is not `pending`.

Request:
```diff
+{
+  "approve": "boolean",
+  "reason": "string (optional)"
+}
```

Response 200:
```diff
+{
+  "id": "string",
+  "status": "approved | rejected",
+  "reason": "string | null"
+}
```

- `GET /discounts?status=pending` (approver): lists pending discounts.

Response 200:
```diff
+{
+  "items": [
+    {
+      "id": "string",
+      "requester": "string",
+      "amount": "number"
+    }
+  ]
+}
```
````

Its work packages then name their steps below the rule, `- Flow: F1, F4` for the form's and `- Flow: F1 to F4` for the
backend's, and both name `API contract` in their `Constraint`.

**The plan describes the current design and nothing else.** No "the prior
revision claimed", no "reversed per this round's feedback", no correction
notes about what an earlier draft got wrong. That history lives in
`decision_log`, where each revision round and its reason are already
recorded; a plan that narrates its own rewrites is read seven times over by
implementers and reviewers who need none of it. A decision states what was
decided, the reason, and the alternatives rejected — not when the reasoning
changed.

### Implementation and its tests are one package

The agent that implements a change also writes and runs every test that proves
it — unit, integration, and E2E where the repository has them. Give each
repository **one** work package by default, assigned to that repository's
implementer, carrying all of the repository's criteria and their `test_ids`.
That package is the repository's `open_pr: true` package.

- **Never create a test-only work package**, and never assign a test-engineer
  agent. If `agent-mappings.md` still lists a test step after the implementer,
  leave it out: the implementer's package already includes it.
- **Split a repository into more than one package only by functional slice**,
  when the story is too large for one session — never into "implement" and
  "test". Each slice carries its own criteria and the tests that prove them,
  and the last slice in the sequence takes `open_pr: true`.
- The one exception is end-to-end tests that live in a **separate test
  repository**: that repository gets its own package, like any other affected
  repository.

The test names you put in `test_ids` are also the seams the implementer works
at test-first, and the person who approves the plan approves them with it.
Name each one after the behaviour it proves, at the public interface where the
behaviour is observable, so the implementer never has to ask which seam to
test. That interface is the work package's `Tests drive` line in the plan.

**Plan as few tests as prove the criteria.** The implementer writes every test
you name, and the team maintains it. A plan that names a test per scenario
gets a test class per story.

- Usually one anchor per criterion. One test may prove several criteria; list
  it under each.
- Scenarios that vary only by input (each element type, each file format, each
  position of a warning) go into one test's data, not a test each: extend an
  existing fixture with the cases, or use a parameterised test.
- Put new tests in the repository's existing test class for the code under
  change; plan a new test class only when none exists.

### Check the plan before you finish

- The plan is within the length limits in "Writing the plan" (no gate checks
  this; the people who read the plan do).
- For a fix, a decision names the cause and the code the change removes,
  and `Today and after` shows one case.
- `What changes` gives what exists its name in the code and invents no path
  for what does not; the decisions have an empty line between them.
- Above the rule none of `seam`, `verification mode`, `native_validation`,
  `provenance` and `readiness` appears, and each check under `In short` says
  in full what the approver must notice.
- A story in which more than one role acts, or what they act on changes
  state, has `## Flow`: every criterion of the flow is in a step, and no
  state or view is a guess. (No gate checks this; plan review flags criteria
  that read as a flow in a plan without `## Flow`.)
- Any story that adds, changes or removes an API contract — with or without a
  flow, across repositories or within one — has `## API contract` with a
  summary bullet per endpoint and a fenced `diff` block showing the JSON
  payload diff (verified against the read-only code) for every request or
  response payload added, changed or removed; where packages meet at an
  endpoint, both name `API contract` in their `Constraint`. Only when no API
  contract changes is `API contract` listed on the `None:` line.
- No criterion or test exists only to cover one item of the ticket's test
  notes; scenarios that differ only by input share a test.
