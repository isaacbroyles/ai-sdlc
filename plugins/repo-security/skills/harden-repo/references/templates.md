# Templates and commands

Material for the `harden-repo` skill. Replace `OWNER`, `REPO`, and `DEFAULT_BRANCH`. Adapt each template to the repository instead of pasting it unchanged, and drop anything the repository does not use.

## Files

### SECURITY.md

```markdown
# Security policy

## Reporting a vulnerability

Please report privately through [GitHub's private vulnerability reporting](https://github.com/OWNER/REPO/security/advisories/new). Do not open a public issue.

You can expect an acknowledgement within 7 days. Please allow reasonable time to fix the issue before disclosing it.

## Supported versions

Only the latest release is supported. Install from a release tag or commit SHA rather than a moving branch.

## Verifying you have the real thing

The only official source is `github.com/OWNER/REPO`. Check the owner and spelling before installing or running anything from a copy.
```

Add a line under "Reporting" listing what counts as in scope, for example leaked credentials, ways to alter what ships without review, and hidden or obfuscated content.

### .github/CODEOWNERS

```
# Everything needs the maintainer. The paths below are the ones that can change
# what runs in CI, what gets published, or what users execute.
*                       @OWNER
/.github/               @OWNER
```

Add a line for each path that changes what is published or run, such as release configuration, install scripts, or plugin directories. For a team, use `@ORG/team-name`. A `CODEOWNERS` file only blocks merges when the ruleset requires code owner review.

### .github/dependabot.yml

```yaml
version: 2
updates:
  - package-ecosystem: github-actions
    directory: /
    schedule:
      interval: weekly
  # One block per ecosystem in use, for example:
  # - package-ecosystem: npm
  #   directory: /
  #   schedule:
  #     interval: weekly
  #   cooldown:
  #     default-days: 7
```

Dependabot updates actions that are pinned to a SHA with a version comment. The `cooldown` option delays adoption of brand-new releases, which blunts a freshly compromised version; include it where the ecosystem supports it.

### Workflow baseline

```yaml
permissions:
  contents: read

jobs:
  example:
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - uses: actions/checkout@<full-40-character-sha> # vX.Y.Z
        with:
          persist-credentials: false
      - name: Use untrusted input safely
        env:
          TITLE: ${{ github.event.pull_request.title }}
        run: printf '%s\n' "$TITLE"
```

Rules this baseline encodes:

- Top-level `permissions: contents: read`, with extra permissions granted per job, never globally.
- Third-party actions pinned to a full commit SHA. Look the SHA up from the action's own repository tags and keep the version in a trailing comment so Dependabot can update it.
- `persist-credentials: false` unless a later step must push.
- Event data goes through `env:` and is quoted in the script, never interpolated into `run:`.
- A `timeout-minutes` on every job.
- Avoid `pull_request_target` and `workflow_run`. If one is unavoidable, never check out or run code from the pull request head in it.

### Supply-chain lint (for repositories that ship instructions, prompts, plugins, or scripts)

Add a CI job that fails the build on any of these, and have `CODEOWNERS` cover the script and its workflow so the rules cannot be weakened unnoticed:

- executable bits and file types outside an allowlist inside the distributed directories;
- hooks, MCP server definitions, and bundled scripts, unless a maintainer deliberately allows them;
- zero-width, bidirectional, and other invisible Unicode characters, and HTML comments in Markdown;
- code blocks that pipe a download into a shell, decode base64, or use flags that skip safety checks;
- links to hosts outside an allowlist;
- marketplace or registry entries that point at external sources instead of in-repository paths.

Keep it dependency-free (the standard library of one language) so the check itself does not add supply-chain surface.

## Repository settings

Run each command only after the user has approved its group. Read the setting back afterwards.

### Default branch ruleset

Write the body to a file in your scratchpad, not into the repository, then:

```bash
gh api repos/OWNER/REPO/rulesets --input ruleset-default-branch.json
```

```json
{
  "name": "Protect default branch",
  "target": "branch",
  "enforcement": "active",
  "conditions": { "ref_name": { "include": ["~DEFAULT_BRANCH"], "exclude": [] } },
  "bypass_actors": [],
  "rules": [
    { "type": "deletion" },
    { "type": "non_fast_forward" },
    {
      "type": "pull_request",
      "parameters": {
        "required_approving_review_count": 0,
        "dismiss_stale_reviews_on_push": true,
        "require_code_owner_review": false,
        "require_last_push_approval": false,
        "required_review_thread_resolution": true
      }
    },
    {
      "type": "required_status_checks",
      "parameters": {
        "strict_required_status_checks_policy": true,
        "required_status_checks": [{ "context": "JOB_NAME" }]
      }
    }
  ]
}
```

Adjust before applying:

- `required_approving_review_count`: `0` for a single maintainer, `1` or more once there are two people who can approve each other.
- `require_code_owner_review`: set to `true` when `CODEOWNERS` is in place and there is a second person who can review.
- `required_status_checks`: use the real job names from the existing workflows, and omit the rule entirely if there is no CI yet. Add it once CI exists.
- Add `{ "type": "required_linear_history" }` or `{ "type": "required_signatures" }` only if the repository wants them.
- `bypass_actors` stays empty unless the user names an actor to allow.

To change an existing ruleset, list it with `gh api repos/OWNER/REPO/rulesets` and send the new body with `gh api -X PUT repos/OWNER/REPO/rulesets/ID --input FILE`.

### Tag ruleset

```bash
gh api repos/OWNER/REPO/rulesets --input ruleset-tags.json
```

```json
{
  "name": "Protect release tags",
  "target": "tag",
  "enforcement": "active",
  "conditions": { "ref_name": { "include": ["refs/tags/v*"], "exclude": [] } },
  "bypass_actors": [],
  "rules": [
    { "type": "deletion" },
    { "type": "non_fast_forward" },
    { "type": "update" }
  ]
}
```

With this in place a tag can be created once but never moved or deleted, which is what users and pinning rely on. Use the repository's actual tag pattern.

### Actions policy

```bash
# Read-only default token; Actions cannot approve pull requests
gh api -X PUT repos/OWNER/REPO/actions/permissions/workflow \
  -f default_workflow_permissions=read -F can_approve_pull_request_reviews=false

# Only GitHub-owned and verified actions, plus an explicit list
gh api -X PUT repos/OWNER/REPO/actions/permissions \
  -F enabled=true -f allowed_actions=selected
gh api -X PUT repos/OWNER/REPO/actions/permissions/selected-actions \
  -F github_owned_allowed=true -F verified_allowed=true \
  -f 'patterns_allowed[]=OWNER_OF_ACTION/ACTION@*'

# Outside contributors need approval before their workflows run
gh api -X PUT repos/OWNER/REPO/actions/permissions/fork-pr-contributor-approval \
  -f approval_policy=all_external_contributors
```

Build `patterns_allowed` from the actions the workflows already use, and leave it out if none are third-party. If the repository uses reusable workflows from other repositories, include them. If the fork approval endpoint returns `404`, the same choice is in the web UI under Settings, Actions, General, "Fork pull request workflows".

### Security features

```bash
gh api -X PATCH repos/OWNER/REPO \
  -f 'security_and_analysis[secret_scanning][status]=enabled' \
  -f 'security_and_analysis[secret_scanning_push_protection][status]=enabled'
gh api -X PUT repos/OWNER/REPO/vulnerability-alerts
gh api -X PUT repos/OWNER/REPO/automated-security-fixes
gh api -X PUT repos/OWNER/REPO/private-vulnerability-reporting
```

Code scanning default setup, for the languages the repository contains:

```bash
gh api -X PATCH repos/OWNER/REPO/code-scanning/default-setup \
  -f state=configured -f query_suite=default
```

Some of these are free only on public repositories. If one returns `403` or `422`, report that it needs a plan or an owner change, and do not retry with workarounds.

### Repository settings

```bash
gh api -X PATCH repos/OWNER/REPO \
  -F delete_branch_on_merge=true \
  -F has_wiki=false
```

Narrow merge methods with `allow_merge_commit`, `allow_squash_merge`, and `allow_rebase_merge` to the ones the repository actually uses. Leave `allow_forking` alone: forking is how outside contributors work, and the protections above are what make that safe.

### Read back

```bash
gh api repos/OWNER/REPO/rulesets
gh api repos/OWNER/REPO/actions/permissions/workflow
gh api repos/OWNER/REPO --jq '.security_and_analysis'
```
