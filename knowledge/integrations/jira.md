# Jira integration conventions

## Routing

| Setting | Value |
| --- | --- |
| Primary Jira project | Realtime 3D Applications (`R3DA`) |
| Team Name | `The Guardians` |
| Feature Team | `OTHER_COMPANY` |
| Confluence space | `R3DA` |

## Fixed fields on new issues

Every issue created in `R3DA` for this team carries these fields with these
values. The "Value" column is the literal JSON to place under `fields.<ID>` in
the create call; the "Shape" column says what kind of value it is.

| Field | ID | Shape | Value |
| --- | --- | --- | --- |
| Feature Team | `customfield_11400` | array of option objects (by `value`) | `[{"value": "OTHER_COMPANY"}]` |
| Team (`The Guardians`) | `customfield_11200` | team ID as a string | `"34115"` |
| Component/s (`CDM`) | `components` | array of component objects (by `id`) | `[{"id": "234452"}]` |
| IT Responsible | `customfield_10503` | array of user objects (by `name`) | `[{"name": "q269868"}, {"name": "qxz321i"}]` |
| Prime | `customfield_14300` | plain string, a Jira issue key | `"SWP-6"` |
| Domain | `customfield_14301` | plain string, a Jira issue key | `"SWP-1630"` |
| Product | `customfield_14302` | plain string, a Jira issue key | `"SWP-2206"` |
| Sub Product | `customfield_14303` | plain string, a Jira issue key | `"SWP-4106"` |

Prime, Domain, Product and Sub Product are ATC cascading multi-select
fields, but this instance accepts and returns them as plain `SWP-n` strings
(a create with these exact values worked for R3DA-15711 and R3DA-15712).
Send them exactly as shown.

Last verified: 2026-11-25, against the live schema (`Jira-jira_search_fields`)
and by creating R3DA-15711 and R3DA-15712 with these values. To re-verify after
a Jira admin change, run `Jira-jira_search_fields` for the IDs above, and read a
recent story with `Jira-jira_get_issue` to compare the stored values. If they
differ, update this table before creating anything.

## Intake

Jira MCP is authoritative for story and bugfix intake. Retrieve an exact issue with `key = "{story_id}"` in the primary `R3DA` project; do not use fuzzy searches or invent alternate keys.

Required story fields: summary, description, acceptance criteria, status, labels, components, links, and Jira timestamps.

## Source snapshot

Persist the retrieved source as a versioned Markdown snapshot at `specs/<STORY-ID>/jira-source.md`. Metadata must include the exact issue key, source `jira-mcp`, retrieval timestamp, and snapshot version. Do not include secrets, credentials, or tokens. Later agents must consume the snapshot rather than silently re-querying or substituting source facts.

## Change and refresh policy

Compare new retrievals with the stored snapshot using the issue fields and Jira timestamps. If Jira data changes, refresh `jira-source.md`, increment its version, and re-run the specification gate before implementation. Report retrieval failures and stale or incomplete data explicitly.

## Credential boundary

Jira authentication for story and bugfix intake comes only from the configured
Jira MCP. The start-page backlog is a separate read-only REST integration:
provide `JIRA_PAT` to the Ahoy server process, optionally override
`JIRA_BASE_URL` (HTTPS only, so the token is never sent in clear text), and
never commit either value. A local `.env` is supported when
it is sourced before starting the server; `.env` is ignored by Git.

## Start-page backlog

The Ahoy start page requests current OTHER_COMPANY Epics and Stories that are still
available to start (`New`, `In Specification`, `Open`, or `In Test`) with:

`project = R3DA AND issuetype in (Epic, Story) AND status in (New, "In Specification", Open, "In Test") AND "Feature Team" = OTHER_COMPANY AND Team in (34115) ORDER BY Rank ASC`

The server invokes the Jira REST search endpoint through `curl`, follows all
pages, validates the response, and caches the compact result briefly; issues
that fail validation are skipped rather than hiding the whole backlog. The
Bearer token is supplied to `curl` through stdin rather than process
arguments. The browser receives each issue's key, summary, status, priority,
updated timestamp, and the selected sprint from Jira's
`customfield_10000`. The start page groups items by sprint in this order:
active, future/queued, closed, then items with no sprint assignment. Jira rank
is preserved within each section. If Jira returns more than one sprint for an
issue, the active sprint wins, then the earliest future sprint, then the
earliest closed sprint. A failed or unavailable REST lookup must be reported
as unavailable; the typed Jira-key startup path remains the fallback.
