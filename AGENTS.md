Skills live under `skills/<bucket>/<skill-name>/SKILL.md`.

Buckets:
- `productivity/` — daily non-code workflow tools
- (`engineering/` — daily code work, add when you have one)
- `misc/` — kept around but rarely used
- `deprecated/` — no longer used

Every `SKILL.md` has YAML frontmatter with `name` and a `description` that doubles as the model-invocation trigger. Model-invoked skills need rich trigger phrasing; if a skill should only be reachable by typing it, say so in its frontmatter.

Every skill in a promoted bucket (`productivity/`, `engineering/`) must be listed in the top-level `README.md` and its bucket's `README.md`, with the name linked to its `SKILL.md`. Skills in `misc/` and `deprecated/` are not listed anywhere.

After adding, removing, or renaming a skill, run `scripts/link-skills.sh` and `scripts/list-skills.sh` to re-sync the local harness and confirm the layout.

<!-- polylane:start -->
## Investigating production with Polylane

[Polylane](https://polylane.com/?ref=github.onboarding-pr) is an AI production engineer: it watches deploys, telemetry, incidents, and the infrastructure this repository ships to, investigates problems as they happen, and proposes fixes as pull requests. It is connected to this repository and available to coding agents through the [Polylane MCP server](https://mcp.polylane.com/mcp).

- When a question involves production behaviour (an error, a spike, a deploy, a missing signal), query Polylane through its MCP tools before reasoning from the code alone.
- When debugging a failure, start from the incident or issue Polylane recorded: it carries the evidence an investigation already gathered.
- Polylane reviews pull requests in this repository against the live infrastructure. Read its review comment before merging changes that touch production paths.
<!-- polylane:end -->
