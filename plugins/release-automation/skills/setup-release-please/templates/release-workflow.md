# Release workflow

Write this to `.github/workflows/release.yml`. Replace the SHA placeholder with the pinned commit of the action's latest release.

````yaml
name: Release

# release-please keeps a release PR open on the default branch. Merging it
# bumps versions, updates the changelog, and creates the tag and GitHub Release.

on:
  push:
    branches: [main]

concurrency:
  group: release
  cancel-in-progress: false

permissions:
  contents: read

jobs:
  release-please:
    runs-on: ubuntu-latest
    permissions:
      contents: write
      pull-requests: write
    outputs:
      created: ${{ steps.rp.outputs.release_created }}
      tag: ${{ steps.rp.outputs.tag_name }}
      version: ${{ steps.rp.outputs.version }}
    steps:
      - id: rp
        uses: googleapis/release-please-action@{{ACTION_SHA}} # {{ACTION_VERSION}}
        with:
          config-file: release-please-config.json
          manifest-file: .release-please-manifest.json
````

Other jobs that must run on release go in this same file with `needs: release-please` and `if: needs.release-please.outputs.created == 'true'`. For a monorepo, the outputs are per path, for example `steps.rp.outputs['{{PACKAGE_PATH}}--release_created']`; add outputs for the packages that need follow-up jobs.
