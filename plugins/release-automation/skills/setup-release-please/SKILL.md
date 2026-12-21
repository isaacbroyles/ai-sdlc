---
name: setup-release-please
description: Use to automate releases in a repository with release-please, so Conventional Commits drive version bumps, changelogs, tags and GitHub Releases, for a single package or a monorepo.
argument-hint: "[single|monorepo]"
---

# Set up release-please

Adds release-please to a repository: it keeps one release pull request open on the default branch, and merging that pull request bumps versions, updates the changelog, creates the tag and creates the GitHub Release.

## Before writing anything

1. Read the repository: existing workflows, version files, `CHANGELOG.md`, tags (`git tag`), recent commit messages, and the repository's own instructions. Never overwrite a file that exists; extend it and say so.
2. Check that commits follow Conventional Commits. If they do not, say that release-please will then find nothing to release, and ask whether to document the convention in the contributing guide in this pull request.
3. Ask only what you cannot read:
   - Single package or monorepo. For a monorepo, the package paths and names.
   - Files that carry a version and must be bumped with it, such as `plugin.json` or `package.json`.
   - The current released version, so the manifest starts there. Default to the latest tag, or `0.0.0` if there is none.
   - Whether releases are created as drafts (default no; yes when another job must attach assets before publishing).

## Steps

1. Write [`release-please-config.json`](templates/release-please-config.md) and [`.release-please-manifest.json`](templates/release-please-manifest.md) from the templates, using the single-package or monorepo variant.
2. Write [`.github/workflows/release.yml`](templates/release-workflow.md). Pin the action by commit SHA as the repository's other workflows do; look up the SHA of the latest release tag instead of guessing it.
3. Add `docs/releasing.md` (or extend the existing release doc): how Conventional Commit types map to bumps, how to force a version with a `Release-As:` commit footer, and the one-time setup below.
4. If the repository has a manual version bump rule in its contributing guide or `CLAUDE.md`, replace it with "release-please bumps versions; do not edit them by hand".
5. Run the repository's checks and open one pull request.

## One-time setup for the person (never do this for them)

- Settings, Actions, General, Workflow permissions: allow GitHub Actions to create and approve pull requests, so release-please can open its PR.
- Tags already on the repository are used as the starting point; if the manifest version disagrees with the latest tag, tell them before merging.

## Notes

- Release pull requests opened with the default token get no CI. That is expected; use a personal access token or an app token only if the owner wants CI on them.
- Tags created with the default workflow token do not trigger other workflows. Anything that must run on release belongs in the same workflow as release-please, gated on its outputs.
- Merging the release pull request is outward-facing: ask before doing it, and never do it unasked.
