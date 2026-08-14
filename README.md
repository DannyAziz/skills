# Skills

My agent skills for doing real engineering — small, composable, and model-agnostic. Hack around with them and make them your own.

## Installation

Copy the skills you want into your local harness:

```bash
./scripts/link-skills.sh
```

This symlinks every skill from `skills/` into `~/.claude/skills` and `~/.agents/skills`, so a `git pull` keeps installed skills current. Re-run it after adding, removing, or renaming a skill.

To install into a project instead (files you own and can edit):

```bash
npx skills@latest add <you>/skills
```

## Productivity

General workflow tools, not code-specific.

**Model-invoked** — the agent reaches for these on its own when the task fits:

- **[time-estimation](./skills/productivity/time-estimation/SKILL.md)** — Calibrate time estimates before giving any duration: label each step as agent-, machine-, or human-time, and separate P50 from P90. Fixes systematically bloated agent estimates.
