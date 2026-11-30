Cheat Code Maker — installable web app starter

Files:
- index.html: your current V6 app with app name and PWA setup
- manifest.webmanifest: install/app identity settings
- service-worker.js: caches the app shell for repeat/offline opening
- icons/: app icon files

Next:
1. Upload the contents of this folder to an HTTPS static hosting service.
2. Open the hosted HTTPS link in Chrome on Android.
3. Use Chrome menu > Install app (or Add to Home screen if offered).

Important:
This makes an installable web app (PWA), not yet a Play Store APK/AAB.
Before Play Store publication, package it for Android and test video export,
file/photo access, and offline behavior on real devices.
