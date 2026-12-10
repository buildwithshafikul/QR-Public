# QR Scanner

A fast, lightweight (**~5–7 MB**), **100% offline** Android QR & Barcode Scanner and Generator built with Kotlin, Jetpack Compose, Material Design 3, CameraX, and ZXing.

[![Build & Release Android APK](https://github.com/buildwithshafikul/QR-Public/actions/workflows/build-apk.yml/badge.svg)](https://github.com/buildwithshafikul/QR-Public/actions/workflows/build-apk.yml)

---

## Download APK

Download the latest signed release APK directly from GitHub Releases:

👉 **[Download Latest QR-Scanner.apk](https://github.com/buildwithshafikul/QR-Public/releases/latest)**

---

## Features

- **100% Offline Scanning**: Scans QR codes and barcodes (EAN-13, EAN-8, UPC-A, UPC-E, Code 128, Code 39, Data Matrix, Aztec, PDF417) completely offline using CameraX and ZXing.
- **Gallery Image Scanning**: Scan codes from existing photos via the Android Photo Picker without broad storage permissions.
- **Batch Scan with Live Duplicate Alert**: Continuously scan multiple codes in one session. Duplicate items already present in History trigger a red viewfinder frame warning instead of saving duplicates, and deleting items from History immediately lets you re-scan them.
- **Auto-Play Link Preview**: Optional setting to preview web links inline inside the scan result sheet, with **Full Screen** in-app mode and **External Browser** switching.
- **QR & Barcode Generator**: Create, download (`Pictures/QRScanner`), and share codes for URLs, plain text, Wi-Fi credentials, contacts (vCard), emails, SMS, phone numbers, geo coordinates, calendar events, and product barcodes.
- **Offline History & Favorites**: Saved locally with Room Database; supports favorites, individual deletion, and bulk clearing.
- **Customizable Experience**: Light / Dark / System themes, scan beep & vibration feedback, auto-copy to clipboard, pinch/slider zoom, tap-to-focus, and flashlight toggle.

---

## Tech Stack

- **Language**: Kotlin
- **UI**: Jetpack Compose + Material Design 3
- **Camera & Scanning**: AndroidX CameraX + ZXing (`com.google.zxing:core`)
- **Storage**: Room Database & Jetpack DataStore Preferences
- **Build Optimization**: R8 minification, resource shrinking, PNG crunching, and ABI filtering (`arm64-v8a`, `armeabi-v7a`)

---

## Building from Source

### Prerequisites
- JDK 21
- Android SDK (compileSdk 36, minSdk 24)

### Build Release APK Locally
```bash
chmod +x gradlew
./gradlew testDebugUnitTest
./gradlew assembleRelease
```

The minified release APK is generated at:
`app/build/outputs/apk/release/app-release.apk`

---

## Automated GitHub Releases

Every push to `main` / `master` or tag matching `v*` automatically runs `.github/workflows/build-apk.yml`:
1. Runs unit tests (`./gradlew testDebugUnitTest`)
2. Builds the minified release APK (`./gradlew assembleRelease`)
3. Publishes `QR-Scanner.apk` to **GitHub Releases**
