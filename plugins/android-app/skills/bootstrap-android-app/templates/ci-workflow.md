# Android CI workflow

Write this to `.github/workflows/ci.yml`. Replace the placeholders. Action versions are pinned by commit; update them when you write the file.

````yaml
name: CI

on:
  pull_request:
  push:
    branches: [main]

concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true

permissions:
  contents: read

jobs:
  build:
    name: Lint, test and build
    runs-on: ubuntu-latest
    timeout-minutes: 30
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1

      - uses: actions/setup-java@d1374f8ac74474200d16ef8ecee22c7ae7a51880 # v6.3.0
        with:
          distribution: temurin
          java-version: 21

      - uses: gradle/actions/setup-gradle@e8fca55a592a1b6a1217db26eec54c8faaf5aceb # v6.5.0

      - name: Docs consistency
        run: tools/check-docs.sh

      - name: Docs consistency
        run: tools/check-docs.sh

      - name: ktlint
        run: ./gradlew ktlintCheck

      - name: Android lint
        run: ./gradlew :{{LOGIC_MODULE}}:lint :app:lintDebug

      - name: Unit tests
        run: ./gradlew :{{LOGIC_MODULE}}:test :app:testDebugUnitTest

      - name: Debug build
        run: ./gradlew :app:assembleDebug

      - name: Upload reports
        if: failure()
        uses: actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7.0.2
        with:
          name: reports
          path: |
            **/build/reports/
            **/build/test-results/
          retention-days: 7

      - name: Upload debug APK
        uses: actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7.0.2
        with:
          name: {{APP_SLUG}}-debug
          path: app/build/outputs/apk/debug/*.apk
          retention-days: 7
````
