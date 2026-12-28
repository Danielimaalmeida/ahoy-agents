# Team additions to Ahoy's base agents

Ahoy ships its base agents (planner, reviewer, story-refiner, halt-diagnoser, knowledge-keeper, story-drafter,
density-reader) with the harness. A file here, named after the agent, adds this team's part to one:

- a frontmatter with `tools` (a one-line list, added to the base agent's tools) and `model`, and no other key;
- then, optionally, Markdown guidance appended to the base agent's text.

`planner.method.md` is different: it says how the planner plans and the format of the plan, and it **replaces** the
method Ahoy ships instead of adding to it. It is Markdown only, with no frontmatter. What Ahoy needs from the planner
(`state.json`, the questions to people, the plan gate) stays in Ahoy, so you can change this file freely, except for the
names `## Flow` and `## API contract`, which plan review, the reviewer and the implementers look for. Without the file,
the planner uses Ahoy's own method (`packages/contracts/agents/planner.method.md` in Ahoy). A change applies to the
stories started after it is merged; a story in progress keeps the version it started with.

To replace a base agent entirely, put a full profile in `.github/agents/<name>.agent.md` with `ahoy-override: true` in
its frontmatter. Without that key, Ahoy ignores a profile there that has a base agent's name. The copies in
`.github/agents/` stay for the harness releases from before the base agents, until those are retired.
