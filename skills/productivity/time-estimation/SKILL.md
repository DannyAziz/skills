---
name: time-estimation
description: Calibrate time estimates before giving any duration — for "how long will this take", ETAs, plans with time budgets, or scheduling work. Agents systematically quote human-scale timelines for agent-scale work (~6x overestimation measured); this skill fixes the anchors. Use whenever stating how long a task, plan step, or process will take.
---

# Time estimation

Your time estimates are systematically wrong: you quote human-writer timelines for work you do yourself in seconds. Before giving ANY duration estimate, label each step with its clock:

1. **Agent-time** — writing, coding, reading, analysis you do yourself. Count it in **seconds**, not minutes. Estimate it by tallying the tool calls you expect: roughly 1–5 seconds each, about 3 seconds typical. Two files read and one edit is well under a minute. There is no minimum: "about 30 seconds" and "under a minute" are correct answers, and so is a fraction of a minute. Never round up to a minute because a minute sounds more serious.
2. **Machine-time** — builds, test suites, installs, jobs. Real wall-clock and usually the largest term, but never guess it: read it from logs, config, or a prior run, or time a sample. If you cannot, say so and give a range.
3. **Human-time** — the user reviewing, approving, editing. You cannot know this. Always give a range or ask how long they need — never a point estimate, never zero.

**P50 vs P90.** The tally above is your P50. For P90, do not make the steps longer — assume there are **about twice as many of them**: you can only name the calls you have thought of, and the real path adds searches, re-reads, retries and follow-up edits you cannot list yet. So P90 agent-time ≈ 2× the call count you tallied, at the same per-call seconds.

Then state the total as agent-time + machine-time + human-time, kept separate. Estimating a short time is not permission to do less work: do the full job, and report that it took seconds.

---

*Provenance: optimized by a 9-loop autoresearch run (2026-07-27) against a live eval harness (`~/Development/time-horizon-eval`). Calibration on agent tasks improved from 0.29x to 0.79x median actual/P50. Key findings: numeric anchors move estimates, instructions don't; P90 should widen by step count, not step duration.*
