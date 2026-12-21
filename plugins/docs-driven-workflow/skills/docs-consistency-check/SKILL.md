---
name: docs-consistency-check
description: Use to check a change for contradictions between code, architecture, requirements, the task list and decision records, cheaply and in order. Use before opening a pull request that touches docs or code.
---

# Docs consistency check

Run cheap deterministic checks first, then judgement. Report findings; do not edit unless asked.

## Steps

1. If the repository has a check script (for example `tools/check-docs.sh`), run it and report its failures first. They are certain. If it has none, suggest one covering: relative links resolve, requirement ids used in the task list exist and the reverse, task dependencies exist, every decision record has a Status line and an index row, and cited decisions exist.
2. Read the diff against the default branch and list the behaviours it changes or adds.
3. Read only what the diff touches or cites: the task row, the requirement ids it names, the architecture sections in its Context column, and the decision records those cite. Never read the whole docs folder.
4. Look for: code that contradicts an accepted decision, architecture or requirement; docs the diff makes wrong but does not update; a live doc that relies on a superseded decision; a requirement marked done with no test or device step; anything that hits a stated non-goal; a task Status that does not match the pull request state.
5. Report at most 10 findings in under 400 words. Each gets the file and line, what disagrees with what (short quotes), the smallest fix, and "certain" or "judgement". If there are none, say what you read.
6. Keep it advisory. Do not block a pull request on judgement findings.
