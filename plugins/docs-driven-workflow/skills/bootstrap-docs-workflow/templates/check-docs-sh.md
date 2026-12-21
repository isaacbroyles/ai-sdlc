# Docs check script

Write this to `tools/check-docs.sh`. Make it executable.

````bash
#!/usr/bin/env bash
# Cheap consistency checks between docs/tasks.md, docs/ux.md and docs/decisions/.
# No network. Run from anywhere: tools/check-docs.sh
set -u
shopt -s nullglob
cd "$(dirname "$0")/.."
fail=0
err() { echo "check-docs: $*" >&2; fail=1; }

# 1. Relative markdown links in docs and top-level files resolve.
for f in README.md AGENTS.md docs/*.md docs/decisions/*.md; do
  [ -f "$f" ] || continue
  dir=$(dirname "$f")
  grep -o ']([^)#]*\(#[^)]*\)\?)' "$f" | sed 's/^](//; s/)$//; s/#.*//' | while read -r target; do
    case "$target" in ''|http*|mailto:*) continue ;; esac
    [ -e "$dir/$target" ] || echo "check-docs: $f links to missing $target" >&2
  done
done > /tmp/check-docs-links.$$ 2>&1
if [ -s /tmp/check-docs-links.$$ ]; then cat /tmp/check-docs-links.$$ >&2; fail=1; fi
rm -f /tmp/check-docs-links.$$

# 2. UX ids: every id used in tasks.md is defined in ux.md, and every task id in ux.md is a row in tasks.md.
defined=$(grep -o '^| UX-[0-9]*' docs/ux.md | sed 's/| //' | sort -u)
for id in $(grep -o 'UX-[0-9][0-9]*' docs/tasks.md | sort -u); do
  echo "$defined" | grep -qx "$id" || err "tasks.md cites $id, not defined in ux.md"
done
tasks=$(grep -o '^| M[0-9]*\.[0-9]*' docs/tasks.md | sed 's/| //' | sort -u)
for id in $(grep '^| UX-' docs/ux.md | grep -o 'M[0-9]*\.[0-9]*' | sort -u); do
  echo "$tasks" | grep -qx "$id" || err "ux.md cites task $id, not a row in tasks.md"
done

# 3. Task dependencies exist.
for id in $(grep '^| M' docs/tasks.md | awk -F'|' '{print $5}' | grep -o 'M[0-9]*\.[0-9]*' | sort -u); do
  echo "$tasks" | grep -qx "$id" || err "tasks.md depends on unknown task $id"
done

# 4. Decision records: Status line, listed in the index, and cited decisions exist.
for f in docs/decisions/0*.md; do
  b=$(basename "$f")
  grep -q '^Status:' "$f" || err "$b has no Status line"
  grep -q "($b)" docs/decisions/README.md || err "$b is missing from docs/decisions/README.md"
done
for n in $(grep -rhoi 'decision 00[0-9][0-9]' $(ls -d docs README.md AGENTS.md 2>/dev/null) | grep -o '00[0-9][0-9]' | sort -u); do
  ls docs/decisions/$n-*.md >/dev/null 2>&1 || err "decision $n is cited but has no record"
done

[ "$fail" = 0 ] && echo "check-docs: ok"
exit "$fail"
````
