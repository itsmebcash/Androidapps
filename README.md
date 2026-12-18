# Imprintfy Creative Lab — Android apps

Free Android apps by **Imprintfy Tech Hub**, Lalitpur, Nepal — https://imprintfytechhub.com.np
Concept by Bikash Sharma, Imprintfy Tech.

Each link below always downloads the **newest version** of the app.

| App | What it does | Download |
|---|---|---|
| **Walkie Talkie** | Push-to-talk with channel codes and groups. Hold a volume button to talk, also with the screen off. | [WalkieTalkie.apk](https://github.com/itsmebcash/Androidapps/releases/download/walkie-talkie/WalkieTalkie.apk) |
| **Timekeeper** | Quick timer for trainings: countdown in the notification bar, alarm on time even with the app closed, Event mode for a whole room. | [Timekeeper.apk](https://github.com/itsmebcash/Androidapps/releases/download/timekeeper/Timekeeper.apk) |
| **Sound Booster** | Volume boost and sound presets (Clear Voice, Cinema, Surround 3D, Soft/Night, Concert Hall, Lo-fi…) for phones, tablets and Android TV. Nepali and English. | [SoundBooster.apk](https://github.com/itsmebcash/Androidapps/releases/download/sound-booster/SoundBooster.apk) |
| **MeroCard** | Digital business card: share by tapping phones (NFC), QR code or link, and keep every card you receive in one searchable list. Nepali and English. | [MeroCard.apk](https://github.com/itsmebcash/Androidapps/releases/download/merocard/MeroCard.apk) |
| **Tarkari Bajar** (prototype) | Eat Local, Farm Locally: fresh vegetables straight from farmers within 50 km — buyer and farmer demo, Nepali and English. | [TarkariBajar.apk](https://github.com/itsmebcash/Androidapps/releases/download/tarkari-bajar/TarkariBajar.apk) |
| **Yaad** | Voice reminders and to-dos: speak a reminder, it rings until you mark it done. | [Yaad.apk](https://github.com/itsmebcash/Androidapps/releases/download/yaad/Yaad.apk) |
| **Sampark** | Calls and voice messages without mobile network, phone to phone. | [Sampark.apk](https://github.com/itsmebcash/Androidapps/releases/download/sampark/Sampark.apk) |
| **Mantra Player & Radio** | Music player for devotional songs and mantras, with radio. | [MantraPlayer.apk](https://github.com/itsmebcash/Androidapps/releases/download/mantra-player/MantraPlayer.apk) |
| **Ghar TV** | Live TV channels for Android TV. | [GharTV.apk](https://github.com/itsmebcash/Androidapps/releases/download/ghar-tv/GharTV.apk) |
| **Ghar TV Mobile** | Live TV on the phone, swipe for the next channel. | [GharTVMobile.apk](https://github.com/itsmebcash/Androidapps/releases/download/ghar-tv-mobile/GharTVMobile.apk) |
| **Ghar Radio** | Radio for the TV, no screen needed, voice announced. | [GharRadio.apk](https://github.com/itsmebcash/Androidapps/releases/download/ghar-radio/GharRadio.apk) |
| **Ghar Launcher** | Simple home screen for Android TV. | [GharLauncher.apk](https://github.com/itsmebcash/Androidapps/releases/download/ghar-launcher/GharLauncher.apk) |

Version numbers and what changed: see [Releases](https://github.com/itsmebcash/Androidapps/releases) or each app's page on
https://imprintfytechhub.com.np

## How to install

1. Download the APK on your phone or TV.
2. Open it. If Android asks, allow **Install unknown apps** for your browser or file manager.
3. Updating: download the newest APK and install it over the old one — your data stays.

## For maintainers

The apps are built in their own private repositories. The workflow **Publish newest APKs** copies only the
newest APK file of every app in `apps.json` from that repository's latest release into this repository
(no source code) — one release per app with a fixed tag, so the download links above never change.
It runs every 30 minutes, so a new build shows up here within half an hour; to run it now: **Actions → Publish newest APKs → Run workflow**.

**Adding a new app:** add a line to `apps.json` (tag, name, file, source repo, APK name in its releases)
and a row to the table above.

**One-time setup — the read-only token**

1. GitHub → Settings → Developer settings → Personal access tokens → **Fine-grained tokens** → Generate new token.
2. Name `Androidapps publisher`, expiration 1 year. Repository access: **Only select repositories** →
   the app repositories in `apps.json`.
3. Repository permissions → **Contents: Read-only** (nothing else). Generate and copy the token.
4. In this repo: Settings → Secrets and variables → Actions → **New repository secret**,
   name `APPS_READ_TOKEN`, paste the token.
5. Actions → Publish newest APKs → **Run workflow**.

Secrets are never shown, also in a public repo.
