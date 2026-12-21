# docs-driven-workflow

Skills (and templates to bootstrap them) for repositories where design, requirements, tasks, decisions and code live together and agents work from them.

| Skill | What it does |
|---|---|
| [`spec-to-tasks`](skills/spec-to-tasks/SKILL.md) | Turns a design doc into a task table: one pull request per task, with context, requirement ids and a checkable "done when". |
| [`task-pr`](skills/task-pr/SKILL.md) | Implements one task as one pull request and keeps docs and task status in sync. |
| [`decision-record`](skills/decision-record/SKILL.md) | Writes or supersedes a numbered decision record and its index row. |
| [`device-spike`](skills/device-spike/SKILL.md) | Runs a question that needs real hardware: probe build, test steps, findings record. |
| [`bootstrap-docs-workflow`](skills/bootstrap-docs-workflow/SKILL.md) | Scaffolds this whole workflow in a new or existing repository from [templates](skills/bootstrap-docs-workflow/templates/): agent instructions, task list, requirements, decision index, PR template, docs check script, consistency agent and CI step. |
| [`bootstrap-android-app`](skills/bootstrap-android-app/SKILL.md) | After the bootstrap, adds Android CI, release-please versioning and a signed-APK release workflow for GitHub Releases and Obtainium. |
| [`docs-consistency-check`](skills/docs-consistency-check/SKILL.md) | Checks code, docs, requirements, tasks and decisions for contradictions. |

## Install

```
/plugin marketplace add isaacbroyles/ai-sdlc
/plugin install docs-driven-workflow@ai-sdlc
```

## Settings a repository can override

Put only what differs in the repository's `CLAUDE.md` or `AGENTS.md`:

- Where the task list, requirements and decision records live (defaults: `docs/tasks.md`, `docs/ux.md`, `docs/decisions/`).
- Pull request size target (default about 400 changed lines).
- The docs check script, if any (for example `tools/check-docs.sh`).
- Status wording in the task list (default "In progress (#PR)" and "Done (#PR)").

Example:

```
## Docs workflow
- Tasks: docs/tasks.md. One task, one pull request. Set Status in the same PR.
- Decisions: docs/decisions/, index in its README.
- Run tools/check-docs.sh before opening a pull request.
```

These skills pair with `git-workflow`: `task-pr` chooses and implements the task, `github-flow` carries it through CI and merge.
