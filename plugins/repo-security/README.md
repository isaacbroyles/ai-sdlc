# repo-security: repository security skills for Claude Code

A Claude Code plugin from [ai-sdlc](../../README.md) for getting a GitHub repository aligned with security best practices, ideally when it is set up and before it gets popular. It is built for open-source projects where outsiders can open pull requests, fork, and install what you publish.

## Skills

### `audit-repo-security`

Read-only. Reviews the repository's GitHub configuration (rulesets and branch protection, tag protection, Actions policy, secret scanning, access, secrets and environments) and its contents (workflows, dependencies, secrets in history, policy files, executable surface, publishing path). It returns a ranked plan, with a short "cheap now, expensive later" list of what is easiest to fix before the project has users. It changes nothing.

### `harden-repo`

Applies the plan. File changes (`SECURITY.md`, `CODEOWNERS`, Dependabot config, workflow fixes, supply-chain lint) go in through a pull request. Repository settings (branch and tag rulesets, Actions policy, security features) are applied through the GitHub API, one group at a time, only after you approve each group, and each is read back to confirm. Anything it cannot or should not do, such as rotating a leaked credential, is left as a manual step.

Both skills are generic. Anything specific to your repository goes in that repository's `CLAUDE.md`, and the skills read it first.

## Install

```
/plugin marketplace add isaacbroyles/ai-sdlc
/plugin install repo-security@ai-sdlc
```

Then ask, for example, *"audit this repo's security"* and, after reading the plan, *"harden it"*. The `gh` CLI must be authenticated with admin rights on the repository for the settings checks and changes. Without admin rights the audit reports what it could not check.

## Configuring it for your repository

Add a section like this to the consuming repository's `CLAUDE.md`. Include only what differs from the defaults. With no settings, the skills assume a public repository, a single maintainer, no admin bypass, and ask before every settings change.

```markdown
## Repository security

- Maintainers: two people with write access, so require 1 approving review and code owner review.
- Required checks on `main`: `lint` and `test`.
- Allowed third-party actions: `docker/build-push-action`, `codecov/codecov-action`.
- Publishing uses OIDC trusted publishing from the `release` environment. Never add long-lived tokens.
- Do not enable code scanning; we use an external scanner.
- Security contact: security@example.com instead of GitHub private reporting.
```

### Defaults

| Setting | Default |
|---|---|
| Required approving reviews | `0` for a single maintainer, `1` with two or more people with write access |
| Admin bypass of branch rules | None |
| Tag protection | Block deletion and rewriting of `v*` tags |
| Actions token | Read-only, and Actions cannot approve pull requests |
| Outside-contributor workflows | Require approval |
| Security contact | GitHub private vulnerability reporting |
| Applying settings | Ask before each group |

### Permissions

To let the audit run without a prompt at every step, allow the read-only commands in the consuming repository's `.claude/settings.json`:

```json
{
  "permissions": {
    "allow": [
      "Bash(gh auth status:*)",
      "Bash(gh repo view:*)",
      "Bash(gh api repos/*/*/rulesets:*)",
      "Bash(gh api repos/*/*/actions/permissions:*)",
      "Bash(gh pr view:*)"
    ]
  }
}
```

Leave `gh api -X` (PUT, PATCH, POST) off the list so every settings change still needs your approval.

### Notes for single maintainers

- Requiring one approving review means you could not merge your own pull requests, so the default is a required pull request with required checks and no required approvals. Add a second maintainer, then raise it.
- No admin bypass means the rules apply to you, too. That is deliberate: it keeps a compromised token or session from rewriting your default branch. Loosening a rule is a deliberate edit to the ruleset, not a flag on a command.
