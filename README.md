# Quran Inspiration — Android

A native Android shell for **https://inspirasi-quran.vercel.app/**, built with Capacitor. The app opens the live site full-screen in a WebView — no browser chrome, no URL bar.

- **App ID:** `com.hedwigus.inspirasiquran`
- **App name:** Quran Inspiration
- **Min Android:** 5.1 (API 22)
- **Target/compile SDK:** 34

## Why this approach

The site ships a valid web manifest (`/manifest.webmanifest`, 192/512 icons, standalone display), so a WebView shell is a faithful app without duplicating the Next.js content. A TWA (Trusted Web Activity) would need `assetlinks.json` published on the Vercel domain to hide the URL bar; a Capacitor WebView needs no domain changes.

## Build

```bash
npm install
export ANDROID_HOME=/opt/android-sdk
export JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64
cd android
./gradlew assembleDebug
```

APK: `android/app/build/outputs/apk/debug/app-debug.apk`

## Install on a phone

```bash
adb install -r android/app/build/outputs/apk/debug/app-debug.apk
```

Or copy the APK to the phone and allow "Install unknown apps" for your file manager.

## Release for Play Store

Debug APKs are not accepted by Play. Create a keystore and build a signed release bundle yourself:

```bash
keytool -genkey -v -keystore quran-release.jks -alias quran -keyalg RSA -keysize 2048 -validity 10000
cd android
./gradlew bundleRelease
```

Then sign the `.aab` with `jarsigner`/Play App Signing. Keep the keystore and passwords out of this repo.

## Behaviour & limits

- Requires an internet connection; content is served live from the Vercel site.
- Site updates appear in the app immediately — no rebuild needed for content changes.
- `http` is blocked; only `https` is allowed.
- App icons and splash are generated from the site's own `icon-512.png`.

## Project layout

```
capacitor.config.json   appId, appName, server.url
www/                    placeholder webDir (remote URL is loaded)
resources/icon.png      source icon from the site
android/                generated Gradle project
```