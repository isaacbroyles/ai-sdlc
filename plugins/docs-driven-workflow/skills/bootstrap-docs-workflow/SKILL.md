---
name: bootstrap-docs-workflow
description: Use when starting a new repository, or adopting the docs-driven workflow in an existing one, to scaffold agent instructions, task list, requirements, decision records, PR template, docs check script, docs-consistency agent and CI step.
argument-hint: "[project name]"
---

# Bootstrap the docs-driven workflow

Stands up the same working agreements in a new repository: design, requirements, tasks and decisions in docs, a PR template, a deterministic docs check, an advisory consistency agent, and CI that runs the check. The files come from the templates next to this skill. Each template names the path to write and holds the content in a fenced block.

## Before writing anything

1. Look at the target repository: existing `AGENTS.md` or `CLAUDE.md`, `docs/`, `.github/`, CI workflows, build system. Never overwrite a file that exists. Merge into it, or write the new file next to it and say so.
2. Ask the person, in one message, only what you cannot read from the repository: project name and what it is for, build, lint and test commands, the logic and app modules (or the equivalent), two or three non-goals, and the first tasks. Propose answers where you can.
3. Check that the repository's rules allow what you are about to add, for example a rule against new tooling.

## Steps

1. Create a branch from the default branch.
2. Write each template to its path, filling every double-brace placeholder. Remove placeholder lines that do not apply.
   - [AGENTS.md](templates/agents-md.md), plus a `CLAUDE.md` containing `@AGENTS.md`
   - [docs/tasks.md](templates/tasks-md.md), [docs/ux.md](templates/ux-md.md), [docs/decisions/README.md](templates/decisions-readme.md)
   - [.github/pull_request_template.md](templates/pr-template.md)
   - [.claude/settings.json](templates/claude-settings.md): enables the workflow plugin and turns off Claude Code's attribution trailers and session links. Merge into an existing file; never overwrite it.
   - [tools/check-docs.sh](templates/check-docs-sh.md), made executable
   - [.claude/agents/docs-consistency.md](templates/docs-consistency-agent.md) and [.claude/commands/docs-check.md](templates/docs-check-command.md)
   - the [CI step](templates/ci-step.md) in the pull request workflow
3. Write `docs/architecture.md` with the sections the first tasks cite, even if short. Use the `spec-to-tasks` skill if a design doc exists, to fill the task table and requirement ids.
4. Write a first decision record for the toolchain with the `decision-record` skill, and add its index row.
5. Run `tools/check-docs.sh` and the repository's own checks. Fix what fails.
6. Open one pull request. Say which files you wrote, which you merged into, and what the person still has to fill in.

## Rules

- Keep generated docs short. Placeholders left in the repository are a defect: list any you could not fill.
- Do not add dependencies or CI services beyond the one step above.
- Ask before changing an existing `attribution` setting. A repository that wants the trailers keeps them, and its `AGENTS.md` should not claim otherwise.
- Offer, do not assume, the related skills: `task-pr` for each task, `device-spike` for hardware questions, `docs-consistency-check` before each pull request.
