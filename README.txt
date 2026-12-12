DEVIL TEACHER KIT - INSTALLABLE PWA

Files:
- index.html: the app
- manifest.webmanifest: install/app identity settings
- service-worker.js: offline app-shell caching
- icons/: app icons

PUBLISHING ON GITHUB PAGES:
1. Open your existing GitHub repository: DevilTechHub/devil-tech-hub
2. Upload these files/folders to the repository root (same level as the website's current index.html).
3. Replace the old index.html with this new index.html.
4. Commit the changes and wait for GitHub Pages to deploy.
5. Open https://deviltechhub.github.io/devil-tech-hub/ using Chrome on Android or Chrome/Edge on PC.
6. Android: browser menu (three dots) > Install app / Add to Home screen.
   PC: install icon in the address bar, or browser menu > Install DEVIL TEACHER KIT.

IMPORTANT:
- PWA installation requires HTTPS or localhost. GitHub Pages provides HTTPS.
- App data currently stays in the browser's local storage on each device. It does NOT automatically sync between phones/PCs. Use Backup & Settings > Export Backup on one device and Import Backup on another.
- This is not a Play Store APK. It is an installable web app (PWA).
- Do not store sensitive student information without school permission and an appropriate secure backend.
