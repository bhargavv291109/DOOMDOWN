# DOOMDOWN (based on SpaceJump)

DOOMDOWN is a modified build of the SpaceJump Android voice-agent project.
The original source and licence notices are retained. This derivative currently
reuses SpaceJump's Android speech recognition, text-to-speech, OpenRouter planner,
screen reader and Accessibility automation.

**Important:** Online AI requests use OpenRouter and require an API key. The
upstream README describes credit-based usage; this project does not bundle a
guaranteed free AI backend. Android offline speech recognition depends on device
support and downloaded language packs. Offline AI chat and full visual reasoning
are not included.

## Build
Run `./gradlew testDebugUnitTest assembleRelease`. The GitHub Actions workflow
builds the release APK and uploads it as a workflow artifact. Without a
user-provided release keystore, Gradle signs the APK with its debug key; this is
suitable for prototype installation but not a permanent public release identity.

## Upstream
Original project: https://github.com/ManiraM-1/spacejump
Original licence: Apache License 2.0 (see `LICENSE`).
name: Build APK

on:
  push:
    paths-ignore:
      - "**.md"
      - "docs/**"
      - ".github/ISSUE_TEMPLATE/**"
      - ".github/pull_request_template.md"
  workflow_dispatch:
    inputs:
      publish:
        description: "Publish this build on the Releases page"
        type: boolean
        default: false

permissions:
  contents: write

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: "17"

      - uses: gradle/actions/setup-gradle@v4

      - name: Decode signing key
        env:
          SIGNING_KEYSTORE_BASE64: ${{ secrets.SIGNING_KEYSTORE_BASE64 }}
        run: |
          if [ -n "$SIGNING_KEYSTORE_BASE64" ]; then
            echo "$SIGNING_KEYSTORE_BASE64" | base64 -d > "$RUNNER_TEMP/release.jks"
            echo "SIGNING_KEYSTORE_PATH=$RUNNER_TEMP/release.jks" >> "$GITHUB_ENV"
            echo "Signing with the release key."
          else
            echo "::warning::No release signing secrets set; the APK will use the Gradle debug signing key and be available as a workflow artifact."
          fi

      - name: Test and build
        env:
          SIGNING_STORE_PASSWORD: ${{ secrets.SIGNING_STORE_PASSWORD }}
          SIGNING_KEY_ALIAS: ${{ secrets.SIGNING_KEY_ALIAS }}
          SIGNING_KEY_PASSWORD: ${{ secrets.SIGNING_KEY_PASSWORD }}
        run: |
          chmod +x gradlew
          ./gradlew testDebugUnitTest assembleRelease --stacktrace

      - name: Name the APK
        run: cp app/build/outputs/apk/release/app-release.apk "DOOMDOWN-${{ github.run_number }}.apk"

      - uses: actions/upload-artifact@v4
        with:
          name: DOOMDOWN-${{ github.run_number }}
          path: DOOMDOWN-${{ github.run_number }}.apk

      # Every push is tested and built. A release is published only when someone runs this
      # workflow by hand on main with "publish" ticked.
      - name: Publish release
        if: env.SIGNING_KEYSTORE_PATH != '' && github.ref == 'refs/heads/main' && github.event_name == 'workflow_dispatch' && inputs.publish
        uses: softprops/action-gh-release@v2
        with:
          tag_name: build-${{ github.run_number }}
          name: SpaceJump build ${{ github.run_number }}
          body: "Open this page on your phone, tap the APK below to download it, then install it."
          files: DOOMDOWN-${{ github.run_number }}.apk
          make_latest: true
