AL-JUMAN SIDE LAB — BUILD WINDOWS + ANDROID FROM GITHUB

These files add packaging support; they do not replace your existing app files.

1) Upload package.json, electron-main.js, capacitor.config.json, and the .github/workflows/build-apps.yml file into your repository.
2) Keep your existing index.html, app.js, styles.css, logo.png, report-template.jpg, manifest.webmanifest, and sw.js files in the repository root. If some filenames differ, edit the "files" list in package.json and capacitor.config.json as needed.
3) On GitHub, open Actions. Run "Build Windows and Android Apps" (or it will run on push to main).
4) Open the successful workflow run. Download the two artifacts:
   - Al-Juman-Side-Lab-Windows: portable .exe
   - Al-Juman-Side-Lab-Android-APK: app-debug.apk

Note: Android APK is a debug APK for testing/sideloading. A signed release APK/AAB requires signing credentials and a separate release configuration.
