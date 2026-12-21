# Pull request template

Write this to `.github/pull_request_template.md`.

````markdown
## Summary

Describe what changed and why, in a few lines.

## Task and requirements

- Task: id from docs/tasks.md, for example M1.2, or "none"
- Requirements touched: ids from docs/ux.md, or "none"
- Decision records added or changed: numbers, or "none"

## Checklist

- [ ] The task's Status in `docs/tasks.md` is set ("In progress (#PR)" or "Done (#PR)")
- [ ] Docs describing changed behaviour are updated in this pull request
- [ ] `tools/check-docs.sh` passes
- [ ] The repository's style, lint and test checks pass
- [ ] Anything that needs real hardware is listed under Test plan for a person to run

## Test plan

Commands run, tests added, and steps for the device if any.
````
