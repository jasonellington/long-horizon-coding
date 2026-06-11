---
name: long-horizon-coding
description: Use this skill when a user asks an agent to plan or execute a complex multi-step coding project, create durable project artifacts, run milestone-based implementation, compare long-horizon model performance, or turn an ambiguous software idea into plan.md, implement.md, and documentation.md.
---

# Long Horizon Coding

Use this skill for complex coding projects that need durable memory across planning, implementation, validation, and documentation.

## Workflow

1. Gather context from the user, repository, linked materials, screenshots, and available tools.
2. Create or update `plan.md`. Treat it as both the product brief and execution plan.
3. Stop after `plan.md` if the user wants review before implementation.
4. Create or update `implement.md` and `documentation.md` after `plan.md` is accepted or when the user asks for a complete handoff packet.
5. If asked to implement, execute `plan.md` milestone by milestone.
6. After each milestone, verify, repair failures, update `documentation.md`, and record status in `plan.md`.
7. Finish only after final validation and accurate handoff notes.

## Artifact Rules

* `plan.md` is the source of truth for goals, requirements, non-goals, milestones, verification, risks, demo flow, and implementation notes.
* `implement.md` is the agent runbook for executing the approved plan.
* `documentation.md` is the living project record. It must describe what actually exists, not what was intended.
* Keep artifacts reusable by another agent. Avoid task-diary prose.
* Record assumptions, tradeoffs, and deviations instead of silently changing scope.
* Use framework-neutral guidance unless the user or repository clearly requires a specific stack.

## Execution Discipline

* Inspect the repository before choosing implementation details.
* Prefer the repository's existing stack and commands when present.
* When starting from an empty or minimal repo, choose an appropriate stack and document why.
* Keep changes scoped to the current milestone.
* Run the relevant verification commands after each milestone.
* Do not claim a command passed unless it was run.
* If verification fails, fix the issue or document the exact blocker and remaining risk.
* Keep `documentation.md` current as behavior lands.

## Gotchas

* Do not create a separate `prompt.md`; fold brief, constraints, and done criteria into `plan.md`.
* Do not let a model redefine a benchmark by inventing easier milestones. Fixed milestones are part of fair comparison.
* Do not over-specify framework-shaped paths when framework choice is intentionally open.
* Do not let a polished UI substitute for a durable document model, command layer, persistence, tests, and documentation.

## References

Read these only when needed:

* `references/brain-dump-intake.md`: use when input is messy, incomplete, or spread across files and links.
* `references/artifact-guidance.md`: use when creating or updating `plan.md`, `implement.md`, or `documentation.md`.
* `references/execution-discipline.md`: use when implementing milestones.

## Templates

Use these as starting points when creating new artifacts:

* `assets/plan-template.md`
* `assets/implement-template.md`
* `assets/documentation-template.md`
