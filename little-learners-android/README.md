# Little Learners: Android app

This folder turns the Little Learners web app into an installable Android app using **Capacitor**.

| Item | Purpose |
|---|---|
| `www/` | The app itself (`index.html`, manifest, icons) |
| `assets/` | Source images for the app icon and splash screen |
| `capacitor.config.json` | App name, app ID (`com.littlelearners.app`), web folder |
| `package.json` | Capacitor 9, plus the Text-to-Speech and App (back button) plugins |
| `.github/workflows/build-apk.yml` | Builds the APK automatically on GitHub |
| `BUILD-APK.md` | **Step-by-step guide to get the APK** |

## Android-specific changes in the app code
- **Voice:** the Android WebView has no `speechSynthesis`, so the app uses the native Text-to-Speech plugin (`@capacitor-community/text-to-speech`) for English and Arabic.
- **Back button:** the phone's back button goes back one screen. On the home and welcome screens it closes the app.
- **Microphone:** `RECORD_AUDIO` permission is added for recording duas.
- Portrait mode is locked, and the service worker is turned off inside the app (files are already on the phone).

## Building on your own PC (optional)
This needs Node.js 24, Java 21 and the Android SDK:
```
npm install
npx cap add android
npx capacitor-assets generate --android
npx cap sync android
cd android && ./gradlew assembleDebug
```
