# Android release workflow

Write this to `.github/workflows/release.yml`. It is the release workflow from `setup-release-please` (single package, draft releases) with the `publish` job added. If that skill already wrote the file, keep its `release-please` job and append only the `publish` job. Replace the placeholders and the keystore placeholder line (see SKILL.md).

````yaml
name: Release

# release-please keeps a release PR open on main. Merging it creates a draft
# GitHub Release and the vX.Y.Z tag; the publish job then builds and signs the
# APK, attaches it, and only then publishes the release. If any step fails,
# the release stays a draft, which Obtainium ignores.
#
# Everything runs in this one workflow because tags pushed with GITHUB_TOKEN
# do not trigger other workflows.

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
        uses: googleapis/release-please-action@27f1e904f8f8f51ba798e71484ab92895a74d0dc # v5.0.4
        with:
          config-file: release-please-config.json
          manifest-file: .release-please-manifest.json

  publish:
    needs: release-please
    if: needs.release-please.outputs.created == 'true'
    runs-on: ubuntu-latest
    timeout-minutes: 30
    permissions:
      contents: write
    env:
      TAG: ${{ needs.release-please.outputs.tag }}
      VERSION: ${{ needs.release-please.outputs.version }}
      GH_TOKEN: ${{ github.token }}
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          ref: ${{ needs.release-please.outputs.tag }}

      - uses: actions/setup-java@d1374f8ac74474200d16ef8ecee22c7ae7a51880 # v6.3.0
        with:
          distribution: temurin
          java-version: 21

      - uses: gradle/actions/setup-gradle@e8fca55a592a1b6a1217db26eec54c8faaf5aceb # v6.5.0
        with:
          cache-read-only: true

      - name: Check version matches tag
        run: |
          file_version="$(tr -d '[:space:]' < version.txt)"
          if [ "v$file_version" != "$TAG" ]; then
            echo "::error::version.txt ($file_version) does not match tag $TAG"
            exit 1
          fi

      # {{RESTORE_KEYSTORE_STEP}}: see SKILL.md, step "Release workflow".

      - name: Check, test and build signed APK
        env:
          {{APP_ENV}}_KEYSTORE_PASSWORD: ${{ secrets.{{APP_ENV}}_KEYSTORE_PASSWORD }}
          {{APP_ENV}}_KEY_ALIAS: {{APP_SLUG}}
          {{APP_ENV}}_KEY_PASSWORD: ${{ secrets.{{APP_ENV}}_KEY_PASSWORD }}
        run: ./gradlew ktlintCheck :{{LOGIC_MODULE}}:lint :{{LOGIC_MODULE}}:test :app:testDebugUnitTest :app:assembleRelease

      - name: Verify signature and prepare assets
        run: |
          apksigner="$(ls -d "$ANDROID_HOME"/build-tools/* | sort -V | tail -1)/apksigner"
          mkdir -p dist
          cp app/build/outputs/apk/release/app-release.apk "dist/{{APP_SLUG}}-$VERSION.apk"
          "$apksigner" verify --print-certs "dist/{{APP_SLUG}}-$VERSION.apk" | tee dist/certs.txt
          (cd dist && sha256sum "{{APP_SLUG}}-$VERSION.apk" > "{{APP_SLUG}}-$VERSION.apk.sha256")
          echo "### Signing certificate" >> "$GITHUB_STEP_SUMMARY"
          grep 'SHA-256' dist/certs.txt >> "$GITHUB_STEP_SUMMARY"

      - name: Attach assets and publish release
        run: |
          gh release upload "$TAG" "dist/{{APP_SLUG}}-$VERSION.apk" "dist/{{APP_SLUG}}-$VERSION.apk.sha256" --clobber
          prerelease=false
          case "$VERSION" in *-*) prerelease=true ;; esac
          gh release edit "$TAG" --draft=false --prerelease="$prerelease" --latest="$([ "$prerelease" = true ] && echo false || echo true)"
````
