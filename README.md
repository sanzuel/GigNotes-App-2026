# Drumwell App 2026 — Gig Notes
Offline App. Notes are stored on device phone storage. No server needed.

## What's inside (AS IS)
- `www/index.html` — the exact Gig Notes app, as-is. No changes.
- `www/manifest.json` + `www/sw.js` — offline PWA (installable, works offline)
- `assets/icons/` + `icon.png` — app icon (512, 192, etc.)
- `capacitor.config.json` — Capacitor config for Android .APK build

## Run in browser (offline test)
Open `www/index.html` or `npx serve www`

## Build .APK (GitHub / local)
1. `npm install`
2. `npx cap add android`
3. `npx cap sync android`
4. `cd android && ./gradlew assembleDebug`
5. APK: `android/app/build/outputs/apk/debug/app-debug.apk`

For release: use Android Studio > Build > Generate Signed App Bundle / APK, with your own keystore.

## GitHub
Upload this whole folder as-is. Do not edit `www/index.html` if you want to keep the app exactly as approved.

## Latest (as-is)
- Main boxes 86px, gap 11px, search gap 12px
- Setlists boxes same width as Main, 86px, radius 16px, gap 12px
- Drag reorder via 3-dot on Setlists, via handle in Setlist detail - quick shift + quick live drop
- Footers: Main + Setlists Drumwell ProApp GigNotes App For Musicians
- Icon: GigNotes centered, music notes
