# Audit checks

Commands for the `audit-repo-security` skill. Replace `OWNER/REPO` with the target. Every command here only reads. A `404` or `403` on a settings endpoint usually means missing admin rights or an unavailable feature (for example on a private repository without the paid plan), so record it as "unknown" rather than "passed".

## GitHub configuration

### Default branch protection

```bash
gh api repos/OWNER/REPO/rulesets
gh api repos/OWNER/REPO/rules/branches/DEFAULT_BRANCH
gh api repos/OWNER/REPO/branches/DEFAULT_BRANCH/protection
```

Good looks like, for the default branch:

- pull requests required before merging;
- required status checks that match the real CI job names, and branches must be up to date;
- force-pushes and deletion blocked;
- conversation resolution required;
- the rules apply to administrators, or the only bypass is a deliberate, named actor;
- for a repository with several maintainers: at least one approving review, stale approvals dismissed on new commits, code owner review required for sensitive paths;
- optional: linear history, signed commits.

A single-maintainer repository that requires one approval cannot merge its own pull requests. Prefer "pull request required, 0 approvals, required checks, code owners for sensitive paths" in that case, and say so in the plan.

### Tags and releases

```bash
gh api repos/OWNER/REPO/rulesets --jq '.[] | select(.target=="tag")'
gh api repos/OWNER/REPO/releases --jq '.[0:5] | .[] | {tag_name, immutable, draft, prerelease}'
```

Good looks like: a tag ruleset that blocks deletion and updates for release tags (for example `v*`), so a published version cannot be silently moved. Release immutability, where available, is better still.

### Actions policy

```bash
gh api repos/OWNER/REPO/actions/permissions
gh api repos/OWNER/REPO/actions/permissions/workflow
gh api repos/OWNER/REPO/actions/permissions/selected-actions
gh api repos/OWNER/REPO/actions/permissions/fork-pr-contributor-approval
gh api repos/OWNER/REPO/actions/runners
```

Good looks like:

- `default_workflow_permissions` is `read`;
- `can_approve_pull_request_reviews` is `false`;
- allowed actions are `selected` (GitHub-owned, verified creators, plus an explicit pattern list), or at minimum all actions are pinned to commit SHAs;
- workflows from outside contributors require approval (`all_external_contributors`, or at least first-time contributors);
- no self-hosted runners on a public repository.

### Security features

```bash
gh api repos/OWNER/REPO --jq '.security_and_analysis'
gh api repos/OWNER/REPO/vulnerability-alerts -i
gh api repos/OWNER/REPO/private-vulnerability-reporting
gh api repos/OWNER/REPO/code-scanning/default-setup
gh api repos/OWNER/REPO/dependabot/alerts --jq 'length'
gh api repos/OWNER/REPO/secret-scanning/alerts --jq 'length'
gh api repos/OWNER/REPO/code-scanning/alerts --jq 'length'
```

Good looks like: secret scanning and push protection enabled, Dependabot alerts and security updates enabled, private vulnerability reporting enabled, code scanning configured for the languages present, and no unresolved alerts. Open alerts are findings in their own right.

### Access

```bash
gh api repos/OWNER/REPO/collaborators --jq '.[] | {login, role_name}'
gh api repos/OWNER/REPO/keys --jq '.[] | {title, read_only, created_at}'
gh api repos/OWNER/REPO/hooks --jq '.[] | {name, active, config: {url: .config.url}}'
gh api repos/OWNER/REPO/invitations
```

For an organization also check:

```bash
gh api orgs/ORG --jq '{two_factor_requirement_enabled, default_repository_permission, members_can_create_public_repositories}'
gh api orgs/ORG/installations --jq '.installations[] | {app_slug, repository_selection, permissions}'
```

Good looks like: the fewest people with write or admin, no stale invitations, deploy keys read-only and recognized, webhooks that point to known hosts, apps scoped to selected repositories, 2FA required, default member permission `read` or `none`.

### Secrets and environments

```bash
gh api repos/OWNER/REPO/actions/secrets --jq '.secrets[].name'
gh api repos/OWNER/REPO/actions/variables --jq '.variables[].name'
gh api repos/OWNER/REPO/environments --jq '.environments[] | {name, protection_rules}'
```

Names only. Good looks like: deploy and publish secrets live in an environment that requires reviewers and is limited to the default branch, and no repository-wide secret exists that a pull request workflow could reach.

### Repository and merge settings

```bash
gh repo view --json mergeCommitAllowed,squashMergeAllowed,rebaseMergeAllowed,deleteBranchOnMerge,autoMergeAllowed,isSecurityPolicyEnabled,hasWikiEnabled
gh api repos/OWNER/REPO --jq '{allow_forking, web_commit_signoff_required, has_wiki, has_projects}'
```

Good looks like: head branches deleted on merge, merge methods narrowed to what the project uses, a security policy detected, and a wiki disabled unless it is used (a public wiki can be edited by outsiders on some configurations).

## Repository contents

### Workflows

Read every file under `.github/workflows/`. Flag each of these:

```bash
grep -rnE "pull_request_target|workflow_run" .github/workflows
grep -rnE "uses: [^#@]+@[^ ]+" .github/workflows | grep -vE "@[0-9a-f]{40}"
grep -rnE "\\$\\{\\{ *github\\.(event\\.(issue|pull_request|comment|review|head_commit|commits)|head_ref)" .github/workflows
grep -rLE "^permissions:" .github/workflows
grep -rn "runs-on:.*self-hosted" .github/workflows
grep -rnE "secrets\\.|ACTIONS_" .github/workflows
```

How to read the hits:

- **`pull_request_target` / `workflow_run`** run with repository secrets and a write token. They are safe only if they never check out or execute code from the pull request head. A checkout of `github.event.pull_request.head.*` in such a workflow is Critical.
- **Unpinned `uses:`** (a tag or branch instead of a 40-character SHA) lets the action's owner, or an attacker who takes it over, change what runs. Third-party actions matter most. A trailing `# vX.Y.Z` comment keeps the SHA readable.
- **`${{ github.event.* }}` inside `run:`** is script injection: an issue title or branch name becomes shell. The fix is to pass it through an `env:` variable and quote it in the script.
- **No top-level `permissions:`** means the token falls back to the repository default. Prefer an explicit `contents: read` and grant more per job.
- **Secrets** should be referenced only in jobs that need them, never in jobs triggered by untrusted pull requests, and never echoed.
- **Caches** shared between untrusted and trusted workflows can be poisoned; note any `actions/cache` use in a `pull_request_target` workflow.

### Dependencies

```bash
ls package-lock.json yarn.lock pnpm-lock.yaml Gemfile.lock poetry.lock uv.lock requirements*.txt go.sum Cargo.lock 2>/dev/null
cat .github/dependabot.yml 2>/dev/null
ls renovate.json .github/renovate.json 2>/dev/null
```

Good looks like: a committed lockfile for every ecosystem, and a Dependabot (or Renovate) entry for each ecosystem plus `github-actions`. Flag dependencies installed from a git URL or an unpinned remote script. For Docker, flag base images referenced only by a mutable tag and containers that run as root without need.

### Secrets in the tree and history

Use a dedicated scanner if one is installed (`gitleaks detect`, `trufflehog git file://.`). Otherwise do a pattern pass:

```bash
git ls-files | grep -iE "\.(pem|key|p12|pfx|env)$|id_rsa|credentials|\.npmrc|\.pypirc"
git grep -nIE "AKIA[0-9A-Z]{16}|ghp_[A-Za-z0-9]{36}|github_pat_[A-Za-z0-9_]{20,}|xox[baprs]-[A-Za-z0-9-]+|sk-[A-Za-z0-9]{20,}|-----BEGIN [A-Z ]*PRIVATE KEY-----"
git log --all -p -S"-----BEGIN" --oneline | head -50
```

Report the file, commit, and kind of credential. Never paste the value into the report.

### Policy files

```bash
ls SECURITY.md .github/SECURITY.md docs/SECURITY.md .github/CODEOWNERS CODEOWNERS LICENSE .gitignore CONTRIBUTING.md CODE_OF_CONDUCT.md 2>/dev/null
ls .github/ISSUE_TEMPLATE .github/pull_request_template.md 2>/dev/null
```

Good looks like:

- `SECURITY.md` names a private reporting channel, a response time, and the supported versions;
- `CODEOWNERS` covers `.github/`, release and publishing configuration, and anything that runs on users' machines;
- `.gitignore` excludes env files, keys, and local tool settings;
- issue templates warn people not to paste credentials or logs containing them.

### Executable surface and hidden content

For repositories that distribute prompts, skills, plugins, or scripts:

```bash
git ls-files | grep -E "\.(sh|bash|zsh|ps1|bat|exe|dll|so|dylib|jar|pyc)$"
git ls-files -s | grep -E "^100755"
git grep -nIP "[\x{200B}-\x{200F}\x{202A}-\x{202E}\x{2060}-\x{2064}\x{FEFF}]"
git grep -nIE "<!-{2}" -- "*.md"
git grep -nIE "(curl|wget)[^|]*\|[^a-z]*(ba|z)?sh|base64 +(-d|--decode)"
```

Good looks like: a CI check that fails on hidden Unicode, HTML comments, executable bits, and shell-pipe installs, plus an allowlist of file types and link hosts, so a malicious change cannot slip into content that others run with their own permissions.

### Release and publishing path

Find publish steps (`npm publish`, `twine upload`, `docker push`, `gh release create`, deploy actions) and check:

- credentials are short-lived (OIDC trusted publishing) rather than long-lived tokens stored as secrets;
- publishing runs only from tags or the default branch, behind a protected environment;
- there is provenance or attestation where the ecosystem supports it;
- the README names the single official source and install command, to blunt lookalike repositories.
