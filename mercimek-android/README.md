# Mercimek Premium — Android APK build package

This package wraps the existing Mercimek Premium v2 web app in an Android app using Capacitor 7.

## Build APK automatically with GitHub Actions

1. Create a GitHub account if you do not already have one.
2. Create a new repository named `mercimek-android`.
3. Upload **all files and folders inside this ZIP** to the repository (not the ZIP file itself). Keep `.github/workflows/build-apk.yml` in place.
4. Open the repository's **Actions** tab.
5. Select **Build Mercimek APK** and press **Run workflow**. If prompted, confirm with the green button.
6. Wait until the workflow finishes with a green check mark.
7. Open that completed run and find **Artifacts** at the bottom. Download `mercimek-debug-apk`.
8. Extract the downloaded artifact ZIP. It contains `app-debug.apk`.
9. Transfer `app-debug.apk` to the Android phone and tap it to install. Android may ask permission to install apps from that file manager/browser; allow it for that installation source.

## Build locally with Android Studio

Requirements: Node.js 20+, Java 21, Android Studio and Android SDK Platform 35.

```bash
npm install
npx cap add android
npx cap sync android
npx cap open android
```

In Android Studio, wait for Gradle sync, then choose **Build > Build Bundle(s) / APK(s) > Build APK(s)**. The debug APK is created at `android/app/build/outputs/apk/debug/app-debug.apk`.

## Included app

The `www/` folder contains the original Mercimek Premium v2 interface and its existing features: reminders, calendar, chat helper, statistics, sound settings and JSON backup/restore.

## Important notification limitation

This is the Android APK wrapper, not yet a native scheduled-notification implementation. The current app checks due reminders while it is running; it does **not** guarantee a notification at the scheduled time while the app is fully closed. Native Android scheduled notifications need a follow-up integration with Capacitor Local Notifications and Android notification permission handling. The chat helper is an offline, rule-based helper, not a cloud AI service.
