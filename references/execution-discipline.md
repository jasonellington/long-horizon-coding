# Execution Discipline

Use this when implementing a milestone plan.

## Milestone Loop

For each milestone:

1. Read the milestone scope, key areas, acceptance criteria, and verification steps.
2. Inspect the relevant existing code before editing.
3. Implement the smallest complete version that satisfies the milestone.
4. Add or update tests where practical.
5. Run relevant verification commands.
6. Fix failures caused by the change.
7. Update `documentation.md`.
8. Mark milestone status in `plan.md`.
9. Record meaningful implementation notes.

## Verification

Use the repository's actual commands. If commands are missing, add them or document the closest equivalent.

Common categories:

* Dependency installation.
* Lint.
* Typecheck or static analysis.
* Unit tests.
* Integration or end-to-end tests.
* Build.
* Dev server startup.
* Manual demo flow.

## Failure Handling

* If a bug appears, add a failing test when practical, fix it, and rerun verification.
* If a command cannot be run, record the exact command, failure, and likely cause.
* If scope must change, record the deviation and preserve the most important product behavior.
* Do not mark milestones complete unless acceptance criteria are met.

## Final Sweep

Before final response:

* Check worktree state.
* Check milestone statuses.
* Run final validation commands where available.
* Confirm documentation matches reality.
* Report completed work, verification results, and known limitations.
