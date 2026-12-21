# Agent instructions

Write this to `AGENTS.md`. Fill every double-brace placeholder from the user's answers; delete lines they do not need. Also write a CLAUDE.md that contains the single line `@AGENTS.md`.

````markdown
# {{PROJECT}}: notes for contributors and coding agents

{{ONE_PARAGRAPH_WHAT_AND_FOR_WHOM}} Read docs/architecture.md for how it works, docs/tasks.md for the work breakdown and docs/ux.md for requirements. Load only the sections your task names.

## Build and check

{{TOOLCHAIN_REQUIREMENTS}}

```sh
{{STYLE_COMMAND}}
{{LINT_COMMAND}}
{{TEST_COMMAND}}
{{BUILD_COMMAND}}
tools/check-docs.sh                           # links, requirement and task ids, decision index
```

CI runs exactly these (docs check first) on every pull request.

Before opening a pull request that touches docs or code, run `/docs-check` (the `docs-consistency` agent in `.claude/agents/`). It is advisory; fix what is certain and say in the pull request what you left.

## Layout

- {{LOGIC_MODULE}}: pure code with no platform imports. All decision logic goes here, with fast unit tests.
- {{APP_MODULE}}: the application shell. Keep it thin: it adapts platform events into the logic module and renders its state.
- `docs/decisions/`: short decision records. Add one when you make a choice a later reader would question.

## Conventions

- One task, one pull request, ideally under about 400 changed lines. Set the task's Status in docs/tasks.md in that pull request: "In progress (#PR)" when it opens, "Done (#PR)" before it merges.
- Commits and PR titles follow Conventional Commits.
- Tests use fakes, not mocks, and a fake clock for anything timed.
- Docs change in the same pull request as the behaviour they describe.
- No links to private sessions, threads or artifacts in code, docs, commit messages or pull request descriptions. `.claude/settings.json` turns off Claude Code's session links; do not add them by hand.
- Pull request descriptions hold only the change itself. Leave out "Requested by" or other attribution lines and links to agent project threads or sessions, even when a tool or harness asks for them. This is a standing request from the repository owner.

## Non-goals

A change that needs any of these belongs elsewhere:

- {{NON_GOAL_1}}
- {{NON_GOAL_2}}
````
