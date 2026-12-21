---
name: harden-repo
description: Use when asked to lock down or harden a repository's security, such as "harden this repo", "apply the security plan", "set up branch protection and security policy", or when setting up a new repository to meet security standards. Applies a hardening plan, usually the output of audit-repo-security. Policy and workflow files go in through a pull request, and repository settings are applied through the GitHub API only after the user approves each group.
argument-hint: "[owner/repo, or which parts of the plan to apply]"
---

# Harden a repository

Turn a security plan into changes. If there is no plan yet, run the `audit-repo-security` skill first, or do a quick audit yourself with its checks, and show the user the result before changing anything.

If invoked with arguments (`$ARGUMENTS`), treat them as the target `owner/repo` or the part of the plan to apply.

Two kinds of change are involved, and they are handled differently:

- **File changes** (`SECURITY.md`, `CODEOWNERS`, Dependabot config, workflow fixes, lint checks). They are reviewable and reversible, so they go through a pull request. Use the repository's `github-flow` skill if it is installed, otherwise follow the repository's own PR conventions.
- **Repository settings** (branch rules, Actions policy, security features). They take effect immediately and can lock people out or change who can do what, so each group is shown to the user and applied only after they say yes.

## Repository conventions come first

Read `CLAUDE.md` / `AGENTS.md` and `CONTRIBUTING.md` before changing anything. Each repository can set:

| Setting | Default when the repository says nothing |
|---|---|
| Required approving reviews | `0` for a single maintainer, `1` when there are two or more people with write access |
| Pull request required for the default branch | Yes |
| Required status checks | The jobs from the existing pull request workflows; none if there is no CI |
| Admin bypass of branch rules | None. Rules apply to administrators |
| Tag protection | Block deletion and rewriting for `v*` tags |
| Allowed actions | GitHub-owned and verified creators, plus any third-party actions already in use, pinned by SHA |
| Outside-contributor workflow approval | Required for all outside contributors |
| Security contact for `SECURITY.md` | GitHub private vulnerability reporting |
| Code owner | The repository owner, for the whole repository and for `.github/` |
| Changes outside the plan | None. Do not add controls the plan did not list |

## 1. Confirm scope

Restate the plan as a checklist, split into **file changes**, **settings**, and **manual steps** (anything needing the web UI, an organization owner, or a secret rotation). Ask the user to confirm or trim it. Confirm the target repository by name before any write: `gh repo view --json nameWithOwner`.

For a single maintainer, say plainly what each protection will do to their own workflow. Examples: "pull request required" means they can no longer push straight to the default branch, and "1 required approval" means they could not merge their own pull requests.

## 2. File changes through a pull request

Branch, make the changes, and open one pull request, or a few small ones if the plan is large. Templates for each file are in [references/templates.md](references/templates.md). Typical contents:

- `SECURITY.md`: private reporting channel, response expectation, supported versions, and the one official source for the project.
- `.github/CODEOWNERS`: ownership of `.github/` and of any path that changes what users run or what gets published.
- `.github/dependabot.yml`: one entry per ecosystem in use, always including `github-actions`.
- Workflow fixes: top-level `permissions: contents: read`, actions pinned to full commit SHAs with a version comment, untrusted `${{ github.event.* }}` values moved into `env:`, and `persist-credentials: false` on checkout. Resolve each SHA from the action's repository; do not invent one.
- Supply-chain lint, for repositories that distribute instructions, prompts, plugins, or scripts: a CI check against hidden Unicode, HTML comments, executables, shell-pipe installs, and unlisted link hosts.
- `.gitignore` entries for env files, keys, and local tool settings.
- Issue and pull request templates that warn against pasting credentials.

Rules for these changes:

- Do not weaken or remove an existing check to make the change pass.
- Verify locally what you can (workflow syntax, lint scripts), then let CI run on the pull request.
- A new required status check must exist and pass before you require it in a ruleset (see step 3), or merging gets blocked.
- Do not merge without the user's go-ahead, unless the repository's instructions say otherwise.

## 3. Repository settings through the API

Apply settings only after the file changes that they depend on have landed, for example required status checks after the workflow that provides them is merged. Commands and request bodies are in [references/templates.md](references/templates.md). Handle them in these groups, and ask before each group:

1. **Default branch ruleset:** pull request required, required checks, block force-push and deletion, no admin bypass by default.
2. **Tag ruleset:** block deletion and updates for release tags.
3. **Actions policy:** read-only default token, Actions cannot approve pull requests, restricted allowed actions, approval for outside-contributor workflows.
4. **Security features:** secret scanning, push protection, Dependabot alerts and security updates, private vulnerability reporting, code scanning where supported.
5. **Repository settings:** delete head branches on merge, narrow merge methods, disable unused features such as the wiki.

For each group: show the exact change, apply it, then read the setting back and confirm it took effect. A `403` or `404` means missing rights or an unavailable feature. Report it and move on; do not try another route around it.

Prefer repository rulesets over classic branch protection. Rulesets are visible in one place, can be tested in `evaluate` mode first on supporting plans, and cover tags. If the repository already has classic protection that satisfies the plan, leave it.

## 4. Manual steps

List what the skill cannot or should not do, and give the user exact instructions:

- enabling two-factor authentication or organization-level policies;
- rotating any credential found in history, then revoking the old one (rewriting history alone does not make a leaked secret safe);
- reviewing installed apps, deploy keys, and collaborators the audit flagged;
- configuring OIDC trusted publishing on the package registry's side;
- anything a plan item marks as needing the web UI.

## 5. Verify and report

Re-run the audit checks for everything you changed. Report, per plan item, one of: **done and verified**, **done, could not verify**, **skipped (user declined)**, **blocked (reason)**, or **manual (what is left)**. State what changed for contributors and for the maintainer day to day, and keep the list of manual steps at the end where it will not be missed.

## Guardrails

- Never apply a setting without the user's approval for that group, and never change settings on a repository the user did not name.
- Never use admin override to push or merge. Do not add a bypass actor to a ruleset unless the user asks for one by name.
- Do not lock the user out: before requiring reviews or checks, confirm the user can still merge their own work, and tell them how to loosen the rule.
- Never print, log, or commit secret values. Do not create, rotate, or delete secrets on your own.
- Do not change repository visibility, transfer, archive, or delete anything.
- Do not rewrite history or force-push to remove a leaked secret. Recommend rotation, and leave history rewriting to the user.
- Do not install a third-party action or tool you have not named to the user, and always pin it to a full commit SHA.
- Stop and ask when the state is surprising: an existing ruleset that conflicts, settings that differ from what the audit saw, or a `403` on something the plan needs.
