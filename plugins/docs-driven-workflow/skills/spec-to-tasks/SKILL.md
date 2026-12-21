---
name: spec-to-tasks
description: Use when turning a design or requirements doc into a task list where each task is one small pull request with its context, requirements and done-when.
argument-hint: "[design doc path]"
---

# Spec to tasks

Produce a task table (for example `docs/tasks.md`) that a fresh coding session can pick up while holding only the sections the task names.

## Steps

1. Read the design, UX and architecture docs once. Make sure requirements have stable ids (UX-01, REQ-01). Add ids first if they are missing.
2. Split into tasks that each fit one pull request, ideally under about 400 changed lines. Keep pure logic and its unit tests apart from UI, and UI apart from wiring. Anything that needs real hardware is its own spike task, early (see the `device-spike` skill).
3. Table columns: id, task, Status, Depends on, Context (architecture sections and decision records to load), requirement ids, Done when. "Done when" must be checkable: a passing test, a device step, a workflow that goes green.
4. Status is blank until work starts, then "In progress (#PR)" and "Done (#PR)". Each task's own pull request updates its row.
5. Mark which tasks can run in parallel and which are blocked. Keep dependency ids valid.
6. Make requirements and tasks point at each other, so a script can check both directions: every requirement id used in tasks exists, and every task id named in requirements exists.
7. Keep each task's Context short. If a task needs more than a few sections, split it.
8. Run the repository's docs check if it has one. Report the task count, the critical path, and any requirement with no task.
