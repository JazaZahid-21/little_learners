# How to get the Little Learners APK (no Android Studio needed)

GitHub builds the APK on its own computers. Your PC only uploads files and downloads the result. It's free.

## 1. Create a GitHub account
Go to **github.com** and click **Sign up**. Skip this if you already have an account.

## 2. Create a repository
1. Click **+** (top right) → **New repository**.
2. Name: `little-learners`
3. Choose **Public** (Actions are free and unlimited for public repositories) or **Private** (also free, within the monthly minutes).
4. Click **Create repository**.

## 3. Upload the project files
1. On the new repository page, click **uploading an existing file**.
2. Open the extracted `little-learners-android` folder on your PC.
3. Select **everything inside it** and drag it into the browser:
   - the `www` and `assets` folders
   - `package.json`, `package-lock.json` and `capacitor.config.json`
   - the `.github` folder
4. Click **Commit changes**.

**If the `.github` folder doesn't upload** (it's a hidden folder, so some browsers skip it):
1. Click **Add file → Create new file**.
2. Type this exact name: `.github/workflows/build-apk.yml`
3. Open `.github/workflows/build-apk.yml` from the project in Notepad, copy all of it and paste it into GitHub.
4. Click **Commit changes**.

## 4. Wait for the build
1. Click the **Actions** tab. You'll see **Build Android APK** running (yellow dot).
2. It takes about 5–10 minutes. A **green tick** means it worked.
3. If it shows a red ✗, click it, open the failed step and send a screenshot of the red error lines.

To build again at any time: go to **Actions → Build Android APK → Run workflow**.

## 5. Download and install the APK
1. Click the finished (green) run.
2. Scroll to **Artifacts** and click **LittleLearners-APK**. A zip downloads.
3. Unzip it to get **LittleLearners.apk**.
4. Copy it to your Android phone (USB cable, Google Drive or WhatsApp to yourself).
5. On the phone, open the APK. If asked, allow **Install unknown apps** for that app, then tap **Install**.
6. Open **Little Learners** from your app list.

## Notes
- **Voice:** the app uses the phone's built-in voice (Google Text-to-Speech). If it's silent, check **Settings → System → Languages → Text-to-speech** and that the media volume is up. For Arabic duas, install the Arabic voice in Google Text-to-Speech settings, or record the duas yourself in **Grown-ups → Record duas**. The first recording asks for microphone permission; tap **Allow**.
- **Fonts:** with internet the app uses the rounded Fredoka font and the Amiri Arabic font. Offline it uses the phone's own fonts. Everything still works offline.
- **Progress** is saved on the phone. Uninstalling the app deletes it.
- **Changing the app:** edit the files in `www` (for example `www/index.html`), upload them again, and a new APK is built automatically.
- **Google Play:** this is a *debug* APK. It's perfect for demos, testing and your submission, but the Play Store needs a signed *release* build (AAB). Ask if you need that later.
