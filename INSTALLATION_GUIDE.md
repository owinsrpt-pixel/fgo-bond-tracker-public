# Installation guide

> **There is no download yet.** These steps apply when the Public Beta opens. The only official files will be in the **Releases** of this repository.

## Which file do I need?

| File | Use it if |
|---|---|
| `fgo-bond-tracker-1.0-public-arm64-v8a.apk` | You have almost any phone from recent years. This is the smaller download. |
| `fgo-bond-tracker-1.0-public-universal.apk` | The first file does not install, or you use an older phone, an x86 device or an emulator. |

Install only one. Both contain the same app.

## Install

1. Download the APK from this repository's **Releases**.
2. Optional but recommended: check that the file is genuine (see below).
3. Open the APK. If Android asks, allow your browser or file manager to install apps. You can turn this off again afterwards.
4. Tap **Install**, then open the app.
5. Create a profile with a name and a region (NA or JP).
6. Add your Servants under **Collection**. The app downloads the catalogs the first time, so you need an internet connection.

## Check the file

Compare the SHA-256 of your download with the value in `SHA256SUMS.txt`.

- Windows PowerShell: `Get-FileHash .\fgo-bond-tracker-1.0-public-arm64-v8a.apk`
- macOS: `shasum -a 256 fgo-bond-tracker-1.0-public-arm64-v8a.apk`
- Linux: `sha256sum fgo-bond-tracker-1.0-public-arm64-v8a.apk`

If the values differ, do not install the file.

## Read Bond from the screen (NA)

1. On **Home**, wait until recognition resources are ready.
2. Tap **Start Continuous Capture** and accept Android's screen-sharing request. If Android lets you share a single app, choose Fate/Grand Order.
3. Play normally. When the Bond results screen appears, the app reads it.
4. Stop sharing from the app or from Android's notification.
5. Open **Pending review** to resolve any reading the app was unsure about.

To read a single screen instead, leave the Bond results open in the game, return to the app and open **Single capture**. Tap **Authorize Screen Capture**, share only Fate/Grand Order, then return and tap **Recognize Screen**.

## Farm automatically (NA, Android 14 or later)

This part is optional and has its own [guide](FARMING_AUTOMATA_GUIDE.md). Read its first section before you decide.

## Update

Install the new APK over the existing app. Your data stays in place. If Android reports a signature conflict, do not uninstall: the file does not come from the same publisher, and uninstalling deletes your data.

## Before you uninstall or change phones

Uninstalling deletes your local data. Go to **Settings > Backup & Restore** first.

| Backup | Contains | Encrypted | Restores into |
|---|---|---|---|
| **Create backup** | Profiles, owned Servants and Bond | No | Any installation |
| **Create encrypted .fcb backup** | Everything, including Craft Essences, parties, strategies, pending captures and logs | Yes, with your password | Only a clean installation of the same or a later version |

Keep the file outside the phone. To restore an `.fcb` backup, install the app and restore before you create a profile or change a setting.

## If Android blocks the installation

Android warns about apps installed outside a store, and Play Protect may show a notice because of the accessibility service. Continue only if the SHA-256 matches. Google is also introducing developer verification for these apps: depending on your country and the date, Android may require extra steps or refuse the installation.

## Need help?

Open a [GitHub issue](https://github.com/owinsrpt-pixel/fgo-bond-tracker-public/issues) with your phone model, Android version and the message you see.
