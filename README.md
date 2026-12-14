# Nyeri Club — Android app

The Nyeri Club web app wrapped as an Android app. Built from
[SuperWebView](https://github.com/roozbehzarei/SuperWebView) (MIT).

## Download the APK

Get the latest APK from the releases page:
https://github.com/Wyllymk/nyeri-club-android/releases/latest

Direct link for version 2.9.2:
https://github.com/Wyllymk/nyeri-club-android/releases/download/v2.9.2/NyeriClub-2.9.2.apk

- **App name:** Nyeri Club
- **Package:** `ke.co.nyericlub.app`
- **Site:** https://app.nyericlub.co.ke
- **Version:** 2.9.2 (versionCode 292)

The app loads the live site. When the site changes, the app shows the change
the next time it opens. There is no store update for a site change.

## What the app adds

- A club green launch screen with the club badge.
- Pull down to refresh the page.
- A thin progress bar while a page loads.
- Links to other sites (for example a map or a social page) open in the phone
  browser, so the club app stays open.
- Video plays full screen.
- File upload and download pickers for the staff pages.
- Dark mode follows the phone.

## Build

Needs JDK 17 or newer and the Android SDK.

```bash
cd SuperWebView
./gradlew assembleRelease
```

The APK lands in `SuperWebView/androidApp/build/outputs/apk/release/`.

A built copy sits at `NyeriClub-2.9.2.apk` in this folder.

Debug build: `./gradlew assembleDebug`

## Install on a phone

1. Copy `NyeriClub-2.9.2.apk` to the phone.
2. Tap it, and allow installs from that app when the phone asks.
3. Open Nyeri Club. It loads https://app.nyericlub.co.ke.

With the phone on USB: `adb install NyeriClub-2.9.2.apk`

## Change the site

Edit `SuperWebView/shared/src/commonMain/kotlin/com/roozbehzarei/superwebview/shared/WebAppConfig.kt`
and change `DOMAIN`.

## Signing key

The release key is in `keys/nyericllub-release.jks`. The passwords are in
`keys/keystore.properties`. Both stay on this machine and out of git.

**Keep a copy of both files.** Android and Google Play reject a new key for an
app that is already published. If the key is lost, the app cannot be updated.

## Version

Raise `versionCode` by one and set `versionName` in
`SuperWebView/androidApp/build.gradle.kts` for every release. Google Play
refuses a version code it has seen before.

## Publish to Google Play

1. Build the bundle: `./gradlew bundleRelease`
   (output: `androidApp/build/outputs/bundle/release/`).
2. Create the app in the Play Console with the package `ke.co.nyericlub.app`.
3. Fill the store listing, privacy policy and data safety form.
4. Upload the `.aab` file to the internal test track first.
5. Add the club green icon and screenshots from the phone.

## Icons

The launcher icon is the club badge on the club green `#0F6145`. The source
files are the `mipmap-*` folders. The badge comes from the theme
`assets/icons/favicon.svg`.
