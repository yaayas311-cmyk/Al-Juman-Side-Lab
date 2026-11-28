# Al-Juman Side Lab — Fixed Build

This is an updated GitHub Pages build of the Al-Juman Side Lab PWA.

## Fixes in this build
- Fixed category navigation: clicking a category now updates the test list immediately without resetting the selected patient or tests.
- Fixed Select Category and removing selected tests without reloading the entire report form.
- Fixed logo and report-template paths to match files stored in the repository root.
- Fixed the report canvas aspect ratio and positioned patient/results overlays inside the blank A4 area of the approved report template.
- Updated the service-worker cache version so older broken cached paths are cleared.
- Added correctly sized PWA icons.
- Improved numeric range flagging for sex-specific male/female reference ranges.

## GitHub update instructions
1. Download and extract this ZIP.
2. Open your existing `Al-Juman-Side-Lab` GitHub repository.
3. Choose **Add file → Upload files**.
4. Upload/drag all files and folders from this extracted folder into the repository root.
5. Confirm that GitHub shows **Replace** for existing files and **Add** for the new icon files.
6. Commit the changes to the `main` branch.
7. Wait for GitHub Pages deployment to finish successfully.
8. Open the app and hard refresh with `Ctrl + Shift + R`. If an old screen persists, close the app tab and reopen the Pages URL.

## Files
- `index.html`, `app.js`, `styles.css` — application
- `logo.png` — approved microscope logo
- `report-template.jpg` — approved A4 report background
- `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png` — PWA install/offline support
- `.nojekyll` — disables Jekyll processing for static assets

## Important
Patient/report data remains stored in the browser on each device. It does not automatically synchronize between Windows and Android. Export and safely store backups. Validate reference ranges against your laboratory's analyser, methods, population, and approved procedures before clinical use. This prototype is not a validated medical device or accredited LIS.
