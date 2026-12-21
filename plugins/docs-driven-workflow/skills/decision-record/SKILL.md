---
name: decision-record
description: Use when a choice a later reader would question is made, changed or reversed, to write or supersede a numbered decision record. Also for recording what a device or system test showed.
---

# Decision records

Write one when you pick between real options, adopt a dependency, reverse an earlier decision, or record what a test on a real system showed. Skip it for choices the code already makes obvious.

## Steps

1. Find the decisions folder (usually `docs/decisions/`) and its index. Take the next number. Never reuse one.
2. Name the file `NNNN-short-slug.md`. Title it `# NNNN: What was decided`. Put `Status: accepted` on the next line, with who decided and the date if a person did.
3. Sections: Context (what forced the choice, options weighed, facts with sources), Decision (one clear statement), Consequences (what gets easier, what gets harder, what to revisit and when).
4. Keep it under one page. State findings as observed facts, with the version or environment they were observed on.
5. Add a row to the index in the same pull request.
6. To change an old decision, do not edit its body. Write a new record that says it supersedes the old one, then set the old record's Status to "superseded by" a link to the new one, and update both index rows. Fix live docs that still rely on the old decision.
7. Run the repository's docs check if it has one. It should catch a missing Status line or index row.
