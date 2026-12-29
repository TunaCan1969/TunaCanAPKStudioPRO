# TunaCan APK Studio PRO

Android APK build engine for HTML projects.

## First build flow
1. Put your web project ZIP at `input/source.zip`. The ZIP must contain `index.html` at its root or inside one folder.
2. Open **Actions → Build Android APK → Run workflow**.
3. Enter the app display name and Android application ID (example: `com.tunacan.apkstudio`).
4. Download the generated APK from the workflow run's **Artifacts** section.

## Important
- This first engine build produces a **debug-signed APK** for installation/testing.
- A debug signing key is not a safe update-signing solution. Persistent release signing and the phone-friendly upload/download interface are still required before reliable app updates.
- Do not put passwords, signing keys, or access tokens in the repository.
