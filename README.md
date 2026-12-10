# loop-skills

Agent skills for loop-driven development. Each skill is a folder in `skills/`.

## review-plan

Reviews an implementation plan before any code is written.

Nine expert roles review each plan as a technical steering committee. The skill comes from [MaqAmir](https://maqamir.tech), a browser music platform on web, iOS and Android.

### What it checks

- **Spec coverage:** each change needs a Spec Kit spec, a plan and a task list. A plan without them is a stop-ship.
- **Newest spec wins:** the committee reads the specs from oldest to newest. Newer specs override older ones.
- **Native performance gate:** 60 fps, < 50 ms touch response (INP), < 10 ms audio trigger, no GC pause > 4 ms, playback without network.

### Output

- 3 stop-ship risks from each role.
- One resolved trade-off between roles.
- A risk vs. effort matrix with "Spec Compliance" and "Native Parity" columns.

## Install

1. Copy a skill folder, such as `skills/review-plan/`, into your agent's skills folder: `.claude/skills/` for Claude Code, or `.agents/skills/`.
2. Ask the agent: "Review the current plan."

## Adapt

Change the roles and the thresholds in `SKILL.md` to fit your product.

## Use in a loop

Put it in a goal loop (`/goal`): plan -> review-plan -> implement -> measure. Repeat until all targets pass.
