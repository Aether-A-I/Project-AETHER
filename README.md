# Aether — Self-Evolving Personal AI App

This package contains everything you need to run **Aether** as an installable Android app (either directly as a standalone **PWA** or compiled into an **Android APK** via Capacitor).

## Contents
- `public/index.html` — The complete Aether app (Chat, Self-Evolution JS Skill Engine, Memory Bank, Tasks, Notes, Focus Timer, Smart Unit Converter, JSON Backup/Restore)
- `public/manifest.json` & `public/sw.js` — Progressive Web App manifest & offline cache
- `public/icon-192.png` & `public/icon-512.png` — App icons
- `package.json` & `capacitor.config.json` — Capacitor Android native wrapper config
- `.github/workflows/build-apk.yml` — Automated GitHub Actions workflow to build an installable `app-debug.apk`

## Option 1: Build a Real Android APK (No Android Studio needed)
1. Create a new repository on GitHub and upload all files from this folder (including the hidden `.github/` folder).
2. Open the **Actions** tab in your GitHub repository.
3. Run **Build Aether Android APK** (it also runs automatically on push to `main`).
4. When finished, download `Aether-Android-APK` and install `app-debug.apk` on your Android phone.

## Option 2: Build Locally with Android Studio
```bash
npm install
npx cap add android
npx cap sync android
npx cap open android
```
Then in Android Studio, click **Build → Build Bundle(s) / APK(s) → Build APK(s)**.

## Option 3: Install as a Standalone PWA
Host the `public/` folder on any HTTPS host (e.g., GitHub Pages, Netlify, or Vercel), open it in Chrome on Android, and tap **Add to Home screen / Install app**.
