# AI SDLC skills for Claude Code

Open-source [Claude Code](https://docs.claude.com/en/docs/claude-code/overview) skills for running an **AI-driven software development lifecycle (AI SDLC)**. They ship as a [Claude Code plugin marketplace](https://docs.claude.com/en/docs/claude-code/plugin-marketplaces), so any repository can install them with two commands instead of copying prompts around.

The marketplace has five plugins, each covering part of the lifecycle:

- [`git-workflow`](plugins/git-workflow/): a **GitHub flow skill** that takes a change from a fresh branch to a merged pull request.
- [`docs-driven-workflow`](plugins/docs-driven-workflow/): skills for repositories where specs, tasks, decision records and code live together, plus a skill that scaffolds the whole setup.
- [`release-automation`](plugins/release-automation/): sets up release-please so Conventional Commits drive versions, changelogs and GitHub Releases.
- [`android-app`](plugins/android-app/): CI and a signed-APK release workflow for sideloaded Android apps.
- [`repo-security`](plugins/repo-security/): audits a repository's security configuration and applies a hardening plan.

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Claude Code plugin marketplace](https://img.shields.io/badge/Claude%20Code-plugin%20marketplace-D97757)](https://docs.claude.com/en/docs/claude-code/plugin-marketplaces)
[![Agent Skills](https://img.shields.io/badge/format-Agent%20Skills%20(SKILL.md)-555)](https://docs.claude.com/en/docs/claude-code/skills)

## Quick start

In Claude Code:

```
/plugin marketplace add isaacbroyles/ai-sdlc
/plugin install git-workflow@ai-sdlc
```

Install any other plugin the same way, for example `/plugin install release-automation@ai-sdlc`. Installing `android-app` also installs `docs-driven-workflow` and `release-automation`.

Then ask for what you want the way you normally would, e.g. *"start work on fixing the login redirect"*, *"open a PR for this"*, or *"set up release-please for this repo"*. The matching skill loads on its own.

To pick up new releases later, run `/plugin marketplace update ai-sdlc`.

## From idea to shipped app

How the skills fit together when you start a new app: bootstrap the docs once, then build it one small pull request at a time.

```mermaid
flowchart TD
    idea(["App idea or design doc"])
    release(["App release:<br/>merge the release PR"])

    subgraph build["3. Build one task"]
        direction LR
        task["<b>task-pr</b><br/>code, tests and docs<br/>(decision-record or<br/>device-spike if needed)"]
        check["<b>docs-consistency-check</b><br/>do code and docs agree?"]
        flow["<b>github-flow</b><br/>pull request, CI, merge<br/>when you approve"]
        task --> check --> flow
    end

    subgraph plan["2. Plan"]
        direction LR
        spec["<b>spec-to-tasks</b><br/>split the design into<br/>one-PR tasks"]
        tasks["<b>docs/tasks.md</b><br/>the task list"]
        spec --> tasks
    end

    subgraph setup["1. Bootstrap once"]
        direction LR
        docs["<b>bootstrap-docs-workflow</b><br/>agent instructions, docs,<br/>PR template, docs check"]
        extras["<b>Optional setup</b><br/>setup-release-please<br/>bootstrap-android-app<br/>audit-repo-security<br/>harden-repo"]
        docs --> extras
    end

    idea --> setup
    setup --> plan
    plan -->|next task| build
    build -->|more tasks| plan
    build -->|ready to ship| release
    release -->|feedback and new ideas| plan
```

## Plugins and skills

| Plugin | Skill | SDLC phase | What it does |
|---|---|---|---|
| [`git-workflow`](plugins/git-workflow/) | [`github-flow`](plugins/git-workflow/skills/github-flow/SKILL.md) | Implement, review, release | Runs GitHub flow end to end: branch from the latest default branch, commit, verify, open a pull request, watch CI (fixing failures, up to 3 attempts), merge, clean up, and report any deploy. |
| [`docs-driven-workflow`](plugins/docs-driven-workflow/) | [`spec-to-tasks`](plugins/docs-driven-workflow/skills/spec-to-tasks/SKILL.md), [`task-pr`](plugins/docs-driven-workflow/skills/task-pr/SKILL.md), [`decision-record`](plugins/docs-driven-workflow/skills/decision-record/SKILL.md), [`device-spike`](plugins/docs-driven-workflow/skills/device-spike/SKILL.md), [`docs-consistency-check`](plugins/docs-driven-workflow/skills/docs-consistency-check/SKILL.md), [`bootstrap-docs-workflow`](plugins/docs-driven-workflow/skills/bootstrap-docs-workflow/SKILL.md) | Plan, implement, review | Six skills for repos where design, tasks, decisions and code live together: split a spec into one-PR tasks, implement a task, record decisions, run hardware spikes, check docs for contradictions, and scaffold the whole workflow in a new or existing repo. |
| [`release-automation`](plugins/release-automation/) | [`setup-release-please`](plugins/release-automation/skills/setup-release-please/SKILL.md) | Release | Sets up release-please so Conventional Commits drive version bumps, changelogs, tags and GitHub Releases, for one package or a monorepo. |
| [`android-app`](plugins/android-app/) | [`bootstrap-android-app`](plugins/android-app/skills/bootstrap-android-app/SKILL.md) | Implement, release | Adds Android CI and a signed-APK release workflow for GitHub Releases and Obtainium. Installs `docs-driven-workflow` and `release-automation` with it. |
| [`repo-security`](plugins/repo-security/) | [`audit-repo-security`](plugins/repo-security/skills/audit-repo-security/SKILL.md), [`harden-repo`](plugins/repo-security/skills/harden-repo/SKILL.md) | Set up, release | Audits a repository's GitHub configuration and contents (branch protection, Actions, secrets, workflows, dependencies, policy files) into a ranked plan, then applies it: file fixes through a pull request, repository rulesets and security settings through the API after you approve each group. |

Each plugin's README lists its skills, the settings a repository can override, and an example `CLAUDE.md` snippet.

## How the skills work

- **Your repository's conventions win.** Each skill reads the consuming repository's own instructions (`CLAUDE.md`, `AGENTS.md`, `CONTRIBUTING.md`, PR templates, CI workflows, `git log`) and follows them over its defaults: branch names, commit format, task IDs, local checks, merge method.
- **Safe by default.** Anything irreversible or outward-facing, such as merging, defaults to asking first. The skills never force-push, bypass branch protection, skip hooks, or approve their own pull requests.
- **Generic and portable.** Nothing in a skill is tied to one project. Settings that differ per repository are documented with a default for each.

## Versions and releases

All plugins share one version. Every release is listed in [`CHANGELOG.md`](CHANGELOG.md) and on the [GitHub Releases page](https://github.com/isaacbroyles/ai-sdlc/releases). Releases are cut automatically with release-please, set up with this repository's own `release-automation` plugin; [`docs/releasing.md`](docs/releasing.md) describes the process.

## FAQ

### What is an AI SDLC?

An AI-driven software development lifecycle is one where a coding agent carries out SDLC steps, such as branching, implementing, testing, opening pull requests, responding to CI, and releasing, under rules the team writes down once. This repository packages those rules as reusable agent skills.

### What is a Claude Code skill?

A skill is a folder with a `SKILL.md` file: YAML frontmatter (`name`, `description`) plus instructions. Claude Code loads a skill automatically when a request matches its description. Skills are bundled into plugins, and plugins are distributed through marketplaces like this one. See the [Claude Code skills docs](https://docs.claude.com/en/docs/claude-code/skills).

### Can I use the GitHub flow skill with my existing branch and PR rules?

Yes. Add a short "Git workflow" section to your repository's `CLAUDE.md` with only what differs from the defaults (branch naming, title format, pre-push checks, merge method, whether to merge without asking). The [`git-workflow` README](plugins/git-workflow/README.md#configuring-it-for-your-repository) has a full example.

### Does it work with agents other than Claude Code?

The skills use the plain `SKILL.md` format and describe the workflow rather than Claude-specific tools, but today they are only tested with Claude Code.

## Contributing

Contributions are welcome, especially skills for other SDLC phases. See [`CONTRIBUTING.md`](CONTRIBUTING.md).

## License

[MIT](LICENSE)
