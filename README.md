# FGO Bond Tracker

**A free, unofficial Android companion for Fate/Grand Order.** It records the Bond of your Servants, helps you plan how to raise it, and can farm a quest with a strategy that you write.

> **Status: Public Beta 1.0.0, in preparation. There is no download yet.**
> The app has been tested on Android emulators, and local testers are about to try it on real phones. **Farming Automata has not been confirmed on a physical phone in this edition.** This page will be updated with their results.

[Features](#features) · [Compatibility](#compatibility) · [Installation](#installation) · [FAQ](#frequently-asked-questions) · [Known limitations](#known-limitations) · [Privacy](PRIVACY_POLICY.md) · [Help and contact](#help-and-contact) · [Support the project](#support-the-project)

## Features

### Automatic Bond recognition

Reads the Bond results screen of FGO NA on your device, one screen at a time or continuously while you play. A reading the app is not sure about waits in **Pending review** for your decision.

### Collection

Keeps your Servants, Bond levels, Bond points, Lantern limits and Craft Essences, with separate NA and JP profiles. Rankings show who is closest to the next Bond level or to needing a Lantern.

### Servant and Craft Essence catalogs

Browse NA and JP Servants and Craft Essences, and see which Servants each Bond Craft Essence affects. The data comes from Atlas Academy.

### Farming simulator and optimizer

Build a party, set the quest's Bond and cost, and see the Bond each member would earn. The optimizer suggests a party for your goal from the Servants and Craft Essences you own.

### Farming Automata (optional)

> **Automatic play can cost you your account.** It may break the game's terms of use, and the publisher can suspend accounts without notice. It is off until you set it up, and everything else works without it.

- **Auto Battle** follows a strategy you build in a visual editor, for as many battles as you ask.
- **Smart Support selection** looks for the Servant, Craft Essence, Max Limit Break and skill levels you choose, and refreshes the list when nothing fits.
- **Automatic AP recovery** uses only the fruits you allow, in your order and up to your limit. None is selected at first.
- It waits when a notification covers the game, and it is designed to stop when it cannot confirm what it sees.
- It has no step that uses Saint Quartz, Command Spells, purchases or Exchange.

Read the [Farming Automata guide](FARMING_AUTOMATA_GUIDE.md) before you decide.

### Backup and Restore

- **Collection backup:** profiles, owned Servants and Bond. Not encrypted.
- **Complete backup (`.fcb`):** everything in the app, encrypted with your password.

## Compatibility

| | Requirement |
|---|---|
| App | Android 8.0 or later |
| Farming Automata | Android 14 or later, FGO NA |
| Bond recognition | FGO NA |
| Collection, catalogs and simulator | NA and JP |
| Processor | ARM64 for the smaller file; the universal file also supports 32-bit ARM, x86 and x86_64 |
| Language | English |

No root is needed, and the app does not modify the game.

## Installation

The download will appear in this repository's **Releases** when the beta opens. The [installation guide](INSTALLATION_GUIDE.md) explains which file to choose, how to check that it is genuine, and how to update without losing data.

Until then, there is no official APK. Do not install a file that claims to be one.

## Frequently asked questions

**Is it free?** Yes. There are no ads or paid features.

**Can I be banned?** Bond tracking does not touch the game. Farming Automata sends taps to it, which may break the terms of use. No one can promise that it is safe.

**Can I use the app without Farming Automata?** Yes. If you do not turn on its accessibility service, nothing will ever tap on the game.

**Why does it need an accessibility service?** It is how Android lets one app send taps to another. The service checks which window is in front and taps on the game. It does not read text or notifications.

**Can it spend Saint Quartz?** No. It has no step that uses it.

**Can it spend my Golden Fruits?** Only if you allow them, up to the maximum you set.

**Does it work with JP?** The collection, catalogs and simulator do. Screen recognition and Farming Automata are for NA only.

**Can I use strategies from FGA?** You can import `.fga` files to store and review them. To run one, create it again in this app.

**What happens to my data?** It stays on your device. The developer receives none of it. The app contacts Atlas Academy for game data, and Google ML Kit sends technical metrics. See the [privacy policy](PRIVACY_POLICY.md).

**Is the source code available?** No. This repository contains documentation and, later, the downloads.

## Known limitations

**Bond recognition**
- Animations, low resolution, notifications or unusual screen shapes can affect it.
- Some costumes and look-alike Servants may need manual confirmation.

**Farming Automata**
- Not confirmed on a physical phone in this edition.
- Its screen reading was calibrated for one phone screen shape (1610×720). Other phones, tablets and foldables may stop more often.
- Screens above about 4 million pixels, such as 3200×1440, are not supported.
- Quests must have three waves, and the session starts inside the first battle.
- It does not know whether your party can win. A defeat ends the session.

**General**
- A complete backup can be restored only into a clean installation.
- New game content appears after Atlas Academy publishes it and you update the catalog.
- There are no automatic updates.
- Google is introducing developer verification for apps installed outside the Play Store. Depending on your country and the date, Android may block the installation or ask for extra steps.

## Help and contact

- **Technical support and bug reports:** [GitHub Issues](https://github.com/owinsrpt-pixel/fgo-bond-tracker-public/issues). Include your phone model, Android version and app version. Issues are public, so do not post personal data, backups or passwords.
- **Privacy and other questions:** [fgobondtracker@gmail.com](mailto:fgobondtracker@gmail.com)

## Support the project

**Made by a Master, for Masters!** If you want to help with development: [ko-fi.com/fgobondtracker](https://ko-fi.com/fgobondtracker). Contributions are voluntary and unlock nothing.

## Acknowledgements

- [Atlas Academy](https://atlasacademy.io/), for the game data, available under [ODC-BY 1.0](https://opendatacommons.org/licenses/by/1-0/).
- [Chaldea](https://chaldea.center/), Narumi and contributors, for their work and guidance.
- [Fate/Grand Automata](https://github.com/Fate-Grand-Automata/FGA) (FGA) and its contributors, for their work on FGO farming automation. Farming Automata adapts parts of FGA v3094 (strategy command format, configuration import and battle logic) under the [MIT License](https://github.com/Fate-Grand-Automata/FGA/blob/master/LICENSE), copyright (c) 2017 Jerry Ho 何建霖. [Support Fate/Grand Automata](https://ko-fi.com/fategrandautomata).

FGO Bond Tracker is independent and is not officially affiliated with any of these projects. See the [third-party notices](THIRD_PARTY_NOTICES.md).

## Unofficial project

FGO Bond Tracker is an independent fan project. It is not affiliated with or endorsed by TYPE-MOON, Aniplex, Lasengle or the publishers of Fate/Grand Order, which own the game, its characters and its artwork.

[Changelog](CHANGELOG.md) · [Release notes](RELEASE_NOTES.md)
