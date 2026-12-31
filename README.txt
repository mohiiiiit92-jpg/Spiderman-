THE GOD EMPEROR - ANDROID APK BUILD PROJECT

This project wraps the Stage 6 browser prototype in a fullscreen Android WebView.
The APK is built in GitHub Actions (cloud); this ZIP is source code, not an APK.

PHONE-ONLY BUILD STEPS:
1. Sign in or create a free account at https://github.com
2. Create a new empty repository named god-emperor-android.
3. Upload all files and folders from this ZIP to the repository root.
4. Open the repository's Actions tab.
5. Select "Build Android APK" and tap "Run workflow" (or wait for the first push build).
6. When the workflow finishes successfully, open that run and download the artifact named
   "The-God-Emperor-APK". GitHub may ask you to sign in again.
7. Extract the downloaded artifact ZIP and install app-debug.apk on your Android phone.
   If Android blocks it, allow installation from that browser/files app when prompted.

The app needs internet access because the prototype loads its 3D engine from an online CDN.
This is an early prototype, not a polished commercial game. It is unsigned debug output.
