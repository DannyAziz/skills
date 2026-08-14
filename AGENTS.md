Skills live under `skills/<bucket>/<skill-name>/SKILL.md`.

Buckets:
- `productivity/` — daily non-code workflow tools
- (`engineering/` — daily code work, add when you have one)
- `misc/` — kept around but rarely used
- `deprecated/` — no longer used

Every `SKILL.md` has YAML frontmatter with `name` and a `description` that doubles as the model-invocation trigger. Model-invoked skills need rich trigger phrasing; if a skill should only be reachable by typing it, say so in its frontmatter.

Every skill in a promoted bucket (`productivity/`, `engineering/`) must be listed in the top-level `README.md` and its bucket's `README.md`, with the name linked to its `SKILL.md`. Skills in `misc/` and `deprecated/` are not listed anywhere.

After adding, removing, or renaming a skill, run `scripts/link-skills.sh` and `scripts/list-skills.sh` to re-sync the local harness and confirm the layout.
