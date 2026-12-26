# Privacy policy

**App:** FGO Bond Tracker, Public Beta 1.0.0 (`com.fgo.bondtracker.app`)
**Effective date:** December 26, 2026
**Contact:** [fgobondtracker@gmail.com](mailto:fgobondtracker@gmail.com)

## Summary

The app has no accounts, no ads and no cloud service. The developer receives none of your data. Your collection, your captures and your farming logs stay on your device unless you export them.

## Data kept on your device

- Profiles, owned Servants, Bond, Craft Essences, parties, strategies and settings.
- Captures that need your review: up to 20 and 100 MiB per profile, for a nominal 30 days. Cleanup happens while you use the app, not on an exact timer.
- Logs of the last five Auto Battle sessions, if you leave the diagnostic log on.

You can delete captures and logs in **Settings > Privacy & Data**. Uninstalling the app deletes all of its data.

## Screen capture

The app sees your screen only after you start a capture or an Auto Battle session and accept Android's request, which appears each time. Images are analysed on your device and are not sent to the developer. Android can offer to share one app or the whole screen. If you share the whole screen, other apps and notifications can appear in what the app analyses, so share only the game.

Bond Recognition may keep an image for your review. Auto Battle keeps at most the final Bond result, handled the same way.

## Accessibility service

Farming Automata includes an accessibility service, **FGO Bond Tracker Auto Battle**. It is off until you turn it on in Android settings, and it works only on Android 14 or later.

- **Why it is needed:** Android has no other way for an app to tap on the game for you.
- **What it does:** during a session you started, it checks which app window is in front and whether something covers the game, and it sends taps to Fate/Grand Order NA.
- **What it does not do:** it does not read or store text, passwords, messages or the content of notifications, and it does not tap on other apps.
- To check that the game is in front, it compares the identifier of the app in front. If it is another app, its name is not stored.
- During an interruption, the app checks whether Android reports a call in progress, so that it can pause. It does not know who is calling.

Turn the service off at any time in Android settings.

## Diagnostic logs

A session log contains: app version, date and times, game steps, taps and their positions, AP and fruit figures, the Servant and Craft Essence names shown in the support list, the size and type of windows that cover the game, battery level, temperature and charging state. It has no images, profile name, strategy or party names, player names, notification text or names of other apps.

Logs leave your device only if you export one and share it.

## What leaves your device

- **Atlas Academy** (`api.atlasacademy.io`, `static.atlasacademy.io`): the app downloads catalogs and artwork. As with any website, its servers see your IP address and the files requested.
- **Google ML Kit**: text recognition runs on your device, and screen content is not sent to Google. ML Kit sends Google technical data about its own use, such as device model, app version, an installation identifier and performance metrics. See [Google's disclosure](https://developers.google.com/ml-kit/android-data-disclosure).
- **Links** to Ko-fi, Atlas Academy and Chaldea open in your browser only when you tap them.

## Backups

- **Collection backups** contain profile names, owned Servants and Bond. They are **not encrypted**.
- **Complete backups (`.fcb`)** contain everything in the app, including pending captures and session logs. They are encrypted with your password. If you lose the password, the backup cannot be opened.

You choose where they are saved. If that folder syncs to a cloud service, the file does too.

## Permissions

| Permission | Why the app has it |
|---|---|
| `INTERNET` | Downloads catalogs and artwork from Atlas Academy. Google ML Kit also uses it for technical metrics. |
| `ACCESS_NETWORK_STATE` | Lets background downloads wait for a connection |
| `FOREGROUND_SERVICE` | Keeps screen capture or an Auto Battle session running while the game is in front |
| `FOREGROUND_SERVICE_MEDIA_PROJECTION` | Required by Android for a screen-capture service |
| `POST_NOTIFICATIONS` | Shows the capture and session notification, with its Pause and Stop buttons. You can refuse it. |
| `WAKE_LOCK` | Lets scheduled work, such as a download or an automatic backup, finish |
| `RECEIVE_BOOT_COMPLETED` | Lets scheduled work resume after a restart. It does not start screen capture or Auto Battle. |
| `DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION` | Internal to the app. It stops other apps from sending it messages. |

Screen sharing and the accessibility service are allowed separately, and only by you.

The app does not request location, camera, microphone, contacts, phone, SMS or access to all your files.

## Contact and support

For privacy questions, write to [fgobondtracker@gmail.com](mailto:fgobondtracker@gmail.com). If you do, the developer receives your address and what you send, and uses them to respond to your inquiries, provide technical support, investigate reported issues, and maintain the application.

Technical support is on [GitHub Issues](https://github.com/owinsrpt-pixel/fgo-bond-tracker-public/issues). Issues are public: do not post personal data, backups or passwords there, and read a diagnostic log before you attach it.

## Changes

Changes to this policy will be published with the version that introduces them.
