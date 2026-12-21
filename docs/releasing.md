# Releasing

Releases are automated with release-please, set up with this repository's own `setup-release-please` skill.

- The whole marketplace shares one version. A release bumps `version.txt`, `metadata.version` in `.claude-plugin/marketplace.json` and the `version` in every `plugin.json`, and updates `CHANGELOG.md`.
- Use Conventional Commit messages (`feat:`, `fix:`, `feat!:` or a `BREAKING CHANGE:` footer). Before 1.0, `feat` bumps the minor version and `fix` the patch.
- release-please keeps one release pull request open on `main`. Review its changelog, then merge it: that creates the `vX.Y.Z` tag and the GitHub Release.
- To force a version, put `Release-As: X.Y.Z` in a commit message footer.
- Do not edit the version fields by hand.

## One-time setup

Settings, Actions, General, Workflow permissions: allow GitHub Actions to create and approve pull requests. Pull requests opened with the default token do not run CI; that is expected for the release pull request.
