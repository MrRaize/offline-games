<<<<<<< HEAD
# Play Games

A collection of small browser games in a single HTML file, including a **3D phone repair workshop** and a **Perfect Circle** drawing game.

## Contents

```
.
├── README.md
└── docs/
    └── index.html   # the complete website (HTML, CSS and JavaScript in one file)
```

## How to run

1. Unzip the archive.
2. Open `docs/index.html` in any modern browser (Chrome, Edge, Firefox, Safari).

No build step, server or internet connection is required.

## Publish on GitHub Pages

1. Push this repository to GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select your main branch and the **`/docs`** folder, then click **Save**.
5. After a minute, the game is live at `https://<your-username>.github.io/<repository-name>/`.

## Phone repair game

- Build your own phone from a 3D model: choose a brand, a body color, a camera and other parts.
- Drag with your finger or mouse to rotate the phone.
- The phone model has real thickness (about 72 × 147 × 8 mm proportions), rounded corners and side buttons: action button and two volume buttons on the left, power button on the right.
- The camera module is raised from the back and has real lens rings:
  - **Triple camera** (Pro-style): one lens top-left, one bottom-left, one in the middle-right, with flash (top-right) and LiDAR sensor (bottom-right).
  - Basic (1 lens), Dual (2 lenses) and Pro Max (4 lenses) variants are also available.
- The phone brand is called "iPhone" in this game.

## Notes

- The 3D model is built with CSS 3D transforms (stacked layers), not WebGL.
- Dimensions are approximate and meant for visual realism, not manufacturer-accurate.
- "iPhone" is a trademark of Apple Inc. This project is not affiliated with or endorsed by Apple.

## License

Play Games – Copyright (C) Mr. Race

This program is free software: you can redistribute it and/or modify it under the terms of the
GNU General Public License as published by the Free Software Foundation, either version 3 of the
License, or (at your option) any later version. It is distributed WITHOUT ANY WARRANTY.
Any modified version must also be released under GPL v3 with its source code.

https://www.gnu.org/licenses/gpl-3.0.html
=======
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
>>>>>>> 7efbe89ddf010c2016c609a56a6f355bab50890e
