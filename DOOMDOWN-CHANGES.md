# DOOMDOWN modification record

This project is derived from SpaceJump. Original source files and the Apache-2.0
LICENSE are retained. Modifications in this prototype:
- Changed Android application ID to `com.doomdown.assistant`.
- Changed user-facing application label and selected log/confirmation labels to DOOMDOWN.
- Changed the OpenRouter app title header to DOOMDOWN.
- Added a DOOMDOWN monochrome adaptive-icon mark.
- Updated GitHub Actions to upload the prototype APK artifact even without release signing secrets.
- Added this project-specific README guidance.

The internal Kotlin namespace remains `com.spacejump.app` in this first pass to
avoid a broad package migration before the first successful build.
