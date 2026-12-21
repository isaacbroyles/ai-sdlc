# release-automation

Sets up [release-please](https://github.com/googleapis/release-please) in a repository so releases stop being manual: Conventional Commits drive the version bump and changelog, merging the release pull request creates the tag and GitHub Release.

| Skill | What it does |
|---|---|
| [`setup-release-please`](skills/setup-release-please/SKILL.md) | Writes the release-please config, manifest and a release workflow from [templates](skills/setup-release-please/templates/), for one package or a monorepo, and lists the one-time setting only the owner can change. |

## Install

```
/plugin marketplace add isaacbroyles/ai-sdlc
/plugin install release-automation@ai-sdlc
```

[`android-app`](../android-app/) depends on this plugin and adds a signed-APK publish job on top.

## Settings a repository can override

Ask-before values for the skill: single package or monorepo, the package names and paths, files that carry a version (for example `plugin.json`), whether releases start as drafts, and whether to start on pre-release versions. Everything else follows the repository's own `CLAUDE.md` or `AGENTS.md`.

The skill never changes repository settings or secrets; it lists the steps for the owner.
