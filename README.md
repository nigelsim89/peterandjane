# Sight Word Stars (website and Android app)

A 12-level Peter and Jane sight-word game. It reads each word aloud, listens to the child
say it, and saves stars and stickers on the device. The same app (`www/index.html`) runs:

- **as a website** in Chrome, Edge or Safari, using the browser's own speech recognition
- **as an Android app**, using the phone's speech recognition

## Put the website online

Listening only works when the page is served over https (not when the file is opened
from your computer), so put it on a free host:

**Option A: GitHub Pages** (in the same repository as below)
1. GitHub Pages is free for **public** repositories, so make the repository public
   (Settings > General > Danger zone > Change visibility), or use option B.
2. Settings > Pages > Build and deployment > Source: choose **GitHub Actions**.
3. Actions tab > **Publish website** > **Run workflow**. After a minute the run shows the
   address, like `https://yourname.github.io/sight-word-stars/`.

**Option B: Netlify Drop** (no GitHub needed)
1. Go to https://app.netlify.com/drop and sign up free (so the site doesn't expire).
2. Drag the `www` folder onto the page. You get an https address straight away.

Open the address in Chrome, Edge or Safari, tap the red button, and allow the microphone.
Firefox has no speech recognition, so there a grown-up checks each word instead.
Chrome and Edge send the speech to Google or Microsoft to recognise it, so they need internet.


## Build the APK on GitHub (no software to install)

1. Sign in at github.com and create a new **private** repository (any name).
2. On the new repository's page, choose **uploading an existing file**, then drag in
   everything from this folder (including the hidden `.github` folder) and commit.
   Tip: if your browser hides `.github`, upload the folder from GitHub Desktop instead,
   or create `.github/workflows/build-apk.yml` with **Add file > Create new file** and
   paste in the copy from this folder.
3. Open the **Actions** tab. The "Build APK" job starts on its own (or press
   **Run workflow**). It takes about 5 to 8 minutes.
4. When it shows a green tick, open the run and download **sight-word-stars-apk** under
   Artifacts. Unzip it to get `app-debug.apk`.

## Build it in Android Studio instead

1. Install Node.js 22 or newer and Android Studio.
2. In this folder run `npm install` then `npx cap sync android`.
3. Open the `android` folder in Android Studio and choose
   **Build > Build App Bundle(s) / APK(s) > Build APK(s)**.

## Install on the phone

1. Copy `app-debug.apk` to the phone (or download it there) and tap it.
2. Allow "Install unknown apps" for your browser or file manager when Android asks.
3. Open Sight Word Stars and allow the microphone the first time you tap the red button.

Listening needs Google's speech services (part of the Google app on most Android phones).
If it can't hear, a grown-up can switch on "Grown-up checks" in the app's settings.

## Change the app later

The whole app is `www/index.html`. After editing it, push to GitHub again and the
APK is rebuilt.
