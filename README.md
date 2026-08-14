# Skills

My agent skills for doing real engineering — small, composable, and model-agnostic. Hack around with them and make them your own.

## Installation

Install any (or all) skills with the [skills.sh](https://skills.sh) CLI:

```bash
npx skills@latest add DannyAziz/skills
```

Pick the skills you want and which agents to install them on. It copies the skills into your repo as files you own and can edit; pull the latest when you want them with `npx skills update`.

For maintainers of this repo only — symlink every skill into the local harness skill directories so `git pull` keeps installed skills current:

```bash
./scripts/link-skills.sh
```

## Productivity

General workflow tools, not code-specific.

**Model-invoked** — the agent reaches for these on its own when the task fits:

- **[time-estimation](./skills/productivity/time-estimation/SKILL.md)** — Calibrate time estimates before giving any duration: label each step as agent-, machine-, or human-time, and separate P50 from P90. Fixes systematically bloated agent estimates.
