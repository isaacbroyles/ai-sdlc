---
name: bootstrap-android-app
description: Use after bootstrap-docs-workflow when the new repository is a sideloaded Android app, to add the CI workflow and a signed-APK release workflow on top of release-please versioning for GitHub Releases and Obtainium.
argument-hint: "[app slug]"
---

# Bootstrap an Android app's CI and release

Adds the build, CI and release setup used by a small Kotlin and Jetpack Compose app distributed as a signed APK through GitHub Releases (for example installed and updated with Obtainium). Run `bootstrap-docs-workflow` first so the docs check exists. Versioning is set up by `setup-release-please` from the `release-automation` plugin, which this plugin depends on.

## Before writing anything

1. Read the repository: Gradle modules, `gradle/libs.versions.toml`, existing workflows. Never overwrite a file that exists.
2. Ask only what you cannot read: app slug (lowercase, used in file names), the logic module name, the signing key alias, and whether releases are pre-release betas to start with.
3. Confirm the project has a version file (`version.txt`) that release-please owns, and a Gradle `versionName` and `versionCode` read from it. If not, add them in this pull request and record the scheme in a decision record (see `decision-record`).

## Steps

1. Write the templates, filling every double-brace placeholder:
   - [CI workflow](templates/ci-workflow.md): docs check, ktlint, Android lint, unit tests, debug build.
   - Run `setup-release-please` as a single package with draft releases and `0.0.1-beta.1` as the starting version, and create `version.txt` with that version. It writes the release-please config, manifest and the `release-please` job.
   - [Release workflow](templates/release-workflow.md): add its `publish` job to the workflow `setup-release-please` wrote.
2. Release workflow: the template leaves one step as a placeholder. Write a step named "Restore signing key" before the signed build. It must fail with a clear message if the keystore secret is empty, decode the base64 keystore secret to a file under the runner's temporary directory, and export that path as the `{{APP_ENV}}_KEYSTORE_FILE` environment variable. Writing it by hand keeps the decode step reviewable; this repository's lint forbids base64 decoding in committed skill content.
3. Make release signing read the keystore file, its password, the alias and the key password from environment variables, and fall back to the debug key when they are unset so local and CI debug builds still work.
4. Write `docs/releasing.md`: Conventional Commits drive the changelog; how betas are cut with a `Release-As:` commit footer; the one-time setup below; what to do when a release stays a draft.
5. Add `"android-app@ai-sdlc": true` to `enabledPlugins` in `.claude/settings.json` (written by `bootstrap-docs-workflow`), keeping its other keys.
6. Run the repository's checks and `tools/check-docs.sh`, then open one pull request.

## One-time setup for the person (never do this for them)

- Settings, Actions, General, Workflow permissions: allow GitHub Actions to create and approve pull requests, so release-please can open its PR (listed by `setup-release-please` too).
- Create the release key on their own machine. It signs every release for the app's life; if it is lost, installs cannot update. Back it up offline. Never commit it.
- Add three repository secrets: the base64-encoded keystore, the keystore password and the key password.
- Tell them the signing certificate fingerprint is printed in each release run's summary, for pinning in Obtainium.

## Notes

- Tags pushed with the default workflow token do not trigger other workflows, so release-please and the publish job live in one workflow. A failed publish leaves the release as a draft, which Obtainium ignores.
- Release pull requests opened with the default token get no CI. That is expected.
- Hardware-specific harnesses (emulators, device checks) are not part of this skill. Add them per project, and keep them free of app references if they might be split out later.
