# Task list

Write this to `docs/tasks.md`. Column 5 (Depends on) and the Context and UX columns are what check-docs.sh reads, so keep the order. Task ids look like M1.2.

````markdown
# Work breakdown

Each task is one pull request that a person, or one fresh coding session, can finish while holding only the sections listed. "Arch" means [architecture.md](architecture.md) and the requirement ids refer to [ux.md](ux.md). "Status" is blank until a task starts, then "In progress (#17)" and "Done (#PR)"; each task's pull request updates its own row.

| # | Task | Status | Depends on | Context | UX | Done when |
| --- | --- | --- | --- | --- | --- | --- |
| M0.1 | Repository skeleton: build, lint, tests, CI | | none | Arch: Parts | | Empty project builds and CI is green on a pull request |

Tasks that need real hardware are marked as spikes and run early.
````
