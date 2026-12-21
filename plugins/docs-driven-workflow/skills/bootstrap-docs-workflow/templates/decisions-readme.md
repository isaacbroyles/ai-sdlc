# Decision records index

Write this to `docs/decisions/README.md`. Rows are added as records are written; check-docs.sh requires one per record.

````markdown
# Decision records

One short file per decision a later reader might question: context, decision, consequences. Number them in order and never reuse a number. Each file has a `Status:` line. To change a decision, add a new record that supersedes the old one, and in the same pull request set the old record's status to "superseded by" a link to the new record and add a row below.

| # | Decision | Status |
| --- | --- | --- |
````
