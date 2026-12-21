# android-app

Bootstraps the build, CI and release setup for a small Kotlin and Jetpack Compose app that is distributed as a signed APK through GitHub Releases, for example installed and updated with Obtainium.

| Skill | What it does |
|---|---|
| [`bootstrap-android-app`](skills/bootstrap-android-app/SKILL.md) | Writes the CI workflow and a signed-APK publish job (versioning comes from [`release-automation`](../release-automation/)) from [templates](skills/bootstrap-android-app/templates/), and lists the one-time setup only the owner can do (Actions setting, signing key, three secrets). |

## Install

```
/plugin marketplace add isaacbroyles/ai-sdlc
/plugin install android-app@ai-sdlc
```

This also installs [`release-automation`](../release-automation/), which sets up release-please versioning, and [`docs-driven-workflow`](../docs-driven-workflow/), because the Android skill runs after its `bootstrap-docs-workflow` skill and reuses its docs check. `docs-driven-workflow` does not depend on this plugin, so a non-Android project can install it alone.

## Settings a repository can override

Ask-before values for the skill: app slug, logic module name, signing key alias, and whether to start on pre-release betas. Everything else follows the repository's own `AGENTS.md`.

Signing keys and secrets are never created by the skill; it lists the steps for the owner.
