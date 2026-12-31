# Shadow City Android APK project

This is an Android WebView wrapper around the current Shadow City prototype. It adds the Gradle project files and a GitHub Actions workflow so GitHub can build a debug APK.

## Upload to GitHub
Upload the **contents** of this folder to the root of your repository (including the hidden `.github` folder). Do not upload the ZIP as a single file.

## Build
1. Commit/push to the `main` branch.
2. Open the repository's **Actions** tab.
3. Open **Build APK** and wait for the workflow to finish.
4. Open the successful run and download the `ShadowCity-debug-apk` artifact.
5. Extract the artifact ZIP and install `app-debug.apk` on your Android phone. Allow installs from that source if Android asks.

You can also run the workflow manually from Actions → Build APK → Run workflow.

## Note
This creates an installable debug APK wrapper for the current prototype. It does not turn the current prototype into a finished photorealistic 3D action game. The current game visuals and mechanics remain prototype-level.
