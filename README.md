# PushNest Android Downloads

Official public release repository for the PushNest Android application.

This repository contains public installer releases and release information only. It does not contain the PushNest application source code, signing keys, Firebase credentials, or server secrets.

## Latest release: PushNest for Android v1.0.0

- **Release tag:** `v1.0.0`
- **Version code:** `1`
- **Application ID:** `com.aistudio.pushnest.kqvzrm`
- **Minimum Android:** Android 8.0 (API 26)
- **Installer filename:** `PushNest-android-release.apk`
- **File size:** 27,018,909 bytes (about 25.8 MiB / 27.0 MB)
- **Release date:** December 24, 2026

### Download

Once the v1.0.0 release asset has been published, download the APK here:

[Download PushNest for Android](https://github.com/MichqelMarvis/pushnest-android-downloads/releases/latest/download/PushNest-android-release.apk)

[Browse all PushNest Android releases](https://github.com/MichqelMarvis/pushnest-android-downloads/releases)

The website download centre is [pushnest.co/download](https://pushnest.co/download).

## Verify the APK

**SHA-256**

```
4299db0ee83fab79e51e2f017e2b6e246f8ce658acebc2bc38d7e1577fbbd354
```

On Windows PowerShell, run:

```powershell
Get-FileHash .\PushNest-android-release.apk -Algorithm SHA256
```

The resulting hash should match the value above.

## Install on Android

1. Download the APK from the official PushNest website or this repository's Releases page.
2. Open the downloaded APK on your Android device.
3. When Android asks, allow your browser or file manager to install apps from this source.
4. Complete installation and open PushNest.

Only install APK files from a source you trust.

## Future releases

For each release:
- Keep the existing application ID and permanent Android signing key.
- Increase Android `versionCode` and `versionName`.
- Build and verify the signed release APK.
- Publish the APK as an asset attached to a GitHub Release.
- Update the version, file size, release date and SHA-256 value shown here and on the website download centre.
