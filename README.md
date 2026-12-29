# TunaCan HTML APK

A mobile-friendly Turkish interface for preparing HTML/ZIP projects for Android APK builds.

## Build flow
1. Open `studio/index.html` in a browser or build the Studio APK with the workflow.
2. Enter the display name and Android application ID.
3. Select a ZIP containing the complete HTML project (with `index.html` inside).
4. Prepare/download `source.zip`.
5. Upload it to `input/source.zip` in this repository.
6. Open **Actions → Build Android APK → Run workflow**, select `uploaded`, and run.
7. Download the APK from the workflow run's **Artifacts** section.

Default app name: **TunaCan HTML APK**  
Default package ID: `com.tunacan.htmlapk`

## Important
- The current workflow produces a debug-signed APK for testing.
- Reliable in-place updates require the same package ID and a persistent release signing key. Release signing is not configured yet.
- The mobile interface prepares the source ZIP; GitHub Actions currently performs the actual build.
- Do not store passwords, signing keys, or access tokens in this repository.
- The final launcher icon is not yet installed; use only the exact icon selected by the owner, not a substitute.
