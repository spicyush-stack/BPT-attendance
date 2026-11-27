# BPT Batch Attendance — standalone website/PWA

## What's included
- `index.html`: complete attendance website
- `manifest.webmanifest`: installable app metadata
- `sw.js`: offline cache after first visit

## Publish free with GitHub Pages
1. Sign in to GitHub and create a new **public** repository, e.g. `bpt-attendance`.
2. Upload all three files from this folder to the repository's root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Choose branch `main`, folder `/ (root)`, then Save.
6. Wait for GitHub Pages to publish. Your URL will look like:
   `https://YOUR-USERNAME.github.io/bpt-attendance/`

Netlify Drop is another option: visit https://app.netlify.com/drop and upload this folder (or unzip it first).

## Install on Android
1. Open the published HTTPS website in Chrome.
2. Tap the three-dot menu.
3. Choose **Install app** or **Add to Home screen**.
4. Launch it from the home screen like an app.

## Use on two devices
Browser storage is separate on each device. To transfer records:
1. On device 1, choose **Export backup**.
2. Send `BPT_Attendance_Backup.json` to device 2.
3. Open the site on device 2 and choose **Import backup**.
4. Importing replaces the roster and records on device 2, so export its existing records first if needed.

## Important
- This is a local-first app. It does not provide automatic live sync between devices.
- Attendance is stored in that browser's local storage. Clearing browser site data can erase it. Export backups regularly.
- The website needs HTTPS (GitHub Pages and Netlify provide it) for PWA installation and offline service-worker support.
- To save a PDF, use **Print / Save PDF** and select **Save as PDF** in the print dialog.
- Student names start as placeholders. Use **Edit names** to enter your actual roster.
