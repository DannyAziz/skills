# Skills

A collection of agent skills — behaviors an agent loads when a task fits its trigger.

## Language

**Skill**:
A folder of instructions with a `SKILL.md` (plus optional assets) that an agent loads when its description matches the task. Lives under `skills/<bucket>/<skill-name>/`.
_Avoid_: command, plug-in, prompt

**Bucket**:
A category folder under `skills/` grouping related skills (`productivity/`, `engineering/`).
_Avoid_: category, section

**Model-invoked skill**:
A skill the agent may reach for automatically when the task fits, using the trigger phrasing in its frontmatter description.
_Avoid_: passive, auto skill

**User-invoked skill**:
A skill reachable only when the human types its name, never fired by the model on its own.

## Relationships

- A **Bucket** holds many **Skills**
- A **Model-invoked skill** is a **Skill** (one with a model-reachable trigger)
- A **User-invoked skill** is a **Skill** (one the model never fires on its own)
