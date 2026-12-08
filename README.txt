GLOBAL DOMINION — OFFLINE ANDROID PROTOTYPE 1.0

This is an Android Studio project source package, with a GitHub Actions workflow
that can build a debug APK in the cloud.

BUILD THE APK USING ONLY YOUR PHONE:
1. Download and extract this ZIP using your phone's file manager.
2. Sign in to GitHub in your phone browser and create a new empty repository.
3. Upload the extracted project files and folders to the repository. Make sure
   the .github/workflows/build-apk.yml file is included. GitHub's website may
   require using its desktop-site view for uploading multiple files/folders.
4. Open the repository's Actions tab. Select "Build Android APK" and press
   "Run workflow" if it did not start automatically after upload.
5. Wait for the workflow to finish successfully.
6. Open that workflow run, scroll to Artifacts, and download
   global-dominion-debug-apk. Extract it to get app-debug.apk.
7. Tap the APK on your Android phone to install it. Android may ask you to
   allow installs from your browser or file manager.

This cloud build requires a GitHub account and internet access while compiling.
The installed game itself works offline.

WHAT IS INCLUDED:
- Android WebView app wrapper
- Offline HTML/JavaScript game
- Selectable country list
- Schematic 2D map
- Turn-based policy selection and national statistics
- Fictional world news and event history
- Local campaign persistence
- No UN; optional no-peace mode

LIMITATIONS:
- This is a prototype. The map is illustrative, not a full accurate world map.
- Country AI is scripted event text, not a fully autonomous simulation.
- The APK produced by this workflow is a debug APK, not a Play Store release.
