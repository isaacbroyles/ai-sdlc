---
name: audit-repo-security
description: Use when setting up a new repository, preparing to open-source one, or when asked to review a repository's security posture, such as "audit this repo's security", "is this repo locked down", or "what should we harden before this gets popular". Read-only. Reviews the GitHub configuration (branch protection, Actions, secret scanning, access) and the repository contents (workflows, dependencies, secrets, policy files), then produces a prioritized hardening plan. It changes nothing.
argument-hint: "[owner/repo, or blank for the current repository]"
---

# Audit repository security

Review a GitHub repository the way a security engineer would before it gets popular, then hand back a ranked plan. The goal is to find what is cheap to fix now and expensive or impossible to fix once the project has users, contributors, and a history. This skill only reads. Applying the plan is the job of the `harden-repo` skill, and only after the user approves it.

If invoked with arguments (`$ARGUMENTS`), treat them as the target `owner/repo`. Otherwise use the repository in the current directory.

## Repository conventions come first

Each repository decides its own risk tolerance. Before auditing, read `CLAUDE.md` / `AGENTS.md`, `CONTRIBUTING.md`, and any existing `SECURITY.md`, and note anything that sets policy, such as who may merge or what is intentionally public.

| Setting | Default when the repository says nothing |
|---|---|
| Threat model | Public repository that may attract many outside contributors, forks, and automated scrapers |
| Maintainers | Assume a single maintainer, and check before recommending required reviews that would lock them out |
| Release model | Detect it: tags, GitHub releases, package publishing, deploys on push |
| Severity bar for the plan | Report everything, ranked; mark the "cheap now" items separately |

## 1. Establish the facts

```bash
gh auth status
gh repo view --json nameWithOwner,visibility,isFork,defaultBranchRef,owner,licenseInfo,hasIssuesEnabled,hasWikiEnabled,hasDiscussionsEnabled
```

Record: visibility, whether the owner is a user or an organization (organization-only features differ), default branch, which ecosystems are in use (`package.json`, `requirements.txt`, `go.mod`, `Cargo.toml`, `Gemfile`, `Dockerfile`, workflows), and whether the repository publishes anything (packages, containers, releases, a marketplace listing, a deployed site).

If `gh` is unauthenticated or lacks admin rights on the repository, say which checks you could not make. Many settings endpoints return 403 or 404 without admin access. Report that gap; do not guess.

## 2. Audit the GitHub configuration

Run the checks in [references/checks.md](references/checks.md), section "GitHub configuration". They cover:

- **Default branch protection:** a ruleset or branch protection that requires pull requests, required status checks, blocks force-pushes and deletion, and applies to administrators too.
- **Tags and releases:** whether release tags are protected from deletion and rewriting.
- **Actions policy:** default `GITHUB_TOKEN` permissions, whether Actions may approve pull requests, which actions are allowed, and the approval policy for workflows from outside contributors and first-time contributors.
- **Security features:** secret scanning, push protection, Dependabot alerts and security updates, code scanning, private vulnerability reporting.
- **Access:** collaborators and their roles, deploy keys, webhooks, installed apps, and, for organizations, 2FA enforcement and default member permissions.
- **Secrets and environments:** names only. Never read, print, or log secret values.
- **Merge settings:** allowed merge methods, auto-delete of head branches, and whether the repository allows forking and which discussion or wiki surfaces are open to the public.

## 3. Audit the repository contents

Run the checks in [references/checks.md](references/checks.md), section "Repository contents". They cover:

- **Workflows:** `pull_request_target` or `workflow_run` that checks out or runs untrusted pull request code, expressions like `${{ github.event.* }}` interpolated into `run:` steps (script injection), missing top-level `permissions:`, actions referenced by tag or branch instead of a full commit SHA, secrets exposed to forked pull requests, and self-hosted runners on a public repository.
- **Dependencies:** missing or unpinned lockfiles, no Dependabot or equivalent for every ecosystem in use (including `github-actions`), and install scripts or dependencies fetched from unpinned sources.
- **Secrets in the tree and history:** a scan of the working tree and `git log` for credentials, private keys, and tokens. Report the location and kind, never the value.
- **Policy files:** `SECURITY.md` (with a private reporting channel), `CODEOWNERS` covering workflows and release-affecting paths, `LICENSE`, a `.gitignore` that excludes env files and keys, and issue and pull request templates that do not invite people to paste secrets.
- **Executable surface and hidden content:** for repositories that distribute instructions, prompts, plugins, or scripts to other people, whether there is a check against hidden Unicode, HTML comments, executables, and `curl | sh` patterns, since the consumers run these with their own permissions.
- **Release and publishing path:** how artifacts reach users, whether publishing uses short-lived OIDC credentials or long-lived tokens, and whether release provenance can be verified.
- **Lookalike risk:** whether the README tells users the one official source, since popular projects attract impersonators.

## 4. Write the plan

Report findings ranked by severity: **Critical** (exploitable now, such as a leaked credential or an injectable workflow), **High** (an unprotected default branch, over-broad token permissions), **Medium**, **Low**. Each finding states:

- what is wrong or missing and where, with the evidence (the setting value, file and line);
- why it matters if the project becomes popular;
- the fix, and whether it lands as a **file change** (through a pull request) or a **repository setting** (applied through the API), or **manual** (needs the user in the web UI or a secret rotated);
- any trade-off, especially for a single maintainer (for example, required approvals can block the only maintainer from merging).

End with a short **Cheap now, expensive later** list. These are items whose cost grows with adoption: protecting the default branch and tags before there are contributors, pinning actions and enabling Dependabot before the workflow count grows, enabling push protection before a secret lands in history, setting a `SECURITY.md` and private reporting channel before the first report arrives, and constraining who can trigger workflows before the first hostile pull request.

Also list what you could not check and why.

## Guardrails

- Read-only. Do not change settings, files, branches, or secrets while auditing.
- Never print secret values, tokens, or private keys. Report that one exists and where.
- If you find a live credential in history, tell the user first and recommend rotating it. Rewriting history does not make a leaked secret safe.
- Do not report a finding you did not verify. If an endpoint was unreachable, mark the check "unknown", not "passed".
- Offer to run `harden-repo` on the plan, and wait for the user's go-ahead.
