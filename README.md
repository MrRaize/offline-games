# Phone Repair Games

A mobile-friendly HTML game website featuring a phone repair workshop and the **Perfect Circle** mini-game. This repository also includes a GitHub Actions workflow that builds an Android APK automatically.

## Features

- Phone repair workshop game
- Perfect Circle drawing game
- Touch and mouse input
- German and English interface text where supported by the game
- Android app packaging with [Capacitor](https://capacitorjs.com/)
- Automatic Android APK builds on GitHub Actions

## Play in a browser

The website source is located in `www/index.html`.

You can run it locally with any static web server. For example:

```bash
python3 -m http.server 8080 --directory www
```

Then open <http://localhost:8080>.

## Build the Android app locally

Requirements:

- Node.js 20+
- Android Studio
- Android SDK
- Java 17

Install dependencies and generate the Android project:

```bash
npm install
npx cap add android
npx cap sync android
```

Open the Android project:

```bash
npx cap open android
```

Or build a debug APK from a terminal:

```bash
cd android
./gradlew assembleDebug
```

The APK will be created at:

```text
android/app/build/outputs/apk/debug/app-debug.apk
```

On Windows, use `gradlew.bat assembleDebug` instead of `./gradlew assembleDebug`.

## Build the Android APK on GitHub

The repository includes this workflow:

```text
.github/workflows/build-android.yml
```

After uploading this project to a GitHub repository:

1. Open the repository on GitHub.
2. Select **Actions**.
3. Select **Build Android APK**.
4. Click **Run workflow**.
5. Wait for the workflow to finish.
6. Open the completed workflow run and download the **Android-debug-APK** artifact.

The workflow also runs automatically when code is pushed to the `main` branch or when a version tag such as `v1.0.0` is pushed.

### Build command

The main Android build command used by GitHub Actions is:

```bash
./gradlew assembleDebug
```

GitHub Actions installs the required tools, creates the Capacitor Android project, syncs the website into it, and runs that Gradle command.

## Create a GitHub repository

From this project directory, you can publish the project using Git:

```bash
git init
git add .
git commit -m "Initial Android game project"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
git push -u origin main
```

Replace `YOUR-USERNAME` and `YOUR-REPOSITORY` with your GitHub details.

## Notes

- The GitHub workflow produces a **debug APK** for testing and sideloading.
- A Play Store release normally requires a signed release build and a securely stored upload key. Do not commit signing keys or passwords to this repository.
- The Android project is generated during the GitHub Actions run, so the repository stays focused on the website source and build configuration.

## License

No license is currently specified. Add a `LICENSE` file before allowing others to reuse or redistribute this project.
