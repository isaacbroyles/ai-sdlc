---
name: task-pr
description: Use when implementing one task from a repository's task list as a single pull request, with docs and task status kept in sync. Triggers on "do task M1.2", "pick up the next task", "implement this task".
argument-hint: "[task id]"
---

# Task to pull request

One task, one pull request, ideally under about 400 changed lines. This skill covers choosing and implementing the task; use a git workflow skill such as `github-flow` for branching, CI and merging.

## Repository conventions come first

Read the agent file (`CLAUDE.md` or `AGENTS.md`), the task list (for example `docs/tasks.md`), the PR template and any docs check script. They override the defaults below.

## Steps

1. Find the task row (`$ARGUMENTS` or the next unblocked one). Load only the doc sections its Context and requirement columns name. Do not read the whole docs folder.
2. Check its dependencies are Done. If not, say so and stop.
3. Branch from the latest default branch. Implement against the row's "Done when". Put decision logic in the pure, testable module with unit tests. Tests use fakes and a fake clock, not mocks.
4. Update docs that describe the behaviour you changed, in the same pull request. If you made a choice a later reader would question, add a decision record (see the `decision-record` skill).
5. Set the task's Status: "In progress (#PR)" when the PR opens, "Done (#PR)" before it merges. Work that needs real hardware stays "In progress" until a person reports results.
6. Run the repository's checks (style, lint, tests, docs check script) and the `docs-consistency-check` skill. After a failure, re-run only what failed.
7. Commit with the repository's commit format. Fill in the PR template: task id, requirement ids touched, decisions touched, test plan. List steps that need a person or device under the test plan.
8. Follow any rule the repository sets about what may appear in code, docs, commits and PR text, such as no links to private sessions.

## Report

Reply in under 80 words: the result, the PR link, and anything left for the person.
